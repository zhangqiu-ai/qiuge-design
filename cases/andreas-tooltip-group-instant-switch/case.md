---
title: Andreas 工具列 Tooltip 比較：首次等待，組內切換立即接續
kind: concept
product: null
author: "Andreas（@andreaskruszaki）；Kubai087 引用評論"
platforms: [web]
tags: [feedback, navigation, accessibility]
source: https://x.com/andreaskruszaki/status/2131340466368983234
published_at: "2026-12-11T10:49:00+00:00"
date: 2026-12-14
missing: ["verification: 僅觀察作者 Before／After 示範，未操作互動版本或量測實際延時；鍵盤、觸控、離組重置及水平捲動未驗證"]
---

## 問題

使用者已經開始逐一閱讀工具列提示，橫向移到下一個圖標時，如果每個提示都重新等待，就會跟不上掃視順序。

## 做法

![](01-comparison.png)
*0 秒：兩列同樣的格式工具列並排；左側 Before 標示 transition-delay: 500ms，右側 After 已顯示 Underline。*

![](02-comparison.png)
*0.5 秒：游標移至刪除線，左側沒有提示，右側顯示 Strikethrough。*

![](03-comparison.png)
*1 秒：游標繼續移至連結，右側立即換成 Link，左側仍沒有提示。*

![](04-comparison.png)
*3 秒：游標停在 Italic 後，左側提示開始淡入，右側已清楚顯示 Italic。*

- 兩側同時呈現相同圖標與游標位置，讓提示有沒有追上目標可以直接對照。
- 作者說明首次仍等待，其後同組接續項目立即顯示；After 畫面標示 `[data-instant] { transition-duration: 0ms }`。這是影片與原文列出的規格，沒有檢查實作，不能只靠這行 CSS 就斷定完整計時狀態已實現。
- 原片可見離開工具列後提示消失，再回到另一圖標；未量測離組後多久重置。沒有展示提示框沿整個群組連續滑行、彈簧變形或實際頁面水平捲動，不從其他回覆混入這些特性。

## 為什麼有效（推論）

- 首次延時可抑制路過時的干擾，而組內接續顯示可能減少重複等待；並排同時播放讓這個差異容易觀察。
- 沒有使用測試或延時量測，不能把作者給的 500ms 當作所有產品的最佳值。

## 借鑑要點

- **適合**：格式、繪圖等密集圖標工具列，已觸發首個提示後需要逐項探索。
- **不適合**：只有懸停後才看得到必要說明，或把滑鼠提示作為觸控與鍵盤唯一入口。
- **移植時注意**：把首次等待、群組內接續與離組冷卻分開處理；補鍵盤焦點與可查閱名稱。若要連續移動同一提示框，需另外定義位置、尺寸與取消規則，本來源未展示。

## 來源與核對

[Andreas 原帖](https://x.com/andreaskruszaki/status/2131340466368983234)於 2026-12-11 10:49:00 UTC 發布，原文：「Wait on the first one, then show the rest at once」。[Kubai 引用帖](https://x.com/Kubai087/status/2131935123679613357)於 2026-12-13 02:11:57 UTC 發布，其官方 SSR `quoted_tweet_results.rest_id` 確認指向此原帖。不是 [Brand Generator 推薦帖](https://x.com/Kubai087/status/2131933312604414446)的回覆、引用或相同媒體；後者只連到品牌素材工具。

Kubai 用「橫向滾動」描述並排內容的提示連續性；實際影片觀察到的是游標掃過固定工具列，因此本卡只記錄已看到的組內切換。其直接回覆連回[025 懸停時序](../kubai-999-025-hover-timing/case.md)，原則相關，但本卡保留 Andreas 這一個獨立的 Before／After 比較流程，不當成 025 的新版本或 Kubai 原創。

直接讀取兩位作者的官方頁面 SSR，取各帖較完整版本；canonical 為 `2131340466368983234`，影片 ID `2129513366653669376`、8 秒、3840×2160。以每 0.5 秒接觸表觀察全段，保留 0、0.5、1、3 秒四張，裁切 x=60、y=420、w=3720、h=1320 後縮至 1860×660，保留兩側與標籤。公開來源是設計示範，未指向上線產品，故標 concept。URL、時間、裁切與 SHA256 見 [evidence-2026-12-14.json](evidence-2026-12-14.json)。
