> Research date: 2026-12-07
> Source: https://www.arliai.com/models/textgen-models , https://www.arliai.com/models/image-models , https://www.arliai.com/models/embedding-models , https://www.arliai.com/models/decision-models

# Arli AI Model Catalog

This document reconstructs the Arli AI model catalog from the four model listing pages. Counts and model names below are taken verbatim from each page's JSON-LD `ItemList` (schema.org), which the SSR HTML embeds; page UI text is quoted as it appears.

**Important snapshot limitation:** the model *cards* (per-model context size, parameter count, status, leaderboard rank, busy indicator, ratings) are rendered client-side from a data fetch. The pre-rendered HTML shows the counters as `0 / 0 models` with every filter count at `0`, so no per-model numeric values were recoverable on 2026-12-07. Only the full model name lists, filter/sort taxonomy, and page descriptions are reproduced here.

> [UNAVAILABLE on 2026-12-07] Per-model tables (context size, parameters, release date, popularity, ratings, status/rank/busy state) — client-rendered, not present in the snapshot.

## Catalog overview

| Category | Page | Models listed | Page description (verbatim) |
|---|---|---|---|
| Text generation | `/models/textgen-models` | 151 | "Browse text generation models on Arli AI, including context sizes, parameters, the live leaderboard, latency and performance data." (meta description) |
| Image generation | `/models/image-models` | 87 | "Image Generation Models" (page H1; no long description in snapshot) |
| Embedding | `/models/embedding-models` | 1 | "Dedicated embedding models for semantic search, clustering, classification, and RAG. Send up to 20 inputs per request." |
| Decision | `/models/decision-models` | 0 | "Structured decision models for choice, yes/no, and ordered-score questions. Ask up to 64 questions about one state in a single request." |
| **Total** | | **239** | |

Each page has a three-tab sub-navigation (textgen page links): `All Models` (`?tab=models`), `Leaderboard` (`?tab=ranking`), `Speed & Usage` (`?tab=performance`). Text/image/embedding/decision also appear as separate entries in the main nav under "Models", alongside `LLM Leaderboard` and `API Performance`.

The textgen page carries a banner note: **"NOTE: LoRA models may behave differently to the full model weights."**

**Source:** https://www.arliai.com/models/textgen-models , https://www.arliai.com/models/image-models , https://www.arliai.com/models/embedding-models , https://www.arliai.com/models/decision-models

## Text generation models (151)

Base-family breakdown of the 151 listed names:

| Base family | Count | Share |
|---|---|---|
| `Gemma-4-31B*` | 121 | ~80% |
| `Qwen3.8-27B*` | 25 | ~17% |
| `GLM-4.6-Derestricted-v5`, `GLM-4.7` | 2 | |
| `DeepSeek-V4.1-Flash-1017` | 1 | |
| `MiMo-V2.6-Flash-MOPD` | 1 | |
| `Qwen3.8-Flash-Next` | 1 | |
| **Total** | **151** | |

Filter taxonomy on the page (labels and option values verbatim):

- **Model Class** (options rendered client-side; not in snapshot)
- **Model Type**: `Base` / `LoRA` (counts shown as 0 in snapshot)
- **Rating**: Metric — `Any metric, Overall (overall), Prose (prose), Intelligence (intelligence), Knowledge (knowledge), Instruction Following (instructionFollowing), Coding (coding), Steerability (steerability)`; Minimum rating — `Any rating, 3.0+ (3), 3.5+ (3.5), 4.0+ (4), 4.5+ (4.5)`
- **Capability**: `Reasoning`, `Vision`
- **Parameter Count**: `8B - 31B`, `32B - 300B`, `301B+`
- **Context Size**: `Under 8K`, `8K - 32K`, `32K - 128K`, `128K - 256K`, `256K+`, `Unknown`
- **Release Recency**: `Last 30 days`, `Last 90 days`, `Last 6 months`, `Last 1 year`
- **Popularity**: `Under 1M tokens (7D)`, `1M - 10M tokens (7D)`, `11M - 100M tokens (7D)`, `101M - 1B tokens (7D)`, `1B+ tokens (7D)`
- **Availability**: `Online only`

Sort options: `Most popular (popular)`, `Top rated (rating)`, `Top rated: Prose / Intelligence / Knowledge / Instruction Following / Coding / Steerability`, `Newest (newest)`, `Largest context (context)`, `Name (A-Z) (name)`.

### Full A–Z list (as rendered under "All models A–Z")

