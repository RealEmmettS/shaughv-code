---
name: shaughv-cdn
description: Design and build SHAUGHV websites, apps, screens, campaigns and visual assets. Use this single skill for SHAUGHV design and CDN usage, including requests for shaughv-design or shaughv-animated-brandmark. Plan layout, navigation, responsive UI, brand voice, fonts, colors, logos, SVG draw and undraw animation, animated brand mark, portrait loader, paired footer and crest, cursor, dropdowns and ambient backgrounds. Adapt bespoke interactions, hover, scroll, parallax, illustration extraction, rigging and puppeteering from Shaughv.com, EmmettShaughnessy.com and Qork.me. Use for cdn.shaughv.com, cdn.emmetts.dev, Blume guides, live examples, assets, licenses, installation and troubleshooting. Consult the current main CDN for all defaults.
---

# SHAUGHV design and CDN usage

Use `shaughv-cdn` for design decisions and implementation from the first sketch
through review. The live **cdn.shaughv.com** guide, catalog and hosted components
take precedence over older instructions, kit examples and local copies. Keep the
project’s own choices wherever the live requirements leave room. For an existing
site, adding a footer alone should leave its typography, content and navigation intact.

## When the user brings just a website brief

Treat “make a website for …” with this skill as a request to **design,
implement and verify the site**. Assume no earlier conversation or brand
files. Use the user’s purpose, audience, content and specifications. Apply
the live CDN baseline without waiting for a separate request for the
identity, footer, interaction design, accessibility or mobile layout. If a
material decision cannot be inferred, ask about it. Make reversible design
choices yourself and state consequential assumptions when delivering the work.

Read the live sources below. Inspect the project and use its stack. In an
empty project choose a suitable lightweight setup and build a runnable site.
Decide what a visitor should understand or accomplish first. Choose type,
color, imagery, composition and behavior together. Deliver the actual pages,
working actions and meaningful content. Use clearly identified sample data
when necessary. Never invent claims, contacts, release status or testimonials.

**Actively look for bespoke interactions.** Consider how this particular
subject could respond to exploration, selection, progress, mistakes and
success, from the first view through the last action. Give small states as
much care as the main scene. A clockwork model might let a visitor turn a
wheel and see its gears mesh. A quiet timetable could just shift an underline
and preview the relevant stop on focus. Pick the scale and rhythm that suit
the task, including stillness. No mandatory hero, mascot, sequence or count.
A shared animated mark alone says little about the subject.

Build through the final state. Check the primary task end to end on phone and
desktop, including keyboard and touch, loading, empty and error states when
relevant, and reduced motion. Inspect rendered frames for clipped text,
obscured controls and broken contact. Test actual links and scripts, correct
issues, then return the working result with a concise account of what ran
and anything unverified. Never claim a visual check based on code alone.

## Start with the live site

