---
title: "枯白 017：依任務選 Spinner、Skeleton、Progress 與樂觀更新"
kind: "concept"
product: null
author: "枯白啃設計（Kubai087）"
platforms: ["web"]
tags: ["feedback", "data-display", "accessibility"]
source: "https://x.com/Kubai087/status/2121449185014845794"
date: "2026-11-14"
published_at: "2026-11-14T03:44:34+00:00"
missing: ["verification: 官方直接作者 Prompt 全文已復核；未操作等待策略、離線回退、鍵盤、讀屏或減少動態行為"]
series: kubai-999
episode: "017"
---

## 問題

同樣是等待，短暫同步、整頁載入與可逆儲存需要的提示不同；若一律擋住畫面或只顯示旋轉圖示，使用者難以判斷進展與失敗後怎麼恢復。

## 做法

![spinner](01-spinner.png)
*1.47 秒：工作台的 Sync 操作搭配原地等待提示。*

![skeleton](02-skeleton.png)
*10.32 秒：Inbox 先顯示對齊列表結構的灰色占位列。*

![loaded-inbox](03-loaded-inbox.png)
*13.27 秒：相同列表區域換成實際內容。*

![import-progress](04-import-progress.png)
*19.18 秒：匯入過程在右上角卡片呈現進度。*

![import-complete](05-import-complete.png)
*22.12 秒：同一位置換成綠色完成提示。*

![optimistic-rollback](06-optimistic-rollback.png)
*30.97 秒：樂觀變更失敗後，原列出現 Couldn’t save 與 Retry。*

**影片觀察**：示範下方用四個切換項標記策略。Spinner 段從 Sync 操作開始；Skeleton 段先占位再換列表；Progress 段從匯入提示轉成完成卡片；Optimistic 段立即改變任務狀態，之後示範失敗復原並在原列保留重試入口。畫面內的人名與任務屬作者示範資料，不視為實際使用者紀錄。

**作者說明**：短時間操作可用按鈕 Spinner 搭配結果 Toast；結構已知的大區塊先用 Skeleton；上傳／匯入用 Progress；高成功機率、容易退回的動作用 Optimistic。作者建議 300ms 內通常不顯示獨立載入狀態，避免閃現，這是本帖建議而非通用效能標準。

與 [016 的通知選型](../kubai-999-016-toast-vs-notification/case.md)不同，本卡聚焦請求開始、等待、成功與失敗復原的策略。

## 為什麼有效（推論）

占位與結果共用位置可能減少視線重找；進度能交代任務仍在進行；失敗回退與原列 Retry 則避免把未保存狀態誤認為成功。影片未提供真實產品成效。

## 借鑑要點

- **適合**：同時有同步、內容載入、匯入與低風險可逆操作的工作台。
- **不適合**：把扣款、不可逆刪除等高風險操作一律樂觀更新。
- **移植時注意**：按操作選策略，進度只使用可信數據；定義逾時、取消、重試與回退，另補讀屏播報和減少動效。

## 來源與核對範圍

[Kubai 第 017 期原帖](https://x.com/Kubai087/status/2121449185014845794)的官方長文快取與官方附片均已核對；保留六張影格，不保留原始影片。原帖提到另附 Prompt，但本次快取未包含該回覆，沒有將其當成已核對規範。


## 2026-11-19 來源回補

已取得[作者直接 Prompt 回覆](https://x.com/Kubai087/status/2121449497171841362)的官方完整 NoteTweet，解除原有來源缺漏。指令先盤點實際等待點，再按持續時間、取消與失敗恢復選擇模式；另要求離線測試樂觀更新、減少動態效果與輔助技術回饋。這些是作者要求的檢查項目，不代表本卡或原示範已通過驗證。僅保存來源與摘要，不複製完整指令。

## 2026-12-06 官方原文證據復核

以無登入的官方 X status SSR 復核[作者 Prompt 回覆](https://x.com/Kubai087/status/2121449497171841362)，取得 11,955 字元完整 NoteTweet；作者 ID 與 `reply_to_results.rest_id` 確認為 Kubai087 對主帖 `2121449185014845794` 的直接回覆。這是對 11/19 既有回補的證據補強，不是首次恢復。只保留長度、雜湊與來源關係，詳見 [本輪證據](evidence-2026-12-06.json)，不保存完整 Prompt。

本輪未重新檢視媒體、未比對媒體 ID，也未執行示範或驗證離線回退、鍵盤、讀屏與減少動態；原文已取得不等於互動通過。
