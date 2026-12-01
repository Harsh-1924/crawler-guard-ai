# API Architecture & Real-Time Contract — Crawler Guard AI

**Document ID:** CGAI-API-001  
**Version:** 1.0  
**Transport:** Fastify REST (`JSON` over HTTPS, `/api/v1`) + Socket.IO (`/ws`)  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. API Design Standards

- **Base Prefix:** `/api/v1`
- **Validation:** Every `params`, `query`, `headers`, and `body` validated with Zod schemas imported from `packages/shared`.
- **Standard Error Envelope:**
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Human-readable error description",
      "details": [],
      "requestId": "req_01J..."
    }
  }
  ```
- **Pagination Standard:** `?page=1&limit=25` (bounded `limit <= 100`) returning `{ items, pagination: { page, limit, total, totalPages } }`.
- **Tenant Isolation Rule:** Every `/websites/:websiteId/...` route runs a shared Fastify `preHandler` guard verifying `website.userId === request.user.id` and returning `404` (not `403`, to avoid resource ID probing) if absent or unowned. Every child-resource query/mutation (`threatId`, `keyId`, `policyId`, `ruleId`, `investigationId`) must also scope by `websiteId` (`where: { id, websiteId }`) so IDs from another tenant's website can never be referenced.

---

## 2. Authentication & Session Strategy

- **Dashboard Users:** Email + password login (`POST /api/v1/auth/login`) issues an **HTTP-only, Secure, SameSite=Lax** signed JWT session cookie (`cg_session`), eliminating `localStorage` token theft risk.
- **Cross-Origin Free-Tier Hosting:** When `apps/web` (e.g., Vercel) and `apps/api` (e.g., Render/Fly.io) sit on different domains, `SameSite=Lax` cookies are not sent cross-site. Therefore, `apps/web` proxies `/api/v1/*` REST calls via Next.js `rewrites` (making session cookies first-party/same-origin), and Socket.IO authenticates via a short-lived signed single-purpose token fetched from `POST /api/v1/auth/ws-token` over the proxied REST channel.
- **CSRF Protection:** State-changing cookie-authenticated requests validate `Origin`/`Referer` headers and require `Content-Type: application/json` (or custom header `X-Requested-With`), blocking cross-site form submissions.
- **Rate Limiting:** Auth endpoints (`/auth/login`, `/auth/register`) enforce strict per-IP/per-email Redis rate limits via `@fastify/rate-limit`.

---

## 3. REST Endpoint Map

### 3.1 Health & System
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/health` | Public | Liveness & DB/Redis/ML status summary |

### 3.2 Authentication & Settings
| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public | Create user account + set session cookie |
| `POST` | `/api/v1/auth/login` | Public | Verify credentials + set session cookie |
| `POST` | `/api/v1/auth/logout` | Session | Clear session cookie + audit log |
| `GET` | `/api/v1/auth/me` | Session | Return current user profile & preferences |
| `POST` | `/api/v1/auth/ws-token` | Session | Issue short-lived (60s) Socket.IO handshake JWT |
| `PATCH` | `/api/v1/settings/profile` | Session | Update name, notifications, default retention |
| `PATCH` | `/api/v1/settings/password` | Session | Change password (requires current password) |

### 3.3 Website & API Key Management
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/websites` | Session | List all websites owned by user |
| `POST` | `/api/v1/websites` | Session | Register website + seed default detection rules |
| `GET` | `/api/v1/websites/:websiteId` | Session+Owner | Get website config & connection health |
| `PATCH` | `/api/v1/websites/:websiteId` | Session+Owner | Update mode (`MONITOR`/`PROTECT`), `loginPaths`, `trustedProxies`, rate limits, retention |
| `DELETE` | `/api/v1/websites/:websiteId` | Session+Owner | Delete website and cascade all tenant data |
| `GET` | `/api/v1/websites/:websiteId/keys` | Session+Owner | List API keys (prefix, status, lastUsedAt — never raw key) |
| `POST` | `/api/v1/websites/:websiteId/keys` | Session+Owner | Create initial/additional API key + signing secret (returned once) |
| `POST` | `/api/v1/websites/:websiteId/keys/:keyId/rotate` | Session+Owner | Issue replacement key + set grace expiration on old key |
| `DELETE` | `/api/v1/websites/:websiteId/keys/:keyId` | Session+Owner | Immediately revoke an API key |

### 3.4 SDK Ingestion & Policy Sync (Machine-to-Machine)
| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/ingest/events` | API Key + HMAC | Ingest batched request metadata (`max 100 events/batch`); backend immediately converts `clientIp` -> `ipHash`/`ipMasked`/`ipEncrypted` and discards plaintext IP -> `202 Accepted` |
| `GET` | `/api/v1/sdk/policies` | API Key + HMAC | Fetch active website `mode`, rate-limit config, and server-decrypted active IP policies (`ETag` supported) |

**Required SDK Auth Headers:**
- `X-CG-Key-Prefix`: Public key prefix (e.g. `cg_live_8f3a1c`)
- `X-CG-Api-Key`: Full API key
- `X-CG-Timestamp`: Unix epoch milliseconds (rejected if drift > ±300s)
- `X-CG-Nonce`: UUID v4 / 16-byte random hex (checked in Redis `SET NX EX 360`)
- `X-CG-Signature`: `HMAC-SHA256(signingSecret, "${method}\n${path}\n${timestamp}\n${nonce}\n${sha256(rawBody)}")`

### 3.5 Traffic Monitoring & Analytics
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/websites/:websiteId/traffic` | Session+Owner | Paginated, sortable, filterable live traffic table (`search`, `classification`, `riskLevel`, `method`, `statusCode`, `from`, `to`) |
| `GET` | `/api/v1/websites/:websiteId/analytics/overview` | Session+Owner | KPI totals (total, legitimate, suspicious, blocked, active threats), timeline series, classification breakdown, threat distribution, top endpoints |
| `GET` | `/api/v1/analytics/aggregate` | Session+Owner | Multi-website aggregate overview across all websites owned by user |

### 3.6 Threats, Rules & IP Policies
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/websites/:websiteId/threats` | Session+Owner | List threats filtered by `status`, `severity`, `classification` |
| `GET` | `/api/v1/websites/:websiteId/threats/:threatId` | Session+Owner | Threat detail + evidence + correlated event timeline |
| `PATCH` | `/api/v1/websites/:websiteId/threats/:threatId` | Session+Owner | Update status (`OPEN`, `INVESTIGATING`, `RESOLVED`, `FALSE_POSITIVE`) |
| `GET` | `/api/v1/websites/:websiteId/rules` | Session+Owner | List detection rules & weights |
| `PATCH` | `/api/v1/websites/:websiteId/rules/:ruleId` | Session+Owner | Toggle rule or adjust weight/threshold |
| `GET` | `/api/v1/websites/:websiteId/policies` | Session+Owner | List allowlist, blocklist, and temporary IP policies |
| `POST` | `/api/v1/websites/:websiteId/policies` | Session+Owner | Create IP policy (`ALLOW`, `BLOCK`, `RATE_LIMIT`, optional `expiresAt`) |
| `DELETE` | `/api/v1/websites/:websiteId/policies/:policyId` | Session+Owner | Deactivate/remove policy & bump `policyVersion` |
| `GET` | `/api/v1/websites/:websiteId/audit-logs` | Session+Owner | Paginated security & policy audit trail |

### 3.7 AI Investigation Agent
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/websites/:websiteId/investigations` | Session+Owner | List past AI investigations for website |
| `GET` | `/api/v1/websites/:websiteId/investigations/:id` | Session+Owner | Get full investigation conversation & structured report |
| `POST` | `/api/v1/websites/:websiteId/investigations` | Session+Owner | Start new investigation (`threatId?`, `prompt`) using Gemini + 9 tools (or deterministic fallback) |
| `POST` | `/api/v1/websites/:websiteId/investigations/:id/messages` | Session+Owner | Continue conversational follow-up in existing investigation |

---

## 4. Internal ML Service Contract (`apps/ml-service`)

Called strictly by `apps/api` BullMQ workers over private network with `X-Internal-Secret`:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Model load status & active `modelVersion` |
| `POST` | `/api/v1/ml/score` | Score 7-feature behavioural vector via Isolation Forest -> `{ anomalyScore, isAnomaly, modelVersion, evaluatedFeatures, metadata }` |
| `POST` | `/api/v1/ml/evaluate` | Run evaluation metrics against validation dataset (dev/admin script usage) |

---

## 5. Socket.IO Real-Time Protocol

- **Handshake Auth:** Browser authenticates via either the `cg_session` cookie (same-origin/localhost) or a short-lived `auth.token` obtained from `POST /api/v1/auth/ws-token` (cross-origin free-tier hosting). Fastify/Socket.IO middleware verifies the JWT on `io.use(...)`; unauthenticated sockets are rejected before connection.
- **Room Subscription:** Client emits `website:subscribe` with `{ websiteId }`. Server queries PostgreSQL to confirm `website.userId === socket.user.id`; only then executes `socket.join("website:" + websiteId)`.
- **Server-to-Client Events:**
  - `traffic:batch` — Newly processed traffic event summaries (`<= 20` latest items per emit to avoid UI thrash)
  - `threat:created` — New high/medium threat alert
  - `threat:updated` — Threat risk/eventCount escalation or status update
  - `policy:updated` — Active policy/mode change notification
