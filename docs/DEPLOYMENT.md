# Deployment & Environment Guide — Crawler Guard AI

**Document ID:** CGAI-DEP-001  
**Version:** 1.0  
**Budget Constraint:** Free-First / Open-Source  
**Master Reference:** [PROJECT_MASTER_SPECIFICATION.md](./PROJECT_MASTER_SPECIFICATION.md)

---

## 1. Local Development Topology (`docker-compose.yml`)

| Service | Image / Runtime | Default Port | Purpose |
|---|---|---|---|
| `postgres` | `postgres:16-alpine` | `5432` | Primary relational database (`crawler_guard`) |
| `redis` | `redis:7-alpine` | `6379` | BullMQ queues, sliding windows, replay nonces |
| `api` (local `pnpm` or Docker) | Node.js 20+ (Fastify) | `4000` | REST API, Socket.IO, BullMQ workers, AI agent |
| `web` (local `pnpm` or Docker) | Node.js 20+ (Next.js) | `3000` | Cybersecurity dashboard |
| `ml-service` (Week 5+) | Python 3.11+ (FastAPI) | `8000` | Isolation Forest anomaly detection |

---

## 2. Environment Variables Blueprint (`.env.example`)

```env
# --- Database & Cache ---
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/crawler_guard?schema=public"
REDIS_URL="redis://localhost:6379"

# --- Backend Security ---
NODE_ENV="development"
API_PORT=4000
APP_ORIGIN="http://localhost:3000"
JWT_SECRET="replace-with-64-char-random-hex"
APP_ENCRYPTION_KEY="replace-with-32-byte-base64-key"
IP_HASH_PEPPER="replace-with-64-char-random-hex"
INTERNAL_ML_SECRET="replace-with-32-char-random-hex"

# --- Frontend ---
INTERNAL_API_URL="http://localhost:4000"
NEXT_PUBLIC_API_URL="/api/v1"
NEXT_PUBLIC_WS_URL="http://localhost:4000"

# --- ML Service ---
ML_SERVICE_URL="http://localhost:8000"
ML_REQUEST_TIMEOUT_MS=1200

# --- AI Investigation Agent (Optional: fallback works without key) ---
GEMINI_API_KEY=""
GEMINI_MODEL="gemini-2.5-flash"
```

---

## 3. Free-Tier Production Hosting Strategy

| Component | Recommended Free-Tier Option | Key Notes & Limitations |
|---|---|---|
| **Frontend (`apps/web`)** | **Vercel (Hobby)** | Automatic Next.js builds; set `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_WS_URL` pointing to backend URL |
| **Backend (`apps/api`)** | **Render (Free Web Service)** or **Fly.io** | Needs persistent WebSocket support (not serverless); note Render free tier spins down after 15m idle |
| **ML Service (`apps/ml-service`)** | **Render / Fly.io** or **Hugging Face Spaces (Docker)** | FastAPI container; `apps/api` circuit breaker ensures graceful fallback during cold wake-up |
| **PostgreSQL** | **Neon** or **Supabase** (Free tier) | Managed Postgres with pooled connection strings (`?sslmode=require`) |
| **Redis** | **Upstash Redis** (Free tier) | Enforce batched ingestion + tuned BullMQ intervals to stay within free command quota |

---

## 4. Production Deployment Checklist (Completed in Week 6)

- [ ] Provision managed PostgreSQL and run `pnpm prisma migrate deploy`
- [ ] Provision managed Redis (TLS `rediss://`)
- [ ] Generate cryptographically random `JWT_SECRET`, `APP_ENCRYPTION_KEY`, `IP_HASH_PEPPER`, `INTERNAL_ML_SECRET`
- [ ] Configure `APP_ORIGIN` strictly to deployed Vercel HTTPS domain
- [ ] Deploy `apps/ml-service` with pre-trained Isolation Forest `.joblib` artifact
- [ ] Deploy `apps/api` and verify `/api/v1/health`
- [ ] Deploy `apps/web` and verify login, Socket.IO connection, and live demo ingestion
- [ ] Verify end-to-end flow: Demo Site -> SDK -> API -> Postgres -> Detection -> Dashboard -> AI Investigation
