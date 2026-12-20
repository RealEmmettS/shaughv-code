# QuiverAI API

Verified against [model documentation](https://docs.quiver.ai/developers/models/arrow-2-5)
and [API conventions](https://docs.quiver.ai/api-reference/introduction) on 20 December 2026.
Base and HD/Premium are the bundle's selection labels. Send the exact ID.

| Tier | Model | Output limit (tokens) | Input / cached input / cache write / output (USD per million tokens) |
| --- | --- | ---: | --- |
| Base, default | `arrow-2.5` | 65,536 | $4 / $0.40 / $5 / $20 |
| HD/Premium | `arrow-2.5-telos` | 125,000 | $6 / $0.60 / $7.50 / $30 |

Both have a 131,072-token context. Omit sampling controls on Telos.
Check [current pricing](https://docs.quiver.ai/developers/pricing) before
quoting costs. API usage draws on the prepaid API balance. The temporary
authorization hold does not predict the final charge. Each tool round can
incur additional usage.

Use `https://api.quiver.ai/v1` with `Authorization: Bearer <key>` and
`Content-Type: application/json`. Read `QUIVERAI_API_KEY` from the server
environment. For access or compatibility questions, use the
[model catalog](https://docs.quiver.ai/api-reference/models/list-models)
at `GET /models` to check supported operations, sampling controls and billing.
The key also needs permission for the selected model and operation.
Restrict selection to the two IDs above, even if the catalog lists others.

## Native operations

POST relative to the base URL. Include `model` in each body. Omit unused fields.

| Task | Endpoint | Additional inputs |
| --- | --- | --- |
| [Generate](https://docs.quiver.ai/api-reference/create-svgs/generate-svg) | `/svgs/generations` | `prompt`, optional `references` array of image objects |
| [Vectorize](https://docs.quiver.ai/api-reference/vectorize-svg/vectorize-svg) | `/svgs/vectorizations` | `image` with `url` or `base64` |
| [Edit](https://docs.quiver.ai/api-reference/edit-svg/edit-svg) | `/svgs/edits` | `prompt` plus either inline `svg` or `svg_source` |
| [Animate](https://docs.quiver.ai/api-reference/animate-svg/animate-svg) | `/svgs/animations` | `svg_source` with `url` or `base64`, optional motion `prompt` |
| [Icon set](https://docs.quiver.ai/api-reference/icons/generate-icons) | `/icons/generations` | 1–9 distinct `subjects` such as `[{"text":"anchor"}]`, shared `style` or saved `sRef` |
| [Icon edit](https://docs.quiver.ai/api-reference/icons/edit-icon) | `/icons/edits` | `svg_source` and requested changes such as `stroke` or `attributes` |

## One generation in server-side JavaScript

```js
async function drawSvg(prompt, tier = "base") {
  const models = new Map([
    ["base", "arrow-2.5"],
    ["arrow-2.5", "arrow-2.5"],
    ["arrow-2.5-telos", "arrow-2.5-telos"],
    ["hd", "arrow-2.5-telos"],
    ["premium", "arrow-2.5-telos"],
    ["hd/premium", "arrow-2.5-telos"],
  ]);
  const model = models.get(tier.trim().toLowerCase());
  if (!model) throw new Error("Expected Base, HD or Premium");
  const key = process.env.QUIVERAI_API_KEY;
  if (!key) throw new Error("Missing QUIVERAI_API_KEY");
  const response = await fetch("https://api.quiver.ai/v1/svgs/generations", {
    method: "POST",
    headers: { Authorization: "Bearer " + key, "Content-Type": "application/json" },
    body: JSON.stringify({ model, prompt, stream: false }),
  });
  const result = await response.json();
  if (!response.ok) {
    throw new Error([response.status, result.code, result.request_id].join(" "));
  }
  const svgs = (result.data ?? []).map(item => item.svg).filter(Boolean);
  if (!svgs.length) throw new Error("No completed SVG");
  return { model, svgs, usage: result.usage };
}
```

## Read the right result

- For native SVG batches, collect `data[].svg`. A successful response can
  contain fewer items than expected. Preserve finished work before deciding
  whether to retry. In native streams, save final `content` events by output ID.
  Drafts are previews. Check for errors even if the stream ends normally.
  See [partial results](https://docs.quiver.ai/developers/guides/partial-batch-results).
- Pair generated icons by `data[].subject` and check each status. An icon edit
  returns top-level `svg`. For a reusable style, set `allow_styles: true` and
  reuse a non-null `sRef` in place of the original style.
- For client-managed tools, use [Responses](https://docs.quiver.ai/developers/guides/migrate-to-responses)
  at `POST /responses` if the selected model supports `open_responses`.
  Inspect `status`, errors and typed `output` items. Validate returned tool
  arguments and constrain file destinations before acting on them.
- [Test keys](https://docs.quiver.ai/developers/guides/sandbox-and-test-keys)
  exercise response handling without live inference. They cannot establish
  visual quality. Keep the request ID for [diagnostics](https://docs.quiver.ai/developers/guides/errors-and-debugging).
