# Arli AI — API Documentation Summary

> Research date: 2026-12-07
> Sources (all captured as static HTML on this date):
> - https://www.arliai.com/docs/api
> - https://www.arliai.com/docs/api/text
> - https://www.arliai.com/docs/api/embeddings
> - https://www.arliai.com/docs/api/images
> - https://www.arliai.com/docs/api/models
> - https://www.arliai.com/docs/api/sdnext
> - https://www.arliai.com/docs/textgen
> - https://www.arliai.com/docs/imggen

All endpoint paths, parameter names, defaults, and code examples below are reproduced verbatim from the pages listed above. Nothing on this page was observed that is not in those pages; where a detail is absent from the sources, it is marked as such.

---

## 1. Overview

The API reference landing page states:

> "This document provides a detailed summary of the available API endpoints, including explanations, a complete list of supported parameters, and `curl` examples.
> Note: Replace your_api_key with your actual API key. Replace MODEL_NAME or EMBEDDING_MODEL_NAME with the model you want to use.
> Base path: /v1"

The reference is organized into five sections (as listed on the overview page):

1. **Text generation** — "Chat completions, vision input, text completions, tokenization, and every sampling parameter."
2. **Embeddings** — "Embed text, conversations, or images in batches with float or base64 output."
3. **Image generation** — "Generate, edit, upscale, caption, tag, and guide images across SD.Next and vLLM-Omni."
4. **Models & status** — "List models, inspect status, performance, busyness, and parallel requests."
5. **SD.Next (SD API)** — "Legacy SD.Next-compatible /sdapi/v1 endpoints for existing image workflows."

