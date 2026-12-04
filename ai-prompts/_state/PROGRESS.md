# PROGRESS — ThumbStudio

Build agents update this file at the end of each stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run.

## Prompts

| Prompt | Status |
|---|---|
| 10-discovery-spec-lock | NOT STARTED |
| 11-plan | NOT STARTED |
| 12-scaffold | NOT STARTED |
| 13-ci-guardrails | NOT STARTED |
| 14-data-model | NOT STARTED |
| 15-auth-permissions | NOT STARTED |
| 16-cross-cutting-foundations | NOT STARTED |
| 33-files-and-storage | NOT STARTED |
| 20-feature-F1 | NOT STARTED |
| 21-feature-F2 | NOT STARTED |
| 22-feature-F3 | NOT STARTED |
| 23-feature-F4 | NOT STARTED |
| 35-background-work | NOT STARTED |
| 38-ui-states-and-a11y | NOT STARTED |
| 39-privacy-consent-retention | NOT STARTED |
| 50-unit-test-gap-pass | NOT STARTED |
| 51-integration-tests | NOT STARTED |
| 52-e2e-acceptance | NOT STARTED |
| 53-negative-security-privacy-tests | NOT STARTED |
| 54-concurrency-idempotency-resilience | NOT STARTED |
| 55-test-evidence-register | NOT STARTED |
| 56-accessibility-and-responsive-checks | NOT STARTED |
| 57-performance-smoke | NOT STARTED |
| 60-self-review-and-human-pass | NOT STARTED |
| 61-security-review | NOT STARTED |
| 62-independent-review | NOT STARTED |
| 63-supply-chain-and-license-audit | NOT STARTED |
| 70-deployment-staging | NOT STARTED |
| 71-backup-restore-runbook | NOT STARTED |
| 72-handover-docs | NOT STARTED |
| 73-release-gate-audit | NOT STARTED |

Utilities (`90`–`93`) are run on demand and are not tracked here.

## Acceptance cases

Doc IDs are from `docs/engineering/TESTING_STRATEGY.md`. `TH-X-*` IDs are derived from its check sections and `docs/product/PRD.md`.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| TH-F1-P | 20 | unit, integration, e2e J1 | NOT RUN |
| TH-F1-F | 20, 15 | unit, integration | NOT RUN |
| TH-F2-P | 21 | unit, integration, e2e J1 | NOT RUN |
| TH-F2-F | 21, 15 | integration | NOT RUN |
| TH-F3-P | 22 | unit, integration, e2e J1 | NOT RUN |
| TH-F3-F | 22, 54 | unit, integration | NOT RUN |
| TH-F4-P | 23 | unit, integration, e2e J1, J2 | NOT RUN |
| TH-F4-F | 23, 54 | integration | NOT RUN |
| TH-X-STATE | 50, 51 | unit (property-based), integration | NOT RUN |
| TH-X-PRESET | 21, 50 | unit | NOT RUN |
| TH-X-BOUNDS | 22, 50 | unit | NOT RUN |
| TH-X-CONTRAST | 23, 50 | unit | NOT RUN |
| TH-X-REEXPORT | 23, 54 | integration | NOT RUN |
| TH-X-FIDELITY | 23, 51 | integration | NOT RUN |
| TH-X-UPLOAD | 33 | unit, integration | NOT RUN |
| TH-X-ACCESS | 15, 53 | integration | NOT RUN |
| TH-X-LOGS | 16, 53 | integration | NOT RUN |
| TH-X-NOGEN | 51, 63 | integration, dependency audit | NOT RUN |
| TH-X-LICENSE | 33, 39, 73 | manual evidence | NOT RUN |
| TH-X-SMOKE | 52, 70 | e2e on staging | NOT RUN |
| TH-X-RESTORE | 71 | ops drill | NOT RUN |

## Decisions and deviations

(empty — add one line per approved deviation: date, decision, approver, ADR file if any)
