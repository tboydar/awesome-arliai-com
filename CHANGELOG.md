# Changelog

All notable changes to this research collection. Dates are Asia/Taipei (UTC+8).

## 2026-12-08 — v1.1 Visualization & Comparison

- Added `docs/en/09-visual-overview.md` — 6 Mermaid diagrams: platform architecture, model ecosystem, API surface map, pricing structure, ecosystem status, Ollama decision guide
- Added `docs/en/10-comparison.md` + `docs/zh-TW/01-comparison.md` — Arli AI vs Ollama (local/cloud) vs OpenRouter, pricing/billing models, decision flowchart, cost scenario illustration, plus a watch-list of other uncensored-API providers (Venice, Featherless, NEAR AI, Abliteration.ai…)
- Added `docs/en/03a-model-specs.md` — full 151-model spec table (params, context, quantization, creation method, prompt format, HuggingFace links) from the public `/model/all` endpoint — filling the client-side-rendering gap in `03-models.md`
- Added weekly mechanism: `scripts/snapshot.py` (key-free public API → dated diff report), first report `weekly/snapshot-2026-12-08.md`, and `WEEKLY.md` update guide
- Key findings this round: DeepSeek-V4.1-Flash-1017 (552B) dominates traffic (141K req/day, 57.7% busyness); engine mix vllm ×150 + hyperflare ×1; 5 new fine-tunes added 2026-12-05

## 2026-12-07 — v1.0 Initial Research

- Full research of arliai.com (snapshot 2026-12-07): overview, pricing (4 flat plans $15–$160), 239-model catalog, API reference digest (43 endpoints), quick-start guides, terms & privacy (zero-log commitments), ecosystem (Reddit / HuggingFace 78 models / OpenRouter status)
- Bilingual README (EN + 繁體中文), Traditional Chinese summary (`docs/zh-TW/00-summary.md`), Simplified-Chinese site notes with EN→zh terminology table (`research/zh-site-notes.md`)
- Sitemap mapped: 339 URLs = 20 core pages × 5 languages + ~240 model pages