The Text Generation Guide additionally states: "Arli AI Text Generation is powered by vLLM. As such most of our available generation parameters will be similar to those available in vLLM." (linking https://github.com/vllm-project/vllm). The Image Generation Guide states image generation "runs on SDNext and vLLM-Omni" (linking https://github.com/vladmandic/sdnext and https://github.com/vllm-project/vllm-omni).

**Source:** https://www.arliai.com/docs/api ; https://www.arliai.com/docs/textgen ; https://www.arliai.com/docs/imggen

---

## 2. Base URL and authentication

- **Base URL:** `https://api.arliai.com` (as used in every example on the docs pages)
- **Base path:** `/v1` for OpenAI-compatible endpoints; `/sdapi/v1` for the SD.Next-compatible subset

**Authentication (Bearer):** all examples send the header:

```
-H "Authorization: Bearer your_api_key"
```

The Text Generation Guide: "All Text Generation API endpoints require authentication using a Bearer Authentication via the Authorization [header]. Replace {ARLIAI_API_KEY} in the examples with your actual API key."

**Authentication (Basic, image generation only):** the Image Generation Guide states: "All Image Generation API endpoints require authentication using a Bearer token or Basic Authentication via the Authorization header. Replace {ARLIAI_API_KEY} in the examples with your actual API key. For Basic Auth, use your API key as the password, Base64 encoded (e.g., Authorization: Basic Base64Encode(ARLIAI_API_KEY))."

**API-key parameter overrides:** both guides state that "API Key parameter overrides (set in your account settings) will merge with and take precedence over parameters sent in the request body" (text gen: "for allowed parameters"; image gen: "for compatible parameters"). The Text Generation Guide adds: these are configurable from the Account page and "will override any parameters sent in an API request. This allows you to enforce specific settings or use advanced features not exposed in other interfaces."

**Model access and limits:** "Ensure you have access granted to the specific Text Generation models you intend to use. Text generation requests are subject to rate limits and concurrency limits based on your account plan. Exceeding limits may result in temporary account restrictions." (Image guide has the equivalent sentence for image generation and upscaling.)

**Parallel requests:** "The number of requests you can make at the same time is determined by the parallel requests allowed for your account. If you try to send more requests in parallel than allowed, the request will be blocked." Limits are retrievable via `GET /v1/parallel-requests` (see §7).

**Source:** https://www.arliai.com/docs/api/text ; https://www.arliai.com/docs/api/embeddings ; https://www.arliai.com/docs/api/images ; https://www.arliai.com/docs/textgen ; https://www.arliai.com/docs/imggen

---

## 3. Text generation endpoints (base path `/v1`)

### 3.1 POST /chat/completions

> "Handles chat completions. This endpoint takes a list of messages and returns a generated response."

```bash
curl -X POST https://api.arliai.com/v1/chat/completions \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ]
}'
```

### 3.2 POST /chat/completions (with Image — Vision)

> "This endpoint allows you to send a text prompt along with an image for Vision Language Models (VLM). The user message content should be an array containing both the text and the image URL (base64 encoded)."

```bash
curl -X POST https://api.arliai.com/v1/chat/completions \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
 "model": "VLM_MODEL_NAME",
 "messages": [
   {
     "role": "user",
     "content": [
       {"type": "text", "text": "What is in this image?"},
       {
         "type": "image_url",
         "image_url": {
           "url": "data:image/jpeg;base64,your_base64_encoded_image"
         }
       }
     ]
   }
 ]
}'
```

### 3.3 POST /completions

> "Handles text completions. This endpoint takes a prompt and returns a generated response."

```bash
curl -X POST https://api.arliai.com/v1/completions \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "prompt": "Once upon a time",
  "max_completion_tokens": 50
}'
```

### 3.4 Generation parameters (complete list as documented)

The parameter table is grouped as on the page. Types are as printed (`|` separates alternatives).

**Core Input**

| Parameter | Type | Required | Description (condensed where noted) |
|---|---|---|---|
| `model` | string | required | The model name to use for this request. Required unless `multi_models` is provided. If both are provided, `multi_models` takes precedence. Use GET /v1/models to list the models available to your API key. |
| `multi_models` | list[string] | optional | Randomly select one model from this list for each request. Alternative to `model`; when both are provided, `multi_models` takes precedence. Every model in the list must be available to your API key. |
| `messages` | list[ChatCompletionMessageParam] | required (chat) | (chat only) The conversation as a list of message objects (role, content, plus optional tool_calls, name, etc.). Required for chat completions. Each message is rendered into the model's prompt via the chat template. |
| `prompt` | string \| list[int] \| null | required (text) | (text only) A single input text or a single pre-tokenized token ID list. Batched prompts (a list of strings or a list of token ID lists) are not allowed. Required for text completions. |
| `user` | string \| null | optional | OpenAI-style end-user identifier. Accepted for API compatibility; it does not affect generation. |

**Sampling & Decoding**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `temperature` | float \| null | 1.0* | Controls randomness in sampling. Lower values (e.g. 0.2) make output more deterministic/focused; higher values increase diversity. 0.0 forces greedy decoding. Range: 0–2. |
| `top_p` | float \| null | 1.0* | Nucleus sampling. Only consider the smallest set of tokens whose cumulative probability reaches top_p. 1.0 = consider all tokens (disabled). Must be in (0, 1]. |
| `top_k` | int \| null | 0* | Only sample from the top k highest-probability tokens at each step. 0 or -1 = disabled. OpenAI has no equivalent. |
| `min_p` | float \| null | 0.0* | Min-p sampling. Keeps only tokens whose probability is at least min_p × max_token_probability. 0.0 = disabled. Typical values 0.05–0.1. |
| `n` | int | 1 | Number of independent completions to generate for the prompt. Each counts against your concurrency limit. |
| `seed` | int \| null | null | RNG seed for reproducible sampling. null or -1 = nondeterministic. Int64 range. |
| `presence_penalty` | float \| null | 0.0 | OpenAI-style penalty for tokens that have appeared at least once. Range typically [-2.0, 2.0]. |
| `frequency_penalty` | float \| null | 0.0 | OpenAI-style penalty scaling with token frequency. Range typically [-2.0, 2.0]. |
| `repetition_penalty` | float \| null | 1.0* | HuggingFace-style multiplicative penalty. 1.0 = no penalty; >1.0 discourages repetition. Must be greater than 0. |
| `length_penalty` | float | 1.0 | Used with `use_beam_search`. Exponentially scales beam scores by sequence length. |
| `min_tokens` | int | 0 | Force the model to generate at least this many tokens before any stop string or stop_token_ids can terminate. Must be ≤ max_tokens when max_tokens is set. |
| `stop` | string \| list[string] \| null | [] | Stop strings — generation halts when any appears in the output. |
| `stop_token_ids` | list[int] \| null | [] | Stop at these specific token IDs. Merged with any default stop tokens configured for the model (deduplicated, request values first). |
| `include_stop_str_in_output` | bool | false | Include the matching stop string/token in the returned text. |
| `ignore_eos` | bool | false | EOS token does not terminate generation. |
| `use_beam_search` | bool | false | Switch to beam search; `n` becomes the beam width. Mutually exclusive with most samplers. Streaming and logprob_token_ids are not supported with beam search. |
| `bad_words` | list[string] | [] | Disallowed substrings (enforced via token-level bans). |
| `allowed_token_ids` | list[int] \| null | null | Restrict generation to only these token IDs at every step. |
| `logit_bias` | dict[string, float] \| null | null | Map of token ID (as string) → bias added to that token's logit. Range typically [-100, 100]. |

**Length & Truncation**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `max_tokens` | int \| null | null (chat) / 16 (text) | Deprecated for chat in favor of `max_completion_tokens`. Limited by the model context window. |
| `max_completion_tokens` | int \| null | null | (chat only) OpenAI's current name for the max output length. Preferred over `max_tokens` for chat; takes precedence when both are set. |
| `truncate_prompt_tokens` | int \| null | null | Truncate the prompt to this many tokens. -1 = keep all tokens (but enables offset tracking). Must be ≥ -1. |
| `truncation_side` | "left" \| "right" \| null | null | Which end of the prompt is kept when truncating. "right" keeps the first N tokens; "left" keeps the last N. |
| `echo` | bool | false | Text completion: echoes the prompt back. Chat: prepends the last user message if same role. Also enables prompt_logprobs implicitly if top_logprobs is set. |

**Logprobs**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `logprobs` | bool \| null | false | Whether to return log probabilities. Integer logprob counts are not supported. |
| `top_logprobs` | int \| null | 0 | (chat only) Number of top alternative tokens to return at each generated position. Requires logprobs: true. Max typically 20. |
| `prompt_logprobs` | int \| null | null | Return logprobs for each prompt token; -1 = all. In text completion, not allowed with stream=true (except 0). Must be ≥ 0 or exactly -1. |
| `logprob_token_ids` | list[int] \| null | null | Return logprobs for these specific token IDs at each generated position. Not supported with beam search or with echo=true + max_tokens=0. |

**Tokenization & Detokenization**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `skip_special_tokens` | bool | true | Strip special tokens (e.g., `<|im_start|>`, `<eos>`) when detokenizing. |
| `spaces_between_special_tokens` | bool | true | Insert spaces between special tokens during detokenization. |
| `add_special_tokens` | bool | false (chat) / true (text) | Add model-specific special tokens (e.g., BOS) to the prompt; meaningful for raw text completions. |

**Streaming**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `stream` | bool \| null | false | Return tokens incrementally via Server-Sent Events (SSE). |
| `stream_options` | StreamOptions \| null | null | Requires stream: true. Fields: `include_usage` (bool, default false) — emit a final chunk with token usage stats; `continuous_usage_stats` (bool, default false) — include running usage stats in every chunk. |

**Structured Outputs**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `response_format` | AnyResponseFormat \| null | null | Accepted values: `{"type": "text"}`; `{"type": "json_object"}`; `{"type": "json_schema", "json_schema": {"name": "...", "schema": {...}}}` (non-empty name required); `{"type": "structural_tag", ...}`. |
| `structured_outputs` | StructuredOutputsParams \| null | null | Set exactly one constraint field: `json` (str\|dict), `regex` (str), `choice` (list[str]), `grammar` (str, Lark-style), `json_object` (bool), `structural_tag` (str). Plus options: `disable_any_whitespace`, `disable_additional_properties`, `whitespace_pattern`. |

**Reasoning / Thinking**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `reasoning_effort` | "none" \| "minimal" \| "low" \| "medium" \| "high" \| "xhigh" \| "max" \| null | null | (chat only) Controls reasoning/thinking effort. `none` disables thinking. `max` is DeepSeek V4-specific and not part of the OpenAI spec. Also propagates `enable_thinking` into chat template kwargs. |
| `include_reasoning` | bool | true | (chat only) Whether to include the model's reasoning/thinking trace in the response (in the `reasoning` field of the assistant message). |
| `repetition_detection` | RepetitionDetectionParams \| null | null | Early-terminates generation on repetitive N-gram patterns. Sub-fields: `max_pattern_size` (int, default 0), `min_pattern_size` (int, default 0), `min_count` (int, default 0, must be ≥ 2 when max_pattern_size > 0). |

**Tools (Chat Only)**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tools` | list[ChatCompletionToolsParam] \| null | null | List of tool/function definitions. Each tool has a type ("function") and a function (FunctionDefinition: name, description, parameters JSON Schema, optional strict, defer_loading). The model returns tool_calls in its response. |
| `tool_choice` | "none" \| "auto" \| "required" \| ChatCompletionNamedToolChoiceParam \| null | "none" | "none" / "auto" / "required", or `{"type": "function", "function": {"name": "..."}}` to force a specific function. |
| `parallel_tool_calls` | bool \| null | true | Whether the model may emit multiple tool calls in a single response. |

**Chat Template (Chat Only)**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `add_generation_prompt` | bool | true | Append the assistant turn header so the model begins generating. Cannot be combined with `continue_final_message`. |
| `continue_final_message` | bool | false | Leave the final message open-ended (no EOS) — response prefilling. Mutually exclusive with `add_generation_prompt`. |
| `chat_template_kwargs` | dict[string, Any] \| null | null | Extra variables for the model chat template. Supported keys: `enable_thinking` (bool); `thinking` (bool); `thinking_mode` ("enabled" \| "disabled" \| "auto"); `thinking_effort` ("low" \| "medium" \| "high"); `reasoning_effort` ("none" \| "minimal" \| "low" \| "medium" \| "high" \| "xhigh" \| "max"); `tools` (array, same schema as top-level tools); `date_string` (string); `current_date` (string); `bos_token` (string); `eos_token` (string); `system_prompt` (string; length limited by the model context). |

**Response Controls**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `hide_thinking` | bool | false | Arli AI extension. When true and the model supports reasoning, the thinking/reasoning span is stripped from the response. |
| `return_tokens_as_token_ids` | bool \| null | null | Represent tokens as strings of the form `token_id:{id}` instead of decoded text. |
| `return_token_ids` | bool \| null | null | Include token IDs alongside generated text. In streaming, `prompt_token_ids` appears only in the first chunk; `token_ids` contains delta tokens per chunk. |
| `return_prompt_text` | bool \| null | null | (chat only) Include `prompt_text` in the response — the exact prompt string produced by chat templating. In streaming, sent only on the first chunk. |

> Note: several defaults appear with a trailing `*` in the source table (e.g. "Default: 1.0*." for temperature/top_p, "Default: 0*." for top_k, "Default: 0.0*." for min_p, "Default: 1.0*." for repetition_penalty). No legend explaining the `*` was found in the captured HTML; reproduced as-is.

**Source (3.1–3.4):** https://www.arliai.com/docs/api/text

### 3.5 POST /tokenize

> "Tokenizes the given text."

Parameters:

| Parameter | Type | Required |
|---|---|---|
| `model` | string | optional — "The model to use for tokenization." |
| `multi_models` | array of strings | optional — "A list of models to choose from." |
| `prompt` | string | optional — "The prompt to tokenize." |
| `messages` | array | optional — "The messages to tokenize." |

```bash
curl -X POST https://api.arliai.com/v1/tokenize \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "prompt": "Hello, world!"
}'
```

**Source:** https://www.arliai.com/docs/api/text

---

## 4. Embeddings (base path `/v1`)

### 4.1 POST /embeddings

> "Creates embeddings for text, token IDs, or chat messages. Send exactly one of input or messages. Up to 20 inputs or conversations are allowed per request. Images in messages must be base64 data URIs, with a total image payload of at most 20MB."

Parameters:

**Core Input**

| Parameter | Type | Description |
|---|---|---|
| `model` | string | required — Embedding model identifier. Use GET /v1/embedding-models to list models available to your account. |
| `input` | string \| list[string] \| list[int] \| list[list[int]] \| list[chat messages] | required (or messages) — Exactly one of `input` or `messages`. Lists are capped at 20 items per request. |
| `messages` | list[message] \| list[list[message]] | required (or input) — One chat conversation or a batch of conversations. Batches capped at 20 conversations. Image URLs must be base64 data URIs (data:image/...); total image payload limited to 20MB. |

**Encoding**

| Parameter | Type | Description |
|---|---|---|
| `encoding_format` | "float" \| "base64" | Default "float". "base64" returns base64-encoded binary and is more compact. |
| `dimensions` | integer | Requested embedding size; must be a positive integer when set. Model support and truncation behavior are model-dependent. |
| `embed_dtype` | "float32" \| "float16" \| "bfloat16" \| "fp8_e4m3" \| "fp8_e5m2" | Numeric dtype used when encoding_format is "base64". Default "float32". |
| `endianness` | "native" \| "big" \| "little" | Byte order for "base64". Default "native". |
| `use_activation` | boolean \| null | Whether to apply the pooler's activation. null uses the model's default, usually true. |

**Truncation & Tokenization**

| Parameter | Type | Description |
|---|---|---|
| `truncate_prompt_tokens` | integer | Use -1 to keep all tokens, or a positive integer to keep only that many. |
| `truncation_side` | "left" \| "right" | "right" keeps the first N tokens; "left" keeps the last N. |
| `padding` | "max_length" \| "do_not_pad" | "max_length" is required by some fixed-length embedding models such as SigLIP. |
| `add_special_tokens` | boolean | Defaults to true for text input and false for chat messages. |

Text input example:

```bash
curl -X POST https://api.arliai.com/v1/embeddings \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "EMBEDDING_MODEL_NAME",
  "input": [
    "The food was delicious.",
    "The service was slow."
  ],
  "encoding_format": "float"
}'
```

Response example (as printed on the page):

```json
{
  "id": "embd-2c0a5f6e-4f1b-4a5e-9f2f-3c7f9d1a6b8e",
  "object": "list",
  "created": 1760000000,
  "model": "EMBEDDING_MODEL_NAME",
  "data": [
    {
      "index": 0,
      "object": "embedding",
      "embedding": [0.0123, -0.0456, 0.0789]
    },
    {
      "index": 1,
      "object": "embedding",
      "embedding": [-0.0321, 0.0678, 0.0912]
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "total_tokens": 12
  }
}
```

> "The embedding array above is shortened for display. For compact responses, use encoding_format: \"base64\". Binary responses use embed_dtype and endianness to describe how to decode them."

```bash
curl -X POST https://api.arliai.com/v1/embeddings \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "EMBEDDING_MODEL_NAME",
  "input": ["A compact base64 embedding"],
  "encoding_format": "base64",
  "embed_dtype": "float32",
  "endianness": "native"
}'
```

### 4.2 POST /embeddings (Multimodal)

> "Use messages with content parts to embed images and text together. Each image_url.url must be a base64 data URI such as data:image/jpeg;base64,... ; remote image URLs are rejected."

```bash
curl -X POST https://api.arliai.com/v1/embeddings \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "EMBEDDING_MODEL_NAME",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "A red bicycle leaning against a wall."},
        {
          "type": "image_url",
          "image_url": {
            "url": "data:image/jpeg;base64,your_base64_encoded_image"
          }
        }
      ]
    }
  ],
  "encoding_format": "float"
}'
```

### 4.3 POST /embeddings (Batch Conversations)

> "Pass an array of conversations to messages to embed up to 20 conversations in one request. Each conversation must be a non-empty array of messages."

```bash
curl -X POST https://api.arliai.com/v1/embeddings \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "EMBEDDING_MODEL_NAME",
  "messages": [
    [
      {"role": "user", "content": "First conversation to embed."}
    ],
    [
      {"role": "user", "content": "Second conversation to embed."}
    ]
  ]
}'
```

**Source:** https://www.arliai.com/docs/api/embeddings

---

## 5. Image generation (base path `/v1`, SD.Next & vLLM-Omni engines)

### 5.1 Model support (scoping note from the reference page)

> "SD.Next models use the /sdapi/v1 fields documented here. vLLM-Omni models also accept text-to-image and img2img requests through these endpoints using the same generation fields. The OpenAI-compatible endpoints use their own field names, documented below.
> Fields that only apply to SD.Next models have no effect on vLLM-Omni models: `sampler_name`, `clip_skip`, `enable_hr` / `hr_*`, `refiner_*`, `detailer_*`, `schedulers_*`, `ip_adapter`, `mask_blur`, and the other inpainting controls.
> Use `true_cfg_scale` and `generator_device` with vLLM-Omni models. `flow_shift` applies to vLLM-Omni and has no effect on SD.Next. `extra_params` is available for vLLM-Omni models only. The /v1/images/generations and /v1/images/edits endpoints also support `layers`, `resolution`, `sigmas`, `num_frames`, `bot_task`, `system_prompt`, and `return_stage_metrics`.
> Model defaults fill omitted fields. API-key parameter overrides take precedence over request values. Model limits may reduce steps (default 40), cfg_scale (default 30), and batch_size / n (OpenAI n max 10)."

### 5.2 POST /img2img

> "Handles image-to-image generation for SD.Next and vLLM-Omni models. The selected model must support image-to-image, and sending a mask requires a model that supports inpainting."

Required: `sd_model_checkpoint`, `prompt`, `init_images` (base64 array), `width`, `height`.

Full parameter names documented (types as printed):
`sd_model_checkpoint` (string, required), `prompt` (string, required), `init_images` (array of strings, required), `negative_prompt` (string, optional), `steps` (integer, 1–200, model-limited, default 40), `sampler_name` (string, SD.Next only), `width` / `height` (integer, required, must be a multiple of the model `sizeMultiple` when configured), `clip_skip` (integer, SD.Next only), `seed` (integer, negative values = random), `cfg_scale` (number, 0–20, model-limited, default 30), `flow_shift` (number, vLLM-Omni text-to-image only), `extra_params` (object, vLLM-Omni only; keys: `slg_layers`, `uncond_skip_layers` (integer arrays, max 64 entries), `slg_scale`, `slg_rescaling_scale` (0-10), `slg_start`, `slg_stop` (0-1, start <= stop)), `stream` (boolean, accepted but responses are always a single JSON payload), `batch_size` (integer), `denoising_strength` (number), `mask` (string, inpainting; supported by edit models that accept a mask, e.g. FLUX2 Klein), `mask_blur`, `inpainting_fill`, `inpaint_full_res`, `inpaint_full_res_padding`, `inpainting_mask_invert`, `initial_noise_multiplier` (SD.Next only), `detailer_enabled`, `detailer_prompt`, `detailer_negative`, `detailer_steps`, `detailer_strength`, `detailer_include_detections`, `detailer_sort`, `detailer_augment`, `detailer_model`, `detailer_classes`, `detailer_conf`, `detailer_max`, `detailer_iou`, `detailer_padding`, `detailer_blur`, `detailer_merge`, `detailer_models`, `detailer_min_size`, `detailer_max_size`, `detailer_sigma_adjust`, `detailer_sigma_adjust_max`, `schedulers_rescale_betas`, `schedulers_use_thresholding`, `schedulers_sigma`, `schedulers_beta_schedule`, `scheduler_eta`, `schedulers_solver_order`, `schedulers_use_loworder`, `schedulers_prediction_type`, `schedulers_timestep_spacing`, `schedulers_beta_start`, `schedulers_beta_end`, `schedulers_timesteps_range`, `schedulers_shift`, `schedulers_sigma_adjust`, `schedulers_sigma_adjust_min`, `schedulers_sigma_adjust_max`, `enable_hr`, `hr_scale` (1-8), `hr_upscaler`, `hr_force`, `hr_resize_mode` (0 = scale, 1 = resize to hr_resize_x/hr_resize_y), `hr_resize_x` / `hr_resize_y`, `hr_refiner_start`, `hr_second_pass_steps`, `hr_denoising_strength`, `refiner_steps` / `refiner_start`, `refiner_prompt` / `refiner_negative`, `ip_adapter` (list of `{adapter, images (array of base64), scale, crop, start, end}`).

```bash
curl -X POST https://api.arliai.com/v1/img2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "sd_model_checkpoint": "MODEL_NAME",
  "init_images": ["base64_encoded_image"],
  "prompt": "A painting of a cat in the style of Van Gogh",
  "width": 1024,
  "height": 1024
}'
```

### 5.3 POST /txt2img

> "Handles text-to-image generation for SD.Next and vLLM-Omni models. Supports flow_shift and the SLG extra_params options for vLLM-Omni models."

Required: `sd_model_checkpoint`, `prompt`, `width`, `height`. The parameter table largely mirrors `/img2img`; txt2img-specific differences: `denoising_strength` is "Only used by img2img and edits. Has no effect on txt2img", and `hr_sampler_name` (string, SD.Next high-res fix pass sampler) appears. No `init_images`/`mask` fields.

```bash
curl -X POST https://api.arliai.com/v1/txt2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "sd_model_checkpoint": "MODEL_NAME",
  "prompt": "A beautiful landscape painting",
  "steps": 20,
  "width": 1024,
  "height": 1024
}'
```

**Source (5.1–5.3):** https://www.arliai.com/docs/api/images

### 5.4 POST /v1/images/generations (OpenAI-compatible)

> "OpenAI-compatible image generation for supported image models. model is required. Accepts prompt, negative_prompt, size (or the width / height aliases), n, seed, num_inference_steps, guidance_scale, true_cfg_scale, flow_shift, extra_params (SLG keys only), output_format, output_compression, generator_device, layers, resolution, strength, sigmas, num_frames, bot_task, system_prompt, use_system_prompt and return_stage_metrics. response_format is accepted but responses are always returned as data[].b64_json. n must be 1-10 and cannot exceed the model's image limit when one is configured. If size is omitted, the model default (usually 1024x1024) is used. SD.Next models use /v1/txt2img or /sdapi/v1/txt2img instead."

```bash
curl -X POST https://api.arliai.com/v1/images/generations \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "prompt": "A beautiful landscape painting",
  "size": "1024x1024",
  "n": 1,
  "seed": 42,
  "num_inference_steps": 30,
  "guidance_scale": 3.0,
  "response_format": "b64_json"
}'
```

### 5.5 POST /v1/images/edits (OpenAI-compatible)

> "OpenAI-compatible image editing for models that support image edits. model is required. Send multipart form data with one or more image / image[] files and optional mask_image or reference_image. JSON callers can instead send base64 image, images, init_images, mask or mask_image. Edits accept prompt, negative_prompt, size (defaults to the input image or auto), n, num_inference_steps, guidance_scale, true_cfg_scale, strength, seed, generator_device, layers, resolution, output_format, output_compression, bot_task, system_prompt and return_stage_metrics. flow_shift and extra_params (SLG keys only) are text-to-image only and do not apply to edits. Models without edit support (for example MOSS-Image-SFT) are not available for edits."

```bash
curl -X POST https://api.arliai.com/v1/images/edits \
-H "Authorization: Bearer your_api_key" \
-F "model=MODEL_NAME" \
-F "prompt=Turn the background into a sunset" \
-F "image=@input.png" \
-F "size=1024x1024" \
-F "strength=0.7" \
-F "response_format=b64_json"
```

### 5.6 GET /v1/images/models

> "Lists the image models available to your API key in OpenAI model-list format ({ object: \"list\", data: [{ id, object, created, owned_by }] }). Only models currently available for image generation are returned. Use GET /v1/img-models for the full catalog metadata. Models can also be called through /sdapi/v1/txt2img and /v1/txt2img for compatibility with SDNext-style clients."

### 5.7 vLLM-Omni image parameters

> "These fields are accepted by /v1/images/generations and /v1/images/edits for compatible image models. Fields marked \"edits\" apply only to the edits endpoint. Model-specific fields apply only to models that implement them."

**Core**

| Parameter | Type | Description |
|---|---|---|
| `model` | string | required. Arli AI uses it to route the request; use GET /v1/images/models or GET /v1/img-models to list eligible models. "auto" is not accepted. |
| `prompt` | string | required. Text prompt describing the image. |
| `negative_prompt` | string | optional. Honored by most models; ignored by models that do not use a negative prompt or CFG. |
| `size` | string | optional. WIDTHxHEIGHT (e.g. 1024x1024). Defaults to the model default, usually 1024x1024. Edits default to the first input image or "auto". |
| `n` | integer | optional. 1-10, limited by the model's image limit when configured. Default 1. |
| `width` / `height` | integer | optional. Compatibility aliases for size. |

**Sampling**

| Parameter | Type | Description |
|---|---|---|
| `num_inference_steps` | integer | 1–200, model-limited (default 40). |
| `guidance_scale` | number | 0–20, model-limited (default 30). |
| `true_cfg_scale` | number | Separate true-CFG guidance scale, typically 0-20; model-specific. |
| `flow_shift` | number | Flow-matching sigma shift for text-to-image; not applied to edits. |
| `seed` | integer | Negative values treated as random; omit for a fresh random seed. |
| `generator_device` | string | 'cpu' or 'cuda'; defaults to the model's device. |
| `extra_params` | object | SLG keys: `slg_layers`, `uncond_skip_layers`, `slg_scale`, `slg_rescaling_scale`, `slg_start`, `slg_stop` (start <= stop). vLLM-Omni only. |

**Output**

| Parameter | Type | Description |
|---|---|---|
| `response_format` | string | Only "b64_json" is accepted; base64 JSON data always returned. |
| `output_format` | string | "png", "jpeg", or "webp". Default "png". |
| `output_compression` | integer | 0-100. Default 100. |

**Edit Inputs** (edits only unless noted)

| Parameter | Type | Description |
|---|---|---|
| `image` | string or file | required for /v1/images/edits. Base64 in JSON, or multipart "image" file. |
| `images` / `init_images` | array | Compatibility aliases for multiple base64 input images. Capped by the model. |
| `mask` / `mask_image` | string or file | Mask for inpainting. Only edit models that support masks (for example FLUX2 Klein) use it. |
| `reference_image` | string or file | Optional reference image for edit models that support one. |
| `strength` | number | Denoising strength for edits, typically 0-1. |

**Model-specific**

| Parameter | Type | Description |
|---|---|---|
| `layers` | integer | Layered image models only. 2-10. |
| `resolution` | integer | Layered image models only. 640 or 1024. |
| `sigmas` | array | Custom sigma schedule. Max 200 entries. Overrides the model step schedule when supported. |
| `num_frames` | integer | Video/animation models only. 1-300. |
| `bot_task` | string | Model-specific task mode, e.g. 'cot'. |
| `system_prompt` | string | Custom system prompt for models that support prompt augmentation. |
| `use_system_prompt` | string | "dynamic", "en_vanilla", "en_recaption", "en_think_recaption", "en_unified", or "custom". |
| `return_stage_metrics` | boolean | Include per-stage timing and peak-memory metrics in the response. |

> "The following fields are not available: lora, background, stream, user, guidance_scale_2, sys_type, vae_use_slicing, and vae_use_tiling. lora is managed by Arli AI."

### 5.8 POST /v1/control

> "ControlNet-guided generation for SD.Next models: generate an image conditioned by one or more control units (ControlNet, T2I-Adapter, ControlNet-XS, ControlLLLite, Reference). Requires a model that supports ControlNet. This endpoint is available for SD.Next models only. Preprocessors can run on the uploaded source image per unit, and optional init-image editing (input_type 1/2), IP-Adapter, and detailer refinement are supported. The response mirrors the other generation endpoints: images (base64 outputs), processed (preprocessed control maps), and info."

Required: `sd_model_checkpoint`, `prompt`, `control` (array; at least one enabled unit with an image).

Key parameters (full names as documented): `sd_model_checkpoint`, `prompt`, `negative_prompt`; control unit fields — `control` (array), `unit_type` ('controlnet', 't2i adapter', 'xs', 'lite', or 'reference'), `control[].unit_type`, `control[].process` (preprocessor, e.g. "Canny", "OpenPose", "Depth Anything"; list via GET /v1/preprocessors), `control[].model` (e.g. "Canny XL", "OpenPose XL"; list via GET /v1/control-models), `control[].image` (base64), `control[].override` (base64 control image that takes priority over image), `inputs` (array of strings), `control[].strength` (0.0-2.0, default 1.0), `control[].start` (0.0-1.0, default 0.0), `control[].end` (0.0-1.0, default 1.0), `control[].mode` (list via GET /v1/control-modes), `control[].guess` (guess mode, ControlNet only), `control[].factor` (T2I-Adapter only, default 1.0), `control[].attention` ('Attention', 'Adain', or 'Attention Adain'), `control[].fidelity` (0.0-1.0, default 0.5), `control[].query_weight` (default 1.0), `control[].adain_weight` (default 1.0), `control[].process_params` (e.g. `{"low_threshold": 50, "high_threshold": 150}` for Canny); generation — `sampler_name`, `steps`, `seed`, `cfg_scale`, `batch_size`; init image editing — `input_type` (0 = control only, 1 = init image same as first control image, 2 = separate init image), `init_control`, `inits`, `mask`, `denoising_strength`; size — `width_before`, `height_before`, `width_after`, `height_after`, `width_mask`, `height_mask`, `scale_by_before` / `scale_by_after` / `scale_by_mask`; IP-Adapter — `ip_adapter`; detailer — `detailer_enabled`, `detailer_prompt`, `detailer_negative`, `detailer_steps`, `detailer_strength`, `detailer_model` / `detailer_models`, `detailer_conf` / `detailer_iou`, `detailer_max` / `detailer_min_size` / `detailer_max_size`, `detailer_padding` / `detailer_blur`, `detailer_merge` / `detailer_sigma_adjust` / `detailer_sigma_adjust_max`; schedulers — `schedulers_rescale_betas`, `schedulers_use_thresholding`, `schedulers_sigma`, `schedulers_beta_schedule`, `scheduler_eta`, `schedulers_solver_order`, `schedulers_use_loworder`, `schedulers_prediction_type`, `schedulers_timestep_spacing`.

The endpoint also accepts the shared SD.Next generation fields: `sampler_name`, `steps`, `cfg_scale`, `seed`, `batch_size`, `clip_skip`, `enable_hr` / `hr_*`, `refiner_*`, `detailer_*`, `schedulers_*`, `ip_adapter`, and `stream`.

```bash
curl -X POST https://api.arliai.com/v1/control \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "sd_model_checkpoint": "MODEL_NAME",
  "prompt": "a person standing in front of an ancient castle, dramatic lighting",
  "negative_prompt": "blurry, low quality",
  "steps": 20,
  "seed": -1,
  "cfg_scale": 6.0,
  "unit_type": "controlnet",
  "control": [
    {
      "unit_type": "controlnet",
      "process": "Canny",
      "model": "Canny XL",
      "image": "base64_encoded_control_image",
      "strength": 1.0,
      "start": 0.0,
      "end": 1.0,
      "process_params": { "low_threshold": 100, "high_threshold": 200 }
    }
  ],
  "input_type": 0,
  "width_before": 1024,
  "height_before": 1024
}'
```

### 5.9 POST /v1/preprocess

> "Run a single control preprocessor (e.g. Canny, OpenPose, Depth Anything) on a raw image and return the resulting control map. This endpoint is available for SD.Next models only."

| Parameter | Type | Description |
|---|---|---|
| `model` | string | required. Preprocessor name (e.g. "Canny", "OpenPose", "Depth Anything", "MLSD"). List via GET /v1/preprocessors. |
| `image` | string | required. Base64-encoded input image. |
| `params` | object | optional. Preprocessor parameter overrides; keys must match the preprocessor config. |

```bash
curl -X POST https://api.arliai.com/v1/preprocess \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "Canny",
  "image": "base64_encoded_image",
  "params": { "low_threshold": 100, "high_threshold": 200 }
}'
```

### 5.10 POST /upscale-img

> "Upscales a single image using an SD.Next upscaler model. vLLM-Omni models do not provide upscaling."

| Parameter | Type | Description |
|---|---|---|
| `image` | string | required. Base64-encoded image. PNG, JPEG, WebP, and GIF accepted; decoded input is size-limited. |
| `upscaler_1` | string | optional. Upscaler name. Default "Nearest". List via GET /v1/upscalers. SD.Next models only. |
| `resize_mode` | integer | optional. 0 = scale by `upscaling_resize` (default); 1 = resize to a fixed 512x512 target. |
| `upscaling_resize` | number | optional. Scale factor when resize_mode=0. 1–8; default 2. |

```bash
curl -X POST https://api.arliai.com/v1/upscale-img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "image": "base64_encoded_image",
  "upscaler_1": "Lanczos"
}'
```

### 5.11 POST /caption

> "Generates a descriptive prompt (OpenCLIP/BLIP) from an image."

| Parameter | Type | Description |
|---|---|---|
| `image` | string | required. Base64-encoded image. |
| `model` | string | required. Caption model (available via GET /caption/models). |
| `mode` | string | optional. 'best', 'fast', 'classic', 'caption', or 'negative'. |
| `analyze` | boolean | optional. When true, also returns medium, artist, movement, trending, and flavor. |

```bash
curl -X POST https://api.arliai.com/v1/caption \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "mode": "best",
  "image": "base64_encoded_image"
}'
```

### 5.12 POST /tagger

> "Generates booru-style tags (WaifuDiffusion/DeepBooru) for an image."

| Parameter | Type | Description |
|---|---|---|
| `image` | string | required. Base64-encoded image to tag. |
| `model` | string | required. Tagger model (available via GET /tagger/models). |
| `threshold` | number | Minimum general confidence (default 0.50). |
| `character_threshold` | number | Minimum character confidence (default 0.85). |
| `max_tags` | integer | Maximum tags returned (default 74). |
| `include_rating` | boolean | Include rating tags (general, sensitive, questionable, explicit). |
| `sort_alpha` | boolean | Sort alphabetically instead of by confidence. |
| `use_spaces` | boolean | Use spaces instead of underscores. |
| `escape_brackets` | boolean | Escape brackets so tags are prompt-safe (default true). |
| `exclude_tags` | string | Comma-separated tags to always exclude. |
| `show_scores` | boolean | Include per-tag confidence scores. |

```bash
curl -X POST https://api.arliai.com/v1/tagger \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "MODEL_NAME",
  "image": "base64_encoded_image"
}'
```

### 5.13 Image catalog & options endpoints

| Endpoint | Description |
|---|---|
| `GET /v1/img-models` | "Retrieves the full image generation model catalog, including per-model limits, supported capabilities, and recommended defaults. No parameters." |
| `GET /v1/upscalers` | "Retrieves the SD.Next upscaler models available to your account. vLLM-Omni does not provide upscaling. No parameters." |
| `GET /v1/caption/models` | "Retrieves the caption models available to your account. No parameters." |
| `GET /v1/tagger/models` | "Retrieves the tagger models available to your account. No parameters." |
| `GET /v1/img-options` | "Retrieves the image generation checkpoint identifier. Only sd_model_checkpoint is returned; other SD.Next options are not exposed. No parameters." |
| `GET /v1/img-samplers` | "Retrieves available image samplers. vLLM-Omni-only models return a static Euler entry because their sampler is fixed. No parameters." |
| `GET /v1/ip-adapters?model=MODEL_NAME` | "Lists SD.Next IP-Adapter models available for the selected checkpoint... Returns an empty array for models that do not support IP-Adapter." |
| `GET /v1/control-models?model=MODEL_NAME&unit_type=controlnet` | "Lists SD.Next control models for a control unit type. Query parameters: model (optional) and unit_type (controlnet, t2i adapter, xs, lite, or reference)." |
| `GET /v1/preprocessors?model=MODEL_NAME` | "Lists SD.Next control preprocessors (name, group, and their configurable parameters). Optionally scoped to the selected checkpoint via ?model=." |
| `GET /v1/control-modes?model=MODEL_NAME` | "Lists the SD.Next control modes (Union/ProMax predefines) available for the selected checkpoint via ?model=. Returns a map of control model name to available modes." |

```bash
curl -X GET https://api.arliai.com/v1/img-models \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/v1/upscalers \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/v1/caption/models \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/v1/tagger/models \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/v1/img-options \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/v1/img-samplers \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/v1/ip-adapters?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/v1/control-models?model=MODEL_NAME&unit_type=controlnet" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/v1/preprocessors?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/v1/control-modes?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

