# Manual QA Templates Package (Web, Mobile, API)  International Standards

This repository provides a set of Manual QA templates aligned with international standards for Web, Mobile, and API. Suitable as a foundation for tidy, traceable QA practice that is ready for real projects.

- ISO/IEC/IEEE 29119 (Test Processes & Documentation)
- ISO/IEC 25010 (Quality Model)
- OWASP ASVS (Web), OWASP MASVS (Mobile), OWASP API Security Top 10 (API)
- WCAG 2.1 (A/AA) for accessibility

## Structure & Contents
- test-strategy.md
- test-plan.md
- test-scenario.md
- test-case.csv
- test-data.csv
- execution-log.md
- defect-report.md
- rtm.csv (Requirement Traceability Matrix)
- test-summary-report.md
- uat-plan.md
- release-readiness-checklist.md
- risk-issue-log.csv
- web-checklist.md (OWASP ASVS + WCAG 2.1)
- mobile-checklist.md (OWASP MASVS)
- api-checklist.md (OWASP API Security)
- device-browser-matrix.csv (Device/Browser matrix)

## Mapping to ISO/IEC/IEEE 29119-3
- Test Plan  `test-plan.md`
- Test Design/Procedure  `test-scenario.md` (high level) + `test-case.csv` (detailed)
- Test Case Specification  `test-case.csv`
- Test Execution Record  `execution-log.md`
- Test Report  `test-summary-report.md`
- Test Strategy (cross-product/project guidance)  `test-strategy.md`

## ID & Naming Conventions
- TS-### (Scenario), TC-### (Test Case), BUG-###, RTM-###, DT-###, RSK-###
- Evidence naming: `TC-012_step-3_pass_YYYY-MM-DD.png`

## How to Use
1) Copy the `templates` folder into your sprint/release folder.
2) Fill `test-plan.md` and `device-browser-matrix.csv` first.
3) Break down scenarios in `test-scenario.md`, then detail verification steps in `test-case.csv`.
4) Execute tests and track progress in `execution-log.md`; report defects via `defect-report.md` (or your ticketing tool).
5) Maintain traceability in `rtm.csv` and prepare the release summary in `test-summary-report.md`.
6) Use domain checklists (`web-checklist.md`, `mobile-checklist.md`, `api-checklist.md`) and `release-readiness-checklist.md` before sign-off.

## Notes
- CSV files can be imported into Excel/Google Sheets or tools like TestRail/Xray/Zephyr.
- Adjust the device/browser matrix according to your target market.
- Protect sensitive data: use synthetic/masked data.

## Additional Trello & SLA Files
- api-environment-matrix.csv (API endpoints & configuration matrix)
- sla-workflow.md (SLA & QA/Defect workflow)
- trello-board-guide.md (Board structure & CSV import guide)
- trello-labels.md (Recommended label set)
- trello-test-cases.csv (Initial 10 cases)
- trello-defects.csv (Dummy defects for import)
- trello-test-cases-additions.csv (Additional TC-061..TC-110)
- trello-test-cases-ALL.csv (All 110 test cases)
- trello-test-cases-ALL-with-owner.csv (All 110 + Owner:QA1..QA4 labels)
- trello-test-cases-web.csv (Filtered Domain:Web)
- trello-test-cases-mobile.csv (Filtered Domain:Mobile)
- trello-test-cases-api.csv (Filtered Domain:API)

## Quick Start
1) Clone this repository to your local machine.
2) Read `test-strategy.md` for organizational/product-level testing strategy.
3) Complete `test-plan.md` for the current sprint/release (scope, schedule, resources, risks).
4) Use `device-browser-matrix.csv` and `api-environment-matrix.csv` to fix target platforms & environments.
5) Derive scenarios in `test-scenario.md`, then detail verification steps in `test-case.csv`.
6) Execute tests, track progress in `execution-log.md`, and file defects via `defect-report.md`.
7) Keep traceability in `rtm.csv` and prepare `test-summary-report.md` before release.
8) Use domain checklists (`web-checklist.md`, `mobile-checklist.md`, `api-checklist.md`) and `release-readiness-checklist.md` before sign-off.

## Trello Integration (CSV Import)
- Use these files for importing into Trello:
  - `trello-test-cases.csv` (seed), `trello-test-cases-ALL.csv` (110 cases),
    `trello-test-cases-ALL-with-owner.csv` (with Owner:QA1..QA4),
    and domain-split files (`trello-test-cases-web.csv`, `trello-test-cases-mobile.csv`, `trello-test-cases-api.csv`).
  - `trello-defects.csv` for defect examples.
