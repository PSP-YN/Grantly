# Source Review Snapshot — Grantly

**Date:** 27 December 2026 (Asia/Kolkata)  
**Repository:** PSP-YN/Grantly · main  
**Tracked tree:** 108 entries / 92 file blobs in the inspected Git tree.

## Application composition
- `src/data.ts`: 62 records.
- `src/dataSupplement.ts`: 15 records.
- `src/dataRegional.ts`: 13 records.
- `src/catalog.ts`: combines and de-duplicates arrays to produce 90 records.
- `src/features/guide/portalDirectory.ts`: 36 portal entries (28 states + 8 UTs).
- All 90 record source dates in the inspected three arrays: 2026-11-07.
- One scholarship record has a non-empty machine-readable `rules` array; 89 records leave rules empty for official review.
- 14 test files were found in tracked source:
  - `src/App.test.tsx`
  - `src/EssayWorkspace.test.ts`
  - `src/FundingPlanner.test.ts`
  - `src/colorContrast.test.ts`
  - `src/data.test.ts`
  - `src/matching.test.ts`
  - `src/features/essay/draft.test.ts`
  - `src/features/guide/portalDirectory.test.ts`
  - `src/features/journey/JourneyProgress.test.ts`
  - `src/features/scholarships/calendar.test.ts`
  - `src/features/scholarships/search.test.ts`
  - `src/features/workspace/ApplicationPipeline.test.tsx`
  - `src/features/workspace/store.test.ts`
  - `src/features/workspace/useWorkspace.test.ts`

## Runtime and governance files inspected
`package.json`, `package-lock.json`, `vite.config.ts`, TypeScript configs, `vercel.json`, `.github/workflows/ci.yml`, `public/sw.js`, `ARCHITECTURE.md`, `DATA_SOURCES.md`, `SCHOLARSHIP_CATALOGUE.md`, `SECURITY.md`, `LICENSE` and `CHANGELOG.md`.

## Key observations
- React + TypeScript + Vite client-only SPA; no backend, database or auth.
- Node >=22.12 and npm >=10.9 are declared.
- CI workflow defines lint, typecheck, Vitest, build and npm audit, but no workflow was triggered in this audit.
- The root MIT License file exists.
- No scholarship source URL was live-checked during this audit; source tests validate HTTPS and metadata shape only.

This snapshot is a targeted source review, not a full manual review of every line in all 92 files.