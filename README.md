# awesome-arliai-com

An independent guide to [Arli AI](https://www.arliai.com/) models, pricing and API behavior. Start with the [policy notes](docs/en/07-policies.md) or the [weekly snapshot](weekly/snapshot-2026-12-08.md). Privacy statements summarize the provider’s published claims.

這份獨立研究整理 Arli AI 的模型、價格與 API。先讀[繁中摘要](docs/zh-TW/00-summary.md)或[服務比較](docs/zh-TW/01-comparison.md)。資料保存政策依供應商公開說明整理，未經獨立稽核。

**English** | [繁體中文](#繁體中文)

---

## Reading the first catalog diff · 如何讀第一份差異表

The [December 8 snapshot](https://github.com/tboydar/awesome-arliai-com/blob/d7dce305564f951c7b67d3d056ced6f3ec14e226/weekly/snapshot-2026-12-08.md) labels 151 entries as added. Count the `added to platform` dates in that section before interpreting the number.

| Date on the model record | Entries |
| --- | ---: |
| 2025 | 2 |
| 2026 | 149 |
| First snapshot total | 151 |

The dates run from September 25, 2025 through December 5, 2026. This first observation establishes a baseline. To measure a week of catalog changes, compare two dated lists with the same scope. Keep **newly observed**, **newly listed by the provider** and **back online** as separate events.

首份快照的 151 筆是比對起點。其中兩筆的上架日早在 2025 年。下一份快照若顯示某個模型重新上線，請先查上一份完整清單的模型識別碼，再判斷它是恢復服務或首次出現。

## English

### About Arli AI

**Arli AI** is an AI inference platform offering LLM inference and image generation via an OpenAI-compatible API.

- **Website**: https://www.arliai.com
- **API Base URL**: `https://api.arliai.com`
- **Founder**: Owen Arliawan
- **Official languages**: English, Japanese (ja), Indonesian (id), Korean (ko), Chinese Simplified (zh) — *no Traditional Chinese (zh-TW) version exists*
- **Community**: [r/ArliAI](https://www.reddit.com/r/ArliAI/) · [Discord](https://www.arliai.com/contact) · [HuggingFace @ArliAI](https://huggingface.co/ArliAI)

### Quick Facts

| Item | Detail |
|---|---|
| Provider positioning | Unrestricted + zero-log AI inference, all models run in-house on own servers |
| Services | Text generation (chat/completions), embeddings, image generation (SD.Next-compatible + OpenAI Images API) |
| Pricing | 4 flat plans: Core $15 / Plus $20 / Pro $30 / Max $160 per month — all with **unlimited tokens & requests** |
| Plan differences | Parallel request slots (1/1/2/6), priority, max context (32K → 512K), image resolution cap (3MP/6MP) |
| Model catalog | 239 models (2026-12-07 snapshot): 151 text-gen, 87 image, 1 embedding, 0 decision |
| Base models | Gemma-4-31B (~80%) & Qwen3.8-27B (~17%) fine-tunes, hosted via LoRA hot-swapping with 8-bit quantization |
| Privacy (provider statement) | Prompts/outputs "never touch storage media"; only content-less usage metadata kept (max 60 days) |
| Monitoring | Public key-free endpoints: `GET /model/all`, `GET /model/busyness/live` |

### Repository Contents

| File | Description |
|---|---|
| [docs/en/01-overview.md](docs/en/01-overview.md) | Service overview: positioning, features, tech (LoRA hotswap, 8-bit quant), homepage structure |
| [docs/en/02-pricing.md](docs/en/02-pricing.md) | Full pricing: 4 plans, annual discount, 30-day satisfaction guarantee |
| [docs/en/03-models.md](docs/en/03-models.md) | Model catalog: all 239 models A–Z, leaderboard mechanism, base-model analysis |
| [docs/en/03a-model-specs.md](docs/en/03a-model-specs.md) | Full 151-model spec table (params / context / quant / HF links) from the public API |
| [docs/en/04-api-docs.md](docs/en/04-api-docs.md) | API reference digest: 43 endpoints, vLLM parameter surface, Arli extensions, code examples |
| [docs/en/05-quick-start.md](docs/en/05-quick-start.md) | Quick-start guides: coding & roleplay setups, supported clients (SillyTavern, Roo Code…) |
| [docs/en/07-policies.md](docs/en/07-policies.md) | Terms & privacy: zero-log commitments, data handling, prohibited uses |
| [docs/en/08-ecosystem.md](docs/en/08-ecosystem.md) | Ecosystem: r/ArliAI, OpenRouter status, HuggingFace org (78 models), community sentiment |
| [docs/en/09-visual-overview.md](docs/en/09-visual-overview.md) | 📊 6 Mermaid diagrams: architecture, ecosystem, API map, pricing, decision guides |
| [docs/en/10-comparison.md](docs/en/10-comparison.md) | ⚖️ Arli AI vs Ollama vs OpenRouter + other uncensored-API providers |
| [docs/zh-TW/00-summary.md](docs/zh-TW/00-summary.md) | 繁體中文研究摘要 (Traditional Chinese summary) |
| [docs/zh-TW/01-comparison.md](docs/zh-TW/01-comparison.md) | 繁中版方案比較(含決策流程圖) |
| [research/zh-site-notes.md](research/zh-site-notes.md) | 繁中筆記:zh(簡體)版網站觀察、術語對照表 (zh-site observations & terminology table) |
| [weekly/](weekly/) | 📅 Weekly snapshots with automatic add/remove diffs (first: 2026-12-08) |
| [scripts/snapshot.py](scripts/snapshot.py) | Key-free snapshot generator (`python3 scripts/snapshot.py`) |
| [WEEKLY.md](WEEKLY.md) | How to keep this repo fresh every week (~10 min routine) |
| [CHANGELOG.md](CHANGELOG.md) | What changed and when |

### Architecture at a Glance

```mermaid
flowchart LR
    U["Client (SillyTavern, Roo Code, OpenAI SDK)"] --> GW["api.arliai.com"]
    GW --> TXT["vLLM text engine + LoRA hot-swap"]
    GW --> IMG["Image engines (SD.Next + vLLM-Omni)"]
    TXT --> BASE["8-bit bases: Gemma-4-31B, Qwen3.8-27B"]
    GW -. "zero-log: prompts never touch storage" .-> NO["(no persistent content storage)"]
```

### Weekly Updates

The model catalog changes weekly and Arli AI exposes key-free monitoring endpoints, so this repo publishes a **dated snapshot every week** with automatic add/remove diffs:

```bash
python3 scripts/snapshot.py   # writes weekly/snapshot-YYYY-MM-DD.md
```

Latest: [weekly/snapshot-2026-12-08.md](weekly/snapshot-2026-12-08.md) — see [WEEKLY.md](WEEKLY.md) for the ~10-minute weekly routine.

### Methodology

- Research date: **2026-12-07**. All content reflects the service as of this date.
- Sources: official site pages (SSR HTML fetched and verified), sitemap (339 URLs = 20 core pages × 5 languages + ~240 model pages), r/ArliAI, OpenRouter, HuggingFace.
- Every document carries per-section `**Source:**` attributions; unavailable data is marked `[UNAVAILABLE on 2026-12-07]` — nothing is fabricated.
- Prices were cross-verified against raw HTML; code blocks in 04-api-docs.md were verified verbatim against source pages.

### Notable Observations

1. The homepage FAQ still mentions a "Starter" plan, but it no longer exists on the pricing page — a remnant of a removed free tier.
2. Arli's OpenRouter listing is effectively dead: 1 model (QwQ 32B RpR v1), unserved since 2026-01-04. The community focus is now the in-house platform + HuggingFace releases (Derestricted / RpR series).
3. Model detail pages render client-side, so context sizes/rankings per model were not capturable in the snapshot; only the complete A–Z model name list (JSON-LD) was. (Resolved in v1.1: the public `/model/all` API exposes full specs — see [03a-model-specs.md](docs/en/03a-model-specs.md).)
4. The public API reveals traffic reality: **DeepSeek-V4.1-Flash-1017 (552B, official release model) dominates usage** — ~141K requests/day and ~57.7% live busyness, far ahead of every Gemma/Qwen fine-tune. The "unrestricted fine-tune" catalog and the "big official model" tier coexist, with different roles.

---

## 繁體中文

### 關於 Arli AI

**Arli AI**(arliai.com)是一個強調「無限制(unrestricted)、零日誌(zero-log)」的 AI 推理平台,以 OpenAI 相容 API 提供 LLM 文字生成、embeddings 與圖像生成服務,全程在自有伺服器上運行模型。

- 官網:https://www.arliai.com
- API 位址:`https://api.arliai.com`
- 創辦人:Owen Arliawan
- 官方語言:英文、日文、印尼文、韓文、**簡體中文(zh)** — 沒有繁體中文版
- 社群:[r/ArliAI](https://www.reddit.com/r/ArliAI/)、Discord、HuggingFace(@ArliAI)

### 速覽

| 項目 | 內容 |
|---|---|
| 定位 | 無限制 + 零日誌 AI 推理,模型全程自營伺服器運行 |
| 服務 | 文字生成(chat/completions)、embeddings、圖像生成(SD.Next 相容 + OpenAI Images API) |
| 定價 | 4 種月費方案:Core $15 / Plus $20 / Pro $30 / Max $160,全部**無限 token、無限請求** |
| 方案差異 | 並行請求數(1/1/2/6)、優先級、最大 context(32K → 512K)、圖像解析度上限(3MP/6MP) |
| 模型目錄 | 239 個模型(2026-12-07 快照):文字生成 151、圖像 87、embedding 1、decision 0 |
| 基底模型 | Gemma-4-31B(約 80%)與 Qwen3.8-27B(約 17%)的社群微調版,以 LoRA 熱切換 + 8-bit 量化方式託管 |
| 隱私 | prompts/outputs「絕不觸碰儲存媒體」;僅保留無內容的使用 metadata(最長 60 天) |
| 監控 | 免金鑰公開端點:`GET /model/all`、`GET /model/busyness/live`(即時挑最閒模型) |

### 本 repo 內容

| 檔案 | 說明 |
|---|---|
| [docs/en/01-overview.md](docs/en/01-overview.md) | 服務總覽:定位、功能、技術特點(LoRA 熱切換、8-bit 量化)、首頁架構 |
| [docs/en/02-pricing.md](docs/en/02-pricing.md) | 完整定價:4 方案、年繳折扣、30 天滿意保證 |
| [docs/en/03-models.md](docs/en/03-models.md) | 模型目錄:全部 239 個模型 A–Z、排行榜機制、基底模型分析 |
| [docs/en/03a-model-specs.md](docs/en/03a-model-specs.md) | 151 個 text 模型規格總表(參數量 / context / 量化 / HF 連結,取自公開 API) |
| [docs/en/04-api-docs.md](docs/en/04-api-docs.md) | API 文件摘要:43 端點、vLLM 參數面、Arli 擴充欄位、程式碼範例 |
| [docs/en/05-quick-start.md](docs/en/05-quick-start.md) | 快速開始:coding 與 roleplay 設定、支援客戶端(SillyTavern、Roo Code…) |
| [docs/en/07-policies.md](docs/en/07-policies.md) | 條款與隱私:zero-log 承諾、資料處理、禁止用途 |
| [docs/en/08-ecosystem.md](docs/en/08-ecosystem.md) | 生態系:r/ArliAI、OpenRouter 現況、HuggingFace 組織(78 模型)、社群評價 |
| [docs/en/09-visual-overview.md](docs/en/09-visual-overview.md) | 📊 6 張 Mermaid 圖:架構、生態、API 地圖、定價、決策指南 |
| [docs/en/10-comparison.md](docs/en/10-comparison.md) | ⚖️ Arli AI vs Ollama vs OpenRouter + 其他無審查 API 供應商 |
| [docs/zh-TW/00-summary.md](docs/zh-TW/00-summary.md) | 繁體中文研究摘要 |
| [docs/zh-TW/01-comparison.md](docs/zh-TW/01-comparison.md) | 繁中版方案比較(含決策流程圖) |
| [research/zh-site-notes.md](research/zh-site-notes.md) | zh(簡體)版網站研究筆記,含簡繁術語對照表(約 55 條) |
| [weekly/](weekly/) | 📅 每週快照(自動比對新增/移除模型) |
| [scripts/snapshot.py](scripts/snapshot.py) | 快照產生器(`python3 scripts/snapshot.py`,免金鑰) |
| [WEEKLY.md](WEEKLY.md) | 每週更新流程(約 10 分鐘) |
| [CHANGELOG.md](CHANGELOG.md) | 變更紀錄 |

### 架構速覽

```mermaid
flowchart LR
    U["客戶端 (SillyTavern、Roo Code、OpenAI SDK)"] --> GW["api.arliai.com"]
    GW --> TXT["vLLM 文字引擎 + LoRA 熱切換"]
    GW --> IMG["圖像引擎 (SD.Next + vLLM-Omni)"]
    TXT --> BASE["8-bit 基底: Gemma-4-31B、Qwen3.8-27B"]
    GW -. "零日誌: prompts 絕不落地" .-> NO["(無持續性內容儲存)"]
```

### 每週更新

Arli AI 的模型目錄每週都在變,而且官方提供免金鑰的監控 API,所以本 repo 每週發佈一份**帶日期的快照報告**,自動比對新增/移除的模型:

```bash
python3 scripts/snapshot.py   # 產生 weekly/snapshot-YYYY-MM-DD.md
```

最新一份:[weekly/snapshot-2026-12-08.md](weekly/snapshot-2026-12-08.md) — 流程見 [WEEKLY.md](WEEKLY.md)(約 10 分鐘)。

### 研究方法

- 研究日期:**2026-12-07**,所有內容反映此日期當下的服務狀態。
- 來源:官網各頁(SSR HTML 逐一抓取並二次驗證)、sitemap(339 個 URL = 20 核心頁 × 5 語言 + 約 240 模型頁)、r/ArliAI、OpenRouter、HuggingFace。
- 每份文件皆有逐章 `**Source:**` 出處標註;抓不到的資料標記 `[UNAVAILABLE on 2026-12-07]`,**不作任何編造**。
- 價格以原始 HTML 逐字驗證;API 文件的程式碼區塊與來源頁逐字核對。

### 重要觀察

1. 首頁 FAQ 仍提到「Starter」方案,但定價頁已不存在 — 免費層移除後的歷史遺留。
2. OpenRouter 上的 Arliai 整合實質已停擺:僅 1 個模型(QwQ 32B RpR v1),自 2026-01-04 起無人提供服務;生態重心已回到自有平台與 HuggingFace 發布(Derestricted / RpR 系列)。
3. 模型詳情頁為 client 端渲染,快照無法取得各模型的 context/排名數值;僅能取得完整 A–Z 模型名稱清單(JSON-LD)。(v1.1 已解決:公開 API `/model/all` 提供完整規格 — 見 [03a-model-specs.md](docs/en/03a-model-specs.md)。)
4. 公開 API 揭露了真實流量:**DeepSeek-V4.1-Flash-1017(552B、官方發行模型)是流量之王** — 每天約 14.1 萬請求、即時繁忙度約 57.7%,遠超所有 Gemma/Qwen 微調模型。「無審查微調目錄」與「官方大模型層」並存,且角色不同。

---

## Disclaimer / 免責聲明

This is an independent, unofficial research collection. Not affiliated with or endorsed by Arli AI. "Arli AI" and related marks belong to their respective owners.

本 repo 為獨立、非官方的研究收錄,與 Arli AI 無隸屬或背書關係。「Arli AI」等商標為其所屬方所有。

## License

Data and observations collected from public sources; documents in this repo licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
