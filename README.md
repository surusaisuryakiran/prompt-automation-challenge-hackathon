# prompt-automation-challenge-hackathon
describes the solutions of the tasks
# PromptIQ – Intelligent Automation Analysis Platform

A production-oriented, security-hardened Python and LangChain LCEL automation framework built for the **ANITS Prompt Automation Challenge**, with a full-stack **React + FastAPI** web application for interactive analysis and report generation.

It evaluates AI and quantum automation across medium- and high-criticality domains using structured Pydantic v2 outputs, Google Gemini integration (`langchain-google-genai`), Tenacity retry policies, defense-in-depth input/output validation, execution telemetry, PDF/Markdown/JSON report export, and an interactive React dashboard.

---

## Problem Statement

The challenge evaluates prompt engineering, software architecture, reliability, and technical accuracy across three distinct domain tasks:

1. **Task 1 — E-Commerce Automation (Medium Criticality):** Can medium-criticality e-commerce tasks be automated with AI? Covers feasibility, >=5 concrete use cases, >=5 risks with impact and mitigations, human approval gates, a real-world example, and a final recommendation.
2. **Task 2 — Medical Automation (High Criticality):** Can high-criticality medical tasks safely be automated with AI? Requires **exactly 5** advantages, **exactly 5** disadvantages, clinical risks, hallucination/bias analysis, PHI data privacy, a Doctor-in-the-Loop architecture with human verification, emergency escalation, and clinical validation—never positioning AI as an autonomous replacement for physicians.
3. **Task 3 — Quantum Computing vs. AI Across Criticality Levels:** Analyzes quantum bits vs. classical bits, superposition, entanglement, interference, canonical algorithms, hardware limits, low/medium/high-criticality workloads, **exactly 5** comparison dimensions, hybrid quantum-classical approaches and limits, and why ordinary text processing and sorting remain optimal on classical computers.

---

## Architecture

```text
PromptIQ/
├── main.py                        # CLI entrypoint (--all, --task, --mock, --check-model)
├── api_server.py                  # Uvicorn ASGI entrypoint for FastAPI
├── requirements.txt               # Runtime and test dependencies
├── pyproject.toml                 # Project metadata and pytest configuration
├── .env.example                   # Environment variable template
├── .gitignore                     # Secret, venv, cache exclusions
├── README.md                      # Project documentation
├── SUBMISSION_GUIDE.md            # Step-by-step evaluator guide
│
├── api/                           # FastAPI integration layer (NEW)
│   ├── __init__.py
│   ├── app.py                     # FastAPI app factory with CORS, rate-limiting, error handlers
│   ├── schemas.py                 # API request/response Pydantic v2 models
│   ├── security.py                # Rate limiter, security headers middleware
│   └── store.py                   # Thread-safe report store with MD/PDF/JSON export
│
├── frontend/                      # React + Vite + Tailwind CSS (NEW)
│   ├── package.json
│   ├── vite.config.js             # Vite dev server with /api proxy
│   ├── tailwind.config.js
│   ├── index.html
│   └── src/
│       ├── main.jsx               # React entrypoint
│       ├── App.jsx                # Router with 5 pages
│       ├── index.css              # Tailwind directives
│       ├── services/api.js        # API client (fetch wrapper)
│       ├── context/AnalysisContext.jsx  # Shared execution state
│       ├── components/            # StatusBadge, ExecutionControls, WorkflowDiagram
│       ├── layouts/AppLayout.jsx  # Sticky nav, footer, mobile drawer
│       └── pages/                 # LandingPage, Dashboard, Task1/2/3 pages
│
├── src/                           # Core Python backend (original)
│   ├── config.py                  # .env loading, model validation, API key & secret backend config
│   ├── secrets.py                 # Pluggable secret providers (env, file, Vault, AWS)
│   ├── exceptions.py              # Typed domain/API/security/parsing exceptions
│   ├── llm.py                     # Cached ChatGoogleGenerativeAI factory, Tenacity backoff
│   ├── orchestrator.py            # Parallel/sequential execution, metrics, artifact export
│   ├── schemas.py                 # Strict Pydantic v2 schemas & domain invariants
│   ├── security.py                # Input/output validation, injection heuristics, masking
│   ├── prompts/                   # Cached ChatPromptTemplate for each task
│   ├── chains/                    # LCEL chains + deterministic mock builders
│   └── utils/
│       ├── cache.py               # Thread-safe LRU + TTL response cache
│       ├── logger.py              # Structured logger with SecretMaskingFilter
│       ├── metrics.py             # Timing, token usage, phase profiler metrics
│       ├── exporter.py            # Markdown & JSON report writers
│       └── pdf_exporter.py        # PDF report exporter using fpdf2 (NEW)
│
├── tests/                         # Automated test suite
│   ├── conftest.py                # Autouse environment & cache isolation fixture
│   ├── test_api.py                # FastAPI endpoint tests (71 tests) (NEW)
│   ├── test_schemas.py            # Pydantic v2 bounds & safety invariants
│   ├── test_security.py           # Injection heuristics, secret providers, leak checks
│   ├── test_performance.py        # Concurrency, caching, client reuse, profiling
│   ├── test_task1.py              # Task 1 prompt, mock, malformed output
│   ├── test_task2.py              # Task 2 exact-5 & non-autonomous safety
│   ├── test_task3.py              # Task 3 exact-5 dimensions & quantum accuracy
│   └── test_integration.py        # Config, retries, fail-closed, CLI
│
├── reports/                       # Generated .md, .json, and .pdf artifacts
└── .github/workflows/tests.yml    # GitHub Actions CI workflow
```

### Data & Control Flow

