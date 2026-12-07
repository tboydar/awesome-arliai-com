# Arli AI — Ecosystem

> Research date: 2026-12-07
> Source: https://www.reddit.com/r/ArliAI/ (front page), https://www.reddit.com/r/ArliAI/about/, https://www.reddit.com/r/ArliAI/comments/1ese4y3/why_i_created_arli_ai/, https://openrouter.ai/arliai, https://openrouter.ai/arliai/qwq-32b-arliai-rpr-v1, https://openrouter.ai/api/v1/models, https://huggingface.co/ArliAI, plus Reddit posts surfaced via web search (individual URLs noted inline)

## Official Subreddit: r/ArliAI

As rendered on 2026-12-07:

- **Identity**: "The official Subreddit of ArliAI.com, Unrestricted and Zero-log AI Inference Platform" (description shown in search results for the sub).
- **Created**: Jul 31, 2024 (the About page renders "Created Jul 31, 2024 — 2 years ago").
- **Size**: the About page rendered "227" and "8" in the community-stats position, i.e. roughly **227 members, 8 online** at research time. (The front-page render a few minutes earlier showed "103 / 0" in the same slot, so the count should be treated as approximate.) Type: Public — "Anyone can view, post, and comment to this community".
- **Rules** (4): Off-Topic Posts ("Posts must be directly related to AI/LLMs or Arli AI services"); Low Effort Posts; Self-Promotion ("We encourage promotion of your projects or products that use Arli AI services!"); Reddit's Content Policy.
- **Sidebar shortcuts**: Arli AI "Unlimited Generations!", Chat Interface, Available Models, Pricing Tiers, Quick Start, Docs, Contact Us, Huggingface, Discord.
- **Community highlights** (pinned): "Arli AI now has Llama 3.3 70B Instruct and are the first to running the finetuned models!"; "Arli AI API now supports DRY Sampler!"; "Arli AI API now supports XTC Sampler!"; "Unlimited generations and Zero-log LLM API Platform at ArliAI.com!".
- **Recent posts observed**: "Connect your Arli AI account to Duren AI and you can get a PLUS tier account!" (Announcement, by u/Arli_AI); "Qwen3-235B-Instruct-2507 Upgraded to 128K (131072) tokens!" (Announcement, by u/Arli_AI); a user question "Is there any way to use Arli with Chub.ai yet?" noting they used ArliAI via SillyTavern.
- The official account **u/Arli_AI** posts the announcements.

**Source:** https://www.reddit.com/r/ArliAI/ | https://www.reddit.com/r/ArliAI/about/

## Founder's Launch Post ("Why I created Arli AI")

From the pinned-founder post (r/ArliAI, post 1ese4y3): the founder previously worked on an LLM API platform and "parted ways with that project... because of disagreements on how to run the service" — specifically being "strong-armed into rate-limiting by requests/day and requests/minute". Arli AI's answer: no per-request/token limits, only a parallel-request limit ("since that actually made it easier for me to allocate GPU resources to"), a true zero-log policy ("I don't even buffer requests in the Arli AI API routing server"), and a large model catalog. The post offers contact@arliai.com for questions.

**Source:** https://www.reddit.com/r/ArliAI/comments/1ese4y3/why_i_created_arli_ai/

## Community Reception (sampled via web search)

The following are snippets returned by web search on the research date (searches were rate-limited after one pass, so sampling is shallow):

