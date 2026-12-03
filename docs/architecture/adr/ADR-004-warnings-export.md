# ADR-004 — Deterministic length/contrast warnings and versioned PNG export

- **Status:** Accepted
- **Context:** Title length and text/background contrast affect readability, but warnings must not be arbitrary or silently alter the design. Export must match the saved canvas.
- **Decision:** Evaluate title length against the approved preset limit and contrast using the approved color-space/algorithm/threshold. Store warning results with the canvas version and require an explicit operator export decision if warnings are present. Render the PNG from the same saved version with approved dimensions/format. Re-export is idempotent by export ID.
- **Consequences:** Warnings and exports are explainable and reproducible. The client must close limits/algorithm/overflow rules. Automated design suggestions, image generation or CTR prediction require new scope and review.