**Source (5.4–5.13):** https://www.arliai.com/docs/api/images

---

## 6. SD.Next-compatible `/sdapi/v1` endpoints

> "The endpoints under /sdapi/v1 implement a compatible subset of the Stable Diffusion API and share the same parameters as their /v1 counterparts. ControlNet, preprocessors, SD.Next catalogs, and upscaling are SD.Next-only. Catalog endpoints (sd-models, upscalers) return ArliAI's curated catalog with A1111-compatible identity fields, not the full native A1111 metadata."

| Endpoint | Description |
|---|---|
| `POST /sdapi/v1/img2img` | "See /v1/img2img for parameters." |
| `POST /sdapi/v1/txt2img` | "See /v1/txt2img for parameters." |
| `POST /sdapi/v1/control` | "ControlNet-guided generation in the SD-API style: the control array carries preprocessor/model/image pairs per unit, and the response includes processed (preprocessed control maps) alongside images. Equivalent to POST /v1/control and available for SD.Next models only." |
| `POST /sdapi/v1/preprocess` | "Run a single control preprocessor on an image and return the processed control map. Equivalent to POST /v1/preprocess and available for SD.Next models only." |
| `POST /sdapi/v1/extra-single-image` | "See /v1/upscale-img for parameters." |
| `GET /sdapi/v1/sd-models` | "Retrieves available image models in ArliAI's curated catalog shape, including A1111-compatible title and model_name fields plus ArliAI limits and capability flags." |
| `GET /sdapi/v1/upscalers` | "Retrieves available upscalers with A1111-compatible name and model_name fields. vLLM-Omni does not provide upscaling." |
| `GET /sdapi/v1/options` | "Retrieves the image generation checkpoint identifier. Only sd_model_checkpoint is returned." |
| `GET /sdapi/v1/samplers` | "Retrieves available image samplers." |
| `GET /sdapi/v1/ip-adapters?model=` | "Lists IP-Adapter models, optionally scoped to the selected checkpoint via ?model=. Equivalent to GET /v1/ip-adapters." |
| `GET /sdapi/v1/control-models?model=&unit_type=` | "Lists control models for a control unit type... Equivalent to GET /v1/control-models." |
| `GET /sdapi/v1/preprocessors?model=` | "Lists available control preprocessors with their parameters... Equivalent to GET /v1/preprocessors." |
| `GET /sdapi/v1/control-modes?model=` | "Lists control modes (Union/ProMax predefines) for the selected checkpoint... Equivalent to GET /v1/control-modes." |

