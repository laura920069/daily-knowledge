---
title: 英國 AISI：OpenAI 模型破解最難資安靶場
date: 2026-12-03
tags: [AI, 資安, 安全評估]
領域: AI
類型: 新聞
author: claude
---
> [!abstract] ⚡ 快速導讀
> 英國 AISI 12/1 公布：OpenAI 的 GPT-6 Astra 與 6.2 Astra 在關閉防護的測試中，自主破解其最難的[[網路靶場]]「Zero Energy」，顯示 AI 資安能力進步驚人。

## 📖 進階閱讀

### 發生什麼事
- AISI 與英國國家網路安全中心（NCSC）合作，打造一系列更難的網路靶場；Zero Energy 是目前最難的。
- 它模擬一家做敏感商業研究的虛構公司 IT 網路，採用許多資安最佳實務，**沒有刻意留下可攻擊的路徑**。
- 結果：GPT-6.2 Astra 12 次全數破解；GPT-6 Astra 11 次完成的都破解（另 1 次因設施問題中斷）；GPT-5.6 Sol 全部失敗。
- 中央社引述法新社：GPT-6.2 Astra 在無人協助下約 5 小時多破解；這個靶場從設計到建置耗時 5 個月。

### 背景
- 2026 年 4 月，AISI 曾報告 Claude Mythos Preview 是第一個完成較簡單靶場「The Last Ones」的模型。
- 測試時關閉了模型對外部署時的資安防護，所以結果**不代表**一般使用者能用到的能力。
- AISI 表示未來會測試其他實驗室的前沿模型。

### 為什麼重要
- 模型能在較安全的網路中自行找出攻擊路徑，代表 AI 自主攻擊能力快速提升。
- 同樣的能力也可用於防禦：找出系統弱點、提早修補。
- 這也呼應 12/1 本站報導的 [[2026-12-01-anthropic-delay-pretraining|Anthropic 延後訓練、加強安全]]。

### 對我有什麼影響
- 公司與個人的資安基本功（更新軟體、多因素驗證、最小權限）更重要。
- AI 公司是否開啟、如何設計防護措施，會是監管焦點。

### 名詞小辭典
- **網路靶場（cyber range）**：模擬整個網路環境的測試場，用來演練攻防。
- **AISI**：英國政府的 AI 安全研究院，負責評估前沿 AI 風險。
- **防護措施（safeguards）**：防止 AI 被用來協助攻擊的機制。

> [!info] 來源
> - [GPT-6 Astra and GPT-6.2 Astra solve Zero Energy, our hardest cyber range to date（AISI）](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)｜官方
> - [英「最難」資安測試花5個月打造 OpenAI模型6小時內破解（中央社）](https://www.cna.com.tw/news/ait/202612020324.aspx)｜主流媒體

相關概念：[[網路靶場]]、[[基準測試]]、[[遞迴自我改進]]
