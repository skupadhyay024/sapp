# Product requirements
## Goals and boundaries
Subscription ₹6–7 per active billable student/month; start with one school, onboard second without code or deployment, grow to 25 schools (12,500–25,000 students assumed). Future 100–1,000 schools is an architectural direction, not a proven capacity promise. One shared product and role-aware mobile app. Indian private CBSE/ICSE/state-board schools; configurable academic years, INR, Asia/Kolkata, English/Hindi readiness. No mandatory AI, video hosting, payroll, GPS or biometric integration in MVP.

## Roles
Platform operator manages tenants and subscriptions, not routine student records. School owner/admin configures school; principal approves academic changes; accountant manages fees; admission officer manages applications; teachers access assigned sections/subjects; parents access linked children; students access own published records if enabled. Custom roles grant explicit permissions; default deny.

## Functional requirements and acceptance
| ID | Priority | Requirement | Acceptance |
|---|---|---|---|
| TEN-01 | P0 | Tenant onboarding, branding, campus, subscription status | Second school onboarded without code; isolated data; audited suspension and reactivation |
| IAM-01 | P0 | Invitations, login, recovery, roles, memberships | Revoked membership loses access; parent can switch authorized school; privileged MFA |
| ACA-01 | P0 | Academic year, class, section, subject, calendar | Historical years preserved; invalid cross-campus relationships rejected |
| STU-01 | P0 | Student, guardian, enrolment, transfer, withdrawal | Unique admission number per tenant; promotion creates new enrolment; siblings supported |
| STU-02 | P0 | CSV import and private documents | Dry-run row errors, duplicate detection, explicit commit, audited results |
| STF-01 | P0 | Staff and teacher assignments | Teacher sees only assigned classes; expired assignments denied |
| ADM-01 | P0 | Enquiry, application, approval and conversion | Approved application converts once in transaction; rejected application cannot convert |
| ATT-01 | P0 | Daily attendance, leave, correction | One record per enrolment/date; concurrent submissions safe; approved corrections audited |
| FEE-01 | P0 | Fee heads, plans, installments, concessions, invoices | Deterministic amounts; rerun generation creates no duplicate; approved concessions tracked |
| FEE-02 | P0 | Offline payments, allocation, receipts, reversals | Partial/multi-invoice payment supported; balances reconcile; immutable receipt history |
| FEE-03 | P0/P1 | Online payment sandbox then approved live integration | Signed webhook replay cannot duplicate credit; settlement reconciled to school |
| COM-01 | P0 | Notices, push, delivery status | Audience scoped; retry safe; no sensitive lock-screen content |
| MOB-01 | P0 | Parent app: children, attendance, fees, receipts, notices | Only linked child data; low bandwidth states; secure session; Android/iOS test builds |
| REP-01 | P0 | Attendance, enrolment, collection and dues reports | Totals match source records; scoped export; large reports queued |
| EXM-01 | P1 | Exams, marks, grading, report cards | Marks range validated; approval before publishing; versioned results |
| HW-01 | P1 | Homework and teacher mobile | Assigned teachers publish; parents see only relevant homework |
| TT-01 | P1 | Timetable | Detect teacher/class/room conflicts |
| LIB-01 | P2 | Library and transport | Separate discovery and acceptance before implementation |

## Key workflows
Onboard: operator creates tenant → invites admin → configures year/classes → imports staff/students → validates opening balances → activates. Admission: enquiry → application → review → approve/reject → enrol. Attendance: teacher selects date/section → marks → submits → correction request → approval. Fees: approved plan → invoice → payment → allocation → receipt → reconciliation; refund via reversal. Year rollover: preview promotions, validate target sections, commit idempotently, retain old history.

## Commercial rules
School fee collections separate from SaaS subscription; school settlement through approved provider arrangement. SMS/WhatsApp, custom migration and additional storage separately metered; push first. Define billable active student snapshot and suspension grace policy with owner before billing automation. No deletion on nonpayment.

## Quality targets
Routine API p95 <500ms under agreed load; pilot availability target 99.5% (single VPS cannot guarantee); pilot RPO ≤1 hour, RTO ≤4 hours subject to restore drill. 25-school synthetic baseline: 25k students, 5.5m annual attendance rows at 220 days, 500 concurrent users and 50 req/s provisional. Future test 100k students separately. WCAG 2.2 AA target for core web flows. No critical security findings at release.

## Open product decisions
Confirm pilot school size, fee cycles, receipt format, concession approvals, guardian verification, academic board rules, consent/retention, subscription GST treatment, mobile release ownership and support hours. P0 pilot excludes live gateway until merchant approval; offline fees must work independently.