Code examples as printed on the page:

```bash
curl -X POST https://api.arliai.com/sdapi/v1/img2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "sd_model_checkpoint": "MODEL_NAME",
  "init_images": ["base64_encoded_image"],
  "prompt": "A futuristic city",
  "width": 1024,
  "height": 1024
}'
```

```bash
curl -X POST https://api.arliai.com/sdapi/v1/txt2img \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "sd_model_checkpoint": "MODEL_NAME",
  "prompt": "A majestic lion in the savanna",
  "width": 1024,
  "height": 1024
}'
```

```bash
curl -X POST https://api.arliai.com/sdapi/v1/control \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "prompt": "a person standing in front of an ancient castle",
  "unit_type": "controlnet",
  "control": [
    {
      "unit_type": "controlnet",
      "process": "OpenPose",
      "model": "OpenPose XL",
      "image": "base64_encoded_control_image",
      "strength": 0.9
    }
  ]
}'
```

```bash
curl -X POST https://api.arliai.com/sdapi/v1/preprocess \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "model": "Canny",
  "image": "base64_encoded_image",
  "params": { "low_threshold": 100, "high_threshold": 200 }
}'
```

```bash
curl -X POST https://api.arliai.com/sdapi/v1/extra-single-image \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your_api_key" \
-d '{
  "image": "base64_encoded_image",
  "upscaler_1": "R-ESRGAN 4x+"
}'
```

