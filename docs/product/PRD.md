# Product requirements — ThumbStudio

Status: proposed for client confirmation. Budget envelope: ₹28,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Creators make thumbnails in general design tools and repeatedly check sizes and text contrast manually. The buyer is one creator/operator; the buyer pays the studio **₹28,500** and pays hosting directly. Today the operator places a title/subtitle over an owned image or solid background, adjusts font/color/position and exports a PNG. The job is to enter title/optional subtitle, choose an owned image or solid background, use one of three canvas presets, edit font size/color/position and export PNG with length/contrast warnings. The buyer can show a consistent thumbnail produced from owned assets without generated imagery.

## Users and intended result

- **Operator:** the only human role. Enters text, uploads owned images or picks backgrounds, edits layout/style, saves and exports PNG.
- **Worker/service:** renders presets and computes length/contrast warnings/PNG; cannot add text/images, change presets or export without operator action.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Enter a title and optional subtitle; upload an image the client owns or pick a solid background.
2. **F2:** Place the text on one of three fixed canvas presets with approved dimensions.
3. **F3:** Edit font size, color and position within approved bounds with version history.
4. **F4:** Export PNG and warn when the title exceeds the preset limit or text/background contrast fails the approved algorithm/threshold.

## Main user journey

The operator enters text and chooses an owned image or solid background. The operator selects one of three presets, edits font/color/position and saves. Export renders the PNG and computes length/contrast warnings from the same version. The operator decides whether to proceed under the approved warning rule. No image generation, A/B test or CTR prediction occurs.

Domain lifecycle proposal: `draft → laid_out → edited → exported`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove all three preset dimensions, upload validation/ownership, text/position bounds, overflow behavior and hand-checked contrast warnings.
- Prove the exported PNG matches the saved version, warnings are deterministic and worker/anonymous cannot edit designs.
- No image generation, live YouTube A/B testing, likeness cloning or CTR prediction claim. Agree numeric targets using representative thumbnails before acceptance.

## Dependencies and launch constraints

- The client supplies preset dimensions/title limits, contrast algorithm/threshold, upload type/size/ownership and text overflow behavior (`PILOT_SPEC.md` §3).
- One operator, one thumbnail per design, three fixed presets, client-owned uploads or solid backgrounds and one production environment.
- No image generation, live YouTube A/B testing, likeness cloning or CTR prediction.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, private upload storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable editing/preview screens. Baseline workload is one operator/thumbnail, not a design or experimentation platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. TH-01 through TH-05 are unresolved build/acceptance blockers; TH-06 is a commercial gate.
