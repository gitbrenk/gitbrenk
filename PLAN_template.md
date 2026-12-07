# [Project Name] — [One-line Tagline]

## Project Specification

<!--
HOW TO USE THIS TEMPLATE
- Copy this file into your new project as `planning/PLAN.md`.
- Replace every [placeholder] and delete these guidance comments as you go.
- Delete sections that don't apply (e.g. no database? remove section 7).
- The "Example default" lines are reusable choices from earlier projects. Keep them or swap them out.
- This file is the shared contract: you, Claude Code, and any agents should all read it before coding.
-->

## 1. Vision

<!-- 2–4 sentences: what it is, who it's for, and what makes it worth building. Describe the "feel" in one line. -->

[Project Name] is a [kind of app] that [core thing it does] for [who]. It [key differentiator, e.g. "uses an LLM assistant to ..."]. It looks and feels like [reference product or style].

<!-- Optional: why this project exists (learning goal, portfolio piece, work tool) and how it's being built. -->

Purpose: [e.g. "Learning project to practise FastAPI + LLM tool use"].

## 2. User Experience

### First Launch

<!-- What does the user do to start it, and what do they see in the first 5 seconds? Aim for zero setup. -->

The user runs [a single command / start script]. A browser opens to `http://localhost:8000`. [No login / login required]. They immediately see:

- [Main screen element 1, with sensible default data]
- [Main screen element 2]
- [The overall look, e.g. "a clean dark dashboard"]
- [The AI assistant, if any, ready to help]

### What the User Can Do

<!-- One bullet per feature, phrased as an action. Bold the action, then one line of detail. Keep scope small for v1. -->

- **[Action 1]** — [detail]
- **[Action 2]** — [detail]
- **[Action 3]** — [detail]
- **Chat with the AI assistant** — [what it can answer, and what actions it can take for the user]

### Out of Scope (v1)

<!-- Saying what you WON'T build is the easiest way to keep a project finishable. -->

- [e.g. User accounts / auth]
- [e.g. Mobile layout]
- [e.g. Real payments, real external side effects]

### Visual Design

- **Theme**: [dark / light], backgrounds around `[#hex]`
- **Layout**: [e.g. data-dense dashboard / simple single column / sidebar + main]
- **Feedback cues**: [e.g. loading spinners, status dot for connection, highlight on change]
- **Responsive**: [desktop-first / mobile-first]

### Color Scheme

- Primary: `[#hex]`
- Secondary: `[#hex]`
- Accent: `[#hex]`

## 3. Architecture Overview

### [Single Container, Single Port]

<!-- Draw the shape of the system. A text box diagram is enough. -->

```
┌─────────────────────────────────────────────────┐
│  [Docker Container / Local process] (port 8000) │
│                                                 │
│  FastAPI (Python/uv)                            │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   [SSE streaming, optional]  │
│  └── /*              Static frontend files      │
│                                                 │
│  SQLite database ([volume-mounted] file)        │
│  [Background task, if any]                      │
└─────────────────────────────────────────────────┘
```

- **Frontend**: [Example default: static HTML/JS or a Next.js static export, served by FastAPI. Simplest option for learning: Streamlit, which replaces the separate frontend entirely.]
- **Backend**: [Example default: FastAPI (Python 3.12), managed as a `uv` project]
- **Database**: [Example default: SQLite, single file at `db/[project].db`]
- **Real-time data**: [None / polling / SSE / WebSockets]
- **AI integration**: [Example default: Anthropic Python SDK, Claude model, structured JSON output or tool use]
- **External data**: [Example default: built-in mock/simulator by default; real API only if a key is set]

### Why These Choices

<!-- Record each important decision and WHY. Future-you (and Claude) will thank you when tempted to change it. -->

| Decision | Rationale |
|---|---|
| [Single process / container] | One command to run; no orchestration |
| [SQLite over Postgres] | Single user, zero config, file lives in the repo folder |
| [uv for Python] | Fast installs, reproducible lockfile |
| [Static frontend served by backend] | One origin, one port, no CORS setup |
| [Mock mode for LLM / external APIs] | Develop and test without keys or cost |
| [Your decision] | [Your reason] |

---

## 4. Directory Structure

<!-- Show the top-level layout and a one-line purpose for each folder. -->

