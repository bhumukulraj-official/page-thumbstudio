# ADR-002 — PostgreSQL with versioned designs and private uploads

- **Status:** Accepted
- **Context:** Exported PNGs and warnings must correspond to the exact text/background/style/preset version, and retries must not duplicate exports.
- **Decision:** Use PostgreSQL for `Design`, `Asset`, `Preset`, `Canvas`, `ExportBatch`, `Warning` and `AuditEntry`. Store uploaded images privately by key with ownership confirmation, and store text/style/position/preset versions with each canvas/export. Enforce operator scope, unique design + version and unique export IDs.
- **Consequences:** Designs and exports are reproducible and uploads are private. The client must approve retention and asset ownership. Exact constraints/indexes are set after TH-01 to TH-05 close.
