# 微軟總裁的「60 天」警告背後：當 AI 網攻從螢幕走進冷鏈與政府系統

本目錄收錄針對 RadarOnline 報導〈[Microsoft President Warns the U.S. May Have 60 Days Before Cyberattack](https://radaronline.com/p/microsoft-president-brad-smith-warns-america-may-have-60-days-before-cyberattack/)〉（2026-12-16）所製作的臺灣繁體中文深度導讀、全譯本與可查證研究帳本。導讀透過微軟《AI Safety Can't Wait》白皮書、*Fortune* 專訪、法國 CERT-FR／瑞士 BACS、馬里蘭州長辦公室與 OpenAI／METR 報告交叉核對，拆解「60 天風險判斷」與二手媒體混寫落差，並套用攻防四面向（攻擊／偵測／防禦／治理）整理可落地的資安控制點。

## 製作聲明

本導讀的研究、翻譯、寫作、查證、審稿與插圖皆由 **AI 模型**完成，並非人類分析，也沒有經過人工逐句校稿：

- **Gemini 4 Hydrogen (Medium)**：主控統籌、Google Search 查證、HTTP 200 來源核實、導讀撰稿、譯文整理、SVG 繪製與 HTML 建置驗收。
- **Codex (`gpt-6.1-terra`)**：獨立查證四項核心主張並取得多筆一手 URL，以及使用 `imagegen` 生成情境封面插畫。
- **Claude Opus**：套用 `is-mentor` 攻防四面向透鏡（`research/lens_is-mentor.md`），並依據 `editor-in-chief` 準則與 `source-ledger.md` 執行獨立事實審稿與去 AI 腔潤稿（`research/editor_pass.md`）。
- **限制註記**：`claude` 與 `copilot` CLI 於非互動查證階段因網頁權限受限未參與網路查證，已改由主控與 `codex` 雙軌核對並實測 HTTP 200；馬里蘭州事件「AI 驅動」技術細節與歐洲冷凍事件入侵途徑尚缺官方完整報告，內文已依來源等級降級標示。

## 檔案清單

- [brad-smith-ai-cyber-60-days.md](brad-smith-ai-cyber-60-days.md)：深度導讀正式 Markdown
- [index.html](index.html)：深度導讀獨立網頁（套用 `security-spec` theme）
- [translation-zh.html](translation-zh.html)：RadarOnline 原文繁體中文全譯本網頁
- [research/trans/article_zh_web.md](research/trans/article_zh_web.md)：繁體中文全譯本 Markdown
- [images/hero-60d.png](images/hero-60d.png)：情境封面插畫（16:9）
- [images/og-hero.jpg](images/og-hero.jpg)：社群分享預覽封面（1200×630）
- [images/fig-storm-chain-zh.svg](images/fig-storm-chain-zh.svg) / [images/fig-storm-chain-zh-mobile.svg](images/fig-storm-chain-zh-mobile.svg)：雙版結構圖（桌面 16:9 / 手機 9:16）
- [research/source-ledger.md](research/source-ledger.md)：證據帳本
- [research/lens_is-mentor.md](research/lens_is-mentor.md)：`is-mentor` 攻防四面向透鏡備忘
- [research/editor_pass.md](research/editor_pass.md)：Opus 獨立審稿與潤稿紀錄
- [research/workflow-log.md](research/workflow-log.md)：執行歷程紀錄

## 原始資料與重要來源

- **原始資料類型與網址**：英文新聞文章，[RadarOnline (2026-12-16)](https://radaronline.com/p/microsoft-president-brad-smith-warns-america-may-have-60-days-before-cyberattack/)
- **原始逐字稿**：不適用（本篇來源為文字新聞報導，非影音或逐字稿）
- **重要官方與第一手來源**：
  - [Microsoft Official Blog: AI safety can't wait (2026-12-08)](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
  - [Microsoft White Paper PDF: AI Safety Can't Wait](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf)
  - [Fortune: Brad Smith Interview (2026-12-10)](https://fortune.com/2026/12/10/microsoft-brad-smith-interview-ai-safety-accident-risk/)
  - [CERT-FR: Alerte CERTFR-2026-ALE-012](https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-012/)
  - [瑞士聯邦網路安全局 BACS 報告 (2026-12-10)](https://www.bacs.admin.ch/dam/en/sd-web/SrZt7FWjQoGM/20261210_Bericht_Cyberangriffe_Kuehlanlagen_EN.pdf)
  - [馬里蘭州長辦公室新聞稿 (2026-12-11)](https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc)
  - [OpenAI: The Hugging Face Incident and the Road Ahead (2026-08-26)](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)
  - [METR & Redwood Research Report (2026-08-26)](https://metr.org/hugging-face-incident-report-aug-2026.pdf)
  - [OpenAI: Self-generated prompt injections in compaction summaries (2026-09-16)](https://openai.com/safety-alignment/misalignment-reports/self-generated-prompt-injections-in-compaction-summaries/)

## 交付狀態

**已發布至 GitHub Pages**（2026-12-17）：

- **公開導讀網址**：https://lushinshang.github.io/brad-smith-ai-cyber-60-days/
- **繁體中文全譯本**：https://lushinshang.github.io/brad-smith-ai-cyber-60-days/translation-zh.html
- **GitHub Repository**：https://github.com/lushinshang/brad-smith-ai-cyber-60-days （commit `889513f`）