```
[project]/
├── frontend/                 # [UI code, or remove if using Streamlit]
├── backend/                  # FastAPI uv project (Python)
│   ├── app/                  # Routes, services, LLM code
│   ├── db/                   # Schema + seed logic
│   └── tests/                # pytest unit tests
├── planning/
│   └── PLAN.md               # This document
├── scripts/
│   ├── start_windows.ps1     # Start the app (Windows PowerShell)
│   ├── stop_windows.ps1      # Stop the app (Windows PowerShell)
│   ├── start_mac.sh          # Start the app (macOS/Linux, optional)
│   └── stop_mac.sh           # Stop the app (macOS/Linux, optional)
├── test/                     # [End-to-end tests, optional]
├── db/                       # Runtime data (SQLite file, gitignored)
│   └── .gitkeep
├── Dockerfile                # [Optional]
├── .env                      # Secrets (gitignored)
├── .env.example              # Committed list of variable names, no values
└── .gitignore
```

### Key Boundaries

<!-- Who owns what. Helps keep frontend and backend independent and makes it easy to give Claude focused tasks. -->

- **`frontend/`** knows nothing about Python; it only talks to `/api/*`.
- **`backend/`** owns all server logic: database, API routes, external data, LLM calls.
- **`backend/db/`** holds schema and seed data. The DB is created lazily on first run.
- **`db/`** is the runtime data folder. The database file is created here and is gitignored.
- **`planning/`** holds this plan and any other reference docs.
- **`test/`** holds end-to-end tests. Unit tests live inside `frontend/` and `backend/`.

---

## 5. Environment Variables

<!-- List every variable, mark required vs optional, and give a safe default. Commit this block as .env.example. -->

```bash
# Required: API key for the LLM
ANTHROPIC_API_KEY=your-key-here

# Optional: key for [external data API]. If empty, the built-in mock is used.
[EXTERNAL]_API_KEY=

# Optional: "true" returns fixed fake LLM responses (tests, no key, no cost)
LLM_MOCK=false
```

### Behavior

- If `[EXTERNAL]_API_KEY` is set → use the real [service]
- If it's empty → use the built-in [mock/simulator]
- If `LLM_MOCK=true` → return deterministic mock LLM responses
- The backend reads `.env` from the project root (e.g. with `python-dotenv`)

---

## 6. [Data Source / Integrations]

<!-- Where does the app's data come from? Rename this section to fit (e.g. "Market Data", "Documents", "Weather API").
     Delete it if the app has no external data. -->

### Two Implementations, One Interface

<!-- Reusable pattern: a mock and a real implementation behind the same interface, picked by env var.
     Everything downstream doesn't care which one is running. -->

- **Interface**: `[DataSource]` with methods like `[get_items()]`, `[get_latest(id)]`
- **Mock (default)**: [how it fakes realistic data, update rate]
- **Real ([Service name])**: [REST/WebSocket, rate limits, polling interval]

### Caching / Update Flow

- [e.g. A background task writes the latest values to an in-memory cache]
- [e.g. API routes and streams read from the cache, never call the service directly]

---

## 7. Database

### SQLite with Lazy Initialization

<!-- Reusable default: no migration step. On startup, create tables and seed data if the file or tables are missing. -->

On startup (or first request), the backend checks for `db/[project].db`. If it doesn't exist or tables are missing, it creates the schema and seeds default data.

### Schema

<!-- One block per table: name, purpose, columns with types. Tip: add `user_id` default "default" now so multi-user is easy later. -->

**[table_name]** — [purpose]
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `[column]` [TYPE] ([notes])
- `created_at` TEXT (ISO timestamp)

**[table_name]** — [purpose]
- `id` TEXT PRIMARY KEY (UUID)
- `[column]` [TYPE]
- [UNIQUE constraints, if any]

**chat_messages** — Conversation history with the LLM (keep if the app has chat)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `role` TEXT (`"user"` or `"assistant"`)
- `content` TEXT
- `actions` TEXT (JSON of actions the AI took; null for user messages)
- `created_at` TEXT (ISO timestamp)

### Default Seed Data

