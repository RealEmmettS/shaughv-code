## Step 2: choose the model

| Model id | Use it for | Limits to know |
|---|---|---|
| `gemini-nano-banana-3` | **Default.** The only model with transparency, cutouts, layers, SVG, upscaling, hard masks, perception maps and 8K. | Paid tier only. New features need API version `v1beta`. |
| `gemini-3-pro-image` (Nano Banana Pro) | Dense text layouts, a written reply alongside the picture, heavy reasoning, up to 3 style reference images. | About four times the price per image ($0.134 against $0.034 at 1K). No 1:4, 4:1, 1:8, 8:1 ratios. Max 4K. |
| `gemini-3.1-flash-lite-image` (Nano Banana 2 Lite) | Cheapest, fastest bulk drafts. | No Google Search grounding. Weak at multi-image and multi-turn edits. |
| `gemini-nano-banana-2.1` | Previous workhorse, still available. Default of Google's own CLI. | 1K to 4K. None of the Nano Banana 3 features. |
| `gemini-3.1-flash-image`, `gemini-2.5-flash-image` | Older models. Avoid for new work. | 3.1 Flash adds a 512px size. |

Start with Nano Banana 3. Try Pro when a text-heavy layout keeps coming out wrong.

## Step 3: pick the task

`nb.py` lives in `scripts/`. Paths below are shortened.

| The user wants | Command | Read first |
|---|---|---|
| A new image from a description | `nb.py generate "..." --aspect 16:9 --size 2K --mime png` | [prompting.md](prompting.md) |
| A change to an image they supplied | `nb.py edit "..." -i photo.jpg --mime png` | [editing.md](editing.md) |
| Several images combined | `nb.py edit "Image 1 is ... Image 2 is ..." -i a.png -i b.png` | [editing.md](editing.md) |
| One region changed, every other pixel kept | `imgtools.py mask-box`, then `nb.py edit "..." -i base.png --mask mask.png`, then `imgtools.py restore` | [editing.md](editing.md) |
| A transparent PNG (icon, sticker, logo) | `nb.py generate "..." --background transparent` | [transparency-and-layers.md](transparency-and-layers.md) |
| Background removed, or objects cut out | `nb.py edit "Segment and extract only the ..." -i scene.jpg --background transparent` | [transparency-and-layers.md](transparency-and-layers.md) |
| An image split into layers | `nb.py edit "Decompose ... (1) ... (2) ..." -i poster.png --mime png --thinking high` | [transparency-and-layers.md](transparency-and-layers.md) |
| An editable SVG | `nb.py svg "..." --aspect 3:4 --out poster` | [svg-and-upscale.md](svg-and-upscale.md) |
| A bigger version of an image, up to 8K | `nb.py upscale -i small.png --size 4K` (or `2K`, `8K`) | [svg-and-upscale.md](svg-and-upscale.md) |
| Depth map, surface normals, dense segmentation | `nb.py perceive depth -i room.png` | [perception.md](perception.md) |
| Exact wording, a named font, exact colours | Quote the text, name the font, give hex codes | [text-and-fonts.md](text-and-fonts.md) |
| An image built on current facts | add `--search web` (or `web+image`) | [api.md](api.md) |
| A poster or thumbnail from a video | add `--video <YouTube URL>` | [api.md](api.md) |
| A wallpaper, sticker, logo, icon set, background or product shot | Design rules and sizes per asset type | [design-playbook.md](design-playbook.md) |
| Hundreds of images | Batch API, half price | [api.md](api.md) |

Run `nb.py <command> --help` for every flag.

## The request on one screen

`nb.py` builds this for you. Know the shape so you can read a dry run and write a `raw` body when a new feature appears.

