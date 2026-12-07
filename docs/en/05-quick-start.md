# Arli AI — Quick Start Guide Summary

> Research date: 2026-12-07
> Sources (all captured as static HTML on this date):
> - https://www.arliai.com/quick-start
> - https://www.arliai.com/quick-start/coding
> - https://www.arliai.com/quick-start/roleplay
> - https://www.arliai.com/docs/textgen
> - https://www.arliai.com/docs/imggen

Only content actually present on the captured pages is recorded below. Setup details that exist on the site only as screenshots are noted as such.

---

## 1. Overview

The Quick Start page ("Quick Start – API Setup") is titled **Quick Start** with the subtitle:

> "OpenAI-API compatible endpoint & Stable Diffusion-style image API"

It links to three places at the top:

- **My API Keys** (`/account`)
- **Roleplay** (`/quick-start/roleplay`)
- **Coding** (`/quick-start/coding`)

The page provides ready-to-run examples in tabs labeled **Shell / Python / Typescript** (only the Shell/curl variant was present in the captured HTML; the Python and Typescript tab contents were not in the static HTML). Each example is followed by the message "Please log in to test this example with your API key."

**Source:** https://www.arliai.com/quick-start

---

## 2. Getting an API key (as described on the pages)

The captured pages do not contain a step-by-step signup walkthrough. What they do state:

- The header of every page has a **Sign Up** link (`/signup`) and **Login** (`/login`).
- The Quick Start page and both sub-pages link to **My API Keys** at `/account`; the Coding page uses the link text "Get API Keys" (`/account`).
- Examples say to replace the placeholder with your real key: "Replace YOUR_ARLIAI_API_KEY with your actual key."
- Interactive testing requires login: "Please log in to test this example with your API key."
- The Text Generation Guide adds usage prerequisites: "Ensure you have access granted to the specific Text Generation models you intend to use. Text generation requests are subject to rate limits and concurrency limits based on your account plan." The Image Generation Guide has the equivalent: "Ensure your account has access to the specific image generation models or upscaler models you intend to use via GET /v1/img-models, GET /sdapi/v1/sd-models, or GET /v1/upscalers."

**Source:** https://www.arliai.com/quick-start ; https://www.arliai.com/docs/textgen ; https://www.arliai.com/docs/imggen

---

## 3. API examples on the Quick Start page

Each example below is reproduced verbatim. Base URL: `https://api.arliai.com`.

### 3.1 Chat Completions (OpenAI Compatible)

```bash
curl https://api.arliai.com/v1/chat/completions \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
"model": "TEXT_GENERATION_MODEL",
"messages": [
  {"role": "system", "content": "You are a helpful assistant."},
  {"role": "user", "content": "Hello!"},
  {"role": "assistant", "content": "Hi!, how can I help you today?"},
  {"role": "user", "content": "Say hello!"}
],
"repetition_penalty": 1.1,
"temperature": 0.7,
"top_p": 0.9,
"top_k": 40,
"max_completion_tokens": 1024,
"stream": false
}'
```

Page note: "NOTE: Some models might not accept system prompts. Replace YOUR_ARLIAI_API_KEY with your actual key."

### 3.2 Completions (OpenAI Compatible)

```bash
curl https://api.arliai.com/v1/completions \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
"model": "TEXT_GENERATION_MODEL",
"prompt": "<|begin_of_text|><|start_header_id|>system<|end_header_id|>\n\nYou are an assistant AI.<|eot_id|><|start_header_id|>user<|end_header_id|>\n\nHello there!<|eot_id|><|start_header_id|>assistant<|end_header_id|>\n\n",
"repetition_penalty": 1.1,
"temperature": 0.7,
"top_p": 0.9,
"top_k": 40,
"max_completion_tokens": 1024,
"stream": false
}'
```

Page note: "NOTE: Make sure to use the suggested prompt format for each model when using completions. Example shown is Llama 3 Instruct format. Replace YOUR_ARLIAI_API_KEY with your actual key." (The note links to the Models page `/models/textgen-models`.)

### 3.3 Embeddings (OpenAI Compatible)