| # | Model | Page path |
|---|---|---|
| 1 | DeepSeek-V4.1-Flash-1017 | `/models/textgen-models/DeepSeek-V4.1-Flash-1017` |
| 2 | Gemma-4-31B-Adetayo | `/models/textgen-models/Gemma-4-31B-Adetayo` |
| 3 | Gemma-4-31B-Agares-v1 | `/models/textgen-models/Gemma-4-31B-Agares-v1` |
| 4 | Gemma-4-31B-Animus-V14.1 | `/models/textgen-models/Gemma-4-31B-Animus-V14.1` |
| 5 | Gemma-4-31B-Anthology | `/models/textgen-models/Gemma-4-31B-Anthology` |
| 6 | Gemma-4-31B-Artemis-31B-v1 | `/models/textgen-models/Gemma-4-31B-Artemis-31B-v1` |
| 7 | Gemma-4-31B-Artemis-31B-v1.2 | `/models/textgen-models/Gemma-4-31B-Artemis-31B-v1.2` |
| 8 | Gemma-4-31B-Artemis-v1.1 | `/models/textgen-models/Gemma-4-31B-Artemis-v1.1` |
| 9 | Gemma-4-31B-Artoma-Lexicon | `/models/textgen-models/Gemma-4-31B-Artoma-Lexicon` |
| 10 | Gemma-4-31B-AssGuard | `/models/textgen-models/Gemma-4-31B-AssGuard` |
| 11 | Gemma-4-31B-Aura-4o-Rebirth-Merged | `/models/textgen-models/Gemma-4-31B-Aura-4o-Rebirth-Merged` |
| 12 | Gemma-4-31B-Aura-Large-v1.1 | `/models/textgen-models/Gemma-4-31B-Aura-Large-v1.1` |
| 13 | Gemma-4-31B-Claude-4.6-Opus-Reasoning-Distilled | `/models/textgen-models/Gemma-4-31B-Claude-4.6-Opus-Reasoning-Distilled` |
| 14 | Gemma-4-31B-Claude-Opus-Distill-v2 | `/models/textgen-models/Gemma-4-31B-Claude-Opus-Distill-v2` |
| 15 | Gemma-4-31B-Cognitive-Unshackled | `/models/textgen-models/Gemma-4-31B-Cognitive-Unshackled` |
| 16 | Gemma-4-31B-Colk-RP-v03 | `/models/textgen-models/Gemma-4-31B-Colk-RP-v03` |
| 17 | Gemma-4-31B-Confetti | `/models/textgen-models/Gemma-4-31B-Confetti` |
| 18 | Gemma-4-31B-Copywriter | `/models/textgen-models/Gemma-4-31B-Copywriter` |
| 19 | Gemma-4-31B-Dark-Craving-v3.0 | `/models/textgen-models/Gemma-4-31B-Dark-Craving-v3.0` |
| 20 | Gemma-4-31B-Dark-Gemistry | `/models/textgen-models/Gemma-4-31B-Dark-Gemistry` |
| 21 | Gemma-4-31B-Dark-Orthia-31B | `/models/textgen-models/Gemma-4-31B-Dark-Orthia-31B` |
| 22 | Gemma-4-31B-Dark-Orthia-Untied-31B | `/models/textgen-models/Gemma-4-31B-Dark-Orthia-Untied-31B` |
| 23 | Gemma-4-31B-Dark-Thoughts | `/models/textgen-models/Gemma-4-31B-Dark-Thoughts` |
| 24 | Gemma-4-31B-Dark-Thoughts-V2 | `/models/textgen-models/Gemma-4-31B-Dark-Thoughts-V2` |
| 25 | Gemma-4-31B-DarkIdol | `/models/textgen-models/Gemma-4-31B-DarkIdol` |
| 26 | Gemma-4-31B-Darwin-Frankenstein-Ghoul | `/models/textgen-models/Gemma-4-31B-Darwin-Frankenstein-Ghoul` |
| 27 | Gemma-4-31B-Darwin-Opus | `/models/textgen-models/Gemma-4-31B-Darwin-Opus` |
| 28 | Gemma-4-31B-Derestricted | `/models/textgen-models/Gemma-4-31B-Derestricted` |
| 29 | Gemma-4-31B-Dusky-Rose | `/models/textgen-models/Gemma-4-31B-Dusky-Rose` |
| 30 | Gemma-4-31B-Eon-Blossom | `/models/textgen-models/Gemma-4-31B-Eon-Blossom` |
| 31 | Gemma-4-31B-Eon-Blossom-V2 | `/models/textgen-models/Gemma-4-31B-Eon-Blossom-V2` |
| 32 | Gemma-4-31B-Equinox | `/models/textgen-models/Gemma-4-31B-Equinox` |
| 33 | Gemma-4-31B-Fable-5-Agent-Distill | `/models/textgen-models/Gemma-4-31B-Fable-5-Agent-Distill` |
| 34 | Gemma-4-31B-Fabled | `/models/textgen-models/Gemma-4-31B-Fabled` |
| 35 | Gemma-4-31B-Garnet | `/models/textgen-models/Gemma-4-31B-Garnet` |
| 36 | Gemma-4-31B-GarnetV2 | `/models/textgen-models/Gemma-4-31B-GarnetV2` |
| 37 | Gemma-4-31B-GarnetV3 | `/models/textgen-models/Gemma-4-31B-GarnetV3` |
| 38 | Gemma-4-31B-Gembrain | `/models/textgen-models/Gemma-4-31B-Gembrain` |
| 39 | Gemma-4-31B-Gembrain-uncensored-heretic | `/models/textgen-models/Gemma-4-31B-Gembrain-uncensored-heretic` |
| 40 | Gemma-4-31B-Gembrain-X-Core | `/models/textgen-models/Gemma-4-31B-Gembrain-X-Core` |
| 41 | Gemma-4-31B-Gemopus | `/models/textgen-models/Gemma-4-31B-Gemopus` |
| 42 | Gemma-4-31B-Gemsicle | `/models/textgen-models/Gemma-4-31B-Gemsicle` |
| 43 | Gemma-4-31B-Giftige-Blume-v1 | `/models/textgen-models/Gemma-4-31B-Giftige-Blume-v1` |
| 44 | Gemma-4-31B-Giftige-Blume-v2 | `/models/textgen-models/Gemma-4-31B-Giftige-Blume-v2` |
| 45 | Gemma-4-31B-Glamour | `/models/textgen-models/Gemma-4-31B-Glamour` |
| 46 | Gemma-4-31B-Glimmer-RP-v0.1 | `/models/textgen-models/Gemma-4-31B-Glimmer-RP-v0.1` |
| 47 | Gemma-4-31B-Glimmering-Citrus | `/models/textgen-models/Gemma-4-31B-Glimmering-Citrus` |
| 48 | Gemma-4-31B-Glistening-Gem-v1.0 | `/models/textgen-models/Gemma-4-31B-Glistening-Gem-v1.0` |
| 49 | Gemma-4-31B-Glistening-Gem-v2.1 | `/models/textgen-models/Gemma-4-31B-Glistening-Gem-v2.1` |
| 50 | Gemma-4-31B-Grand-Horror-X-INTENSE-HERETIC-UNCENSORED-Thinking | `/models/textgen-models/Gemma-4-31B-Grand-Horror-X-INTENSE-HERETIC-UNCENSORED-Thinking` |
| 51 | Gemma-4-31B-Gutenberg | `/models/textgen-models/Gemma-4-31B-Gutenberg` |
| 52 | Gemma-4-31B-Harmonia | `/models/textgen-models/Gemma-4-31B-Harmonia` |
| 53 | Gemma-4-31B-Helios-Flare | `/models/textgen-models/Gemma-4-31B-Helios-Flare` |
| 54 | Gemma-4-31B-Humanlike-Chat | `/models/textgen-models/Gemma-4-31B-Humanlike-Chat` |
| 55 | Gemma-4-31B-Isometry-Fabled-Persona | `/models/textgen-models/Gemma-4-31B-Isometry-Fabled-Persona` |
| 56 | Gemma-4-31B-Isometry-RP | `/models/textgen-models/Gemma-4-31B-Isometry-RP` |
| 57 | Gemma-4-31B-it | `/models/textgen-models/Gemma-4-31B-it` |
| 58 | Gemma-4-31B-K1-v5 | `/models/textgen-models/Gemma-4-31B-K1-v5` |
| 59 | Gemma-4-31B-Larkspur-v0.5 | `/models/textgen-models/Gemma-4-31B-Larkspur-v0.5` |
| 60 | Gemma-4-31B-Larkspur-v1 | `/models/textgen-models/Gemma-4-31B-Larkspur-v1` |
| 61 | Gemma-4-31B-Lexide | `/models/textgen-models/Gemma-4-31B-Lexide` |
| 62 | Gemma-4-31B-Lilith-v1.0 | `/models/textgen-models/Gemma-4-31B-Lilith-v1.0` |
| 63 | Gemma-4-31B-Loki-Scotoma-V2.0 | `/models/textgen-models/Gemma-4-31B-Loki-Scotoma-V2.0` |
| 64 | Gemma-4-31B-Love-Aligned | `/models/textgen-models/Gemma-4-31B-Love-Aligned` |
| 65 | Gemma-4-31B-Lucent-Witch | `/models/textgen-models/Gemma-4-31B-Lucent-Witch` |
| 66 | Gemma-4-31B-Lucid-Shadow | `/models/textgen-models/Gemma-4-31B-Lucid-Shadow` |
| 67 | Gemma-4-31B-Lunar-Trace | `/models/textgen-models/Gemma-4-31B-Lunar-Trace` |
| 68 | Gemma-4-31B-LuneLight | `/models/textgen-models/Gemma-4-31B-LuneLight` |
| 69 | Gemma-4-31B-LuneLight-v1.1 | `/models/textgen-models/Gemma-4-31B-LuneLight-v1.1` |
| 70 | Gemma-4-31B-m51Lab-NorskGemma4 | `/models/textgen-models/Gemma-4-31B-m51Lab-NorskGemma4` |
| 71 | Gemma-4-31B-Melinoe | `/models/textgen-models/Gemma-4-31B-Melinoe` |
| 72 | Gemma-4-31B-Melody1437 | `/models/textgen-models/Gemma-4-31B-Melody1437` |
| 73 | Gemma-4-31B-Melody1437-v2.0 | `/models/textgen-models/Gemma-4-31B-Melody1437-v2.0` |
| 74 | Gemma-4-31B-Mergemaxxed | `/models/textgen-models/Gemma-4-31B-Mergemaxxed` |
| 75 | Gemma-4-31B-Mero-Artemis-v0.3.1 | `/models/textgen-models/Gemma-4-31B-Mero-Artemis-v0.3.1` |
| 76 | Gemma-4-31B-MeroMero | `/models/textgen-models/Gemma-4-31B-MeroMero` |
| 77 | Gemma-4-31B-MeroMero-v2 | `/models/textgen-models/Gemma-4-31B-MeroMero-v2` |
| 78 | Gemma-4-31B-Monadize-v0.1 | `/models/textgen-models/Gemma-4-31B-Monadize-v0.1` |
| 79 | Gemma-4-31B-MoonGem | `/models/textgen-models/Gemma-4-31B-MoonGem` |
| 80 | Gemma-4-31B-Musica-v1 | `/models/textgen-models/Gemma-4-31B-Musica-v1` |
| 81 | Gemma-4-31B-Novelist | `/models/textgen-models/Gemma-4-31B-Novelist` |
| 82 | Gemma-4-31B-Novelist-Eclipse | `/models/textgen-models/Gemma-4-31B-Novelist-Eclipse` |
| 83 | Gemma-4-31B-Omega-Arsenal-Final | `/models/textgen-models/Gemma-4-31B-Omega-Arsenal-Final` |
| 84 | Gemma-4-31B-Omega-Evolution-v4.0 | `/models/textgen-models/Gemma-4-31B-Omega-Evolution-v4.0` |
| 85 | Gemma-4-31B-Ortenzya-The-Creative-Wordsmith-uncensored-heretic | `/models/textgen-models/Gemma-4-31B-Ortenzya-The-Creative-Wordsmith-uncensored-heretic` |
| 86 | Gemma-4-31B-Orthia | `/models/textgen-models/Gemma-4-31B-Orthia` |
| 87 | Gemma-4-31B-Pantheon-Reasoning-1.1 | `/models/textgen-models/Gemma-4-31B-Pantheon-Reasoning-1.1` |
| 88 | Gemma-4-31B-Prosopon | `/models/textgen-models/Gemma-4-31B-Prosopon` |
| 89 | Gemma-4-31B-Queen | `/models/textgen-models/Gemma-4-31B-Queen` |
| 90 | Gemma-4-31B-Room-Tone | `/models/textgen-models/Gemma-4-31B-Room-Tone` |
| 91 | Gemma-4-31B-Scarlet-Shadow | `/models/textgen-models/Gemma-4-31B-Scarlet-Shadow` |
| 92 | Gemma-4-31B-Schattenblume | `/models/textgen-models/Gemma-4-31B-Schattenblume` |
| 93 | Gemma-4-31B-Scotoma | `/models/textgen-models/Gemma-4-31B-Scotoma` |
| 94 | Gemma-4-31B-Scotoma-2 | `/models/textgen-models/Gemma-4-31B-Scotoma-2` |
| 95 | Gemma-4-31B-SDFT-Heretic-RP | `/models/textgen-models/Gemma-4-31B-SDFT-Heretic-RP` |
| 96 | Gemma-4-31B-SDFT-Heretic-RP-1.2 | `/models/textgen-models/Gemma-4-31B-SDFT-Heretic-RP-1.2` |
| 97 | Gemma-4-31B-Serenity-v1.1 | `/models/textgen-models/Gemma-4-31B-Serenity-v1.1` |
| 98 | Gemma-4-31B-Solar-Dawn | `/models/textgen-models/Gemma-4-31B-Solar-Dawn` |
| 99 | Gemma-4-31B-Sphinsikus-Chronist | `/models/textgen-models/Gemma-4-31B-Sphinsikus-Chronist` |
| 100 | Gemma-4-31B-Sphinsikus-Chronist-V2 | `/models/textgen-models/Gemma-4-31B-Sphinsikus-Chronist-V2` |
| 101 | Gemma-4-31B-Split | `/models/textgen-models/Gemma-4-31B-Split` |
| 102 | Gemma-4-31B-Split-Untied | `/models/textgen-models/Gemma-4-31B-Split-Untied` |
| 103 | Gemma-4-31B-Spoomplesmaxx | `/models/textgen-models/Gemma-4-31B-Spoomplesmaxx` |
| 104 | Gemma-4-31B-Sprinkle | `/models/textgen-models/Gemma-4-31B-Sprinkle` |
| 105 | Gemma-4-31B-Sprinkle-Vanilla | `/models/textgen-models/Gemma-4-31B-Sprinkle-Vanilla` |
| 106 | Gemma-4-31B-Starless-Seraph | `/models/textgen-models/Gemma-4-31B-Starless-Seraph` |
| 107 | Gemma-4-31B-Starlight-Synthesis | `/models/textgen-models/Gemma-4-31B-Starlight-Synthesis` |
| 108 | Gemma-4-31B-Storymaxxed | `/models/textgen-models/Gemma-4-31B-Storymaxxed` |
| 109 | Gemma-4-31B-Storymaxxed2 | `/models/textgen-models/Gemma-4-31B-Storymaxxed2` |
| 110 | Gemma-4-31B-Storymaxxed3 | `/models/textgen-models/Gemma-4-31B-Storymaxxed3` |
| 111 | Gemma-4-31B-StyleTune | `/models/textgen-models/Gemma-4-31B-StyleTune` |
| 112 | Gemma-4-31B-Swish-Final | `/models/textgen-models/Gemma-4-31B-Swish-Final` |
| 113 | Gemma-4-31B-The-DECKARD-HERETIC-UNCENSORED-Thinking | `/models/textgen-models/Gemma-4-31B-The-DECKARD-HERETIC-UNCENSORED-Thinking` |
| 114 | Gemma-4-31B-The-Deckards-Brain | `/models/textgen-models/Gemma-4-31B-The-Deckards-Brain` |
| 115 | Gemma-4-31B-Twilight-Embrace-31B-r128-lora | `/models/textgen-models/Gemma-4-31B-Twilight-Embrace-31B-r128-lora` |
| 116 | Gemma-4-31B-Twisted-Cyclone | `/models/textgen-models/Gemma-4-31B-Twisted-Cyclone` |
| 117 | Gemma-4-31B-Versipellis | `/models/textgen-models/Gemma-4-31B-Versipellis` |
| 118 | Gemma-4-31B-Vesper-Nocturne | `/models/textgen-models/Gemma-4-31B-Vesper-Nocturne` |
| 119 | Gemma-4-31B-Wanabi | `/models/textgen-models/Gemma-4-31B-Wanabi` |
| 120 | Gemma-4-31B-Wicked-Stuff-Final | `/models/textgen-models/Gemma-4-31B-Wicked-Stuff-Final` |
| 121 | Gemma-4-31B-Wicked-Tutu-Final | `/models/textgen-models/Gemma-4-31B-Wicked-Tutu-Final` |
| 122 | Gemma-4-31B-Writers-V2 | `/models/textgen-models/Gemma-4-31B-Writers-V2` |
| 123 | GLM-4.6-Derestricted-v5 | `/models/textgen-models/GLM-4.6-Derestricted-v5` |
| 124 | GLM-4.7 | `/models/textgen-models/GLM-4.7` |
| 125 | MiMo-V2.6-Flash-MOPD | `/models/textgen-models/MiMo-V2.6-Flash-MOPD` |
| 126 | Qwen3.8-27B | `/models/textgen-models/Qwen3.8-27B` |
| 127 | Qwen3.8-27B-Dark-Scarlett-v2.0 | `/models/textgen-models/Qwen3.8-27B-Dark-Scarlett-v2.0` |
| 128 | Qwen3.8-27B-Darker-Scarlett-v0.1 | `/models/textgen-models/Qwen3.8-27B-Darker-Scarlett-v0.1` |
| 129 | Qwen3.8-27B-DarkIdol-v1.1 | `/models/textgen-models/Qwen3.8-27B-DarkIdol-v1.1` |
| 130 | Qwen3.8-27B-Derestricted | `/models/textgen-models/Qwen3.8-27B-Derestricted` |
| 131 | Qwen3.8-27B-Dominatrix | `/models/textgen-models/Qwen3.8-27B-Dominatrix` |
| 132 | Qwen3.8-27B-Fimi-2 | `/models/textgen-models/Qwen3.8-27B-Fimi-2` |
| 133 | Qwen3.8-27B-Fimi-4 | `/models/textgen-models/Qwen3.8-27B-Fimi-4` |
| 134 | Qwen3.8-27B-grug-27b-v2 | `/models/textgen-models/Qwen3.8-27B-grug-27b-v2` |
| 135 | Qwen3.8-27B-grug-v1.1 | `/models/textgen-models/Qwen3.8-27B-grug-v1.1` |
| 136 | Qwen3.8-27B-Heimdallr | `/models/textgen-models/Qwen3.8-27B-Heimdallr` |
| 137 | Qwen3.8-27B-Kimiko | `/models/textgen-models/Qwen3.8-27B-Kimiko` |
| 138 | Qwen3.8-27B-Kimiko-2 | `/models/textgen-models/Qwen3.8-27B-Kimiko-2` |
| 139 | Qwen3.8-27B-Kiwen1.1 | `/models/textgen-models/Qwen3.8-27B-Kiwen1.1` |
| 140 | Qwen3.8-27B-Moxie | `/models/textgen-models/Qwen3.8-27B-Moxie` |
| 141 | Qwen3.8-27B-Novelist1.0 | `/models/textgen-models/Qwen3.8-27B-Novelist1.0` |
| 142 | Qwen3.8-27B-Omnimerge-v6 | `/models/textgen-models/Qwen3.8-27B-Omnimerge-v6` |
| 143 | Qwen3.8-27B-Palimpsest | `/models/textgen-models/Qwen3.8-27B-Palimpsest` |
| 144 | Qwen3.8-27B-Queen | `/models/textgen-models/Qwen3.8-27B-Queen` |
| 145 | Qwen3.8-27B-Qwopus3.8-Flash | `/models/textgen-models/Qwen3.8-27B-Qwopus3.8-Flash` |
| 146 | Qwen3.8-27B-Serenity | `/models/textgen-models/Qwen3.8-27B-Serenity` |
| 147 | Qwen3.8-27B-Swift | `/models/textgen-models/Qwen3.8-27B-Swift` |
| 148 | Qwen3.8-27B-Synthia-4 | `/models/textgen-models/Qwen3.8-27B-Synthia-4` |
| 149 | Qwen3.8-27B-Yes-Man-uncensored | `/models/textgen-models/Qwen3.8-27B-Yes-Man-uncensored` |
| 150 | Qwen3.8-27B-Zwielicht | `/models/textgen-models/Qwen3.8-27B-Zwielicht` |
| 151 | Qwen3.8-Flash-Next | `/models/textgen-models/Qwen3.8-Flash-Next` |

