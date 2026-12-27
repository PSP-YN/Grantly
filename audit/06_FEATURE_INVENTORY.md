# Feature Inventory — Grantly

| Feature | Current state | Evidence / limitation |
|---|---|---|
| Scholarship discovery/search/filter/sort | Implemented in browser | Static 90-record curated catalogue with official HTTPS source metadata. |
| Scholarship source review notes | Implemented as data | All 90 records are dated 7 Nov 2026; no live refresh or freshness job. |
| Eligibility screening | Narrow and transparent | CSSS is the only record with encoded rules; 89/90 return “Official review required”. |
| Profile editor | Implemented locally | Profile values remain in localStorage, not transmitted to a backend. |
| Saved scholarships | Implemented locally | Browser persistence; import-order dependency in store catalogue ID map. |
| Application tracker | Implemented locally | Five student-maintained stages; not synced to scholarship providers. |
| Document checklist | Implemented locally | Checklist represents student preparation, not official verification. |
| Journey progress | Implemented locally | Progress indicator is explicitly not eligibility or award probability. |
| Funding-gap planner | Implemented locally | Deterministic arithmetic on user-provided annual costs/support; no aid stacking verification. |
| Personal-statement workspace | Implemented locally | Writing scaffold and export; no AI-generated essay or plagiarism score. |
| Workspace JSON export/import | Implemented | 2 MB UI limit and normalization; invalid localStorage currently falls back silently. |
| Deadline calendar export | Implemented | Explicit dates only; official confirmation still required; App component has UTC/local pre-filter mismatch. |
| State/UT portal directory | Implemented | 28 states + 8 UT starting links; not an exhaustive scheme registry. |
| PWA/offline app shell | Present | Requires an initial online visit; external government sites are not cached. |
| Authentication/cloud sync | Intentionally absent | No accounts, database or remote profiles. |
| Secure document vault | Absent by design | No uploaded document repository; localStorage is not a secure document vault. |
| Provider application submission | Absent by design | Students continue on official issuer websites. |
| Institutional/CSR admin and analytics | Not implemented | Required for most B2B2C revenue models. |
| Tests | 14 test files present | No test/build/lint/typecheck was executed in this audit. |
| Licence | MIT file present | Root LICENSE exists; third-party package notices still need release checks. |