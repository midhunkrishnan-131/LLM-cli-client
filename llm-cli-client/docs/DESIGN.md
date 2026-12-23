# Design notes

This document describes how DevAssist (`llm-cli-client/assistant.py` and `stateless_demo.py`) actually behaves. It covers the interactive request path, application-managed conversation history versus `/stateless`, retries on HTTP 429 and 5xx, context trimming against `CONTEXT_TOKEN_BUDGET`, `/invoice` structured extraction compared with the regex baseline, and the Pydantic-validated calculator tool loop.

Interview-style explanations of the same ideas are in [WRITTEN_ANSWERS.md](WRITTEN_ANSWERS.md).

## Request flow

On startup, `assistant.py` loads `llm-cli-client/.env`, requires `OPENAI_API_KEY`, and builds an OpenAI client with `timeout=60` and `max_retries=0`. The SDK does not retry on its own; `CLI.retry` is the only retry path for chat, context counting, `/invoice`, and `/tool`.

The REPL then reads one line at a time:

- empty input is ignored
- `/quit`, EOF, or KeyboardInterrupt ends the session
- `/stateless` runs `stateless_demo` and does not touch `CLI.history`
- `/tool` runs `calculator_demo` with its own message list
- `/invoice [path]` runs `structured_invoice` (default path: `data/invoice_ocr.txt`)
- any other non-empty line is a chat turn

```mermaid
flowchart TD
    start[Start assistant.py] --> env[Load .env and require OPENAI_API_KEY]
    env --> client[OpenAI client: timeout 60s, max_retries 0]
    client --> prompt[Read a line from the REPL]
    prompt --> empty{Empty line?}
    empty -->|yes| prompt
    empty -->|no| quit{ /quit, EOF, or interrupt? }
    quit -->|yes| bye[Print Bye and exit]
    quit -->|no| cmd{Command?}

    cmd -->|/stateless| stateless[Two independent Chat Completions calls with no shared history]
    stateless --> prompt

    cmd -->|/invoice| invoice[Read OCR text]
    invoice --> schema[Strict JSON-schema extraction]
    schema --> invCheck{Refusal or finish_reason length?}
    invCheck -->|yes| invStop[Print refusal or truncation, then usage]
    invStop --> prompt
    invCheck -->|no| regex[Validate JSON with InvoiceFields and run regex_invoice]
    regex --> compare[Print model fields, regex fields, and usage]
    compare --> prompt

    cmd -->|/tool| toolLoop[Calculator tool loop, up to 4 model turns]
    toolLoop --> prompt

    cmd -->|plain text| appendUser[Append user message to CLI.history]
    appendUser --> trim[manage_context: count tokens and drop oldest pairs if over CONTEXT_TOKEN_BUDGET]
    trim --> stream[retry: stream Chat Completions with history]
    stream --> printOut[Print streamed text, stop reason, timing, and usage]
    printOut --> keep{Non-empty answer and finish_reason stop or length?}
    keep -->|yes| appendAsst[Append assistant message to history]
    keep -->|no| prompt
    appendAsst --> prompt
```

A chat turn appends the user message first, then trims, then streams. The assistant reply is stored only when the concatenated text is non-empty and `finish_reason` is `stop` or `length`. Refusals, `content_filter`, `tool_calls`, unknown finish reasons, and empty answers are printed but not written back into history.

Normal chat uses `MAX_OUTPUT_TOKENS` (default `500`) as `max_tokens`. `/invoice` and `/tool` hard-code `max_tokens=300`. `/stateless` uses `max_tokens=20` on the first call and `max_tokens=40` on the second.

## Conversation history and `/stateless`

`CLI.history` starts as a single system message: the DevAssist tutor prompt. Each chat turn appends the user text first. After a stored reply, the assistant text is appended too, so the next request resends the system prompt plus the retained turns. That list is application memory. The Chat Completions API generates each reply from the messages in that request.

`/stateless` (also runnable as `python stateless_demo.py`) makes two separate `chat.completions.create` calls:

1. User message: `My name is Midhun. Reply only: remembered.`
2. User message: `What is my name?`

The second request does not include the first message or any `CLI.history`. The demo prints both replies and a note that recall is not guaranteed. Neither call goes through `CLI.retry`. `stateless_demo.py` constructs its own client with `max_retries=0` and does not set the 60-second timeout used by `assistant.py`.

`/invoice` and `/tool` also send their own message lists. They do not read or update `CLI.history`.

## Retry behaviour

`CLI.retry` wraps a callable and retries only these failures:

- `RateLimitError` (HTTP 429)
- `APIStatusError` whose `status_code` is in 500–599

Any other `APIStatusError` (including other 4xx) is re-raised immediately. Exceptions that are neither of those types are not caught.

The loop is `for attempt in range(5)`, so there are **five attempts** in total (the first try plus up to four retries). After a retryable failure on attempts 1–4 (`attempt` 0–3), the client sleeps and tries again. After a retryable failure on the fifth attempt (`attempt == 4`), the exception is re-raised and there is no further sleep.

Backoff and jitter, as implemented:

```text
delay = min(16, 0.75 * (2 ** attempt)) + random.uniform(0, 0.5)
```

- `attempt` is 0-based for the try that just failed
- the exponential term starts at `0.75` seconds and doubles each retry
- the exponential term is capped at `16` seconds
- jitter is additive: a uniform random float in `[0, 0.5]` seconds (`random.uniform(0, 0.5)`)
- the wait is printed to stderr as `[retry] transient API error; waiting {delay:.2f}s ({attempt+1}/5)`

