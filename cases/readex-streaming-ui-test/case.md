---
title: "Readex 示例：用多種元件檢查串流介面"
kind: concept
product: null
author: "Nian（@Eric_Xtwi）"
platforms: [web]
tags: [ai-chat, feedback, data-display]
source: https://x.com/Eric_Xtwi/status/2135000988016890062
date: 2026-12-23
published_at: "2026-12-21"
missing: ["影片取樣未驗證程式實作、所有互動與效能"]
---

## 問題

生成式回答逐步出現時，圖表、控制與展開狀態可能閃動或重置。

## 做法

示例依序展示指標卡、計數按鈕、公式與曲線、圖表、圖片佔位及展開區。公式旁有 a、b、c 滑桿；不同影格中曲線與公式數值改變。圖表標示模擬資料，展開區保留各項進度。

![指標逐步出現](01-partial.jpg)
*指標卡先顯示部分數值。*

![公式與曲線](02-formula.jpg)
*滑桿與曲線放在同一區塊。*

![圖表與佔位](03-chart-placeholders.jpg)
*圖表下方有三個圖片佔位。*

![展開區與波形](04-expanded.jpg)
*科目進度區展開後，下一區顯示波形。*

## 為什麼有效（推論）

- 把不同複雜度的元件放入同一測試，可協助觀察串流時的版面變化。

## 借鑑要點

- **適合**：生成式 UI 的回歸測試設計。
- **不適合**：將示例數值當成真實效能。
- **移植時注意**：另外驗證中途操作、焦點、錯誤與完成狀態。

素材見[證據](evidence.json)。
