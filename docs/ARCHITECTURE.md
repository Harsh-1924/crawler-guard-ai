# System Architecture — Crawler Guard AI

**Document ID:** CGAI-ARCH-001  
**Version:** 1.0  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. Architectural Overview

Crawler Guard AI uses a **modular monorepo + polyglot ML microservice** architecture designed for low-latency customer integration, strict tenant isolation, and fault-isolated intelligence layers:

1. **Frontend Application (`apps/web`)**: Next.js dark cybersecurity dashboard communicating with the backend over HTTPS REST and authenticated Socket.IO.
2. **Backend Control & Ingestion Plane (`apps/api`)**: Fastify API server, BullMQ background workers, Socket.IO real-time gateway, and Gemini AI agent orchestrator.
3. **Security SDK (`packages/sdk`)**: Lightweight Node.js middleware (framework-agnostic core + Express/Fastify adapters) deployed inside customer applications.
4. **Detection Engine (`packages/detection-engine`)**: Pure TypeScript rule evaluator, sliding-window behavioural scorer, risk classifier, and policy resolver.
5. **ML Anomaly Service (`apps/ml-service`)**: Stateless Python FastAPI service hosting Scikit-learn Isolation Forest inference and training/evaluation scripts.

---

## 2. High-Level Component Diagram

```mermaid
flowchart LR
    Visitor["Visitor / Bot"] --> CustomerApp["Customer App + @crawler-guard/sdk"]
    CustomerApp -->|"1. Local Policy Check (Cache)"| CustomerApp
    CustomerApp -->|"2. Async Batched HTTPS + HMAC"| API["Fastify API (apps/api)"]
    CustomerApp -.->|"3. Periodic Policy Sync (ETag)"| API

    API -->|"Auth, Sites, Policies, Analytics"| PG[("PostgreSQL + Prisma")]
    API -->|"Nonce, Rate Windows, Queue"| Redis[("Redis + BullMQ")]
    Worker["BullMQ Detection Worker"] -->|"Reads Windows / Writes Threats"| PG
    Worker -->|"Uses"| DetEngine["packages/detection-engine"]
    Worker -->|"Optional Async Scoring"| ML["Python ML Service (FastAPI)"]
    API -->|"Tenant-Scoped Events"| WS["Socket.IO Gateway"]
    WS -->|"Live Traffic & Threat Alerts"| Web["Next.js Dashboard (apps/web)"]
    Web -->|"REST + Investigation Queries"| API
    API -->|"Tool-Gated Orchestration"| Gemini["Google Gemini API"]
```

---

## 3. Core Architectural Principles & Boundaries

### 3.1 Fail-Open, Non-Blocking Customer Path
- The SDK **never** waits on backend event ingestion, BullMQ workers, ML inference, or Gemini before serving the visitor's HTTP response.
- Enforcement in `PROTECT` mode relies on an **in-memory local policy cache** synced asynchronously from `apps/api` (`GET /api/v1/sdk/policies`) plus lightweight local sliding-window rate counters.
- If the Crawler Guard backend is unreachable, the SDK drops excess buffered events cleanly after bounded retries and allows customer traffic to continue unaffected.

### 3.2 Layered Detection Pipeline (Deterministic Core + ML Augmentation)
1. **Stage 1 — Ingestion Validation (`apps/api`):** Authenticate API key, verify HMAC signature + timestamp + Redis nonce, validate Zod batch schema, and persist sanitized `traffic_events` (or enqueue batch for worker processing).
2. **Stage 2 — Rule & Behavioural Engine (`packages/detection-engine`):**
   - Aggregates sliding-window metrics per `(websiteId, ipHash)` in Redis (e.g., 1m, 5m, 15m windows).
   - Evaluates 5 core signals with deduplication windows (preventing the same burst from counting twice within a cooldown window).
   - Produces deterministic `riskScore` (0–100), `classification`, and `reasons[]`.
3. **Stage 3 — ML Anomaly Enrichment (`apps/ml-service`):**
   - Invoked asynchronously by the detection worker when an actor's window has sufficient sample density (cold-start threshold, e.g., >= 5 requests in window) via HTTP over internal network (`X-Internal-Secret`).
   - Returns `anomalyScore` (normalized 0–1), `modelVersion`, and feature vector.
   - Circuit-breaker protected: if ML service times out (> 500ms–1500ms) or is down, detection proceeds deterministically with rules alone.
   - ML score can *supplement* risk score (bounded boost, e.g., up to +15–20 points when corroborated) and never triggers `HIGH` risk or blocking solely on its own.