- Important CSV columns:
  - `Name`  Card title.
  - `Description`  Steps, expected results, prerequisites, etc.
  - `List`  Target list name (e.g., "Backlog (Test Case)").
  - `Labels`  Multi-value labels (e.g., `Domain:Web,Type:Functional,Priority:P1,...`).
  - `Due Date`  Due date.
- Notes:
  - CSV import is available via Power-Up or native features (depending on plan/power-ups).
  - The `-ALL-with-owner` variant rotates Owner labels (Owner:QA1..QA4) to balance workload.

## SLA & Defect Workflow (Summary)
- See `sla-workflow.md` for response/resolution targets by Severity/Priority.
- Defect flow: New  Triage  In Progress  In Review  Ready for QA  Verified  Closed ( Reopen).
- Test Case statuses: Draft  In Review  Approved  In Test  Passed/Failed/Blocked  Obsolete.
- Strong evidence discipline (screenshots/logs) is recommended for audit and RCA.

## Device/Browser Matrix & API Environment
- `device-browser-matrix.csv`: target devices/OS/browsers/viewports and their testing priorities.
- `api-environment-matrix.csv`: base URLs, API versions, auth, rate limits, and environment configs (QA/UAT/Preprod/Prod).
- Use these to compose pragmatic compatibility coverage vs. risk.

## Directory Structure (Overview)

```text
templates/
 README.md
 test-strategy.md
 test-plan.md
 test-scenario.md
 test-case.csv
 test-data.csv
 execution-log.md
 defect-report.md
 rtm.csv
 test-summary-report.md
 uat-plan.md
 release-readiness-checklist.md
 risk-issue-log.csv
 web-checklist.md
 mobile-checklist.md
 api-checklist.md
 device-browser-matrix.csv
 api-environment-matrix.csv
 sla-workflow.md
 trello-board-guide.md
 trello-labels.md
 trello-test-cases.csv
 trello-defects.csv
 trello-test-cases-additions.csv
 trello-test-cases-ALL.csv
 trello-test-cases-ALL-with-owner.csv
 trello-test-cases-web.csv
 trello-test-cases-mobile.csv
 trello-test-cases-api.csv
 LICENSE-REFERENCES.md
```

## Standards & Compliance
- ISO/IEC/IEEE 29119: Artifacts mapped as summarized above.
- ISO/IEC 25010: Quality characteristics reference (functional suitability, performance efficiency, compatibility, usability, reliability, security, maintainability, portability).
- OWASP: ASVS (Web), MASVS (Mobile), API Security Top 10 (API) covered by domain checklists and TC examples.
- WCAG 2.1 (A/AA): Accessibility verified via dedicated test cases/checklists.

## Customization Tips
- Tailor Domain/Type/Priority/Component labels to your organizations taxonomy.
- Prioritize devices/browsers in `device-browser-matrix.csv` based on your target market share.
- Add metrics in `execution-log.md` (coverage, pass rate, MTTR) for release reporting.
- Use `rtm.csv` to ensure two-way traceability among requirements  test cases  defects.

## License & References
- See `LICENSE-REFERENCES.md` for the standards and references used as the basis for these templates.
- All CSV/MD data is dummy/fictitious for educational and portfolio purposes.

### Badges

[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE-REFERENCES.md)
[![QA Docs](https://img.shields.io/badge/docs-QA%20Templates-brightgreen.svg)](#)
[![Domains](https://img.shields.io/badge/domains-Web%20%7C%20Mobile%20%7C%20API-9cf.svg)](#)

## Code Snippets

```bash
# Run a local markdown linter (example)
markdownlint .
```

```powershell
# Simple merge of test case CSV (example)
Get-Content trello-test-cases.csv, trello-test-cases-additions.csv | Set-Content trello-test-cases-ALL.csv
```

## Table

| Component | Purpose                 | Artifact                 |
|----------|--------------------------|--------------------------|
| Strategy  | QA direction            | `test-strategy.md`       |
| Plan      | Sprint/release plan     | `test-plan.md`           |
| Case      | Verification instructions| `test-case.csv`         |
| Defect    | Defect logging          | `defect-report.md`       |
| RTM       | Requirements traceability| `rtm.csv`               |

## Callout

> Note: Use synthetic data; avoid real PII in examples and attachments.

## Footnote

Example sentence with a footnote[^1].

[^1]: Example footnote for the README.

## Contact
- Interested in discussing/collaborating? Feel free to reach out via issues or my GitHub profile.