(The JSON-LD `ItemList` declares `"numberOfItems": 151`, matching the 151 links above. Each name links to its own detail page, e.g. `/models/textgen-models/Gemma-4-31B-it`.)

> [UNAVAILABLE on 2026-12-07] Per-model context size, parameter count, release date, 7-day token popularity, metric ratings, and online/busy status for each of the 151 models.

**Source:** https://www.arliai.com/models/textgen-models

## Image generation models (87)

Family breakdown of the 87 listed names:

| Family | Count | Notes |
|---|---|---|
| `SDXL-*` community checkpoints | 72 | anime/Illustrious-ecosystem merges and finetunes (incl. 5 `plantMilkModelSuite_*` variants: almond, coconut, flax, oat, walnut) |
| `Qwen-Image*` | 3 | Qwen-Image, Qwen-Image-2512, Qwen-Image-Edit-2511 |
| `FLUX.2-klein*` | 2 | klein-4B, klein-base-4B |
| `Krea-2*` | 2 | Base, Turbo |
| `Z-Image*` | 2 | Z-Image, Z-Image-Turbo |
| Utility/other | 8 | Clip-ViT-L-Patch14, ESRGAN 4x_foolhardy_Remacri, MOSS-Image-SFT, Neta-Lumina, NetaYume-Lumina-Image-2.0-v40, WD EVA02-Large Tagger v3, plus the two counted above under their families |
| **Total** | **87** | |

