# Arli AI — Visual Overview

> Research date: 2026-12-07
> Source: https://www.arliai.com/ (homepage, /docs/api, /models/*, /pricing) — see docs/en/01-overview.md and docs/en/04-api-docs.md for full details.

Visual companion to the research documents. All diagrams are rendered with Mermaid and follow GitHub's native rendering.

## 1. Platform Architecture

How a request flows through Arli AI's infrastructure (all models run in-house on Arli's own servers, per the privacy policy):

```mermaid
flowchart LR
    U["Client (SillyTavern, Roo Code, OpenAI SDK)"] --> GW["api.arliai.com"]
    GW --> AUTH["Bearer API key check"]
    AUTH --> TXT["Text engine /v1/chat/completions"]
    AUTH --> EMB["Embeddings /v1/embeddings"]
    AUTH --> IMG["Image engines /v1/txt2img /v1/img2img"]
    TXT --> LORA["LoRA hot-swap layer"]
    LORA --> BASE["8-bit quantized bases (Gemma-4-31B, Qwen3.8-27B)"]
    IMG --> SDX["SD.Next engine /sdapi/v1"]
    IMG --> OAI["vLLM-Omni engine (OpenAI Images API)"]
    GW -. "zero-log: prompts never touch storage media" .-> DISK["(No persistent content storage)"]
```

## 2. Model Ecosystem

Arli AI does not train base models. It curates community fine-tunes (mostly from its own HuggingFace org) and hosts them behind LoRA hot-swapping:

```mermaid
flowchart TD
    HF["HuggingFace org ArliAI (78 models published)"] --> CUR["Community fine-tune curation"]
    CUR --> CATALOG["Model catalog 239 models (2026-12-07)"]
    CATALOG --> T1["Text generation 151 (Gemma-4-31B x121, Qwen3.8-27B x25, GLM, DeepSeek, MiMo)"]
    CATALOG --> T2["Image generation 87 (SDXL x72, Qwen-Image, FLUX.2-klein, Krea-2, Z-Image)"]
    CATALOG --> T3["Embedding 1 (Qwen3-VL-Embedding-8B)"]
    CATALOG --> T4["Decision 0 (page exists, list empty)"]
    T1 --> RANK["LLM Leaderboard - 7 metrics (Overall, Prose, Intelligence, Knowledge, IF, Coding, Steerability)"]
```

## 3. API Surface Map

43 endpoints across four families. Full parameter reference in docs/en/04-api-docs.md:

```mermaid
flowchart TD
    API["api.arliai.com endpoints"]
    API --> F1["Text /v1 (4): chat/completions, completions, tokenize, embeddings"]
    API --> F2["Images /v1 (20): txt2img, img2img, images/generations, images/edits, control, preprocess, upscale-img, caption, tagger + option catalogs"]
    API --> F3["Models and status (5): v1/models, v1/embedding-models, v1/parallel-requests, model/all (public), model/busyness/live (public)"]
    API --> F4["SD.Next compatible /sdapi/v1 (13): txt2img, img2img, control, preprocess, extra-single-image + catalogs"]
```

## 4. Pricing Structure

Flat-rate unlimited model — the only variables are concurrency, priority, context ceiling and image resolution:

```mermaid
flowchart LR
    PLANS["4 plans, all unlimited tokens and requests"]
    PLANS --> CORE["Core $15/mo - 1 parallel - 32K ctx - 3MP - Standard priority"]
    PLANS --> PLUS["Plus $20/mo - 1 parallel - 128K ctx - 3MP - Standard priority"]
    PLANS --> PRO["Pro $30/mo - 2 parallel - 256K ctx - 6MP - High priority"]
    PLANS --> MAXP["Max $160/mo - 6 parallel - 512K ctx - 6MP - High priority"]
    CORE --> SHARED["Shared: up to 552B models, image generation, 30-day satisfaction guarantee"]
    PLUS --> SHARED
    PRO --> SHARED
    MAXP --> SHARED
```

## 5. Ecosystem Status

```mermaid
flowchart TD
    ECO["Arli AI ecosystem (2026-12-07)"]
    ECO --> OWN["Own platform arliai.com - main focus, 239 models served"]
    ECO --> HFACE["HuggingFace ArliAI - 78 models published, 807 followers - active"]
    ECO --> REDDIT["r/ArliAI - approx 227 members - official announcements"]
    ECO --> OR["OpenRouter listing - 1 model (QwQ 32B RpR v1) - unserved since 2026-01-04 - effectively dead"]
```

## 6. Ollama Comparison at a Glance

Full analysis in docs/en/10-comparison.md. Decision summary:

```mermaid
flowchart TD
    START["Choosing an inference setup"] --> Q1["Data must never leave your machine"]
    Q1 --> YES_LOCAL["Ollama local (free, own GPU, your hardware limits apply)"]
    Q1 --> NO1["Cloud acceptable"]
    NO1 --> Q2["Need mainstream big models (DeepSeek, Llama, Qwen official) at scale"]
    Q2 --> YES_OR["OpenRouter (pay per token, 400+ models, credit fee 5.5 percent)"]
    Q2 --> NO2["Prefer flat unlimited billing and community uncensored fine-tunes"]
    NO2 --> YES_ARLI["Arli AI (flat $15 to $160 per month, unlimited tokens, zero-log, Gemma/Qwen fine-tune catalog)"]
```

**Source:** https://www.arliai.com/ | https://www.arliai.com/pricing | https://www.arliai.com/docs/api | https://ollama.com/pricing | https://openrouter.ai/pricing
