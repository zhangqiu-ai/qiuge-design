---
title: "Lumi：在對話內呈現生成的圖表回答"
kind: concept
product: "Lumi"
author: "HeyXiaoDuo_（@xiaoduoya_）"
platforms: [web]
tags: [ai-chat, data-display]
source: https://x.com/xiaoduoya_/status/2134619513270501861
date: 2026-12-22
published_at: "2026-12-20"
missing: ["僅取得原帖靜態圖片，未驗證圖表互動、匯出及開源範圍"]
---

## 問題

使用者請求分析數列時，純文字難以同時呈現趨勢與摘要數值。

## 做法

原帖示例在對話中輸入七天報名人數，回答先描述起訖值與增幅，再以卡片顯示折線、日期與累計數字。圖表末端有圓點，旁邊顯示對應日期與值；輸入區保留補充或糾正的入口。

![對話回答包含折線圖與累計摘要。](01-chart-answer.jpg)
*圖表卡將趨勢線、日期、累計與平均放在同一區塊。*

## 為什麼有效（推論）

- 文字摘要與圖形並列，可能方便讀者核對趨勢與總量。

## 借鑑要點

- **適合**：根據明確數列產生的簡單分析。
- **不適合**：資料來源或單位不清楚的回答。
- **移植時注意**：核對數值、日期及百分比，提供可讀的資料表與修正方式。

[作者原帖](https://x.com/xiaoduoya_/status/2134619513270501861)引用 [ChatGPT Intelligent UI 發布帖](https://x.com/OpenAI/status/2107894997538525580)。本圖為作者示例。
