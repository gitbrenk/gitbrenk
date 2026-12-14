# Global conventions for all projects

Defaults for building apps. A project's own CLAUDE.md, README or config wins where it differs.

## Working style
- Read the existing code and config before changing anything; follow the patterns already there.
- Make small, focused changes. Don't refactor or add dependencies unasked.
- Prefer the simplest thing that works. No speculative abstractions.
- After a change, run the relevant lint, type check and tests, and report the results honestly.
- Ask before destructive or hard-to-undo actions (deleting data, force pushes, prod changes).

## Always use the latest APIs
- Use the latest stable versions of languages, frameworks, libraries and SDKs (e.g. `uv add <pkg>` / `pnpm add <pkg>` without pinning old versions).
- Check the current official docs before writing code against an API; don't rely on memory, which may be out of date.
- Never use deprecated or legacy APIs and patterns (e.g. Next.js Pages Router, Pydantic v1, SQLAlchemy 1.x query style). If existing code uses them, point it out.
- For AI APIs, use the newest model IDs and current SDK methods.
- If the latest version has breaking changes that affect the project, say so before upgrading.

## Stack defaults (for new projects)
- Frontend: Next.js (App Router) + TypeScript (strict) + Tailwind CSS.
- Backend: Python 3.12+ with FastAPI, Pydantic v2, SQLAlchemy 2 / SQLModel + Alembic.
- Database: PostgreSQL (SQLite only for prototypes).
- Containers: Docker + docker compose.
- AI features: Anthropic API with the latest Claude models; keep model IDs in config, not hard-coded.

## Project structure
```
project/
  frontend/          # Next.js app
  backend/           # FastAPI app
    app/
      main.py
      api/           # routers
      models/        # DB models
      schemas/       # Pydantic schemas
      services/      # business logic
    tests/
    pyproject.toml
  docs/              # planning and design docs (PLAN.md, ARCHITECTURE.md, decisions)
  docker-compose.yml
  .env.example
  README.md
```

## Docs
- Keep project documents in `docs/`, e.g. `docs/PLAN.md` for the current plan.
- Before starting larger work, check `docs/` for an existing plan and follow it; update it when the plan changes.
- Keep `README.md` at the root for setup and run instructions.

## Python (uv)
- Use uv for everything. Never use bare pip, conda, poetry or manual venvs.
- `uv init`, `uv add <pkg>`, `uv add --dev <pkg>`, `uv sync`, `uv run <cmd>`.
- Commit `pyproject.toml` and `uv.lock`; never commit `.venv/`.
- Run tools through uv: `uv run pytest`, `uv run ruff check .`, `uv run uvicorn app.main:app --reload`.
- Lint and format with ruff (`ruff check --fix`, `ruff format`). Type hints on all public functions; check with mypy or pyright.
- Use async endpoints for I/O; keep business logic out of route handlers.

## Frontend (Next.js / TypeScript)
- Use the package manager the lockfile shows (pnpm preferred for new projects). Don't mix managers.
- Server Components by default; add `"use client"` only when needed.
- No `any`. Validate external data with zod.
- ESLint + Prettier. Run `lint` and `tsc --noEmit` before finishing.
- Only `NEXT_PUBLIC_*` env vars reach the browser. Never put secrets in them.

## Testing
- Backend: pytest (+ httpx `AsyncClient` for API tests).
- Frontend: Vitest + React Testing Library for units, Playwright for end-to-end.
- Add or update tests with every behavior change. Fix failing tests; never skip or delete them to get green.

## Docker
- Multi-stage Dockerfiles, slim base images, non-root user, `.dockerignore` present.
- Python images install with uv (`uv sync --frozen --no-dev`).
- `docker compose up --build` should start the whole stack locally.
- Config comes from env vars; don't bake secrets into images.

## Secrets and config
- Secrets live in `.env`, which is always gitignored. Keep an up-to-date `.env.example` with placeholder values.
- Never commit, log or print secrets or API keys.
- Read config through one settings module (pydantic-settings on the backend).

## Git and GitHub
- Never commit straight to `main`. Work on a branch (`feat/...`, `fix/...`, `chore/...`) and open a pull request.
- Small commits with clear messages in Conventional Commits style (`feat: add login`).
- Check `git status` before committing; don't commit generated files, `.env`, `node_modules/` or `.venv/`.
- New projects get their own repo; don't add them to an existing unrelated repo.
- Never use Github CI workflows

## Windows notes
- My machine is Windows. Give PowerShell commands when commands are for me to run, and use forward slashes or `pathlib` in code.
