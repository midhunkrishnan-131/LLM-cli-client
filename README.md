# DevAssist — Engineering-Focused CLI LLM Client

A Python command-line LLM client demonstrating multi-turn vs. stateless requests, streaming with TTFT (time-to-first-token) measurement, provider token/cost accounting, explicit stop-reason handling, retry/backoff policy, token-budget context trimming, strict JSON-Schema structured extraction, and a validated tool-calling loop.

**Tech stack:** Python, the OpenAI Python SDK (Chat Completions and the Responses token-count endpoint), python-dotenv, and Pydantic, with pytest for the local tests.

## Key Capabilities

- **Multi-Turn & Stateless Modes:** Maintains conversation history by default; `/stateless` sends isolated requests without prior history.
- **Streaming & Latency Metrics:** Streams tokens live and measures TTFT and total wall-clock time via `time.perf_counter()`.
- **Token & Cost Accounting:** Uses provider-reported `usage.prompt_tokens` and `usage.completion_tokens` with configurable rates in `.env`.
- **Resilient Retry Policy:** Retries only HTTP `429` and `5xx` (up to 5 attempts with exponential backoff + jitter); fails fast on other `4xx` errors.
- **Context Budget Trimming:** Counts candidate history tokens and drops oldest user/assistant pairs to stay within `CONTEXT_TOKEN_BUDGET`.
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
│   └── WRITTEN_ANSWERS.md  # Architecture & LLM engineering answers
├── evidence/               # Captured run outputs
├── tests/
│   └── test_local.py       # Local unit tests (calculator & regex)
└── README.md               # Detailed setup & requirements guide
```

## Setup & Usage (Windows PowerShell)

```powershell
cd llm-cli-client
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Add your API key to `.env` (never commit `.env`), then launch:

```powershell
python assistant.py
```

Interactive commands: `/stateless`, `/tool`, `/invoice [path]`, `/quit`.

## Running Local Tests

```powershell
cd llm-cli-client
pytest -q
```

See [`llm-cli-client/README.md`](llm-cli-client/README.md) for the complete requirements map, pricing configuration, and evidence capture guide.

## Configuration

`assistant.py` loads `llm-cli-client/.env` (created from `.env.example`) with python-dotenv. Variables already set in the process environment take precedence. Never commit `.env`.

| Variable | Purpose | Default in code |
|---|---|---|
| `OPENAI_API_KEY` | API key sent to the OpenAI client. Required: `assistant.py` and `stateless_demo.py` exit if it is missing. | None |
| `OPENAI_MODEL` | Model used for chat, stateless, structured-extraction and tool-calling requests, and for history token counting. | `gpt-4o-mini` |
| `INPUT_USD_PER_MILLION` | Input-token price in USD per 1M tokens, used for the per-turn cost estimate. | `0.15` |
| `OUTPUT_USD_PER_MILLION` | Output-token price in USD per 1M tokens, used for the per-turn cost estimate. | `0.60` |
| `MAX_OUTPUT_TOKENS` | `max_tokens` for normal streamed chat turns. The `/invoice` and `/tool` requests use a fixed `max_tokens=300`, and `/stateless` uses fixed limits. | `500` |
| `CONTEXT_TOKEN_BUDGET` | Maximum provider-counted tokens for the conversation history before the oldest user/assistant turns are dropped. | `6000` |
