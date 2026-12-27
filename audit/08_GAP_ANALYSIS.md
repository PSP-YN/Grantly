# Gap Analysis — Grantly

## P0 — Information integrity
- Refresh the 90 entries before the next application cycle. All current source review dates are 7 Nov 2026; some stored deadline dates have passed.
- Add a freshness policy with visible stale/expired/paused status and a curator review queue. Current tests validate date format, not source age or truth.
- Keep incomplete rule sets in “Official review required”. Do not expand automatic eligibility until conditions, exclusions, course, year, domicile and renewal paths are source-backed.
- Add source approval, review history and correction/report workflow.

## P1 — Data integrity and local recovery
- Remove import-order coupling by using one explicit canonical catalogue in discovery and persistence. Test core, supplemental and regional records through save/reload/export/import.
- Distinguish missing localStorage from malformed data. Preserve raw invalid content and show recovery choices before overwrite.
- Version workspace export schema and implement explicit migrations.
- Use localDateISO consistently in App.tsx and calendar.ts; add component timezone-boundary tests.
- Warn that JSON export contains profile, funding and essay data; consider optional client-side encrypted export.

## P2 — Product and commercial validation
- Pilot with one college, CSR programme or NGO before building auth/cloud sync.
- Measure source correction rate, student-relevant matches, completed applications, missed deadlines and repeat use.
- Define institution curator workflow and sponsor reporting with aggregate/anonymised metrics only.
- Do not sell student profiles or introduce a student paywall that undermines access.
- Add accounts, secure document storage or institutional views only after a payer commits and privacy/security design is approved.

## Release gate
Recheck high-priority records against official live notices before the next cycle. Before a multi-user product, complete threat modelling, access control, storage, deletion, consent and legal review.