- An r/ArliAI user: "I've been really enjoying Arli — the combination of unlimited usage and a zero-log policy is hard to find anywhere else. I mainly use it as a..." (post URL: https://www.reddit.com/r/ArliAI/ — snippet via search; full post not fetched).
- r/LocalLLaMA thread "The most objectively correct way to abliterate so far" about **ArliAI/GLM-4.5-Air-Derestricted**: "The resulting model is insanely good. It also improved like 20% on the subset of GSM8K and MMLU questions I've tested it on so far." (https://www.reddit.com/r/LocalLLaMA/comments/1p5epot/ — snippet via search).
- r/LocalLLaMA thread "Yes it is possible to uncensor gpt-oss-20b" about **ArliAI/gpt-oss-20b-Derestricted**: "The model now can respond to questions that OpenAI never would have approved of answering (lol!)." (https://www.reddit.com/r/LocalLLaMA/comments/1p81k2z/ — snippet via search).
- r/SillyTavernAI has at least one support thread, "Arli ai Help" (https://www.reddit.com/r/SillyTavernAI/comments/1j68uwg/arli_ai_help/ — snippet via search), indicating usage from the SillyTavern roleplay community.
- The launch was also cross-posted to r/ArtificialInteligence: "Unlimited generations and Zero-log LLM API Platform at ArliAI.com!" — "We offer unlimited generations and a true zero-log policy. Arli AI does not rate-limit based on tokens or requests being sent." (https://www.reddit.com/r/ArtificialInteligence/comments/1eseg6a/ — snippet via search).

No third-party review sites (blogs, ranking sites) appeared in the search results on the research date.

## OpenRouter Integration

- Provider page https://openrouter.ai/arliai: "Access 1 Arliai model through the OpenRouter unified API including QwQ 32B RpR v1."
- The single listed model is **ArliAI: QwQ 32B RpR v1** (`arliai/qwq-32b-arliai-rpr-v1`), released Apr 13, 2025, knowledge cutoff Jun 2024, context 33K ("QwQ 32B RpR v1 has a 32,768 token context window"). Its OpenRouter description: "a 32B parameter model fine-tuned from Qwen/QwQ-32B using a curated creative writing and roleplay dataset originally developed for the RPMax series... trained using RS-QLORA+ on 8K sequence lengths and supports up to 128K context windows (with practical performance around 32K). It is optimized for creative roleplay and dialogue generation..."
- **Status**: the model page states "**Not currently available** — No provider has served this model since January 4, 2026." Consistent with this, the OpenRouter public API model listing fetched on 2026-12-07 (464 models) contained **zero** entries matching "arliai"/"rpr".
- Per-token pricing on OpenRouter: [UNAVAILABLE on 2026-12-07] — the current page shows no pricing because the model is unserved.

**Source:** https://openrouter.ai/arliai | https://openrouter.ai/arliai/qwq-32b-arliai-rpr-v1 | https://openrouter.ai/api/v1/models

## Hugging Face Organization: ArliAI

As rendered on 2026-12-07 at https://huggingface.co/ArliAI:

- **Verified company org**, 807 followers, 1 visible team member (Owen Arliawan, "OwenArli"), org email domain arliai.com, 78 models, 1 Space, 0 datasets. AI & ML interests: "AI Inference and Finetuning Experiments".
- **Org card**: "ArliAI.com — Serving unlimited Text Gen and Image Gen with Zero-Log Privacy. Ask questions in our subreddit r/ArliAI or in our Arli AI Discord [discord.gg/t75KbPgwhk]. Our model training efforts are directly funded by the subscribers of our service!"
- **Collections** (5):
  - **RpRMax-v1** — "Thinking-trained RP specialized models": ArliAI/Qwen3.5-122B-RpRMax-v1, Qwen3.5-27B-RpRMax-v1, Qwen3.5-9B-RpRMax-v1, Qwen3.5-4B-RpRMax-v1 (Apr 2026, tagged image-text-to-text).
  - **Derestricted** — "Models abliterated using Norm-Preserving Biprojected Abliteration": ArliAI/Qwen3.5-27B-Derestricted, ArliAI/Qwen3.5-35B-A3B-Derestricted, ArliAI/GLM-4.6-Derestricted-v3 (183 likes, 1,611 downloads, Mar 2026), ArliAI/GLM-4.6-REAP-268B-A32B-Derestricted.
  - **RpR Models** — "RpR (RolePlay with Reasoning) models which are built on RPMax datasets with properly trained multi-turn reasoning": DS-R1-Distill-70B-ArliAI-RpR-v4-Large, QwQ-32B-ArliAI-RpR-v4, Qwen3-30B-A3B-ArliAI-RpR-v4-Fast, DS-R1-Qwen3-8B-ArliAI-RpR-v4-Small (Jun 2025).
  - **RPMax v1 Models** — "RPMax series of models with higher creativity and reduced repetition for 'classic' RP chats": Llama-3.1-70B/8B-ArliAI-RPMax-v1.3, Qwen2.5-32B-ArliAI-RPMax-v1.3, Mistral-Nemo-12B-ArliAI-RPMax-v1.3 (Dec 2024).
  - **Powered by ArliAI** — "Models created by creators with the help of ArliAI": models by AuriAetherwiing (G4-31B-Musica-v1 etc.) and allura-org (GLM4-32B-Neon-v2).
- **Recent model activity** (last modified dates as rendered): quantization exports ArliAI/Mistral-Medium-3.5-128B-GPTQ-Int8 and ArliAI/Mistral-Medium-3.5-128B-INT8-W8A8-Dynamic (Apr 30, 2026), ArliAI/Qwen3.5-27B-Thinkmaker (Apr 28, 2026), plus the RpRMax and Derestricted releases above.

This confirms the "Derestricted" branding seen on the arliai.com homepage (example model "GLM-4.6-Derestricted") maps to ArliAI's own open-weight releases on Hugging Face.

**Source:** https://huggingface.co/ArliAI

## Other Ecosystem Ties

- **Duren AI**: an r/ArliAI announcement promoted connecting an Arli AI account to Duren AI in exchange for a PLUS-tier account ("Connect your Arli AI account to Duren AI and you can get a PLUS tier account!", posted by u/Arli_AI). DurenAI is also named on the arliai.com homepage as a compatible RP frontend.
- **Discord**: discord.gg/t75KbPgwhk (invite link as published in the ArliAI Hugging Face org card); the contact page names Discord as the primary support channel.
- Reddit community questions mention integration attempts with **Chub.ai**; the homepage's compatible-frontend list (Sillytavern, DurenAI, Wyvern, JanitorAI, RisuAI) does not include Chub.ai.

**Source:** https://www.reddit.com/r/ArliAI/ | https://huggingface.co/ArliAI | https://www.arliai.com/contact
