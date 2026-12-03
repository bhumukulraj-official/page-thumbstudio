# ADR-001 — Next.js full-stack application with canvas rendering

- **Status:** Accepted
- **Context:** ThumbStudio needs one operator UI for text/background, three presets, style/position editing and PNG export. No image generation or external provider is required.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained canvas/PNG rendering library. Bundle approved fonts and compute length/contrast warnings deterministically. Do not add image generation, YouTube integration, likeness cloning or CTR prediction.
- **Consequences:** One deployment fits ₹28,500 and output is reproducible. The client must approve presets/fonts/assets and warning rules. AI imagery, A/B testing or additional presets require new scope and price.
