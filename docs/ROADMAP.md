# Six-Week Development Roadmap — Crawler Guard AI

**Document ID:** CGAI-ROAD-001  
**Version:** 1.0  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## Roadmap Overview

| Week | Phase | Primary Deliverable | Key Dependencies |
|---|---|---|---|
| **Week 1** | Foundation | Working app with auth, website CRUD, API keys, dark dashboard shell | Docker Postgres/Redis, Prisma, Fastify, Next.js |
| **Week 2** | SDK & Traffic Collection | `@crawler-guard/sdk` + Express/Fastify adapters + Demo site + Live traffic table | Week 1 Auth, Websites, API keys |
| **Week 3** | Detection & Protection | Deterministic detection engine, risk scoring, IP policies, rate-limit, Monitor/Protect modes | Week 2 Ingestion + Redis windows |
| **Week 4** | Analytics & Real-Time | Real-time Socket.IO updates, overview/multi-site analytics APIs & Recharts dashboard | Week 3 Detection + Threats |
| **Week 5** | ML & AI Agent | Python FastAPI Isolation Forest service + Gemini 9-tool investigation agent & fallback | Week 3–4 Traffic & Threat history |
| **Week 6** | Testing & Deployment | Full test suites, security & tenant audit, false-positive/perf checks, free-tier deployment | Weeks 1–5 complete |

---

## Week 1 — Foundation (Next Milestone)

**Objective:** Establish the TypeScript monorepo, local PostgreSQL + Redis infrastructure, database schema, secure authentication, website & API key management, and dark dashboard shell.

### Concrete Week 1 Implementation Plan
1. **Workspace & Tooling Setup:**
   - Initialize root `package.json`, `pnpm-workspace.yaml`, `.gitignore`, `.env.example`, and `packages/config` (ESLint, Prettier, strict `tsconfig.base.json`).
   - Create `docker-compose.yml` for PostgreSQL 16 and Redis 7 (with persistent volumes and healthchecks).
2. **Shared Schemas & Database:**
   - Create `packages/shared` with core DTOs, enums, and Zod validation schemas (auth, websites, API keys).
   - Create `prisma/schema.prisma` covering the initial Week 1–6 entities (or core tables ready for progressive migration) and generate initial migration.
3. **Backend (`apps/api`):**
   - Bootstrap Fastify with Pino logging, `@fastify/cors`, `@fastify/helmet`, `@fastify/cookie`, `@fastify/rate-limit`, and Zod error handler.
   - Implement `/api/v1/health`.
   - Implement Auth endpoints (`/auth/register`, `/auth/login`, `/auth/logout`, `/auth/me`) with Argon2id + HTTP-only JWT cookie.
   - Implement Website endpoints (`/websites` CRUD + tenant guard) and API Key endpoints (prefix + SHA-256 key hash + AES-256-GCM encrypted signing secret + rotation/revocation) + `audit_logs` recording.
4. **Frontend (`apps/web`):**
   - Bootstrap Next.js App Router with Tailwind CSS, dark cybersecurity design tokens, shadcn/ui base primitives, React Query provider, and React Hook Form + Zod.
   - Build `/login`, `/register`, protected `/dashboard` shell with sidebar/header navigation, and `/dashboard/websites` management page (create website, copy one-time API key/secret, toggle mode, view integration snippet placeholder).
   - Ensure loading, empty, error, and success states on all Week 1 pages.