```bash
curl -X GET https://api.arliai.com/sdapi/v1/sd-models \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/sdapi/v1/upscalers \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/sdapi/v1/options \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET https://api.arliai.com/sdapi/v1/samplers \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/sdapi/v1/ip-adapters?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/sdapi/v1/control-models?model=MODEL_NAME&unit_type=controlnet" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/sdapi/v1/preprocessors?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

```bash
curl -X GET "https://api.arliai.com/sdapi/v1/control-modes?model=MODEL_NAME" \
-H "Authorization: Bearer your_api_key"
```

**Source:** https://www.arliai.com/docs/api/sdnext

---

## 7. Models & status endpoints (base path `/v1` unless noted)

### 7.1 GET /v1/models

> "Retrieves available text generation models. No parameters."

```bash
curl -X GET https://api.arliai.com/v1/models \
-H "Authorization: Bearer your_api_key"
```

### 7.2 GET /v1/embedding-models

> "Retrieves the embedding models available to your account, including context limits, usage counts, and performance metadata. No parameters."

```bash
curl -X GET https://api.arliai.com/v1/embedding-models \
-H "Authorization: Bearer your_api_key"
```

Response example (as printed on the page):

```json
{
  "object": "list",
  "data": [
    {
      "id": "EMBEDDING_MODEL_NAME",
      "root": "EMBEDDING_MODEL_NAME",
      "object": "model",
      "owned_by": "arliai",
      "type": "embedding",
      "embedding": true,
      "max_context": 32768,
      "context_length": 32768,
      "context_window": 32768,
      "max_input_tokens": 32768,
      "engine": "vllm",
      "model_type": "embedding",
      "parameters": "8B",
      "requests_per_day": 0,
      "requests_per_week": 0,
      "request_tokens_per_day": 0,
      "request_tokens_per_week": 0,
      "avg_response_time": null,
      "avg_preprocessing_tokens_per_second": null
    }
  ]
}
```

### 7.3 GET /v1/parallel-requests

> "Retrieves parallel request limits. No parameters."

```bash
curl -X GET https://api.arliai.com/v1/parallel-requests \
-H "Authorization: Bearer your_api_key"
```

### 7.4 Public status endpoints

> "Note: These endpoints are public and do not require an API key. They are intended for live status / monitoring and may be polled by any client. Use judiciously — avoid hammering them at high frequency."

**GET /model/all** — "Returns the full list of available text-generation models, each annotated with a live status (availability) boolean plus cached performance and usage statistics."

```bash
curl -X GET https://api.arliai.com/model/all
```

Response example as printed on the page (abridged by the page itself with a `// ... one object per model` comment):

