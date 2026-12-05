# Repository instructions for Codex
Read README and relevant docs before editing. Treat approved ADRs as authoritative; report conflicts rather than silently choosing. Scope changes to one ticket. For complex work propose files, migration, tests, risks and rollback before implementation. Ask for approval for architecture changes, new dependencies, destructive migrations, paid services and deployment.

## Non-negotiable rules
- TypeScript strict; React/Vite, NestJS/Fastify, Prisma/PostgreSQL, Expo, pg-boss, Docker Compose. Modular monolith; no Redis, Kubernetes or microservices by default.
- Every tenant operation uses verified membership, resource authorization and transaction-scoped RLS; never trust a tenant header. Test with non-owner runtime role. Tenant-aware foreign keys, jobs, caches, exports and object keys.
- Exact integer paise (serialize bigint as strings); immutable posted financial records, transactional allocations, idempotent webhooks and reversals.
- No real student data, secrets, production access or sensitive logs. Never weaken tests or bypass authorization. Use synthetic fixtures.
- Prefer portable, low-cost dependencies; document license, cost and operational impact. No paid integration without approval.
- Keep API stateless, paginate, batch, avoid N+1, queue heavy work. No school-specific forks.

## Definition of done
Acceptance criteria met; lint/typecheck/build and relevant tests executed; negative authorization and isolation tests pass; migration tested on disposable DB; docs and progress updated. Report commands, results, changed files, unresolved risks. Never claim unexecuted tests passed. Human approves merge and production release.
