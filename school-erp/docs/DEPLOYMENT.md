# Low-cost deployment and operations
## Budget targets (not quotes)
| Stage | Indicative configuration | Monthly INR |
|---|---|---|
| 1–2 schools | 2–4 vCPU, 4–8 GB VPS | 800–1,800 |
| 3–5 | 4 vCPU, 8 GB | 1,500–3,000 |
| 6–10 | 4–8 vCPU, 16 GB | 2,500–5,000 |
| 11–25 | larger VPS or split app/DB | 5,000–9,000 |
| 100+ | replicas, standby, measured sizing | re-estimate |
At 25 schools × 800 students × ₹6.50 = ₹130,000/month revenue; ₹7,000 infra = 5.38%. Aim below 5% as scale permits. Budget excludes labor, taxes, paid messages, payment fees, app store accounts and potentially storage/backup overages. Confirm renewal prices and Indian region availability. Single VPS is a single point of failure.

## Target deployment
Ubuntu LTS, Docker Compose: caddy (80/443), static web, api, worker, postgres, identity if selected. Private Docker network; DB not published. Persistent DB volume; external private S3-compatible objects; independent encrypted backups. Non-root containers where supported, healthchecks, restart policies, resource limits, log rotation. Staging separate from production; no real data in staging. CI builds immutable images tagged by commit, scans and pushes to registry. SSH keys only, firewall, patch schedule, least privilege.

## Provisioning checklist
Choose provider and region; configure DNS/TLS; create deploy user; install supported Docker; configure firewall and private networking; provision backup/object credentials separately; configure secrets outside repo; verify disk and time sync; deploy staging first. Configure OIDC redirect URIs, payment sandbox, push credentials and email. No public DB or admin ports.

## Environment contract (names proposed)
DATABASE_URL_RUNTIME, DATABASE_URL_MIGRATION, QUEUE_DATABASE_URL, OIDC_ISSUER, OIDC_CLIENT_ID, OIDC_CLIENT_SECRET (server only), PUBLIC_API_URL, OBJECT_ENDPOINT, OBJECT_BUCKET, OBJECT_ACCESS_KEY, OBJECT_SECRET_KEY, PAYMENT_WEBHOOK_SECRET, PUSH_CREDENTIALS, BACKUP_DESTINATION. Validate at startup; never put server secrets into VITE_ or EXPO_PUBLIC_ variables. Separate runtime/migration/backup roles.

## Release procedure (scripts to be implemented)
CI green → approve migration plan → verify backup → pull pinned images → run migration with dedicated role → start services → readiness and smoke checks → verify tenant isolation and payment health → monitor. Future commands: `docker compose -f infra/compose/production.yml pull` and `docker compose -f infra/compose/production.yml up -d`; actual file and migration command are FND/OPS deliverables. Roll back image only if schema compatible; otherwise forward fix or approved restore with explicit data-loss assessment.

## Backup and recovery
Use pgBackRest or equivalent with encrypted offsite base backups and WAL archiving; monitor archive lag to meet pilot RPO ≤1h. Daily backup verification, monthly restore drill into isolated environment, object versioning/backup and configuration recovery. Separate credentials and retention; proposed 30-day rolling retention subject to legal review. Record restore duration and reconciliation; never overwrite live DB during drill. Recovery: isolate failed host, provision clean host, restore to selected point, validate DB and objects, rotate secrets if compromised, reconcile payments, switch DNS, notify schools.

## Monitoring and scale triggers
Monitor uptime externally, CPU, RAM, disk, DB connections/slow queries, API p95, queue lag, failed payments, backup age and certificate expiry. Lightweight metrics first; avoid heavy monitoring stack on tiny VPS. Investigate sustained CPU >70%, RAM >80%, disk >70%, connection pool >75%, p95 >500ms or missed recovery objectives. Tune queries and batch first, then vertical scale; split DB/worker, add replicas and standby as justified. Test 25k students with 5.5m attendance records; k6 50 req/s and 500 concurrent provisional workload; report latency/errors/resource usage. Never claim capacity without measured tests.

## Pilot onboarding
Create tenant, configure academic year, import synthetic preview then authorized real data via secure channel, reconcile opening balances, train staff, verify parent links, obtain UAT signoff, activate. Second school uses same process without redeploy. Define support owner and maintenance window.
