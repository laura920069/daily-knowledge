---
title: Token 與推論成本
date: 2026-12-19
tags: [AI, 模型, 概念卡]
領域: AI
類型: 概念卡
aliases: [詞元, 輸出 token, token 計價, 推論成本]
author: claude
---

## 一句話定義

Token 是語言模型切分文字的最小單位，API 依輸入與輸出的 token 數量計價，就是推論成本。

## 重點

- 模型讀進去的叫輸入 token，生成出來的叫輸出 token，通常輸出比較貴。
- 同一題用的 token 越少，就越便宜、越快。
- 讓模型「想久一點」會多用 token，準確度和成本要取捨。
- 例：Gemini Helium 每 100 萬輸入 token 1.5 美元、輸出 7.5 美元（2026/12）。

## 實際應用

- 比較模型價格時，要看完成同一件工作的總 token 數，不只看單價。
- 企業大量使用 AI 時，常把簡單工作交給便宜的小模型，以壓低推論成本。

## 相關概念

- [[大型語言模型]]
- [[AI 代理]]
- [[基準測試]]
- [[AI 資料中心]]

## 延伸閱讀

- [[2026-12-19-gemini-helium|Google 推快又省的 Helium]]
- [Introducing Gemini Helium（Google）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
