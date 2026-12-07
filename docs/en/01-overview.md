# Arli AI — Service Overview

> Research date: 2026-12-07
> Source: https://www.arliai.com/ (fetched via web reader and raw HTML), https://www.arliai.com/pricing, https://huggingface.co/ArliAI, https://www.reddit.com/r/ArliAI/comments/1ese4y3/why_i_created_arli_ai/

## What Arli AI Is

- Site `<title>`: "Arli AI - Unrestricted AI Inference"; meta description: "Unrestricted AI Inference Platform for power users."
- Homepage tagline: "AI Inference Platform for power users".
- Self-description from the homepage FAQ: "Arli AI is a cost-effective, unrestricted and reliable AI inference platform for LLM inference or Image Generation inference via API."
- Signup call-to-action on the homepage: "Sign up for a subscription and unlock unlimited inference, starting at just $15/month."
- The site is built as a Next.js web app and is available in 5 languages: EN, JP, ID, KO, ZH (language switcher and hreflang alternates for `/ja/`, `/zh/`, `/ko/`, `/id/`).

## Core Selling Points

The homepage hero area presents highlight blocks labeled "Image Gen", "Unlimited", "Zero-log", and "Simplicity". Their on-page descriptions (exact wording):

| Pillar | On-page description |
|---|---|
| Unlimited | "No rate-limits, maximum context and unlimited generations." |
| Zero-log | "Nothing saved. Chats and generated images are stored on the user device." |
| Simplicity | "All available models are always ready for inference at any time." |

Additional positioning statements from the homepage FAQ:

- **No request-count limits**: "We do not have limits to the number of requests processed for any of our plan. Our system only limits the number of parallel requests an account can make at the same time."
- **Zero-log commitment**: "We strictly do not keep any logs of user requests or generations. User requests and the responses never touch storage media."
- **On-premise hosting**: "We run on our own on-premise secure servers and are always up-to-date with the latest models."
- **Value vs self-hosting**: "Aside from costing way less than other options, we are as close to running models locally as you can get from a server-less platform."

## Service Types

Inferred from the site navigation (all items are top-level or submenu labels visible on the homepage HTML):

- **Text generation (LLM inference)** — OpenAI-format API; homepage cites example models "Deepseek-V4.1-Flash-1017" and "GLM-4.6-Derestricted".
- **Image generation** — "Text to Image, Image Editing, Inpainting and Image Upscaling" via an SDNext-format API. Navigation also includes "Image Control" and "Image Interrogation" pages.
- **Embedding models** — a dedicated "Embedding Models" category under Models.
- **Decision models** — a dedicated "Decision Models" category under Models.
- **Web interfaces** — "Chat", "Multi Chat", and the Image tool pages are available directly on the site.
- **Reference pages** — "LLM Leaderboard" and "API Performance" pages in the navigation.
- Homepage section text: "Text Models are available with up to 512K (524288) tokens context length."

## Technical Characteristics

- **LoRA-based multi-model hosting**: "For our LLMs, we extract a LoRA for each of the finetuned models. This is allows us to host many models by hotswapping LoRAs on the fly as needed while maintaining model behavior similar to the original (but not exactly 1:1)."
- **Quantization**: "We run all our models with the highest quantization feasible, with most models being run at 8-bit and some running at a mixed 8-4 bit quantization to preserve quality. The finetuned LoRA models (with - suffix) are being run as high-rank FP16 LoRAs applied on top."
- **API compatibility**: "Our endpoints use standard formats for both Text (OpenAI) and Image (SDNext) Generation APIs." Any frontend that supports the standard OpenAI API endpoint works with Arli AI.
- **Per-API-key parameter overrides**: "we also have per-API-key parameter overrides that lets you set inference parameters even if the frontend does not support it."
- **Model requests**: "If a model you want to use is not in our Models page, as long as it is based on one of the base models, you can contact us to request to add it."
- **Speed management**: "Our regular plans (Starter, Core, Plus, Pro, Max) are subject to load balancing adjustments in order to provide acceptable response speeds for all users." (Note: the current pricing page lists only Core, Plus, Pro, Max — see 02-pricing.md.)
- **Model scale**: every pricing plan states "Access Up to 552B Models".

## Company and Founder Background

