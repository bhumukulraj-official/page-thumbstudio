# 00 — Playbook · ThumbStudio (human guide)

Paths in this suite are relative to the repo root. `_state/` means `ai-prompts/_state/`. Case IDs use the prefix `TH-`.

## 1. Product, stack, gates

- **Product:** ThumbStudio, a YouTube thumbnail editor for one operator. The operator enters a title and optional subtitle, picks an owned image or a solid background, places the text on one of three fixed presets, edits font size, colour and position, and exports a PNG. The PNG carries deterministic title-length and contrast warnings. No generated image, YouTube call, likeness cloning, A/B test or CTR prediction (`docs/product/SCOPE.md`).
- **Budget:** ₹28,500 fixed, bounded pilot. Hosting, storage and font licences are paid directly by the client (`docs/product/SCOPE.md`).
- **Stack (from `docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`):** one Next.js full-stack app, server-side domain modules, a maintained canvas/PNG rendering library, PostgreSQL, private upload/export storage. Prisma, `npm` scripts and the exact commands are *proposed* in `docs/operations/DEPLOYMENT.md` and must be confirmed in `12`.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (F1 inputs, sample data, access/permissions, baseline fixtures) · **M2** reviewable pilot (F1–F4 and failure handling on staging) · **M3** handover (acceptance tests, repo/export, deployment instructions, restore evidence, named signatory).

## 2. Run order

Numeric order, with **two stated exceptions**: `16` runs before any `20+` prompt, and `33` runs after `16` and before `20` because F1 uploads and F4 exports both depend on private storage. Start every prompt by attaching the files in its **Attach** line.

| # | Prompt | Mode · fresh chat | Expected artifact | Checkpoint question for you |
|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only · yes | `_state/SPEC-LOCK.md` | Have the owners answered TH-01…TH-05 and the GAP questions, or approved each assumption? |
| 11 | `11-plan.md` | Plan · yes | `_state/PLAN.md` | Approve `_state/PLAN.md` (slices, library choices) before `12`. |
| 12 | `12-scaffold.md` | Plan then Agent · yes | tooling, README, first commit | Do the real commands in README run on a clean checkout? |
| 13 | `13-ci-guardrails.md` | Agent · yes | CI workflow, PR template, CODEOWNERS | Did you enable branch protection (human task)? |
| 14 | `14-data-model.md` | Plan then Agent · yes | schema, migrations, synthetic seed | Have you read the constraints against ADR-002? |
| 15 | `15-auth-permissions.md` | Plan then Agent · yes | auth, sessions, role and ownership checks | Do the denial tests cover operator, worker, anonymous, cross-operator? |
| 16 | `16-cross-cutting-foundations.md` | Agent · yes | env schema, logger, error envelope, health, headers | Does startup fail fast on a bad env? |
| 33 | `33-files-and-storage.md` | Plan then Agent · yes | upload validation, private storage, authorised download | Is TH-03 closed? Are fonts licensed? |
| 20 | `20-feature-F1.md` | Plan then Agent · yes | F1 slice = **golden example** | Review F1 line by line; later prompts copy it. |
| 21 | `21-feature-F2.md` | Plan then Agent · yes | F2 slice | Are exactly three presets active, with no custom size? |
| 22 | `22-feature-F3.md` | Plan then Agent · yes | F3 slice | Do stale versions return 409 without changing the canvas? |
| 23 | `23-feature-F4.md` | Plan then Agent · yes | F4 slice | Do hand-checked contrast pairs match the TH-02 rule? |
| 35 | `35-background-work.md` | Plan then Agent · yes | in-process render service boundary, retention purge script | Is the worker still not a queue? |
| 38 | `38-ui-states-and-a11y.md` | Agent · yes | consistent UI states, keyboard use | Does each screen show loading, empty, error, denied? |
| 39 | `39-privacy-consent-retention.md` | Plan then Agent · yes | data inventory, retention, erasure | Does counsel need to see the inventory? |
| 50 | `50-unit-test-gap-pass.md` | Agent · yes | new unit tests | Are any tests skipped or weakened? (must be none) |
| 51 | `51-integration-tests.md` | Agent · yes | integration suite on a real DB | Does it run against a disposable DB only? |
| 52 | `52-e2e-acceptance.md` | Agent · yes | three E2E journeys | Are only critical journeys here? |
| 53 | `53-negative-security-privacy-tests.md` | Agent · **fresh, docs only** | negative test suite | Have you reviewed these tests yourself? |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent · yes | race/replay tests | Is the clock and ID source injected? |
| 55 | `55-test-evidence-register.md` | Agent · yes | `docs/engineering/TEST_EVIDENCE.md` | Is every unrun case `NOT RUN`? |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent · yes | axe and keyboard evidence | Did you do the manual keyboard pass? |
| 57 | `57-performance-smoke.md` | Agent · yes | query plans, smoke numbers | Are numbers sized to one operator? |
| 60 | `60-self-review-and-human-pass.md` | Agent · yes | trimmed diff | Did you read every changed file? |
| 61 | `61-security-review.md` | Read-only then fix · yes | findings with file and line | Which findings do you accept? |
| 62 | `62-independent-review.md` | Read-only · **fresh** | ranked findings, no edits | Which findings become fixes? |
| 63 | `63-supply-chain-and-license-audit.md` | Agent · yes | dependency and licence register | Does any licence block handover? |
| 70 | `70-deployment-staging.md` | Agent (staging only) · yes | staging deployment record | Did you supply staging credentials yourself? |
| 71 | `71-backup-restore-runbook.md` | Agent · yes | runbook, restore drill record | Was a restore drilled into an isolated DB? |
| 72 | `72-handover-docs.md` | Agent · yes | handover pack, `CHANGELOG.md` | Do the docs match the code as built? |
| 73 | `73-release-gate-audit.md` | Read-only · yes | M1–M3 pass/fail report | Will you decide acceptance yourself? |

