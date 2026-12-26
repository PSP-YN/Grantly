# Technical Architecture — Grantly

## Current architecture classification

The repo is documented as browser-only and does not have an authentication service, backend or shared database. Treat it as a local-first prototype rather than a multi-user production service.

## Recommended target architecture after validation

```mermaid
flowchart TD
  Student[Student browser/mobile] --> UI[Responsive scholarship discovery UI]
  UI --> CAT[Verified scholarship catalogue API]
  CAT --> DB[(Curated catalogue database)]
  ISSUER[Official issuer sources] --> REVIEW[Source ingestion and human verification]
  REVIEW --> DB
  UI --> MATCH[Transparent eligibility rules engine]
  MATCH --> EXPLAIN[Rule-by-rule match explanation]
  UI --> TRACK[Private application tracker]
  TRACK --> AUTH[Optional account and encrypted user storage]
  ADMIN[Scholarship curator] --> REVIEW
```

## Design principles

- Separate public scholarship catalogue from private student profile/application status.
- Use deterministic eligibility rules with effective dates, exclusions and explainability.
- Preserve original official terms as source evidence.
- Run freshness checks and human moderation before publishing updates.
- Add authentication only when the product requires cross-device persistence or partner administration.
- Keep application submission with the official issuer site; do not store passwords or automatically submit without an authorized integration.

No target backend is claimed to exist today.