```bash
curl https://api.arliai.com/v1/embeddings \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
  "model": "EMBEDDING_MODEL_NAME",
  "input": [
    "The food was delicious.",
    "The service was slow."
  ],
  "encoding_format": "float"
}'
```

Page note: "NOTE: Send exactly one of input or messages. Up to 20 inputs or conversations are allowed per request. For multimodal embeddings, use messages with base64 image data URIs. The response includes usage.prompt_tokens. List available models with GET /v1/embedding-models. Replace placeholders with actual values."

### 3.4 Text-to-Image Generation (SDNext API)

```bash
curl https://api.arliai.com/sdapi/v1/txt2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
  "prompt": "A photo of an astronaut riding a horse on the moon",
  "negative_prompt": "ugly, blurry, low quality",
  "steps": 30,
  "sampler_name": "Default",
  "width": 1024,
  "height": 1024,
  "sd_model_checkpoint": "IMAGE_GENERATION_MODEL",
  "seed": -1,
  "cfg_scale": 7
}'
```

Page note: "NOTE: Send parameters as JSON in the request body. The sd_model_checkpoint, prompt, width, and height fields are required. The generated image(s) are returned in the images array as base64 encoded strings. Some models have lower limits on steps, CFG scale, and batch size. SDNext models use sampler_name; vLLM-Omni models use a fixed sampler. Replace YOUR_ARLIAI_API_KEY and model names as needed."

### 3.5 OpenAI-Compatible Image Generation (vLLM-Omni API)

```bash
curl https://api.arliai.com/v1/images/generations \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
  "model": "IMAGE_GENERATION_MODEL",
  "prompt": "A photo of an astronaut riding a horse on the moon",
  "negative_prompt": "ugly, blurry, low quality",
  "size": "1024x1024",
  "n": 1,
  "seed": 42,
  "num_inference_steps": 30,
  "guidance_scale": 3.0,
  "flow_shift": 5.0,
  "extra_params": {"uncond_skip_layers": [22], "slg_start": 0.01, "slg_stop": 1.0},
  "response_format": "b64_json"
}'
```

Page note: "NOTE: vLLM-Omni models accept the OpenAI Images API at /v1/images/generations and /v1/images/edits. model is required. Use prompt, negative_prompt, size, n, seed, num_inference_steps, guidance_scale, true_cfg_scale, flow_shift, extra_params (SLG keys only), output_format, and response_format. n must be 1-10 and may be limited by the model. Images are returned in data[].b64_json. Edits accept multipart image / image[] plus optional mask_image or reference_image, or JSON base64 images; flow_shift and extra_params are text-to-image only."

### 3.6 Image Editing (OpenAI Images API)

```bash
curl https://api.arliai.com/v1/images/edits \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-F "model=IMAGE_GENERATION_MODEL" \
-F "prompt=Turn the background into a sunset" \
-F "image=@input.png" \
-F "size=1024x1024" \
-F "strength=0.7" \
-F "response_format=b64_json"
```

Page note: "NOTE: POST /v1/images/edits requires model. Send multipart image / image[] plus optional mask_image or reference_image, or JSON base64 image, images, or init_images. Edits accept prompt, negative_prompt, size, n, num_inference_steps, guidance_scale, true_cfg_scale, strength, seed, output_format, and response_format. flow_shift and extra_params are not applied to edits."

### 3.7 Image-to-Image Generation (SDNext API)

The example starts with shell comments on preparing the base64 input:

```bash
# First, get your base64 encoded image string, e.g., using:
# base64 input_image.png | tr -d '\n' > image.b64
# Then copy the content of image.b64 into the init_images array below

curl https://api.arliai.com/sdapi/v1/img2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
  "init_images": ["YOUR_BASE64_ENCODED_IMAGE_STRING_HERE"],
  "prompt": "Make the horse blue",
  "negative_prompt": "ugly, blurry, low quality, text, watermark",
  "steps": 30,
  "sampler_name": "Default",
  "width": 1024,
  "height": 1024,
  "sd_model_checkpoint": "IMAGE_GENERATION_MODEL",
  "seed": -1,
  "cfg_scale": 7,
  "denoising_strength": 0.75
}'
```

