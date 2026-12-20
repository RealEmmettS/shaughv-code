<!-- Adapted from Google Gemini Nano Banana Parallax for shaughv-code. See ../NOTICE.txt. -->
## 3. Generate & Check `4K` Assets Layer-by-Layer

Install the Node.js asset pipeline and Playwright QA dependencies once before
generating:

```bash
cd {skill_dir}/scripts && npm install && npx playwright install chromium
```

Use `{skill_dir}/scripts/layer_pipeline.mjs` alongside the Style Anchor examples
and prompt recipes in [prompt recipes](prompt-recipes.md). Prefer
sequential `4K` generation calls (or at most `2` concurrent, falling back to
sequential on rate-limit or HTTP errors) to stay within API rate limits and
avoid 4K request timeouts.

### API Key & Environment Setup

`layer_pipeline.mjs` uses the official `@google/genai` SDK and reads credentials
strictly from the user's environment at asset-generation time (the shipped
static site makes zero runtime API calls and contains no keys):

-   **Environment variable:** Export `GEMINI_API_KEY` (or `GOOGLE_API_KEY`),
    with optional `GEMINI_IMAGE_MODEL` (defaults to `gemini-nano-banana-3`). If
    you store your key in a local `.env` file outside the repository, pass
    `node --env-file=.env {skill_dir}/scripts/layer_pipeline.mjs ...`. Keep keys
    out of source code, CLI flags, repositories, and `dist/`. If no key is set,
    ask the user to export one before generating.

1.  **Step A - Generate `z-scene` with all spatial zones explicit:** State where
    the focal landmark sits, where the tall uncluttered copy pocket sits, and
    which corner/borders stay simpler for `z-mid` and `z-near`. Pass
    `--background opaque` for opaque base plates:

    ```bash
    node {skill_dir}/scripts/layer_pipeline.mjs generate \
      --background opaque \
      --prompt "<Complete 4K scene encoding hero sightline + tall uncluttered copy pocket + simple corner/margin zones for z-mid and z-near>" \
      --out work/s1_scene_raw.png
    node {skill_dir}/scripts/layer_pipeline.mjs export-base \
      --src work/s1_scene_raw.png \
      --out assets/layers/s1-scene-3840.webp
    ```

2.  **Step B - Inspect `z-scene` visually BEFORE prompting `z-mid` / `z-near`:**
    Image generators drift, so check two gates immediately after `z-scene`
    renders:

    -   **Sightline & foreground pockets:** Confirm the hero sightline is open
        and the planned `z-mid` / `z-near` zones are unobstructed. If a great
        landmark landed in your planned foreground zone, re-generate `z-scene`,
        pan within overscan, or move that layer to an open counter-balance
        corner before Step C.
    -   **Last-line vertical clearance:** Trace where the **lowest line of body,
        CTA, or address text** will sit on a short-height `16:9` screen
        (`1366x768`, where nav + headline + body/actions typically span `10%` to
        `56-62%` of viewport height). If a dark treeline, high horizon, or busy
        mid-scene ledge sits inside that band, fix it now by re-rolling with a
        lower horizon or planning optical rack-focus / a soft veil.

3.  **Step C - Generate BOTH `z-mid` and `z-near`
    (`--background transparent --ref work/sN_scene_raw.png`), clean RGBA &
    measure bounds:** Build a true 3-plane stack (`z-scene` + `z-mid` +
    `z-near`) on the opening cover and most chapters so depth reads unmistakably
    throughout every rest window. Always pass `--background transparent` on
    foreground `z-mid`, `z-near`, and transition `z-wipe` layers so
    `gemini-nano-banana-3` returns a native 4-channel RGBA PNG. Match
    `z-scene`'s exact **camera elevation angle, real-world physical scale
    relative to nearby objects, and believable surface contact** (avoiding
    top-down cutouts over eye-level rooms, oversized props next to furniture, or
    legless tables floating over water):

    ```bash
    # Midground grounded subject (z-mid)
    node {skill_dir}/scripts/layer_pipeline.mjs generate \
      --background transparent \
      --prompt "<Bottom-bled grounded midground subject in the confirmed open counter-balance zone>" \
      --ref work/s1_scene_raw.png \
      --out work/s1_mid_raw.png
    node {skill_dir}/scripts/layer_pipeline.mjs clean-rgba \
      --src work/s1_mid_raw.png \
      --bleed 12,16,14 \
      --out assets/layers/s1-mid-3840.webp
    node {skill_dir}/scripts/layer_pipeline.mjs inspect-alpha \
      --src assets/layers/s1-mid-3840.webp

    # Near-lens edge frame or aperture shell (z-near)
    node {skill_dir}/scripts/layer_pipeline.mjs generate \
      --background transparent \
      --prompt "<Close-up outer-margin framing element or aperture shell anchored to opposite border(s)>" \
      --ref work/s1_scene_raw.png \
      --out work/s1_near_raw.png
    node {skill_dir}/scripts/layer_pipeline.mjs clean-rgba \
      --src work/s1_near_raw.png \
      --bleed 12,16,14 \
      --out assets/layers/s1-near-3840.webp
    node {skill_dir}/scripts/layer_pipeline.mjs inspect-alpha \
      --src assets/layers/s1-near-3840.webp
    ```

    *(Use `clean-rgba --flip-x` if mirroring a foreground cutout into the
    opposite corner improves balance and directional light still matches; if
    sunlight is strongly one-sided, re-generate that layer for its target corner
    instead. For symmetrical parting doors or shutters, pass `--split-left` and
    `--split-right` to `clean-rgba` to export each half cleanly.)*

--------------------------------------------------------------------------------
