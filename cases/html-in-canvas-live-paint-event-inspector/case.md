---
title: "HTML-in-Canvas 示範：將輸入狀態與繪製事件並排"
kind: "concept"
product: null
author: "ChromiumDev"
platforms: ["web"]
tags: ["feedback", "accessibility", "forms"]
source: "https://x.com/ChromiumDev/status/2128494879529394356"
date: "2026-12-04"
published_at: "2026-12-03T14:21:39+00:00"
missing: ["runtime: 僅核對公開展示，未安裝、操作或測試實際功能"]
---

## 問題

互動示範若只顯示畫面結果，學習者不容易判斷是哪個輸入或狀態觸發繪製。

## 做法

![示範區含文字輸入、hover 區與計數按鈕，旁邊顯示繪製事件次數與紀錄。](01-detail.png)
*3.44 秒：示範區含文字輸入、hover 區與計數按鈕，旁邊顯示繪製事件次數與紀錄。*

![輸入框取得焦點，STATS 與 LOG 區保留在旁邊。](02-detail.png)
*20.64 秒：輸入框取得焦點，STATS 與 LOG 區保留在旁邊。*

![後段輸入狀態改變，LOG 逐列顯示 changedElements；示例姓名已遮蔽。](03-detail.png)
*29.25 秒：後段輸入狀態改變，LOG 逐列顯示 changedElements；示例姓名已遮蔽。*

ChromiumDev 官方附片的「The paint event」頁面把互動示例放在左欄，STATS 和 LOG 放在右欄；錄影另一側另有開發工具。三個示例分別為文字輸入、Hover over me 與 Clicked 0 times 按鈕。取樣可見輸入框焦點與事件記錄改變；不能由四張影格判定完整鍵盤或輔助技術支援。官方原帖宣稱可在 canvas 環境使用語意 UI，但本卡只記錄示範頁可見的回饋方式。

## 為什麼有效（推論）

將操作狀態與事件紀錄並排，可能讓使用者理解哪個動作觸發重繪，而不必在多個面板間切換。

## 借鑑要點

- **適合**：技術示範、互動除錯面板與教學工具。
- **不適合**：以錄影片段證明無障礙符合性、效能或跨瀏覽器相容。
- **移植時注意**：保留使用者可辨識的事件名稱；實作時另測鍵盤焦點、螢幕閱讀器、指標命中與低動效模式。

## 來源與核對範圍

- [原帖](https://x.com/ChromiumDev/status/2128494879529394356)：以 X 官方公開頁面 SSR 核對同 ID、作者、發布時間及完整正文；長文使用 NoteTweet。
- 每段影片實際檢視四張等距取樣；本卡保存三張相關裁圖。其餘取樣不推定為逐秒完整觀察。裁圖、時間與 SHA-256 見 `evidence.json`；沒有保存新原片、完整提示詞或個人帳號資料。
- 本卡收錄Chromium技術教學與除錯示例頁，以concept標示；不將語意UI展示解讀成正式產品或完整無障礙驗收。本次未操作，效果解讀仍為推論。
