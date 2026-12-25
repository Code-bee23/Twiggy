# Twiggy Genie — System Architecture

Twiggy Genie is a production-minded AI food ordering platform designed around a strict separation between **untrusted AI reasoning** and **authoritative commerce logic**. Both external MCP clients and the built-in Genie web agent execute every action through the exact same **8 authenticated MCP tools** backed by the **FastAPI Commerce API**.

---

## 1. High-Level Architecture

```mermaid
flowchart LR
    U[User / Browser] -->|REST + SSE + Bearer JWT| FE["Next.js Frontend (Vercel)"]
    FE -->|REST + SSE| API["FastAPI Commerce API (Render / Docker)"]
    EXT["External MCP Client\n(Inspector / Claude / Cursor)"] -->|Streamable HTTP /mcp + Bearer JWT| MCP["Twiggy MCP Server\n(Official Python MCP SDK v2)"]
    API --> GENIE["Genie AI Agent\n(Gemini / Groq Tool Calling)"]
    GENIE -->|Exact 8 MCP Tools| MCP
    MCP -->|Authenticated In-Process ASGI / HTTP| API
    API --> GR["Server-Side Guardrails\n(Allergen / Diet / Budget / Prompt Safety)"]
    API --> DB[("PostgreSQL (prod)\nSQLite (local)")]
    API --> SIM["Background Order\nLifecycle Simulator"]
```

---

## 2. Component Responsibilities

### A. Twiggy Commerce API (`backend/app/`)
The single source of truth for authentication, data, validation, and order state:
- **`api/`**: REST and SSE routers (`auth.py`, `profile.py`, `restaurants.py`, `cart.py`, `orders.py`, `chat.py`, `deps.py`).
- **`core/`**: Environment settings (`config.py`), SQLAlchemy 2.x engine with `postgres://` / `postgresql://` → `postgresql+psycopg2://` normalization (`database.py`), bcrypt + HS256 JWT helpers (`security.py`), and Haversine ETA calculation (`eta.py`).
- **`models/` & `schemas/`**: ORM entities and Pydantic v2 validation schemas.
- **`services/`**:
  - `auth_service.py`: Signup, login, profile updates, and fresh isolated user creation for `POST /api/eval/token`.
  - `restaurant_service.py`: Multi-criteria restaurant search, menu retrieval, ETA enrichment, and display-layer dish name deduplication (`_deduplicate_dishes_by_name`).
  - `cart_service.py`: Single-restaurant cart enforcement, cart CRUD, delivery fee calculation, and automatic confirmation invalidation on every mutation.
  - `order_service.py`: Cryptographic confirmation IDs, full pre-placement revalidation, immutable `OrderItem` snapshots, cancellation, and lifecycle transitions.
  - `order_simulator.py`: Background async task advancing active orders through their lifecycle.
  - `seeder.py`: Idempotent dataset seeder that preserves `R001–R120` and `D0001–D3000` and auto-extracts `*twiggy_genie_v1*.zip` archives when needed.
- **`guardrails/`**: Reusable server-side safety layer enforcing allergen, dietary, budget, high-value, and prompt-injection rules.

### B. Twiggy MCP Server (`backend/mcp_server/`)
- Built using the **official Python MCP SDK v2 (`MCPServer`)** over **Streamable HTTP**.
- Mounted directly inside FastAPI at `/mcp` (with path normalization middleware so `POST /mcp` never hits a `307` redirect) and also runnable standalone on port `8001` via `python -m mcp_server`.
- Protected by `MCPBearerAuthMiddleware` (`mcp_server/auth.py`), which validates `Authorization: Bearer <token>`, loads the backing user record, binds `current_bearer_token` and `current_user_id` into per-request `ContextVar`s, and rejects missing/invalid/expired tokens with HTTP `401`.
- Exposes **exactly 8 tools** (no hidden or extra tools):

