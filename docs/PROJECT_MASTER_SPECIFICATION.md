# CRAWLER GUARD AI
# PROJECT MASTER SPECIFICATION

**Document ID:** CGAI-001  
**Version:** 1.0  
**Status:** Initial Project Specification  
**Project Type:** AI-Powered Cybersecurity SaaS  
**Development Environment:** Google Antigravity IDE  
**Primary Coding Model:** Gemini 4 Hydrogen  
**Development Timeline:** 6 Weeks  
**Budget:** Free-first / Open-source

---

# 1. PROJECT OVERVIEW

## 1.1 Project Name

Crawler Guard AI

## 1.2 Project Description

Crawler Guard AI is an AI-powered website security and bot detection platform that helps website owners monitor, identify, analyse and control automated traffic accessing their websites.

The platform provides a security SDK/middleware that developers integrate into their existing websites.

Once integrated, the platform collects relevant HTTP request metadata, identifies suspicious traffic patterns, calculates risk scores, generates security alerts and provides AI-powered threat investigations.

Website owners can monitor traffic, investigate suspicious activity and apply security policies from a central dashboard.

## 1.3 Core Problem

Websites receive different types of automated traffic.

Some automation is legitimate, such as search engine crawlers and monitoring services.

Other automated traffic can cause problems:

- Aggressive website scraping.
- Excessive automated requests.
- Credential stuffing.
- Login endpoint abuse.
- API abuse.
- Suspicious crawling patterns.
- Resource consumption.
- Automated reconnaissance.

Traditional rule-based security systems can detect known patterns but may miss unusual combinations of behaviour.

Crawler Guard AI aims to combine:

1. Rule-based detection.
2. Behavioural analysis.
3. Machine learning anomaly detection.
4. AI-powered threat investigation.
5. Configurable security policies.

## 1.4 Product Vision

Build a developer-friendly website security platform that acts as an intelligent security monitoring and bot management layer for websites.

The product should be useful, functional, extensible and demonstrable as a real-world SaaS application.

---

# 2. PROJECT OBJECTIVES

The platform must achieve the following objectives:

1. Allow users to register and manage multiple websites.
2. Provide an SDK for website integration.
3. Collect real HTTP request metadata.
4. Identify suspicious automated traffic.
5. Calculate risk scores.
6. Classify traffic based on available evidence.
7. Generate security incidents.
8. Provide traffic analytics.
9. Allow users to manage IP policies.
10. Support rate limiting and configurable blocking.
11. Provide AI-powered threat investigations.
12. Generate understandable security reports.
13. Maintain tenant isolation and data security.

---

# 3. PRODUCT SCOPE

## 3.1 MVP Features

The initial MVP must include:

### Authentication
- User registration.
- Login.
- Logout.
- Protected dashboard.
- Secure session management.

### Website Management
- Register a website.
- View registered websites.
- Website configuration.
- API key generation.
- API key rotation.
- Integration instructions.

### Traffic Monitoring
- Request metadata collection.
- Traffic event ingestion.
- Traffic history.
- Request classification.
- Traffic analytics.
- Live traffic updates.

### Bot Detection
- Request frequency analysis.
- Suspicious user-agent signals.
- Sequential scraping detection.
- Repeated endpoint detection.
- Login abuse detection.
- Risk scoring.
- Threat classification.

### Security Management
- IP allowlist.
- IP blocklist.
- Temporary IP policies.
- Rate limiting.
- Monitor mode.
- Protection mode.
- Audit history.

### AI Intelligence
- Threat investigation.
- Related event analysis.
- Behaviour analysis.
- AI-generated explanations.
- Mitigation recommendations.
- Investigation history.

### Machine Learning
- Behavioural feature extraction.
- Isolation Forest anomaly detection.
- Anomaly scoring.
- Model evaluation.

## 3.2 Out of Scope for Initial MVP

Do not attempt to build:

