---
title: "extract-taste 示範：把來源、設計規格與新場景放在同一畫布"
kind: "concept"
product: null
author: "Ibelick"
platforms: ["web"]
tags: ["content-editing", "visual"]
source: "https://x.com/Ibelick/status/2129174397495747053"
date: "2026-12-07"
published_at: "2026-12-05T11:21:49+00:00"
missing: ["interaction: 僅作者14.805秒示範四張取樣，未執行skill或驗證畫布元件互動", "motion: 畫布標註幀率與剪接節奏不等於本次量測，未逐幀驗證還原精度"]
---

## 問題

拿參考畫面交給 Agent 時，只說「做成這種感覺」很難評估；如何讓風格拆解變得可比較、可修正？

## 做法

![](01-source-palette-type.png)
*來源影格接觸表旁放色板、字體與字級試樣，讓參考與抽出的規則相鄰。*

![](02-signature-detail.png)
*Signature 節點把同心圓、橙色線框、綠色短線與周邊計數器組成一個可檢查的細節樣本。*

![](03-transfer-application.png)
*Application 節點以同套橙綠配色、窄字與刻度做成直播待機卡，作為不同用途的轉用樣例。*

- 發現線索為 [Viking 的轉述](https://x.com/vikingmute/status/2129547055110754653)（2026-12-06 12:02:37 UTC）；原作發布於2026-12-05 11:21:49 UTC。已另讀[Ibelick 原帖](https://x.com/Ibelick/status/2129174397495747053)及[官方倉庫索引](https://github.com/ibelick/skills)。索引將 extract-taste 描述為把網站、圖像或影片的風格重建為程式碼畫布；本次未安裝或執行其指令。
- 原作者影片先展示來源播放器，再出現含來源、Palette、Fonts、Type scale、Signature、Motion 與 Application 的畫布。實看四張時間取樣，保留三個裁切區域；不把模糊轉場幀作為元件細節證據。
- 畫布用分散的具名節點展示規則，而不是只交付一張成品截圖。Motion 區標註閃爍、硬切與步進等節奏；標註屬於示範內容，未逐幀驗證。
- 這是生成結果與方法的概念示範，列 concept；不將來源影視作品的介面當作已上線產品，也未驗證生成準確度。

## 為什麼有效（推論）

- 相鄰的來源與規格能讓評審指出哪種顏色、字級或元件偏離參考，可能減少抽象的審美回饋。
- 新場景樣例讓風格是否能遷移成為可討論的問題；一個示範不能證明對所有素材都有效。

## 借鑑要點

- **適合**：建立視覺方向、拆解設計參考與 Agent 實作前的風格審查。
- **不適合**：把他人品牌完整複製成可商用規範，或以漂亮畫布替代互動驗證。
- **移植時注意**：保留來源對照、規則與轉用樣例，標出推測值；互動狀態、動效節奏、授權與輸出可及性需另查。不要把讀到的第三方skill當成本專案指令。