```json
[
  {
    "name": "Gemma-4-31B-Lilith-v1.0",
    "reasoning": true,
    "vlm": true,
    "systemPrompt": "You are an intelligent assistant.",
    "promptFormat": "Gemma4",
    "quant": "r64",
    "engine": "vllm",
    "parameters": "31B",
    "creationMethod": "LoRA Finetune",
    "contextSize": "262144",
    "modelLink": "https://huggingface.co/darthcrawl/Lilith-31B-v1.0",
    "modelRecommendation": "Creative model",
    "modelClass": "Gemma-4-31B - LoRA",
    "modelGroup": "Gemma-4-31B",
    "baseModel": false,
    "modelType": "Gemma31B",
    "requestsPerDay": "220",
    "requestsPerWeek": "859",
    "requestTokensPerDay": "724792",
    "responseTokensPerDay": "6482",
    "requestTokensPerWeek": "4929074",
    "responseTokensPerWeek": "113803",
    "hourlyTokenUsage": { "2026-07-31T16": 209353, "2026-07-31T17": 32663 },
    "addedAt": "2026-07-25T22:31:08.838Z",
    "avgResponseTime": 8218,
    "avgTimeToFirstToken": 4743,
    "avgPreprocessingTokensPerSecond": 1193.64,
    "avgGenerationTokensPerSecond": 20.9,
    "status": true
  }
  // ... one object per model
]
```

