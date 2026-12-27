# Risk Register — Grantly

| ID | Risk | Likelihood | Impact | Priority | Mitigation |
|---|---|---|---|---|---|
| GRA-R01 | Scholarship deadline/eligibility becomes stale | High | High | P0 | Scheduled source reviews, stale/expired labels, curator and current-cycle evidence. |
| GRA-R02 | Incomplete rules create false eligibility certainty | Low under current conservative UI | High | P1 | Keep unknown/manual-review; encode only fully verified criteria. |
| GRA-R03 | Only one of 90 records has automated eligibility rules | Certain | Medium/High | P1 | Expand only with source-backed rules; be transparent about manual review. |
| GRA-R04 | LocalStorage exposes profile/income/drafts on shared device | Medium | Medium/High | P1 | Minimise fields, disclose risk, clear/export controls and optional encrypted export. |
| GRA-R05 | Invalid workspace JSON is overwritten by empty default | Medium | High | P1 | Preserve raw data and explicit recovery UX before saving. |
| GRA-R06 | Persistence ID set depends on catalogue import order | Certain design coupling | Medium/High | P1 | Single immutable catalogue dependency and round-trip tests for 90 IDs. |
| GRA-R07 | No clear payer or willingness-to-pay evidence | High | High | P1 | College/CSR/NGO pilot with budget owner and measurable outcome. |
| GRA-R08 | Calendar UI uses UTC day while helper uses local day | Medium | Low | P2 | Use localDateISO consistently and test timezone boundaries. |
| GRA-R09 | B2B cloud/admin expansion creates new personal-data risk | High if implemented | High | P1 | Threat model, tenant controls, privacy/security review before backend. |
| GRA-R10 | No runtime acceptance in this audit | Certain | Medium | P1 | Run local check suite and manual accessibility/offline acceptance in authorised environment. |

This is source-review prioritisation, not a penetration-test result or probability model.