> Research date: 2026-12-07
> Source: https://www.arliai.com/zh 、 https://www.arliai.com/zh/pricing

# Arli AI 中文版(/zh)研究筆記

本筆記記錄 Arli AI 官網中文版兩個頁面(首頁 `/zh`、定價頁 `/zh/pricing`)的研究發現,並與本地快照中已有的英文頁面(四個模型列表頁)交叉對照。所有引文皆為頁面實際出現的內容;快照中沒有的資料一律標註 `[UNAVAILABLE on 2026-12-07]`。

## 1. zh 首頁內容摘要

頁面基本資訊:

- `<title>`:`无限制 AI 推理 API`
- meta description:`通过兼容 OpenAI 的 API 运行文本和图像模型,享受无限请求和零日志隐私保护。`(註:快照中該欄位以半形逗號呈現)
- `<html lang="zh">`,canonical:`https://www.arliai.com/zh`

主要區塊(依頁面順序):

1. **Hero**:H1 `Arli AI`,標語 `面向高级用户的 AI 推理平台`,兩個 CTA:`聊天`(→ `/advanced-chat`)、`图像生成`(→ `/image-generation`),旁邊附 Reddit、Hugging Face(`huggingface.co/ArliAI`)、Discord 圖示連結。
2. **三大訴求**(三欄):
   - `无限` — `无速率限制、最大上下文和无限生成。`
   - `零日志` — `不保存任何内容。聊天和生成的图像存储在用户设备上。`
   - `简洁` — `所有可用模型随时准备进行推理。`
3. **功能區**(H2 `无限制 AI 推理`,六項):`文本生成`、`图像生成`、`512K 上下文`(文本模型提供最高 512K (524288) Token 的上下文長度)、`RP 聊天`、`编程代理`、`兼容性`。
   - 文本生成說明提及模型名:`与 Deepseek-V4.1-Flash-1017 等高级开放模型或 GLM-4.6-Derestricted 等调优模型聊天。`(注意:此處寫 `Deepseek`,而英文模型頁列表為 `DeepSeek-V4.1-Flash-1017`;且 `GLM-4.6-Derestricted` 未帶 `-v5` 後綴,英文模型頁為 `GLM-4.6-Derestricted-v5`)
   - RP 聊天說明:`兼容 Sillytavern、DurenAI、Wyvern、JanitorAI、RisuAI 等 RP 前端。`
   - 编程代理說明:`与 Roo Code 和 Kilo Code 等编程代理即插即用兼容。`
   - 兼容性說明:`我们的端点对文本(OpenAI)和图像(SDNext)生成 API 均使用标准格式。`
4. **热门模型**:有「文本模型/图像模型」分頁按鈕,但卡片 grid 在 SSR HTML 中為空(由 client 端載入),快照中看不到任何熱門模型名單。`> [UNAVAILABLE on 2026-12-07] 热门模型區塊的實際模型卡片`
5. **CTA**:`立即开始` — `订阅即可解锁无限推理,每月仅需 $15 起。`、按鈕 `查看定价`(→ `/pricing?lang=zh`)
6. **FAQ**(標題原文保留英文 `Frequently Asked Questions`,十組問答皆為簡體中文):
   - `什么是 Arli AI?` — `Arli AI 是一个高性价比、无限制且可靠的 AI 推理平台,可通过 API 进行 LLM 推理或图像生成推理。`
   - `怎么可能没有限制?` — 不限請求數量,只限制帳戶同時的並行請求數。
   - `响应速度如何?` — `我们的常规套餐(Starter、Core、Plus、Pro、Max)会进行负载均衡调整…`(註:此處出現套餐名 `Starter`,但定價頁只列出 Core/Plus/Pro/Max 四個方案)
   - `你们会保留提示词和生成日志吗?` — `我们严格不保留任何用户请求或生成的日志。用户请求和响应绝不会接触存储介质。`
   - `你们怎么会有这么多文本生成模型?` — 為每個微調模型提取 LoRA,按需即時熱切換(原文:`按需实时热切换 LoRA`),行為與原模型相似「但并非完全 1:1」。
   - `你们对模型使用什么量化?` — 以可行的最高量化運行,大多數 8 位元,部分 8-4 位混合;微調 LoRA 模型(帶 `-` 後綴)以高秩 FP16 LoRA 疊加運行。
   - `我可以将其与 x 前端一起使用吗?` — 支援標準 OpenAI API 端點即可,並提供按 API 金鑰的參數覆寫。
   - `为什么使用 Arli AI API 而不是自行托管 AI 模型?` — 成本更低、體驗接近本地運行,運行在「自己的本地安全服务器」上。
   - `在哪里可以找到最新动态?` — subreddit 與 Discord。
   - `如果我想使用这里没有的模型怎么办?` — 只要基於某個基礎模型,可聯繫申請新增。
