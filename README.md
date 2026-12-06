# Jastipindo

> **Indonesian products, delivered worldwide — a full-stack cross-border personal-shopping platform with AI customer service.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-jastipindo--preview.vercel.app-FF6B35?style=for-the-badge)](https://jastipindo-preview.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15%2F16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel)](https://vercel.com/)
[![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway)](https://railway.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase)](https://supabase.com/)

**🔗 Live Demo:** [https://jastipindo-preview.vercel.app/](https://jastipindo-preview.vercel.app/)

> **About this repository.** This is an *architecture showcase* for the **Grok for Builders** program. It documents the system's design, data flow, and engineering decisions at a high level. It does **not** contain the production source code, credentials, or internal configuration.

---

## Table of Contents

- [Problem & Solution](#problem--solution)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack & Engineering Decisions](#tech-stack--engineering-decisions)
- [UI/UX Preview](#uiux-preview)
- [Project Status](#project-status)

---

## Problem & Solution

Millions of Indonesians living abroad miss the food, snacks, and everyday products from home — but buying them is painful. Overseas shoppers must juggle informal sellers in chat apps, guess at international shipping costs, pay without a clear receipt flow, and chase couriers with no tracking in their own language.

**Jastipindo** turns that informal, chat-based "jastip" (personal-shopping) trade into a real, trustworthy storefront:

- **One catalog, real products.** 398 verified Indonesian products across 12 categories, with live stock status and transparent pricing in IDR.
- **Shipping you can price before you pay.** A live international shipping calculator with a versioned tariff table (98 rates across 9 destination countries, 1–10 kg), so customers see the exact delivery cost — including the service fee — before checkout.
- **Orders you can follow.** Every order gets a trackable order code and, once shipped, a courier tracking number with a localized, step-by-step timeline.
- **Help that actually answers.** A generative AI customer-service assistant, grounded in a retrieval-augmented knowledge base and guarded by safety rules, answers product, shipping, and ordering questions in natural Indonesian — with a deterministic rules engine as a fast, always-on fallback.
- **Payments you can prove.** Customers confirm payment by sending a receipt photo through a messaging bot; the system reads and verifies the receipt against the order before the order moves forward.

The result is a complete commerce loop — **browse → price shipping → order → pay → track → receive** — built to run mostly autonomously, with humans in the loop only where judgment is needed.

---

## Key Features

### For customers (storefront)

- **Product catalog & search** — 398 real products, 12 categories, keyword search, product detail pages with photos, descriptions, and stock state.
- **International shipping calculator** — destination + weight in, exact total out (freight + service fee), powered by a versioned tariff table; per-country rules (e.g., East/West region selection where it matters) are handled in the form.
- **Guest checkout** — no account required. Orders are identified by a secure order code plus a hashed access token, so a customer can track an order without creating a password.
- **Order & shipment tracking** — two tracking modes (order code or courier tracking number) with a localized vertical timeline: received → in transit → customs → out for delivery → delivered, with plain-language status labels in Indonesian.
- **AI customer-service chat** — a floating assistant that answers in natural Indonesian: what the service is, how to order, shipping prices, and which product is the most expensive in a category — with cited sources and verified numbers pulled live from the catalog and tariff tables.
- **Payment receipt submission** — pay, then send the receipt photo via the messaging bot; the system verifies it and updates the order.

### For operations (admin & office)

- **Admin console** — orders, products, customers, finance, content, and tariff management, with role-based access (owner vs. staff).
- **Tariff management** — versioned rate tables with activation control, so a new tariff version can be staged, reviewed, and activated without touching live prices.
- **Finance workspace** — order payments, expenses, and revenue reporting; only settled ("paid") orders count as revenue.
- **Content management** — versioned content items with an approval workflow before publication.
- **Company Office** — an internal operations workspace for handovers, messages, and daily jobs, keeping the whole team on one register.

### Platform & system capabilities

- **Retrieval-augmented AI (RAG)** — the assistant retrieves facts from a curated knowledge base (catalog, tariffs, policies, FAQs) before answering, so prices and statuses are always grounded in live data, never guessed.
- **AI safety guardrails** — a layered validator (denylist + composition rules + length limits) screens every generated answer for promises, payment instructions, personal data, and other unsafe content before it reaches the customer.
- **Provider failover** — the AI layer tries the configured model provider first and falls back to a secondary provider and then to the deterministic rules engine, so customers always get an answer.
- **Background job processing** — a worker queue handles receipt verification, tracking refreshes, and audit events asynchronously, keeping the request path fast.
- **Append-only audit trail** — every significant state change is recorded in an immutable audit log for traceability.
- **Rate limiting & input validation** — every public surface is validated server-side and rate-limited to protect against abuse.

---

## System Architecture

### Data flow

1. **Customer** opens the storefront (statically served + server-rendered) and browses the catalog.
2. **Shipping estimate** requests go from the frontend through the server-side API layer to the business engine, which prices the shipment from the versioned tariff tables and the live courier rate service.
3. **Checkout** creates an order in PostgreSQL (guest checkout, hashed access token), then the customer pays externally and submits a receipt photo via the messaging bot.
4. **Receipt verification** runs as a background job: the receipt is read and matched against the order; on success the order advances to fulfillment.
5. **Fulfillment & tracking** — the engine polls the courier API for shipment status and stores normalized checkpoints; the frontend renders them as a localized timeline.
6. **AI chat** — a customer question is classified, relevant facts are retrieved from the knowledge base (RAG), a generative model drafts the answer, the guardrail validator screens it, and the safe answer is returned — or the deterministic rules engine answers if the AI path is unavailable.
7. **Staff** work in the admin console and company office, which talk to the same engine and database through authenticated, role-checked APIs.

### Architecture diagram

```mermaid
graph TD
    subgraph Clients
        C[Customer<br/>Browser / Mobile]
        S[Staff<br/>Admin & Office]
        T[Customer<br/>Messaging App]
    end

    subgraph Frontend["Frontend — Edge Hosted"]
        SF[Storefront<br/>Catalog, Calculator,<br/>Checkout, Tracking]
        AC[Admin Console<br/>Orders, Tariffs,<br/>Finance, Content]
        CO[Company Office<br/>Handovers, Jobs]
        AR[Server API Layer<br/>Auth gate, proxy to engine]
    end

    subgraph Backend["Business Engine — Containerized API"]
        API[REST API<br/>Public, Admin, Office,<br/>Shipping, Messaging]
        CHAT[AI Chat Service<br/>RAG, Guardrails,<br/>Rules Fallback]
        WORK[Background Worker<br/>Receipt Verification,<br/>Tracking Refresh, Jobs]
        PRICE[Pricing & Tariff<br/>Versioned Rate Tables]
    end

    subgraph Data["Data Layer"]
        DB[(PostgreSQL<br/>Products, Orders, Customers,<br/>Tariffs, Audit Log)]
        KB[(Knowledge Base<br/>Catalog, Tariffs,<br/>Policies, FAQs)]
    end

    subgraph External["Third-Party Services"]
        AI[AI Model Provider<br/>OpenAI-compatible]
        SHIP[Shipping Provider API<br/>Rates & Tracking]
        MSG[Messaging Platform<br/>Receipt Intake]
    end

    C --> SF
    S --> AC
    S --> CO
    T --> MSG
    SF --> AR
    AC --> AR
    CO --> AR
    AR --> API
    MSG --> API
    API --> DB
    API --> PRICE
    API --> CHAT
    API --> WORK
    CHAT --> KB
    CHAT --> AI
    CHAT --> DB
    WORK --> DB
    WORK --> SHIP
    WORK --> MSG
    PRICE --> DB
    PRICE --> SHIP
```

### Key architectural properties

- **Frontend never talks to the database directly.** All data flows through the server API layer and the business engine; the browser only ever sees public, authenticated API responses.
- **Single source of truth for prices.** Tariffs live in versioned database tables; the calculator, the chatbot, and the admin console all read the same rows, so a price can never disagree between surfaces.
- **Deterministic core, generative surface.** Money, status, and tracking are always computed by deterministic code and verified against the database. The AI only *explains* — it never invents a price, a status, or a promise.
- **Fail-closed by design.** If a provider is not ready, the UI says so honestly instead of showing a stub that pretends to be real.

---

## Tech Stack & Engineering Decisions

| Layer | Technology | Why |
|---|---|---|
| **Storefront** | Next.js (App Router), React 19, TypeScript, Tailwind CSS, Radix UI | Server-rendered pages for fast first paint and SEO; a typed, component-based UI system that stays consistent across storefront, admin, and office. |
| **State & data** | TanStack Query, Zustand, React Hook Form + Zod | Server state is cached and refetched declaratively; forms are validated with schemas on both client and server. |
| **Auth** | JWT (signed tokens), role-based access, per-tab staff sessions | Short-lived, verifiable sessions; staff tokens are scoped per tab so a shared workstation cannot leak a session. |
| **API / engine** | Python, FastAPI, Uvicorn, Pydantic, psycopg | Async Python with strict request/response schemas gives high throughput for I/O-bound work (courier APIs, AI providers, DB) with a small, auditable codebase. |
| **Database** | PostgreSQL (managed), Prisma (catalog app), SQL migrations | A relational model fits orders, tariffs, and audit trails; versioned migrations (20+) make every schema change reviewable and reversible. |
| **AI** | Retrieval-augmented generation, OpenAI-compatible providers, BYOK | RAG grounds answers in live data; an OpenAI-compatible interface keeps the provider swappable, and bring-your-own-key support avoids vendor lock-in. |
| **Messaging** | Messaging-platform bot (receipt intake) | Customers already live in chat apps; meeting them there for payment proof removes friction from the most error-prone step. |
| **Shipping** | Courier API integration (rates + tracking) | Live rates and tracking come from the courier, not from a spreadsheet — the platform never quotes a price it cannot honor. |
| **Hosting** | Edge hosting (frontend), container platform (API), managed Postgres | Each layer scales independently: the storefront scales at the edge, the API scales as containers, and the database is managed with backups and row-level security. |
| **Observability** | Structured logs, health/readiness endpoints, OpenTelemetry | Every deployment is verified by health checks before it serves traffic; traces make slow AI or courier calls visible. |
| **Testing** | pytest, contract checks, evaluation harnesses, smoke tests | The AI layer is tested against real provider responses and a fixed question set; the checkout and tracking paths are covered by contract tests. |

### Engineering decisions worth noting

- **Versioned tariffs, not hardcoded prices.** Shipping rates are data, not code. A new tariff version is imported, reviewed, and activated atomically — the old version stays available for historical orders.
- **Hashed order tokens, not passwords.** Guest customers track orders with a random token whose hash is stored server-side; the token is shown once at checkout and never logged.
- **Guardrails before generation ships.** The AI validator (denylist + composition rules) was built and tested against real model output before the generative path went live, because a wrong price in a chat message is a real customer commitment.
- **Background work off the request path.** Receipt verification and tracking refreshes run in a worker queue, so a slow courier API can never block a customer checking out.
- **Monorepo-style separation, one deploy per layer.** Frontend, engine, and catalog live in separate repositories and deploy independently, so a UI change can ship without touching the money path.

---

## UI/UX Preview

> **Screenshots go here.** Drop your screenshots into the `assets/` folder of this repository and they will render below.

![Preview](./assets/preview.png)

**How to add your screenshots:**

1. Take screenshots of the storefront, the shipping calculator, order tracking, and the AI chat (desktop + mobile).
2. Save them under `assets/` — e.g. `assets/storefront.png`, `assets/calculator.png`, `assets/tracking.png`, `assets/chat.png`.
3. Reference them in this section, for example:

```markdown
![Storefront](./assets/storefront.png)
![Shipping calculator](./assets/calculator.png)
![Order tracking](./assets/tracking.png)
![AI chat](./assets/chat.png)
```

**What to capture:** the catalog with real products, a shipping estimate showing the full price breakdown, the tracking timeline for a delivered parcel, and the AI assistant answering a shipping question with its cited source.

---

## Project Status

- **Live demo** — the storefront, admin console, and office are deployed and publicly accessible at the link above.
- **Catalog** — 398 real products, live.
- **Shipping** — versioned tariff live; calculator and tracking verified against the live courier API.
- **AI assistant** — generative answers live with RAG grounding, safety guardrails, and rules fallback.
- **Roadmap** — mobile app, multi-currency checkout, and additional destination corridors.

---

*Built for the **Grok for Builders** program. Jastipindo — Indonesian products, delivered worldwide.*