Filter taxonomy (verbatim): **Model Class**; **Style**; **Capability** — `Image-to-Image`, `Inpainting`, `ControlNet`, `IP-Adapter`; **Popularity** — `Under 100 requests (7D)`, `100 - 500 requests (7D)`, `500 - 1K requests (7D)`, `1K - 5K requests (7D)`, `5K+ requests (7D)`; **Release Recency** — same four windows as textgen; **Availability** — `Online only`.

Sort options: `Most popular`, `Top rated`, `Newest`, `Name (A-Z)`.

### Full A–Z list (as rendered under "All models A–Z")

| # | Model |
|---|---|
| 1 | Clip-ViT-L-Patch14 |
| 2 | ESRGAN 4x_foolhardy_Remacri |
| 3 | FLUX.2-klein-4B |
| 4 | FLUX.2-klein-base-4B |
| 5 | Krea-2-Base |
| 6 | Krea-2-Turbo |
| 7 | MOSS-Image-SFT |
| 8 | Neta-Lumina |
| 9 | NetaYume-Lumina-Image-2.0-v40 |
| 10 | Qwen-Image |
| 11 | Qwen-Image-2512 |
| 12 | Qwen-Image-Edit-2511 |
| 13 | SDXL-aamXLAnimeMix_v10 |
| 14 | SDXL-amanatsuIllustrious_v11 |
| 15 | SDXL-amanatsuIllustrious_v20 |
| 16 | SDXL-aNgir_aNgirT6AO45 |
| 17 | SDXL-animij_v2 |
| 18 | SDXL-animij_v5 |
| 19 | SDXL-ArliMix-v1 |
| 20 | SDXL-Aüngir-TestA |
| 21 | SDXL-autismmixSDXL_autismmixConfetti |
| 22 | SDXL-autismmixSDXL_autismmixPony |
| 23 | SDXL-boleromixIllustrious_v290 |
| 24 | SDXL-comradeshipXL_v14kc |
| 25 | SDXL-copycatIllustrious_v40 |
| 26 | SDXL-copycatIllustrious_v50 |
| 27 | SDXL-halcyonSDXL_v19 |
| 28 | SDXL-ikastrious_v142Stable |
| 29 | SDXL-ikastriousXL_v95 |
| 30 | SDXL-illust3relustion |
| 31 | SDXL-illustrij_v10 |
| 32 | SDXL-illustrij_v17 |
| 33 | SDXL-illustriousBlackMagic_v30CLEAN |
| 34 | SDXL-illustriousPencilXL_v320 |
| 35 | SDXL-illustriousXL_smoothftSOLID |
| 36 | SDXL-illustriousxlMmmix_v80 |
| 37 | SDXL-ilustmix_v40 |
| 38 | SDXL-ilustmix_v80 |
| 39 | SDXL-jankuV21Illustrious_v21 |
| 40 | SDXL-JANKUV40 |
| 41 | SDXL-KAI_illustrious_v1 |
| 42 | SDXL-KAI_illustrious_v2 |
| 43 | SDXL-kiwimixXL_v3 |
| 44 | SDXL-lunarcherrymix_v22BaseIllustrxl20 |
| 45 | SDXL-lunarcherrymix_v23 |
| 46 | SDXL-miaomiaoHarem_v16G |
| 47 | SDXL-naixlMmmmix_v45 |
| 48 | SDXL-naixlMmmmix_v50 |
| 49 | SDXL-nonnette_v050 |
| 50 | SDXL-novaAnimeXL_ilV100 |
| 51 | SDXL-novaAnimeXL_ilV60 |
| 52 | SDXL-novaFurryXL_illustriousV100 |
| 53 | SDXL-novaOrangeXL_v110 |
| 54 | SDXL-novaUnrealXL_v70 |
| 55 | SDXL-obliviousMix_v10 |
| 56 | SDXL-oneFORALLAnimeW_vIL |
| 57 | SDXL-personaStyle_Ilxl10 |
| 58 | SDXL-plantMilkModelSuite_almond |
| 59 | SDXL-plantMilkModelSuite_coconut |
| 60 | SDXL-plantMilkModelSuite_flax |
| 61 | SDXL-plantMilkModelSuite_oat |
| 62 | SDXL-plantMilkModelSuite_walnut |
| 63 | SDXL-praeclarus_v20 |
| 64 | SDXL-prefectIllustriousXL_v10 |
| 65 | SDXL-prefectiousXLNSFW_v10 |
| 66 | SDXL-richyrichmixixl_V1Fp16 |
| 67 | SDXL-sakuraplatinum_v20250309 |
| 68 | SDXL-shiitakeMix_v20 |
| 69 | SDXL-silenceMix_v40 |
| 70 | SDXL-ssmixillustrious_v10 |
| 71 | SDXL-sudachiXLIllustrious_v1 |
| 72 | SDXL-tanemomix_v2 |
| 73 | SDXL-tanemomix_v6 |
| 74 | SDXL-tN3_v8 |
| 75 | SDXL-toonify_Illustrious |
| 76 | SDXL-vixonsIllust_v14 |
| 77 | SDXL-waiCheapfastANI_v10 |
| 78 | SDXL-waiNSFWIllustrious_v130 |
| 79 | SDXL-waiNSFWIllustrious_v140 |
| 80 | SDXL-zukiAnimeILL_v40 |
| 81 | SDXL-zukiBestAnimeMix_v10 |
| 82 | SDXL-zukiCuteILL_v60 |
| 83 | SDXL-zukiKAWAIIMix_v10 |
| 84 | SDXL-zukiSoftILL_v10 |
| 85 | WD EVA02-Large Tagger v3 |
| 86 | Z-Image |
| 87 | Z-Image-Turbo |

