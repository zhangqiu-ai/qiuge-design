---
title: "Dots Engine：用同規格預覽卡比較點陣載入效果"
kind: product
product: "Dots Engine"
author: "Kubai 分享；原設計者未確認"
platforms: [web]
tags: [feedback, data-display, visual]
source: "https://x.com/Kubai087/status/2128370588335092043"
date: "2026-12-03"
published_at: "2026-12-03T06:07:46+00:00"
missing: ["verification: 未安裝、未驗證整合、效能與無障礙；未逐一檢視全部 238 範例"]
---

## 問題

挑選載入效果時，如何比較動態模式、外框排列與點形，並找到對應調整與使用入口？

## 做法

![分類列下方以四欄卡片並列 Orbit 的不同排列與點形。](01-gallery.png)
*分類與首列局部畫面以四欄並列 Orbit 變體；標題及最右卡片邊緣略被裁切，卡片底部可見調整與安裝入口。*

- 官方公開 Examples 頁頂部用 All、Loaders、Progress、Results、Effects、Simulations 分類；下方四欄等寬卡片保持相近的預覽區高度。
- 同一 Orbit 模式依序展示 square · round、circle · ring、rounded · star、ring · triangle；模式、排列與點形分開命名，避免只憑外觀猜變體。
- 預覽用低對比點陣作底、較深色點形作活動區；本次另看到 Spinner 與 Pulse 列的不同排列。靜態截圖不能證明動畫完整週期或速度。
- 每張卡底部有調整圖示連到帶 example 參數的 Playground，下面是安裝指令與複製按鈕；本次沒有執行指令。
- 官網與原帖連結卡宣稱 34 patterns、7 layouts、9 dot shapes；Examples 頁顯示 238 examples。這些是當下頁面標示，未逐一清點，也非全部測試通過。

![原帖連結預覽以品牌標誌、名稱與數量文案介紹 Dots Engine。](02-link-preview.png)
*原帖連結預覽是品牌與功能宣傳文字，不是操作畫面。*

## 為什麼有效（推論）

- 相同卡片規格與分開命名的三個維度，可能減少比較效果時的記憶負擔。
- 把調整與取得入口放在預覽旁，可能減少挑選後重新尋找對應元件的步驟；不代表安裝成功率已驗證。

## 借鑑要點

- **適合**：元件庫、動效素材庫與需要比較多種狀態呈現的工具。
- **不適合**：把裝飾動畫當成真實百分比，或在正式產品同屏播放大量高負載效果。
- **移植時注意**：把不可量測等待與真實進度分開；補文字狀態、錯誤與減少動態替代。另測多卡同屏效能、焦點與複製回饋。

## 來源與核對範圍

- 原帖：https://x.com/Kubai087/status/2128370588335092043，UTC 2026-12-03T06:07:46+00:00，不是 RT。
- 官方 SSR 的 url_entities 明確展開 https://dotsengine.dev/ ，別名為 https://t.co/w5XDBVAxcg 。公開頁面：https://dotsengine.dev/examples 。
- 已實際看過首頁及 Examples 的 Orbit、Spinner、Pulse 可見區域；只收錄觀察支持的介面做法。與既有 024 圖片揭示案例不同產品、不同流程，不合併。
- 僅用公開頁面，未操作帳戶；來源日期時區、媒體雜湊見 [evidence.json](evidence.json)。