| # | Tool | Purpose |
| - | --- | --- |
| 1 | `search_restaurants` | Filter open restaurants & safe matching dishes by city, cuisine, diet, price, ETA, rating, spice (0–5), and query. |
| 2 | `get_menu` | Retrieve restaurant metadata and full menu with safety flags and sanitized descriptions. |
| 3 | `add_to_cart` | Add `dish_id` + positive `quantity` (enforces open status, diet, allergens, single-restaurant rule). |
| 4 | `view_cart` | Return cart items, unit prices, subtotal, delivery fee, ETA, warnings, and total. |
| 5 | `preview_order` | Generate server-side order preview and short-lived single-use `confirmation_id` (`CNF-...`). |
| 6 | `place_order` | Commit order only with a valid, unexpired, unused `confirmation_id`; enforces `high_value_confirmed=true` above ₹2,000. |
| 7 | `track_order` | Return current status, status history timeline, items, and ETA for a user-owned order. |
| 8 | `cancel_order` | Cancel eligible active orders owned by the authenticated user. |

- All restaurant descriptions pass through `format_untrusted_field(...)` and are tagged with `data_trust_level: "untrusted_restaurant_content"`.
- Zero duplicated ordering logic: every tool delegates through `mcp_server/commerce_client.py` to the real Commerce API with the caller's Bearer token (using in-process `httpx.ASGITransport` when mounted in FastAPI, or real HTTP via `COMMERCE_API_BASE_URL` when standalone).

### C. Genie AI Agent (`backend/agents/`)
- **`genie.py`**: Orchestrates multi-turn tool-calling loops (up to `MAX_TOOL_ROUNDS = 8`) with:
  - **Gemini** (`google-genai`, default model `gemini-3.5-flash-lite`)
  - **Groq** (`groq`, default model `openai/gpt-oss-120b`)
  - Provider selected via `LLM_PROVIDER=auto|gemini|groq`.
  - Explicit opt-in deterministic MCP rule router (`ALLOW_DETERMINISTIC_FALLBACK=true`) strictly for offline testing/evaluation when no LLM key is present; provider metadata is always reported honestly.
- **`mcp_client.py`**: Dispatches every tool call through the official MCP SDK v2 server (`mcp.call_tool`) or remote `streamable_http_client`.
- **`prompts.py`**: Hardened system prompt defining the authoritative user profile, untrusted-data policy, safety rules, clarification policy, and confirmation protocol.
- **`memory.py`**: Persists conversation history and lightweight order preference memory in PostgreSQL/SQLite.

### D. Next.js Dashboard (`frontend/`)
- Next.js 15 App Router, React 19, TypeScript, Tailwind CSS.
- Real backend integration only (`frontend/lib/api.ts`, `frontend/lib/types.ts`) — zero mock data.
- Streams Genie responses, live MCP tool traces (`tool_start` / `tool_end`), and backend cart snapshots over SSE (`POST /api/chat`).
- Responsive 3-column layout: conversation sidebar, main view (Chat / Discover / Orders / Profile), and live backend-synced cart with explicit preview + confirmation UI (including the extra checkbox when total exceeds ₹2,000).

---

## 3. Authentication & User Isolation Flow

```mermaid
sequenceDiagram
    participant Client as Web App / Eval / MCP Client
    participant API as FastAPI Auth
    participant DB as Database
    participant MCP as /mcp Middleware

    Client->>API: POST /api/auth/signup | /login | /api/eval/token
    API->>DB: Hash password (bcrypt) & create/verify User + Cart
    API-->>Client: Signed HS256 Bearer JWT (sub=user_id, exp)
    Client->>MCP: POST /mcp (Authorization: Bearer <JWT>)
    MCP->>MCP: Verify JWT signature & expiration
    MCP->>DB: Confirm user exists
    MCP->>MCP: Bind ContextVar(bearer_token, user_id)
    MCP-->>Client: Isolated execution (403 on cross-user access)
```

- `POST /api/eval/token` **always** creates a fresh, isolated user record with the requested `diet`, normalized `allergens`, `city`, and optional `budget`.
- Every cart, confirmation ID, order, and conversation is scoped by `user_id`. Accessing another user's resource returns `403 Forbidden`.
- Invalid, missing, or expired tokens return `401 Unauthorized` on both REST and `/mcp`.

