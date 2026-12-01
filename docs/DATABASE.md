# Database Architecture & Schema Specification — Crawler Guard AI

**Document ID:** CGAI-DB-001  
**Version:** 1.0  
**Engine:** PostgreSQL 16 + Prisma ORM (`prisma/schema.prisma`)  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. Design Principles

1. **UUID Primary Keys:** Every table uses `UUID` (`@id @default(uuid())`) to prevent sequential enumeration.
2. **Strict Tenant Isolation:** Every tenant-owned table (`websites` and all child tables) carries `websiteId` (or `userId`) with cascading foreign keys and composite indexes starting with `websiteId`.
3. **Standard Timestamps:** All entities maintain `createdAt` (`DateTime @default(now())`) and `updatedAt` (`DateTime @updatedAt`) where mutable.
4. **IP Privacy & Minimisation:**
   - Analytics, detection windows, and threat grouping use a deterministic keyed pseudonym `ipHash` (`HMAC-SHA256(SERVER_IP_PEPPER + websiteId, rawIp)`).
   - `ipMasked` stores a display-safe masked form (e.g., `203.0.113.x` or `2001:db8::x`) for UI visibility.
   - `ipEncrypted` (AES-256-GCM) is optional, stored only when needed for policy matching/incident inspection, and purged automatically on expiration of `websites.retentionDays`.
5. **Migration Discipline:** All schema changes go through Prisma Migrate (`prisma/migrations/`) with zero manual production DDL drift.

---