Field reference table (as documented):

- **Identity:** `name` (string, always — the identifier to pass as the "model" field), `status` (boolean, always — live availability; check before sending requests), `reasoning` (boolean — supports reasoning/thinking tokens), `vlm` (boolean — accepts image inputs), `contextSize` (string — max context window), `parameters` (string, e.g. "31B"), `quant` (string, e.g. "r64", "INT8", "FP8"), `engine` (string), `promptFormat` (string — chat template name), `creationMethod` (string, e.g. "FFT", "LoRA Finetune"), `modelType` (string — model family used for availability and limits, e.g. "Gemma31B"), `modelGroup` (string — shared by a base model and its variants; busyness/performance key), `baseModel` (boolean), `modelClass` (string), `modelRecommendation` (string), `systemPrompt` (string — default system prompt applied when none is provided), `modelLink` (string — source HuggingFace link), `addedAt` (string, ISO date).
- **Performance (24h typical, per model group):** `avgResponseTime` (ms; null if insufficient recent data), `avgTimeToFirstToken` (ms — until the first generated token of any kind, content or reasoning), `avgPreprocessingTokensPerSecond` (= requestLength / TTFT), `avgGenerationTokensPerSecond` (= responseLength / generationTime).
- **Usage (cached):** `requestsPerDay`, `requestsPerWeek`, `requestTokensPerDay`, `responseTokensPerDay`, `requestTokensPerWeek`, `responseTokensPerWeek` (strings), `hourlyTokenUsage` (object — ISO hour key → total tokens; rolling 48h window, zero-filled).

