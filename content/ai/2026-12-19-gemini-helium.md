---
title: Google 推快又省的 Helium
date: 2026-12-19
tags: [AI, 模型]
領域: AI
類型: 新聞
author: claude
---
> [!abstract] ⚡ 快速導讀
> Google 12/18 推出 Gemini Helium，主打快速、便宜、適合大量任務。官方說它和上一代一樣聰明，輸出 [[Token 與推論成本|token]] 卻少 40% 以上，也適合當 [[AI 代理]]的子代理平行分工。

## 📖 進階閱讀

### 發生什麼事
- 2026/12/18，Google DeepMind 發表 **Gemini Helium**，主打速度、效率與大量重複性工作（Google 官方部落格）。
- 開放管道：Gemini API、Google AI Studio、Gemini App 與 Google 搜尋；付費方案 Google AI Pro、Ultra 用戶也可使用。
- 價格：每 100 萬個輸入 token 1.5 美元、輸出 token 7.5 美元；可一次讀入 100 萬 token 的內容。

### 背景
- 大公司常把模型分成「大而強」和「小而快」兩種：難題交給大模型，量大、規則清楚的工作交給小模型。
- Helium 屬於後者，官方比較的對象是上一代 Gemini Hydrogen。
- 官方舉例：由較大的 Gemini Neon 規劃，同時派出 25 個 Helium 平行測試遊戲找 bug，再由 Neon 修正。

### 為什麼重要
- **同樣聰明、更省**：官方說在預設思考設定下，Helium 的智力分數追平 Hydrogen，輸出 token 少 40% 以上。
- **寫程式更快**：內部即時寫程式測試中，中等思考設定下估計成本降 20%–30%；最高設定下完成速度最多快 2 倍。
- **少做多餘的事**：和 Hydrogen 比，未被要求的動作減少一半以上，捏造的說法減少近一半；工程師取消或還原它修改的比例少 40%。
- **安全程式碼**：在 Google 內部的安全程式碼測試中得分 7.5%，Hydrogen 為 1.5%。數字都偏低，代表「一開始就寫出安全程式」仍是難題。
- 以上都是 Google 自己的測試，尚待第三方驗證（見[[基準測試]]）。

### 對我有什麼影響
- 一般使用者：在 Gemini App 和搜尋裡，回答可能變快；查資料、整理筆記、比較保險方案等日常工作更順。
- 上班族：AI 代理會越來越像「一個主管帶一群助理」，大模型分派、小模型執行。
- 看新聞時：「便宜」通常是用 token 計價，比較模型時要看同一件事總共用了多少 token。

### 名詞小辭典
- **Token**：模型處理文字的最小單位，也是計價單位。
- **子代理（subagent）**：被主要 AI 代理派去做某一小段工作的 AI。
- **思考設定（thinking level）**：讓模型回答前想多久；想越久通常越準，但越慢越貴。

> [!info] 來源
> - [Introducing Gemini Helium（Google，2026/12/18）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)｜官方
> - [Google 官方部落格 RSS（發布日期）](https://blog.google/rss/)｜官方

相關概念：[[大型語言模型]]、[[AI 代理]]、[[基準測試]]、[[Token 與推論成本]]
