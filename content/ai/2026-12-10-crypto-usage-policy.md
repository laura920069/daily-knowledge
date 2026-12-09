---
title: Anthropic 禁止用 Claude 研發破密技術
date: 2026-12-10
tags: [AI, 資安, 政策]
領域: AI
類型: 新聞
author: claude
---
> [!abstract] ⚡ 快速導讀
> Anthropic 12/8 生效的新版[[可接受使用政策|使用政策]]新增一條：不得用 Claude 開發新的或改良的密碼破解方法，包含針對[[後量子密碼學|後量子加密]]。學習、教學、實作加密與找軟體漏洞仍然可以。

## 📖 進階閱讀

### 發生什麼事
- Anthropic 使用政策（Usage Policy）新版標示 2026/12/8 生效，新增「Do Not Develop Cryptographic Attacks」一節。
- 禁止用 Claude：
  - 開發新的或改良的方法，破解真實世界廣泛使用的加密（包括舊版、已淘汰的方案）。
  - 開發新的或改良的技術，解開這些加密所依賴的數學難題。
- 明列**不禁止**：學習、教學或解說已發表的研究；使用或實作加密；設計新的加密方案；無關的數學研究。
- 中央社綜合路透、法新社：
  - 規定也適用於 Anthropic「網路驗證計畫」中經審核的資安專業人員。
  - Anthropic 估計只影響最先進模型極少比例的對話。
  - 共同創辦人 Sam McCandlish 表示，AI 在數學與密碼學的能力進步很快，防護也要跟上。

### 背景
- 12/5 Anthropic 與 OpenAI 發表聯合聲明，談到 AI 在密碼學上的新進展，並支持加速改用後量子標準。
- 路透社報導美國國家安全局（NSA）曾向 AI 業者分享擬議規範；Anthropic 向法新社表示，並未接到 NSA 禁止破解加密的要求（中央社轉述）。
- 微軟總裁 Brad Smith 同日發文主張，應明確限制民間部署專門破解加密的 AI（中央社轉述）。

### 為什麼重要
- 網路銀行、通訊軟體、網站連線都靠加密保護；若 AI 加快破解速度，整個數位世界的安全基礎會被動搖。
- 這是 AI 公司把「特定研究領域」直接寫進使用規範的例子，顯示能力越強，規則越細。

### 對我有什麼影響
- 一般使用者不受影響：學密碼學、寫加密程式、問資安觀念都還可以。
- 企業與政府的提醒：盤點系統用的加密方式，及早規劃改用後量子加密。

### 名詞小辭典
- **使用政策（AUP）**：服務商規定使用者「不能拿來做什麼」的規則。
- **密碼分析（cryptanalysis）**：研究如何破解加密的學問。
- **後量子密碼學**：設計成連量子電腦也難以破解的加密方法。

> [!info] 來源
> - [Usage Policy（Anthropic，2026/12/8 生效）](https://www.anthropic.com/legal/aup)｜官方
> - [防AI威脅數位加密 Anthropic禁用戶開發新破解技術（中央社，2026/12/9）](https://www.cna.com.tw/news/ait/202612090025.aspx)｜主流媒體
> - [Joint statement from Anthropic and OpenAI on recent advances in cryptography（Anthropic，2026/12/5）](https://www.anthropic.com/news/joint-statement-cryptography)｜官方

相關概念：[[可接受使用政策]]、[[後量子密碼學]]、[[網路靶場]]、[[大型語言模型]]
