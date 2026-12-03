# Testing and acceptance — ThumbStudio

Status: **cases defined; execution not yet recorded**. Use approved synthetic text, owned images, colors and presets. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| TH-F1-P / TH-F1-F | Text/background intake | **Pass:** the operator saves valid title/subtitle and an owned image or solid background with ownership confirmation. | **Fail:** invalid/oversize image or overlong text leaves the prior draft unchanged; no generated/likeness asset appears; worker/anonymous cannot edit; cross-operator access is denied. |
| TH-F2-P / TH-F2-F | Three presets | **Pass:** each approved preset creates the expected canvas dimensions and initial text layout. | **Fail:** invalid preset/asset leaves the prior canvas unchanged; no custom size or extra preset appears; worker cannot change presets; cross-operator access is denied. |
| TH-F3-P / TH-F3-F | Font/color/position edit | **Pass:** the operator saves approved font size/color/position/alignment and sees the exact canvas version. | **Fail:** out-of-bounds style/position, overflow beyond TH-04 or stale version leaves the prior canvas unchanged; worker/anonymous cannot edit; cross-operator access is denied. |
| TH-F4-P / TH-F4-F | PNG/warnings | **Pass:** the saved version exports a PNG with approved dimensions and deterministic title-length/contrast warnings. | **Fail:** invalid inputs produce no fabricated warning; render failure is retryable and leaves the canvas unchanged; warning/export decision follows TH-02; anonymous/cross-operator export is denied; re-export does not duplicate. |

## Preset, contrast and version checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including preset changes, edits, revert and failed export.
- Test all three preset dimensions, title/subtitle boundaries, long words, font sizes/positions and overflow behavior.
- Hand-check contrast for approved color pairs and verify the algorithm/threshold and warning/blocking decision.
- Export the same version twice and compare PNG/warnings/ID; a new edit creates a new version and preserves prior exports.

## Security and operational checks

- Anonymous/cross-operator users cannot read designs, uploads, canvases or exports; worker cannot edit designs/presets.
- Uploaded images and design content are absent from logs/public URLs; ownership, retention and font/asset licenses are verified.
- Staging smoke, backup restore and one representative text/background/preset/edit/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-operator access, content-integrity, warning-correctness or data-loss defect is accepted. The operator approves F1–F4, presets/contrast/uploads/overflow/export rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Canvas evidence | Preset/dimensions, text/style/position/version and overflow result |
| Warning/export evidence | Title/contrast calculation, warning decision, PNG result and retry |
| Handover | Accepted limitations, asset/retention owner and client signatory |