```json
POST https://generativelanguage.googleapis.com/v1beta/interactions
x-goog-api-key: <key>      Api-Revision: 2026-05-20      Content-Type: application/json

{
  "model": "gemini-nano-banana-3",
  "input": [
    {"type": "image", "mime_type": "image/png", "data": "<base64>"},
    {"type": "text", "text": "what to make or change"}
  ],
  "response_format": {
    "type": "image",
    "mime_type": "image/png",
    "aspect_ratio": "16:9",
    "image_size": "2K",
    "background": "transparent"
  },
  "generation_config": {
    "thinking_level": "high",
    "image_config": {"task": "upscale"}
  },
  "tools": [{"type": "google_search"}],
  "previous_interaction_id": "<id of the turn to continue>"
}
```

Only `model` and `input` are required. Images come back base64-encoded inside `steps[]`, in steps whose `type` is `"model_output"`. Steps of type `"thought"` can hold draft images: ignore them. Full field list, sizes, prices and errors: [references/api.md](api.md).

## Editing images the user gives you

Be confident here. Detailed editing of supplied images is what this model is built for: it changes what you name and holds the rest of the scene, keeps people and products recognisable across turns, and accepts up to 14 images in one request. Do not fall back to telling the user how to do it in an image editor, and do not hedge about whether it is possible. Do the edit, look at it, and refine.

Work up this ladder. Start at the lowest rung that fits, and climb one rung when an edit changes things it should not have.

1. **Say it.** Name the one thing to change and what must stay: `"Change only the sofa to brown leather. Keep the room, the cushions and the lighting exactly as they are."` This handles most edits.
2. **Point at it.** When several similar objects could match, draw a red box on a copy (`imgtools.py mark`), send the clean original as Image 1 and the marked copy as Image 2, and say which is which.
3. **Mask it.** When the change must stay inside one region, build a black-and-white mask (`imgtools.py mask-box mask.png --like base.png --box x0,y0,x1,y1`) and pass `--mask mask.png`. White is editable, black is kept. The mask confines the edit but does not return identical bytes outside it: in a live test the picture was blended within about 20 pixels of the mask edge. When the rest must be exactly the original, finish with `imgtools.py restore base.png edited.png mask.png final.png`, which puts the original's pixels back.
4. **Layer it.** When the user will keep changing separate elements, split the image into layers once, edit single layers, and restack them with `imgtools.py composite`.

Habits that keep edits clean:

- **One change per turn.** Continue with `--previous <interaction_id>` (printed by every run, except with `--no-store`) instead of re-uploading the output. The model keeps the history, and you avoid re-encoding the image each time.
- **Leave `--aspect` off** when editing. The output then takes the input's shape. Setting a different ratio makes the model recompose the picture.
- **Use `--mime png`** through an edit chain. JPEG is the default and loses a little quality on every round trip.
- **Number the images and give each a job:** `"Image 1 is the room. Image 2 is the lamp to add. Image 3 shows the style to match."` Nano Banana 3 holds up to 10 objects and 4 people faithfully in one request.
- **Describe what must survive.** For faces, logos and label text, state their details and say they must remain unchanged.
- **Phone and camera photos:** run `imgtools.py prep` first if you will draw a mask. Masks must match the picture as displayed, after the camera's rotation is applied.

Two things to tell the user when they matter: the API keeps requests (including uploaded images) for 55 days on the paid tier unless you pass `--no-store`, which also turns off `--previous`; and every output carries an invisible SynthID watermark and C2PA credentials marking it as AI-made.

Recipes for every kind of edit: [references/editing.md](editing.md).

## Rules that prevent most failures

