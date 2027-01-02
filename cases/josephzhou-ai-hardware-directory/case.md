---
title: "AI Hardware Directory：從裝置目錄查到規格與開源入口"
kind: product
product: AI Hardware Directory
author: Joseph Zhou（@openmys）
platforms: [web]
tags: [search, data-display, navigation]
source: https://x.com/openmys/status/2138540491201544488
date: 2027-01-02
published_at: 2026-12-31T07:39:19+00:00
missing: ["3D 拆解與匯出未實測；部分公開頁面僅能讀取索引文字"]
---

## 問題

研究硬體時，裝置照片、規格與開源程式碼常分散在不同網站。目錄需要讓讀者先找類別，再核對個別產品。

## 做法

![目錄入口](01-directory.jpg)
*白底入口以多個裝置小圖圍繞中央內容。*

![清單](02-list.jpg)
*清單以小圖與文字逐列展示裝置，適合掃描名稱。*

![產品圖](03-products.jpg)
*另一段畫面並列眼鏡、桌面裝置與機器人產品圖。*

作者在[更新帖](https://x.com/openmys/status/2138540491201544488)介紹新增桌面機器人、AI 眼鏡及穿戴裝置，並表示點入產品可看規格、GitHub 倉庫與 3D 拆解。公開[目錄](https://josephzhou.me/ai/)提供名稱、品牌、功能或晶片搜尋，以及品牌篩選與排序入口。影片畫面支持清單與圖像配置，3D 操作未實測。素材見 [核對紀錄](evidence-2027-01-02.json)。

## 為什麼有效（推論）

圖像有助辨認外形，文字清單有助比對名稱；把官方與程式碼入口放在產品層級，可能減少離開目錄搜尋來源的步驟。

## 借鑑要點

- **適合**：需要同時探索與核對來源的硬體目錄。
- **不適合**：把產品展示圖視為規格或開源授權的證據。
- **移植時注意**：標示資料更新時間與來源，測試篩選無結果及沒有開源倉庫的產品。

