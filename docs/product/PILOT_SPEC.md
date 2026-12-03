# Pilot specification — ThumbStudio

Status: **Proposed for client confirmation**. Price: **₹28,500**. Buyer: creator / video marketer. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Creators make thumbnails in general design tools and repeatedly check sizes and text contrast manually. The buyer is one creator/operator; the buyer pays the studio **₹28,500** and pays hosting directly. Today the operator places a title/subtitle over an owned image or solid background, adjusts font/color/position and exports a PNG. The job is to enter title/optional subtitle, choose an owned image or solid background, use one of three canvas presets, edit font size/color/position and export PNG with length/contrast warnings. The buyer can show a consistent thumbnail produced from owned assets without generated imagery. Success means F1–F4 pass, presets/dimensions are exact, warnings are deterministic and no image generation, CTR prediction or likeness cloning is claimed.

Current cost baseline to confirm before M1: thumbnails per month, design/export minutes, revision frequency and current design-tool spend. No numeric creative-time saving or CTR improvement is claimed.

### Constraints and assumptions

One operator, one thumbnail per design, three fixed presets, client-owned uploads or solid backgrounds and one production environment. No image generation, live YouTube A/B testing, likeness cloning or CTR prediction. The client supplies preset dimensions/title limits, contrast algorithm/threshold, upload type/size/ownership and text overflow behavior.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** the only human role. Enters text, uploads owned images or picks backgrounds, edits layout/style, saves and exports PNG.
- **Worker/service:** renders presets and computes length/contrast warnings/PNG; cannot add text/images, change presets or export without operator action.
- **Anonymous/public:** no access to designs, uploads, presets or exports.

### F1 — Enter title/subtitle and choose background

- **Actor:** Operator.
- **Input:** title, optional subtitle, client-owned image upload or solid background color.
- **Output:** `Design` draft with text, background asset/color and ownership confirmation.
- **Validation:** title/subtitle length limits, image type/size/dimensions and ownership confirmation under TH-03; no generated/likeness assets.
- **Empty state:** no design shows empty text/background fields and no render/export action.
- **Error state:** invalid/oversize image or overlong text leaves the prior draft unchanged and shows field errors.
- **Permission failure:** worker/anonymous cannot create/edit or read another operator's design/upload.

### F2 — Place text on one of three presets

- **Actor:** Operator.
- **Input:** preset ID, title/subtitle and background.
- **Output:** `Canvas` with preset dimensions and initial text layout.
- **Validation:** only the three approved presets, valid dimensions and text/background references; no custom canvas size.
- **Empty state:** no preset selection shows the three choices and no render.
- **Error state:** invalid preset/asset leaves the prior canvas unchanged and shows a retryable error.
- **Permission failure:** worker cannot change presets; anonymous/cross-operator canvas access is denied.

### F3 — Edit font size, color and position

- **Actor:** Operator.
- **Input:** font size, text color, x/y position and optional alignment.
- **Output:** updated `Canvas` with exact style/position and version.
- **Validation:** approved font/size/position bounds, safe color values and overflow rule under TH-04; no generated styling.
- **Empty state:** no canvas shows no editor and the preset action.
- **Error state:** out-of-bounds style/position or stale version leaves the prior canvas unchanged and shows a retryable error.
- **Permission failure:** worker/anonymous cannot edit or read another operator's canvas.

### F4 — Export PNG with length/contrast warnings

- **Actor:** Operator; worker renders/checks.
- **Input:** saved canvas version, preset dimensions, title length and text/background colors.
- **Output:** `ExportBatch` PNG and `Warning` records for title length and contrast, with the operator's export decision.
- **Validation:** title limit and contrast algorithm/threshold under TH-01/TH-02, complete canvas and idempotent export ID; warnings do not silently block unless approved.
- **Empty state:** no saved canvas produces a true empty export state.
- **Error state:** render/export failure is visible/retryable and does not alter the canvas; warnings are not fabricated if inputs are invalid.
- **Permission failure:** anonymous/cross-operator export is denied.

### State and action rules

`draft → laid_out → edited → exported`

- Valid text/background: creates `draft`; preset selection: `draft → laid_out` with approved dimensions.
- Style/position edit: `laid_out → edited`; saving preserves exact values. Reverting is a new version, not a silent overwrite.
- Export computes warnings from the saved version and creates `exported` only after a valid PNG; failed export leaves `edited` and a retryable export.
- Re-export of the same version is idempotent and does not duplicate the batch; a new edit creates a new version and preserves prior exports.
- No state transition generates an image, clones a likeness, runs an A/B test or predicts CTR.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| TH-01 | Three preset dimensions and title/subtitle length limits | Client operator + Studio lead | **Open — blocker** | M1; blocks F1/F2/F4 |
| TH-02 | Contrast algorithm, color space, threshold and warning/blocking behavior | Client operator + Studio lead | **Open — blocker** | M1; blocks F4 |
| TH-03 | Upload type/size/dimensions, ownership confirmation and retention | Client operator | **Open — blocker** | M1; blocks F1 |
| TH-04 | Font list/size/position bounds, text overflow and alignment behavior | Client operator + Studio lead | **Open — blocker** | M1; blocks F3 |
| TH-05 | PNG dimensions/format/quality, export retention and representative fixtures/acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| TH-06 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved presets, contrast, uploads, overflow, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
