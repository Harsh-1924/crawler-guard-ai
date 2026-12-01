# SDK Architecture & Integration Strategy — Crawler Guard AI

**Document ID:** CGAI-SDK-001  
**Version:** 1.0  
**Package:** `@crawler-guard/sdk` (`packages/sdk`)  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. Design Objectives

1. **Framework-Independent Core:** All metadata extraction, sanitization, local policy evaluation, rate limiting, HMAC request signing, and asynchronous batching live in `packages/sdk/src/core/` with zero Express or Fastify imports.
2. **Thin Framework Adapters:**
   - `@crawler-guard/sdk/express` -> Express middleware (`app.use(crawlerGuardMiddleware(client))`)
   - `@crawler-guard/sdk/fastify` -> Fastify plugin (`fastify.register(crawlerGuardPlugin, { client })`)
3. **Zero Blocking on Backend/ML/AI:** Incoming visitor requests never wait on remote HTTP ingestion, ML scoring, or Gemini.
4. **Fail-Open Reliability:** If Crawler Guard API is unreachable, slow, or misconfigured, the customer website continues serving traffic normally.
5. **Privacy by Default:** Never reads or transmits request bodies, cookies, `Authorization` headers, or query parameter values containing secrets.

---

## 2. Package Architecture

```
packages/sdk/
├── src/
│   ├── core/
│   │   ├── client.ts          # CrawlerGuardClient lifecycle, start/stop/flush
│   │   ├── batcher.ts         # Bounded ring buffer + timer/size flush + exponential backoff
│   │   ├── policy-cache.ts    # Periodic ETag policy sync + local sliding-window rate limiter
│   │   ├── signer.ts          # HMAC-SHA256 + timestamp + nonce header generator
│   │   ├── extractor.ts       # Safe request metadata extractor + trusted proxy IP resolver
│   │   └── local-rules.ts     # Fast O(1) local checks (allow/block/rate-limit/mode)
│   ├── adapters/
│   │   ├── express.ts         # Express req/res hook
│   │   └── fastify.ts         # Fastify onRequest + onResponse hooks
│   └── index.ts
```

---

## 3. Request Lifecycle Inside Customer App

1. **Request Enters Middleware/Hook (`onRequest`):**
   - Resolve client IP strictly using `trustedProxies` configuration (default: direct socket `remoteAddress`; only parse `X-Forwarded-For` right-to-left if immediate peer IP matches configured `trustedProxies`).
   - Check local cached policy snapshot (`PolicyCache`):
     - If IP matches active `ALLOW` policy -> bypass blocking/rate-limiting, tag `actionTaken = ALLOW`.
     - If `mode === 'PROTECT'`:
       - If IP matches active `BLOCK` policy -> return `403 Forbidden` immediately and enqueue telemetry event (`actionTaken = BLOCK`).
       - If IP exceeds local rate-limit counter (`rateLimitMax` / `rateLimitWindowSec` or IP-specific `RATE_LIMIT` policy) -> return `429 Too Many Requests` (`Retry-After` header) and enqueue telemetry event (`actionTaken = RATE_LIMIT`).
     - If `mode === 'MONITOR'`: record simulated decision (`MONITOR`) and allow request through untouched.
2. **Response Finishes (`res.on('finish')` / `onResponse`):**
   - Measure latency (`Date.now() - startMs`) and capture `statusCode`.
   - Extract safe metadata (`method`, sanitized `path` without query tokens, `statusCode`, `latencyMs`, truncated `userAgent`, safe boolean `headerSignals`).
   - Push event into bounded `EventBatcher` queue (e.g., max buffer `1000` events; oldest dropped if overflowed to protect customer RAM).
3. **Background Flush (`EventBatcher`):**
   - Flushes every `flushIntervalMs` (default `3000ms`) or when `batchSize` (default `25`, max `100`) is reached.
   - Signs payload with `X-CG-Key-Prefix`, `X-CG-Api-Key`, `X-CG-Timestamp`, `X-CG-Nonce`, `X-CG-Signature`.
   - Retries transient `5xx`/network failures up to 3 times with jittered backoff; drops batch safely if backend remains unreachable.
   - Exposes `await client.shutdown()` for graceful process exit (`SIGTERM`/`SIGINT` flush).

---

## 4. Trusted Proxy & Path Sanitization Rules

- **IP Extraction:** Never blindly accept `X-Forwarded-For` or `X-Real-IP` because attackers trivially spoof those headers. Only traverse `X-Forwarded-For` when the SDK is initialized with `trustedProxies: [...]` (or synced from website settings) and the direct socket IP is in that trusted list.
- **Path Normalization:** Strip query string values by default (`collectQueryKeysOnly` or strip `?token=...`) so password-reset tokens or session IDs in URLs never leak into `traffic_events`.
- **IP Handling Boundary:** The SDK sends resolved `clientIp` inside the TLS + HMAC-signed ingest batch; `apps/api` immediately converts it into keyed `ipHash` + `ipMasked` (and bounded `ipEncrypted` where configured) without ever storing or logging plaintext `clientIp`.
- **Header Allowlist:** Only inspect presence/shape of benign headers (`Accept-Language`, `Referer` host presence, `Accept`, `User-Agent`). Explicitly ignore `Cookie`, `Authorization`, `X-Api-Key`, `Proxy-Authorization`.

---

## 5. Developer Integration Examples

### Express Integration
```ts
import express from 'express';
import { CrawlerGuardClient } from '@crawler-guard/sdk';
import { crawlerGuardExpress } from '@crawler-guard/sdk/express';

const app = express();
const guard = new CrawlerGuardClient({
  endpoint: process.env.CRAWLER_GUARD_URL!,
  apiKey: process.env.CRAWLER_GUARD_API_KEY!,
  signingSecret: process.env.CRAWLER_GUARD_SIGNING_SECRET!,
  trustedProxies: ['127.0.0.1'],
});

app.use(crawlerGuardExpress(guard));
```

### Fastify Integration
```ts
import Fastify from 'fastify';
import { CrawlerGuardClient } from '@crawler-guard/sdk';
import { crawlerGuardFastify } from '@crawler-guard/sdk/fastify';

const fastify = Fastify();
const guard = new CrawlerGuardClient({
  endpoint: process.env.CRAWLER_GUARD_URL!,
  apiKey: process.env.CRAWLER_GUARD_API_KEY!,
  signingSecret: process.env.CRAWLER_GUARD_SIGNING_SECRET!,
});

await fastify.register(crawlerGuardFastify, { client: guard });
```

---

## 6. Policy Sync & Key Rotation Strategy

- **Policy Sync:** `PolicyCache` polls `GET /api/v1/sdk/policies` every `30s` with `If-None-Match: "<policyVersion>"`. On `304 Not Modified`, zero payload is transferred. The backend decrypts active `ip_policies` (`ipEncrypted`) server-side for the authenticated website's SDK so local exact-IP/CIDR matching works without distributing `APP_ENCRYPTION_KEY` or `IP_HASH_PEPPER`.
- **Zero-Downtime Key Rotation:** When a user rotates an API key in the dashboard, the old key transitions to `ROTATING` with a configurable grace period (e.g., 24 hours). Both old and new keys are accepted during rotation until the customer deploys the new key and revokes/expires the old one.
