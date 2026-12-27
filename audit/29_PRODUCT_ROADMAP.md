# Product Roadmap — Grantly

## Phase 0 — Protect catalogue trust (P0)
- Re-review the 90 static records against official scheme-specific notices before the next application cycle.
- Add active/closed/expired/paused/unknown status, next-review date, source evidence and named reviewer.
- Resolve the CSSS renewal-date conflict (31 Oct vs 30 Nov 2026) against the issuer's current notice.
- Keep incomplete rule sets in “Official review required”.

## Phase 1 — Fix local integrity (P1)
- Use one immutable canonical catalogue in discovery and persistence.
- Add supplemental/regional round-trip tests for saved and tracked records.
- Preserve malformed localStorage content and show recovery instead of silently overwriting it.
- Version the backup schema and implement explicit migrations.
- Align App.tsx with the shared local date utility for calendar filtering and toast feedback.

## Phase 2 — Student and partner validation
- Pilot with a specific college scholarship office or CSR/NGO partner.
- Measure relevant source discovery, official-source click-through, correct manual-review outcomes, completed applications and missed deadlines.
- Observe a full scholarship season and respond to corrections quickly.
- Do not build auth, institution admin or cloud sync unless a partner commits to funding the workflow.

## Phase 3 — Partner product (conditional)
- Add authenticated curator review, source history and cohort management only with a defined buyer.
- Keep private student information separate from public catalogue content.
- Use aggregate/anonymised reporting; never sell identifiable student profiles.
- Add opt-in encrypted sync only after threat model and privacy review.

## Non-goals
No award guarantees, opaque eligibility scores, fabricated essay content, provider password storage, unauthorised scraping, automatic scholarship submission or student-profile monetisation.