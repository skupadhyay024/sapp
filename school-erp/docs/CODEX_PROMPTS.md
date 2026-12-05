# Codex execution prompts
Use one ticket per task. Start in repository root. Review plan before code; use separate branch/worktree for independent review. Never give production credentials.

## First prompt (planning only)
Read AGENTS.md and all docs. Reconcile requirements, identify ambiguities, propose ADRs and an ordered ticket plan for FND-01. Evaluate self-hosted OIDC options for a 4–8 GB VPS, Prisma transaction-scoped RLS and pg-boss compatibility. Identify legal and merchant dependencies. Do not implement application code. Return decisions requiring my approval, tests and estimated operational cost.

## Foundation prompt
Implement FND-02 after ADR approval. Create pnpm workspace, React/Vite, NestJS/Fastify, Expo, Prisma, worker, Docker Compose dev services, environment validation, health endpoints and CI. Pin compatible versions. Synthetic seed only. Add lint/typecheck/build/test scripts and README commands. Run checks and report actual results.

## Ticket prompts
### IAM-01/TEN-01
Implement IAM-01/TEN-01 from ROADMAP and relevant specifications. Implement verified memberships, scoped permissions, transaction-local RLS and composite FKs; test pooled reuse and cross-tenant denial. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### ACA-01/STU-01
Implement ACA-01/STU-01 from ROADMAP and relevant specifications. Preserve academic history and guardian links; test invalid cross-tenant references. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### STU-02
Implement STU-02 from ROADMAP and relevant specifications. Implement dry-run imports and private uploads with quarantine; test duplicates and authorization. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### STF-01/ADM-01
Implement STF-01/ADM-01 from ROADMAP and relevant specifications. Enforce teacher assignments and idempotent application conversion. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### ATT-01
Implement ATT-01 from ROADMAP and relevant specifications. Implement bulk attendance and correction approval with concurrency tests. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### FEE-01/FEE-02
Implement FEE-01/FEE-02 from ROADMAP and relevant specifications. Implement exact paise, immutable journals, invoice locks, partial allocations and reversals; test races and reconciliation. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### PAY-01
Implement PAY-01 from ROADMAP and relevant specifications. Use sandbox only; verify raw signature, merchant, amount, duplicate/out-of-order events. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### COM-01
Implement COM-01 from ROADMAP and relevant specifications. Implement outbox and pg-boss with scoped jobs, retry and dedupe. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### MOB-01
Implement MOB-01 from ROADMAP and relevant specifications. Implement role-aware Expo parent flows, secure session and child switching; test both platforms. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### REP-01
Implement REP-01 from ROADMAP and relevant specifications. Implement authorized async exports and source-total reconciliation. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### OPS-01
Implement OPS-01 from ROADMAP and relevant specifications. Implement deployment scripts, backup restore drill, synthetic load and security tests; no production deployment. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### PILOT-01/PILOT-02
Implement PILOT-01/PILOT-02 from ROADMAP and relevant specifications. Prepare migration/UAT and repeatable tenant onboarding; request explicit release approval. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### EXM-01/HW-01/TT-01
Implement EXM-01/HW-01/TT-01 from ROADMAP and relevant specifications. Specify P1 contracts before implementing grading, homework and timetable rules. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

### SCALE-01
Implement SCALE-01 from ROADMAP and relevant specifications. Measure resource use and propose cheapest safe scaling step; do not provision resources. Plan first; add positive and negative tests, run checks, update PROGRESS and report remaining risks. Do not implement unrelated tickets.

## Independent review prompt
Review branch against main without editing. Find tenant leaks, authorization gaps, payment invariants, races, migration hazards, operational cost and regressions. Cite file/line, severity, reproduction and fix. Distinguish verified findings from hypotheses.

## Standard ticket format
Objective; requirements IDs; dependencies; acceptance criteria; allowed scope; migration/rollback; tests; actual commands/results; open risks. Human approves merge. If tests cannot run, state why.
