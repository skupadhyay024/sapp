# Roadmap and backlog
Indicative 16-week pilot, 6–12 months to 25 schools depending on sales and feedback. One ticket per PR; estimates not commitments. P0 live payment conditional on approval.

| Ticket | Dependency | Deliverable / gate |
|---|---|---|
| FND-01 | none | Approve ADRs, identity spike, pilot workflows |
| FND-02 | FND-01 | Monorepo, Compose, CI, health, synthetic seed; build passes |
| IAM-01 | FND-02 | OIDC login, membership, roles, MFA/recovery |
| TEN-01 | IAM-01 | RLS, tenant FK, onboarding; two-tenant negative suite |
| ACA-01 | TEN-01 | Academic setup web/API; historical year tests |
| STU-01 | ACA-01 | Student/guardian/enrollment CRUD and scoped search |
| STU-02 | STU-01 | Import preview/commit, private uploads, transfer |
| STF-01 | ACA-01 | Staff and assignment scope |
| ADM-01 | STU-01 | Application conversion idempotency |
| ATT-01 | STF-01,STU-01 | Bulk attendance, correction, reports |
| FEE-01 | STU-01 | Plans, invoices, concessions; exact arithmetic |
| FEE-02 | FEE-01 | Offline collection, allocation, ledger, receipts/refunds |
| PAY-01 | FEE-02 | Sandbox webhook, reconciliation, merchant approval gate |
| COM-01 | TEN-01 | Outbox, pg-boss, notices, push, retries |
| MOB-01 | ATT-01,FEE-02,COM-01 | Expo parent app, Android/iOS internal builds |
| REP-01 | ATT-01,FEE-02 | Scoped reports and async export |
| OPS-01 | all P0 | Backup restore, load, security, deployment runbook |
| PILOT-01 | OPS-01 | First school migration, UAT, training, release approval |
| PILOT-02 | PILOT-01 | Second school onboarding without fork; isolation recheck |
| EXM-01 | PILOT-02 | Exams, grading, published reports |
| HW-01 | PILOT-02 | Homework and teacher mobile |
| TT-01 | STF-01 | Timetable conflict detection |
| SCALE-01 | PILOT-02 | 5/10/25 school measured capacity and cost review |

## Gates
Foundation weeks 1–4: CI, RLS and auth verified. Core weeks 5–10: academic/student/staff/attendance/fees workflows. Weeks 11–16: mobile, reports, security, pilot. First school: signed UAT, opening balances reconciled, backup restore, support contacts. Second school: no code changes, tenant isolation, onboarding repeatability. 5–10 schools: load and support review. 25 schools: test 25k synthetic students, 5.5m attendance rows, burst attendance/payment, backup and recovery. 100+ future: rebenchmark and split infrastructure before commitments.