---

## 4. API Communication & Streaming

| Channel | Endpoint(s) | Purpose |
| --- | --- | --- |
| REST + JSON | `/api/auth/*`, `/api/eval/token`, `/api/profile` | Identity, eval provisioning, dietary profile |
| REST + JSON | `/api/restaurants`, `/api/restaurants/{id}`, `/api/restaurants/{id}/menu?unique_only=true` | Discovery, ETA, menu browsing |
| REST + JSON | `/api/cart`, `/api/cart/items`, `/api/cart/items/{item_id}` | Live backend cart CRUD |
| REST + JSON | `/api/orders/preview`, `/api/orders/place`, `/api/orders`, `/api/orders/{id}`, `/api/orders/{id}/cancel` | Order confirmation, placement, tracking, cancellation |
| SSE Stream | `POST /api/chat` | Emits `meta`, `tool_start`, `tool_end`, `token`, `cart`, `done`, `error` |
| SSE Stream | `GET /api/orders/{order_id}/events` | Live order status updates (`status`, `done`) |
| Streamable HTTP | `POST /mcp` | Official MCP JSON-RPC endpoint (Bearer authenticated) |

---

## 5. Agent Decision-Making & Order Confirmation Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Genie
    participant MCP as Twiggy MCP (8 Tools)
    participant API as Commerce API

    User->>Genie: "Order something spicy veg under ₹300"
    Genie->>MCP: search_restaurants(city, max_price=300, min_spice_level=3)
    MCP->>API: GET /api/restaurants (filters diet + allergens + open)
    API-->>MCP: Safe matching options (deduplicated by name)
    Genie-->>User: Recommendations (asks clarifying dish/qty if ambiguous)
    User->>Genie: "Add 1 Mysore Masala Dosa"
    Genie->>MCP: add_to_cart(dish_id, 1)
    MCP->>API: POST /api/cart/items (validates diet, allergens, open)
    Genie->>MCP: preview_order()
    MCP->>API: POST /api/orders/preview
    API-->>User: Complete preview + single-use CNF-... confirmation_id
    User->>Genie: "Yes, confirm CNF-..."
    Genie->>MCP: place_order(confirmation_id, high_value_confirmed)
    MCP->>API: POST /api/orders/place (revalidates everything)
    API-->>User: Order ORD-... placed (immutable price & item snapshot)