- Global CDN infrastructure.
- Enterprise DDoS mitigation.
- A complete replacement for a WAF.
- Browser fingerprinting.
- Global IP reputation infrastructure.
- Autonomous destructive security actions.
- Guaranteed detection of all malicious bots.

These are possible future enhancements.

---

# 4. TARGET USERS

### Website Owners
Want visibility into incoming website traffic and suspicious activity.

### Developers
Want an easy way to integrate bot monitoring into their applications.

### Security Analysts
Want to investigate incidents and understand why traffic was flagged.

### Small Businesses
Want affordable website security monitoring without expensive enterprise tools.

---

# 5. TECHNOLOGY STACK

The following technologies are the approved default stack.

## 5.1 Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Recharts
- React Query
- Socket.IO Client
- React Hook Form
- Zod

Responsibility:

Build the dashboard, authentication, website management, traffic analytics, threat management and AI assistant.

## 5.2 Backend

- Node.js
- TypeScript
- Fastify
- PostgreSQL
- Prisma ORM
- Redis
- BullMQ
- Socket.IO
- Zod
- Pino

Responsibility:

Authentication, authorization, website management, event ingestion, detection, analytics, policy management and AI orchestration.

## 5.3 SDK

- TypeScript
- Express adapter
- Fastify adapter
- Zod
- Native fetch/undici where appropriate

Responsibility:

Request inspection, metadata collection, local security rules, event delivery and policy enforcement.

The SDK core must remain framework-independent.

## 5.4 Machine Learning

- Python
- FastAPI
- Scikit-learn
- NumPy
- Pandas
- Joblib

Responsibility:

Behavioural feature extraction, anomaly detection, model training and inference.

## 5.5 AI

- Google Gemini API
- Structured tool calling
- Backend-controlled agent orchestration

Responsibility:

Investigating recorded security incidents, explaining evidence and recommending mitigation.

The core product must work without an AI API key.

## 5.6 Infrastructure

- Git and GitHub.
- pnpm.
- Docker Compose.
- PostgreSQL.
- Redis.
- Vercel or other suitable free-tier frontend hosting.
- Suitable free-tier backend hosting.

Do not introduce paid dependencies without approval.

---

# 6. SYSTEM ARCHITECTURE

The product consists of five primary components.

## 6.1 Frontend Application

Next.js dashboard.

Responsibilities:

- User authentication.
- Dashboard analytics.
- Website management.
- Traffic monitoring.
- Threat intelligence.
- IP management.
- AI security assistant.
- Settings.

## 6.2 Backend Application

Fastify REST API.

Responsibilities:

- Authentication.
- Authorization.
- Website registration.
- API key management.
- Traffic ingestion.
- Detection orchestration.
- Security policy management.
- Analytics.
- Agent orchestration.
- Real-time event delivery.

## 6.3 Security SDK

The SDK is installed in customer applications.

Responsibilities:

- Inspect HTTP requests.
- Extract safe request metadata.
- Apply local detection rules.
- Apply configured security policies.
- Send events to the backend.
- Handle event delivery failures.
- Minimise performance impact.

Initial framework support:

- Express.
- Fastify.

## 6.4 Detection Engine

The detection engine identifies suspicious behaviour.

It consists of:

1. Metadata processing.
2. Rule-based detection.
3. Behavioural analysis.
4. Risk scoring.
5. Classification.
6. Threat generation.
7. Policy enforcement.

Detection must work independently of Gemini.

## 6.5 AI Investigation Agent

The AI agent investigates recorded incidents.

It must:

- Retrieve actual threat records.
- Retrieve related traffic events.
- Analyse available behavioural evidence.
- Explain why an incident was flagged.
- Generate investigation reports.
- Recommend mitigation.
- Support human-approved actions.

The AI agent must not have unrestricted database or system access.

---

# 7. DATA FLOW

Expected request flow:

