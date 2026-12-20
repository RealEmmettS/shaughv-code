# SHAUGHV Design System

> A typographic-brutalist personal brand system recoloured in vintage tones — for **SHAUGHV** / Emmett Shaughnessy. Built to let design agents produce on-brand interfaces, slides, prototypes, and marketing assets without re-discovering the rules every time.

The reference styles originated in [emmetts_personal_website](https://github.com/RealEmmettS/emmetts_personal_website) and [shaughv_vintage](https://github.com/RealEmmettS/shaughv_vintage). Treat the bundled UI kits as style references, not snapshots of the current live sites. For current asset identities, font defaults, and integration guidance, fetch the [operating guide](https://cdn.shaughv.com/agents) and [live catalog](https://cdn.shaughv.com/tree.json). Browse the [showcase](https://cdn.shaughv.com/showcase) and follow the project workflow in [the design skill](SKILL.md). When adding branding to an existing site, adapt to its current theme.

---

## Index

| File / folder | What's in it |
|---|---|
| `README.md` | This document — brand context, content fundamentals, visual foundations, iconography |
| `SKILL.md` | Entry point for Codex, Claude Code, and compatible skill consumers |
| `BRANDMARK.md` | **How to render and animate the SHAUGHV mark in any framework.** Decision tree, drop-in usage, full animation spec, porting checklist. Read this before placing the mark anywhere. |
| `references/footer.md` | Full footer instructions: paired logos, proportional scaling, adaptable layouts, colors, fonts, accessibility, and framework integration |
| `references/fonts.md` | Family roles, local and CDN loading, variable faces, optional fonts, and notices |
| `examples/footer.html` / `examples/footer.css` | Runnable footer examples with both required logos and shared scaling |
| `colors_and_type.css` | Vintage kit tokens, font loading, semantic variables and type classes. |
| `fonts/` | Static Makira and Paper Mono WOFF2, Paper Mono Variable, notices, and Gail Rock compatibility faces |
| `assets/` | Wordmarks, favicons, animation and loader scripts, optional figurines, and `crests/` containing the original color, original mono, and small footer derivative |
| `preview/` | Small HTML cards rendered in the Design System tab (one specimen per token cluster) |
| `ui_kits/personal_site/` | Hi-fi recreation of `emmettshaughnessy.com` — the canonical brutalist surface |
| `ui_kits/vintage_site/` | Hi-fi recreation of `shaughv_vintage` — the same brand, vintage edition |
| `uploads/` | **The original design files — an intentional archive. Do not prune.** See below. |

### About `uploads/`

`uploads/` is the source-material archive: every font cut the brand has ever used (including
weights, italics, and `.woff` fallbacks that never shipped in `fonts/`), the original brandmark
and figurine exports, and `SHAUGHV AWS Logo List.md` recording the pre-CDN S3 asset URLs.

**Nothing in this skill references it, and that is correct.** It is not a build input — it's the
provenance layer, kept so the original files survive independently of whatever the design system
currently ships. Fonts get swapped, marks get re-exported, hosts get migrated; `uploads/` is what
makes those decisions reversible.

Keep it **git-tracked**. Do not gitignore it, do not delete it to reduce the skill's size, and do
not "tidy" the duplicate or hash-suffixed filenames — the duplication is the point. Every heuristic
that normally flags dead weight (unreferenced, redundant, large) gives the wrong answer here, which
is exactly why this note exists.

---

## Brand at a glance

**SHAUGHV** is the personal brand mark of **Emmett Shaughnessy** — software developer, educator, and founder. The mark itself is a wordmark with a hidden glasses-and-mustache motif baked into the **A**-and-letterforms — a half-portrait, half-typographic logotype.

The kit contains **two reference styles** under the same name:

1. **Personal-site reference** — *brutalist, typography-first, dark, motion-forward*, with near-black and signal orange (`#FF5E1A`).
2. **Vintage reference** — *Bauhaus-inspired, cream-and-sage, optional figurine illustrations*. Uses the same SHAUGHV mark, recoloured.

The bundled styles combine the personal-site grid with vintage colors. Use
that combination, the project's existing theme or an optional CDN starter pack.
Sage is the vintage accent. The personal-site example uses orange for actions.

---

## CONTENT FUNDAMENTALS

How copy is written across SHAUGHV surfaces.

### Voice

**Confident, dry, slightly understated.** A craftsman talking about work, not a brand evangelizing itself. Sentences are short and decisive. No exclamation marks except as wry punctuation. No "we" — SHAUGHV is one person.

### Pronouns

- **First person singular** (`I`, `my`, `me`) for the work. Make availability claims only when Emmett confirms them.
- **Second person** (`you`, `your`) — addressed only when asking the reader to act (CTAs, contact prompts).
- **Never "we"** unless quoting a client.

### Casing rules

Use the destination’s casing. The table describes the bundled kit. A site that uses sentence-case actions can keep them.

| Class | Rule | Examples |
|---|---|---|
| **UPPERCASE** | Headlines, section titles, nav, buttons, eyebrows, labels, work-tile titles, tech pills, skill items | `SELECTED WORKS`, `VIEW SELECTED WORKS`, `DIGITAL CRAFTSMAN`, `INDEX 001 — 027` |
| **Sentence case** | Body copy, descriptions, principles, footer prose | "Software developer, educator, and founder…" |
| **lowercase.tld** | Domain references in /works | `tikset.com`, `reports.qubetx.com` |

Apply uppercase via CSS (`text-transform: uppercase`), not in source — preserves screen-reader pronunciation.

### Tone examples from the kit

- **Hero eyebrow** · `Digital Craftsman`
- **Hero body:** *"Software developer, educator, and founder. I've been shipping apps and teaching technology since 2017 — and I'm just getting started."*
- **About card:** *"I am a web developer and designer with a passion for creating functional, minimalist, and interactive digital experiences."*
- **Vintage tagline** · *"I make websites that look good and actually work."*
- **Principles:** *"Less but better — ship intentional interfaces."* / *"Prototype, validate, and refine quickly."*
- **CTA copy:** `VIEW SELECTED WORKS`, `GET IN TOUCH`, `SEE MORE WORKS →`
- **404 (vintage):** *"Oops. This page doesn't exist. No worries, head back home and we'll get you sorted."*

### Punctuation

- Em-dashes used freely with **thin hair spaces around them** (`&thinsp;&mdash;&thinsp;` or `&nbsp;—&nbsp;`).
- "**/**" used as a glyph separator — often coloured `--accent` so it pops (`Every / thing Shipped.`, `email / LinkedIn / GitHub`).
- "**◆**" used as a marquee separator in the orange ticker on /works.
- Periods used as terminal emphasis on hero phrases (`Every / thing Shipped.`).

### Emoji

**Never.** No emoji in production copy or UI. Iconography lives in `lucide-react` (line icons) and SVG brand assets. The closest thing to a "fun" character is the `◆` rhombus separator.

### Vibe

Opening-title-sequence energy, not startup dashboard. Slightly theatrical. Confident enough to use a single CTA per screen. Comfortable with long pauses (full-screen hero, single sentence). Industrial-mono small text. Generous letter-spacing on all metadata.

---

## VISUAL FOUNDATIONS

The following values describe the bundled vintage reference. Use these choices where they fit the project. For current alternatives, follow the palette and font links in [the design skill](SKILL.md).

### Palette

| Role | Token | Hex | Where it lives |
|---|---|---|---|
| Design white | `--sv-white` | `#FAF8F3` | Preferred when choosing white for surfaces, light text, or details. Resolves the CDN token `--shaughv-white` when available. |
| Background | `--bg` | `#F5F5F0` | Page gradient: cream-200 → cream-100 → cream-200 |
| Raised surface | `--bg-raised` | `#FAFAF8` | Cards, panels, navbar fills |
| Foreground | `--fg` | `#5C5446` | Body copy, headings, hairlines |
| **Primary accent** | `--accent` | `#5B8A5B` (sage) | CTAs, focus, selection, /works ticker glyphs |
| Warm secondary | `--warm` | `#C4A876` (bamboo) | Figurine backdrops, illustration tones |
| Bauhaus red | `--sv-bauhaus-red` | `#B05545` | Bauhaus primitive blocks (sparingly) |
| Bauhaus blue | `--sv-bauhaus-blue` | `#345670` | Bauhaus primitive blocks (sparingly) |
| Bauhaus yellow | `--sv-bauhaus-yellow` | `#D6A52E` | Bauhaus primitive blocks (sparingly) |
| Brand orange (legacy) | `--sv-brand-orange` | `#FF5E1A` | Official media and the personal-site example |

Keep reusable colors in the consuming project’s tokens. For a CDN pack, copy the scoped CSS and use its text and action color pairs. Check the resulting foreground, hover, focus and selection on the actual background.

### Type

| Role | Family | Where |
|---|---|---|
| Standard sans | **Makira** | Headings, display, body, interfaces, buttons, and labels |
| Standard monospace | **Geist Mono** (SIL OFL 1.1) | Headings, display, body, interfaces, buttons, code, and data |

Makira and Geist Mono are two versatile voices; neither is restricted to one text role. The existing type classes are useful presets and can be reassigned to fit a project. Geist Serif is the default whenever serif typography is used. The CDN combined stylesheet includes it and retains Paper Mono and Gail Rock for compatibility. **Geist, Michelangelus, IBM Plex Mono, and Unbounded are opt-in**, loaded separately only when the design calls for them. Read [`references/fonts.md`](references/fonts.md) for the complete loading and availability guide; use `fonts.all.defaults` in the live catalog for current defaults.

Aggressive type-step policy: reserve `2xl:` (≥1536 px) for billboard sizes. 13″ laptops at 1280 px should land on the penultimate step.

### Spacing & layout

- **Container:** `max-width: 1920px`, `padding-x: clamp(1.5rem, 5vw, 3rem)`.
- **Section padding:** `padding-y: clamp(4rem, 9vw, 8rem)` (use `--section-py`). Default is roomy — sections breathe.
- **Grids:** asymmetric 12-col is the default. Common spans are `1 / 4 / 6 / 1` (project rows) and `8 + 4` (works-hero counter).
- **Radii:** **square by default.** Pills (`9999px`) only for chips and icon-button circles. `20px` / `32px` reserved for the contact-form-style outer wrappers.

### Backgrounds & surfaces

- **Page:** cream gradient, vertical. Not flat — there's a subtle warmth bias toward cream-200 at the edges.
- **Full-bleed images:** never. Imagery is windowed inside bordered frames, default `grayscale` filter, fades to color on hover.
- **No textures, no patterns, no noise**, with one exception: the **DotMatrix** canvas — a fixed full-viewport background of 1.5px dots on a 30px grid, magnetically attracted to the cursor within a 150px radius. 22% opacity. Sage on cream.
- **Bauhaus primitives** (`BauhausCircle`, `BauhausLine`) at 5–20% opacity behind hero / about sections. Never inside content; always behind.

### Borders & dividers

- **Default:** 1px solid `--border-hairline` (olive @ 18%). Used everywhere a separator is needed.
- **Strong:** 1px solid `--border-strong` (full olive) on project rows, work tiles, filter bar, top/bottom rules.
- **Accent stripe:** `border-l` of `--accent` on Skills columns and quote blocks.
- Fine `h-px` hairlines with `bg-gradient-to-r from-transparent via-fg/20 to-transparent` for centred section dividers.

### Shadows

Shadows are **rare** — depth is structural (borders + spacing), not floating. Two exceptions:

| Shadow | Value | Used on |
|---|---|---|
| Card lift | `0 6px 24px rgba(92,84,70,0.08)` | About cards, raised panels |
| Glass float | `0 30px 80px rgba(32,79,32,0.12)` + `backdrop-blur(xl)` | Contact form panel |

No inner shadows, no glow effects, no neumorphic dimensionality.

### Gradients

Used **only** as atmospheric **radial-gradient overlays** behind hero / about / contact:

```css
background:
  radial-gradient(circle at 15% 20%, rgba(91,138,91,0.12), transparent 42%),
  radial-gradient(circle at 85% 15%, rgba(196,168,118,0.10), transparent 40%),
  radial-gradient(circle at 45% 90%, rgba(91,138,91,0.08), transparent 45%);
```

Never as button fills, never as text fills, never as full-bleed backgrounds.

### Animation and motion

Read the [live standard](https://cdn.shaughv.com/motion-and-interaction) for
every CDN site. Give the visitor at least one interaction that explains the
content or improves their task. Scale the work to the project. A utility might
recalculate a small graph as a slider moves. A portfolio could unfold a scene
across several sections. Keep the existing CDN defaults and the destination’s
navigation, accessible controls and identity intact.

**Plan the movement.** For the [print shop](https://shaughv.com/), paper
advances, the cutter makes contact and a hand lifts the print. Each movement
has a cause. For [Emmett’s name](https://emmettshaughnessy.com/), an engraved
hand draws attention to the letters and changes orientation on a narrow screen.
Write down what prompts each action, which element leads, where the movement
settles and what to show if a visitor changes direction midway.

**Study the paper first.** In [Qork’s opening](https://cdn.shaughv.com/motion-studies#paper-hinges),
stop at 500 ms. Compare Near, Middle and Far before showing All. Trace one
pleat to its spine, measure the pivot relative to its crop and check the
smaller return swings. For [the plane](https://cdn.shaughv.com/motion-studies#plane-and-wake),
sample the path at the rear fold and rotate the drawing around that fold.
For [the envelope](https://cdn.shaughv.com/motion-studies#sealed-envelope),
match the two closed frames. Keep the cover still during a delay and restore
the action on failure. Use the [Motion calculations](https://cdn.shaughv.com/motion#make-the-technique-repeatable)
with the new subject’s measurements.

**Build the response.** Keep the visual state tied to the current input.
For scroll, derive positions from one reversible progress value. For a figure,
anchor the shoulders, connect elbows to wrists and keep fingertips aligned with
the prop. Limit reach and return to a natural pose if a target moves behind
the figure. Synchronize the response, such as a key sinking under a finger.
Let keyboard focus and taps expose the same content as hover.

**Extract, rig and puppeteer.** Follow the [worked examples](https://cdn.shaughv.com/motion-and-interaction#extraction-rigging-and-puppeteering)
for the relevant material. Keep the reference artwork and editable masks
together so another artist can adjust the movement.

1. Start from a complete still. The desk scene uses Nano Banana SVG traces
   around the key tops and digits. Cut the shaded artwork with the paths.
   Pack the pieces into an image atlas, recording each source rectangle,
   scale and original placement. Measure fingertip, knuckle, wrist and key
   positions in the same scene coordinates. Reassemble the resting pose over
   the still to catch drift before animating.
2. Hide each moving piece in turn and fill the area it reveals. Align each
   repair layer with the original crop. For the printmaker this exposed the
   shirt, far arm, cutting board and walnut grip. Keep a patch behind the
   elbow and a sleeve edge above the upper arm to cover rotating joins.
3. Drive a movement from its contact. Lower the fingertip and keycap together
   and enter the character at the instant of contact. For a cutter, move
   the handle around a fixed bearing, constrain the hand to its grip and
   separate the sheet only when the blade covers both margins. Transfer the
   hand to the paper corner, keep the grip clean while exposed and track the
   same print until it rests on the stack.
4. For a small gesture, use the portfolio hand as a simpler example. Three
   copies of a single PNG engraving share the original alignment. Overlapping
   CSS clips isolate the wrist, finger and fingertip. Set their transform
   origins at the joints, nest the tip under the finger and check that the
   tap still lands on the intended letter after the mobile layout rotates.

**Choose tools when they help.** Both skills below are optional. Get the
current download, digest, setup and scope instructions from the [catalog](https://cdn.shaughv.com/recommended-skills/catalog.json).
Use `download_url` for the bundle matching each ID, `nano-banana` or
`nano-banana-parallax`. The [download table](https://cdn.shaughv.com/recommended-skills)
links the instructions separately.
Check existing installations. Confirm the chosen agent, scope and exact
changes before installing or updating. Obtain approval for separate setup
and paid generation. Keep credentials, generation calls and raw intermediates
out of the deployed site.

- [Nano Banana](https://cdn.shaughv.com/recommended-skills/nano-banana/SKILL.md)
  can prepare original backgrounds, transparent objects, masks and depth maps.
  Keep an untouched source. Inspect cut edges against light and dark fields,
  then restack at the intended scale. Keep live type, product UI and official
  brand artwork separate from generated scenery.
- [Nano Banana Parallax](https://cdn.shaughv.com/recommended-skills/nano-banana-parallax/SKILL.md)
  can help stage a background, subject and foreground with different travel.
  Match perspective and light. Leave room behind the last line of copy and
  beyond the moving edges. Recompose for portrait, keep the normal scroll
  path usable and remove pointer drift for touch and reduced motion. A fixed
  scene count, 4K delivery and hidden navigation are creative choices.

**Verify the result.** Load an appropriately sized first frame, defer later
layers, pause work outside the viewport and release resources on teardown.
Check cold start, frame pacing and input delay on a phone. Record short clips
at desktop, short laptop and portrait widths. Watch forward and backward,
then step through contact, maximum reach, interrupted movement and both sides
of each layer swap. Check contrast behind moving text, exposed edges, focus,
touch and keyboard operation. With reduced motion or unavailable scripts,
verify that the content, final state and next action still make sense.

#### Timing examples from the vintage kit

These timings describe the bundled example. Apply the live component guides
to shared controls, the mark and the loader.

| Pattern | Tokens | Used for |
|---|---|---|
| Stagger reveal | `--ease-brutalist` (`cubic-bezier(0.16, 1, 0.3, 1)`), `staggerChildren: 0.1`, `duration: 0.8s` | Hero container, WorksHero, Projects rows |
| `whileInView` fade-slide | `y: 50→0`, `duration: 0.6s`, `viewport: { once: true }` | Project rows, skill columns, work tiles |
| Per-character glitch | Phase-lock intro: ghost → flicker → lock; affinity-biased random glyph swaps | Hero name only |
| Text scramble on hover | Anime.js `useTextScramble`, 520ms `outQuad`, glyph pool `A–Z0–9/.-` | Project titles, work-tile domain headings, hero eyebrow |
| Count-up | Anime.js, 1.2–1.4s `outExpo`, zero-padded | /works counter (`000 → 027`) |
| Smooth scroll | Lenis, `duration: 1.1`, with anchor-snap on desktop (proximity, 40% threshold) | Global |
| Marquee ticker | `translateX(0 → -50%)`, 50s linear infinite (25s on mobile) | /works domain ticker |
| Layout spring | Framer `layoutId` with `type: spring, stiffness: 400, damping: 40` | Filter-chip active-bg slide |

**Easing in this kit**
- Use `--ease-brutalist` for hero / headline reveals.
- Use `--ease-out-cubic` for everything else (button hovers, transitions).
- No bounces. No springs on hover transitions. Springs only on layout-id morphs.

### Hover states

| Element | Default | Hover |
|---|---|---|
| Nav links | `--fg` (olive) | `--accent` (sage) |
| Primary CTA | sage bg + cream text | olive bg + cream text |
| Secondary CTA | olive bordered, transparent | sage border + sage text |
| Ghost CTA | sage text | bamboo text |
| Project row | transparent + grayscale image | olive bg + cream text + image full color + `scale-105` |
| Work tile | olive border, transparent | olive bg + cream text + image reveals at 25% |
| Tech pill (in row) | `current-color` border | sage bg + sage border + cream text |
| Icon button | bordered circle, current-color | sage fill + cream icon |
| Filter chip (inactive) | olive border, transparent | olive bg + cream text |
| Filter chip (active) | sage bg + cream text (animated `layoutId`) | — |

**Press states:** subtle scale (`active:scale-95`). No color shift on press.

### Transparency & blur

- `backdrop-blur-md` on the sticky `/works` filter bar over `bg-background/85`.
- `backdrop-blur-xl` on the Contact form glass.
- Otherwise, **no `backdrop-filter` usage.** Body text and cards stay opaque.

### Imagery treatment

- All project imagery is `webp`, full-bleed inside a bordered frame, **default `filter: grayscale(1)`**.
- On row/tile hover, transitions to `grayscale(0)` with `scale(1.05)` over 700ms.
- Imagery on work tiles is **always `aria-hidden`** — decorative, never content.
- Mood: warm-bias, photographic, never illustrated except for the **figurine** illustrations in `assets/figurines/` — a vintage-only set of character renders of "Shaughv at a desk". **Use of figurines is optional.** See the Iconography section for the placement rules.

### Layout fixed elements

- **Navbar:** `fixed top-0 z-50`, transparent, uses `mix-blend-difference` against the cream background. White text.
- **Pointer:** use the [shared cursor](https://cdn.shaughv.com/cursor). The hosted component handles outlines, caret transitions, pointer hiding and native fallbacks. Set its color to suit the site.
- **DotMatrix:** `fixed inset-0 z-[-1]`, pointer-events-none.
- Everything else scrolls.

---

## ICONOGRAPHY

The brand uses **two icon resources**:

1. **`lucide-react`** — the line-icon system used throughout `emmettshaughnessy.com`. Stroke-based, 24px default, 2px stroke, rounded line-caps. Examples used in production:
   - `ArrowUpRight` — every external link
   - `ArrowLeft` / `ArrowRight` — primary navigation
   - `Menu` / `X` — mobile nav toggle
   - `Search` — /works search input
   - `ChevronDown` — deprecated-works drawer accordion

   In throwaway HTML artifacts, load Lucide from CDN:
   ```html
   <script src="https://unpkg.com/lucide@latest"></script>
   <i data-lucide="arrow-up-right"></i>
   <script>lucide.createIcons();</script>
   ```

2. **The SHAUGHV brand mark** — a custom SVG wordmark with hidden glasses-and-mustache motif. Use the canonical animation where it fits; the paired footer deliberately uses a static wordmark, and reduced-motion users receive a static mark. Full spec in [`BRANDMARK.md`](./BRANDMARK.md).

   | File | Use |
   |---|---|
   | `assets/animated-brand-mark.js` | **Vanilla JS drop-in — the default**. One `<script>` tag + a `<shaughv-mark>` element (or `[data-shaughv-mark]`). No dependencies. Honors `prefers-reduced-motion`. |
   | `assets/AnimatedBrandMark.jsx` | React + Framer Motion port. Drop into any codebase already using `framer-motion`. |
   | `assets/SHAUGHV-Official.svg` | **Static fallback** wordmark on a square canvas. An external image does not inherit the parent's text color; use a mask or the documented contrast filter when needed. |
   | `assets/SHAUGHV-Green.png` | Sage-coloured lockup PNG — only when the consumer can't render SVG at all. |
   | `assets/SHAUGHV-Orange.png` | Brand-orange lockup PNG — only when the consumer can't render SVG at all. |
   | `assets/SHAUGHV-Favicon-Light.svg` / `-Dark.svg` / `-*-Alt.svg` | 1:1 **icon mark** (mustache + glasses only, no letters) — use at favicon / ≤ 48 px scale, where the wordmark is illegible. |

   **Default placement:** a primary header or feature surface, inheriting its foreground color. For animation, provide at least 64px on both axes; smaller placements use a static mark. The supplied loop is: wordmark holds 10 s → undraws → 3 s pause → mustache + glasses icon draws → holds 10 s → undraws → 3 s pause → wordmark redraws. See `BRANDMARK.md` for timing and static footer guidance.

   **When the target framework cannot run the JS drop-in** (slide exports, PDF, image consumers, frameworks where you cannot mount a real DOM node), fall back to embedding `assets/SHAUGHV-Official.svg` directly — it is the source-of-truth static wordmark and works anywhere SVG works.

**Rules:**
- Prefer Lucide for new control icons in this kit. Preserve existing CDN controls and icons.
- **Never use emoji as iconography** (or anywhere — see Content Fundamentals).
- **Never use Unicode characters as icons** with one exception: `◆` (`\u25C6`) as a marquee separator in the orange brand color.
- The JS-rendered mark uses `currentColor`. Standalone SVG images and supplied PNG/favicon variants have their own color behavior; preserve the artwork and use the integration described in `BRANDMARK.md`.

## FOOTER IDENTITY

On every CDN site, place the SHAUGHV wordmark and Shaughnessy family crest
together inside the footer and include **© [viewer’s current year] SHAUGHV and ES Development LLC**.
Individual marks elsewhere on the page are optional. The footer can use linked
CSS, copied CSS, Marks only, or a custom layout. Scale the two marks together,
preserve each aspect ratio and adapt the surrounding layout to the site.
Read `usage.site_defaults.footer.artwork` and `usage.site_defaults.footer.copyright`
in the live catalog. Fill the year on each page load with the CDN year helper
or a client-side local date.

The complete recipe is in [`references/footer.md`](references/footer.md), with
three layouts in [`examples/footer.html`](examples/footer.html). The bundled
`assets/crests/Shaughnessy-Crest-Footer.svg` is the strengthened small-size
derivative; the original color and mono crests remain separate. The footer uses a tight-framed static wordmark and a crest mask. Both work without JavaScript. Choose linked CSS or a fixed snapshot in the [footer guide](https://cdn.shaughv.com/footer-lockup#install). Offline defaults require licensed local copies; historical kits may retain older font names.

---

## LOADER (required, all surfaces)

Any SHAUGHV surface that shows a loading state — full-page boot, route transition, async work, image lazy-load, suspense fallback — uses **the canonical SHAUGHV loader** (a packaged version of loader #47 from the SHAUGHV loaders library: "Portrait ↔ blob morph"). The mustache + glasses brandmark fills its lenses, drains, then dissolves through a soft goo filter into a wandering organic blob that drifts for ~4 s before morphing back into an empty portrait. ~12 s loop.

**This is non-negotiable.** Do not substitute a framework default (`<CircularProgress />`, Tailwind's `animate-spin`, a custom dots indicator, etc) or pick a different loader from the SHAUGHV loaders library. There is one loader.

### How to use it

```html
<!-- color flows in from the host element's CSS `color` property -->
<shaughv-loader style="color: var(--accent); height: 120px;"></shaughv-loader>
<script src="assets/shaughv-loader.js"></script>
```

That's it. The component:
- Is a vanilla custom element — no framework dependency.
- Auto-loads `anime.js` v3.2.2 from jsDelivr on first mount.
- Runs in a shadow root, so the goo filter and clip-paths don't collide if you mount more than one on a page.
- Honors `prefers-reduced-motion: reduce` by rendering the static portrait.

### What you can change

**Only the color.** Set the host element's CSS `color` to any palette token (`var(--accent)`, `var(--fg)`, `var(--sv-brand-orange)`, etc) and the loader inherits it through `currentColor`. Default is sage.

Geometry, timing, the goo filter, the morph choreography, and the wave animation are locked — they are part of the brand expression. If something feels wrong at your size, change the host element's `height`/`width`, not the loader's internals.

### Sizing & placement

- **Full-page / boot:** 120–180 px tall, centered in viewport.
- **Inline / section:** 80–120 px tall, aligned to the surrounding rhythm.
- **Surfaces narrower than 120 px or loads expected to resolve in under ~2 s:** prefer the brand-mark icon variant (`<shaughv-mark icon-only>`) — the full morph reads as theatrical at small sizes.

Pair the loader with the same content discipline as the rest of the brand: a single line of label text below (mono, uppercase, sage), no spinner-plus-percentage compound widgets, no "Loading…" with trailing dots animation.

---

## FIGURINES (optional, vintage edition only)

`assets/figurines/` ships five Gemini-rendered character illustrations of **Shaughv at a desk** — a stylised 3D-figurine of Emmett (mustache, glasses, green polo, brown chinos, Nike Dunks) posed with a beige toy Macintosh on a bamboo desk. They are the closest thing this brand has to a mascot.

### Figurines are OPTIONAL

**Do not add a figurine to every SHAUGHV surface.** They're a vintage-edition flourish, not a foundation:

- ✅ **Use them when** you're building on the **vintage cream palette** AND the layout has a natural slot for a hero illustration (split hero, contact CTA, 404, footer watermark, "look at this" callout next to a feature).
- ❌ **Skip them for** anything on the **brutalist dark surface** (`emmettshaughnessy.com` look); slide decks, dashboards, and dense data UIs; sites where the figurine would feel out of place (technical / professional / b2b contexts); and any surface where you'd otherwise add a placeholder rather than commit to imagery.

**When in doubt, leave them out.** A clean, type-forward cream layout is fully on-brand without a figurine. **Never use placeholders that imply a figurine "should" be there** — if you can't justify the figurine, redesign the section around it.

### The library

All figurines ship in two variants: `assets/figurines/*.webp` (white background, matches paper-stock layouts) and `assets/figurines/transparent/*.webp` (alpha cutout, drops onto any background). **Prefer the transparent variant** unless you specifically want the paper-stock backdrop. (Source PNGs were converted to WebP to keep the design system lightweight — same visuals, ~93% smaller.)

| File | Character | Use for |
|---|---|---|
| `figurine-header.webp` | Working — typing at the Mac, side profile | Hero / landing splits, "currently working on" sections |
| `figurine-look-at-this.webp` | Pointing at the screen, eyes wide, facing camera | Project highlight, "look at this" callouts, feature reveals |
| `figurine-footer.webp` | Standing next to the desk, hands in pockets, content | Footer watermark, closing brand presence, about-card sidekick |
| `figurine-404.webp` | Head in hands, frustrated at the screen | 404 / error pages, empty states, "this didn't work" moments |
| `figurine-mail.webp` | Standing, reading a letter (no desk) | Contact CTA, mailto blocks, newsletter sections |

### Placement rules

- **Always against a cream-family background** — never on the brutalist near-black surface; the figurines were rendered on a cream colorspace and the highlights/shadows fall apart in dark mode.
- **Generous breathing room.** Figurines are illustrative, not decorative — they need a windowed plate (1px olive border + bamboo/sage wash background) or at least 80px of cream airspace around them. Don't tuck them into dense layouts.
- **Sized 320–560px** on the long edge in production. Below 240px the facial detail collapses; above 720px the figure starts to feel like clip-art.
- **Pair with Bauhaus primitives** when on a windowed plate — soft bamboo or sage circles behind the figurine reinforce the vintage stage. Keep the primitives at 18–22% opacity so the figurine reads first.
- **Never tint, recolor, duotone, or filter** the figurines. They are rendered art, not vector marks. Don't apply `grayscale()`, `hue-rotate`, or `mix-blend-mode`. If you need a different palette, you're using the wrong asset.
- **Alt text is required** and should describe the pose (`"Figurine of Shaughv pointing at his vintage Mac."`) — these are character illustrations, not decoration, when used in marketing copy.

### How to use them

```html
<!-- Hero / split layout -->
<img src="assets/figurines/transparent/figurine-header.webp"
     alt="Figurine of Shaughv typing at a vintage Mac on a bamboo desk."
     style="width: 100%; max-width: 460px; height: auto;" />

<!-- Contact section, with a windowed plate -->
<div style="border: 1px solid var(--fg); background: rgba(250,250,248,0.82); padding: 32px;">
  <img src="assets/figurines/transparent/figurine-mail.webp"
       alt="Figurine of Shaughv reading a letter."
       style="width: 320px; height: auto;" />
</div>
```

See `ui_kits/vintage_site/HeroSection.jsx` for the canonical windowed-plate treatment.

---

## Source repos

The two living codebases this system is distilled from:

- **[`RealEmmettS/emmetts_personal_website`](https://github.com/RealEmmettS/emmetts_personal_website)** — the canonical brutalist brand surface. Read `DESIGN_SYSTEM.md` and `README.md` in that repo for the deepest specification — particularly section, motion, and accessibility details that don't fit here.
- **[`RealEmmettS/shaughv_vintage`](https://github.com/RealEmmettS/shaughv_vintage)** — the vintage-edition palette source. Cream + sage + olive + bamboo, Bauhaus primitives, figurine illustrations. Read `tailwind.config.ts` and the `sections/` directory.

If you're working on something that needs more pixel-perfect fidelity than this system captures, **open those repos directly**. This design system is a faithful abstraction, not a clone.

---

## Font substitution notes

The two locally bundled core families — **Makira** (400–900) and **Paper Mono** (100–800) — ship in `fonts/` as `.woff2`. Geist Mono and Geist Serif are the hosted mono and serif defaults; Paper Mono is an alternate; see the font reference for supplied weight ranges and offline export requirements. The shared stylesheet loads current Makira, Geist Mono, and Geist Serif through the CDN; the bundled files are retained for authorized local use. Resolve current downloads from the family metadata when preparing an offline export. In production link the CDN bundle:

```html
<link rel="stylesheet" href="https://cdn.shaughv.com/fonts/fonts.css">
```

Keep the local copies for anything sandboxed — Claude Artifacts' CSP blocks every external host, so a CDN-only page renders in fallback faces.

If a downstream consumer (e.g. PowerPoint export) can't load them:

- **Makira** → **Inter** (similar x-height, similar terminal shapes).
- **Paper Mono** → any true monospace; **IBM Plex Mono** is the closest match and remains available opt-in at `https://cdn.shaughv.com/fonts/ibm-plex-mono/ibm-plex-mono.css`.

### Geist Mono — the default monospace

Use the hosted family at weights 100–900, normal and real italic. The separate variable family supports continuous weights. The skill imports its hosted family stylesheet from the standard bundle; offline exports must include a licensed original explicitly.

### Paper Mono — alternate monospace

Eight normal weights (100–800) and a variable build are available on the CDN. The bundled static WOFF2 files are unchanged originals with their SIL OFL license. ASCII advances are fixed; do not promise identical advances for every extended glyph or claim a supplied italic.

### Gail Rock — compatibility notes


Gail Rock was the previous default. Its files and font-face declarations remain available for existing designs. It is genuinely fixed-pitch (every glyph advances `0.650em`), so tabular metadata and code align. Four differences from Plex are worth designing around:

| | Detail |
|---|---|
| **~8% wider** | `0.650em` per glyph vs Plex's `0.600em`. Mono text runs wider at the same `font-size` — check fixed-width labels, pills, and table columns. |
| **No italic** | Normal style only, so `<em>` in a mono context gets a synthesized oblique. Prefer color or tracking for emphasis. |
| **No backtick** | U+0060 is absent; the `ui-monospace` fallback in `--font-mono` picks it up automatically. |
| **No `→`** | U+2192 is absent (Plex had it). Use an em-dash or the `◆` separator, which no SHAUGHV face carries anyway. |