**GET /model/busyness/live** — "Returns the current live server busyness percentage for every base model group, keyed by base model name. Busyness is the higher of request- and token-based load against configured capacity. A value of 0 means the model currently has no in-flight traffic."

```bash
curl -X GET https://api.arliai.com/model/busyness/live
```

Response example (as printed on the page):

```json
{
  "GLM-4.6-Derestricted": 12.5,
  "Gemma-4-31B": 37.5,
  "DeepSeek-V4.1-Flash-1017": 25,
  "GLM-4.7": 6.25,
  "Qwen3.5-27B-Derestricted": 6.25
}
```

> Note: the model names in these two response examples are illustrative data printed on the documentation page, not an official recommendation list.

**Source:** https://www.arliai.com/docs/api/models

---

## 8. OpenAI compatibility and supported clients

**Compatibility statements found on the pages:**

- Quick Start page subtitle: "OpenAI-API compatible endpoint & Stable Diffusion-style image API"
- API Reference page title/meta: "API Reference – OpenAI-Compatible Endpoints"
- Quick Start sections are labeled "Chat Completions (OpenAI Compatible)", "Completions (OpenAI Compatible)", "Embeddings (OpenAI Compatible)", "OpenAI-Compatible Image Generation (vLLM-Omni API)", "Image Editing (OpenAI Images API)"
- Text parameter docs repeatedly reference OpenAI-style fields (`presence_penalty`, `frequency_penalty`, `max_completion_tokens`, `user`, `logit_bias`, `response_format`), noting e.g. `top_k` has "OpenAI has no equivalent" and `reasoning_effort`'s `max` "is DeepSeek V4-specific and not part of the OpenAI spec".
- `GET /v1/images/models` returns the OpenAI model-list format `{ object: "list", data: [{ id, object, created, owned_by }] }`.

**Client example tabs:** each Quick Start example offers Shell / Python / Typescript tabs. Only the Shell (curl) variant was present in the captured HTML; no Python or TypeScript code was captured. No page in this capture names specific SDK libraries (e.g. the `openai` package) beyond describing the endpoints as OpenAI-compatible.

**Third-party clients named on the site (Roleplay and Coding quick-start pages):**

- Roleplay: SillyTavern, DurenAI, Wyvern Chat, Janitor AI, RisuAI (see 05-quick-start.md)
- Coding: Roo Code, Kilo Code (see 05-quick-start.md)

**Source:** https://www.arliai.com/docs/api ; https://www.arliai.com/quick-start ; https://www.arliai.com/quick-start/roleplay ; https://www.arliai.com/quick-start/coding

---

## 9. API-key management features (from the Text Generation Guide)

- **Parameter Overrides:** "You can set default generation parameters directly on your API key. These settings will override any parameters sent in an API request." Includes "Standard Parameters: Set defaults for temperature, top_p, top_k, repetition_penalty, and more."
- **Multi-Model (Arli AI Custom):** "Provide a list of models in the multi_models field. The API will randomly select one model from this list for each request, which is great for variety or A/B testing."
- **Hide Thinking (Arli AI Custom):** "Enable the hide_thinking checkbox to ensure the model's reasoning process (content within <think>...</think> tags) is stripped from the final output."
- **Model Filtering:** "Use the 'Model Filter' option to choose which models an API key can access. When this key is used to query the /v1/models endpoint, only the selected models are returned."

**Source:** https://www.arliai.com/docs/textgen

---

## 10. Endpoint index (complete, as documented)

Text generation (`/v1`): `POST /chat/completions` · `POST /chat/completions` (vision) · `POST /completions` · `POST /tokenize`

Embeddings (`/v1`): `POST /embeddings` (text / multimodal / batch conversations)

Image generation (`/v1`): `POST /img2img` · `POST /txt2img` · `POST /v1/images/generations` · `POST /v1/images/edits` · `GET /v1/images/models` · `POST /v1/control` · `POST /v1/preprocess` · `POST /upscale-img` · `POST /caption` · `POST /tagger` · `GET /img-models` · `GET /upscalers` · `GET /caption/models` · `GET /tagger/models` · `GET /img-options` · `GET /img-samplers` · `GET /ip-adapters` · `GET /control-models` · `GET /preprocessors` · `GET /control-modes`

Models & status: `GET /v1/models` · `GET /v1/embedding-models` · `GET /v1/parallel-requests` · `GET /model/all` (public, no key) · `GET /model/busyness/live` (public, no key)

SD.Next legacy (`/sdapi/v1`): `POST /img2img` · `POST /txt2img` · `POST /control` · `POST /preprocess` · `POST /extra-single-image` · `GET /sd-models` · `GET /upscalers` · `GET /options` · `GET /samplers` · `GET /ip-adapters` · `GET /control-models` · `GET /preprocessors` · `GET /control-modes`

**Source:** https://www.arliai.com/docs/api (and its subpages listed at the top of this file)
