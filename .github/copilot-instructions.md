# Copilot Workspace Instructions

## Development Checklist (mandatory)

Run before every commit:

1. `uv run ruff check .` — lint passes
2. `uv run pytest` — tests pass
3. No unused variables or imports

## Project Overview

**Pura Vida Bingo** — Costa Rican-themed Social Bingo game (FastAPI + Jinja2 + HTMX). Pure game logic in `game_logic.py`; state mutations only in `GameSession` (`game_service.py`); Pydantic models with `frozen=True`; HTMX partial updates — no full-page reloads.

## Conventions

- **Package manager**: `uv` only — never `pip`
- **Python**: 3.13+ · snake_case · type hints
- **Styling**: Custom CSS utilities in `app/static/css/app.css`. See [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
- **Testing**: `pytest` + `httpx.TestClient` for API; pure unit tests for game logic
- **No Simple Browser**: HTMX requires a full browser — use `uv run uvicorn app.main:app --reload --port 8000`

## Design Guide

### Theme: Costa Rica — "Pura Vida"

The visual identity is built around the **Costa Rican flag** (blue, white, red) with cultural iconography. All decorative elements use emoji — no external images.

### Color Palette (CSS variables in `:root`)

| Token | Hex | Usage |
|---|---|---|
| `--cr-blue` | `#002B7F` | Headers, free space cell, primary brand |
| `--cr-red` | `#CE1126` | CTA buttons, marked cells, accents |
| `--cr-gold` | `#D4A017` | Winning cells, bingo indicator, celebration |
| `--cr-cream` | `#FFF8EE` | Page backgrounds, unmarked cells |
| `--cr-brown` | `#5C3D2E` | Body text color |
| `--cr-green` | `#2D6A4F` | Ox cart stripe accent |

### Typography

- **Headings**: `Dela Gothic One` (Google Fonts) — via `.font-display`
- **Body**: `DM Sans` (Google Fonts) — set on `body`
- Never use generic fonts (Inter, Arial, system-ui alone)

### Key CSS Classes

| Class | Purpose |
|---|---|
| `.bg-tropical` | Warm cream background with subtle radial gradients |
| `.bg-flag` | Full Costa Rican flag horizontal stripe gradient |
| `.flag-stripe` | Thin 6px decorative flag band (horizontal) |
| `.oxcart-tile` | Board cell — cream fill, subtle border, press animation |
| `.oxcart-tile-marked` | Marked cell — red tint gradient |
| `.oxcart-tile-winning` | Winning cell — gold gradient with glow |
| `.oxcart-tile-free` | Free space — CR blue background |
| `.card-oxcart` | Card with rainbow ox cart stripe top border |
| `.btn-primary` | CR red button with shadow and press effect |
| `.btn-ghost` | Transparent ghost button for secondary actions |
| `.text-shimmer` | Gold gradient text with shimmer animation |

### Animations

- `animate-slide-up` — page entrance, staggered board cells (use `.delay-1` through `.delay-25`)
- `animate-float` — gentle floating for decorative emoji
- `animate-celebrate` — bounce-rotate for bingo modal
- `animate-bounce-in` — elastic entrance
- `animate-fade-in` — overlay fade

### Iconography (emoji only)

🦜 Toucan (mascot), 🦥 Sloth, 🦋 Morpho butterfly, 🌺 Guaria Morada orchid, 🌋 Volcano, ☕ Coffee, 🐂 Ox cart, 🇨🇷 Flag

### Bilingual Flavor

UI uses Spanish phrases for personality: "¡Pura Vida!", "¡Empezar!", "← Volver", "¡Seguir Jugando!", "¡BINGO!". Bingo questions remain in English for accessibility.
