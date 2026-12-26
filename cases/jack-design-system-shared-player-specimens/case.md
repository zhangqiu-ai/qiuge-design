---
title: "同一音樂播放器對照六套設計規範"
kind: "concept"
product: null
author: "jackluos (@jackluos3lpo)"
platforms: ["web"]
tags: ["visual", "data-display"]
source: "https://x.com/jackluos3lpo/status/2135264321584128336"
published_at: 2026-12-22T06:41:00.215Z
date: "2026-12-25"
missing: ["未取得 Skill 原始檔或重現結果；影片只抽查約每 3 秒一格"]
---

## 問題

把設計規範交給 AI 後，若只看文字或不同產品畫面，難以辨認規範如何改變相同介面的間距、版面與視覺層級。

## 做法

以下為原帖引用的 18 秒介面示範影片抽樣畫面。它展示同一音樂播放器在多個標示的設計規範下變化，不代表已驗證各規範的官方實作。

![](01-apple-safe-area.png)
*Apple／Safe area 樣本以置中的膠囊控制列呈現四個圖示，背景保留較大安全留白。*

![](02-google-adaptive-layout.png)
*Google／Adaptive layout 樣本把封面、曲名、波形和播放控制收在同一張橫向播放器卡。*

![](03-microsoft-spacing.png)
*Microsoft／4 px grid 樣本把五個方形控制圖示排成一列，並標出 8 px 間距。*

![](04-ibm-spacing-scale.png)
*IBM／Spacing scale 樣本將波形視覺化，並以 `$spacing-05 / 16 px` 標示刻度。*

![](05-atlassian-space-tokens.png)
*Atlassian／Space tokens 樣本以三列曲目卡和 space.100、space.200 切換控制呈現內容間距。*

![](06-ant-design-24-columns.png)
*Ant Design／24 columns 樣本把三張專輯卡放在欄位網格上，並標出 11、7、6 欄寬。*

- 六個畫面沿用音樂播放器情境，依序標記不同設計系統或規則；內容包括安全區、響應式版面、間距、空間 token 與欄位配置。
- 比較時固定產品情境，讓觀者把注意力放在卡片排列、間距標示和元件層級的差異。
- 影片未呈現生成指令、規範來源對照或實際響應式操作，本卡只記錄可見的比較呈現方式。

## 為什麼有效（推論）

- 共用同一播放器情境，能減少內容差異對視覺比較的干擾。逐一標示規範名稱與被展示的規則，也讓比較焦點較容易辨認。
- 這種展示本身不能證明畫面忠實遵循各設計系統，也不能替代在多尺寸與實際元件中的驗證。

## 借鑑要點

- **適合**：向團隊說明多套設計系統對同一產品情境可能造成的視覺差異，或作為早期方向討論素材。
- **不適合**：用短片樣張宣稱已完整遵循官方規範，或用單一畫面證明跨裝置適配。
- **移植時注意**：固定內容與畫布尺寸，明確標註使用的規則與來源；另以官方文件核實數值，並在多個斷點和真實元件上檢查結果。

## 來源與核對範圍

- [Jack 轉介帖](https://x.com/Jackmudr/status/2136139188940710142)介紹把多家官方設計規範整理成可供程式 Agent 參考的 Skill。
- [引用的 18 秒影片](https://x.com/jackluos3lpo/status/2135264321584128336/video/1)由 FxTwitter API 提供官方 `video.twimg.com` 媒體 URL；以 Mozilla User-Agent 和 X Referer 下載後，約每 3 秒抽取一格檢視。
- `kind: concept` 表示這是公開示範影片中的視覺方法，未驗證作者提示、Skill 內容、規範忠實度或實際產品上線狀態。
