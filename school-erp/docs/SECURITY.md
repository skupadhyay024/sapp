# Security and privacy
## Threat model
Cross-school leakage, parent access to unrelated children, teacher privilege escalation, stolen sessions, malicious uploads, payment replay, insider export, ransomware, lost VPS, supply-chain compromise. Treat children and financial records as high sensitivity.

| Control | Verification |
|---|---|
| OIDC auth, PKCE mobile, secure HttpOnly web session, privileged MFA | Expired/revoked token, recovery and session rotation tests |
| Membership + permission + resource scope + RLS | Two-tenant tests for every endpoint, raw DB, exports, jobs, files |
| TLS, private DB, firewall, least privilege | Port scan and role/grant review |
| Private objects, short-lived signed URLs, upload limits, quarantine/scan | Reject spoofed MIME, oversized and unauthorized files |
| Webhook raw-body signature, merchant mapping, dedupe | Replay, wrong merchant, wrong amount, out-of-order tests |
| Audit privileged changes and exports | Actor/tenant/time/correlation captured, no secrets or full sensitive payload |
| Rate limits, CSRF for cookie auth, strict CORS, CSP | Abuse and cross-origin tests |
| Secrets outside Git, dependency scans, pinned builds | CI secret scan, dependency review, image scan |
| Encrypted offsite backups, separate credentials | Restore drill and measured RPO/RTO |

## India privacy readiness
Obtain legal review of DPDP Act/rules and applicable commencement dates, school/provider roles, children's data consent and exceptions, notice, grievance, breach response, retention, cross-border processing and contractual obligations. Do not assume all education processing is exempt. Minimize collection; no advertising/profiling of children. Avoid Aadhaar unless separately justified and legally reviewed. Record applicable consent/authority, withdrawal and requests. School-authorized export/deletion workflows must respect lawful financial retention. No real student records in AI prompts or dev environments.

## Incident runbook
Detect → restrict affected access → preserve evidence → rotate credentials → assess tenant scope → notify responsible school/legal team and authorities as required → recover → document root cause. Do not log tokens, passwords, payment instruments, medical notes or full student records. Define on-call owner and escalation contacts before pilot.

## Release gates
No unresolved critical/high exploitable findings; independent human security review; restore verified; two-tenant negative tests; payment reconciliation; mobile privacy disclosures; approved data processing agreement and retention policy. Security controls are specifications, not verified implementation.