Re-run `55` after `56`, `57`, `70` and `71` so the register includes their evidence. Prompts `12`, `13` and `15` can start while TH-01…TH-05 are open, because the env schema has no defaults for them.

Utilities, any time: `90-bugfix.md`, `91-change-request.md`, `92-resume-context.md`, `93-dependency-update.md`.

**Working rules.** One stage per chat for long stages. Commit after each green stage. Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt rather than patching with follow-ups.

## 3. Traceability (case → prompt → lowest proving level)

Doc IDs come from `docs/engineering/TESTING_STRATEGY.md`. `TH-X-*` IDs are derived from its "Preset, contrast and version checks" and "Security and operational checks" sections and from `docs/product/PRD.md` acceptance bullets.

| Case | Owning prompt(s) | Level |
|---|---|---|
| TH-F1-P | 20 | unit (text validators) + integration (draft with solid and uploaded background) + e2e J1 |
| TH-F1-F | 20, 15 | unit + integration (draft unchanged, no generated asset, worker/anonymous/cross-operator denied) |
| TH-F2-P | 21 | unit (dimensions, initial layout) + integration + e2e J1 |
| TH-F2-F | 21, 15 | integration (canvas unchanged, no custom size, worker denied) |
| TH-F3-P | 22 | unit (bounds) + integration + e2e J1 |
| TH-F3-F | 22, 54 | unit (bounds, overflow) + integration (stale version → 409) |
| TH-F4-P | 23 | unit (warnings) + integration (PNG decoded to preset size) + e2e J1, J2 |
| TH-F4-F | 23, 54 | integration (no fabricated warning, retryable failure, no duplicate re-export, denied export) |
| TH-X-STATE | 50, 51 | unit (property-based, every legal and illegal transition) + integration |
| TH-X-PRESET | 21, 50 | unit (all three presets, boundaries, long words) |
| TH-X-BOUNDS | 22, 50 | unit (font size, position, overflow) |
| TH-X-CONTRAST | 23, 50 | unit (hand-checked colour pairs, threshold, warning decision) |
| TH-X-REEXPORT | 23, 54 | integration (same version twice; new edit keeps prior exports) |
| TH-X-FIDELITY | 23, 51 | integration (PNG equals saved version) |
| TH-X-UPLOAD | 33 | unit (type/size/dimensions) + integration (real content sniffing, rename on store) |
| TH-X-ACCESS | 15, 53 | integration (each role against each forbidden action) |
| TH-X-LOGS | 16, 53 | integration (no image bytes, text or paths in logs or public URLs) |
| TH-X-NOGEN | 51, 63 | integration (no outbound call in any flow) + dependency audit |
| TH-X-LICENSE | 33, 39, 73 | manual evidence (font and asset licence, ownership, retention) |
| TH-X-SMOKE | 52, 70 | e2e on staging |
| TH-X-RESTORE | 71 | ops drill, recorded |

E2E journeys (`52`): **J1** log in, create, choose preset, edit, export with no warnings, download. **J2** overlong title and low-contrast colours, warnings shown, operator decision recorded, export. **J3** anonymous and cross-operator access denied.

## 4. Open-decision register

`10` must run first. The owner must answer before any gated prompt runs.

| ID | Undecided | Owner | Blocks (prompts) |
|---|---|---|---|
| TH-01 | three preset dimensions, title/subtitle limits | Client operator + Studio lead | 14, 16, 20, 21, 23 |
| TH-02 | contrast algorithm, colour space, threshold, warn/block rule | Client operator + Studio lead | 16, 23, 50, 52 |
| TH-03 | upload type/size/dimensions, ownership confirmation, retention | Client operator | 14, 16, 20, 33, 35, 39, 53 |
| TH-04 | font list, size/position bounds, overflow, alignment | Client operator + Studio lead | 16, 21, 22, 33, 50 |
| TH-05 | PNG dimensions/format/quality, export retention, fixtures, signatory | Client owner | 14, 16, 23, 33, 35, 39, 55, 57, 70, 73 |
| TH-06 | tax, revisions, warranty, support, cancellation, IP (commercial) | Studio lead + Client owner | 72, 73 (no code) |
| TH-01…TH-05 (all) | test and ship stages assert approved values | as above | 50, 51, 52, 70 |
| GAP-01…GAP-12 | doc gaps found while writing this suite (see §9) | Studio lead (client where noted) | per `10` |