Page note: "NOTE: The sd_model_checkpoint, prompt, init_images, width, and height fields are required. init_images must be an array containing at least one base64 encoded string of your initial image. Some models have lower step limits. vLLM-Omni models must support image edits; sending a mask requires a model that supports inpainting. Replace placeholders with actual data."

### 3.8 Upscale Image (SDNext API)

```bash
# First, get your base64 encoded image string, e.g., using:
# base64 input_image.png | tr -d '\n' > image.b64
# Then copy the content of image.b64 into the image field below

curl https://api.arliai.com/sdapi/v1/extra-single-image \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ARLIAI_API_KEY" \
-d '{
  "image": "YOUR_BASE64_ENCODED_IMAGE_STRING_HERE",
  "upscaler_1": "R-ESRGAN 4x+",
  "upscaling_resize": 2
}'
```

Page note: "NOTE: The image field is required and must contain the base64 encoded string of the image you want to upscale. The upscaled image is returned in the image field (not an array) as a base64 encoded string. Upscaling is served by SD.Next upscaler models; vLLM-Omni models do not provide upscaling. Replace placeholders with actual data."

**Source (§3):** https://www.arliai.com/quick-start

---

## 4. Coding quick start (`/quick-start/coding`)

Page title (browser tab): "Roo Code & Kilo Code Setup". Page heading: **Coding Agent Integration**, with the subtitle:

> "Connect Arli AI to your favorite VSCode coding agents.
> Follow the guides below to get started."

Sections on the page:

- **Roo Code** — "Instructions for connecting Roo Code to VSCode." Followed by: "Please set context window size according to the model you pick." The page shows two screenshots ("Roo Code - screenshot 1", "Roo Code - screenshot 2"); the concrete setup steps are shown only in those screenshots, whose pixel content was not part of the captured HTML.
- **Kilo Code** — "Instructions for connecting Kilo Code to VSCode." Followed by: "Please set context window size according to the model you pick." Also two screenshots ("Kilo Code - screenshot 1", "Kilo Code - screenshot 2").

No API URL or key-configuration text beyond the above is present in the captured HTML of this page. (For endpoint/key details, the API quick-start section above applies.)

**Source:** https://www.arliai.com/quick-start/coding

---

## 5. Roleplay quick start (`/quick-start/roleplay`)

Page title (browser tab): "SillyTavern, RisuAI & JanitorAI Setup". Page heading: **Roleplay**, with the subtitles:

> "How to use an API for Sillytavern, JanitorAI, WyvernChat and RisuAI
> Drop-in OpenAI-API compatible endpoint for your favorite RP applications"

The page also links **My API Keys** (`/account`). Sections in order:

### 5.1 SillyTavern

The section header links to https://sillytavernai.com/ and has two subsections (rendered as collapsible/tab UI):