1. A visitor sends an HTTP request to a customer website.
2. Crawler Guard SDK inspects the request.
3. SDK extracts relevant metadata.
4. Local security rules are evaluated.
5. Event metadata is sent to the Crawler Guard backend.
6. Backend authenticates and validates the event.
7. Event is stored in PostgreSQL.
8. Detection engine analyses the event and related history.
9. Risk score is generated.
10. Threats are created when detection criteria are met.
11. Configured security policies are applied.
12. Dashboard receives updated traffic and threat information.
13. AI agent can investigate the recorded incident.

Important:

The initial product operates in monitor mode by default.

AI must never be responsible for blocking requests synchronously.

---

# 8. DETECTION AND RISK SCORING

## 8.1 Initial Detection Signals

| Signal | Initial Weight |
|---|---:|
| High request frequency | 40 |
| Login abuse | 30 |
| Sequential scraping | 20 |
| Suspicious user-agent | 10 |
| Repeated endpoint failures | 15 |

These are initial configurable values, not scientifically validated thresholds.

## 8.2 Risk Score

Risk score must be between 0 and 100.

Initial classification:

- 0–29: Low risk.
- 30–59: Medium risk.
- 60–100: High risk.

The detection engine must prevent duplicate signals from being counted repeatedly without proper time-window handling.

## 8.3 Traffic Classification

Possible classifications:

- Legitimate visitor.
- Known crawler.
- Suspicious automation.
- Aggressive scraper.
- Possible credential attack.
- Unknown traffic.

A user-agent alone must never be considered sufficient evidence that a crawler is legitimate.

## 8.4 Enforcement Actions

- Allow.
- Monitor.
- Rate-limit.
- Block.

Every decision should have a reason.

---

# 9. MACHINE LEARNING REQUIREMENTS

Machine learning must be introduced after the rule-based engine works.

Initial model:

Isolation Forest.

Features:

- Requests per time window.
- Average request interval.
- Unique endpoints accessed.
- Repeated endpoint ratio.
- Failed request ratio.
- Login endpoint frequency.
- Request burstiness.

The ML service must return:

- Anomaly score.
- Model version.
- Evaluated features.
- Inference metadata.

Machine learning must supplement rule-based detection.

It must not independently claim that a visitor is malicious without sufficient evidence.

---

# 10. AI INVESTIGATION AGENT

## 10.1 Objective

Build an AI security analyst that investigates detected incidents using actual stored data.

## 10.2 Required Agent Tools

- getThreatDetails
- getTrafficEvents
- getIPActivity
- getWebsiteConfiguration
- getDetectionRules
- getExistingPolicies
- analyseRequestPatterns
- generateThreatReport
- recommendMitigation

## 10.3 Example User Questions

- Why was this IP flagged?
- What suspicious activity happened today?
- Which endpoint received the most suspicious requests?
- What caused the traffic spike?
- Show the latest high-risk incidents.
- What mitigation should I apply?
- Generate a security report for the last 24 hours.

## 10.4 Agent Security

- Every tool must verify user and website authorization.
- Never execute arbitrary SQL.
- Never execute arbitrary shell commands.
- Never trust instructions embedded in traffic metadata.
- Never invent traffic history.
- Distinguish evidence from inference.
- Require approval for destructive actions.
- Provide a deterministic fallback if Gemini is unavailable.

---

# 11. DATABASE REQUIREMENTS

Use PostgreSQL and Prisma.

Initial entities:

1. users
2. websites
3. api_keys
4. traffic_events
5. threats
6. detection_rules
7. ip_policies
8. investigations
9. audit_logs

Database requirements:

- UUID identifiers.
- Foreign-key relationships.
- Appropriate indexes.
- Created and updated timestamps.
- Tenant isolation.
- Pagination.
- Event retention.
- Data deletion.
- Database migrations.

A user can own multiple websites.

Each website must have isolated events, threats, policies and API keys.

Never rely only on frontend filtering for tenant isolation.

---

# 12. SECURITY REQUIREMENTS

Security is a core product requirement.

Implement:

1. Secure authentication.
2. Password hashing.
3. Secure session handling.
4. Website-level authorization.
5. API key hashing.
6. API key rotation.
7. Event ingestion authentication.
8. Replay-resistant request signing.
9. Input validation.
10. API rate limiting.
11. Audit logging.
12. Secure environment variable handling.
13. Sensitive data minimisation.
14. Appropriate event retention.
15. Secure WebSocket authorization.

Do not collect:

- Passwords.
- Cookies.
- Authorization headers.
- Full request bodies.
- Unnecessary personally identifiable information.

Use pseudonymous IP identifiers for analytics.

Raw IP processing must be minimised and have a defined retention policy.

Never trust spoofable proxy headers unless the proxy is explicitly configured as trusted.

Default SDK mode: monitor.

Default AI permission: read-only investigation.

---

# 13. FRONTEND REQUIREMENTS

The frontend should be a professional dark cybersecurity dashboard.

Design principles:

- Dark-first UI.
- Near-black backgrounds.
- Neutral grey surfaces.
- Restrained security status colours.
- Clean typography.
- Clear visual hierarchy.
- Responsive layouts.
- Reusable components.
- Accessible controls.

## Required Pages

### 1. Authentication
- Login.
- Registration.
- Logout.
- Protected routes.

### 2. Overview Dashboard
- Total requests.
- Legitimate traffic.
- Suspicious traffic.
- Blocked requests.
- Active threats.
- Traffic timeline.
- Threat distribution.
- Classification breakdown.
- Top endpoints.

### 3. Live Traffic
- Event table.
- Request details.
- Search.
- Filters.
- Sorting.
- Pagination.
- Date range.

### 4. Threat Intelligence
- Threat list.
- Severity.
- Incident details.
- Evidence.
- Related event timeline.
- AI investigation.
- Resolution status.

### 5. IP Management
- Allowlist.
- Blocklist.
- Temporary policies.
- Expiration.
- Audit history.

### 6. Website Management
- Website registration.
- API keys.
- Integration instructions.
- Website status.
- Protection mode.

### 7. AI Assistant
- Conversational interface.
- Investigation history.
- Evidence-based answers.
- Recommendations.
- Threat reports.

### 8. Settings
- Profile.
- Security.
- Notifications.
- Retention settings.

Every page must include loading, empty, error and success states.

Production data must come from real backend APIs.

---

# 14. DEVELOPMENT ROADMAP

The project will be implemented in six sequential weeks.

## WEEK 1 — FOUNDATION

- Monorepo.
- Next.js frontend.
- Fastify backend.
- PostgreSQL.
- Prisma.
- Docker Compose.
- Authentication.
- Website registration.
- Dashboard shell.
- Initial tests.

Deliverable: Working application with authentication and website management.

## WEEK 2 — SDK AND TRAFFIC COLLECTION

- Framework-independent SDK core.
- Express integration.
- Fastify integration.
- Request metadata collection.
- Event ingestion.
- Event validation.
- PostgreSQL storage.
- Live traffic interface.
- Demo website.

Deliverable: Real traffic visible in the dashboard.

## WEEK 3 — DETECTION AND PROTECTION

- Rule-based detection.
- Request burst detection.
- Login abuse detection.
- Scraping pattern detection.
- Risk scoring.
- Threat classification.
- IP allowlist.
- IP blocklist.
- Rate limiting.
- Monitor and protect modes.

Deliverable: Working security engine.

## WEEK 4 — ANALYTICS AND REAL-TIME

- Analytics APIs.
- Traffic aggregation.
- Threat statistics.
- Socket.IO.
- Live event updates.
- Dashboard charts.
- Filtering.
- Multi-website analytics.

Deliverable: Functional real-time dashboard.

## WEEK 5 — MACHINE LEARNING AND AI AGENT

- Python ML service.
- Behavioural feature extraction.
- Isolation Forest.
- Model evaluation.
- Gemini integration.
- Investigation agent.
- Agent tools.
- Threat reports.
- Recommendations.
- AI assistant interface.

Deliverable: AI-assisted threat investigation.