7. **Footer**:標語保留英文原文 `Unlimited. Zero-Log. Monthly Pricing.`;欄目 `主要页面`、`实用链接`、`关注我们`;版權行 `© 2025-2026 Arli AI 保留所有权利。`

**Source:** https://www.arliai.com/zh

## 2. 關鍵術語的簡體譯法

英文原詞 → 官網實際使用的簡體譯法(出處標註在括號內):

| 英文原詞(英文版出處) | zh 版簡體譯法 |
|---|---|
| unrestricted(英文頁 JSON-LD 組織描述:`Unrestricted, zero-log AI inference API for text generation and image generation models.`) | `无限制`(zh 首頁 H2:`无限制 AI 推理`;title:`无限制 AI 推理 API`) |
| zero-log(同上 JSON-LD;頁尾標語 `Zero-Log`) | `零日志`(zh 首頁三訴求之一;meta description `零日志隐私保护`) |
| inference(同上 JSON-LD `AI inference API`) | `推理`(`AI 推理平台`、`无限推理`、`图像生成推理`) |
| unlimited(頁尾標語 `Unlimited. Zero-Log. Monthly Pricing.`) | `无限`(`无限`、`无限 Token!`、`无限请求!`) |
| monthly pricing(頁尾標語) | `按月`(定價頁切換鈕);頁尾標語本身**未翻譯**,保留英文 |
| rate limit | `速率限制`(`无速率限制`) |
| context / context size | `上下文` / `上下文 Token`(`512K 上下文`、`最多 32K (32768) 上下文 Token`) |
| token | 保留英文 `Token`,不翻譯(`512K (524288) Token`) |
| text generation | `文本生成`(導覽列 `文本模型`、指南 `文本生成指南`) |
| image generation | `图像生成` |
| image editing | `图像编辑` |
| image upscaling | `图像放大` |
| image interrogation(EN 導覽列 `Image Interrogation`) | `图像解析` |
| image control | **未翻譯**,zh 導覽列仍顯示英文 `Image Control` |
| embedding models(EN 導覽列 `Embedding Models`) | `嵌入模型` |
| decision models(EN 導覽列 `Decision Models`) | `决策模型` |
| leaderboard(EN 導覽列 `LLM Leaderboard`) | `排行榜`(`LLM 排行榜`) |
| API performance(EN 導覽列 `API Performance`) | `API 性能` |
| pricing(EN 導覽列 `Pricing`) | `定价`;定價頁 H1 用 `套餐` |
| plan(EN 頁尾 `Monthly Pricing` 對應的訂閱方案) | `套餐`(`常规套餐`、`按年付费可享 10% 优惠`) |
| parallel requests | `并行请求`(`2 个并行请求`、`一次 1 个请求`) |
| priority | `优先级`(`标准优先级`、`高优先级`) |
| roleplay(EN 導覽列 `Roleplay`) | `角色扮演`(導覽列);hero 區用 `RP 聊天` |
| coding(EN 導覽列 `Coding`) | `编程` |
| coding agent | `编程代理` |
| quick start(EN 導覽列 `Quick Start`) | `快速开始` |
| API reference(EN 導覽列 `API Reference`) | `API 参考` |
| multi chat(EN 導覽列 `Multi Chat`) | `多模型聊天` |
| sign up / login | `注册` / `登录` |
| terms and conditions / privacy policy / contact us | `条款和条件` / `隐私政策` / `联系我们` |
| popular models | `热门模型`(首頁區塊標題) |
| compatibility | `兼容性`(`兼容 Sillytavern…`、`即插即用兼容`) |