> [UNAVAILABLE on 2026-12-07] Per-model style tags, capability flags, request counts, and ratings.

**Source:** https://www.arliai.com/models/image-models

## Embedding models (1)

Page description (verbatim): "Dedicated embedding models for semantic search, clustering, classification, and RAG. Send up to 20 inputs per request."

| # | Model |
|---|---|
| 1 | Qwen3-VL-Embedding-8B |

Filter taxonomy mirrors the textgen page (Parameter Count `8B - 31B / 32B - 300B / 301B+`, Context Size, Release Recency, Popularity in tokens (7D), Availability), with sort options `Most popular`, `Newest`, `Largest context`, `Name (A-Z)`.

> [UNAVAILABLE on 2026-12-07] Per-model details for Qwen3-VL-Embedding-8B (context size, dimensions, parameters).

**Source:** https://www.arliai.com/models/embedding-models

## Decision models (0)

Page description (verbatim): "Structured decision models for choice, yes/no, and ordered-score questions. Ask up to 64 questions about one state in a single request."

The `ItemList` JSON-LD declares `numberOfItems: 0` and the A–Z list is empty — the decision category existed as a page and nav entry but listed no models on 2026-12-07.

**Source:** https://www.arliai.com/models/decision-models

## Observations

These observations only restate what is present in the four pages' names, filters, and copy.

