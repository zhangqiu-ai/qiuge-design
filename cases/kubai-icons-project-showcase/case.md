---
title: "Kubai Icons 項目牆：懸停品牌時點亮對應圖標"
kind: product
product: "Kubai Icons"
author: "枯白啃設計（@Kubai087）"
platforms: [web]
tags: [data-display, visual, navigation]
source: https://x.com/Kubai087/status/2134255060339314742
date: 2026-12-21
published_at: "2026-12-19T11:50:33.583+00:00"
missing: ["未在站點實際操作鍵盤或驗證每個項目的資產對應"]
---

## 問題

圖標庫的採用者名單若與圖標展示分開，讀者難以看出各項目實際使用了哪些圖標。

## 做法

Projects 頁以淡灰圖標方格作背景，把項目標誌與名稱放在橫向膠囊中。游標停在項目上時，對應圖標在網格中變亮並採用該項目的風格。錄影中可見游標先後停在不同項目，亮起的圖標位置隨之改變。右上另有 Submit a project 入口。

![項目膠囊穿插在淡灰圖標網格中。](01-project-grid.jpg)
*項目膠囊穿插在淡灰圖標網格中。*

![游標停在項目膠囊時，部分圖標以彩色顯示。](02-hover-project.jpg)
*游標停在項目膠囊時，部分圖標以彩色顯示。*

![游標移到另一項目後，網格中亮起的圖標改變。](03-hover-another.jpg)
*游標移到另一項目後，網格中亮起的圖標改變。*

## 為什麼有效（推論）

將採用者與圖標放在同一畫面，可能讓抽象的採用名單變成可探索的關聯。背景維持低對比，有助於辨認當前高亮。

## 借鑑要點

- **適合**：圖標庫、元件庫或設計系統的採用者展示。
- **不適合**：沒有可對應資產清單的品牌牆。
- **移植時注意**：為每個項目維護圖標對應與風格資料，鍵盤聚焦也應顯示同樣資訊，並支援降低動效。

## 來源與核實

[官方原帖](https://x.com/Kubai087/status/2134255060339314742)與[Projects 頁](https://icons.kubai.design/showcase/)。素材為原帖影片 2、6、10 秒裁切影格。與[友鏈牆](../kubai-icons-friend-link-wall/case.md)分別對應採用者圖標與網站預覽交換流程。

## 2026-12-29：Tomoru 與 akproxy 展示入口

[Tomoru 作者貼文](https://x.com/ACAne0320/status/2137600486115262968)感謝 Kubai Icons 收錄。其附圖顯示首頁 Used in production 列以圖標與產品名排列，其中包含 Tomoru、akproxy。此圖只證明展示列出現這些項目。

![首頁產品展示列](06-tomoru-showcase.jpg)
*首頁底部橫列以圖標與名稱標示使用產品，裁圖保留展示列。*

[Kubai 回覆](https://x.com/Kubai087/status/2137569671981482369)表示已將 akproxy 加到首頁。[作者致謝貼文](https://x.com/Kubai087/status/2137614580692267256)可由公開嵌入核對至 Shino 的原帖。未獨立驗證兩個產品的套件整合。
