# Workspace Persistence and Integrity Review — Grantly

## Current design
The application stores the student profile, saved scholarship IDs, application stages and checklist state in browser localStorage. Funding planner and essay drafts use separate localStorage keys. Users can export/import a combined JSON workspace and clear local data.

## Positive controls observed
- `normalizeStore` discards unknown scholarship IDs, stages and document checklist items.
- Profile strings are trimmed, bounded and have angle brackets removed.
- Funding values are finite, non-negative and capped at 1,000,000,000.
- Essay text fields are length-limited and word-limit settings are bounded.
- Import is limited to 2 MB in the UI and requires the Grantly product marker/workspace structure.
- Export is user-triggered and clear-local-data removes the primary and legacy workspace keys plus planner/essay keys.

## Import-order coupling in catalogue IDs
`src/features/workspace/store.ts` constructs its `scholarshipById` map from `../../data` (the original 62-record array). The composed 90-record catalogue is created in `src/catalog.ts` by mutating that same exported array with supplemental and regional entries. The current `App.tsx` import order evaluates `catalog.ts` before the workspace store, so the normal entry path is expected to populate the shared array before the ID map is constructed. This is a hidden module-evaluation-order dependency, not evidence that the default app currently loses all 28 entries.

The store unit test imports `store.ts` directly and tests only the original CSSS record; it does not verify saving, loading or importing a supplemental/regional record. A different import order or direct consumer of the store module can construct an ID map containing only the original 62 records and reject those other records.

**Required repair:** use one explicit canonical catalogue module for UI and persistence, avoid import-time mutation, and add store/load/import tests for one supplemental record and one regional record. Verify the exact runtime entry graph before changing production code.

## Corrupt workspace recovery
`loadStore()` catches JSON parse/storage errors and returns `defaultStore` without surfacing a recovery state. `useWorkspace` then persists the current state to the primary key in an effect. If the existing workspace JSON is malformed, the default state can overwrite it on startup without offering recovery of the original raw bytes. This is a recoverability issue even though valid data is correctly normalized.

**Required repair:** distinguish missing storage from malformed storage; do not overwrite malformed raw data automatically. Offer export/recovery/reset choices and use versioned migrations.

## Date handling note
The deadline-export handler in `App.tsx` derives its initial "today" value with `new Date().toISOString().slice(0, 10)` (UTC), while the calendar module filters with a local-calendar date. Around a local midnight/UTC date boundary this can give an inaccurate count in the success toast even when the calendar builder applies a second local-date filter. Use the shared `localDateISO()` helper consistently and add component-level timezone boundary tests.

## Data boundaries
The application is intentionally local-first. Browser localStorage is not encrypted, authenticated or guaranteed durable. Export JSON may contain academic/income profile values, funding estimates and draft statements. This limitation is disclosed in README/SECURITY.md.

No user's browser storage or actual Grantly workspace was accessed, modified or recovered during this audit.