其他用語(僅見於 zh 版):`高性价比`(cost-effective)、`负载均衡`(load balancing)、`量化`(quantization)、`微调`(finetune)、`提示词`(prompt)、`端点`(endpoint)、`前端`(frontend)、`热切换`(hot-swap)、`百万像素`(megapixel,`每次生成最多 3 百万像素`)、`本地`(local,`本地安全服务器`)。

**Source:** https://www.arliai.com/zh 、 https://www.arliai.com/zh/pricing 、英文對照詞出自英文模型頁導覽列與 JSON-LD:https://www.arliai.com/models/textgen-models

## 3. zh pricing 內容與 EN 版差異對照

### 3.1 zh pricing 頁面內容

- `<title>`:`AI API 定价与无限套餐 - Arli AI`
- meta description:`比较 Arli AI 从每月 $15 到 $160 的套餐:无限请求、最高 512K 上下文、图像生成和零日志隐私。`
- 年繳優惠橫幅:`按年付费可享 10% 优惠`;切換鈕:`按月` / `按年`
- H1:`套餐`;方案分組標題:`个人`(Core、Plus)與 `高级用户`(Pro、Max)

四個方案的頁面資料(逐欄照錄):

| 方案 | 月費 | 請求 | 並行 | 優先級 | 模型上限 | 上下文上限 | 圖像生成 |
|---|---|---|---|---|---|---|---|
| Core | $15/月 | 无限 Token!、无限请求! | 一次 1 个请求 | 标准优先级 | 可使用最高 552B 模型 | 最多 32K (32768) 上下文 Token | 每次生成最多 3 百万像素 |
| Plus | $20/月 | 无限 Token!、无限请求! | 一次 1 个请求 | 标准优先级 | 可使用最高 552B 模型 | 最多 128K (131072) 上下文 Token | 每次生成最多 3 百万像素 |
| Pro | $30/月 | 无限 Token!、无限请求! | 2 个并行请求 | 高优先级 | 可使用最高 552B 模型 | 最多 256K (262144) 上下文 Token | 每次生成最多 6 百万像素 |
| Max | $160/月 | 无限 Token!、无限请求! | 6 个并行请求 | 高优先级 | 可使用最高 552B 模型 | 最多 512K (524288) 上下文 Token | 每次生成最多 6 百万像素 |

### 3.2 與 EN 版的差異對照

> [UNAVAILABLE on 2026-12-07] 英文版 `/pricing` 頁面不在本地快照中,無法逐欄比對英文版方案內容。以下僅列出**快照內可驗證**的觀察。

| 面向 | zh 版呈現 | EN 版對照(快照內證據) |
|---|---|---|
| 方案名稱 | Core / Plus / Pro / Max **保留英文,不翻譯** | 同名(方案名為品牌詞,zh 直接沿用) |
| 分組標題 | `个人`、`高级用户` | EN 對應詞未在快照中(EN pricing 頁缺);zh 首頁標語 `面向高级用户的 AI 推理平台` 顯示 `高级用户` 對應 advanced users |
| 頁尾標語 | 保留英文原文 `Unlimited. Zero-Log. Monthly Pricing.`,未翻譯 | EN 模型頁頁尾同樣顯示此英文標語 |
| 價格與數字 | $15/$20/$30/$160、32K/128K/256K/512K、552B、3/6 百萬像素 | EN 對照 [UNAVAILABLE on 2026-12-07];可交叉驗證的是 zh 首頁 CTA `每月仅需 $15 起` 與 zh pricing desc `$15 到 $160` 一致 |
| 導覽列 | `图像编辑`、`图像放大`、`图像解析` 已翻譯,但 `Image Control` 保留英文 | EN 導覽列五項全為英文:Image Generation / Image Editing / Image Control / Image Upscaling / Image Interrogation |
| 首頁 FAQ 標題 | 保留英文 `Frequently Asked Questions`,問答內容為簡體 | — |
| 模型名稱大小寫 | zh 首頁寫 `Deepseek-V4.1-Flash-1017`(s 為小寫)、`GLM-4.6-Derestricted`(無 -v5) | EN 模型頁列表為 `DeepSeek-V4.1-Flash-1017`、`GLM-4.6-Derestricted-v5`(大小寫與後綴不一致) |
| 套餐名單不一致 | zh FAQ 答案提及 `Starter、Core、Plus、Pro、Max` 五個常規套餐 | zh pricing 頁僅列出 Core / Plus / Pro / Max 四案;`Starter` 未出現在定價頁 |

