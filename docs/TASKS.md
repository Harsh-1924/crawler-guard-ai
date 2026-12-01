# Requirement & Task Tracking Checklist — Crawler Guard AI

**Document ID:** CGAI-TASK-001  
**Version:** 1.0  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## Phase 0 — Architecture & Documentation (Completed)
- [x] Inspect repository & Git configuration
- [x] Read and review `docs/PROJECT_MASTER_SPECIFICATION.md`
- [x] Create `GEMINI.md` permanent agent instructions
- [x] Create `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/DATABASE.md`
- [x] Create `docs/API.md`, `docs/SDK.md`, `docs/SECURITY.md`
- [x] Create `docs/ROADMAP.md`, `docs/TASKS.md`, `docs/DECISIONS.md`, `docs/DEVELOPMENT_LOG.md`, `docs/DEPLOYMENT.md`

---

## Week 1 — Foundation
- [ ] Initialize `pnpm-workspace.yaml`, root `package.json`, `.gitignore`, `.env.example`
- [ ] Create `packages/config` (TypeScript strict preset, ESLint, Prettier)
- [ ] Create `docker-compose.yml` (PostgreSQL 16 + Redis 7)
- [ ] Create `packages/shared` with core Zod schemas and shared enums
- [ ] Create `prisma/schema.prisma` and run initial Prisma migration
- [ ] Bootstrap `apps/api` (Fastify, Pino, Helmet, CORS, Cookie, Rate-limit, `/health`)
- [ ] Implement Auth API (`/auth/register`, `/auth/login`, `/auth/logout`, `/auth/me`) with Argon2id
- [ ] Implement Website CRUD + tenant isolation middleware + Audit logging
- [ ] Implement API Key creation, SHA-256 hashing, AES-256-GCM signing secret, rotation & revocation
- [ ] Bootstrap `apps/web` (Next.js App Router, Tailwind CSS, dark theme, shadcn/ui, React Query)
- [ ] Implement `/login`, `/register`, protected `/dashboard` shell, and `/dashboard/websites`
- [ ] Write & pass Week 1 unit + integration tests (auth, tenant isolation, keys)

## Week 2 — SDK & Traffic Collection
- [ ] Build `@crawler-guard/sdk` core (metadata extractor, trusted proxy IP resolver, batcher, HMAC signer)
- [ ] Build `@crawler-guard/sdk/express` adapter
- [ ] Build `@crawler-guard/sdk/fastify` adapter
- [ ] Implement `POST /api/v1/ingest/events` (HMAC + timestamp + Redis nonce replay check)
- [ ] Persist `traffic_events` in PostgreSQL and update `website.lastEventAt`
- [ ] Implement `GET /api/v1/websites/:websiteId/traffic` (search, filters, sorting, pagination)
- [ ] Build `/dashboard/traffic` Live Traffic UI & detail drawer
- [ ] Create local demo website (`examples/demo-site`) generating real traffic via SDK
- [ ] Write & pass Week 2 SDK & ingestion tests

## Week 3 — Detection & Protection
- [ ] Build `packages/detection-engine` (5 signals, cooldown deduplication, 0–100 score, classification)
- [ ] Implement Redis sliding-window counters & BullMQ detection worker
- [ ] Implement `threats` grouping/upsert, `detection_rules` seeding/config, and Threat APIs
- [ ] Implement `ip_policies` CRUD (`ALLOW`, `BLOCK`, `RATE_LIMIT`, temporary `expiresAt`)
- [ ] Implement `GET /api/v1/sdk/policies` with ETag caching
- [ ] Implement `PolicyCache` + local enforcement (`MONITOR` vs `PROTECT`) in `@crawler-guard/sdk`
- [ ] Build `/dashboard/threats` (list, detail, evidence, status workflow)
- [ ] Build `/dashboard/ip-policies` (allowlist, blocklist, temp policies, audit history)
- [ ] Write & pass Week 3 detection, scoring, and enforcement tests

## Week 4 — Analytics & Real-Time
- [ ] Implement `/analytics/overview` and `/analytics/aggregate` (real PostgreSQL aggregations)
- [ ] Integrate authenticated Socket.IO server & tenant-verified `website:<id>` rooms
- [ ] Connect Socket.IO client in `apps/web` for live traffic & threat updates
- [ ] Build `/dashboard` Overview page (KPI cards + Recharts charts + top endpoints)
- [ ] Build `/dashboard/settings` (profile, password, notifications, retention settings)
- [ ] Implement BullMQ daily retention & expired policy cleanup worker
- [ ] Write & pass Week 4 analytics & WebSocket authorization tests

## Week 5 — Machine Learning & AI Investigation Agent
- [ ] Bootstrap `apps/ml-service` (Python FastAPI, Scikit-learn, NumPy, Pandas, Joblib)
- [ ] Implement 7-feature behavioural extractor & Isolation Forest training/evaluation scripts
- [ ] Integrate ML service into detection worker with cold-start threshold & circuit breaker
- [ ] Implement Gemini AI orchestrator + 9 required read-only/report tools
- [ ] Implement deterministic non-LLM fallback report generator
- [ ] Persist `investigations` history and support human-approved mitigation application
- [ ] Build `/dashboard/assistant` UI + Threat Detail "Investigate with AI" integration
- [ ] Write & pass Week 5 ML & AI tool-security tests

## Week 6 — Testing & Deployment
- [ ] Complete unit, integration, and SDK test suites
- [ ] Complete security audit (headers, secrets, replay, prompt-injection, CSRF)
- [ ] Complete tenant-isolation verification tests across REST & WebSocket
- [ ] Complete false-positive & performance/load verification
- [ ] Deploy frontend, backend, ML service, PostgreSQL, and Redis on free-tier hosts
- [ ] Update `docs/DEPLOYMENT.md` and `docs/DEVELOPMENT_LOG.md`

---

## Final Product Acceptance Criteria (Master Spec §19)
- [ ] 1. User can register and log in
- [ ] 2. User can register a website
- [ ] 3. Developer can install the SDK
- [ ] 4. SDK can inspect real requests
- [ ] 5. Traffic events reach the backend
- [ ] 6. Events are stored in PostgreSQL
- [ ] 7. Detection engine identifies suspicious behaviour
- [ ] 8. Risk scores are generated
- [ ] 9. Threats appear in the dashboard
- [ ] 10. Users can manage IP policies
- [ ] 11. Rate limiting works
- [ ] 12. Analytics reflect actual data
- [ ] 13. Real-time updates work
- [ ] 14. ML anomaly detection works
- [ ] 15. AI agent can investigate recorded threats
- [ ] 16. AI agent produces evidence-based reports
- [ ] 17. Security actions require appropriate authorization
- [ ] 18. Tenant isolation is verified
- [ ] 19. Tests pass
- [ ] 20. Deployment documentation is complete
