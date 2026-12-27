# Test Evidence — Grantly

## Test files found
Fourteen tracked test files:
- src/App.test.tsx
- src/EssayWorkspace.test.ts
- src/FundingPlanner.test.ts
- src/colorContrast.test.ts
- src/data.test.ts
- src/matching.test.ts
- src/features/essay/draft.test.ts
- src/features/guide/portalDirectory.test.ts
- src/features/journey/JourneyProgress.test.ts
- src/features/scholarships/calendar.test.ts
- src/features/scholarships/search.test.ts
- src/features/workspace/ApplicationPipeline.test.tsx
- src/features/workspace/store.test.ts
- src/features/workspace/useWorkspace.test.ts

## Execution status
- Tests run: 0.
- Build/lint/typecheck/npm audit: NOT RUN.
- Live scholarship source verification: NOT RUN.
- Eligibility-rule accuracy: NOT MEASURED.
- PWA/real-browser/offline: NOT TESTED.
- Accessibility using keyboard/screen reader: NOT TESTED.
- Student/institution partner acceptance: NOT TESTED.
- GitHub Actions: inspected only; no workflow triggered.

## Coverage note
Tests cover catalogue metadata, the single CSSS ruleset, workspace normalization/export, search, calendar, journey, portal directory, app/pipeline, planner/essay and selected contrast. They do not cover localStorage-corruption recovery or supplemental/regional store IDs across direct module load and app entry imports.