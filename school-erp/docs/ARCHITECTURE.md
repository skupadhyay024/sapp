# Architecture
## ADR baseline
ADR-001 modular monolith; ADR-002 shared PostgreSQL schema + RLS; ADR-003 static React/Vite; ADR-004 NestJS/Fastify; ADR-005 Expo role-aware app; ADR-006 pg-boss instead of Redis; ADR-007 VPS/Docker Compose; ADR-008 external private S3-compatible storage. All proposed for owner approval. Authentication provider is unresolved: evaluate maintained self-hosted OIDC provider (e.g. Keycloak) against RAM budget, MFA, recovery and mobile PKCE; do not invent authentication crypto.

```mermaid
flowchart TD
 W[React web] --> C[Caddy TLS]
 M[Expo mobile] --> C
 C --> A[NestJS Fastify API]
 A --> P[(PostgreSQL RLS)]
 A --> S[Private object storage]
 A --> I[OIDC identity]
 P --> J[pg-boss worker]
 J --> N[Push and payment adapters]
 P --> B[Encrypted offsite backups]
```

## Repository target
apps/web (school and platform routes), apps/api, apps/mobile, apps/worker; packages/database, contracts, api-client, validation, config, testing; infra/compose, scripts; tests/integration, security, load; docs/adr. pnpm workspace; Turborepo optional only if useful. API and worker share domain use cases, not HTTP controllers. Module folders domain/application/infrastructure/http where complexity warrants.

## Boundaries
Identity owns users/memberships; tenancy owns school lifecycle; academics owns year/class/section; students owns permanent identity and enrolment; staff owns assignments; attendance owns sessions and corrections; fees owns invoices/ledger; payments owns provider events; communication owns notices and delivery; reports read authorized projections; subscriptions owns SaaS billing. Cross-module writes via application services, not arbitrary repository imports. One transaction for invariants spanning modules. Outbox for external effects.

## Request lifecycle
Verify token issuer/audience/expiry; resolve active membership; check permission and resource scope; open Prisma interactive transaction; set local tenant context using parameterized set_config; all repositories use transaction client; commit; emit safe telemetry. No network calls inside DB transaction. Separate platform operations with narrow privileges and audit. Jobs carry tenant ID and resource ID, revalidate scope; use service identity and tenant transaction. Outbox dispatcher has restricted access to outbox only; retries and dead-letter handling.

## Scale path
Single VPS initially, stateless API, external objects, no local sessions. Vertical upgrade first; split DB/worker when contention measured; add API replicas and load balancer; introduce standby and failover; future tenant placement directory/sharding only after measured limits. Avoid tenant-specific schemas/forks. Per-tenant quotas and rate limits prevent noisy neighbors. Cache only measured hot reads; tenant-keyed invalidation. Large exports stream or queue.

## Failure handling
Timeouts, bounded retries with jitter, idempotency, circuit breaking for providers, graceful shutdown, readiness checks. Transactional outbox bridges domain commit and queue publication; duplicate delivery expected. Worker records dedupe key before external side effects where possible; provider reconciliation handles uncertain outcomes.

## Decisions before implementation
Select supported package versions and lockfile; choose identity provider and verify resource usage; decide object storage region, payment merchant model, notification provider and backup tool; confirm pilot RPO/RTO and data retention. Record ADRs with alternatives, cost, security and rollback. No benchmark or vendor quote has been validated.
