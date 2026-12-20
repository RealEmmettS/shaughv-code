---
name: nano-banana-parallax
description: Build scroll-driven layered scenes with Nano Banana, transparent artwork, reversible parallax, responsive framing and Playwright contrast checks.
license: Apache-2.0
metadata:
  author: Google Gemini
  origin: gemini-original
  version: "1.0.0"
---

<!-- Adapted from Google Gemini Nano Banana Parallax. See NOTICE.txt. -->

# Nano Banana Parallax

Plan a continuous scene around the subject and reading order. Mark focal
points, clear areas for text and the travel of each depth plane. Keep a
complete still and a shared coordinate system. Reuse supplied layers where
possible. See [scene planning](references/scene-planning.md) or
[prompt recipes](references/prompt-recipes.md) for complex shots.

For [layer generation and cleanup](references/layer-workflow.md), use
Node 22+ with the dependencies in `scripts/package-lock.json`.
`scripts/layer_pipeline.mjs` supports generation, export, alpha inspection
and contrast checks. Only authorized generation needs a Gemini key and
incurs API charges. Keep credentials out of the delivered site.

Drive transforms from scroll position so reversing and resizing preserve
the scene. Allow overscan, fill areas exposed by motion and give reduced
motion users a legible static view. Inspect edges, alignment and text
contrast at rest and mid-transition on phones and desktops. See
[stage and QA](references/stage-and-qa.md) for framing and the Playwright
capture commands in `scripts/qa_capture.mjs`.
