# Architecture — ThumbStudio

Status: proposed minimal design for the ₹28,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a canvas/PNG rendering library.** Modules: operator identity → title/subtitle/background intake → three preset canvases → font/color/position editing → length/contrast warnings → PNG export → audit. Every mutation passes server-side validation and operator-scope authorization. No image generation, YouTube integration, likeness cloning, A/B testing or CTR prediction module exists.

Data flow: text + owned image/solid background → preset canvas → style/position version → warning evaluation → PNG export. All operations are synchronous and idempotent by canvas/export version. Uploads are private and ownership-confirmed.

## Conceptual data model and access

- `Design(id,businessId,title,subtitle,backgroundType,backgroundColor,assetId,ownershipConfirmed,status,currentVersion)` — Operator read/write; Worker read.
- `Asset(id,businessId,fileKey,mimeType,size,width,height,ownershipConfirmed,uploadedBy)` — Operator read/create; Worker read. Private file key.
- `Preset(id,businessId,name,width,height,titleLimit,status,version)` — Operator read/write/approve; Worker read. Exactly three active presets.
- `Canvas(id,designId,presetId,fontSize,textColor,x,y,alignment,overflowState,version)` — Operator read/write; Worker read.
- `ExportBatch(id,designId,canvasVersion,exportNumber,status,pngKey,createdBy,createdAt)` — Operator read/create; Worker render. Unique export ID/number.
- `Warning(id,exportBatchId,kind,value,threshold,result,algorithmVersion)` — Operator read; Worker create.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append.

All entities carry stable IDs, business scope and created/updated timestamps. Canvas/export retain exact text, background, style, position and preset versions. Warnings retain algorithm/threshold. Exact constraints/retention are implemented after TH-01 to TH-05 close.

## State flow and invariants

`draft → laid_out → edited → exported`

- Valid text/background creates `draft`; preset selection: `draft → laid_out` with approved dimensions.
- Style/position edit: `laid_out → edited`; saving preserves exact values. Reverting is a new version, not a silent overwrite.
- Export computes warnings from the saved version and creates `exported` only after a valid PNG; failed export leaves `edited` and a retryable export.
- Re-export of the same version is idempotent and does not duplicate the batch; a new edit creates a new version and preserves prior exports.
- No state transition generates an image, clones a likeness, runs an A/B test or predicts CTR.

Reject invalid transitions and stale versions. A failed render/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-operator scope. Every design, asset, canvas and export query checks operator ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may render/check/export but cannot edit designs/presets or initiate exports.
- Validate uploads, text lengths, colors, font/position bounds and preset versions; parameterize database access. Escape rendered text.
- Store uploads/exports privately and serve authorized downloads. Record audit for design, asset, canvas, warning, export and denied attempts.
- Use synthetic/owned assets until production approval. Agree retention/backup, asset/font licenses and offboarding before real campaign content.

## Product-specific safety / design decisions

- Only client-owned uploads or solid backgrounds; no image generation or likeness cloning.
- Exactly three approved presets with fixed dimensions; no custom canvas sizes.
- Title-length and contrast warnings use approved deterministic rules and do not silently alter the design.
- PNG export matches the saved canvas version; no A/B testing or CTR prediction.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
