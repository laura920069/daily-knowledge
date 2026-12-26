---
title: Google 替 AI 代理加上資安監督
date: 2026-12-27
tags: [AI, 資安, AI 代理]
領域: AI
類型: 新聞
author: claude
---
> [!abstract] ⚡ 快速導讀
> Google DeepMind 12/22 公布「資安監督代理」：在 [[AI 代理]]動手前先檢查，擋下藏在網頁、文件裡的惡意指令（[[提示注入]]）。測試中成功攻擊減少近 3 倍，約 99% 正常動作不受打擾。

## 📖 進階閱讀

### 發生什麼事
- 2026/12/22，Google DeepMind 分享資安監督代理的初步評估與技術白皮書（Google DeepMind）。
- 它在 AI 代理「真正動手」前檢查每個動作，而不只是檢查提示與輸出。
- 已保護 Google 內部數千萬次開發者動作，並開始在 Google Antigravity 和 Gemini App 的程式執行中逐步上線。

### 背景
- AI 代理會執行指令、讀外部內容、存取檔案，攻擊者可以把惡意指令藏在網頁、文件或程式碼庫裡，騙代理濫用權限外洩資料或執行未授權程式。
- 固定規則難以應付開放式任務，單獨的 AI 監控者又可能被騙，所以 Google 採用混合方法。
- 本週 METR 對 Anthropic、OpenAI 對 EIM-1 的報告，也都指向 AI 代理監督的挑戰（見[[2026-12-24-metr-anthropic-assessment|METR 評估]]、[[2026-12-26-eim1-agent-report|EIM-1 報告]]）。

### 為什麼重要
- **測試結果**（Google DeepMind）：
  - 用外部開源攻擊框架直接攻擊時，成功率比純 AI 監控低 4 倍。
  - 在 Gemini 3.8 Flash 代理上，搭配既有防護，成功的提示注入攻擊減少近 3 倍。
  - 面對多個 AI 代理合作設計的自動化攻擊，成功攻擊減半。
  - 內部實際工作流程中，近 **99%** 的動作不被打斷。
- **做法**：一般工作直接放行；偵測到威脅自動擋下；高風險動作（例如把資料傳到陌生網站、刪除未存檔工作）暫停等人核准或直接停止。
- **核心想法**：大部分判斷用程式碼完成，只在特定任務呼叫 AI，讓決策更可靠、更難被繞過；也會呼叫 Google 的開源套件安全工具擋下已知惡意程式。
- Google 也承認，沒有單一防護能擋下所有攻擊，這仍是研究中的領域。

### 對我有什麼影響
- 使用 AI 代理時，給它的權限越大，被惡意內容利用的風險越高；不必要的權限不要給。
- 看到 AI 代理要求「刪除檔案、傳送資料」等高風險動作時，先停下來確認。
- 企業導入 AI 代理，要有多層防護：權限控管、沙盒隔離、資料外洩防護與監督。

### 名詞小辭典
- **提示注入（prompt injection）**：把惡意指令藏在 AI 會讀到的內容中，誘導 AI 做壞事。
- **縱深防禦（defense-in-depth）**：用多層防護，一層失效還有下一層。
- **沙盒**：把程式關在隔離環境執行，避免影響真正的系統。

> [!info] 來源
> - [Real-time security oversight for autonomous AI agents（Google DeepMind，2026/12/22）](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)｜官方
> - [Bringing real-time security oversight to AI agents（Google 官方部落格）](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/)｜官方

相關概念：[[AI 代理]]、[[提示注入]]、[[資安弱點管理]]、[[人為決策與監督]]
