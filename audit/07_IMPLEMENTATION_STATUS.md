# Implementation Status — Grantly

## Runtime and product boundary
The source is a React/TypeScript/Vite browser-only SPA. README and SECURITY.md state there is no authentication, backend, database, remote profile transmission or cloud synchronisation. This matches the inspected client-side architecture and should remain explicit.

## Catalogue and eligibility
- 62 core + 15 supplemental + 13 regional records = 90 composed records.
- Every record has a source URL, source label, verification note and lastVerified date.
- All source dates found are 2026-11-07.
- Only CSSS has encoded eligibility rules (five checks). The other 89 are intentionally marked Official review required, so the app does not imply unsupported matches.
- Data-source register notes a conflicting CSSS renewal deadline (31 Oct vs 30 Nov 2026) and tells applicants to verify live status.

## Workspace persistence
- Profile, saved IDs, applications/stages/checklists, planner values and essay drafts are stored in localStorage.
- Import/export is implemented with a 2 MB UI limit and normalization.
- The workspace store imports IDs from the mutable base array in src/data.ts; catalog.ts expands that array by import-time mutation. App.tsx loads catalog before the store, so the normal app path currently evaluates the expansion first. Direct store imports may build a 62-only ID map; tests do not cover supplemental/regional records. This is a fragile dependency, not proven default-flow data loss.
- Corrupt JSON is caught and replaced by defaultStore; the persistence effect may then write the empty default over the malformed primary key without recovery UX.

## Tests and delivery
- 14 test files exist, covering UI, catalogue metadata, rule matching, workspace import, search, date handling, portal directory, journey, pipeline, funding/essay and contrast.
- package.json defines lint, typecheck, Vitest, Vite build, dependency audit and aggregate check scripts.
- GitHub Actions workflow defines the same gates. It was inspected but deliberately not triggered; no claim of current pass status is made.
- MIT LICENSE exists at the repository root.
- Vercel config includes CSP and security headers. PWA service worker caches same-origin app shell/static resources only.

## Remaining unknown
No build, tests, actual browser storage recovery, accessibility run, device offline test, official-source verification or partner/customer evidence was run in this audit.