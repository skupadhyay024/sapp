# UI guidelines
Web React/Vite, Tailwind and shadcn/ui; mobile Expo native components. Shared semantic tokens, not forced shared DOM components. Neutral background, blue primary, clear error/success states; 4/8px spacing, readable 14–16px body, visible focus, contrast AA, keyboard navigation, 44px mobile touch targets. English/Hindi translation keys; INR formatting and school-local dates.

## Navigation and screens
| Role | Core screens |
|---|---|
| Platform | Tenant list, onboarding, subscription status, audited support |
| Admin | Dashboard, academic settings, students, staff, admissions, reports |
| Accountant | Fee plans, invoices, collect payment, receipts, dues, reconciliation |
| Teacher | Assigned sections, attendance, corrections, homework, marks |
| Parent | Child switcher, attendance, fees, receipts, notices, homework/results later |

## Interaction rules
Tables: server-side search/filter/pagination, accessible headers, explicit bulk selection, export permission. Forms: client and server validation, field errors, preserve input, unsaved warning. Imports: template → upload → preview/errors → confirm → progress → summary. Payments: show exact allocation and amount, disable duplicate submission, pending status until verified, receipt after posting. Attendance: class/date, explicit statuses, review before submit, version conflict reload; never silently mark absent. Mobile: skeleton/loading, offline indication, retry, secure storage, no sensitive push content; offline writes deferred until conflict policy approved. All screens have empty/error/denied states. Tenant switch clears cached data and cancels requests. No sensitive data in analytics.

## Acceptance
Keyboard-only core web flows, screen reader labels, responsive 360px mobile, low-bandwidth tests, Hindi text expansion, accessible error announcements, permission-denied behavior. Validate prototypes with pilot accountant and teacher before polishing.