With five attempts, the sleeps that can actually run are after failures 1–4, so the exponential terms are `0.75`, `1.5`, `3.0`, and `6.0` seconds, each plus up to 0.5 seconds of jitter. The `16` second cap is in the formula but is not reached by those four waits.

`retry` is used for:

- streamed chat `chat.completions.create`
- `responses.input_tokens.count` during context trimming
- `/invoice` completion
- each `/tool` completion

It is not used by `/stateless`.

## Context trimming

`CONTEXT_TOKEN_BUDGET` is read once at import from the environment, default `6000`. After a user message is appended, `manage_context` runs before the chat request.

Counting uses the provider endpoint `client.responses.input_tokens.count(model=MODEL, input=self.history)`. That count call is wrapped in `retry`.

Trimming loop:

1. If `len(self.history) <= 3`, return without counting. A history of system + one user message, or system + one user/assistant pair, is left as-is even if it would exceed the budget.
2. Otherwise count the current history. If `counted.input_tokens <= CONTEXT_BUDGET`, return.
3. If the count is over budget, delete `self.history[1:3]`: the two messages immediately after the system prompt (normally the oldest user/assistant pair). Print `[context] budget exceeded (...); dropped oldest N user/assistant turn(s).` where `N` is `len(removed)//2` (always 1 per drop).
4. Repeat from step 1.

The system message at index 0 is never removed. The newest messages stay at the end of the list. Because the loop stops at length 3 or less, a remaining system + current user pair can still be over budget; the code does not drop the system prompt or the current user message to force the count under the limit.

## `/invoice`: JSON-schema extraction versus the regex baseline

`/invoice` reads a UTF-8 text file (optional path after the command; otherwise `data/invoice_ocr.txt`) and sends two messages that are independent of chat history:

- system: extract invoice fields, return null for missing values, do not infer
- user: the raw file text

The request uses Chat Completions structured output:

- `response_format.type`: `json_schema`
- schema name: `invoice_fields`
- `strict`: `true`
- object properties, all required: `invoice_number`, `invoice_date`, `vendor` (string or null), `total` (number or null), `currency` (string or null)
- `additionalProperties`: `false`
- `max_tokens`: `300`

If the model returns a refusal, the CLI prints it and skips extraction. If `finish_reason` is `length`, it reports truncation and skips extraction. Otherwise the JSON is parsed with Pydantic `InvoiceFields.model_validate_json`, which allows the same five fields as optional values defaulting to `None`. Usage is reported in every case.

The same raw text is then passed to `regex_invoice`, a local baseline with no model call. Each pattern is applied with `re.search(..., re.I | re.M)`, so matching is case-insensitive:

| Field | Regex behaviour |
|---|---|
| `invoice_number` | `invoice` followed by `no`, `number`, or `#`, then an id of letters, digits, `/`, or `-` |
| `invoice_date` | `date` followed by a numeric `d/m/y`-style value with `/` or `-` separators |
| `vendor` | first whole line matching `[A-Z]` followed by at least two characters from letters, spaces, or `&.,'-` (case-insensitive because of `re.I`) |
| `total` | `(grand) total` amount with two decimal places; a negative lookbehind avoids matching the `total` inside `subtotal`; optional `AED`/`USD`/`INR`/`₹`/`$` before the number; commas stripped |
| `currency` | first `AED`, `USD`, `INR`, `₹`, or `$` |

Both result objects are printed. The CLI tells the operator to compare them manually; it does not score or reconcile differences. Local tests check that regex total skips subtotal, that `$` and `₹` are captured, and that the sample fixture yields invoice number `INV-2026-1042` and total `504.0`.

## Pydantic-validated calculator tool loop

`/tool` starts a separate conversation:

- system: use the calculator tool for arithmetic; do not calculate mentally
- user: `Use the calculator to calculate (184.5 divided by 3) plus 27.`

The only tool is `calculator`. Its parameter schema is `CalculatorArgs.model_json_schema()` with `strict: true`. `CalculatorArgs` requires:

- `operation`: one of `add`, `subtract`, `multiply`, `divide`
- `a` and `b`: floats in `[-1_000_000, 1_000_000]`

Each iteration (at most **four** model turns):

1. Call Chat Completions with `tools`, `tool_choice="auto"`, and `max_tokens=300`, via `retry`.
2. Report usage and append the assistant message to the tool-loop message list.
3. Stop on truncation (`length`), refusal, normal `stop` (print the model text), or any finish reason other than `tool_calls`.
4. For each tool call: reject any name other than `calculator` with `ValueError`; parse arguments with `CalculatorArgs.model_validate_json`; run `calculate`; print the local execution; append a `tool` message with the same `tool_call_id` and the numeric result as text.

`calculate` performs the arithmetic in process. Division by zero raises `ValueError`. After four turns that still request tools, the CLI prints that the safety limit was reached.

The model proposes a tool name and JSON arguments. Validation, the operation allowlist, numeric bounds, and the divide-by-zero check all run in local code before a result is sent back.

Local tests cover `divide(184.5, 3) == 61.5`, `add(61.5, 27) == 88.5`, and the divide-by-zero error.

## Related reading

- [WRITTEN_ANSWERS.md](WRITTEN_ANSWERS.md) — short written answers on stateless APIs, the tool loop and its security risk, and cost levers.