## 2. Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o{ websites : owns
    users ||--o{ investigations : initiates
    users ||--o{ audit_logs : triggers

    websites ||--o{ api_keys : authenticates_with
    websites ||--o{ traffic_events : collects
    websites ||--o{ threats : detects
    websites ||--o{ detection_rules : configures
    websites ||--o{ ip_policies : enforces
    websites ||--o{ investigations : scopes
    websites ||--o{ audit_logs : records

    threats ||--o{ traffic_events : groups
    threats ||--o{ investigations : analyzed_by
    ip_policies ||--o| threats : mitigated_from
```

---

## 3. Core Entities (Required 9 Tables)

### 3.1 `users`
Stores dashboard user accounts and global notification/retention preferences.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `email` | `VARCHAR(255)` | `UNIQUE`, lowercase normalized |
| `passwordHash` | `TEXT` | Argon2id hash |
| `name` | `VARCHAR(120)` | Display name |
| `defaultRetentionDays` | `INT` | Default `30` |
| `notifyOnHighRisk` | `BOOLEAN` | Default `true` |
| `lastLoginAt` | `TIMESTAMPTZ` | Nullable |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `UNIQUE(email)`

---

### 3.2 `websites`
Represents a monitored customer web application/domain owned by a user.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `userId` | `UUID` | FK -> `users.id` (`ON DELETE CASCADE`) |
| `name` | `VARCHAR(120)` | Human-friendly site name |
| `domain` | `VARCHAR(255)` | Canonical host/domain (e.g. `shop.example.com`) |
| `mode` | `ENUM` | `MONITOR` (default) \| `PROTECT` |
| `status` | `ENUM` | `ACTIVE` \| `PAUSED` |
| `loginPaths` | `TEXT[]` | Default `['/login', '/api/auth/login']` |
| `trustedProxies` | `TEXT[]` | Explicit CIDR/IPs trusted for `X-Forwarded-For` |
| `rateLimitMax` | `INT` | Default `120` requests per window |
| `rateLimitWindowSec` | `INT` | Default `60` seconds |
| `retentionDays` | `INT` | Default `30` (1–90 days configurable) |
| `policyVersion` | `INT` | Incremented on policy/rule/mode changes for SDK ETag sync |
| `lastEventAt` | `TIMESTAMPTZ` | Nullable; updated on ingest for connection health |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `(userId)`, `UNIQUE(userId, domain)`

---

### 3.3 `api_keys`
Stores hashed SDK credentials and encrypted HMAC signing secrets with rotation support.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `name` | `VARCHAR(80)` | e.g., `"Production API"`, `"Rotated Key"` |
| `keyPrefix` | `VARCHAR(24)` | Public lookup prefix e.g. `cg_live_8f3a1c` (`UNIQUE`) |
| `keyHash` | `CHAR(64)` | SHA-256 hash of full API key |
| `signingSecretEnc` | `TEXT` | AES-256-GCM encrypted HMAC signing secret |
| `status` | `ENUM` | `ACTIVE` \| `ROTATING` \| `REVOKED` |
| `expiresAt` | `TIMESTAMPTZ` | Nullable; used for rotation grace window |
| `lastUsedAt` | `TIMESTAMPTZ` | Nullable |
| `revokedAt` | `TIMESTAMPTZ` | Nullable |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `UNIQUE(keyPrefix)`, `(websiteId, status)`

---

### 3.4 `traffic_events`
Sanitized HTTP request metadata ingested from the SDK and enriched by the detection engine.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `threatId` | `UUID` | Nullable FK -> `threats.id` (`ON DELETE SET NULL`) |
| `ipHash` | `CHAR(64)` | Keyed HMAC-SHA256 pseudonym |
| `ipMasked` | `VARCHAR(64)` | Masked IP string (e.g. `203.0.113.x`) |
| `ipEncrypted` | `TEXT` | Nullable AES-256-GCM raw IP (subject to strict retention purge) |
| `method` | `VARCHAR(16)` | `GET`, `POST`, etc. |
| `path` | `VARCHAR(512)` | Normalized request path (query values stripped/sanitized) |
| `statusCode` | `INT` | HTTP response status (e.g., `200`, `401`, `403`, `429`) |
| `latencyMs` | `INT` | Nullable duration in ms |
| `userAgent` | `VARCHAR(512)` | Nullable raw/truncated UA string |
| `headerSignals` | `JSONB` | Safe boolean/count flags (`hasAcceptLang`, `hasReferer`, `isLoginPath`) |
| `riskScore` | `INT` | `0..100` |
| `riskLevel` | `ENUM` | `LOW` \| `MEDIUM` \| `HIGH` |
| `classification` | `ENUM` | `LEGITIMATE_VISITOR` \| `KNOWN_CRAWLER` \| `SUSPICIOUS_AUTOMATION` \| `AGGRESSIVE_SCRAPER` \| `POSSIBLE_CREDENTIAL_ATTACK` \| `UNKNOWN_TRAFFIC` |
| `actionTaken` | `ENUM` | `ALLOW` \| `MONITOR` \| `RATE_LIMIT` \| `BLOCK` |
| `triggeredSignals` | `JSONB` | Array of `{ signal, weight, reason }` |
| `mlAnomalyScore` | `DOUBLE PRECISION` | Nullable (`0.0..1.0`) |
| `mlModelVersion` | `VARCHAR(40)` | Nullable |
| `occurredAt` | `TIMESTAMPTZ` | Timestamp when SDK observed the request |
| `createdAt` | `TIMESTAMPTZ` | Server ingestion timestamp |

**Indexes:**
- `(websiteId, occurredAt DESC)` — primary timeline & live traffic query index
- `(websiteId, ipHash, occurredAt DESC)` — actor correlation & behavioural lookups
- `(websiteId, riskLevel, occurredAt DESC)` — risk filtering
- `(websiteId, path, occurredAt DESC)` — top endpoints analytics
- `(threatId)` — incident evidence lookup

---

### 3.5 `threats`
Grouped security incidents created when an actor/pattern crosses risk thresholds.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `ipHash` | `CHAR(64)` | Pseudonymous actor identifier |
| `ipMasked` | `VARCHAR(64)` | Display IP |
| `title` | `VARCHAR(180)` | Concise summary (e.g. `"Aggressive sequential scraping on /products/*"`) |
| `classification` | `ENUM` | Same `TrafficClassification` enum |
| `severity` | `ENUM` | `LOW` \| `MEDIUM` \| `HIGH` |
| `status` | `ENUM` | `OPEN` \| `INVESTIGATING` \| `RESOLVED` \| `FALSE_POSITIVE` |
| `riskScore` | `INT` | Peak/current risk score (`0..100`) |
| `mlAnomalyScore` | `DOUBLE PRECISION` | Nullable latest ML anomaly score |
| `eventCount` | `INT` | Count of correlated events |
| `targetEndpoints` | `TEXT[]` | Top affected paths |
| `evidenceSummary` | `JSONB` | Structured signals, rule weights, feature snapshot, reasons |
| `firstSeenAt` | `TIMESTAMPTZ` | First event timestamp |
| `lastSeenAt` | `TIMESTAMPTZ` | Most recent event timestamp |
| `resolvedAt` | `TIMESTAMPTZ` | Nullable |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:**
- `(websiteId, status, lastSeenAt DESC)`
- `(websiteId, severity, lastSeenAt DESC)`
- `(websiteId, ipHash, status)` — active threat grouping lookup

---

### 3.6 `detection_rules`
Per-website configurable rule weights, thresholds, and enablement toggles (seeded with defaults on website creation).

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `ruleKey` | `VARCHAR(64)` | `HIGH_FREQUENCY` \| `LOGIN_ABUSE` \| `SEQUENTIAL_SCRAPING` \| `SUSPICIOUS_UA` \| `REPEATED_FAILURES` |
| `name` | `VARCHAR(120)` | Human-readable rule label |
| `description` | `TEXT` | Explanation of what the rule detects |
| `enabled` | `BOOLEAN` | Default `true` |
| `weight` | `INT` | Initial defaults: `40`, `30`, `20`, `10`, `15` |
| `thresholdConfig` | `JSONB` | Window seconds, count thresholds, cooldown seconds |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `UNIQUE(websiteId, ruleKey)`

---

### 3.7 `ip_policies`
Per-website allowlist, blocklist, and temporary rate-limit/block policies synced to the SDK.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `sourceThreatId` | `UUID` | Nullable FK -> `threats.id` (`ON DELETE SET NULL`) |
| `ipHash` | `CHAR(64)` | Keyed HMAC-SHA256 of target IP |
| `ipMasked` | `VARCHAR(64)` | Masked representation for UI |
| `ipEncrypted` | `TEXT` | AES-256-GCM target IP/CIDR for SDK policy distribution |
| `action` | `ENUM` | `ALLOW` \| `BLOCK` \| `RATE_LIMIT` |
| `reason` | `VARCHAR(255)` | Human-readable justification |
| `isTemporary` | `BOOLEAN` | Default `false` |
| `expiresAt` | `TIMESTAMPTZ` | Nullable; required if `isTemporary = true` |
| `isActive` | `BOOLEAN` | Default `true` |
| `createdByUserId` | `UUID` | FK -> `users.id` (`ON DELETE SET NULL`) |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `(websiteId, isActive, expiresAt)`, `(websiteId, ipHash, isActive)`

---

### 3.8 `investigations`
Persisted AI or deterministic fallback threat investigations and conversational follow-ups.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | FK -> `websites.id` (`ON DELETE CASCADE`) |
| `userId` | `UUID` | FK -> `users.id` (`ON DELETE CASCADE`) |
| `threatId` | `UUID` | Nullable FK -> `threats.id` (`ON DELETE SET NULL`) |
| `title` | `VARCHAR(180)` | Summary of question or incident |
| `mode` | `ENUM` | `GEMINI_AI` \| `DETERMINISTIC_FALLBACK` |
| `status` | `ENUM` | `COMPLETED` \| `FAILED` |
| `messages` | `JSONB` | Ordered conversation turns `{ role, content, toolCalls?, createdAt }` |
| `report` | `JSONB` | Structured `{ summary, observedEvidence[], inference[], recommendations[] }` |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |
| `updatedAt` | `TIMESTAMPTZ` | Auto-updated |

**Indexes:** `(websiteId, createdAt DESC)`, `(threatId)`

---

### 3.9 `audit_logs`
Immutable append-only security audit trail for administrative, policy, and key actions.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `UUID` | PK |
| `websiteId` | `UUID` | Nullable FK -> `websites.id` (`ON DELETE CASCADE`) |
| `userId` | `UUID` | Nullable FK -> `users.id` (`ON DELETE SET NULL`) |
| `action` | `VARCHAR(80)` | e.g., `USER_LOGIN`, `API_KEY_ROTATED`, `IP_POLICY_CREATED`, `MODE_CHANGED`, `THREAT_RESOLVED` |
| `resourceType` | `VARCHAR(60)` | `USER` \| `WEBSITE` \| `API_KEY` \| `IP_POLICY` \| `THREAT` \| `DETECTION_RULE` |
| `resourceId` | `UUID` | Nullable target entity ID |
| `metadata` | `JSONB` | Before/after state summary (never secrets) |
| `actorIpMasked` | `VARCHAR(64)` | Masked admin IP |
| `createdAt` | `TIMESTAMPTZ` | Default `now()` |

**Indexes:** `(websiteId, createdAt DESC)`, `(userId, createdAt DESC)`

---

## 4. Retention, Deletion & Prisma Monorepo Strategy

1. **Retention Job:** A scheduled BullMQ repeatable job runs daily to:
   - Delete `traffic_events` older than `website.retentionDays` (`occurredAt < now() - retentionDays`).
   - Nullify `ipEncrypted` on resolved/aged `traffic_events` and inactive/expired `ip_policies` beyond raw-IP retention thresholds while preserving anonymized statistics (`ipHash`) and keeping `ipEncrypted` intact for active enforcement policies.
   - Mark expired temporary `ip_policies` (`expiresAt <= now()`) as `isActive = false` and bump `website.policyVersion`.
2. **Data Deletion:** Deleting a website cascades via PostgreSQL `ON DELETE CASCADE` to all keys, events, threats, rules, policies, investigations, and audit logs for that site.
3. **Prisma Location:** `prisma/schema.prisma` resides at the repository root (per Master Spec §15), with `apps/api` configured via root `package.json` `"prisma": { "schema": "prisma/schema.prisma" }` and generated client accessible cleanly across `apps/api`.
