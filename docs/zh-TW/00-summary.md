# Arli AI 服務研究摘要(繁體中文)

> Research date 研究日期:2026-12-07
> Source 來源:https://www.arliai.com/(各頁面 SSR HTML 逐頁驗證)
> 本文為英文完整研究的繁中精華版;詳細內容請見 `docs/en/` 各文件。

## 1. 服務總覽

**Arli AI** 是一個定位「無限制(unrestricted)、零日誌(zero-log)、平價可靠」的 AI 推理平台,以 OpenAI 相容 API 提供三種服務:

1. **文字生成(LLM 推理)**:`/v1/chat/completions` 等,支援 vision、串流、工具呼叫
2. **Embeddings**:純文字、多模態、批次對話三種用法
3. **圖像生成**:單一 API 後有雙引擎 — SD.Next 相容端點(`/sdapi/v1/*`,支援 ControlNet、IP-Adapter、放大)與 OpenAI Images API 風格端點

核心賣點(官網原文直譯):

- **無限制審查**:託管大量社群微調(derestricted)模型
- **零日誌隱私**:prompts 與輸出「絕不觸碰儲存媒體(never touch storage media)」,僅保留不含內容的使用 metadata(最長 60 天)
- **全程自營硬體**:「all AI inference is performed in-house on our own servers」
- **單一訂閱無限用量**:不按 token 計費

技術特點:以 **LoRA 熱切換 + 8-bit 量化**在雙基底模型(Gemma-4-31B、Qwen3.8-27B)上託管 151 個文字模型;免金鑰公開監控端點可即時查看各模型繁忙度。

## 2. 定價(2026-12-07 快照)

| 方案 | 月費 | 並行請求 | 最大 Context | 圖像解析度上限 |
|---|---|---|---|---|
| Core | $15 | 1 | 32K (32768) | 3MP |
| Plus | $20 | 1 | 128K (131072) | 3MP |
| Pro | $30 | 2 | 256K (262144) | 6MP |
| Max | $160 | 6 | 512K (524288) | 6MP |

補充:Core/Plus 為 Standard Priority、Pro/Max 為 High Priority;全方案皆可存取至 552B 參數級模型。詳細差異以 `docs/en/02-pricing.md` 的完整表格為準。

- 全方案皆為**無限 token、無限請求**
- 條款含 30 天滿意保證與按比例退款
- 有年繳折扣(金額詳見英文文件)
- ⚠️ 首頁 FAQ 仍列出「Starter」方案,但定價頁已不存在(免費層移除的遺留)

## 3. 模型目錄(共 239 個)

| 類別 | 數量 | 主組成 |
|---|---|---|
| 文字生成 | 151 | Gemma-4-31B 系列 121(~80%)、Qwen3.8-27B 系列 25(~17%)、GLM-4.7、GLM-4.6-Derestricted-v5、DeepSeek-V4.1-Flash-1017、MiMo-V2.6-Flash-MOPD 等 |
| 圖像生成 | 87 | SDXL 系列 72(大量 Illustrious/動漫風格社群模型)、Qwen-Image ×3、FLUX.2-klein ×2、Krea-2 ×2、Z-Image ×2、工具類(Clip、ESRGAN、Tagger) |
| Embedding | 1 | Qwen3-VL-Embedding-8B |
| Decision | 0 | 頁面存在但清單為空 |

- 模型名稱清單完整收錄於 `docs/en/03-models.md`(A–Z)
- 站內有 LLM Leaderboard(`?tab=ranking`),七項指標:Overall / Prose / Intelligence / Knowledge / Instruction Following / Coding / Steerability
- ⚠️ 模型詳情頁為 client 端渲染,本次快照無法取得各模型的 context/排名數值(文件中標 `[UNAVAILABLE]`)

## 4. API 重點

- **Base URL**:`https://api.arliai.com`,Bearer token 認證(圖像端點另支援 Basic Auth)
- **43 個端點**,完整清單與參數見 `docs/en/04-api-docs.md`(1081 行)
- OpenAI SDK 直接相容;也支援 SillyTavern、Roo Code、Kilo Code 等前端(見 quick-start)
- 特色參數(OpenAI 規格之外):
  - `multi_models`:單一請求隨機選模型
  - `hide_thinking`:自動剝除 `<think>...</think>`
  - `chat_template_kwargs`:支援 `enable_thinking`、`thinking_effort`
  - `reasoning_effort` 額外接受 `"xhigh"` / `"max"`(max 為 DeepSeek V4 專屬)
  - vLLM 完整取樣參數:`top_k`、`min_p`、`repetition_penalty`、beam search、structured outputs(regex/grammar)等
- 免金鑰公開端點:`GET /model/all`(各模型即時狀態 + 24h 效能統計)、`GET /model/busyness/live`(即時繁忙百分比)

## 5. 條款與隱私要點

- **Zero-log 承諾**:內容性資料不落地;僅存無內容 usage metadata,最長 60 天
- 網站聊天紀錄存於使用者自己裝置的 localStorage / IndexedDB
- 條款將輸出責任完全歸使用者(AS-IS、無版權保證、限 18 歲以上、一帳戶一人)
- 聯絡:Discord(站內唯一管道);email `contact@arliai.com` 僅見於創辦人 Reddit 貼文

## 6. 生態系

- **r/ArliAI**:官方 subreddit,規模小(約 227 成員),主要為官方公告
- **HuggingFace @ArliAI**:verified org,78 個模型(Derestricted 去審查系列、RpR/RpMax 角色扮演系列),807 followers — 這是官方模型影響力所在
- **OpenRouter**:實質停擺(1 個模型,2026-01-04 起無人提供服務)

## 7. 中文版觀察(與 zh-TW 的關係)

- 官方僅提供**簡體中文**(`/zh/`),hreflang 只有 en/ja/id/ko/zh,**無繁體中文版**
- zh 版有多處漏翻(如導覽列「Image Control」、部分 FAQ 標題仍為英文)
- 簡繁術語對照表(約 55 條)見 `research/zh-site-notes.md`
- 例:unrestricted → 简体「无限制」/ 建議繁體「無限制」;zero-log → 简体「零日志」/ 建議繁體「零日誌」

## 8. 免責聲明

本摘要為獨立、非官方研究,資料反映 2026-12-07 快照,服務內容可能隨時變動;與 Arli AI 無隸屬關係。