- **Sizes use a capital K:** `1K`, `2K`, `4K`, `8K`. A lowercase `k` is rejected.
- **The default output is JPEG** unless you ask for transparency, upscales included. Pass `--mime png` for graphics, text, flat colour, and anything you will process further. `nb.py` always saves with the extension that matches the bytes it received and tells you when that differs from what you asked for.
- **Expect a picture and no words.** Nano Banana 3 seldom returns text beside the image even when asked with `--also-text`: 1 of 8 live calls. `gemini-3-pro-image` did in 3 of 4. If the user needs a caption or copy, write it yourself.
- **Transparency needs PNG.** `background: transparent` with JPEG returns an error.
- **For a transparent result, describe only the subject.** Never write "checkerboard", "white background", "black background" or "solid background": the model may paint them in, or leave a pale or dark fringe.
- **Layer splits:** do not set `--background` (it would make the base layer transparent too); do set `--mime png`; match the input's aspect ratio; name every layer you want.
- **Upscaling takes images only.** Text or an aspect ratio makes it fail.
- **8K needs an input of at least 2K.** The API has no 1K-to-8K upscaler, so a small image goes up in two passes: to 2K, then that result to 8K. `nb.py upscale --size 8K` does both passes for you and tells you so: its output lists the 2K pass with its own interaction id and usage. `--dry-run` shows the plan first, `--keep-2k` saves the 2K image, and `--one-call` turns the automatic pass off so you can run each step yourself.
- **SVG is single-turn** and cannot use search tools.
- **Never send `max_output_tokens`, `temperature` or `top_p`.** They do not control image generation and can break the request. Use `thinking_level` and `image_size`.
- **Allow 300 seconds or more** for 4K, 8K, high thinking, layer splits and SVG. `nb.py` defaults to 300.
- **Count what came back.** The model does not always return the number of images you asked for.
- **Up to 14 input images, 20 MB per request** when sent inline. The 20 MB is the encoded request, which is about 14 MB of image files. Shrink with `imgtools.py prep big.jpg small.png --max-side 2048`.
- **Decide exact wording before you ask for text in an image**, and put it in quotes.

## Check your output

A model that makes pictures can make a wrong picture confidently. Before showing the user:

- **View it.** Read the image file. Check the thing they asked for is there and nothing else changed.
- `imgtools.py info file.png` reports the true pixel size, whether the alpha channel is really transparent (an RGBA file can be fully opaque), and the bounds of the visible content.
- `imgtools.py preview cutout.png look.png --bg "#101010"` (and again with `"#FFFFFF"`) shows edge fringes that a transparent viewer hides.
- `imgtools.py svg-info file.svg` lists the live text, fonts, and whether the layers are true vectors or embedded bitmaps.
- Read any text in the image letter by letter. Misspellings are the most common defect.

## Cost

Nano Banana 3, standard pricing, per output image: **1K $0.034, 2K $0.050, 4K $0.113, 8K $0.340**. Thinking and text output are billed on top at $7.50 per million tokens; input at $1.50 per million. Batch jobs cost half. Google Search grounding has its own per-request charge after a monthly free allowance.

Thinking is the part people forget. What whole calls cost and took in live tests on 2026-12-08:

| Call | Cost | Time |
|---|---|---|
| Generate or edit one 1K image | $0.04 to $0.05 | 9 to 26 s |
| Upscale to 2K / to 4K | $0.05 / $0.11 | 6 to 17 s |
| Upscale a 1K image to 8K (two passes) | $0.39 | about 1 min |
| Split into 3 layers at 1K, high thinking | $0.16 | about 1 min |
| Layered SVG at 1K | $0.09 to $0.12 | 45 to 70 s |
| Depth, normals or instance map, high thinking | $0.07 to $0.14 | 30 to 70 s |

At high thinking the thinking can cost more than the image: one 1K normal map used 12,600 thinking tokens, about $0.09, nearly three times the price of the image itself.

Draft at 1K. When the user approves a draft, upscale *that image* rather than regenerating at a larger size: a regeneration is a different picture. Tell the user before a run that will cost more than a few dollars.

## Other ways to call the API

`nb.py` needs only Python. If the project already uses something else, match it:

- **Google's CLI:** `gemini-api image "..." -m gemini-nano-banana-3 --aspect-ratio 16:9 --image-size 2K --out file.png`. Its default model is Nano Banana 2.1, so pass `-m`. It reads `GEMINI_API_KEY` only.
- **Python SDK:** `google-genai`, `client.interactions.create(...)`.
- **JavaScript SDK:** `@google/genai`, `ai.interactions.create({...})`.

Snippets for all three: [references/api.md](api.md).
