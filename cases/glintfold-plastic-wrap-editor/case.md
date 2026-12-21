---
title: "Glintfold：用分割預覽調整塑料薄膜並分開匯出"
kind: product
product: "Glintfold"
author: "Hazymoon（@Ice_Hazymoon）"
platforms: [web]
tags: [content-editing, visual, forms]
source: https://x.com/Ice_Hazymoon/status/2134174511138480552
date: 2026-12-21
published_at: "2026-12-19T06:30:29.157+00:00"
missing: ["匯出：未驗證透明層、解析度及實際輸出"]
---

## 問題

在圖片上加薄膜效果時，反光與折痕可能蓋住原圖，創作者需要同時看見調整結果與原始內容。

## 做法

工作區左側顯示圖片，Split 模式以可見的垂直分界與圓形把手對照效果。右側列出 Film、Wrap、Split、Original，並提供預設素材、折痕類型、Intensity 與 Fold density。下方把 Texture & Seal、Light & Refraction 等設定收合，底部區分 Overlay PNG 與 Export PNG。

![官方編輯器的分割預覽顯示薄膜反光，右側列出材質與匯出控制。](01-split-editor.png)
*官方編輯器的分割預覽顯示薄膜反光，右側列出材質與匯出控制。*

## 為什麼有效（推論）

分割對照可能讓細微反光更容易判讀；將透明覆蓋層與合成圖的匯出分開，有助於對應不同後製用途。

## 借鑑要點

- **適合**：照片後製、包裝預覽與材質效果編輯。
- **不適合**：只需快速套用固定濾鏡的單步流程。
- **移植時注意**：保留原圖與效果的切換，讓匯出選項說明是否包含底圖；低效能裝置應提供清楚的處理狀態。

## 來源與核實

[作者原帖](https://x.com/Ice_Hazymoon/status/2134174511138480552)與[官方編輯器](https://glintfold.z.tools/)。本次開啟網站觀察預設 Split 畫面，未測匯出。
