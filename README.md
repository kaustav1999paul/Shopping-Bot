# Apple Store AI — Conversational Shopping Assistant (OpenAI SDK + MCP + Docker)

A full-stack, containerized **Apple Store** e-commerce web application with an on-demand **AI Shopping Specialist** powered by the **OpenAI SDK** (configured for **Google AI Studio / Gemini**), **Model Context Protocol (MCP)**, **PostgreSQL**, **FastAPI**, and **React + Tailwind CSS**.

---

## Quick Start (Install & Run Locally)

Anyone cloning this repository can run the entire stack (PostgreSQL, MCP Server, FastAPI Backend, and React Frontend) in **4 steps** using Docker.

### Prerequisites
- **Docker** & **Docker Compose** (Docker Desktop on macOS/Windows, or Docker Engine + Compose plugin on Linux)
- A **Google AI Studio API Key** ([get one here](https://aistudio.google.com/apikey))

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd "Shopping Bot"
```

### 2. Configure Environment Variables
Copy the example environment file and add your Google AI Studio API key:
```bash
cp .env.example .env
```
Open `.env` and set `GEMINI_API_KEY`:
```env
GEMINI_API_KEY=your_google_ai_studio_api_key_here
OPENAI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
LLM_MODEL=gemini-flash-lite-latest
```

### 3. Build and Start All Containers
```bash
docker compose up --build
```
On startup, the backend and MCP server automatically initialize the PostgreSQL schema and seed the **static Apple Store product catalog (24 products)** and demo user accounts.

### 4. Open the Application
- **Web Storefront & AI Assistant**: [http://localhost:3000](http://localhost:3000)
- **Backend API Health Check**: [http://localhost:8000/api/health](http://localhost:8000/api/health)
- **MCP Server (SSE)**: `http://localhost:8001/sse`

You can **Create Account** directly on the login screen (stored in PostgreSQL) or sign in with the seeded demo account:
- **Email**: `alice@example.com`
- **Password**: `password123`

> **Tip**: To stop all containers later, run `docker compose down`. To reset the database completely, run `docker compose down -v`.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend (React + Vite + Tailwind + Nginx :3000)"]
        StoreUI["Main Storefront (Catalog / Cart / Orders)"]
        ChatUI["Right-Side AI Specialist (SSE Thinking + GFM Markdown)"]
        AuthUI["Login & Register Screen (Bearer Token)"]
    end

    subgraph Backend["Backend API (FastAPI :8000)"]
        Auth["PBKDF2 Auth & HMAC Bearer Middleware"]
        DirectREST["Direct Cart & Order REST APIs"]
        ContextMgr["Context Manager (Sliding Window & Summarizer)"]
        Guardrails["Guardrails (Input Filter, User Scoping, Output Redaction)"]
        Orchestrator["OpenAI SDK Streaming Orchestrator"]
        MCPBridge["MCP Client Bridge (SSE)"]
    end

    subgraph MCP["MCP Service (FastMCP :8001)"]
        Tools["search_products · get_product_details · view_cart · add_to_cart · update_cart_item · create_order · get_order_history · cancel_order"]
    end

    subgraph DB["PostgreSQL 16 (:5432)"]
        Tables["users · products · carts · cart_items · orders · order_items · chat_sessions · chat_messages"]
    end

    StoreUI <-->|REST + Bearer Token| DirectREST
    ChatUI <-->|SSE Stream /api/chat/stream| Orchestrator
    AuthUI <-->|/api/auth/*| Auth
    DirectREST <--> DB
    Orchestrator --> Guardrails --> ContextMgr
    Orchestrator <-->|OpenAI SDK + thinking_config| Gemini["Google AI Studio (Gemini)"]
    Orchestrator <-->|JSON-RPC over SSE| MCPBridge
    MCPBridge <--> Tools <-->|Async SQLAlchemy| DB
```

### Decoupled Storefront + On-Demand Assistant
- **Main Storefront (Left/Center)**: Browse the Apple Store catalog by category or search, add items directly to your cart, adjust quantities, and place orders via fast REST endpoints without polluting your chat history.
- **On-Demand AI Specialist (Right)**: Ask the assistant to search/compare Apple products, check your cart total, place an order for items currently in your cart (with a mandatory confirmation step), or view/cancel past orders. Any action performed by the assistant automatically refreshes the storefront UI.

---

## Static Apple Store Catalog (24 Products)

Every fresh clone automatically seeds the exact same static catalog of Apple products from the last ~3 years across **6 categories** in [`shared/db/seed.py`](shared/db/seed.py):

| Category | Products Included |
| :--- | :--- |
| **iPhone** | iPhone 16 Pro Max (256GB), iPhone 16 Pro (128GB), iPhone 16 (128GB), iPhone 15 Pro (128GB), iPhone 15 (128GB) |
| **Mac** | MacBook Pro 16" (M4 Max), MacBook Pro 14" (M4), MacBook Air 15" (M3), MacBook Air 13" (M3), iMac 24" (M4), Mac mini (M4) |
| **iPad** | iPad Pro 13" (M4), iPad Air 11" (M2), iPad mini (A17 Pro) |
| **Apple Watch** | Apple Watch Ultra 2 (49mm Titanium), Apple Watch Series 10 (46mm), Apple Watch SE (2nd Gen, 40mm) |
| **AirPods & Audio** | AirPods Pro (2nd Gen, USB-C), AirPods Max (USB-C), AirPods 4 with ANC, HomePod (2nd Gen) |
| **Accessories** | Apple Pencil Pro, Magic Keyboard for iPad Pro 13" (M4), MagSafe Charger (25W, 1m) |

---

## Key Features & Engineering Best Practices

### 1. OpenAI SDK + Google AI Studio Integration
- Uses the official `openai` Python SDK (`AsyncOpenAI`) pointed at Google's OpenAI-compatible endpoint (`https://generativelanguage.googleapis.com/v1beta/openai/`).
- Configured with `LLM_MODEL=gemini-flash-lite-latest` and automatic fallback models (`gemini-3-flash-preview`, `gemini-3.8-flash`) for resilience against transient `429`/`5xx`/timeout errors.

### 2. Model Context Protocol (MCP) Integration
- Database tools live in a standalone `FastMCP` server (`mcp_server/server.py`) exposed over SSE on port `8001`.
- `MCPClientBridge` (`backend/app/mcp/client.py`) dynamically discovers MCP tools, translates them to OpenAI tool schemas, **strips `user_id` from LLM-visible parameters**, and injects the authenticated `user_id` server-side on every tool call.

### 3. Real-Time Streaming LLM Thinking Process
- `POST /api/chat/stream` enables `stream=True` with Gemini `thinking_config` (`include_thoughts: True`) and emits live SSE events:
  - `thought_delta`: Real-time model reasoning tokens.
  - `step`: Live MCP tool calls (`mcp:search_products`, `mcp:create_order`, etc.) and result summaries.
  - `content_delta`: Token-by-token final response rendered with GitHub Flavored Markdown (`remark-gfm`).
- Thinking traces are persisted in `chat_messages.thinking_steps` (`JSONB`) so they remain collapsible and inspectable across page reloads.

### 4. Session & Context Management
- **Multi-Session Persistence**: Users can create, search (via custom searchable dropdown), and switch between chat sessions stored in PostgreSQL.
- **Token-Budgeted Sliding Window**: Keeps the latest turns within `MAX_HISTORY_MESSAGES` and `MAX_CONTEXT_TOKENS`, automatically aligning window boundaries to start on a `user` turn.
- **Dynamic State Injection & Rolling Summarization**: Injects live user profile, cart items, and recent orders into the system prompt, and compresses older turns into `chat_sessions.summary`.

### 5. Guardrails & Transactional Safety
- **Authentication**: PBKDF2-HMAC-SHA256 salted password hashes and HMAC-SHA256 signed Bearer tokens (`backend/app/auth.py`).
- **Input & Output Guardrails**: Rejects prompt-injection patterns and overly long inputs; redacts accidental API keys or card-like sequences from model outputs (`backend/app/agent/guardrails.py`).
- **Concurrency & Confirmation**: Order placement uses PostgreSQL `SELECT ... FOR UPDATE` row-level locks on `products` to prevent overselling, and `create_order` / `cancel_order` require explicit two-step user confirmation (`confirm=True`).

---

## Project Structure

```text
.
├── docker-compose.yml              # Multi-container orchestration (postgres, mcp-server, backend, frontend)
├── .env.example                    # Environment template (Google AI Studio key, DB, context limits)
├── shared/
│   └── db/
│       ├── models.py               # SQLAlchemy async models (User, Product, Cart, Order, ChatSession, ChatMessage)
│       ├── session.py              # Async engine, session factory, and safe schema migrations
│       └── seed.py                 # Idempotent static Apple Store catalog (24 products) & demo users
├── mcp_server/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── server.py                   # FastMCP SSE server exposing catalog, cart, and order tools
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py                 # FastAPI app, lifespan seeding, CORS, routers
│       ├── config.py               # Pydantic settings
│       ├── auth.py                 # PBKDF2 hashing, HMAC tokens, get_current_user dependency
│       ├── mcp/client.py           # MCPClientBridge (MCP <-> OpenAI tool schema & user_id injection)
│       ├── agent/
│       │   ├── orchestrator.py     # Streaming OpenAI SDK loop, thinking parser, tool execution
│       │   ├── context_manager.py  # System prompt builder, sliding window, rolling summarizer
│       │   └── guardrails.py       # Input validation, tool scoping, output sanitization
│       └── routers/
│           ├── auth.py             # /api/auth/register, /login, /me
│           ├── chat.py             # /api/chat, /api/chat/stream, /api/chat/sessions
│           ├── users.py            # Direct REST cart & order endpoints
│           └── products.py         # /api/products catalog endpoint
└── frontend/
    ├── Dockerfile                  # Multi-stage Node 20 build + Nginx runtime
    ├── nginx.conf                  # Reverse proxy for /api/ with SSE buffering disabled
    ├── package.json
    └── src/
        ├── App.jsx                 # Apple Store UI + right-side streaming AI Specialist
        ├── services/api.js         # Authenticated REST & SSE stream client
        └── components/
            ├── AuthScreen.jsx      # Login & Create Account screen
            └── SearchableDropdown.jsx # Reusable searchable dropdown
```
