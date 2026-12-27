# Testing and Quality Assurance — Grantly

## Test files found
Fourteen tracked test files were found:
1. `src/App.test.tsx`
2. `src/EssayWorkspace.test.ts`
3. `src/FundingPlanner.test.ts`
4. `src/colorContrast.test.ts`
5. `src/data.test.ts`
6. `src/matching.test.ts`
7. `src/features/essay/draft.test.ts`
8. `src/features/guide/portalDirectory.test.ts`
9. `src/features/journey/JourneyProgress.test.ts`
10. `src/features/scholarships/calendar.test.ts`
11. `src/features/scholarships/search.test.ts`
12. `src/features/workspace/ApplicationPipeline.test.tsx`
13. `src/features/workspace/store.test.ts`
14. `src/features/workspace/useWorkspace.test.ts`

## Test design strengths
- Catalogue metadata tests check unique IDs/names, HTTPS sources, review notes and date formats.
- Eligibility tests check positive, negative and unknown results for the single CSSS ruleset; schemes without rules are marked manual review.
- Workspace tests normalize unknown IDs/stages/documents and validate export/import.
- Date tests cover explicit deadlines, ICS formatting and local date boundaries.
- UI tests exercise core screens, filters, tracker and dialogs; contrast tests check selected palette pairs.
- CI/package scripts define lint, typecheck, Vitest, production build and npm audit.

## Coverage gaps
- Store tests import the store module directly and test CSSS only; they do not verify supplemental/regional records through save → reload → export/import. This misses the catalogue import-order dependency.
- No test checks malformed localStorage recovery before persistence overwrites it.
- Data tests validate date format, not source age, official URL response or live scheme content.
- No eligibility rules benchmark exists for the 89 manual-review records.
- No real student usability, screen-reader, keyboard-only, mobile PWA, browser quota or offline first-install acceptance.
- No curator/institution acceptance because those capabilities do not exist.

## Audit execution record
**Tests run: 0.** Lint, typecheck, `npm run check`, Vite production build, npm audit and browser tests were not run. The GitHub Actions workflow was inspected but not triggered. Existing test files are not evidence of a passing build.

## Required next tests
1. Test core, supplemental and regional records through store normalization, reload and export/import under direct and app-entry imports.
2. Test corrupt/missing/blocked/quota-exceeded localStorage recovery without silent overwrite.
3. Add source freshness threshold and manually reviewed scholarship snapshots.
4. Add eligibility boundary fixtures from official guidelines.
5. Test date export under UTC and Asia/Kolkata before/after local midnight.
6. Verify PWA offline behavior after first visit, update and stale asset invalidation.
7. Perform keyboard-only, screen-reader and real-device responsive accessibility testing.