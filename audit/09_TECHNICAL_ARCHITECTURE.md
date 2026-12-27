# Technical Architecture — Grantly

## Current architecture
Static React/TypeScript/Vite SPA. The 90-record catalogue is bundled at build time from core, supplemental and regional modules. Search, eligibility evaluation, workspace tracker, funding arithmetic, statement composition and calendar export run in the browser. Profile/workspace, planner and statement draft persist in separate localStorage keys. A service worker caches same-origin app-shell/static assets after an initial online visit. Vercel serves the static build with security headers.

## Module boundaries
- data.ts, dataSupplement.ts, dataRegional.ts, catalog.ts: source-linked catalogue and composition.
- matching.ts: deterministic rule evaluation; only one record currently has encoded rules.
- features/workspace/store.ts and useWorkspace.ts: local profile/tracker normalization and persistence.
- features/scholarships/search.ts and calendar.ts: discovery and explicit-date ICS export.
- FundingPlanner.tsx + calculations: user-entered annual cost/support arithmetic.
- EssayWorkspace.tsx + draft: student-authored statement scaffold and word count.
- features/guide/portalDirectory.ts: official portal starting links.
- public/sw.js: same-origin app-shell/static caching; no external portal caching.

## Architecture issue
The catalogue composer mutates the exported base scholarship array at import time. The workspace store builds its valid-ID lookup from that array. App.tsx currently loads the composer before the store, but a direct store import can see only the original 62 IDs. Replace mutation/order dependency with an explicit immutable combined catalogue imported by both UI and persistence.

## Target architecture after payer validation
1. Public catalogue: versioned records with effective dates, status, primary source, evidence snapshot and curator audit.
2. Rule engine: deterministic, explainable, rule-by-rule checks; unknown remains unknown.
3. Student workspace: retain local-first storage for free tier; add opt-in encrypted backup only if demanded.
4. Institution curation: authenticated curator portal, review queue and source change history; separate public scheme data from private student data.
5. Partner reporting: aggregate/anonymised metrics; never expose or sell identifiable student profiles.
6. Provider handoff: official issuer links remain default; no auto-submit or provider password storage.
7. Freshness: review SLA, stale-state labels and source-change checks with human approval.

Do not add a cloud database or AI layer merely to appear SaaS-like. The lightweight client is appropriate for validating student workflow.