### Dominant bases

- The textgen catalog is dominated by two base families: **Gemma-4-31B (121 of 151, ~80%)** and **Qwen3.8-27B (25 of 151, ~17%)**. The remaining five entries are `DeepSeek-V4.1-Flash-1017`, `GLM-4.6-Derestricted-v5`, `GLM-4.7`, `MiMo-V2.6-Flash-MOPD`, and `Qwen3.8-Flash-Next`.
- On the image side, 72 of 87 entries are `SDXL-*` checkpoints drawn from the anime/Illustrious/Pony merge ecosystem (autismmix, illustrious, wai, zuki, nova, plantMilk suites, etc.); the rest are larger/newer bases (`Qwen-Image`, `FLUX.2-klein`, `Krea-2`, `Z-Image`) plus utilities (`Clip-ViT-L-Patch14`, `ESRGAN 4x_foolhardy_Remacri`, `WD EVA02-Large Tagger v3`, `MOSS-Image-SFT`, `Neta-Lumina`, `NetaYume-Lumina-Image-2.0-v40`).

### Community finetune naming culture

Recurring name patterns across both Gemma-4-31B and Qwen3.8-27B families:

- **Derestriction / uncensoring**: `-Derestricted` (Gemma-4-31B-Derestricted, Qwen3.8-27B-Derestricted, GLM-4.6-Derestricted-v5), `-uncensored` (Qwen3.8-27B-Yes-Man-uncensored), `uncensored-heretic` (Gemma-4-31B-Gembrain-uncensored-heretic, Gemma-4-31B-Ortenzya-The-Creative-Wordsmith-uncensored-heretic), all-caps `HERETIC-UNCENSORED-Thinking` (Grand-Horror-X-INTENSE-..., The-DECKARD-...).
- **Roleplay / persona**: `-RP` (Colk-RP-v03, Glimmer-RP-v0.1, Isometry-RP, SDFT-Heretic-RP), `Dark-*` series (Dark-Craving, Dark-Gemistry, Dark-Orthia, Dark-Thoughts, DarkIdol, Dark-Scarlett, Darker-Scarlett), persona-style names (Lilith, Melinoe, Queen, Dominatrix, Heimdallr, Zwielicht).
- **Distills of closed models in the name**: `Claude-4.6-Opus-Reasoning-Distilled`, `Claude-Opus-Distill-v2`, `Fable-5-Agent-Distill` (all on the Gemma-4-31B base).
- **Writing-focused**: Novelist, Novelist-Eclipse, Novelist1.0, Gutenberg, Copywriter, Writers-V2, Storymaxxed/2/3, Palimpsest.
- **Merge culture**: Mergemaxxed, Omnimerge-v6, Mero-Artemis, Aura-4o-Rebirth-Merged, Split / Split-Untied ("untied" variants also appear for Dark-Orthia).
- **Versioning habits are informal and inconsistent**: `v1`/`v1.1`/`V2`/`v2.0`/`2`/`3` suffixes, bare suffixes (`Garnet`, `GarnetV2`, `GarnetV3`; `Storymaxxed`, `Storymaxxed2`, `Storymaxxed3`), and date-style tags (`DeepSeek-V4.1-Flash-1017`).
- Exactly one listed textgen name carries an explicit `-lora` suffix: **Gemma-4-31B-Twilight-Embrace-31B-r128-lora** (with `-r128` suggesting LoRA rank 128).

