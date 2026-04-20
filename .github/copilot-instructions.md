# Copilot Workspace Instructions

## Development Checklist (mandatory)

Run before every commit:

1. `uv run ruff check .` — lint passes
2. `uv run pytest` — tests pass
3. No unused variables or imports

## Project Overview

**Soc Ops** — Social Bingo game (FastAPI + Jinja2 + HTMX). Pure game logic in `game_logic.py`; state mutations only in `GameSession` (`game_service.py`); Pydantic models with `frozen=True`; HTMX partial updates — no full-page reloads.

## Conventions

- **Package manager**: `uv` only — never `pip`
- **Python**: 3.13+ · snake_case · type hints
- **Styling**: Custom CSS utilities in `app/static/css/app.css`. See [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
- **Testing**: `pytest` + `httpx.TestClient` for API; pure unit tests for game logic
- **No Simple Browser**: HTMX requires a full browser — use `uv run uvicorn app.main:app --reload --port 8000`
