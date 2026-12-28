---
title: SnipTick：把截圖標註工具貼在選取範圍旁
kind: product
product: SnipTick
author: Soaring Labs
platforms: [macos]
tags: [content-editing, feedback, accessibility]
source: https://x.com/Kubai087/status/2133765422281597281
date: 2026-12-26
published_at: 2026-12-18T03:24:54.773Z
missing: ["interaction: 官方圖示為靜態指南圖，未驗證工具列操作、儲存或取消結果", "source-post-media: Kubai 引用的原帖圖片未取回；本卡使用 SnipTick 官網指南圖"]
---

## 問題

截圖標註需要在大畫布上精確指出內容，也要能快速切換標記工具並完成或放棄編輯。

## 做法

![](01-annotation-toolbar.png)
*SnipTick 官網指南圖：圖表截圖被框選，箭頭工具在貼近選取區下方的浮動工具列中高亮。*

- 選取框沿截圖內容外圍描出邊界，角落顯示選取尺寸；工具列緊貼選取範圍下緣，讓標註控制和目標保持同一視野。
- 工具列依序展示矩形、圓形、箭頭、自由筆、遮蔽、文字與復原等控制；分隔線後另有文字辨識、翻譯及長截圖相關圖標。
- 右側以 X 和勾選按鈕呈現取消與完成的選擇。這是官網靜態指南畫面，不能據此確認實際點擊後的行為。
- SnipTick 官網將產品描述為 macOS 截圖工具，列出標註、遮蔽、OCR、翻譯及並排釘選等功能；此處只記錄畫面中可見的標註狀態。

## 為什麼有效（推論）

- 工具列貼近選取區，可減少視線在畫布與固定側欄之間移動；完成與取消同列呈現，也讓編輯收尾選擇容易找到。這些是由靜態佈局推論，未經操作測試。

## 借鑑要點

- **適合**：需要在截圖或局部畫布上做快速標註，且工具會依選取狀態才出現的編輯器。
- **不適合**：工具數量很多、浮動列會遮住主要內容，或使用者需要長時間切換多組屬性的複雜編輯器。
- **移植時注意**：讓工具列錨定選取區並避開內容；以文字標籤或輔助提示補足圖標語義，另外測試小視窗、鍵盤操作與工具列遮擋。

## 來源

- [SnipTick 官網](https://sniptick.soaring-labs.com/)（產品描述與指南圖）
- [Kubai 引用帖](https://x.com/Kubai087/status/2133765422281597281)（提及接入 Kubai icons 與 Layered 類型圖標展示調整）
- [原作者 Ethan Liu 的帖](https://x.com/peekbomb/status/2133763743922459132)（官方 X oEmbed 可讀到「給 SnipTick 也加上了 Kubai icons」，並提及再次優化 Go 上 Layered 類型圖標的展示效果與效能；原帖附圖本次仍未取回，因此不把這項圖標更新描述成已觀察到的畫面）
