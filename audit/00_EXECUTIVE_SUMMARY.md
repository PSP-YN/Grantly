# Grantly — Audit Executive Summary

**Audit date:** 27 December 2026 (Asia/Kolkata)  
**Assessment status:** PARTIAL — targeted source review of the client, data catalogue, persistence, security and tests.  
**Revised portfolio score:** 70/100. See the [portfolio startup ranking](https://github.com/PSP-YN/PSP-YN/blob/main/audit/PORTFOLIO_STARTUP_RANKING.md).

## Product thesis
A browser-first scholarship discovery and application-preparation workspace. The current app combines 90 source-linked records, explicit/manual eligibility states, student-owned tracker/checklists, an INR funding-gap calculator, a personal-statement workspace and a directory of state/UT portals.

## Executive finding
Grantly is one of the more disciplined prototypes in the portfolio. The README and SECURITY.md accurately state that it is client-side only: no auth, backend, database, remote profile transmission, official application submission or award prediction. It has 14 test files, typed domain modules, a Vite build/lint/typecheck/test pipeline, local backup/restore, MIT licence and a source register.

Important limits and findings:
- The 90 records are static: 62 core + 15 supplemental + 13 regional. All 90 have the same source review date, 7 November 2026; this is 50 days old at the audit snapshot.
- Only CSSS currently has machine-readable eligibility rules. The other 89 correctly return “Official review required”; automatic eligibility coverage is therefore 1/90, not a broad rules engine.
- The source register documents unresolved CSSS deadline snapshots and warns that scheme availability must be checked with the issuer. Some 30 November 2026 dates have passed.
- Workspace persistence has hidden import-order coupling: store ID validation reads the original data array, while catalogue composition mutates that array at import time. The standard App import order evaluates the combined catalogue first, so no default-flow loss is established; direct store imports/tests may only know 62 IDs.
- Malformed localStorage JSON is silently replaced with a default workspace, and the hook can persist that default back to the primary key. Recovery should happen before overwrite.
- Student profile, income band, funding assumptions and statement drafts live in unencrypted browser localStorage. This is disclosed and currently no data is transmitted to a Grantly backend.
- Deadline export compares a UTC date in App.tsx before the calendar module applies a local date; toast counts can diverge around timezone boundaries.
- Tests exist but were not executed. CI YAML was inspected but not triggered; GitHub Actions remain untouched.

## Commercial assessment
**70/100.** The social problem and source-aware workflow are credible. A college, scholarship office, CSR foundation or NGO-sponsored distribution model is more plausible than charging financially constrained students. However, no partner, budget owner, paid pilot, retention, completed-application uplift or measurable student outcome has been verified. Product value depends on sustained source curation and current-cycle accuracy.

## Immediate priorities
Create a source freshness/review workflow; expand rule coverage only when primary-source criteria are complete; fix workspace import-order coupling and corrupted-storage recovery; add regression tests for all catalogue partitions and migration; validate current-cycle records with issuers; pilot with one college/CSR/NGO partner.

## Evidence boundary
See [audit/INDEX.md](./INDEX.md), [catalogue audit](./18_CATALOGUE_AND_ELIGIBILITY_DATA_AUDIT.md), [security/privacy review](./17_SECURITY_PRIVACY_REVIEW.md) and [workspace integrity review](./19_WORKSPACE_PERSISTENCE_INTEGRITY.md). No tests/builds, live issuer verification, browser/accessibility run, user interview, legal review or partner validation was performed. No application source, deployment, secrets, Actions settings or user data were changed.

## Completion verdict
**NOT COMPLETE.** This is a targeted source review, not a full 41-category technical audit or independent market validation.