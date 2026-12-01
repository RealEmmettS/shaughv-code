# Fonts for SHAUGHV design

Makira and Geist Mono are the standard sans and mono voices. Both are versatile enough for
titles, display text, interfaces, body copy, buttons, and labels. Geist Mono
also provides a grid for code and data. Geist Serif is the default whenever
serif typography is used; Michelangelus is the serif alternate. Geist is the
alternate sans and Paper Mono an alternate mono. Choose their roles for the design;
do not restrict Makira to headings or Geist Mono to tiny metadata.

When updating an existing site, keep its deliberate type choices unless the
task calls for a change. Installing the paired footer alone does not require
replacing the site's typography.

One approved combination uses Makira titles and headings with Geist Sans body text. Load Geist Sans separately and use its CSS family name `"Geist"`. Across pairings, choose Geist Mono for buttons and other interactive elements when it suits the design system. The [live font guide](https://cdn.shaughv.com/fonts#makira-headings-and-geist-sans-body) includes the stylesheets and an example.

## Current family choices

Use `shaughv-cdn` to fetch `/agents` and `/tree.json` before online integration.
`fonts.all.defaults` is the current default contract; resolve actual stylesheet
URLs, available formats, family names, and feature metadata from the catalog.
For a direct download or preload, resolve the selected family's `details.faces`
through the asset tree and preserve the exact filename, including any digest
suffix. Inspect versions, weights, and axes per face and format. Do not derive
filenames from style names or treat bundled font copies as the current release.

| Family | Status | CSS family and range | Bundled in this skill |
| --- | --- | --- | --- |
| Makira | Standard sans | `Makira`, static 300–900 on CDN; `Makira VF`, variable 400–900 on CDN | Six retained static WOFF2 faces, 400–900; current website defaults load from the CDN |
| Paper Mono | Alternate mono / compatibility import | `Paper Mono`, static 100–800; `Paper Mono Variable`, continuous 100–800 | Eight static WOFF2 faces, variable WOFF2, OFL and copyright notices |
| Gail Rock | Compatibility | `Gail Rock`, static 100–700; `Gail Rock VF` on CDN | Seven static WOFF2 faces |
| Geist Serif | Default serif | `Geist Serif`, Square, Triangle, Heart, and `Geist Serif Variable`; 400 normal, ELSH shape axis 0–100 | Hosted through the CDN; no binaries bundled |
| Geist | Alternate sans | `Geist`, `Geist Variable`; 100–900 normal and italic | Hosted through the CDN; no binaries bundled |
| Geist Mono | Default mono | `Geist Mono`, `Geist Mono Variable`; 100–900 normal and italic | Hosted through the CDN; no binaries bundled |
| Michelangelus | Alternate serif | `Michelangelus`, 400/700, normal and real italic | Load separately through the CDN; not bundled |
| IBM Plex Mono | Opt-in mono | Use the live entry's declared normal/italic faces and weights | Load separately through the CDN; not bundled |
| Unbounded | Opt-in display | `Unbounded`, `Unbounded Blond`, and `Unbounded Variable`; verify ranges in the live entry | Load separately through the CDN; not bundled |

The combined CDN stylesheet loads Makira, Geist Mono, and Geist Serif, retaining
Paper Mono and Gail Rock for compatibility. Geist, Michelangelus, IBM Plex Mono,
and Unbounded are separate opt-in families. Merely importing
a face does not make it the preferred default, and browsers fetch faces when
they are used.

## Hosted loading for websites

Read `fonts.all.html` or `fonts.all.css_url` from the live catalog and use its
returned stylesheet. For only one family, use that family's entry instead.
Keep the returned URLs; do not guess asset names or rebuild `@font-face`
declarations. A typical integration then assigns the loaded families:

```css
:root {
  --font-sans: "Makira", system-ui, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, monospace;
  --font-serif: "Geist Serif", Georgia, serif;
}
.editorial-title { font-family: var(--font-mono); }
.body-copy { font-family: var(--font-sans); }
.serif { font-family: var(--font-serif); font-weight: 400; font-synthesis: none; }
.continuous-weight {
  font-family: "Geist Mono Variable", ui-monospace, monospace;
  font-weight: 450;
}
```

Either family can be swapped into either text role. Preserve `crossorigin`
on font preloads and preload only files the first view actually uses.
For Makira, normal weight 400 selects Regular. Select static weight 300 for
Light; the separate variable family covers 400–900. No Makira italics are supplied.

## Local loading

`colors_and_type.css` imports the hosted standard bundle for the current Makira,
Geist Mono, and Geist Serif defaults. It declares retained alternate/compatibility
fonts using relative `fonts/` URLs.
For a standalone SHAUGHV prototype, keep that stylesheet beside the `fonts/`
directory and link it from the document. Offline use of the hosted defaults
requires authorized local copies with their license notices. The footer examples do this.

The stylesheet also supplies the vintage palette, page-wide styles, and type
presets. For an existing site, link the selected hosted stylesheet and map its
own tokens. For an authorized offline export, declare verified local faces
explicitly. Avoid overriding its theme just
to load fonts. Copy files only where their license and the project allow it;
keep the notice files with Paper Mono.

The default token values are Makira for sans/headings, Geist Mono for mono,
and Geist Serif for serif. All three defaults use the canonical CDN stylesheet;
standalone offline exports must embed a licensed original explicitly.
These are presets, not a restriction on either family. The variable face is
opted into with its distinct family name; it does not silently replace the
static Paper Mono faces.

## Italics, features, and readable text

- Bundled Makira, Paper Mono, and Gail Rock faces are normal style. Do not
  claim they include real italics. Use `font-synthesis: none` when synthetic
  styles would be misleading, or deliberately choose an italic-capable family.
- Geist Serif supplies weight 400 normal only. Its four static shapes and
  variable ELSH 0–100 axis change element shapes, not weight. Do not claim a
  weight axis or real italic/bold support. Use Michelangelus deliberately when
  serif bold or italics are required.
- Geist and Geist Mono provide static and variable 100–900 normal and real
  italic faces. Geist is the sans alternate; Geist Mono is the default mono. Both also have standalone stylesheets.
- Michelangelus supplies Regular, Italic, Bold, and Bold Italic as original
  TTF files. It is suitable for body text as well as headings. Start with
  normal tracking for paragraphs; remove inherited tight uppercase sans
  heading rules. Inspect its real italics and heading spacing in context.
- Paper Mono's printable ASCII has fixed advances; combining marks and some
  extended glyphs differ. Check the actual content when exact columns matter.
- Keep `font-feature-settings: normal` as the base. Use a family's current
  `details` metadata before applying `zero`, stylistic sets, or ligatures.
  Features belong to the selected font; a tag can mean something different
  in another family. Apply them to the smallest relevant selector.
- When available, start with `details.recommended_presets`: preserve
  `keeps_default`, use only the listed `enables`, and honor `avoids`. Read each
  feature's documented `changes` and CSS rather than inferring its effect from
  a visual nickname. Respect `exclusive_with` and `combining.note`, and use
  `default_style.css` to keep base glyphs in code or data under an inherited
  display alternate. Missing metadata does not establish feature support.
- Verify actual loaded fonts and weights in the browser. A plausible fallback
  or a successful CSS response is not proof that the intended face rendered.

## Rights and source integrity

Paper Mono and the Geist families use SIL OFL 1.1 with their copyright notices. Preserve
them when copying its static or variable files. SHAUGHV’s Makira license covers web hosting and bundling the font in its apps,
including mobile apps for offline use. Preserve its embedded notices. Third parties
need their own permission to redistribute the font files.
Gail Rock and the optional families retain their own ownership and license
metadata. Do not invent an open license or add new font binaries to public
repositories just because the CDN serves them. Prefer hosted stylesheets.

The bundled static font bytes were checked against the canonical CDN source
on 10 October 2026. Read the live catalog for later changes. Do not rewrite,
subset, or convert original font files as part of a routine branding install.
