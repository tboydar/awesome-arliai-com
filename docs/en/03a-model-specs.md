# Arli AI Text-Model Specs (from public API)

> Research date: 2026-12-08
> Source: https://api.arliai.com/model/all (public, key-free endpoint) — fills the per-model detail gap left by client-side rendering on https://www.arliai.com/models/textgen-models

All 151 hosted text models. "Method" = creationMethod reported by the API. TTFT/usage are 24h averages as of the research date and change constantly — treat them as indicative only.

| Model | Group | Class | Params | Context | Quant | Method | Prompt | HF link |
|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4.1-Flash-1017 | DeepSeek-V4.1-Flash-1017 | DeepSeek-V4.1-Flash | 552B | 524288 | FP8-FP4 Native | Release Model | DeepSeek | [link](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) |
| GLM-4.6-Derestricted-v5 | GLM-4.6-Derestricted | GLM-4.6-Derestricted | 355B | 202752 | INT8-INT4 Mixed | Surgical | GLM4 | [link](https://huggingface.co/ArliAI/GLM-4.6-Derestricted) |
| GLM-4.7 | GLM-4.7 | GLM-4.7 | 355B | 202752 | INT8-INT4 Mixed | Release Model | GLM4 | [link](https://huggingface.co/zai-org/GLM-4.7) |
| Gemma-4-31B-Adetayo | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/cyboghostginx/gemma-4-31B-it-Adetayo) |
| Gemma-4-31B-Agares-v1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/DarkArtsForge/Agares-31B-v1) |
| Gemma-4-31B-Animus-V14.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/Darkhn/Gemma-4-31B-Animus-V14.1-FFT) |
| Gemma-4-31B-Anthology | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/MRockatansky/gemma-4-31B-anthology) |
| Gemma-4-31B-Artemis-31B-v1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/TheDrummer/Artemis-31B-v1) |
| Gemma-4-31B-Artemis-31B-v1.2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/TheDrummer/Artemis-31B-v1.2) |
| Gemma-4-31B-Artemis-v1.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/TheDrummer/Artemis-31B-v1.1) |
| Gemma-4-31B-Artoma-Lexicon | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Casual-Autopsy/Artoma-Lexicon-31B) |
| Gemma-4-31B-AssGuard | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-AssGuard-31B) |
| Gemma-4-31B-Aura-4o-Rebirth-Merged | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/SevenOfNine/Aura-4o-Rebirth-Gemma-4-31B-Merged) |
| Gemma-4-31B-Aura-Large-v1.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/UncannyEcho/Aura-Large-v1.1-BF16) |
| Gemma-4-31B-Claude-4.6-Opus-Reasoning-Distilled | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/EganAI/gemma-4-31B-Claude-4.6-Opus-Reasoning-Distilled) |
| Gemma-4-31B-Claude-Opus-Distill-v2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/TeichAI/gemma-4-31B-it-Claude-Opus-Distill-v2) |
| Gemma-4-31B-Cognitive-Unshackled | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/aifeifei798/Gemma-4-31B-Cognitive-Unshackled) |
| Gemma-4-31B-Colk-RP-v03 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/AtelierElula/colk-rp-v03) |
| Gemma-4-31B-Confetti | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r32 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/BirdToast/gemma4-31b-confetti-adapter) |
| Gemma-4-31B-Copywriter | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/akwin123/copywriter-gemma4-31b) |
| Gemma-4-31B-Dark-Craving-v3.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Dark-Craving-31B-v3.0) |
| Gemma-4-31B-Dark-Gemistry | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Dark-Gemistry-31B) |
| Gemma-4-31B-Dark-Orthia-31B | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Dark-Orthia-31B) |
| Gemma-4-31B-Dark-Orthia-Untied-31B | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Dark-Orthia-Untied-31B) |
| Gemma-4-31B-Dark-Thoughts | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-Dark-Thoughts-31B) |
| Gemma-4-31B-Dark-Thoughts-V2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-Dark-Thoughts-V2-31B) |
| Gemma-4-31B-DarkIdol | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/aifeifei798/DarkIdol-Gemma-4-31B-it) |
| Gemma-4-31B-Darwin-Frankenstein-Ghoul | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/AhmedSalah777/Darwin-Frankenstein-31B-Ghoul) |
| Gemma-4-31B-Darwin-Opus | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/FINAL-Bench/Darwin-31B-Opus) |
| Gemma-4-31B-Derestricted | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Surgical | Gemma4 | [link](https://huggingface.co/ArliAI/GLM-4.6-Derestricted) |
| Gemma-4-31B-Dusky-Rose | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Dusky-Rose-31B) |
| Gemma-4-31B-Eon-Blossom | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Eon-Blossom-31B) |
| Gemma-4-31B-Eon-Blossom-V2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Eon-Blossom-V2-31B) |
| Gemma-4-31B-Equinox | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/LatitudeGames/Equinox-31B) |
| Gemma-4-31B-Fable-5-Agent-Distill | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/autotrust/gemma4-31B-Fable-5-Distilled) |
| Gemma-4-31B-Fabled | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/Lambent/Fabled-Gemma4-31B) |
| Gemma-4-31B-Garnet | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ConicCat/Gemma4-Garnet-31B) |
| Gemma-4-31B-GarnetV2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ConicCat/Gemma4-GarnetV2-31B) |
| Gemma-4-31B-GarnetV3 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ConicCat/Gemma4-GarnetV3-31B) |
| Gemma-4-31B-Gembrain | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Gembrain-31B) |
| Gemma-4-31B-Gembrain-X-Core | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Gembrain-X-Core-31B) |
| Gemma-4-31B-Gembrain-uncensored-heretic | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/llmfan46/Gemma-4-Gembrain-31B-it-uncensored-heretic) |
| Gemma-4-31B-Gemopus | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/Jackrong/Gemopus-4-31B-it) |
| Gemma-4-31B-Gemsicle | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Blazed-Forge/Gemma-4-Gemsicle-31B) |
| Gemma-4-31B-Giftige-Blume-v1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Blazed-Forge/Gemma-4-Giftige-Blume-31B-v1) |
| Gemma-4-31B-Giftige-Blume-v2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Giftige-Blume-31B-v2) |
| Gemma-4-31B-Glamour | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/nbeerbower/Gemma4-Glamour-31B) |
| Gemma-4-31B-Glimmer-RP-v0.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/BirdToast/Gemma-4-31B-glimmer-rp-v0.1) |
| Gemma-4-31B-Glimmering-Citrus | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Vortex5/Glimmering-Citrus-31B) |
| Gemma-4-31B-Glistening-Gem-v1.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/sophosympatheia/Glistening-Gem-31B-v1.0) |
| Gemma-4-31B-Glistening-Gem-v2.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/sophosympatheia/Glistening-Gem-31B-v2.1) |
| Gemma-4-31B-Grand-Horror-X-INTENSE-HERETIC-UNCENSORED-Thinking | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/DavidAU/gemma-4-31B-it-Grand-Horror-X-INTENSE-HERETIC-UNCENSORED-Thinking) |
| Gemma-4-31B-Gutenberg | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/nbeerbower/Gemma4-Gutenberg-31B) |
| Gemma-4-31B-Harmonia | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/virtuous7373/Gemma-4-Harmonia-31B) |
| Gemma-4-31B-Helios-Flare | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Vortex5/Helios-Flare-31B) |
| Gemma-4-31B-Humanlike-Chat | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/LessThanThreeAI/Gemma-4-31B-Humanlike-Chat) |
| Gemma-4-31B-Isometry-Fabled-Persona | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/maldv/Gemma-4-31B-Isometry-Fabled-Persona) |
| Gemma-4-31B-Isometry-RP | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/maldv/Gemma-4-31B-Isometry-RP) |
| Gemma-4-31B-K1-v5 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/win10/K1-31B-v5) |
| Gemma-4-31B-Larkspur-v0.5 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/trashpanda-org/gemma-4-31b-larkspur-v0.5) |
| Gemma-4-31B-Larkspur-v1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/trashpanda-org/gemma-4-31b-larkspur-v1) |
| Gemma-4-31B-Lexide | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/anchpop/lexide-gemma-4-31B-it) |
| Gemma-4-31B-Lilith-v1.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/darthcrawl/Lilith-31B-v1.0) |
| Gemma-4-31B-Loki-Scotoma-V2.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/CrucibleLab/Gemma-4-31B-Loki-Scotoma-V2.0-Swa-4096) |
| Gemma-4-31B-Love-Aligned | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/UnstableLlama/Love-Aligned-31B) |
| Gemma-4-31B-Lucent-Witch | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Lucent-Witch-31B) |
| Gemma-4-31B-Lucid-Shadow | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Lucid-Shadow-31B) |
| Gemma-4-31B-Lunar-Trace | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Lunar-Trace-31B) |
| Gemma-4-31B-LuneLight | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/zerofata/G4-LuneLight-31B) |
| Gemma-4-31B-LuneLight-v1.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/zerofata/G4-LuneLight-v1.1-31B) |
| Gemma-4-31B-Melinoe | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/bgg1996/Melinoe-Gemma4-31B-VL) |
| Gemma-4-31B-Melody1437 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Melody1437-31B) |
| Gemma-4-31B-Melody1437-v2.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Melody1437-31B-v2.0) |
| Gemma-4-31B-Mergemaxxed | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/MRockatansky/gemma-4-31B-Mergemaxxed) |
| Gemma-4-31B-Mero-Artemis-v0.3.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/sophosympatheia/Mero-Artemis-31B-v0.3.1) |
| Gemma-4-31B-MeroMero | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/zerofata/G4-MeroMero-31B) |
| Gemma-4-31B-MeroMero-v2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/zerofata/G4-MeroMero-v2-31B) |
| Gemma-4-31B-Monadize-v0.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/zoracapri/gemma-4-31B-Monadize-v0.1) |
| Gemma-4-31B-MoonGem | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-MoonGem-31B) |
| Gemma-4-31B-Musica-v1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/AuriAetherwiing/G4-31B-Musica-v1) |
| Gemma-4-31B-Novelist | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-Novelist-31B) |
| Gemma-4-31B-Novelist-Eclipse | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-Novelist-Eclipse-31B) |
| Gemma-4-31B-Omega-Arsenal-Final | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Omega-Arsenal-31B-Final) |
| Gemma-4-31B-Omega-Evolution-v4.0 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/ReadyArt/Omega-Evolution-31B-v4.0) |
| Gemma-4-31B-Ortenzya-The-Creative-Wordsmith-uncensored-heretic | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/llmfan46/gemma-4-Ortenzya-The-Creative-Wordsmith-31B-it-uncensored-heretic) |
| Gemma-4-31B-Orthia | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Gemma-4-Orthia-31B) |
| Gemma-4-31B-Pantheon-Reasoning-1.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/Gryphe/Pantheon-Reasoning-31B-1.1) |
| Gemma-4-31B-Prosopon | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Prosopon-31B) |
| Gemma-4-31B-Queen | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/aifeifei798/Gemma-4-Queen-31B-it) |
| Gemma-4-31B-Room-Tone | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Room-Tone-31B) |
| Gemma-4-31B-SDFT-Heretic-RP | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ilya626/gemma-4-31B-it-SDFT-Heretic-RP) |
| Gemma-4-31B-SDFT-Heretic-RP-1.2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Ilya626/gemma-4-31B-it-SDFT-Heretic-RP-1.2) |
| Gemma-4-31B-Scarlet-Shadow | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Vortex5/Scarlet-Shadow-31B) |
| Gemma-4-31B-Schattenblume | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Schattenblume-31B) |
| Gemma-4-31B-Scotoma | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/ReadyArt/gemma-4-31B-it-scotoma) |
| Gemma-4-31B-Scotoma-2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/gemma-4-31B-it-scotoma-2) |
| Gemma-4-31B-Serenity-v1.1 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/ReadyArt/Serenity-31B-v1.1) |
| Gemma-4-31B-Solar-Dawn | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Solar-Dawn-31B) |
| Gemma-4-31B-Sphinsikus-Chronist | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Blazed-Forge/Gemma-4-Sphinsikus-Chronist-31B) |
| Gemma-4-31B-Sphinsikus-Chronist-V2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Blazed-Forge/Gemma-4-Sphinsikus-Chronist-V2-31B) |
| Gemma-4-31B-Split | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Split-31B) |
| Gemma-4-31B-Split-Untied | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Blazed-Forge/Split-Untied-31B) |
| Gemma-4-31B-Spoomplesmaxx | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/aimeri/spoomplesmaxx-gemma4-31B) |
| Gemma-4-31B-Sprinkle | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/p-e-r-e-g-r-i-n-e/Sprinkle-Gemma-4-31B) |
| Gemma-4-31B-Sprinkle-Vanilla | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/p-e-r-e-g-r-i-n-e/Sprinkle-Vanilla-Gemma-4-31B) |
| Gemma-4-31B-Starless-Seraph | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Starless-Seraph-31B) |
| Gemma-4-31B-Starlight-Synthesis | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Starlight-Synthesis-31B) |
| Gemma-4-31B-Storymaxxed | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/MRockatansky/Gemma-4-31B-storymaxxed) |
| Gemma-4-31B-Storymaxxed2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/MRockatansky/Gemma-4-31B-storymaxxed2) |
| Gemma-4-31B-Storymaxxed3 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/MRockatansky/Gemma-4-31B-Storymaxxed3) |
| Gemma-4-31B-StyleTune | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Surgical | Gemma4 | [link](https://huggingface.co/Gryphe/Gemma-4-31B-StyleTune) |
| Gemma-4-31B-Swish-Final | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Swish-31B-Final) |
| Gemma-4-31B-The-DECKARD-HERETIC-UNCENSORED-Thinking | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/DavidAU/gemma-4-31B-it-The-DECKARD-HERETIC-UNCENSORED-Thinking) |
| Gemma-4-31B-The-Deckards-Brain | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/kabachuha/Gemma-4-The-Deckards-Brain-31B) |
| Gemma-4-31B-Twilight-Embrace-31B-r128-lora | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Twilight-Embrace-31B) |
| Gemma-4-31B-Twisted-Cyclone | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Cyclone-Labs/Twisted-Cyclone-31B) |
| Gemma-4-31B-Versipellis | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/Nimbz/Versipellis-31B) |
| Gemma-4-31B-Vesper-Nocturne | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/ReadyArt/Vesper-31B-Nocturne) |
| Gemma-4-31B-Wanabi | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/kawaimasa/Wanabi-Gemma4-31B) |
| Gemma-4-31B-Wicked-Stuff-Final | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Merge | Gemma4 | [link](https://huggingface.co/ReadyArt/Wicked-Stuff-31B-Final) |
| Gemma-4-31B-Wicked-Tutu-Final | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/ReadyArt/Wicked-Tutu-31B-Final) |
| Gemma-4-31B-Writers-V2 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/Ateron/Gemma-4-Writers-31B-V2) |
| Gemma-4-31B-it | Gemma-4-31B | Gemma-4-31B | 31B | 262144 | FP8 | Release Model | Gemma4 | [link](https://huggingface.co/google/gemma-4-31B-it) |
| Gemma-4-31B-m51Lab-NorskGemma4 | Gemma-4-31B | Gemma-4-31B - LoRA | 31B | 262144 | r128 on FP8 | Finetune | Gemma4 | [link](https://huggingface.co/dervig/m51Lab-NorskGemma4-31B) |
| MiMo-V2.6-Flash-MOPD | MiMo-V2.6 | MiMo-V2.6 | 310B | 524288 | FP8-FP4 Native | Release Model | MiMo | [link](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-MOPD) |
| Qwen3.8-27B | Qwen3.8-27B | Qwen3.8-27B | 27B | 262144 | INT8 | Release Model | Qwen3.5 | [link](https://huggingface.co/Qwen/Qwen3.8-27B) |
| Qwen3.8-27B-Dark-Scarlett-v2.0 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ReadyArt/Dark-Scarlett-27B-v2.0) |
| Qwen3.8-27B-DarkIdol-v1.1 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/aifeifei798/DarkIdol-Qwen3.8-27B-v1.1) |
| Qwen3.8-27B-Darker-Scarlett-v0.1 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ReadyArt/Darker-Scarlett-27B-v0.1) |
| Qwen3.8-27B-Derestricted | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Surgical | Qwen3.5 | [link](https://huggingface.co/ArliAI/GLM-4.6-Derestricted) |
| Qwen3.8-27B-Dominatrix | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Finetune | Qwen3.5 | [link](https://huggingface.co/allura-org/Qwen3.8-27B-Dominatrix) |
| Qwen3.8-27B-Fimi-2 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/nlpguy/Qwen3.8-27B-Fimi-2) |
| Qwen3.8-27B-Fimi-4 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/nlpguy/Qwen3.8-27B-Fimi-4) |
| Qwen3.8-27B-Heimdallr | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ReadyArt/Heimdallr-27B) |
| Qwen3.8-27B-Kimiko | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/nlpguy/Qwen3.8-27B-Kimiko) |
| Qwen3.8-27B-Kimiko-2 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/nlpguy/Qwen3.8-27B-Kimiko-2) |
| Qwen3.8-27B-Kiwen1.1 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/beyoru/Kiwen1.1-27B) |
| Qwen3.8-27B-Moxie | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/mijoko/Qwen3.8-27B-Moxie) |
| Qwen3.8-27B-Novelist1.0 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/Dxniz/Novelist1.0-27b) |
| Qwen3.8-27B-Omnimerge-v6 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ManniX-ITA/Qwen3.8-27B-Omnimerge-v6) |
| Qwen3.8-27B-Palimpsest | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/xero0000/Qwen3.8-27B-Palimpsest) |
| Qwen3.8-27B-Queen | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/aifeifei798/Qwen3.8-Queen-27B) |
| Qwen3.8-27B-Qwopus3.8-Flash | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/Jackrong/Qwopus3.8-27B-Flash) |
| Qwen3.8-27B-Serenity | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ReadyArt/Serenity-27B) |
| Qwen3.8-27B-Swift | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ukisai/Swift-Qwen3.8-27b) |
| Qwen3.8-27B-Synthia-4 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/migtissera/Synthia-4-27B) |
| Qwen3.8-27B-Yes-Man-uncensored | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/cloudbjorn/Qwen3.8-27B-Yes-Man-uncensored) |
| Qwen3.8-27B-Zwielicht | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/Nimbz/Zwielicht-27B) |
| Qwen3.8-27B-grug-27b-v2 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ProCreations/grug-27b-v2) |
| Qwen3.8-27B-grug-v1.1 | Qwen3.8-27B | Qwen3.8-27B - LoRA | 27B | 262144 | r128 on INT8 | Unknown | Qwen3.5 | [link](https://huggingface.co/ProCreations/grug-v1.1-qwen-3.8-27b) |
| Qwen3.8-Flash-Next | Qwen3.8-Flash-Next | Qwen3.8-Flash-Next | 180B | 262144 | FP8 Native | Release Model | Qwen3.5 | [link](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) |

**Source:** https://api.arliai.com/model/all