**Source:** https://www.arliai.com/zh/pricing 、 https://www.arliai.com/zh 、 https://www.arliai.com/models/textgen-models

## 4. hreflang 與語系架構觀察

- 兩個 zh 頁面的 `<link rel="alternate" hrefLang>` 結構相同,僅提供五個語系 + x-default:
  - `en` → `https://www.arliai.com`(pricing 頁為 `/pricing`)
  - `ja` → `/ja`、`id` → `/id`、`ko` → `/ko`
  - `zh` → `/zh`(pricing 頁為 `/zh/pricing`)
  - `x-default` → 英文版
- **沒有 `zh-TW`、`zh-HK` 或 `zh-Hant` 變體**。網站唯一的中文版本就是 `/zh`,其內容為**簡體中文**(图像、无限、联系、隐私、服务器 等簡體字),`<html lang="zh">` 也只標 `zh` 而非 `zh-CN`。
- 導覽列的語言切換器同樣只提供五個選項:`EN / JP / ID / KO / ZH`(zh 版顯示為 `语言::EN JP ID KO ZH`,EN 版為 `Language::EN JP ID KO ZH`;兩版第一個選項前都多了一個冒號,應為模板瑕疵)。
- 模型頁(如 `/models/textgen-models`)的 hreflang 亦為同一組五語言架構,即中文使用者從搜尋引擎進任何頁面都只會被導向簡體版。
- 對 zh-TW 讀者的含義:官網沒有繁體中文版;閱讀 `/zh` 需自行做簡繁轉換,且部分術語用法是中國大陸慣用語(見下一節對照表)。

**Source:** https://www.arliai.com/zh 、 https://www.arliai.com/zh/pricing 、 https://www.arliai.com/models/textgen-models

## 5. zh-TW 讀者術語對照表(簡體原文 → 建議繁體譯法)

下表左欄為官網 zh 版實際出現的簡體用語,右欄為建議的繁體中文譯法(以台灣技術圈慣用為準);備註說明差異要點。

