# Repository Profile — Grantly

**Audit snapshot:** 27 December 2026 (Asia/Kolkata)  
**Repository:** PSP-YN/Grantly · public · default branch main  
**Portfolio score:** 70/100 (relative prioritisation, not revenue forecast).  
**Assessment:** PARTIAL — targeted source review.

## Product identity
A student-controlled scholarship discovery and application-preparation workspace. Current feature scope includes source-linked scholarship records, transparent profile checks, saved opportunities, document checklist/application stages, annual funding-gap estimates, a personal-statement outline, export/import, deadline calendar export and state/UT portal starting points.

## Repository footprint and stack
- Inspected tree: 108 entries / 92 file blobs.
- React 19.3 + TypeScript, Vite 8.3, lucide-react.
- Vitest 5.1, Testing Library, jsdom, axe-core and Oxlint in the development toolchain.
- Browser localStorage for profile/workspace, funding planner and essay drafts.
- PWA manifest and service worker for app-shell/static asset caching.
- Vercel static build with security response headers.
- Root MIT LICENSE present.

## Catalogue
- 62 core scholarships in src/data.ts.
- 15 supplemental records in src/dataSupplement.ts.
- 13 regional records in src/dataRegional.ts.
- 90 composed records total; 28 states and 8 UT portal starting points.
- One scheme (CSSS) currently has a non-empty encoded eligibility ruleset; 89 require official review.

## Product boundary
README and SECURITY.md explicitly describe a browser-only prototype: no account authentication, backend API, database, cloud sync or remote profile transmission. This keeps the current privacy boundary simple but prevents shared workspaces, institutional administration and server-side reporting.

## Audit limitations
Not all 92 blobs were read line-by-line. No tests/build/lint/typecheck, live issuer verification, browser/mobile accessibility review, user research, partner validation or legal review was executed. Local changes and branches are not visible via the remote GitHub API.