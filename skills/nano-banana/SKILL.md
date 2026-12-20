---
name: nano-banana
description: Generate, edit or upscale images to 2K, 4K or 8K using Gemini Nano Banana 3. Covers reference images, exact text, transparency, masked edits, SVG, cutouts, depth and segmentation.
---

# Nano Banana

Inspect the user's images before editing. Assign each reference a role.
Specify what changes, what stays fixed, composition, dimensions and delivery
format. For an exact edit outside a mask, use the restore step in
[editing](references/editing.md).

Use Python 3 and the bundled scripts relative to this skill. Live calls
send inputs to Gemini and incur charges. Use a configured `GEMINI_API_KEY`
or `GOOGLE_API_KEY` for authorized generation. Keep keys out of prompts,
arguments, output and files. For offline request inspection use `--dry-run`.

```sh
python scripts/nb.py generate "..." --aspect 16:9 --size 2K --mime png
python scripts/nb.py edit "..." -i input.png --mime png
python scripts/nb.py upscale -i input.png --size 4K --out larger.png
```

Small inputs may need a billed 2K pass before 8K. Check the saved output visually against the request, including text,
dimensions, likeness, transparency and preserved regions where relevant.
Keep the original and deliver the requested file.

Use [prompting](references/prompting.md), [text and fonts](references/text-and-fonts.md),
[cutouts and layers](references/transparency-and-layers.md), [SVG and upscaling](references/svg-and-upscale.md)
or [depth and segmentation](references/perception.md) for specialized work.
See [request examples](references/request-examples.md) or [live docs](references/live-docs.md)
for other modes and API changes.
