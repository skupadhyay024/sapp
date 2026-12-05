# REST API contract
Base /api/v1; JSON UTF-8; OpenAPI generated from validated DTOs; generated clients for web/mobile. Authorization via verified session or bearer token; X-Tenant-ID selects membership only, never grants access. ISO dates, UTC timestamps, bigint paise as decimal strings. List pagination cursor + limit (default 25 max 100); stable sort. Errors application/problem+json with status, code, detail, requestId, fieldErrors; no stack traces. 401 unauthenticated, 403 denied, 404 for inaccessible resources where appropriate, 409 conflict, 422 domain validation, 429 rate limit.

| Method/path | Permission / behavior |
|---|---|
| POST /tenants | platform.tenants.create; audited |
| GET /me | memberships and effective capabilities |
| POST /memberships/invitations | school.users.manage |
| GET,POST /academic-years | academics.read/manage |
| GET,POST /classes; /sections; /subjects | academics.read/manage |
| GET,POST /students | students.read/create; paginated |
| GET,PATCH /students/:id | students.read/update; version check |
| POST /students/imports | students.import; dry-run then commit |
| POST /enrollments | students.enroll |
| POST /enrollments/:id/transfer | students.transfer |
| GET,POST /employees | staff.read/manage |
| POST /applications/:id/approve | admissions.approve |
| POST /applications/:id/convert | admissions.convert; idempotent |
| POST /attendance/sessions | attendance.mark; assigned section |
| PUT /attendance/sessions/:id/records | attendance.mark; bulk atomic update/version |
| POST /attendance/records/:id/corrections | attendance.correct |
| POST /fee-plans | fees.configure |
| POST /invoices/generate | fees.generate; queued idempotent batch |
| GET /invoices | fees.read or linked child |
| POST /payments | fees.collect; offline transaction |
| POST /payments/orders | linked guardian or accountant; server computes amount |
| POST /webhooks/razorpay | verified provider signature; no user auth |
| POST /payments/:id/refunds | fees.refund; approval policy |
| GET /receipts/:id | scoped read; signed download |
| GET /parents/children | verified links only |
| GET,POST /notices | scoped read/publish |
| POST /reports/exports | reports.export; queued |
| GET /jobs/:id | owner/authorized tenant only |
| POST /documents/uploads | scoped upload initiation |
| POST /documents/:id/complete | verify object and scan before access |

## Example offline payment
POST /payments with Idempotency-Key header; body:
```json
{"method":"CASH","amountPaise":"450000","allocations":[{"invoiceId":"uuid","amountPaise":"450000"}]}
```
201 returns paymentId, receiptId, status, amountPaise. Validate amounts and tenant references, lock invoices, post journal and outbox atomically. Same key and payload returns prior result; different payload 409. Provider checkout success is not proof of payment; verify signed events and server-side provider state. Never accept client-supplied paid status.

## Contract gates
Each endpoint defines DTO, permission, tenant/resource scope, status codes, pagination and idempotency as applicable. OpenAPI lint and generated-client compatibility in CI. P1 endpoints specified before their tickets. No unrestricted generic CRUD or public object URLs.
