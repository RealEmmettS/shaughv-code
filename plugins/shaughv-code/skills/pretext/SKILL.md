---
name: pretext
description: Integrate or debug @chenglou/pretext for DOM-free text measurement, wrapping, multi-column layout, obstacle-aware text flow or React sizing.
---

# Measure text with Pretext

Check the installed version and exports of `@chenglou/pretext`. Match the
rendered font, line height, whitespace and wrapping behavior. Wait for
the face to load before measuring. Prepare once per text and font combination.
Reuse the result across widths and invalidate it when relevant inputs change.

For height, use `prepare(text, font)` then `layout(prepared, width, lineHeight)`.
For actual line strings, use `prepareWithSegments` and `layoutWithLines`.
Compare against rendered text near a wrap boundary. Check the scripts and
emoji the page uses. For rich inline markup or CSS beyond the library's
supported layout, measure the actual element.

See the [API](references/api-reference.md), [setup](references/setup-guide.md),
[React patterns](references/react-patterns.md), [demos](references/demos-guide.md)
or [debugging](references/gotchas-and-debugging.md) as needed.