1. Fetch the [operating guide](https://cdn.shaughv.com/agents) and [asset catalog](https://cdn.shaughv.com/tree.json) at the start of each SHAUGHV design or CDN task. The guide gives the current rules. The catalog supplies the canonical URLs, font roles, metadata and integration snippets.
2. Open the [live page index](https://cdn.shaughv.com/api/docs/pages.json), also linked as `usage.documentation.pages`. Match the question to a title or description. Read the entry’s `markdownUrl` or `json` and use its `url` for the reader. Open the rendered page when a question depends on a visual example or an interactive control.
3. For a site-wide question, search the [full documentation](https://cdn.shaughv.com/llms-full.txt) and follow the relevant page links. Include newly indexed pages, even if this installed copy predates them. When a shortcut below moves, use the index to find its current destination.
4. For an implementation or a file request, resolve the selected resource from the live catalog. Preserve its canonical hostname, path, query and fragment, including when discovery starts on the alias. If live sources are unavailable or disagree, say what you could verify and which detail remains uncertain.

## Answer a user’s question

Answer the question directly in the user’s terms. Explain which choice fits their goal and what to do next. When useful, include one working example from the current guide, then link the specific human-readable page or section you checked. For questions about a default, an optional choice or a license, identify which applies to the user’s project. A request for an explanation calls for an answer; make project changes when the user asks for implementation.

For example, if someone asks which fonts to pair, read the Fonts guide and current approved pairings, name the roles, and show the stylesheet needed for the chosen body face. If they ask why an icon or font is missing, compare the requested URL, response type and rendered result with its catalog entry and live example.

## Introduce and set up the skill

On the first CDN lookup in a conversation, follow `usage.agent_onboarding` in the live catalog. Answer the user’s question and briefly explain that this skill can look up current CDN guidance for them. Check whether the skill is already available to the active agent, including through a plugin. If available, use it. Otherwise, link the install card and packaged download and offer to install it yourself for the active agent in the current project. Name the agent and scope in the offer. Respect a decline for the rest of the conversation.

A yes to that offer, or an explicit install request with a clear destination, authorizes setup. Ask for missing agent or scope information only when needed. Run the matching documented command in the selected project, or use user-global scope when requested. For manual setup extract the complete `shaughv-cdn` folder from the [main download](https://cdn.shaughv.com/skills/shaughv-cdn/shaughv-cdn.skill) as shown on the install card. Preserve unrelated skills and any local edits. Compare the installed entrypoint with the public Markdown, check the included references and examples against the package, then read the entrypoint and fetch the live guide and catalog. Tell the user when it is ready, with a sample question. If the agent needs a new session for automatic discovery, say so and use the instructions directly in the current conversation.

## Find the relevant documentation

The [CDN homepage](https://cdn.shaughv.com/) introduces the site and its delivery model. Use the following pages for specific questions.

| Area | Live resources and what to retrieve |
| --- | --- |
| Getting started | The [quickstart](https://cdn.shaughv.com/quickstart) has the baseline head and body markup. [Recipes](https://cdn.shaughv.com/recipes) include marketing pages, app shells, loading states and illustrations. See the [install card](https://cdn.shaughv.com/quickstart#install-the-cdn-skill) for commands, downloads and updates. |
| Brand and artwork | [Brand assets](https://cdn.shaughv.com/brand) and the [showcase](https://cdn.shaughv.com/showcase) identify wordmarks, light/dark favicons, the signature, figurines, opaque/transparent variants and crests. Inspect the selected file and any provenance metadata under `tree.brand`. Keep original and adapted assets distinct. |
| Typography | Start with [Fonts](https://cdn.shaughv.com/fonts) and `fonts.all.defaults`. Specimens cover [Makira](https://cdn.shaughv.com/fonts/makira), [Geist Mono](https://cdn.shaughv.com/fonts/geist-mono), [Geist Serif](https://cdn.shaughv.com/fonts/geist-serif), [Geist Sans](https://cdn.shaughv.com/fonts/geist), [Paper Mono](https://cdn.shaughv.com/fonts/paper-mono), [Gail Rock](https://cdn.shaughv.com/fonts/gail-rock), [Michelangelus](https://cdn.shaughv.com/fonts/michelangelus) and [opt-in families](https://cdn.shaughv.com/fonts/opt-in). Look up the live family entry for stylesheets, faces, features, presets and licensing. |
| Color | [Palette explorer](https://cdn.shaughv.com/palettes) and [palette data](https://cdn.shaughv.com/brand/shaughv/palettes.json), when advertised. Explore starter packs, named colors, semantic roles, source attributions and scoped CSS. |
| Shared styles and identity | [Site defaults](https://cdn.shaughv.com/brand/shaughv/site-defaults.json) includes the stylesheet snippet, ivory token, component baseline and full-viewport layout. The [footer guide](https://cdn.shaughv.com/footer-lockup) and [crest metadata](https://cdn.shaughv.com/brand/crests/crest-info.json) cover both layouts, linked and fixed CSS, artwork, proportions and overrides. |
| Motion and controls | [Motion](https://cdn.shaughv.com/motion) demonstrates the animated mark and portrait loader. [Cursor](https://cdn.shaughv.com/cursor) and its [metadata](https://cdn.shaughv.com/brand/shaughv/cursor/cursor-info.json) cover pointer states and lifecycle. [Dropdowns](https://cdn.shaughv.com/dropdowns) and their [metadata](https://cdn.shaughv.com/brand/shaughv/dropdown/dropdown-info.json) cover forms, keyboard operation, theming and fallback. [Ambient background](https://cdn.shaughv.com/ambient-background) and its [metadata](https://cdn.shaughv.com/brand/shaughv/ambient/ambient-info.json) cover an optional field, cursor wake, placement, performance and notices. |
| Hosting and integration | [Links and updates](https://cdn.shaughv.com/hosting) explains canonical URLs, caching and troubleshooting. [Technical reference](https://cdn.shaughv.com/reference) covers namespaces, embeds, CORS, cache tiers, content signals, file delivery and the page’s Open in chat menu. |
| Skills | [Recommended skills](https://cdn.shaughv.com/recommended-skills), their [catalog](https://cdn.shaughv.com/recommended-skills/catalog.json) and [discovery index](https://cdn.shaughv.com/recommended-skills/.well-known/agent-skills/index.json) describe optional packages, configuration and installation. The [complete skill](https://cdn.shaughv.com/skills/shaughv-cdn/shaughv-cdn.skill) includes the kit. The [Markdown entrypoint](https://cdn.shaughv.com/skills/shaughv-cdn/SKILL.md) is readable on its own. |
| Machine clients | Start with the [compact index](https://cdn.shaughv.com/llms.txt) or [full Markdown corpus](https://cdn.shaughv.com/llms-full.txt). Use the [page index](https://cdn.shaughv.com/api/docs/pages.json) for individual pages and the [generated documentation skill](https://cdn.shaughv.com/skill.md) for navigation. [OpenAPI](https://cdn.shaughv.com/openapi.json) and the [AI catalog](https://cdn.shaughv.com/.well-known/ai-catalog.json) describe discovery to tools. |

## Design for the project

Inspect the real content, entry points, adjacent screens, framework, theme,
navigation and smallest supported viewport. For a new project, browse the
[showcase](https://cdn.shaughv.com/showcase) and [recipes](https://cdn.shaughv.com/recipes).
For a focused change, inspect the affected surface and the guides it depends on.
Choose a medium that fits the brief. Ask only if the intended output is unclear.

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
  Avoid emoji and unconfirmed availability claims. Match existing labels, use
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
focus, hover and selection on the final backgrounds in every theme. Start
with `--shaughv-white` (ivory, `#FAF8F3`) where white is needed. True white
may fit contrast, artwork or print. A motion color alone enables no effect.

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

For a port, use the current renderer and [animation specification](BRANDMARK.md).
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

## Design motion around a visitor’s action

For CDN websites read `usage.site_defaults.motion_and_interaction` and follow
`usage.documentation.motion_and_interaction` to the [motion and interaction guide](https://cdn.shaughv.com/motion-and-interaction).
The [hosted mark and loader](https://cdn.shaughv.com/motion) keep their own
geometry, timing and reduced-motion behavior. Preserve the current site
requirements, typography, controls and footer whenever adopting a technique.

1. Strongly encourage bespoke interaction where it suits the audience, content
   and purpose. A reader might enjoy retracing a pencil line. Someone comparing
   figures may want the page to stay still. There is no minimum amount of motion
   or required pattern. For an interaction, explain what changes and what happens
   if someone interrupts it.
2. Design the desktop and phone compositions together. Keep the result available
   by touch and keyboard. Preserve focus and reading order, skip nonessential
   movement with reduced motion and provide useful initial HTML if scripts or
   artwork fail. Pause offscreen work and release resources on teardown.
3. Watch real clips in both directions, including a mid-gesture reversal.
   Inspect frames on either side of scene changes and at maximum reach. Check
   legibility, physical contact, responsiveness and frame pacing on mobile.
   Report what you tested and where gaps remain.

For original artwork, [Nano Banana](https://cdn.shaughv.com/recommended-skills/nano-banana/SKILL.md)
can prepare transparent elements, masks and depth maps.
[Nano Banana Parallax](https://cdn.shaughv.com/recommended-skills/nano-banana-parallax/SKILL.md)
helps plan layered scenes, reversible scroll and contrast checks. Both are
optional production tools. Use the [skills catalog](https://cdn.shaughv.com/recommended-skills/catalog.json)
for the matching ID, current download, digest, dependencies and setup notes.
Follow the approval process below. Keep credentials and generation calls out
of the delivered site. Keep official marks, live type and real UI intact.

### Study the puppets and the smaller responses

Look for a detail in the destination material that rewards close attention.
A quiet page can have an underline that follows focus, a small turn of an
illustrated dial or subtle feedback on a saved edit. The restraint can be
as specific to the subject as a fully animated scene.
Use the [rigging notes](https://cdn.shaughv.com/motion#inside-the-two-portfolios)
as examples. Their measurements belong to those drawings.

- In [Opening](https://cdn.shaughv.com/motion-studies#opening), inspect the
  eight strikes. Pin the three-part finger to the cap through 28 ms down,
  22 ms held and 32 ms up. Enter text once. Compare [Studio](https://cdn.shaughv.com/motion-studies#studio)
  with its 112 × 80 desktop on curved glass. Feed the display and cursor the same event.
- In [Contact desk](https://cdn.shaughv.com/motion-studies#contact-desk), aim
  from the shoulder through the index. Follow the target through a reversal.
  Let unreachable targets return the hand to work. Check the other arm and the mail window.
- At the [cutter](https://cdn.shaughv.com/motion-and-interaction#the-printmaker-at-work),
  use Joints and Close-up. Follow both cuffs, the grip, the cut across both
  margins and the pinch on one paper corner. Restore hidden layers before review.
- Isolate each [engraved joint](https://cdn.shaughv.com/motion-and-interaction#the-engraved-hand).
  In [Name](https://cdn.shaughv.com/motion-studies#name), compare a random
  adjustment, a poke with 120 ms of travel and a direct press. Take over from
  the visible pose, keep the letter targets still and let idle motion yield.
- Compare the [shop icons](https://cdn.shaughv.com/motion-studies#principles)
  and [archive prints](https://cdn.shaughv.com/motion-studies#archive-prints).
  Inspect each moving group, its axle, hover exit and keyboard focus. Let
  touch reveal the useful content without waiting for hover.

For detailed timing, grip and interruption examples, see the
[puppeteering notes and 33 study briefs](references/motion.md).
A different subject needs its own response. In a music library, for example,
the selected track can drive a waveform, title and duration. Ignore late
callbacks for a track the listener has already left.

### Choose a working example

Open the [Motion player](https://cdn.shaughv.com/motion#try-the-three-sites).
Read `usage.motion_examples` in [tree.json](https://cdn.shaughv.com/tree.json).
Each key gives a direct `study` link, the source site in `url`, a visitor
`action` and the `recreate`, `adapt` and `verify` instructions. If the
catalog predates this index, use [the full studies](https://cdn.shaughv.com/motion-studies)
and [rigs](https://cdn.shaughv.com/motion-and-interaction#extraction-rigging-and-puppeteering).
For a text-only client, read [the exported steps](https://cdn.shaughv.com/motion-studies.md).
Describe the source accurately and identify any untested behavior.

| Reference | Study keys | Relationship to preserve |
| --- | --- | --- |
| [Shaughv.com](https://shaughv.com/) | `opening`, `studio`, `printmaker`, `contact-desk` | Key travel, screen edit and finger meet on contact. Solve from the grip back to the elbow. Release the sheet only after both edges clear. |
| Print shop interactions | `principles`, `work-prints`, `drafting`, `shop-navigation`, `tasks`, `vintage-tasks` | Bind a drawing to reversible path distance or a single active item. Keep the finished marks and written status usable. |
| [Emmett’s portfolio](https://emmettshaughnessy.com/) | `hand`, `name`, `selected-work`, `toolkit`, `envelope`, `portfolio-navigation` | Nest moving joints inside fixed controls. Measure the type after loading fonts, propagate a press by distance and let input take over the visible pose. |
| Portfolio films and archive | `about-film`, `showreel`, `archive`, `archive-prints`, `projector` | Match poster and crop. Preserve selection across reflow. Pivot each moving SVG group on its actual axle or base. |
| Magic Pantry | `pantry-opening`, `pantry-tour`, `pantry-bag` | Keep real screens intact. Commit the latest decoded image with its caption. Let one selection set drive the illustration and count. |
| [Qork.me](https://qork.me/) | `paper-opening`, `paper-hinges`, `plane-and-wake`, `return-flight` | Hold type still, offset six overlapping sheets by depth and hinge local folds. Drive tail, wake, scale and unwrapped heading from the same path distance. |
| Qork state changes | `sealed-envelope`, `paper-passage`, `link-feedback`, `ink-and-light`, `lost-link` | Match the covered frame across views. Wait for real success. Roll only changed labels. Keep the HTML under masked light and stop the finite pointer trail. |

Use [Qork’s frame studies](https://cdn.shaughv.com/motion-and-interaction#qorkme)
to inspect one depth at a time, scrub either side of the 960 ms seal and check
that only one glider appears during the flyby. These are local simulations.
Use sample data for demonstrations. Do not sign in, create links, or change
accounts to inspect a transition.

Follow [Make the technique repeatable](https://cdn.shaughv.com/motion#make-the-technique-repeatable).
Record the destination, visitor goal, permitted art, coordinate system, fixed
anchor, moving point, state owner, event that changes the result, limits and
interruption rule. Recompute anchors and travel on the new art. Keep the
example timings as references. Show editable source, desktop and phone clips
and frames just before, at and after contact. Include an interrupted pass,
keyboard, touch, reduced motion, missing artwork and what remains untested.

### Recreate a behavior from a motion study

Follow `usage.documentation.motion_studies` to [Motion studies](https://cdn.shaughv.com/motion-studies).
Read [How to use a study](https://cdn.shaughv.com/motion-studies#how-to-use-a-study)
and the individual study’s instructions. Choose the example by what the
visitor controls. Try it with labels on, then turn them off to judge whether
the effect explains itself. If only the written guide is available, identify
which behavior still needs a live check.

1. For a walkthrough, name the study and link to it. Explain the trigger,
   the changing value, the visible response and the rule that keeps the
   pieces together. Distinguish what you observed from how you would build it.
2. To implement it, reproduce the smallest working action with real content.
   Use one state value to drive related outputs. Define its limits and what
   happens on release, reversal, resize and a second input during playback.
3. To invent a variation, keep the relationship and choose a new subject.
   The print shop’s reversible drawing could become a trail guide. As a
   visitor changes distance, reveal the route to that point and update
   the elevation label from the same distance. Use actual route data.
4. Verify the first, middle and last states in both directions. Stop halfway
   and change the input. Confirm that touch and keyboard reach the same
   results, reduced motion shows the selected state immediately and a
   useful static view survives missing assets or scripts.

### Extract and animate a character or prop

Read [Extraction, rigging and puppeteering](https://cdn.shaughv.com/motion-and-interaction#extraction-rigging-and-puppeteering).
For downloads, look up `nano-banana` and `nano-banana-parallax` in the catalog
and offer each entry’s current `download_url` with its digest. The
[picker](https://cdn.shaughv.com/recommended-skills) also lists setup options.

1. Preserve a complete still. At [Shaughv’s desk](https://shaughv.com/),
   Nano Banana SVG traces define the fingers and key tops. Use those outlines
   to cut shaded pixels from the art. Record each piece’s crop, original
   position and joint pins in a common coordinate system.
2. Move the piece aside. Paint what it uncovered on a separate layer aligned
   with the still. The printmaker’s shirt, far arm, board and bare handle
   need this repair so the moving hand leaves no hole or duplicate behind.
3. Pivot solid pieces around their pins, overlap the joins and drive both
   sides of a contact from one event. Depress the key and type on screen
   when the fingertip lands. Separate paper only after the blade crosses it.
   Check the reach, contact, release and return in slow motion.

For a simpler rig, [Emmett’s pointing hand](https://emmettshaughnessy.com/)
uses three overlapping CSS clips of one PNG engraving. The wrist, finger and
tip rotate around separate origins. Use that approach when a small bend
can stay within the overlap.

## Apply the current guidelines

- **Typography.** Read `fonts.all.defaults` for preferred roles and `usage.site_defaults.typography_options` for approved combinations. Resolve each selected family through its own catalog entry and use the documented CSS family name. For a direct download or preload, use the exact file from `details.faces`, including its digest suffix, and preserve `crossorigin` on font preloads. Read the family’s license for the intended use, including SHAUGHV app bundling.
- **Specimens and features.** The [Fonts guide](https://cdn.shaughv.com/fonts) links to interactive previews. Look up `usage.documentation.font_specimens` for each family’s language list and `glyph_inventory`. Language counts use Google Fonts base character sets covered by every current web face. For a particular character, check the requested glyph set and Unicode code point. Use the face metadata for static weights, variable axes, styles, presets and supported feature combinations. Check the actual loaded face when verifying a design.
- **Artwork and components.** Walk the catalog’s `tree` for exact file variants. Read `usage.site_defaults`, `usage.components` and the linked guides for the current site baseline, footer artwork and copyright, optional components, color presets, customization and lifecycle. Keep paired marks proportional and required footer text visible. Preserve native form behavior, keyboard access, reduced motion, touch fallback and framework teardown. Verify the result in the project’s themes and at narrow widths.
- **Delivery.** Use the published URL and cache policy for the resource. Shared styles and scripts follow the hosted version as caches refresh. Use the current catalog URL for versioned scripts and a new filename when publishing changed immutable binaries. Check the response headers and project configuration when a browser shows older content.
- **Optional skills.** Read `usage.recommended_skills` for the current list, source, license, digest, supported installer and setup notes. Before installing or updating, check existing installations and confirm the selected agent, project or user-global scope, exact command and any setup changes with the user. Use the All Skills option only when requested. Follow the live picker’s terminal guidance for chained commands and verify the installed entrypoint and supporting files.
- **Updating this skill.** The [Quickstart install card](https://cdn.shaughv.com/quickstart#install-the-cdn-skill) has installation and update instructions for the standalone skill. Blume’s [documentation skill](https://cdn.shaughv.com/skill.md) helps navigate the site. Routine changes to the CDN are available through the live guide, page index and catalog on the next task.

## Use the included kit

The [complete download](https://cdn.shaughv.com/skills/shaughv-cdn/shaughv-cdn.skill)
and plugin use the same skill folder. Read only the references needed for
the task. If working from the raw Markdown alone, use the live guides above
or the complete package. Preserve local work when updating.

- [Design kit](README.md) covers voice, visual choices, imagery, icons and
  prototype patterns. Explore `preview/`, `ui_kits/personal_site/` and
  `ui_kits/vintage_site/` as examples. `colors_and_type.css` applies page-wide
  vintage styling. Reuse host tokens when adding a single feature.
- [Fonts](references/fonts.md) explains the hosted families, local Paper Mono
  and notices. [Footer](references/footer.md) and [working layouts](examples/footer.html)
  show the pair. [Brand mark](BRANDMARK.md) covers exact geometry and timing.
  `assets/` includes artwork and renderer references for authorized use.
- [Motion](references/motion.md) includes all three sites. The interactive
  players, current font defaults and component updates live on the CDN.
  Identify any local reference used offline and recheck it before shipping.
