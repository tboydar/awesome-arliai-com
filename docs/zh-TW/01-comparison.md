# Arli AI vs Ollama vs OpenRouter 方案比較(繁體中文)

> Research date 研究日期:2026-12-08
> 來源:https://www.arliai.com/pricing · https://ollama.com/pricing · https://ollama.com/blog/transparent-pricing · https://openrouter.ai/pricing · https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost
>
> ⚠️ 這個市場的定價變動很快(Ollama 才在 2026-08-31 改過方案結構)。所有數字都是當下快照,決策前請以各家官網為準。

## 三句話總結

- 資料絕不能離開你的機器、而且你有 GPU → **Ollama 本機**(免費、MIT 授權、自己的硬體無限用)
- 要官方大模型(DeepSeek、Llama、Qwen、GLM)的廣度、按用量付費 → **OpenRouter**(400+ 模型、單一 API)
- 要月費固定、用量無限、社群無審查微調模型、零日誌隱私 → **Arli AI**($15–$160/月)

## 比較表

| 軸線 | Arli AI | Ollama(本機) | Ollama Cloud | OpenRouter |
|---|---|---|---|---|
| 計費 | 月費固定,**token 與請求數皆無限** | 軟體免費 | 按 token 預算制:$0 免費層、Pro $20/月(含 $60 額度)、Max $100/月(含 $300)、Team $500/月(含 $1,000) | 純按 token、各家牌價直通 + 購值手續費 5.5%(企業 8%) |
| 成本上限 | 封頂($15–$160/月) | 你的電費 | 額度用完就要按量付費 | 無上限(隨用量成長) |
| 隱私 | **零日誌**:prompts 與輸出絕不落地;僅存無內容 metadata(≤60 天) | 完全本機,不出機器 | 未獨立驗證,請查其政策 | 轉送層,各上游供應商政策各異 |
| 審查 | **無限制**:託管社群去審查(derestricted)微調模型 | 你載什麼權重就是什麼 | 雲端模型 = 官方(有審查)權重 | 各 provider 不同;官方權重皆有審查 |
| 模型 | 239 個:Gemma-4-31B 微調 ×121、Qwen3.8-27B ×25、GLM、DeepSeek-V4.1-Flash、圖像 ×87 | 任何 GGUF | Ollama 官方雲端模型清單 | 400+ 模型跨多供應商 |
| 硬體需求 | 無 | 你自己的 GPU/VRAM | 無 | 無 |
| API | OpenAI 相容 + SD.Next 相容圖像端點 | OpenAI 相容(本機 server) | OpenAI 相容 | OpenAI 相容聚合層 |
| 加值 | 每個方案都含圖像生成;公開繁忙度端點;金鑰層級參數覆寫 | 可離線 | — | BYOK;供應商容錯轉移 |
| Context 上限 | 32K–512K(依方案) | 依模型/VRAM | 依模型 | 依模型 |

## 各家重點筆記

### Arli AI
- 與其他家的差異點:**月費固定無限用量**(不用算 token)+ **無審查微調模型目錄** + **寫進法律條款的零日誌** + 圖像生成綁進每個方案
- 取捨:沒有官方前緣大模型(目錄集中於兩個基底的微調,外加少數 GLM/DeepSeek/MiMo);並行數依方案 1–6

### Ollama 本機
- 免費、MIT 授權;官網明言「在自己的硬體上跑模型永遠無限」
- 適合:資料敏感、已有 GPU、想自己玩無審查權重(abliterated GGUF 到處都有)
- 取捨:可用性、VRAM、模型管理都自己扛;圖像生成也要自己架

### Ollama Cloud
- 2026 方案:Pro $20/月含 $60 額度、Max $100/月含 $300、Team $500/月含 $1,000,另有 $0 按量層(來源:ollama.com/blog/transparent-pricing)
- 社群脈絡:r/ollama 實測 2026-09-01 的額度改制等於部分工作負載漲價 2.9–6.7×(reddit.com/r/ollama/comments/1w4qci6);方案仍在變動中
- 適合:喜歡 Ollama 工具鏈但本機 VRAM 不夠跑大模型
- 取捨:額度是「用量水桶」;雲端跑的是官方權重,不是微調模型

### OpenRouter
- 無訂閱;按各家牌價每 token 計費 + 購值 5.5% 手續費;官方分析的平均價約 $0.41/M input、$1.93/M output
- 適合:需要模型廣度(前緣 + 小眾)、容錯轉移、BYOK
- 取捨:重度使用(角色扮演、agent 迴圈)成本會滾大;Arli 的模型實質缺席(唯一上架模型自 2026-01-04 起無人服務)

### 其他無審查 API 供應商(列名、未實測)

第三方目錄與社群討論提及者 — 本 repo **未**驗證其定價與政策:

- [Venice](https://venice.ai) — 隱私導向無審查推理
- [Featherless](https://featherless.ai) — 月費制存取 HuggingFace 模型
- [NEAR AI Cloud](https://near.ai/uncensored-llm-api) — abliterated 開放權重模型
- [Abliteration.ai](https://abliteration.ai) — 企業導向無審查 API
- 其他見於目錄(llmmodels.org、brutal.ai 等):OpenUncensored、UncensoredLLM.ai、Unrestrictable、Unlid、MartLLM

這些僅為研究線索,非推薦背書。這個市場很新,供應商汰換率高。

## 決策流程圖

```mermaid
flowchart TD
    START["選擇推理方案"] --> Q1["資料是否敏感到不能上雲"]
    Q1 --> LOCAL["Ollama 本機 - 免費且完全離線"]
    Q1 --> CLOUD_OK["可以接受雲端"]
    CLOUD_OK --> Q2["需要多家實驗室的官方大模型"]
    Q2 --> OPENROUTER["OpenRouter - 目錄最廣, 按 token 付費"]
    Q2 --> FLAT_Q["偏好固定月費與無限用量"]
    FLAT_Q --> ARLI["Arli AI - 每月 15 至 160 美元, token 無限, 零日誌, 無審查微調模型"]
    CLOUD_OK --> IMAGE_Q["圖像生成需求也重"]
    IMAGE_Q --> ARLI
    LOCAL --> LORA_N["想玩社群無審查微調模型但不想管 VRAM"]
    LORA_N --> ARLI
```

## 成本情境試算(示意,非報價)

實際帳單取決於模型與 token 組成:

- 假設重度角色扮演/寫作每月燒 2,000 萬–5,000 萬 output tokens:以 OpenRouter 平均 output 單價($1.93/M)計約 **$39–$96/月**;若 Arli AI 目錄的模型合用,對應的是 **$15–$30** 的固定月費
- 同樣工作負載在 Ollama 本機是 **$0/月** — 前提是你的 GPU 裝得下:31B 模型 8-bit 量化約要 33GB VRAM,多數筆電沒有
- 偶爾輕度使用(每月幾百萬 token):按量付費(Ollama Cloud $0 層、OpenRouter)通常比任何月費制便宜

**Source:** https://www.arliai.com/pricing | https://ollama.com/pricing | https://ollama.com/blog/transparent-pricing | https://openrouter.ai/pricing | https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost | https://www.reddit.com/r/ollama/comments/1w4qci6/