## 5. Human-only tasks

Client accounts, hosting and private storage, staging and production credentials, font licences, owned fixture images, DNS, production deployment, branch protection and reviewer assignment, legal review, tax treatment (TH-06), acceptance signature at M3, recording payments. Agents never mark a gate accepted or a payment received.

## 6. Operating the agent safely

- Use a sandbox or dev container. Never auto-accept destructive commands. No production credentials or real thumbnails/personal data in any session.
- Keep `.env*` and keys out of agent context with `.cursorignore` (`12` creates it).
- Read every file in each diff before committing. Record the tool and model in the PR description, never in code.
- Forbidden without your approval: `curl | sh`, force-push, dropping any database that is not a disposable test database, deleting outside the repo.

## 7. Skipped prompts

- `30-integration-*`: no integration contract file exists; the product has no outside provider (`docs/operations/DEPLOYMENT.md`).
- `32-payments`: `PAYMENTS = NO`; the product takes no payment.
- `34-llm-features`: `LLM = NO`; no model API (`docs/architecture/ARCHITECTURE.md`).
- `36-realtime-or-live-updates`: `REALTIME = NO`; operations are synchronous.

## 8. Risk flags

PAYMENTS NO · LLM NO · FILE_UPLOAD YES · EXTERNAL_FETCH NO · INBOUND_WEBHOOK NO · PERSONAL_DATA YES (operator login data, images that may show people; confirm in `10`) · SENSITIVE_DATA NO · MINORS NO (confirm in `10`) · MULTI_TENANT NO (single operator, `businessId` used as an ownership scope) · SCHEDULER OPEN (retention purge) · REALTIME NO · PDF_OR_DOCX_EXPORT NO (PNG export is covered in `33`) · PUBLIC_UI NO (login-only operator UI; any UI still gets `38`/`56`) · EXTERNAL_API_EXPOSED NO.

## 9. Known doc gaps and standards conflicts

- **GAP-01:** the M1 gate says "provider sandbox success", but the product has no provider. `73` treats it as not applicable once the owner confirms.
- **GAP-02:** Prisma and the npm commands are only "proposed" (`DEPLOYMENT.md`). `10` asks for confirmation.
- **GAP-03:** the canvas/PNG library and how the editor preview matches the export are not chosen. `11` proposes a server-rendered preview from the same renderer; the owner approves.
- **GAP-04:** the operator login mechanism, how the operator account is created (no sign-up is specified) and password reset are not defined (`ADR-003`).
- **GAP-05:** "Worker/service" renders and checks but "cannot initiate exports", while `ExportBatch` says "Worker render" and all operations are synchronous. The suite builds the worker as an in-process service principal that acts only inside an operator-initiated export. No queue.
- **GAP-06:** `Preset` is "Operator read/write/approve" in the data model, but F2 says exactly three presets and no custom size, and `PRESET_DIMENSIONS_JSON` is also an env name. The suite treats the three presets as seeded data from approved config and builds no preset editor.
- **GAP-07:** the data model has no place for per-version text/background snapshots, and the state list has no transition for editing from `edited` or `exported`, changing a preset after `laid_out`, or editing the title after layout. `10` records conservative assumptions: every saved change creates a new immutable canvas version that snapshots text and background.
- **GAP-08:** `ExportBatch` has no field for the operator's warning decision or for the export ID used for idempotency.
- **GAP-09:** personal-data and minors flags are not stated in the docs.
- **GAP-10:** no scheduler or purge mechanism is named for `UPLOAD_RETENTION_DAYS` and `EXPORT_RETENTION_DAYS`.
- **GAP-11:** the host and private storage (`EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`) are not chosen.
- **GAP-12:** UI language, display time zone and browser targets are not stated. Baseline defaults apply (English, `Asia/Kolkata`, current mobile and desktop browsers).
- **Standards vs docs:** the baseline asks for an idempotency key on create operations; the docs require it only for export. The baseline wins; design creation also accepts one. The baseline's malware scanning applies only if the owner asks for it in TH-03.

## 10. For the client's counsel

Not legal advice. Review: the ownership-confirmation wording and its record (TH-03), retention and deletion terms for uploads and exports (TH-03, TH-05), font and asset licences, handling of images that show people, DPDP Act 2023 / Rules 2025 applicability and dates (core obligations commence 13 May 2027 per the sources reviewed), breach-intimation steps in the runbook, and the commercial terms in TH-06. The price excludes legal, tax and security certification.
