# Security and Privacy Review — Grantly

**Scope:** static review of the browser-only application, Vercel headers, local workspace persistence, service worker and security documentation. No penetration test or browser runtime test was performed.

## Positive controls observed
- The app has no backend API, authentication service, database, analytics integration or remote profile transmission, matching the stated browser-only architecture.
- The current client does not ship API keys or service credentials.
- External scholarship sources are stored as HTTPS URLs with source labels and verification notes.
- React renders interpolated student text as text; no use of dangerouslySetInnerHTML was identified in the inspected app path.
- Imported workspace data is normalized against known IDs, stages, document lists and bounded budget/essay values.
- Vercel configuration sets HSTS, nosniff, frame denial, referrer and permissions policies, COOP and a restrictive CSP. CSP allows same-origin connections and restricts frame/object/form embedding.
- The service worker caches same-origin app-shell/static resources; it does not proxy or cache external government portals.
- SECURITY.md and README clearly warn that localStorage is not encrypted or a secure document vault.

## Findings and limitations
| ID | Severity | Finding |
|---|---|---|
| GRA-SEC-01 | Medium | Profile fields, income band, category, study details, tracker data, funding assumptions and essay drafts are stored in browser localStorage without encryption. This is disclosed, but shared-device/browser-profile exposure remains. |
| GRA-SEC-02 | Medium | No authentication or device/account boundary exists. Anyone using the same browser profile can access the workspace; there is no per-student isolation or remote recovery. This is intentional in the current product boundary. |
| GRA-SEC-03 | Medium | Corrupt/unparseable workspace storage is caught and replaced by defaultStore. The persistence hook subsequently writes its state to the primary key; this can overwrite a malformed stored workspace without first offering recovery/export. |
| GRA-SEC-04 | Low/Medium | Workspace import/export is user-controlled JSON and contains personal profile, funding and statement text. Export files are not encrypted by the app. |
| GRA-SEC-05 | Low | The CSP allows `style-src 'unsafe-inline'`; avoid adding inline scripts or expanding script/connect sources. Existing Vercel headers should be checked against real browser behavior before release. |
| GRA-SEC-06 | Low | SECURITY.md provides a private-reporting instruction but does not specify an independent security contact or response SLA. |

## Privacy boundary
The current app sends no profile, income, funding planner, tracker or essay data to a Grantly backend because no such service exists. This is an important minimisation control. A future cloud-sync or institutional product would materially change the threat model and must not be added without authentication, access control, server-side validation, encryption, tenant separation, deletion, retention, audit logging and privacy review.

## Recommended controls
1. Add an explicit local-workspace recovery path before replacing invalid data; retain the original raw value/export option and show a clear recovery warning.
2. Add local data schema versioning and migration tests.
3. Keep profile questions optional and minimise sensitive data. Continue discouraging identity numbers, bank credentials and uploaded certificates.
4. Warn before exporting workspace JSON that it contains personal information; consider optional client-side encrypted export with a user-held passphrase.
5. Test CSP and PWA behavior on supported browsers; keep the current no-remote-data boundary until a validated business requirement exists.
6. If accounts/backend are introduced, create a new threat model and privacy architecture before implementing sync.

No secret was discovered in the inspected files. No network capture, XSS test, storage forensics, browser/device test or legal review was performed.