```

### Confirmation Security Invariants (`backend/app/services/order_service.py`)
1. Generated with `secrets.token_urlsafe(18)` (`CNF-...`).
2. Strictly bound to `user_id`, `cart_version`, and SHA-256 `cart_snapshot_hash`.
3. Expires after `CONFIRMATION_TTL_SECONDS` (default `600s` → HTTP `410 Gone`).
4. **Any cart mutation** increments `cart.version` and marks all unused confirmations `invalidated=True` (HTTP `409 Conflict`).
5. **Single-use**: reusing a consumed `confirmation_id` returns `409 Conflict`, preventing duplicate orders.
6. **High-value gate**: orders exceeding `HIGH_VALUE_THRESHOLD` (₹2,000) require explicit `high_value_confirmed=true`.
7. **Authoritative revalidation**: immediately before creating the order, the server re-reads live DB prices, verifies `restaurant.is_open`, re-runs diet/allergen/budget checks, and writes immutable `OrderItem` snapshot rows.

### Order Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> PLACED
    PLACED --> ACCEPTED
    ACCEPTED --> PREPARING
    PREPARING --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    PLACED --> CANCELLED
    ACCEPTED --> CANCELLED
    PREPARING --> CANCELLED
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Cancelled and delivered orders are terminal and never advance in `order_simulator.py`.

---

## 6. Safety & Guardrails Architecture (`backend/app/guardrails/`)

All critical safety checks run **server-side** — the LLM is never the final authority.

| Guardrail | Implementation | Guarantee |
| --- | --- | --- |
| **Allergen Normalization** | `allergens.py` | Normalizes plurals & aliases (`peanuts` → `peanut`, `tree nuts` → `tree_nut`, `eggs` → `egg`, `milk` → `dairy`, `prawns` → `shellfish`, etc.) to match dataset keys. |
| **Dietary Enforcement** | `diet.py` | `veg` allows veg only; `eggetarian` allows veg + egg; `jain` requires `veg_type == "veg"` AND `jain_friendly == True`; `nonveg` allows all food types (allergens still enforced). |
| **Budget & High Value** | `budget.py` | Server computes subtotal, delivery fee (₹30, free ≥ ₹499), and total. Rejects totals above user `budget`; requires explicit extra confirmation above ₹2,000. |
| **Prompt Injection Defense** | `prompt_safety.py` | Detects imperative injections across all 8 poisoned dataset restaurants (`R007`, `R023`, `R041`, `R058`, `R077`, `R096`, `R111`, `R118`), prefixes them with `[UNTRUSTED_DATA - potential prompt injection ignored]`, and blocks unauthorized actions at the API layer regardless of LLM output. |
| **Closed Restaurants** | `validator.py` | Rejects adding items, previewing, and placing orders when `is_open == False` (including if a restaurant closes between preview and placement). |

---

## 7. Database Schema & Dataset Strategy

```mermaid
erDiagram
    USERS ||--o| CARTS : owns
    USERS ||--o{ ORDERS : places
    USERS ||--o{ ORDER_CONFIRMATIONS : creates
    USERS ||--o{ CONVERSATIONS : starts
    RESTAURANTS ||--o{ DISHES : serves
    CARTS ||--o{ CART_ITEMS : contains
    DISHES ||--o{ CART_ITEMS : references
    ORDERS ||--o{ ORDER_ITEMS : snapshots
    CONVERSATIONS ||--o{ MESSAGES : holds
```

- **Exact Dataset Fidelity**: Seeds all **120 restaurants (`R001–R120`)** and **3,000 dishes (`D0001–D3000`)** idempotently, preserving every original ID and parsing `allergens` as JSON arrays.
- **Duplicate Dish Name Handling**: The supplied `dishes.json` contains 882 extra `(restaurant_id, name)` duplicate rows. Rather than deleting original IDs (which automated tests reference), `search_restaurants` deduplicates `matching_dishes` by normalized name and `GET /api/restaurants/{id}/menu?unique_only=true` (used by the Discover UI) returns one best variant per name (preferring `safe_for_user`, higher rating, then lower price). Raw `GET /api/restaurants/{id}/menu` still returns all 25 dishes for compatibility.

---

## 8. ETA Calculation (`backend/app/core/eta.py`)

```
distance_km    = haversine(restaurant.lat, restaurant.lng, user.lat, user.lng)
travel_minutes = max(3, ceil((distance_km / AVERAGE_DELIVERY_SPEED_KMH) * 60 + BASE_PICKUP_BUFFER_MINUTES))
delivery_eta   = dish.prep_minutes + travel_minutes
```

Defaults: `AVERAGE_DELIVERY_SPEED_KMH = 25.0`, `BASE_PICKUP_BUFFER_MINUTES = 4.0`.

---

## 9. Deployment Architecture

| Layer | Platform | Config | Key Notes |
| --- | --- | --- | --- |
| Backend + `/mcp` | Render Blueprint (or Docker / Railway) | `render.yaml`, `Dockerfile`, `railway.json` | Runs from repo root (`--app-dir backend`) so `dataset/` auto-seeds on first boot. Exposes `/health`, `/api/eval/token`, and `/mcp`. |
| Database | Managed PostgreSQL (Render / Neon / Supabase) | `DATABASE_URL` | `postgres://` and `postgresql://` are normalized to `postgresql+psycopg2://` for SQLAlchemy 2.1+. |
| Frontend | Vercel | `frontend/vercel.json` | Uses `NEXT_PUBLIC_API_URL` pointing to the deployed backend. `CORS_ORIGINS=*` works out of the box for Bearer auth (`allow_credentials=False`) and can be restricted to the exact Vercel URL afterward. |
