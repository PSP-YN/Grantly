# Testing and QA — Grantly

## This audit session

Tests/build/lint were not executed. No scholarship data was independently verified.

## Required acceptance tests

1. Eligibility boundaries: age, income, marks, course, region, category and renewal restrictions.
2. Contradictory/incomplete rules produce “verify with issuer”, not confident positive match.
3. Deadline timezone, leap day, time-of-day and expired record behavior.
4. Official source link integrity and last-verified freshness.
5. Duplicate scholarships and changed terms preserve history.
6. Local storage reset/export and private profile separation.
7. Accessibility, keyboard navigation, low-bandwidth/mobile and print/share.
8. No generated essay invents personal data or academic achievements.
9. XSS/HTML injection in imported scholarship descriptions.
10. Build/release and browser compatibility across supported versions.