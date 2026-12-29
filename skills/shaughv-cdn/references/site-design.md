## Design for the project

Inspect the real content, entry points, adjacent screens, framework, theme,
navigation and smallest supported viewport. For a new project, browse the
[showcase](https://cdn.shaughv.com/showcase) and [recipes](https://cdn.shaughv.com/recipes).
For a focused change, inspect the affected surface and the guides it depends on.
Choose a medium that fits the brief. Decide what each page needs from the
visitor’s goal and the material available. For example, a fair visitor comparing
overlapping workshops needs dates and locations in view. A printer explaining
a process might lead with a close view of the first impression instead.
Keep those choices independent of the shared identity. Ask only if the intended output is unclear.

- **Hierarchy.** Identify what someone came to see, the next action and the
  evidence it succeeded. A portfolio can lead with a single work at a generous
  scale. A settings page can lead with the current value, its alternatives and
  save feedback. Lay out real headings, data, long labels and error states.
- **Layout.** Pick the composition and palette independently. Try an asymmetric
  grid or an illustrated plate where it suits the subject. Align headings,
  options and results to the same gutter. Share baselines within a row and use
  the project’s spacing scale. Recompose navigation, wrap rows and stack
  columns before shrinking type or targets. Check intermediate widths and zoom.
- **Controls.** Show a short comparison as labelled swatches or radios with
  visible focus and selection. Use a labelled select for a long familiar list.
  Keep instructions, differences and next steps visible. Put optional detail
  under a specific disclosure label. Keep search, back and save behavior native
  to the platform. Preserve edits and focus through errors, retries and rerenders.
- **Voice.** Write Emmett’s work in the first person singular. Use concrete,
  short sentences and restrained humor. Address the reader directly for actions.
  Do not advertise Emmett for freelance or full-time work. Avoid unconfirmed response times. Match existing labels, use
  sentence case for prose and apply visual uppercase in CSS. Preserve the
  current icon family. Lucide is a useful starting point for new line icons.
- **Imagery.** Show the actual project, preserve screen proportions and choose
  a crop for each format. Describe meaningful artwork and hide decorative
  duplicates from assistive technology. The vintage figurines suit a warm,
  light setting with space around them. Use a transparent variant where
  appropriate and preserve the original shading. For slides, social graphics
  and fixed exports, check the final size, contrast and rights to each asset.

### Choose type and color in context

Try a real title, paragraph, control and data label in the [specimens](https://cdn.shaughv.com/fonts).
The current defaults are Makira for sans, Geist Mono for mono and Geist Serif
for serif. Makira and Geist Mono can each carry display, UI and body copy.
[Makira headings with Geist Sans body](https://cdn.shaughv.com/fonts#makira-headings-and-geist-sans-body)
use the separate `Geist` stylesheet. Geist Mono is optional for actions across
pairings. Verify actual rendered faces, glyphs, weights and italics. For
offline apps or exports use authorized copies with their notices.

Use the project’s tokens or follow `usage.documentation.palettes` and
`palette_catalog`. Resolve the chosen roles in `colors` and attribution in
`sources`. Scope copied CSS to the intended surface. Keep text and background,
action and label, and selection pairs together. Check links, muted text,
focus, hover and selection on the final backgrounds in every theme. A motion
color alone enables no effect.

Apply the [light color standard](https://cdn.shaughv.com/quickstart#design-white)
to every product using the CDN. Never author pure white in any notation,
including translucent overlays, icons, light text on dark backgrounds or
loading states. Keep the brightest neutral at or below `#FCFAF6` with a hint
of beige. Use Ivory (`--shaughv-white`, `#FAF8F3`) for the default canvas
and `--shaughv-light-surface` (`#FCFAF6`) for raised surfaces. For Soft Beige,
pair `--shaughv-beige` (`#F1EBE1`) with `--shaughv-beige-surface` (`#F7F3EB`).
Map the same values to native theme tokens. Carry warmth through dialogs,
fields and menus. Use charcoal or olive text and deepen the ink if needed.
Check at least 4.5:1 for ordinary text and 3:1 for large text, focus indicators
and essential control boundaries. Preserve user-selected system colors.

### Choose the right mark

Use [Brand assets](https://cdn.shaughv.com/brand) and `tree.brand` for the
official wordmark, signature, PNGs and favicon variants. Use the dark icon on
a light scheme and the light icon on a dark scheme. Use the static SVG on a
fixed export or where scripts cannot run. An external image keeps its own
colors. Use a documented mask to inherit color. Never redraw or typeset the logo.

For the [animated brand mark](https://cdn.shaughv.com/motion#animated-mark),
use `usage.site_defaults.animated_mark.html`. Load the shared stylesheet
and script once. Place `<shaughv-mark aria-label="SHAUGHV"></shaughv-mark>`
and set `color`, `--shaughv-mark-color` or `--shaughv-mark-size` on the host.
Both states inherit `currentColor`. The default is 96 px. Allow at least 64 px
on **both** axes for motion. Use `data-static` for a quiet wordmark and
`data-icon-only` for the small portrait. Respect reduced motion. Keep an
accessible name on a linked logo even when its visual layer disappears.

For a port, use the current renderer and [animation specification](../BRANDMARK.md).
Start with a filled wordmark. Hold 10 s, erase its two decorations and then
seven letters, pause 3 s and draw the mustache and glasses. Hold 10 s, erase
the portrait, pause 3 s and draw the letters followed by the decorations.
Preserve the exact transforms, stagger, fill crossfade and reverse erase.
The portrait excludes the favicon background. Keep the component distinct
from the [loading indicator](https://cdn.shaughv.com/motion#portrait-loader).
Use `<shaughv-loader>` when a loading state is needed. Its script can load
Anime.js from jsDelivr. Change its host size and color, preserve the morph
and provide usable status text if scripts are blocked.

### Build the website baseline

Read `usage.site_defaults` for **every CDN website**. Link the shared CSS
once and put unlayered site overrides in the host stylesheet. Render the
footer and native forms in the initial HTML. In any framework use a shared
layout for scripts, choose declarative or client mounting per instance and
destroy owned instances on teardown. Check a return visit for duplicate mounts.

- Use `usage.components.cursor.integration` with the chosen color. Let the
  shared cursor handle native fallback, hiding, outlines and editing carets.
  Use `usage.components.dropdown.integration` for eligible single selects.
  Preserve native exceptions, validation and reset. Refresh after direct value
  changes and CSS-only theme changes. The ambient background is optional.
- Pair the static SHAUGHV wordmark and strengthened **footer crest** in every
  CDN site’s footer. Individual marks can also appear elsewhere. Choose
  [Link CSS or Copy CSS](https://cdn.shaughv.com/footer-lockup#install) for a
  left or centered footer. Use the isolated `shaughv-footer-copy` class for
  a fixed snapshot. For **Marks only**, use `usage.site_defaults.footer.artwork`
  for a mask, paired SVG or both files. Scale together from the reference
  95 × 64 wordmark, 7 px downward offset, 24 px gap and 80 × 100 crest.
- Keep **© {current year} SHAUGHV and ES Development LLC** as real text.
  Read `usage.site_defaults.footer.copyright`. Load the year helper once
  with `<shaughv-year></shaughv-year>` or set `new Date().getFullYear()` on
  client mount in the viewer’s timezone. For script-free pages render the
  year per request. Check both marks without JavaScript and the year across
  New Year in two timezones. Let navigation wrap at small widths.
- For full-screen content put the footer after main in normal flow. Give main
  `width: 100%`, `min-height: 100vh` then `min-height: 100svh` and room to grow.
  Check zoom, touch, both themes, keyboard and failures of optional assets.
