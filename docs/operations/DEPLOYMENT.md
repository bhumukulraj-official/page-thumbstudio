# Deployment, integrations and operations — ThumbStudio

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private upload/export storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, a canvas/PNG rendering library and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database, private uploaded-image/PNG-export storage and the approved licensed fonts.
- Client operator/studio lead supplies three preset dimensions and title/subtitle length limits (TH-01), contrast algorithm/color space/threshold/warning/blocking behavior (TH-02), upload type/size/dimensions/ownership confirmation/retention (TH-03), font list/size/position bounds/text overflow/alignment behavior (TH-04), PNG dimensions/format/quality/export retention, representative fixtures and acceptance signatory.
- No image generation, YouTube integration, likeness cloning, A/B testing or CTR prediction account is required. The client pays hosting/storage/font licensing directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify title/subtitle/background intake, three presets, font/color/position editing, length/contrast warnings and PNG export with synthetic assets. Confirm no image generation, YouTube call, likeness cloning, A/B testing or CTR prediction occurs. Any future AI/media/YouTube integration needs a new ADR, integration contract, asset/likeness review and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production operators, databases and upload/export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `PRESET_DIMENSIONS_JSON`, `TITLE_MAX_CHARS`, `SUBTITLE_MAX_CHARS` — approved canvas/text limits.
- `CONTRAST_ALGORITHM`, `CONTRAST_COLOR_SPACE`, `CONTRAST_THRESHOLD`, `CONTRAST_WARNING_MODE` — warning/blocking behavior.
- `UPLOAD_ALLOWED_TYPES`, `UPLOAD_MAX_BYTES`, `UPLOAD_MAX_DIMENSIONS`, `UPLOAD_OWNERSHIP_REQUIRED=true`, `UPLOAD_RETENTION_DAYS` — private uploads.
- `FONT_LIST`, `FONT_LICENSE_REF`, `FONT_SIZE_BOUNDS`, `TEXT_POSITION_BOUNDS`, `TEXT_OVERFLOW_POLICY`, `TEXT_ALIGNMENT_RULE` — text editing.
- `PNG_EXPORT_DIMENSIONS`, `PNG_FORMAT`, `PNG_QUALITY`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit real uploads, unlicensed assets/fonts, exported thumbnails, credentials or session secrets. Use synthetic/owned assets until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, canvas/PNG libraries and approved fonts in the lockfile/image. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private upload/export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: invalid upload/ownership, over-length text, contrast failure, font/position/overflow and failed PNG export.
4. Verify title/subtitle/owned-image/solid background, three preset dimensions, font/color/position editing, length/contrast warnings and PNG dimensions/format/quality. Replay export and confirm no duplicate/corrupt file; confirm no image generation/YouTube/likeness/A-B/CTR call.
5. Deploy production only after client approval. Record version, migration, preset/font/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client operator/technical contact owns database/upload/export backups and asset/export retention. Proposed baseline until TH-03/TH-05 close: daily encrypted PostgreSQL and private-asset backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Upload/preset/font/edit/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe upload/render failures, contrast/length warnings, export failures, storage growth, database health and backup age. Alert through one client-approved channel without uploaded images or secrets. No external per-render provider cost exists; hosting/storage/font licensing spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect preset/render/export:** stop export, preserve preset/font/render versions, obtain operator correction and identify affected thumbnails; never silently change approved dimensions/fonts.
- **Asset ownership/likeness/exposure:** remove affected public assets/access, preserve sanitized evidence and notify the operator/owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Storage/database outage:** keep thumbnails unexported, preserve retryable state and reconcile export IDs after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