```text
┌────────────┐     HTTP /api/*     ┌──────────────┐    invoke    ┌──────────────────┐
│ React SPA  │ ──────────────────> │  FastAPI      │ ──────────> │  Python          │
│ (Vite)     │ <────────────────── │  api/app.py   │ <────────── │  Orchestrator    │
└────────────┘   JSON / PDF / MD   │              │  Pydantic   │  + LangChain     │
                                   │  Security    │  Results    │  LCEL + Gemini   │
                                   │  Rate Limit  │             └──────────────────┘
                                   └──────────────┘
```

1. **React Frontend** sends requests to `/api/*` endpoints (proxied to FastAPI via Vite in dev).
2. **FastAPI Layer** (`api/app.py`) applies CORS, rate limiting, security headers, and invokes the existing Python orchestrator.
3. **Orchestrator** (`src/orchestrator.py`) runs LangChain LCEL chains with Gemini, validates via Pydantic v2, and returns structured results.
4. **Report Store** (`api/store.py`) caches results in-memory and renders Markdown, PDF, and JSON downloads.

---

## Technologies

- **Python 3.11+** (tested on Python 3.14.7)
- **LangChain & LangChain Core** (`LCEL`, `ChatPromptTemplate`, `Runnable`)
- **langchain-google-genai** & **google-genai** (Google Gemini API)
- **Pydantic v2** (strict schemas, `model_validator`, JSON Schema generation)
- **FastAPI** + **Uvicorn** (REST API layer)
- **fpdf2** (PDF report generation)
- **Tenacity** (exponential backoff with jitter for transient API failures)
- **React 18** + **Vite** + **Tailwind CSS** (interactive frontend)
- **Recharts** (data visualization)
- **Lucide React** (icons)
- **Pytest** (119 automated tests)

---

## Quick Start

### 1. Backend Setup

```bash
cd PromptIQ
python -m venv .venv

# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure API Key

```bash
cp .env.example .env
# Edit .env and set GOOGLE_API_KEY=<your_key>
```

### 3. Run Tests (119 tests, no API key required)

```bash
python -m pytest
```

### 4. Start the Web Application

**Terminal 1 — Backend (FastAPI):**
```bash
cd PromptIQ
.\.venv\Scripts\python.exe -m uvicorn api_server:app --host 127.0.0.1 --port 8000
```

**Terminal 2 — Frontend (React/Vite dev server):**
```bash
cd PromptIQ/frontend
npm install      # first time only
npm run dev
```

Open **http://localhost:5173** in your browser.

### 5. CLI Mode (Optional)

```bash
python main.py --all --mock        # Offline mock mode
python main.py --all               # Live Gemini API mode
python main.py --task 1 --mock     # Single task
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Server health, model, cache stats |
| `GET` | `/api/tasks` | List all 3 tasks with status |
| `POST` | `/api/tasks/{id}/analyze` | Run analysis for one task |
| `POST` | `/api/tasks/analyze-all` | Run all 3 analyses |
| `GET` | `/api/reports` | Overview of completed reports |
| `GET` | `/api/reports/{id}?format=json\|md\|pdf` | Download report in format |

Request body for analyze endpoints:
```json
{
  "mock": true,           // Use deterministic mock (no API key needed)
  "user_context": "...",  // Optional supplemental context
  "no_cache": false       // Bypass response cache
}
```

---

## Download Formats

After running an analysis, reports can be downloaded in three formats:

- **JSON** — Full structured analysis with metrics
- **Markdown** — Formatted human-readable report
- **PDF** — Professional branded document with sections, callouts, and metadata

---

## Testing

Run the full automated test suite (119 tests):

```bash
python -m pytest -v
```

The test suite verifies:

- **API endpoints** (71 tests): Health, tasks, analyze (mock & live), reports (JSON/MD/PDF), rate limiting, security headers, injection protection, 404s, safety invariants
- **Pydantic v2 validation**: Exact-5 medical advantages/disadvantages, exact-5 quantum dimensions, safety invariants
- **Security controls**: Input validation, injection heuristics, secret masking, output leak detection
- **Tenacity retries**: Transient failure retries, permanent failure fast-fail
- **Fail-closed behavior**: Live failures never silently substitute mock output
- **End-to-end**: Report generation, CLI behavior, concurrency, caching

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `GOOGLE_API_KEY` | — | Primary Gemini API key |
| `GEMINI_API_KEY` | — | Fallback Gemini API key |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Model identifier |
| `ALLOWED_ORIGINS` | `localhost:5173,127.0.0.1:5173` | CORS origins |
| `API_RATE_LIMIT_RPM` | `30` | Per-IP rate limit (requests/min) |
| `API_HOST` | `127.0.0.1` | FastAPI host |
| `API_PORT` | `8000` | FastAPI port |

---

## Security

- **Defense-in-Depth Input Validation:** Inputs are checked for type, null bytes, control characters, and maximum length.
- **Prompt Injection Heuristics:** Regex detection screens common override, extraction, delimiter-breakout, and code-execution lures, combined with trusted-system vs. delimited `<untrusted_user_input>` separation and strict JSON-schema output constraints.
- **Secret Protection:** API keys stored in `SecretStr`, masked in logs and exceptions, never committed.
- **Rate Limiting:** Sliding-window per-IP rate limiter on analysis endpoints.
- **Security Headers:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control: no-store`.

---

## Limitations

- **Live API Key Required for Live Inference:** Without a configured API key, only `--mock` execution and tests run; live mode will intentionally fail with `ConfigurationError`.
- **Model Availability Depends on Account Tier:** Use `python main.py --check-model` to verify.
- **Heuristic Injection Limits:** Novel adversarial phrasing not matching known patterns can still reach the model, which is why strict schema enforcement and output validation remain essential backstops.
