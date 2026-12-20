---
name: quiver-ai
description: Use QuiverAI for SVG generation, vectorization, editing, animation, icons or API integration. Base = arrow-2.5 (default). HD/Premium = arrow-2.5-telos.
---

# Choose the QuiverAI model

| User's choice | API model ID | Use for |
| --- | --- | --- |
| **Base** (default, standard) | `arrow-2.5` | Everyday illustrations, vector tracing and matching icons |
| **HD / Premium** (Telos, highest detail or best quality) | `arrow-2.5-telos` | Detailed illustrations, dense diagrams and edits with multiple constraints |

Use only these two models. Honor an explicit ID or tier. Otherwise use Base.
An export size alone does not select Premium. Both produce scalable SVG.
If the chosen tier is unavailable, report the limitation without silently
switching models. For Telos omit `temperature`, `top_p` and `presence_penalty`.

For a prompt, describe the subject, layout, style and what to preserve.
See [examples](references/prompting.md) if useful. A prompt request needs no API call.

For implementation or an authorized generation, see [endpoints, examples
and pricing](references/api-reference.md). Keep keys server-side. Preserve
source files and save completed outputs only. Check untrusted SVG for active
content and external resources before embedding. Inspect the render at its
intended size for clipping, lettering and alignment. For motion, check the
transition and loop seam.
