# Playfolk Constitution

**Version:** 1.0  
**Ratified:** 6 December 2026  
**Last Amended:** 6 December 2026

---

## Core Principles

### I. User-Centric Privacy & Safety
Every feature must default to protecting user privacy and safety. Verified data is clearly distinguished from self-reported data. No dark patterns. Mutual consent required for all connections. Moderation tooling built from day one.

### II. Gaming Identity First
Universal gaming identity (IGN) is the primary identifier — not email, phone, or legal name. All systems designed around persistent gaming identity that transcends individual games. Profile data owned by the user, portable on request.

### III. Compatibility Over Popularity
Matching algorithms optimize for fit (5 dimensions: game, playstyle, schedule, goal, social), not engagement metrics, follower counts, or viral potential. No hidden ranking; every recommendation explains its reasoning with evidence.

### IV. Progressive Enhancement
Core loop (Discover → Profile → Connect → Message → Play) works without any game account linking. Verified stats enhance but never gate. Features degrade gracefully when APIs unavailable. Build for the happy path; handle missing data explicitly.

### V. Evidence Over Claims
Verified statistics (via authorized APIs) labeled ✅. Self-reported preferences labeled 📝. Never conflate the two. Sync timestamps shown. API limitations communicated honestly — no fake verification badges.

### VI. Community-First Architecture
Technical decisions favor community health over growth hacks. Rate limits, anti-spam, and abuse prevention built into APIs from start. No shadow profiles. No contact scraping. Opt-in everything.

### VII. Simplicity & Maintainability
Start with monolithic architecture; extract services only when proven necessary. Prefer boring technology (PostgreSQL, Redis, REST) over novel stacks. Explicit over implicit. Code readable by juniors. YAGNI enforced.

---

## Technology Constraints

### Backend Stack (MVP)
| Layer | Choice | Rationale |
|-------|--------|-----------|
| **API** | Node.js (Fastify) / TypeScript | Type safety, ecosystem, team familiarity |
| **Database** | PostgreSQL 16 + Prisma ORM | Relational fits matching/social data; Prisma for type-safe DB access |
| **Cache/Queue** | Redis 7 (Valkey) | Sessions, rate limiting, job queues, pub/sub for WS |
| **Auth** | Clerk / Auth.js (custom) | Apple/Google/Email providers; JWT + refresh tokens |
| **File Storage** | S3-compatible (Tigris/MinIO) | Avatars, uploads; CDN via Cloudflare R2 |
| **Real-time** | Socket.io / native WS | Messaging, presence, feed updates |
| **Search** | PostgreSQL FTS (MVP) → MeiliSearch later | Full-text on profiles, messages; no Elastic complexity yet |

### Frontend Stack (MVP)
| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Framework** | React 19 + TypeScript | Team familiarity, ecosystem |
| **Build** | Vite 6 | Fast HMR, optimized builds |
| **Styling** | Tailwind CSS 4 + CSS Variables | Design tokens, dark mode native, small bundle |
| **State** | TanStack Query + Zustand | Server state + light client state |
| **Routing** | TanStack Router | Type-safe routes, file-based |
| **Forms** | React Hook Form + Zod | Validation, type inference |
| **Testing** | Vitest + Playwright | Unit + E2E |

### Infrastructure (MVP)
| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Hosting** | Fly.io / Railway | Containers, global, simple scaling |
| **Database** | Managed Postgres (Neon/Supabase) | Branching, backups, PgBouncer |
| **CDN** | Cloudflare | DDoS, caching, Workers for edge |
| **Observability** | OpenTelemetry → Grafana Cloud | Logs, metrics, traces free tier |
| **CI/CD** | GitHub Actions | Native, free for public, OIDC deploy |

### Game Integrations (Verified Stats)
| Game | API | Auth | Data | Status |
|------|-----|------|------|--------|
| **Dota 2** | OpenDota + Steam Web API | OAuth 2.0 (Steam) | Rank, heroes, behavior, matches | Research needed |
| **WoW** | Blizzard Game Data API + Raider.IO | OAuth 2.0 (Battle.net) | M+, raid, PvP, spec, ilvl | Research needed |
| **FFXIV** | XIVAPI / Lodestone (unofficial) | OAuth 2.0 (Square Enix) | Savage/Ultimate, jobs, mounts | Research needed |

**Constraint:** Only use authorized APIs. No scraping. Respect rate limits. Cache aggressively. Sync jobs idempotent.

---

## Development Workflow

### Git Strategy
- **Main branch:** `main` (protected, deploy-on-merge)
- **Feature branches:** `feat/<short-description>`
- **Fix branches:** `fix/<issue-number>`
- **PRs required** for all changes to `main`
- **Squash merge** with conventional commit message