- [e.g. One default user profile]
- [e.g. A few sample records so the UI isn't empty on first launch]

---

## 8. API Endpoints

<!-- One table per area. Include method, path, and a short description with the request body shape. -->

### [Area 1]
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/[resource]` | [List items] |
| POST | `/api/[resource]` | [Create item: `{field1, field2}`] |
| DELETE | `/api/[resource]/{id}` | [Delete item] |

### Chat
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/chat` | Send a message, get back JSON (message + actions taken) |

### System
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check |

---

## 9. LLM Integration

<!-- Name the provider, SDK and model. Look up the current model name before you start; they change often. -->

- **Provider / SDK**: [Example default: Anthropic Python SDK (`anthropic`)]
- **Model**: [e.g. a current Claude Sonnet model]
- **Key**: `ANTHROPIC_API_KEY` in `.env`
- **Output style**: [structured JSON / tool use / plain text]

### How It Works

When the user sends a chat message, the backend:

1. Loads the app context the AI needs ([e.g. the user's current data])
2. Loads recent conversation history from `chat_messages`
3. Builds the prompt: system message + context + history + new message
4. Calls the LLM, asking for structured output
5. Parses the JSON response
6. Validates and runs any actions it asks for (same checks as manual actions)
7. Saves the message and actions to `chat_messages`
8. Returns the full JSON to the frontend [streaming: yes/no]

### Structured Output Schema

```json
{
  "message": "Conversational reply shown to the user",
  "[action_list]": [
    {"[field]": "[value]"}
  ]
}
```

- `message` (required): text shown to the user
- `[action_list]` (optional): actions to run; each goes through normal validation
- If an action fails validation, include the error so the AI can explain it

### Action Policy

<!-- Decide: does the AI act automatically, or ask first? Write down why. Auto-run is fine for fake/sandboxed data; ask first for anything real. -->

[Auto-execute / Confirm first], because [reason].

### System Prompt Guidance

The LLM is prompted as "[Assistant name], a [role]" and told to:
- [Behaviour 1]
- [Behaviour 2]
- Be concise
- Always reply with valid JSON matching the schema

### LLM Mock Mode

When `LLM_MOCK=true`, return fixed responses instead of calling the API. This gives:
- Free, fast, repeatable tests
- Development without an API key

---

## 10. Frontend Design

### Layout

<!-- List the UI pieces, not the component code. Let the builder choose the internal structure. -->

The frontend is a [single-page app / Streamlit app]. It should include:

- **Header** — [title, key numbers, status indicator]
- **[Main panel]** — [what it shows]
- **[Secondary panel]** — [what it shows]
- **[Input / action area]** — [form fields and buttons]
- **AI chat panel** — input box, scrolling history, loading indicator, actions shown inline

### Technical Notes

- All API calls go to the same origin (`/api/*`), so no CORS setup
- [Charting library, e.g. Recharts / Plotly]
- [Styling, e.g. Tailwind CSS / plain CSS / Streamlit theme]
- [Real-time: e.g. `EventSource` for SSE]

---

## 11. Docker & Deployment

<!-- Optional for learning projects: running locally with `uv run` is fine. Add Docker when you want one-command setup or to deploy. -->

### Running Locally (no Docker)

```powershell
# Windows PowerShell, from the backend folder
uv sync
uv run uvicorn app.main:app --reload --port 8000
```

### Dockerfile [optional]

```
Stage 1: [Node 20 slim — only if there is a JS frontend build]
  - npm install && npm run build

Stage 2: Python 3.12 slim
  - Install uv
  - Copy backend/, run uv sync
  - Copy frontend build output into static/
  - Expose port 8000
  - CMD: uvicorn serving the FastAPI app
```

### Data Persistence

```bash
docker run -v [project]-data:/app/db -p 8000:8000 --env-file .env [project]
```

### Start/Stop Scripts

- **`scripts/start_windows.ps1`**: builds if needed, runs the app, prints the URL, opens the browser
- **`scripts/stop_windows.ps1`**: stops the app, keeps the data
- [macOS/Linux `.sh` equivalents, optional]
- All scripts should be safe to run more than once

### Cloud Deployment [stretch goal]

[e.g. Render, Fly.io, AWS App Runner. Not part of v1.]

---

## 12. Testing Strategy

### Unit Tests

**Backend (pytest)**:
- [Core logic: e.g. calculations, validation, edge cases]
- [Data source: mock produces valid data, real API response parsing works]
- LLM: parsing handles valid and malformed responses; actions are validated
- API routes: correct status codes and response shapes

**Frontend [if separate]**:
- [Components render with mock data]
- [Key interactions update state correctly]

### End-to-End Tests [optional]

**Tool**: [e.g. Playwright]
**Environment**: run with `LLM_MOCK=true` for speed and repeatability

**Key Scenarios**:
- Fresh start: default data shows up
- [Main user action works end to end]
- [Second user action works end to end]
- AI chat (mocked): send a message, get a reply, action appears

---

## 13. Milestones

<!-- Optional but recommended: build in small steps that each run. Check them off as you go. -->

- [ ] 1. Backend skeleton: FastAPI app with `/api/health`
- [ ] 2. Database: schema, lazy init, seed data
- [ ] 3. Core API endpoints
- [ ] 4. Basic frontend that calls the API
- [ ] 5. LLM chat (mock mode first, then real)
- [ ] 6. Tests
- [ ] 7. Start/stop scripts or Docker
