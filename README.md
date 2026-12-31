# DevAssist — Engineering-Focused CLI LLM Client

A Python command-line LLM client demonstrating multi-turn vs. stateless requests, streaming with TTFT (time-to-first-token) measurement, provider token/cost accounting, explicit stop-reason handling, retry/backoff policy, token-budget context trimming, strict JSON-Schema structured extraction, and a validated tool-calling loop.

**Tech stack:** Python, the OpenAI Python SDK (Chat Completions and the Responses token-count endpoint), python-dotenv, and Pydantic, with pytest for the local tests.

[Quick start](#quick-start) · [Commands](#interactive-commands) · [Local tests](#running-local-tests) · [Configuration](#configuration) · [Design notes](llm-cli-client/docs/DESIGN.md)

## Key Capabilities

- **Multi-Turn & Stateless Modes:** Maintains conversation history by default; `/stateless` sends isolated requests without prior history.
- **Streaming & Latency Metrics:** Streams tokens live and measures TTFT and total wall-clock time via `time.perf_counter()`.
- **Token & Cost Accounting:** Uses provider-reported `usage.prompt_tokens` and `usage.completion_tokens` with configurable rates in `.env`.
- **Resilient Retry Policy:** Retries HTTP `429` and `5xx` for chat, token counting, invoice extraction and calculator requests (five attempts total, with exponential backoff and jitter); fails fast on other `4xx` errors.
- **Context Budget Trimming:** Counts candidate history tokens and drops the oldest message pairs when above `CONTEXT_TOKEN_BUDGET`, while preserving the system prompt and recent messages.
- **Structured Outputs (`/invoice`):** Extracts invoice fields using strict JSON Schema mode and compares against a regex baseline.
- **Validated Tool Loop (`/tool`):** Exposes a Pydantic-validated calculator tool with allowlisted tool names, division-by-zero protection, and iteration caps.

## Repository Structure

```text
llm-cli-client/
├── assistant.py            # Main interactive CLI LLM client
├── stateless_demo.py       # Minimal stateless request demo
├── requirements.txt        # openai, python-dotenv, pydantic
├── .env.example            # API key, model, pricing & budget template
├── data/
│   └── invoice_ocr.txt     # Synthetic sample OCR text for /invoice
├── docs/
│   ├── DESIGN.md           # Request flow, retry, context and tool-loop design
│   └── WRITTEN_ANSWERS.md  # LLM engineering answers
├── evidence/               # Captured run outputs
├── tests/
│   └── test_local.py       # Local unit tests (calculator & regex)
└── README.md               # Detailed setup & requirements guide
```

## Quick start

Use Python 3.10 or newer and Git. The CLI requires an OpenAI API key for live requests; local tests do not.

Clone the repository and enter the application directory:

```bash
git clone https://github.com/midhunkrishnan-131/LLM-cli-client.git
cd LLM-cli-client/llm-cli-client
```

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Add your own `OPENAI_API_KEY` to `.env` and keep the file out of Git. Choose a model that supports the API features you plan to demonstrate. Then launch:

```bash
python assistant.py
```

### Interactive commands

| Input at the `You:` prompt | What to expect |
|---|---|
| Plain text | Streams a multi-turn response; prints timing, finish reason and provider usage when available. |
| `/stateless` | Makes two independent requests without resending prior conversation history. |
| `/invoice` | Compares structured model output with local regex extraction from the bundled synthetic OCR fixture. |
| `/invoice data/invoice_ocr.txt` | Reads a specified UTF-8 text file. Use a relative path from your current working directory or an absolute path. |
| `/tool` | Demonstrates a model-requested, locally validated calculator call for (184.5 / 3) + 27. |
| `/quit` | Exits the client. |

The stateless example can also be run separately with `python stateless_demo.py`. Live examples use API credits. Only use sample or approved, non-sensitive invoice text: `/invoice` sends the full text to the model provider.

## Running local tests

From the application directory, with dependencies installed:

```bash
python -m pytest -q
```

The local tests exercise calculator operations and division-by-zero handling, subtotal versus total parsing, currency symbols and the synthetic invoice fixture. They do not call an AI provider or require an API key.

For live request evidence, run the interactive examples using your own API credentials. See the [detailed guide](llm-cli-client/README.md) and [design notes](llm-cli-client/docs/DESIGN.md).

## Configuration

`assistant.py` loads `llm-cli-client/.env` (created from `.env.example`) with python-dotenv. Variables already set in the process environment take precedence. Never commit `.env`.

| Variable | Purpose | Default in code |
|---|---|---|
| `OPENAI_API_KEY` | API key sent to the OpenAI client. Required: `assistant.py` and `stateless_demo.py` exit if it is missing. | None |
| `OPENAI_MODEL` | Model used for chat, stateless, structured-extraction and tool-calling requests, and for history token counting. | `gpt-4o-mini` |
| `INPUT_USD_PER_MILLION` | Input-token price in USD per 1M tokens, used for the per-turn cost estimate. | `0.15` |
| `OUTPUT_USD_PER_MILLION` | Output-token price in USD per 1M tokens, used for the per-turn cost estimate. | `0.60` |
| `MAX_OUTPUT_TOKENS` | `max_tokens` for normal streamed chat turns. The `/invoice` and `/tool` requests use a fixed `max_tokens=300`, and `/stateless` uses fixed limits. | `500` |
| `CONTEXT_TOKEN_BUDGET` | Target provider-counted history budget used when old messages can be dropped. | `6000` |

## Behavior and limitations

- Conversation state is held in memory for the current process. The standalone demos do not share chat history.
- The context budget is a trimming target, not a strict input limit: the client stops trimming when at most three history messages remain.
- Retries cover initial requests in the main chat and selected demos, not interruptions after a stream starts or the two independent stateless requests.
- Token usage comes from provider responses. Dollar amounts are estimates based on configured rates, not invoices; verify current provider pricing before reporting costs.
- Model extraction is compared manually against a simple regex baseline. The bundled OCR fixture is synthetic, and neither the model nor the regex is guaranteed to extract every invoice correctly.
- The tool demo is limited to the calculator and at most four model turns. It does not execute arbitrary commands.