Information below is only what is publicly stated on the two sources cited; no further inference is made.

- **Founder's Reddit post "Why I created Arli AI"** (r/ArliAI, post 1ese4y3): the founder states they "was working for an LLM API platform previously" and "have parted ways with that project and started my own because of disagreements on how to run the service." Killer features listed: "unlimited generations for real, zero-log policy and a crap ton of models to choose from". The founder adds "I don't even buffer requests in the Arli AI API routing server", and explains the parallel-request limit exists "since that actually made it easier for me to allocate GPU resources to". The post also gives a contact email: contact@arliai.com.
- **Hugging Face organization "ArliAI"** (verified company badge): organization card reads "ArliAI.com — Serving unlimited Text Gen and Image Gen with Zero-Log Privacy" and "Our model training efforts are directly funded by the subscribers of our service!" The org lists "AI Inference and Finetuning Experiments" as its AI & ML interest, 1 visible team member (Owen Arliawan, username "OwenArli"), org email domain arliai.com, 807 followers, 78 models and 1 Space as rendered on the research date.
- The arliai.com pages themselves do not name the company entity, team, or location anywhere in the fetched HTML.

## Main Use Cases

Homepage sections and meta keywords ("AI chat, chatbot, coding, agents, GPT, image generation, roleplay") point to:

- **Roleplay chat (RP)**: "Compatible with RP frontends such as Sillytavern, DurenAI, Wyvern, JanitorAI, RisuAI, etc."
- **Coding agents**: "Plug and play compatiblity with coding agents such as Roo Code and Kilo Code."
- **General chat / agents**: standard OpenAI-format API for any compatible client.
- **Image workflows**: text-to-image, image editing, inpainting, upscaling, control and interrogation tools.
- Community channels for updates: "Join our subreddit and our discord server where we regularly post updates and discuss the models!"

## Homepage Information Architecture

Structure as rendered in the fetched HTML (top to bottom):

1. **Header navigation**
   - Chat | Multi Chat
   - Image: Image Generation, Image Editing, Image Control, Image Upscaling, Image Interrogation
   - Pricing
   - Models: Text Models, Image Models, Embedding Models, Decision Models
   - LLM Leaderboard | API Performance
   - Quick Start: API, Roleplay, Coding
   - Documentation: Text Gen Guide, Image Gen Guide, API Reference
   - Term and Conditions | Privacy Policy | Contact Us
   - Sign Up | Login
   - Language: EN, JP, ID, KO, ZH
2. **Hero** — "Arli AI — AI Inference Platform for power users", followed by highlight blocks: "Image Gen", "Unlimited", "Zero-log", "Simplicity" (descriptions quoted above).
3. **"Unrestricted AI Inference" section** — feature blocks: Text Generation (example models Deepseek-V4.1-Flash-1017, GLM-4.6-Derestricted); "Text to Image, Image Editing, Inpainting and Image Upscaling."; 512K Context ("up to 512K (524288) tokens context length"); RP Chat (frontend compatibility list); Coding Agents (Roo Code, Kilo Code); Compatibility (OpenAI / SDNext formats).
4. **"Most Popular Models"** — section heading present; the model cards are client-rendered and were not present in the fetched static HTML.
5. **CTA** — "Get Started Today — Sign up for a subscription and unlock unlimited inference, starting at just $15/month." (View Pricing button)
6. **Frequently Asked Questions** — 10 Q&A items:
   1. What is Arli AI?
   2. How can there be no limits?
   3. How are the response speeds?
   4. Do you keep logs of prompts and generation?
   5. How do you have so many text-gen models?
   6. What quantization do you use for the models?
   7. Can I use it with x frontend?
   8. Why use Arli AI API instead of self-hosting AI models?
   9. Where do I find the latest updates?
   10. What if I want to use a model that's not here?
7. **Footer** (observed on pricing page footer HTML): tagline "Unlimited. Zero-Log. Monthly Pricing.", "Follow Us" links, "© 2025-2026 Arli AI All Rights Reserved."

**Source:** https://www.arliai.com/ | https://www.arliai.com/pricing | https://huggingface.co/ArliAI | https://www.reddit.com/r/ArliAI/comments/1ese4y3/why_i_created_arli_ai/
