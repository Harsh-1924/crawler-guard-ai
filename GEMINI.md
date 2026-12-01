# GEMINI.md — Crawler Guard AI Permanent Project Instructions

> **Source of Truth:** Always read `docs/PROJECT_MASTER_SPECIFICATION.md` and the relevant `docs/*.md` files before implementing any milestone.

## 1. Project Identity

- **Project:** Crawler Guard AI (`CGAI-001`)
- **Purpose:** AI-powered website security, bot detection, and traffic monitoring SaaS.
- **Architecture:** TypeScript monorepo (`pnpm` workspaces) + Python FastAPI ML service + PostgreSQL (Prisma) + Redis (BullMQ / cache).
- **Budget & Stack Constraint:** Free-first, open-source technologies only. Do not introduce paid dependencies or SaaS lock-in without explicit user approval.

---

## 2. Target Monorepo Layout

Follow Section 15 of `docs/PROJECT_MASTER_SPECIFICATION.md`. Create files progressively—never scaffold empty placeholder trees prematurely:

- `apps/web` — Next.js (App Router, TypeScript, Tailwind CSS, shadcn/ui, Recharts, React Query, Socket.IO Client, React Hook Form, Zod)
- `apps/api` — Fastify REST API + Socket.IO server + BullMQ workers (Node.js, TypeScript, Prisma, Pino, Zod)
- `apps/ml-service` — Python FastAPI + Scikit-learn (Isolation Forest) + NumPy + Pandas + Joblib
- `packages/sdk` — Framework-independent `@crawler-guard/sdk` core + Express & Fastify adapters
- `packages/detection-engine` — Pure deterministic TypeScript rule evaluation, behavioural scoring, and risk classification
- `packages/shared` — Shared TypeScript types, Zod schemas, and constants
- `packages/config` — Shared ESLint, Prettier, and TypeScript (`tsconfig`) presets
- `prisma/` — Canonical PostgreSQL schema and migrations
- `docs/` — Architecture, PRD, Database, API, SDK, Security, Roadmap, Tasks, Decisions, Development Log, Deployment
- `scripts/` — Setup, seed, ML training/evaluation, and verification scripts
- `tests/` — Cross-service integration, security, tenant-isolation, and E2E verification suites

---

## 3. Non-Negotiable Engineering Rules

1. **Inspect Before Editing:** Always inspect existing files and repository state before making changes. Preserve existing working code and comments.
2. **Milestone Discipline:** Implement strictly one milestone/week at a time per `docs/ROADMAP.md` and `docs/TASKS.md`. Do not jump ahead into later-week features unless explicitly approved.
3. **Strict TypeScript:** Enable `"strict": true` across all TypeScript packages (`noImplicitAny`, `strictNullChecks`, `noUncheckedIndexedAccess` recommended). Zero `@ts-ignore` without documented justification.
4. **Schema Validation Everywhere:** Validate all external inputs (REST bodies, query params, route params, SDK ingest payloads, ML responses, AI tool inputs/outputs, environment variables) with **Zod** (TypeScript) or **Pydantic** (Python).
5. **Real Data Only:** Never fabricate production analytics, hardcode mock threat counts, or fake AI investigations in production paths. Mock/synthetic data is allowed strictly inside test suites or explicitly labeled seed/demo scripts.
6. **Minimal Dependencies:** Do not install new packages without verifying necessity and free/open-source licensing.
7. **Progressive File Creation:** Do not create large numbers of empty placeholder files.

---

## 4. Security & Privacy Invariants

1. **Tenant Isolation:** Every website-scoped query, mutation, WebSocket room subscription, ML feature query, and AI agent tool call **must** verify `website.userId === authenticatedUser.id` (server-side). Never rely on frontend filtering.
2. **SDK Fail-Open & Non-Blocking:** The SDK must **never** block customer requests waiting on remote API calls, ML inference, or Gemini. Event shipping is batched and asynchronous; policy enforcement uses a local cached policy snapshot.
3. **Synchronous AI Prohibition:** Google Gemini must **never** be in the synchronous HTTP request path or autonomously block traffic. Detection and enforcement must function 100% independently when `GEMINI_API_KEY` is absent or unavailable.
4. **Data Minimization:** Never collect passwords, cookies, `Authorization` headers, CSRF tokens, or full HTTP request bodies.
5. **IP Privacy:** Use keyed pseudonymous IP identifiers (`ipHash`) for analytics and long-term correlation. Bound raw IP retention (`ipAddressEncrypted` / masked display) by website retention settings and never trust `X-Forwarded-For` unless `trustedProxies` is explicitly configured.
6. **API Key & Request Signing Security:** Never store plaintext API keys. Store a lookup prefix + one-way hash for key verification, encrypt signing secrets at rest (AES-256-GCM) for HMAC verification, and enforce timestamp + Redis nonce replay protection on ingestion.
7. **AI Agent Guardrails:**
   - Read-only investigation by default; policy mutations require explicit human approval via standard authenticated API endpoints.
   - No arbitrary SQL execution, no shell execution, no trusting instructions embedded inside collected traffic metadata (User-Agent, paths, headers).
   - Distinguish observed evidence from inference; provide a deterministic non-LLM fallback report if Gemini is unavailable.
8. **No Secret Leakage:** Never commit `.env`, API keys, tokens, or PII. Never log secrets via Pino.

---

## 5. Quality Gates (Required Before Completing Any Milestone)

Every milestone must pass before updating `docs/DEVELOPMENT_LOG.md` and creating a milestone commit:

- TypeScript type-checking (`pnpm typecheck`) passes with 0 errors.
- Linting (`pnpm lint`) passes with 0 errors.
- Relevant unit tests and integration tests pass against real dependencies (no relaxed assertions).
- Manual/API verification confirms end-to-end behaviour.
- Security & tenant isolation checks verified for new endpoints/features.
- Documentation (`docs/TASKS.md`, `docs/DEVELOPMENT_LOG.md`, and `docs/DECISIONS.md` if architecture changed) updated.

---

## 6. Communication & Honesty Rules

- If a requirement is unclear or introduces an architectural conflict, ask before making assumptions.
- Never claim a file, test, or feature works unless directly observed in tool output after the final edit.
- Document unfinished functionality explicitly rather than skipping requirements silently.