5. **Week 1 Verification Gate:**
   - Unit + integration tests for auth, tenant isolation (`User B` blocked from `User A`'s site), and API key creation/rotation.
   - `pnpm typecheck`, `pnpm lint`, and manual E2E verification against local Postgres/Redis.

---

## Week 2 — SDK & Traffic Collection

**Objective:** Build the framework-independent SDK and Express/Fastify adapters, signed batch ingestion, PostgreSQL persistence, Live Traffic UI, and an isolated demo app generating real requests.

- Implement `@crawler-guard/sdk` core (`CrawlerGuardClient`, `EventBatcher`, `HMACSigner`, `MetadataExtractor`, `TrustedProxyIPResolver`).
- Implement `@crawler-guard/sdk/express` and `@crawler-guard/sdk/fastify` adapters.
- Implement `POST /api/v1/ingest/events` (HMAC + timestamp + Redis nonce replay protection -> BullMQ/persistence).
- Implement `GET /api/v1/websites/:websiteId/traffic` with search, filters, sorting, and pagination.
- Build `/dashboard/traffic` Live Traffic table and request detail drawer.
- Add a lightweight demo Express/Fastify app (`examples/demo-site`) integrated with the local SDK to test real traffic flow.

---

## Week 3 — Detection & Protection

**Objective:** Deliver the deterministic rule/behavioural engine, risk scoring, threat grouping, IP allowlist/blocklist/temporary policies, rate limiting, and SDK `MONITOR`/`PROTECT` enforcement.

- Build `packages/detection-engine` with the 5 initial signals (High frequency `40`, Login abuse `30`, Sequential scraping `20`, Repeated failures `15`, Suspicious UA `10`) and cooldown deduplication.
- Wire Redis sliding-window counters + BullMQ detection worker in `apps/api`.
- Implement Threat upsert/grouping, classification (`LEGITIMATE_VISITOR`, `KNOWN_CRAWLER`, `SUSPICIOUS_AUTOMATION`, `AGGRESSIVE_SCRAPER`, `POSSIBLE_CREDENTIAL_ATTACK`, `UNKNOWN_TRAFFIC`), and Threat detail/status APIs.
- Implement IP policy CRUD (`ALLOW`, `BLOCK`, `RATE_LIMIT`, temporary `expiresAt`) + `GET /api/v1/sdk/policies` with ETag caching.
- Implement `PolicyCache` + local enforcement inside `@crawler-guard/sdk`.
- Build `/dashboard/threats` and `/dashboard/ip-policies` pages.

---

## Week 4 — Analytics & Real-Time

**Objective:** Power the Overview Dashboard with real PostgreSQL aggregations, Recharts visualizations, multi-website metrics, and authenticated Socket.IO live streaming.

- Implement `GET /api/v1/websites/:websiteId/analytics/overview` and `/api/v1/analytics/aggregate`.
- Integrate Socket.IO server in `apps/api` with cookie JWT handshake auth and PostgreSQL-verified `website:<id>` room joins.
- Connect Socket.IO client in `apps/web` to stream `traffic:batch`, `threat:created`, and `threat:updated`.
- Build `/dashboard` Overview page with KPI cards, traffic timeline chart, threat distribution, classification breakdown, and top endpoints table.
- Build `/dashboard/settings` (profile, security, notifications, retention settings + scheduled retention cleanup worker).

---

## Week 5 — Machine Learning & AI Investigation Agent

**Objective:** Add Python Isolation Forest anomaly scoring and the Google Gemini 9-tool AI security analyst with deterministic fallback.

- Build `apps/ml-service` (FastAPI + Scikit-learn Isolation Forest + NumPy + Pandas + Joblib).
- Create synthetic baseline traffic generator + training & evaluation script (`scripts/ml/`), saving model artifact + version metadata.
- Integrate `apps/ml-service` into `apps/api` detection worker asynchronously with cold-start threshold and circuit breaker.
- Implement Gemini agent orchestrator in `apps/api` with the 9 required read-only/reporting tools, prompt-injection fencing, and deterministic fallback mode.
- Persist `investigations` history and build `/dashboard/assistant` + Threat Detail "Investigate with AI" + human-approved mitigation creation button.

---

## Week 6 — Testing, Security Audit & Deployment

**Objective:** Harden, test, benchmark, and deploy the complete MVP.

- Expand unit, integration, and SDK adapter test coverage.
- Execute security audit & cross-tenant isolation tests.
- Run false-positive testing (legitimate users & well-behaved crawlers vs. scrapers/credential stuffers).
- Run ingestion & dashboard performance benchmarks.
- Finalize `docs/DEPLOYMENT.md`, deploy to free-tier targets, verify all 20 Final Acceptance Criteria, and tag MVP release.
