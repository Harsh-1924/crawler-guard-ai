# Architecture Decision Log (ADR) — Crawler Guard AI

**Document ID:** CGAI-ADR-001  
**Version:** 1.0  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## ADR-001: Local Policy Cache + Async Batched Ingestion in SDK
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Master Spec §6.3 and §7 require the SDK to enforce configured security policies while minimizing latency and failing open if the backend is unavailable. Synchronous per-request backend calls would add 50–300ms+ latency and create a single point of failure.
- **Decision:** The SDK executes enforcement strictly against an in-memory `PolicyCache` synced periodically via `GET /api/v1/sdk/policies` (`If-None-Match` ETag) and local sliding-window counters. Telemetry shipping uses an asynchronous bounded ring buffer flushed in batches (`POST /api/v1/ingest/events`).
- **Consequences:** Sub-2ms SDK overhead and full resilience during backend restarts; policy updates propagate within the sync interval (default 30s).

---

## ADR-002: Separate Key Lookup Hash and Encrypted HMAC Signing Secret
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Master Spec §12 requires both API key hashing and replay-resistant request signing. If only a one-way hash (e.g., Argon2 or SHA-256) of a single secret is stored in PostgreSQL, the backend cannot recompute an HMAC-SHA256 signature from incoming signed requests.
- **Decision:** Each credential issues an `apiKey` (stored as `keyPrefix` + `SHA-256(apiKey)`) and a `signingSecret` (shown once on creation and stored encrypted at rest via `AES-256-GCM` using `APP_ENCRYPTION_KEY`). Ingestion validates key hash, ±300s timestamp, Redis `SET NX` nonce, and `HMAC-SHA256` signature.
- **Consequences:** Satisfies both hashed credential lookup and cryptographic replay resistance with zero-downtime key rotation grace periods.

---

## ADR-003: Keyed Pseudonymous IP Hashing + Bounded Encrypted IP Retention
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Master Spec §12 mandates pseudonymous IP identifiers for analytics and minimized raw IP retention, while §3.1/§13 require IP policies, SDK enforcement, and IP-based investigations.
- **Decision:** Every IP is converted via `HMAC-SHA256(IP_HASH_PEPPER + ":" + websiteId, ip)` into `ipHash` for analytics, sliding windows, and threat grouping, plus `ipMasked` (`203.0.113.x`) for UI display. Raw IPs are encrypted (`ipEncrypted`, AES-256-GCM) only where needed for policy distribution/incident inspection and automatically purged by `website.retentionDays`.
- **Consequences:** Protects visitor PII in analytics/logs while preserving exact policy enforcement and tenant-isolated correlation.

---

## ADR-004: HTTP-Only Cookie Sessions + Next.js Proxy & Scoped WS Token
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Dashboard auth needs secure session handling across Next.js (`apps/web`), Fastify REST (`apps/api`), and Socket.IO without exposing tokens in `localStorage` (XSS risk), while remaining compatible with cross-domain free-tier hosting (e.g., `vercel.app` + `onrender.com`) where `SameSite=Lax` cookies are blocked cross-site.
- **Decision:** `apps/api` sets an `HttpOnly`, `SameSite=Lax`, `Secure` (prod) JWT cookie (`cg_session`), paired with `Origin`/`Referer` validation on state-changing requests. `apps/web` proxies `/api/v1/*` via Next.js rewrites so REST cookies remain first-party, and Socket.IO uses either `cg_session` (same-origin) or a short-lived (60s) handshake token minted at `POST /api/v1/auth/ws-token`.
- **Consequences:** Immune to `localStorage` token exfiltration and third-party cookie blocking across Vercel + Render/Fly.io deployments.

---

## ADR-005: Deterministic Detection Core + Async Circuit-Broken ML Enrichment
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Spec §9 requires ML (Isolation Forest in Python FastAPI) to supplement rule-based detection without causing false positives on cold start or blocking ingestion if `ml-service` is unavailable.
- **Decision:** `packages/detection-engine` runs deterministically in TypeScript inside BullMQ workers. `apps/ml-service` is invoked asynchronously only when an actor window meets a minimum sample threshold (e.g., >= 5 requests), protected by a strict timeout (< 1500ms) and circuit breaker. ML can boost risk scores by a bounded delta only when corroborated by rule/behavioural signals.
- **Consequences:** Core detection works reliably even if the Python service is restarting or sleeping on free-tier hosting.

---

## ADR-006: Read-Only AI Tool Closures + Deterministic Fallback
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Spec §10.4 requires strict authorization, prompt-injection safety, human approval for destructive actions, and operation without a Gemini API key.
- **Decision:** Gemini agent tools receive `(userId, websiteId)` from the authenticated Fastify request closure (never from model arguments), return fenced data explicitly separating `observedEvidence` from `inference`, and never mutate `ip_policies`. If `GEMINI_API_KEY` is missing or fails, a deterministic report builder runs the same read-only queries and generates structured findings.
- **Consequences:** Prevents cross-tenant prompt injection and guarantees the Threat Intelligence & Assistant workflows remain functional offline or when API quotas are hit.

---

## ADR-007: Root `prisma/` Directory Integrated with `apps/api`
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Spec §15 locates `prisma/` at repository root rather than inside `apps/api`.
- **Decision:** Keep `prisma/schema.prisma` and `prisma/migrations/` at root per §15, declare `"prisma": { "schema": "prisma/schema.prisma" }` in root `package.json`, and configure `apps/api` scripts to generate and import Prisma Client consistently across `pnpm` workspaces.
- **Consequences:** Preserves exact target repository layout while avoiding Prisma monorepo path drift.

---

## ADR-008: Free-Tier Redis Command Quota Mitigation
- **Date:** 2026-12-01
- **Status:** Accepted
- **Context:** Managed free-tier Redis (e.g., Upstash 10,000 commands/day) can be quickly exhausted by default BullMQ polling (`stalledInterval`, `drainDelay`) and per-event writes.
- **Decision:** Batch SDK events before HTTP ingest, process batches as single BullMQ jobs rather than one job per HTTP request, tune BullMQ worker `drainDelay` / `stalledInterval` conservatively in free-tier production environments, and keep policy sync ETag-cached in API memory with invalidation on mutation.
- **Consequences:** Keeps daily Redis command usage well within free-tier quotas without sacrificing real-time detection.
