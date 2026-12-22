---
title: "小澜 DuplexVoice：分開本機試音與智能對話"
kind: concept
product: "DuplexVoice"
author: "limit（@limit_smith）"
platforms: [macos]
tags: [ai-chat, feedback, forms]
source: https://github.com/limit-coding/DuplexVoice
date: 2026-12-22
published_at: "2026-12-20"
missing: ["未取得公開介面截圖，未執行本機語音、麥克風或雲端對話"]
---

## 問題

持續收音與雲端對話涉及不同權限和資料流，使用者需要知道目前是哪種模式，以及如何中斷。

## 做法

依[作者文件](https://github.com/limit-coding/DuplexVoice)，左側選擇九種音色並可先「試音」。開始試音後要求麥克風權限，本機模式只複述輸入。啟用智能對話後才提交確認文字至雲端；切換模式會結束收音並清空上下文。播報時可說「停一下」或改問問題，Esc 結束當前回覆，「結束收音」關閉麥克風。

文件描述畫面分別顯示識別與判斷耗時、首段語音耗時。被中斷的回答會標記「已打斷」，只有完整播出的短句進入助手歷史。

## 為什麼有效（推論）

- 分開試音與雲端模式可能讓使用者先確認收音與音色，再決定是否傳送文字。

## 借鑑要點

- **適合**：需要持續收音與插話的桌面原型。
- **不適合**：一次性錄音上傳流程。
- **移植時注意**：清楚顯示收音狀態、雲端傳輸及取消入口，分別測量實際端到端延遲。

[作者分享](https://x.com/limit_smith/status/2134591326717153434)附倉庫入口。另見[語音狀態示例](../leo-duplex-voice-assistant-states/case.md)。