### LoRA hosting mechanism (from the zh homepage FAQ, cross-reference)

The zh homepage FAQ explains why the catalog is so large (translated from the simplified-Chinese original): for LLMs, Arli AI extracts a LoRA for each finetuned model and hot-swaps LoRAs on demand in real time to host many models with behavior similar to (but "not exactly 1:1" with) the original; models run at the highest feasible quantization — most at 8-bit, some at mixed 8/4-bit — and finetuned LoRA models (with a `-` suffix) run as high-rank FP16 LoRA overlays. It also states users can request adding any model based on an existing base model via contact.

**Source:** https://www.arliai.com/zh

### Leaderboard and rating mechanism

What the snapshot evidence shows about rankings/ratings:

- A dedicated sub-tab `?tab=ranking` labeled **Leaderboard** on model pages, plus a site-wide **LLM Leaderboard** nav item and an **API Performance** page (`?tab=performance`, "Speed & Usage" sub-nav).
- Meta description mentions "the live leaderboard, latency and performance data".
- Community ratings are structured around seven metrics — **Overall, Prose, Intelligence, Knowledge, Instruction Following, Coding, Steerability** — filterable by minimum rating thresholds (3.0+/3.5+/4.0+/4.5+) and usable as sort keys ("Top rated: <metric>").
- Popularity is tracked per model as 7-day usage: tokens (7D) for text/embedding, requests (7D) for image.
- No actual leaderboard numbers were present in the snapshot (client-rendered).

> [UNAVAILABLE on 2026-12-07] Leaderboard contents, ranks, and rating values.

### Recommended / popular markers

- No model in the snapshot carries a visible "recommended" or "popular" badge; the "Popular models" mechanism exists on the homepage (a tabbed 文本模型/图像模型 section) but its card grid is rendered client-side and was empty in the snapshot.
- Default sort is `Most popular`, implying a popularity-ordered default view rather than editorial picks.

**Source:** https://www.arliai.com/models/textgen-models
