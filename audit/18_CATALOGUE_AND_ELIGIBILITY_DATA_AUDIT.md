# Catalogue and Eligibility Data Audit — Grantly

## Snapshot counts
The application catalogue is composed from three static TypeScript sources:
- `src/data.ts`: 62 records.
- `src/dataSupplement.ts`: 15 records.
- `src/dataRegional.ts`: 13 records.
- Total composed catalogue: **90 records** (matching README/product docs).

The portal directory lists starting points for **28 states and 8 union territories**.

## Rule coverage
Static inspection of all three source arrays found:
- One scholarship record with a non-empty machine-readable rule set: PM-USP Central Sector Scholarship (CSSS).
- The other 89 records have `rules: []` and are deliberately shown as **Official review required** rather than receiving a fabricated fit score.
- CSSS currently has five rule checks for academic band, income, application route/year, study mode and other scholarship status.

This conservative design avoids treating unknown requirements as eligibility. However, the product's automatic eligibility matching currently covers only **1 of 90** catalogue entries; for the rest, the value is discovery, source links and preparation support rather than automated matching.

## Source freshness
All 90 records have `lastVerified: 2026-11-07` in the inspected source arrays. This snapshot is 50 days old as of 27 December 2026. The data is static, with no live feed, change detector, source monitor or curator workflow in the app. Some records retain 30 November 2026 application deadlines, which are already past at this audit date.

The data register explicitly says a review date is not a promise that an application window remains open. It also records a conflicting CSSS renewal date (31 October versus 30 November 2026) and leaves it unresolved pending issuer confirmation. That disclosure is good, but the underlying catalogue still requires a new review before a new application cycle is promoted.

## Positive data controls
- Records have stable IDs, provider, amount text, deadline text, region, official HTTPS source, source label, last-verified date, verification note and document checklist.
- Unit tests check unique IDs and names, HTTPS source format, required metadata, review-date format and manual-review notes.
- The catalogue has a separate source register and a scholarship catalogue document.
- The portal directory describes links as starting points, not a complete scheme list.
- The README says the directory is curated, not exhaustive, and tells students to verify dates and rules on the official issuer portal.

## Gaps
1. There is no freshness threshold test; a source record can become stale while still passing the date-format test.
2. Tests do not fetch URLs, verify source content, compare the current official notification or confirm that the programme is accepting applications.
3. No change history per scholarship is stored in the app data model.
4. No curator attribution, review queue, evidence snapshot or correction/report flow exists in the running app.
5. Most scholarships intentionally lack complete encoded rules. The engine must continue to return manual review until every rule/exclusion has primary-source evidence.
6. Amounts and deadlines are plain text; values may be variable, conditional, renewal-only or cycle-specific.

## Required data process
- Give each record a named curator, source revision/reference, cycle/effective date, last-reviewed timestamp and next-review deadline.
- Recheck high-volume national schemes and current state/UT portals before every application cycle.
- Treat a portal listing as discovery evidence only; open the live scheme-specific guideline and notice.
- Store past deadlines with an explicit expired/closed state instead of leaving an old date visually equivalent to an active deadline.
- Add source-change detection and human approval; never silently update eligibility or award amounts.
- Add one fixture per encoded criterion plus negative, missing, boundary, fresh/renewal and conflicting-rule tests.

No issuer page was live-fetched as part of this source review. The report validates the repository's declared source metadata and structure, not the current truth of individual scholarship rules.