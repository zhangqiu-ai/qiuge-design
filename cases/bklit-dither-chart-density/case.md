---
title: Bklit 用 Dither 密度漸變填充圖表，保留明確數值通道
kind: product
product: Bklit UI
author: uixmat
platforms: [web]
tags: [data-display, visual, accessibility]
source: https://bklit.com/docs/utility/dither
date: 2026-12-08
published_at: 2026-12-08T01:53:38Z
missing: ["images: 文件 HTML 與範例程式碼已讀；Dec8 瀏覽器連線兩次逾時；Dec9 iab 不可用且瀏覽器清單為空。已補官方靜態分享圖，尚未取得完成渲染的範例截圖"]
---

## 問題

圖表想採用像素化的漸層風格時，如何讓紋理遵循資料形狀，同時避免稀疏填色讓邊界與數值難以辨讀？

## 做法

本卡依據[官方 Dither 文件](https://bklit.com/docs/utility/dither)的說明、參數表與範例程式碼。**尚未看見瀏覽器完成渲染的範例畫面**；以下是文件可直接支持的配置方法，不是產品操作或視覺驗收結果。

- 以 Bayer 矩陣決定方形格是否顯色，透過格子密度形成漸變；`cell` 控制格距、`gap` 控制間隙、`gamma` 控制密度曲線。文件預設格距為 3 px，矩陣為 8。
- 面積圖的填色在曲線下方較密、向基線變稀。官方 Stacked area 範例用 `cell: 2, relative: 1`，讓每層緊鄰自身曲線的部分保持實色；保留 Grid、XAxis 與 ChartTooltip。
- 長條圖把高密度端放在資料值末端、低密度端放在基部。Horizontal bars 範例指定 `orientation="horizontal"`、`cell: 3, gap: 1`，並保留座標軸與 tooltip。文件說明其右端較密；此處未以渲染畫面核對。
- 圓餅用 `radial` 從中心到外緣改變密度；甜甜圈可將 `from: 1, to: 0.15` 反向配置，讓內緣較實。環形進度則用 `angular`，將 `span` 設成該環代表數值的弧長，使紋理由起點向進度頭端變密。
- 官方 Flat tones 範例以同色、四個固定密度 `1 / 0.7 / 0.45 / 0.25` 區分區塊，提供不增加色相的變體。
- 文件明確將 Dither 定位為裝飾：保留 tooltip、圖例或數值標籤；當稀疏區太淡時，保留或提高底層 `tint`（預設 0.1），讓整體形狀仍可辨讀。

[Kubai 的推薦貼文](https://x.com/Kubai087/status/2130118576447381899)只用於發現來源。`published_at` 記錄該貼文時間；官方文件沒有可核對的發布日期，不能將貼文日期當作文檔或功能首發日期。

## 為什麼有效（推論）

- 讓密度變化順著曲線、長條值端或圓弧方向，可能使裝飾紋理與圖表結構一致，減少任意漸層造成的方向混淆。
- 紋理與數值通道分工，能避免要求使用者只靠像素疏密估算精確值；這是設計推論，沒有比較測試證明易讀性提升。

## 借鑑要點

- **適合**：希望加入像素質感、同時仍提供座標與明確數值的分析面板。
- **不適合**：只能靠填色讀值、密度很低又缺乏邊界，或縮得太小無法辨認格子的圖表。
- **移植時注意**：先保留形狀、標籤與 tooltip，再調密度。依圖表方向選 linear／radial／angular；檢查低密度區的對比。官方建議大圖 `cell >= 2`，但本次沒有實測效能，不把該建議寫成測試結果。

## 2026-12-09 補證：官方靜態分享圖

![官方 Dither 面積圖分享圖](01-official-dither-og.png)
*官方文件的分享圖：深色斜視圖表中，紫色面積曲線下以方格填色，曲線附近較密、向下較疏，另可見虛線格線與日期標籤。*

此圖來自[官方靜態圖片](https://bklit.com/og-images/v9/docs/dither.png)，可作為像素密度填色的視覺參考；分享圖的透視與明暗處理不代表實際文件範例狀態，也不足以驗證 tooltip、長條圖方向、各項參數效果或可讀性。

本次官方文件 HTTP 200；browser 建立頁面回報 `Browser is not available: iab`，診斷瀏覽器清單為空，因此沒有取得完成渲染的範例截圖。不將 SSR 的 SVG 結構或靜態分享圖冒充實際渲染驗收。請見 [Dec9 證據紀錄](evidence-2026-12-09.json)；保留 Dec8 的原始失敗紀錄。
