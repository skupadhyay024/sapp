# Database specification
PostgreSQL, Prisma migrations plus reviewed SQL for RLS, composite constraints and indexes. UUID primary keys, timestamptz UTC, date for school-local dates, bigint paise, ISO currency INR. All tenant-owned tables include tenant_id NOT NULL, unique(tenant_id,id), created_at; mutable records updated_at/version. Foreign keys include tenant_id; use RESTRICT for historical records. Global users contain identity subject only plus minimal profile. No cascading deletion of financial history.

## Logical tables (columns beyond common fields)
| Table | Key fields / constraints |
|---|---|
| tenants | slug unique, name, status, timezone |
| users | issuer, subject unique pair, status |
| memberships | user_id, tenant_id, status; unique tenant/user |
| roles, permissions, role_permissions, membership_roles | tenant roles; global permission codes; composite scoped joins |
| campuses | code unique per tenant, name |
| academic_years | label, start_date, end_date, status; start <= end |
| classes, sections, subjects | campus/year/class references as applicable; scoped codes unique |
| students | admission_no unique per tenant, name, dob, status |
| guardians, student_guardians | user link optional, relation, verified_at, access_status; unique student/guardian |
| enrollments | student, year, campus, section, status; one active placement per student/year; transfer history |
| employees, teacher_assignments | user link, employee_no, section, subject, effective dates |
| applications | applicant, status, converted_student_id unique, review metadata |
| documents | owner type/id validated by service, object_key unique, mime, size, scan_status |
| attendance_sessions | section, date, kind; unique tenant/section/date/kind |
| attendance_records | session, enrollment, status, marked_by; unique session/enrollment |
| attendance_corrections | record, old/new status, reason, approver, state |
| fee_heads, fee_plans, fee_plan_items | year/class, head, amount_paise, due schedule, version |
| concessions | enrollment, amount, reason, approval state |
| invoices, invoice_items | enrollment, period, plan version, due_date, status, amount; generation key unique |
| payments | payer, method, amount, provider_ref, state, received_at; provider reference unique in merchant scope |
| payment_allocations | payment, invoice, amount; positive; allocation totals bounded |
| receipts | payment, fiscal sequence, issued_at; unique tenant/series/number |
| refunds | payment, amount, reason, provider_ref, state |
| ledger_entries | journal_id, account, debit_paise, credit_paise, source; append-only |
| webhook_events | merchant, provider_event_id unique, digest, processing state |
| notices, notification_deliveries | audience, publish state, channel, dedupe key, retry count |
| exams, assessments, marks, report_cards | year/subject/section, max marks, enrollment, version, publish state |
| subscriptions | plan, billable count snapshot, period, status; separate from school fees |
| audit_logs | actor, action, resource, timestamp, safe diff, request_id |
| outbox_events, idempotency_keys | event type, payload IDs, state; key unique tenant/operation, request hash, response reference |

## RLS example (migration pattern, adapt to actual names)
```sql
ALTER TABLE students ENABLE ROW LEVEL SECURITY;
ALTER TABLE students FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_scope ON students FOR ALL TO app_runtime
USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid)
WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid);
```
Runtime role must not own tables, be superuser or have BYPASSRLS. Migration role separate. Within interactive transaction execute parameterized `SELECT set_config('app.tenant_id', $1, true)` using Prisma tagged query; never interpolate SQL strings. Missing context denies access. Test pooled connection reuse, rollback, raw SQL, worker and concurrent tenants. RLS is defense in depth, not substitute for membership/resource checks. Global tables and queue schema need explicit grants and separate threat review.

## Financial invariants
Invoice total equals posted line items; outstanding = charges minus valid credits and allocations. Lock relevant invoice/payment rows in deterministic order before allocation; reject over-allocation unless explicit unapplied credit model. Journal debits equal credits per transaction; enforce via posting service and DB validation. Receipt sequence allocated transactionally; never reuse cancelled numbers. Refunds bounded by refundable balance; reverse allocations and journal entries, not delete. Reconcile provider settlement daily. Idempotency key reuse with different payload returns conflict.

## Index and migration plan
Index tenant_id with common filters: students(status,admission_no), enrollment(year,section,status), attendance(session,enrollment), invoices(enrollment,status,due_date), payments(received_at), audit(created_at). Index referencing foreign keys. Use EXPLAIN ANALYZE on synthetic load. Expand/contract migrations, backup before risky changes, test old/new app compatibility; no automatic destructive rollback. Partition attendance only after evidence. Retention and archival require approved policy.
