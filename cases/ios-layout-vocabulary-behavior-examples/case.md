---
title: "iOS 介面詞彙示範：用元件名稱加觸發描述需求"
kind: "concept"
product: null
author: "awe0_io"
platforms: ["ios"]
tags: ["visual", "navigation"]
source: "https://x.com/awe0_io/status/2127232963733770726"
date: "2026-12-01"
published_at: "2026-11-30T02:47:15+00:00"
missing: ["runtime: 未執行示範，未確認 Apple 原生實作與鍵盤行為"]
---

## 問題

只要求「像原生」不足以描述長按、卡片展開、照片放大等具體互動。

## 做法

![Quick Actions 與 Wallet Stack 的起始狀態並排，裁除表單與聊天個資。](01-detail.jpg)
*Quick Actions 與 Wallet Stack 的起始狀態並排，裁除表單與聊天個資。*

![同一組格子呈現選單展開與單張卡片抬起。](02-detail.jpg)
*同一組格子呈現選單展開與單張卡片抬起。*

![Photo Grid 示範放大到單張照片。](03-detail.jpg)
*Photo Grid 示範放大到單張照片。*

- 原帖用六個名稱對應 Quick Actions、Wallet Stack、Form、Chat Thread、Photo Grid 與 Now Playing。
- 12秒附片以六格並排展示；四張取樣可見快捷選單、錢包卡片展開、照片從網格到單張，以及播放進度。
- 這是作者製作的教學示範，並非 Apple 官方元件命名規範或已上線 App 的證據。

## 為什麼有效（推論）

把名稱與動作放在一起，可能比抽象風格詞更容易形成可檢查的需求。

## 借鑑要點

- **適合**：AI 原型需求與跨職能介面溝通。
- **不適合**：只報術語卻不說任務、狀態或例外。
- **移植時注意**：寫清楚觸發、對象、展開與返回狀態；依平台確認原生元件、焦點和替代操作。

## 來源與核對範圍

- [原帖](https://x.com/awe0_io/status/2127232963733770726)：已核對官方公開 SSR 中同 ID 正文；長文使用 NoteTweet 全文。
- 逐張檢視靜態圖；每段影片檢視四張取樣，僅保存本卡相關裁圖，不保存原始影片。媒體 URL、時間與 SHA-256 見 `evidence.json`。
- 僅觀察公開展示，未安裝、操作或執行產品驗收；效果解讀為推論。
