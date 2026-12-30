---
title: SkelEcho：依資訊層級生成並預覽骨架屏
kind: concept
product: SkelEcho
author: "yi.xiang（@yixiang6688）"
platforms: [web, ios, android]
tags: [feedback, content-editing]
source: https://x.com/yixiang6688/status/2137713705144271079
published_at: 2026-12-29
date: 2026-12-30
missing: ["作者稱支援多平台；本次只檢視公開展示，未執行 Skill 或驗證各平台"]
---

## 問題

載入畫面逐一複製所有元素，可能留下過多碎塊；資料尚未返回時也不一定知道文字長度。

## 做法

![訂單畫面](skelecho-04.jpg)
*配送圖標與文字旁以藍框標出分組關係。*

![骨架示意](skelecho-09.jpg)
*Estimated 示意以 60% 標題條與不同長度的正文灰條表示載入狀態。*

![估算文字](skelecho-15.jpg)
*Measured 將標題與正文逐行框出，右側標示各行寬度比例。*

![多種範例](skelecho-20.jpg)
*圖片區以灰色矩形及尺寸標註表示，下方保留文字條。*

![示例尾段](skelecho-25.jpg)
*灰色點陣在淺底聚成環狀圖案。*

作者說 Skill 先讀元件原始碼，判斷哪些元素保留、合併或省略；例如把狀態點與文字合併，價格與頭像獨立保留。文字可採 Estimated 依寬度估算，或 Measured 依實際渲染換行。作者描述 Web 預覽可用 `?skelecho` 切換原始介面、流光與靜態骨架，透過對話微調後才套用。這些操作規格來自[作者原帖](https://x.com/yixiang6688/status/2137713705144271079)；影片抽樣展示不能證明執行結果。[作者網站](https://skelecho.vercel.app/)提供入口；[Kubai 引用](https://x.com/Kubai087/status/2137724131936514532)表示已用於兩個網站。

## 為什麼有效（推論）

依內容語義合併占位，可能減少碎塊並保留主要版面輪廓；估算文字仍需與真實內容比對。

## 借鑑要點

- **適合**：載入狀態需隨元件結構維護的介面。
- **不適合**：內容尺寸高度不確定、骨架無法預測佈局的頁面。
- **移植時注意**：比較骨架與真實內容的尺寸，另測錯誤、空資料與減少動態設定。

素材來源與雜湊見 [證據紀錄](evidence.json)。