| 簡體原文(zh 版) | 建議繁體譯法(zh-TW) | 備註 |
|---|---|---|
| 无限制 | 無限制 | |
| 零日志 | 零日誌 | 「日志」在台灣慣稱「日誌/紀錄」 |
| 推理 | 推論 | 台灣 AI 圈慣用「推論」 |
| 无限 | 無限 | |
| 无速率限制 | 無速率限制 | |
| 上下文 | 上下文 | 台灣 AI 圈亦通用 |
| Token(保留英文) | Token(建議保留) | 台灣圈一般不翻譯;必要時註記「詞元」 |
| 文本生成 | 文字生成 | 台灣慣用「文字」多於「文本」 |
| 文本模型 | 文字模型 | |
| 文本生成指南 | 文字生成指南 | |
| 图像生成 | 圖像生成 | |
| 图像编辑 | 圖像編輯 | |
| 图像放大 | 圖像放大 | upscale;亦可作「影像放大」 |
| 图像解析 | 圖像反推(提示詞解析) | 原文為 Image Interrogation;台灣「解析」常指 resolution,易混淆,建議加註 |
| Image Control(未翻譯) | 圖像控制 | zh 版保留英文,建議補譯 |
| 嵌入模型 | 嵌入模型 | embedding;台灣亦常說「向量嵌入模型」 |
| 决策模型 | 決策模型 | |
| 排行榜 | 排行榜 | LLM 排行榜 |
| API 性能 | API 效能 | 台灣慣用「效能」 |
| 定价 | 定價 | |
| 套餐 | 方案 | 台灣訂閱制服務慣用「方案」而非「套餐」 |
| 按月 / 按年 | 按月 / 按年(或月繳 / 年繳) | |
| 并行请求 | 並行請求 | |
| 一次 1 个请求 | 一次 1 個請求 | |
| 标准优先级 / 高优先级 | 標準優先順序 / 高優先順序 | 台灣慣用「優先順序」 |
| 可使用最高 552B 模型 | 可使用最高 552B 模型 | |
| 百万像素 | 百萬像素 | |
| 角色扮演 | 角色扮演 | |
| RP 聊天 | RP 聊天 | |
| 编程 | 程式設計 | 台灣慣用「程式」 |
| 编程代理 | 程式開發代理(coding agent) | 台灣也常直接沿用英文 coding agent |
| 快速开始 | 快速入門 | 亦可「快速上手」 |
| API 参考 | API 參考文件 | |
| 多模型聊天 | 多模型聊天 | |
| 注册 / 登录 | 註冊 / 登入 | 「登录」台灣慣用「登入」 |
| 条款和条件 | 條款與條件(服務條款) | |
| 隐私政策 | 隱私權政策 | 台灣法定慣用「隱私權政策」 |
| 联系我们 | 聯絡我們 | 「联系」台灣慣用「聯絡」 |
| 热门模型 | 熱門模型 | |
| 兼容 / 兼容性 | 相容 / 相容性 | 台灣慣用「相容」 |
| 端点 | 端點 | endpoint |
| 前端 | 前端 | |
| 负载均衡 | 負載平衡 | 台灣慣用「負載平衡」 |
| 量化 | 量化 | quantization |
| 微调 | 微調 | finetune |
| 提示词 | 提示詞 | prompt;台灣部分社群稱「咒語」,正式文件建議「提示詞」 |
| 热切换 | 熱切換 | hot-swap |
| 提取 LoRA | 擷取 LoRA | |
| 服务器 | 伺服器 | |
| 自行托管 | 自行架設 | |
| 存储 / 存储介质 | 儲存 / 儲存媒體 | |
| 设备 | 裝置 | |
| 响应速度 | 回應速度 | |
| 高性价比 | 高 CP 值 | 台灣口語慣用;正式可作「高性價比」 |
| 实用链接 | 實用連結 | 「链接」台灣慣用「連結」 |
| 主要页面 | 主要頁面 | |
| 关注我们 | 追蹤我們 | 社群媒體情境台灣慣用「追蹤」 |
| 订阅 | 訂閱 | |
| 优惠 | 優惠 | |
| 保留所有权利 | 版權所有 | 台灣頁尾慣用「版權所有」 |

**Source:** https://www.arliai.com/zh 、 https://www.arliai.com/zh/pricing

## 6. 其他雜項觀察

- zh 版頁尾、導覽列結構與英文版相同,但仍有**漏翻譯**的區塊:`Image Control` 導覽項、`Frequently Asked Questions` 標題、頁尾標語 `Unlimited. Zero-Log. Monthly Pricing.`
- zh 版數字格式沿用西式:`512K (524288) Token`、`$15/月`,千位分隔用逗號(`131072`、`262144`、`524288` 直接照錄,無分隔符)
- zh 首頁 hero 的 CTA 連結指向 `/advanced-chat` 與 `/image-generation`(無語系前綴),而定價按鈕為 `/pricing?lang=zh` —— 語系傳遞方式混用(路徑前綴 `/zh/...` 與 query `?lang=zh` 並存)
- 快照中 zh 頁面的「热门模型」卡片區為空容器,表示該區塊由 client 端 JavaScript 載入;靜態 HTML 抓取無法取得熱門模型名單

**Source:** https://www.arliai.com/zh 、 https://www.arliai.com/zh/pricing
