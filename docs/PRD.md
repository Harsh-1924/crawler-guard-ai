# Product Requirements Document (PRD) — Crawler Guard AI

**Document ID:** CGAI-PRD-001  
**Version:** 1.0  
**Status:** Baseline Approved Architecture Specification  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. Executive Summary

Crawler Guard AI is an AI-powered website security, bot detection, and traffic monitoring SaaS platform. Developers integrate a lightweight, framework-independent TypeScript SDK into their web applications (starting with Express and Fastify) to inspect incoming HTTP traffic metadata, enforce configured security policies locally, and stream sanitized telemetry to the Crawler Guard backend. The platform scores behavioural risk, detects scraping and credential abuse, augments rules with Python Isolation Forest anomaly detection, and provides an evidence-grounded Google Gemini security analyst for threat investigation and human-approved mitigation.

---

## 2. Target Personas & Jobs-to-be-Done

| Persona | Core Need | Primary Workflows |
|---|---|---|
| **Website Owner** | Visibility into human vs. bot traffic and simple protection toggles without DevOps overhead | Register website, toggle Monitor/Protect mode, review Overview Dashboard, approve IP blocks |
| **Application Developer** | Drop-in middleware with minimal latency overhead and zero crash risk | Generate API key, copy SDK snippet, verify live events in dashboard, rotate keys |
| **Security Analyst** | Understand *why* an IP or pattern was flagged and inspect supporting request timelines | Inspect Threat Intelligence details, query AI Investigation Agent, manage temporary IP policies |
| **Small Business Operator** | Affordable, understandable bot/scraping protection using free-first infrastructure | Monitor login abuse and aggressive scrapers, export/read 24h security summaries |

---

## 3. Functional Requirements (MVP)

### 3.1 Authentication & Account Management
- **FR-AUTH-01:** Users can register with email, password, and display name.
- **FR-AUTH-02:** Users can log in and receive secure HTTP-only cookie sessions (or short-lived JWT + refresh rotation) and log out cleanly.
- **FR-AUTH-03:** Protected dashboard routes redirect unauthenticated users to login; API endpoints enforce authentication middleware.
- **FR-AUTH-04:** Users can view/update profile basics, change password, configure notification preferences, and manage default retention settings.

### 3.2 Multi-Website Management & API Keys
- **FR-SITE-01:** An authenticated user can register multiple websites (`name`, `domain`, `loginPaths`, `trustedProxies`, `mode`, `retentionDays`).
- **FR-SITE-02:** Each website generates scoped API keys; raw keys/secrets are displayed **once** at creation.
- **FR-SITE-03:** Users can rotate API keys with a configurable grace window or revoke compromised keys immediately.
- **FR-SITE-04:** Each website displays tailored Express/Fastify SDK integration instructions and live connection health (`lastEventAt`).
- **FR-SITE-05:** Users can toggle each website between `MONITOR` (default: log & alert only) and `PROTECT` (enforce rate-limits & IP policies).

### 3.3 Security SDK & Traffic Collection
- **FR-SDK-01:** Framework-independent core package (`@crawler-guard/sdk`) with official Express and Fastify adapters.
- **FR-SDK-02:** Collect safe metadata only: method, normalized path, status code, latency, User-Agent, safe header flags (e.g., `hasAcceptLanguage`, `hasReferer`), timestamp, pseudonymous/client IP (respecting trusted proxy configuration).
- **FR-SDK-03:** Never collect passwords, cookies, `Authorization` headers, or full request bodies.
- **FR-SDK-04:** Batch and send events asynchronously with retry/backoff, bounded memory queue, and fail-open behavior on backend failure.
- **FR-SDK-05:** Sign ingestion requests with timestamp + nonce + HMAC signature for replay resistance.
- **FR-SDK-06:** Periodically sync active website policies and mode from backend to enforce allowlist/blocklist/rate-limit locally without blocking on per-request network calls.

### 3.4 Detection Engine & Risk Scoring
- **FR-DET-01:** Evaluate deterministic rules and sliding-window behavioural signals:
  - High request frequency (default weight: 40)
  - Login abuse / credential stuffing signals (default weight: 30)
  - Sequential scraping patterns (default weight: 20)
  - Repeated endpoint failures (default weight: 15)
  - Suspicious User-Agent signals (default weight: 10)
