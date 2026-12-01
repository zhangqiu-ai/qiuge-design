---
title: "Oil UI 動效示範：用原位確認與側邊購物袋串接操作"
kind: "concept"
product: "Oil UI"
author: "I_am_oil_oil"
platforms: ["web"]
tags: ["feedback", "visual"]
source: "https://x.com/I_am_oil_oil/status/2127375917425254651"
date: "2026-12-01"
published_at: "2026-11-30T12:15:18+00:00"
missing: ["runtime: 未操作官網、驗證提交、鍵盤或降低動效", "motion: 影片取樣未量測時長、曲線或中斷行為"]
---

## 問題

加入購物袋後，若只有跳出的提示而沒有入口或結果變化，使用者不易確認狀態與後續動作。

## 做法

![加入按鈕在原位切換成綠色勾號與 Added，左側保留原版本對照。](01-detail.jpg)
*加入按鈕在原位切換成綠色勾號與 Added，左側保留原版本對照。*

![Shopping Bag 從商品頁右側展開，保留商品背景與結帳入口。](02-detail.jpg)
*Shopping Bag 從商品頁右側展開，保留商品背景與結帳入口。*

![卡片物理示範的封面選擇區，僅保留不含示例卡號的部分。](03-detail.jpg)
*卡片物理示範的封面選擇區，僅保留不含示例卡號的部分。*

- 前後對照畫面右側將 Add 按鈕換成綠色勾號與 Added；左側版本另出 Added to bag 提示。
- 後一取樣畫面從商品延伸出右側 Shopping Bag，保留商品頁背景、項目與 Checkout；下方列 Select、Expand、Add to Bag、Checkout 作為展示步驟。
- 原帖說明 oil-motion-effect 把點擊回饋、展開收合與彈簧參數寫成規則；官網 HTML 可讀，未操作示範或量測參數。

## 為什麼有效（推論）

結果留在原按鈕、後續動作沿原頁面展開，可能減少確認和尋找購物袋的成本；取樣不足以推算完整動效曲線。

## 借鑑要點

- **適合**：商品加入、局部確認與展開詳情的連續流程。
- **不適合**：用動畫代替真實提交結果或讓高頻操作等待長過渡。
- **移植時注意**：定義連點、失敗、撤銷與 reduced-motion；資料成功與視覺完成分開。

## 來源與核對範圍

- [原帖](https://x.com/I_am_oil_oil/status/2127375917425254651)：已核對官方公開 SSR 中同 ID 正文；長文使用 NoteTweet 全文。
- 逐張檢視靜態圖；每段影片檢視四張取樣，僅保存本卡相關裁圖，不保存原始影片。媒體 URL、時間與 SHA-256 見 `evidence.json`。
- 僅觀察公開展示，未安裝、操作或執行產品驗收；效果解讀為推論。
- [官方動效頁](https://ui.oiloil.org/motion-effect/)：已取得公開頁面文字；不是互動驗收。