4. **Stage 4 — Threat Grouping & Real-Time Broadcast:**
   - Upserts/groups active `Threat` records per `(websiteId, ipHash, primaryCategory)` within an open incident window to avoid alert fatigue.
   - Emits sanitized updates to Socket.IO room `website:<websiteId>`.

### 3.3 AI Investigation Agent Orchestration
- Runs strictly inside `apps/api` behind authenticated user endpoints.
- Uses Gemini structured function/tool calling with a bounded turn loop (max e.g. 6 tool iterations).
- Every tool receives `(userId, websiteId)` from the authenticated request context—never from LLM arguments—to guarantee tenant isolation.
- External traffic strings (`userAgent`, `path`) passed into prompts are wrapped as untrusted quoted data with explicit system instructions ignoring embedded directives.
- **Deterministic Fallback:** If `GEMINI_API_KEY` is unset or Gemini fails/rate-limits, a deterministic analyzer runs the exact same query tools and formats a structured markdown report + mitigation suggestions.
- **Human-in-the-Loop:** `recommendMitigation` creates a structured recommendation payload inside the `Investigation` record; applying it requires the user to trigger the standard `POST /api/v1/websites/:websiteId/policies` endpoint.

---

## 4. Data Flow Sequence

```mermaid
sequenceDiagram
    participant V as Visitor
    participant SDK as Customer App + SDK
    participant API as Fastify API
    participant Q as Redis / BullMQ
    participant DE as Detection Engine + ML
    participant DB as PostgreSQL
    participant UI as Next.js Dashboard

    V->>SDK: HTTP Request
    SDK->>SDK: Extract safe metadata + check local policy cache
    alt PROTECT mode & IP blocked/rate-limited
        SDK-->>V: 403 Forbidden / 429 Too Many Requests
    else Allowed or MONITOR mode
        SDK-->>V: Normal Application Response
    end
    SDK->>API: Async Batch POST /api/v1/ingest/events (HMAC signed)
    API->>Q: Verify nonce + enqueue batch
    API-->>SDK: 202 Accepted
    Q->>DE: Process events + update sliding windows
    DE->>DB: Insert traffic_events + upsert threats
    DE-->>UI: Socket.IO event (website:<id>)
```

---

## 5. Monorepo Package Boundaries

| Workspace | Responsibility | Allowed Dependencies |
|---|---|---|
| `packages/shared` | Zod schemas, TypeScript DTOs, enums, error codes, constants | `zod` only (runtime-agnostic) |
| `packages/config` | Shared ESLint, Prettier, tsconfig base files | Dev tooling only |
| `packages/detection-engine` | Rule definitions, signal evaluators, window math, risk scoring, classifier | `packages/shared`, `zod` (NO DB, NO Fastify, NO Gemini) |
| `packages/sdk` | Core batcher, HMAC signer, policy cache, metadata sanitizer, Express/Fastify middleware | `packages/shared`, `zod`, native `fetch`/`crypto` |
| `apps/api` | HTTP routes, auth, Prisma access, BullMQ workers, Socket.IO, Gemini agent | `packages/shared`, `packages/detection-engine`, Prisma, Fastify, BullMQ |
| `apps/web` | Next.js App Router UI, charts, tables, AI chat UI | `packages/shared`, React, Tailwind, shadcn/ui, React Query, Socket.IO Client |
| `apps/ml-service` | FastAPI inference, feature validation, Isolation Forest training/evaluation | Python ecosystem (`fastapi`, `scikit-learn`, `numpy`, `pandas`, `joblib`, `pydantic`) |

---

## 6. Deployment & Free-Tier Considerations

- **Local Development:** Single `docker-compose.yml` running PostgreSQL 16, Redis 7, and optionally `ml-service`; `apps/web` and `apps/api` run via `pnpm dev` with hot reload.
- **Production Free-Tier Strategy:**
  - `apps/web` on Vercel (free Hobby tier).
  - `apps/api` + `apps/ml-service` on Render / Railway / Fly.io (or single container/co-located free web services where needed).
  - Managed PostgreSQL on Neon or Supabase (free tier).
  - Managed Redis on Upstash (free tier, 10k commands/day limit — mitigated by batching SDK events, minimizing BullMQ polling frequency via `stalledInterval`/`drainDelay`, and using in-process fallback caches for read-heavy policy syncs).