- **FR-DET-02:** Deduplicate signals within configurable time windows so repeated triggers do not artificially inflate scores.
- **FR-DET-03:** Compute bounded risk score (`0–100`) mapped to `LOW` (0–29), `MEDIUM` (30–59), and `HIGH` (60–100).
- **FR-DET-04:** Classify traffic into: `LEGITIMATE_VISITOR`, `KNOWN_CRAWLER`, `SUSPICIOUS_AUTOMATION`, `AGGRESSIVE_SCRAPER`, `POSSIBLE_CREDENTIAL_ATTACK`, `UNKNOWN_TRAFFIC`. Never classify a crawler as legitimate solely by User-Agent string.
- **FR-DET-05:** Create or update grouped `Threat` incidents with explicit triggering reasons and evidence links when risk thresholds are crossed.

### 3.5 Security Policies & Enforcement
- **FR-POL-01:** Support per-website IP `ALLOW`, `BLOCK`, and `RATE_LIMIT` policies, permanent or temporary (`expiresAt`).
- **FR-POL-02:** Support configurable per-website rate-limiting rules (requests per window).
- **FR-POL-03:** In `MONITOR` mode, log simulated enforcement decisions (`WOULD_BLOCK` / `MONITOR`) without rejecting visitor requests. In `PROTECT` mode, SDK enforces active `BLOCK` (403) and `RATE_LIMIT` (429) policies.
- **FR-POL-04:** Record every policy creation, update, expiration, revocation, key rotation, and mode change in `audit_logs`.

### 3.6 Analytics & Real-Time Dashboard
- **FR-ANA-01:** Overview dashboard metrics from real PostgreSQL aggregates: total requests, legitimate traffic, suspicious traffic, blocked requests, active threats, traffic timeline, threat distribution, classification breakdown, and top targeted endpoints.
- **FR-ANA-02:** Live Traffic Explorer with search, multi-filter (classification, risk level, method, status, date range), sorting, and cursor/page pagination.
- **FR-ANA-03:** Real-time updates via authenticated Socket.IO rooms scoped per `websiteId`.
- **FR-ANA-04:** Threat Intelligence list and incident detail view showing evidence, related events timeline, resolution workflow (`OPEN`, `INVESTIGATING`, `RESOLVED`, `FALSE_POSITIVE`), and AI investigation trigger.

### 3.7 Machine Learning Anomaly Detection
- **FR-ML-01:** Python FastAPI ML microservice extracting 7 behavioural features per actor/window: requests per window, average request interval, unique endpoints accessed, repeated endpoint ratio, failed request ratio, login endpoint frequency, and request burstiness.
- **FR-ML-02:** Train and evaluate an Isolation Forest model (`scikit-learn`) persisted via `joblib`, returning normalized anomaly score, `modelVersion`, evaluated features, and inference metadata.
- **FR-ML-03:** Supplement—never override—rule-based detection; require corroborating rule/behavioural evidence before elevating a threat.

### 3.8 AI Threat Investigation Agent
- **FR-AI-01:** Backend-controlled Google Gemini investigation agent using structured tool calling across 9 read-only/report tools (`getThreatDetails`, `getTrafficEvents`, `getIPActivity`, `getWebsiteConfiguration`, `getDetectionRules`, `getExistingPolicies`, `analyseRequestPatterns`, `generateThreatReport`, `recommendMitigation`).
- **FR-AI-02:** Conversational AI Assistant UI + per-threat "Investigate with AI" workflow, persisted in `investigations` history.
- **FR-AI-03:** AI distinguishes observed database evidence from analytical inference and cannot mutate policies directly; recommended mitigations require explicit user click/approval.
- **FR-AI-04:** Deterministic template-based fallback investigation report works even when `GEMINI_API_KEY` is missing or Gemini fails.

---

## 4. Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | SDK middleware adds minimal latency (< 2ms local path); event shipping is async/batched. |
| **Reliability** | Backend ingestion degrades gracefully; core app & detection work without ML service or Gemini API key. |
| **Security** | Strict server-side tenant isolation (`websiteId` + `userId`), Argon2 password hashing, Zod validation, encrypted HMAC secrets, prompt-injection isolation. |
| **UI / UX** | Dark-first cybersecurity theme (near-black canvas, neutral surfaces, restrained semantic status colors), responsive layout, explicit loading/empty/error/success states on every page. |
| **Cost** | 100% free-tier / open-source compatible local & cloud stack. |

---

## 5. Explicit Out-of-Scope (MVP)

- Global CDN edge network or DNS proxying
- Volumetric L3/L4/L7 enterprise DDoS mitigation
- Full signature-based WAF (SQLi/XSS payload inspection—since request bodies are intentionally not collected)
- Client-side browser JS fingerprinting / CAPTCHA challenges
- Paid third-party IP threat-intel feeds
- Autonomous destructive blocking without human-configured rules or approval

---

## 6. Acceptance Criteria Reference

MVP completion requires satisfying all 20 items in Section 19 of [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md), tracked in [TASKS.md](./TASKS.md).
