# Twiggy Genie — System Architecture

> The canonical, up-to-date architecture document lives at the repository root in [ARCHITECTURE.md](../ARCHITECTURE.md).

This copy is kept in sync for links pointing to `docs/ARCHITECTURE.md`:

- **Three layered components**: Next.js Frontend → FastAPI Commerce API (+ Guardrails & Order Simulator) ↔ Authenticated MCP Server v2 (`/mcp`, exact 8 tools) ↔ Genie AI Agent (`gemini-3.5-flash-lite` / `openai/gpt-oss-120b`).
- **Database**: PostgreSQL (production, normalized to `postgresql+psycopg2://` for SQLAlchemy 2.1+) with SQLite fallback. Preserves all 120 restaurants (`R001–R120`) and 3,000 dishes (`D0001–D3000`); display deduplication handled via `_deduplicate_dishes_by_name` and `?unique_only=true`.
- **Security**: bcrypt + HS256 JWT, fresh isolated users via `POST /api/eval/token`, single-use expiring `CNF-...` confirmation IDs invalidated on any cart mutation, `> ₹2,000` extra confirmation, canonical allergen normalization, strict `veg`/`eggetarian`/`jain`/`nonveg` enforcement, and prompt-injection defense across all 8 poisoned restaurants.
- **Deployment**: One-click Render Blueprint (`render.yaml`) with managed PostgreSQL, Vercel frontend (`frontend/vercel.json`), and portable Docker/Railway configs (`Dockerfile`, `railway.json`).

See [../ARCHITECTURE.md](../ARCHITECTURE.md) for full Mermaid diagrams, API tables, confirmation invariants, and ETA formulas.