- **- Text Completion** (subsections listed: "Chat Completion" and a Text Completion variant — the captured HTML shows the labels "Text Completion" and "Chat Completion" as selectable tabs; their step-by-step contents are conveyed by four screenshots: "SillyTavern - screenshot 1" through "SillyTavern - screenshot 4", including images named `silly_text.png` (text completion) and `silly_chat.png` (chat completion) on the site. The screenshots' pixel content is not in the captured HTML.)
- **- Image Generation** — text present on the page: "We do not have an official ST image generation integration yet. So this is a workaround. First set the image model you want to use in your API key settings. Now in the image generation extension settings in ST, set the API URL to the Arli AI API and put in your Image API key in the authentication textbox." (Accompanied by screenshots "SillyTavern - screenshot 3" (`set-image-model.png`) and "SillyTavern - screenshot 4" (`st-image.png`).)

The page does not print a literal API URL string for SillyTavern in the captured HTML; it says "set the API URL to the Arli AI API" (the API base URL used across the site's own examples is `https://api.arliai.com`).

### 5.2 DurenAI

Section header links to https://durenai.com. Followed by: "NOTE: Check the up-to-date model names from the Models page". One screenshot ("DurenAI - screenshot 1").

### 5.3 Wyvern Chat

"NOTE: Check the up-to-date model names from the Models page". Two screenshots ("Wyvern Chat - screenshot 1", "Wyvern Chat - screenshot 2").

### 5.4 Janitor AI

"NOTE: Check the up-to-date model names from the Models page". One screenshot ("Janitor AI - screenshot 1").

### 5.5 RisuAI

Section heading present with one screenshot ("RisuAI - screenshot 1"); no additional text in the captured HTML.

> The page's meta description (from the captured HTML `<meta name="description">`) reads: "Connect SillyTavern, RisuAI, JanitorAI, DurenAI or Wyvern to Arli AI with OpenAI-compatible endpoints, API keys and model settings."

**Source (§5):** https://www.arliai.com/quick-start/roleplay

---

## 6. Suggested models and parameters (what the pages actually say)

**Model placeholders:** the Quick Start examples do not name specific models; they use placeholders `TEXT_GENERATION_MODEL`, `EMBEDDING_MODEL_NAME`, `IMAGE_GENERATION_MODEL`, and `VLM_MODEL_NAME` (in the vision example of the API reference). The Roleplay page repeatedly says: "NOTE: Check the up-to-date model names from the Models page" (`/models/textgen-models`). The Text Generation Guide says access to specific models must be granted to the account, and that the `/v1/models` response is filtered per API key ("Model Filter").

**Parameter suggestions that appear in the captured pages:**

- Chat/completions example values (Quick Start): `repetition_penalty: 1.1`, `temperature: 0.7`, `top_p: 0.9`, `top_k: 40`, `max_completion_tokens: 1024`, `stream: false`.
- Default API-reference values (docs/api/text): `temperature` 1.0*, `top_p` 1.0*, `top_k` 0*, `min_p` 0.0*, `repetition_penalty` 1.0* (the `*` appears in the source table; no legend was found in the captured HTML).
- Image generation (Image Generation Guide): "Choose a Sampler and set the number of Steps (20-30 is a good start)."; "Adjust the CFG Scale to control how closely the AI follows your prompt (6 is a good default)."; CFG 4-6 = more creative freedom, 7-10 = closer adherence; Denoising strength: "A low value (e.g., 0.2-0.4) will make minor changes... A high value (e.g., 0.7-0.9) will create a very different image"; Seed: use -1 for random (the default). API limits: steps range 1–200 model-limited (default 40), cfg_scale 0–20 model-limited (default 30), OpenAI-style `n` max 10.
- Upscaling example values (Quick Start): `upscaler_1: "R-ESRGAN 4x+"`, `upscaling_resize: 2`.
- Reasoning models: `reasoning_effort` accepts "none" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max"; `hide_thinking: true` strips `<think>...</think>` spans (Arli AI extension); `chat_template_kwargs` supports `enable_thinking` and related keys.
- The busyness endpoint `GET /model/busyness/live` can be used to pick the least busy model: "Poll this to pick the least busy model or to display real-time load."

**Source:** https://www.arliai.com/quick-start ; https://www.arliai.com/docs/api/text ; https://www.arliai.com/docs/api/images ; https://www.arliai.com/docs/api/models ; https://www.arliai.com/docs/imggen ; https://www.arliai.com/docs/textgen

---

## 7. Gaps observed in the captured pages

The following details were not present as text in the captured HTML (they exist only as on-page screenshots or interactive tabs):

- SillyTavern Text Completion / Chat Completion step-by-step settings (screenshots `silly_text.png`, `silly_chat.png`)
- Roo Code and Kilo Code configuration steps (screenshots only)
- DurenAI / Wyvern Chat / Janitor AI / RisuAI per-client configuration details (screenshots only)
- Python and TypeScript code variants of the Quick Start examples (tabs exist; only Shell content captured)

Per the anti-fabrication rule, these are recorded as unavailable rather than reconstructed.

**Source:** https://www.arliai.com/quick-start/coding ; https://www.arliai.com/quick-start/roleplay
