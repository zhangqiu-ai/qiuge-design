---
title: Designme：用同一決策元件比較三種風格
kind: product
product: Designme
author: null
platforms: [web]
tags: [visual, ai-chat, data-display]
source: https://designme.dev/
published_at: "2026-12-12T06:31:00+00:00"
date: 2026-12-14
missing: ["視覺素材：官方頁文字可讀，未取得本地介面截圖或核對動畫", "互動驗證：未操作風格切換、同步回答、CLI 或元件程式"]
---

## 問題

比較元件風格時，如果內容與互動也不同，就不容易分辨差異來自視覺還是功能。

## 做法

本卡依 [官方頁面](https://designme.dev/)的可讀文字與 [Ding 的介紹帖](https://x.com/dingyi/status/2131637926945775807)收錄；沒有取得本地截圖，不描述未實看的畫面或動畫。`published_at` 是介紹帖時間，並非網站首發日期。

- 官方以同一 Decision prompt 比較 Blueprint、Soft、Studio，明確說明三組一起回答；這是網站文字說明，本次未操作。
- Blueprint 定義為方角、細邊與萊姆強調色；Soft 為圓潤表面與藍色；Studio 為黑白灰與全圓控件，資料保留各自顏色。三種風格有共同比較對象。
- 官方目錄把 Agent 專用元件與基礎 App 元件放在一起，包含 Permission gate、Plan review、Response versions、Context meter 與一般表單等，並說明各自有 demo 與程式。
- 官方同時以 CRM、工作流程編輯器、白板作組合模板，補足單個元件之外的應用脈絡。本次沒有安裝或驗證元件品質。

## 為什麼有效（推論）

- 固定內容與決策任務，只改風格，可能降低比較時的變因。
- 將狀態、權限與結果控制也列入元件範圍，有助於避免只比較裝飾性按鈕。

## 借鑑要點

- **適合**：產品換膚、元件庫評估、同一 Agent 流程的視覺提案。
- **不適合**：把三種風格當作通用可用性排名，或以目錄數量代替狀態完整度。
- **移植時注意**：固定文案、資料與操作狀態再比較；用真實任務驗證錯誤、批准與取消，另檢查對比度與鍵盤操作。

[來源與核對範圍](evidence.json)。
