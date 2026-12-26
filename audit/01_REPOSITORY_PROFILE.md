# Repository Profile — Grantly

**Audit snapshot:** 26 December 2026 (Asia/Kolkata)  
**Repository:** PSP-YN/Grantly  
**Portfolio score:** 73/100 (relative prioritisation).  
**Status:** targeted review; not a complete audit.

## Product identity

Scholarship discovery and application-preparation workspace aimed at helping students find relevant funding opportunities, understand eligibility, organise documents and track applications.

## Current architecture classification

Repository documentation (including SECURITY.md) describes a browser-only prototype. No authentication, backend, database or remote profile transmission is stated. Local browser state makes the prototype simpler and lower-risk in one respect, but it also means no cross-device sync, institutional admin or durable multi-user service has been established.

## Customer hypotheses

Students are the primary users. Potential distribution partners include colleges, scholarship offices, CSR foundations and NGOs. A college/CSR partner may be a more plausible payer than an individual student with limited ability to pay.

## Audit limitations

Selected README/security docs and repository structure were reviewed. No complete source walk, live scholarship verification, test/build, legal review or student usability test was performed.