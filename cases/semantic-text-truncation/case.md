---
title: 語義截斷：省略重複，保留辨識差異
kind: concept
product: null
author: Nil_phy_dreamer / Kubai087
platforms: [web]
tags: [data-display, content-editing]
source: https://x.com/Nil_phy_dreamer/status/2128451792451129829
published_at: "2026-12-03T11:30:26+00:00"
date: 2026-12-03
missing: ["runtime: 僅觀察示範影片，未執行 CSS、鍵盤／輔助技術、完整值展開或窄欄互動", "semantic-example: episode 語義縮寫僅見 Kubai 全文，沒有附圖或可操作範例"]
---

## 問題

固定從尾端截斷，可能讓相同路徑前綴或合約名稱吞掉真正的差異。有限欄寬下，要保留的是辨識資訊，而不是每列一樣多的字。

## 做法

Nil 的影片先把聊天、附件、變更檔案三欄全部從尾端省略，再逐欄改變省略位置；最後縮小欄寬，顯示差異仍留在可見區。這是設計／CSS 示範，沒有已上線產品的證據。

- 聊天標題的差異在開頭：保留 Refactor、Draft、Compare、Plan 等開頭，省略尾端。
- 附件的差異在兩端：保留 Northwind／Acme 等名稱開頭，以及 signed.pdf／redline.docx 等版本和格式尾端，省略中間重複部分。
- 變更檔案的差異在尾端：省略共同目錄前綴，保留 invoice-table.tsx、invoice-filters.tsx、payment-form.tsx、usage-chart.tsx 等檔名。
- Kubai 引用補充：按語義動態隱去重複字串，例如 `episode 01004`、`episode 01005` 顯示為 `…004`、`…005`。這保留了用於區分集數的尾碼，省去相同的 `episode 01`；作者限定在資料量大、特徵顯著的表格等情境，沒有附實作或畫面。

![約 1 秒：三欄均從尾端省略，附件及路徑的重複前綴遮住差異。](01-truncation.png)
*約 1 秒：三欄均從尾端省略，附件及路徑的重複前綴遮住差異。*

![約 4 秒：附件仍從尾端截斷，Northwind／Acme仍可區分，但兩組各自的兩個附件無法區分；紅色提示標出問題。](02-truncation.png)
*約 4 秒：附件仍從尾端截斷，Northwind／Acme仍可區分，但兩組各自的兩個附件無法區分；紅色提示標出問題。*

![約 6 秒：附件改省略中間，保留公司名開頭及 signed.pdf／redline.docx 尾端。](03-truncation.png)
*約 6 秒：附件改省略中間，保留公司名開頭及 signed.pdf／redline.docx 尾端。*

![約 9 秒：路徑改省略開頭，露出 invoice-table.tsx、invoice-filters.tsx 等檔名。](04-truncation.png)
*約 9 秒：路徑改省略開頭，露出 invoice-table.tsx、invoice-filters.tsx 等檔名。*

![約 12 秒：三種省略位置隨欄寬變窄，仍保留各欄用來辨識的文字區段。](05-truncation.png)
*約 12 秒：三種省略位置隨欄寬變窄，仍保留各欄用來辨識的文字區段。*

![約 16 秒：結束狀態並排尾端、中間、開頭省略，標題總結移除重複、留下差異。](06-truncation.png)
*約 16 秒：結束狀態並排尾端、中間、開頭省略，標題總結移除重複、留下差異。*

## 為什麼有效（推論）

- 先判斷使用者辨識的是標題、版本、格式、檔名還是集數，才能把有限寬度分配給有區別力的部分。
- 移除重複不等於刪除資料；若集數屬於不同節目、路徑屬於不同目錄，短尾碼不足以代表完整值。

## 借鑑要點

- **適合**：聊天清單、附件列表、版本檔案、同一系列集數表格。
- **不適合**：精確核對 ID、跨節目／跨目錄清單、尾碼會撞名的資料，或需要直接複製完整值的情境。
- **移植時注意**：先檢查當前資料是否有重名；若 `episode 01004` 與 `episode 02004` 都變成 `…004`，就增加保留位數或補上群組標籤。完整值應另有可讀、可複製入口，這是移植建議，來源未示範 tooltip、鍵盤或讀屏支援。不要把語義縮寫當成只有固定 CSS 的省略號設定。

## 來源與證據邊界

[Nil 原帖](https://x.com/Nil_phy_dreamer/status/2128451792451129829)與 [Kubai 補充](https://x.com/Kubai087/status/2128514979678843327)的官方 SSR 全文皆已讀。Nil NoteTweet 第三項原文重複寫 end；影片明寫 Cut the start，卡片依影片描述開頭截斷，未把原文默改。影片 18.3 秒以 2 fps 全程取樣檢視，保留六幀，未保存新原片。時間、aliases、雜湊及缺漏見 evidence.json。