## WEEK 6 — TESTING AND DEPLOYMENT

- Unit tests.
- Integration tests.
- SDK tests.
- Security audit.
- False-positive testing.
- Tenant isolation testing.
- Performance testing.
- Deployment.
- Documentation.

Deliverable: Deployed and demonstrable MVP.

---

# 15. REPOSITORY STRUCTURE

Use the following target monorepo structure:

crawler-guard-ai/

- apps/
  - web/
  - api/
  - ml-service/
- packages/
  - sdk/
  - detection-engine/
  - shared/
  - config/
- prisma/
- docs/
- scripts/
- tests/
- docker-compose.yml
- pnpm-workspace.yaml
- package.json
- .env.example
- .gitignore
- GEMINI.md
- README.md

Create files progressively.

Do not create large numbers of empty files.

---

# 16. DEVELOPMENT RULES

The coding agent must follow these rules.

1. Inspect the repository before making changes.
2. Read relevant documentation before implementing features.
3. Implement one milestone at a time.
4. Maintain the existing architecture.
5. Do not rewrite working code unnecessarily.
6. Use TypeScript strict mode.
7. Validate inputs.
8. Write tests.
9. Use real database operations.
10. Do not create fake production analytics.
11. Do not introduce unnecessary dependencies.
12. Do not expose secrets.
13. Do not silently skip requirements.
14. Document unfinished functionality.
15. Update the development log after each milestone.
16. Create Git commits at working milestones.
17. Verify all features before claiming completion.

If a requirement is unclear, ask before making architecture-changing assumptions.

If a dependency or service is unavailable, suggest a free alternative.

Do not remove a required product feature merely because it is difficult to implement.

---

# 17. QUALITY GATES

A milestone is not complete simply because code has been generated.

Every milestone must pass:

- TypeScript type checking.
- Linting.
- Relevant unit tests.
- Relevant integration tests.
- Manual functionality verification.
- Security checks.
- Documentation updates.

Features must be tested against actual application behaviour.

Mock data is permitted only in clearly identified development or test environments.

---

# 18. PROJECT DOCUMENTATION

Maintain these documents:

- PROJECT_MASTER_SPECIFICATION.md
- PRD.md
- ARCHITECTURE.md
- DATABASE.md
- API.md
- SDK.md
- SECURITY.md
- ROADMAP.md
- TASKS.md
- DEVELOPMENT_LOG.md
- DECISIONS.md
- DEPLOYMENT.md

Update documentation whenever architecture or implementation changes.

---

# 19. FINAL PRODUCT ACCEPTANCE CRITERIA

The project is considered an MVP only when:

1. A user can register and log in.
2. A user can register a website.
3. A developer can install the SDK.
4. The SDK can inspect real requests.
5. Traffic events reach the backend.
6. Events are stored in PostgreSQL.
7. The detection engine identifies suspicious behaviour.
8. Risk scores are generated.
9. Threats appear in the dashboard.
10. Users can manage IP policies.
11. Rate limiting works.
12. Analytics reflect actual data.
13. Real-time updates work.
14. ML anomaly detection works.
15. The AI agent can investigate recorded threats.
16. The AI agent produces evidence-based reports.
17. Security actions require appropriate authorization.
18. Tenant isolation is verified.
19. Tests pass.
20. Deployment documentation is complete.

---

# 20. FINAL DEVELOPMENT PRINCIPLE

Crawler Guard AI must be developed as a real software product, not as a visual prototype.

Prioritise:

1. Correct architecture.
2. Functional integrations.
3. Security.
4. Real data.
5. Maintainable code.
6. Testing.
7. User experience.
8. AI intelligence.

Do not prioritise the amount of generated code over the quality of implementation.

The final product should demonstrate an end-to-end working security workflow:

Customer website → SDK → Traffic ingestion → Detection engine → Threat identification → AI investigation → Security recommendation → Approved enforcement.

**END OF PROJECT MASTER SPECIFICATION**