### Code Quality Gates (PR must pass)
1. **TypeScript strict** — no `any`, no unchecked casts
2. **ESLint + Prettier** — zero warnings
3. **Vitest** — unit tests ≥ 80% coverage on changed files
4. **Playwright** — critical path E2E tests pass
5. **Bundle size** — no regression > 10% on main chunks

### Testing Philosophy
- **Unit:** Pure functions (matching logic, validators, formatters)
- **Integration:** API routes, database transactions, auth flows
- **E2E:** Core loop (onboard → discover → connect → message)
- **Contract:** API schemas (Zod) validated in CI

### Release Process
- **Versioning:** Semantic (MAJOR.MINOR.PATCH)
- **Changelog:** `CHANGELOG.md` updated per PR
- **Deploy:** Automatic on merge to `main` (staging → production)
- **Rollback:** Single-click via platform CLI
- **Feature flags:** LaunchDarkly-style (simple JSON config) for gradual rollout

---

## Security Requirements

### Data Protection
- **Encryption at rest:** PostgreSQL TDE + S3 SSE
- **Encryption in transit:** TLS 1.3 everywhere
- **Secrets:** Never in code. Doppler/1Password for local; platform secrets in prod
- **PII minimization:** No email/phone in logs. Handle only. GDPR/CCPA export/delete endpoints.

### API Security
- **Rate limiting:** Per-user (100 req/min), per-IP (1000 req/min), per-endpoint configurable
- **CORS:** Strict allowlist (app domain + localhost)
- **Headers:** Helmet.js defaults + CSP (strict)
- **Validation:** Zod schemas on every input (body, query, params)
- **Auth:** JWT (RS256) with short expiry (15m) + rotation; refresh tokens hashed in DB

### Abuse Prevention
- **Connection spam:** Max 20 outgoing requests/day per user
- **Message spam:** Max 50 messages/min per thread
- **Profile scraping:** Cursor-based pagination; no offset; honeypot fields
- **Report/Block:** Immediate mutual hide; async review queue
- **Webhook verification:** Signature validation on all inbound (Discord, game APIs)

---

## Observability Standards

### Logging
- **Format:** JSON (structured)
- **Levels:** ERROR, WARN, INFO, DEBUG
- **Required fields:** `timestamp`, `level`, `service`, `traceId`, `userId?`, `message`
- **No PII** in logs (hash user IDs if needed)

### Metrics (RED + USE)
| Category | Key Metrics |
|----------|-------------|
| **Rate** | req/s, ws_connections, jobs_processed/s |
| **Errors** | 5xx rate, auth failures, validation errors, queue depth |
| **Duration** | p50/p95/p99 latency per endpoint, DB query time |
| **Utilization** | CPU, memory, DB connections, Redis memory |
| **Saturation** | Queue lag, connection pool usage, rate limit hits |

### Tracing
- **Sampling:** 10% default, 100% for errors
- **Propagation:** W3C TraceContext headers
- **Spans:** HTTP server, DB query, Redis, external API, WS message

### Alerts (MVP)
| Alert | Condition | Severity |
|-------|-----------|----------|
| API down | Health check fails 3× in 1m | P1 |
| High error rate | 5xx > 5% for 5m | P1 |
| Queue backlog | Jobs > 1000 for 10m | P2 |
| DB connections | > 80% pool for 5m | P2 |
| Redis memory | > 85% for 10m | P2 |

---

## Performance Budgets (MVP)

| Metric | Target | Measurement |
|--------|--------|-------------|
| **API p95 latency** | < 200ms | `/discover/recommendations`, `/messages/threads` |
| **Initial page load** | < 2.5s (LCP) | Home, Discover, Profile |
| **TTI** | < 3.5s | All screens |
| **Bundle (gzipped)** | < 150KB JS, < 50KB CSS | Main chunk |
| **WS message latency** | < 100ms p95 | Send → receive |
| **Match computation** | < 50ms per 1000 candidates | Background job |
| **DB query p95** | < 50ms | All indexed queries |

---

## Governance

1. **Constitution supersedes** all other practices. PR reviews must verify compliance.
2. **Complexity must be justified** — document why a simpler approach won't work.
3. **Amendments require:** Documentation → Team review → Approval → Migration plan.
4. **Tech debt** tracked as GitHub issues with `tech-debt` label; max 20% sprint capacity.
5. **Architecture decisions** recorded in `docs/adr/` (ADR format).
6. **Dependency updates:** Weekly automated PR (Dependabot); security patches within 48h.

---

**End of Constitution**