---
title: "Cue Sounds：依介面事件分類與預聽音效"
kind: product
product: "Cue Sounds"
author: null
platforms: [web]
tags: [feedback, search, visual]
source: https://sounds.cuedesign.space/
date: 2026-12-22
missing: ["未驗證音效播放、複製程式碼及 MCP 整合"]
---

## 問題

為按鈕、切換與狀態訊息選擇音效時，需要依事件找到可比較的候選。

## 做法

網站左欄提供搜尋與事件分類，包含 Tap、Hover、Toggle、Success、Error。右側以卡片標示聲音名稱與類別，頁面提供播放與複製入口，另有 Playground。枯白分享曾為 Vibe Design 與 Kubai Icons 加入生成的點擊音效，這項整合為作者自述。

![音效庫左側列出分類，右側排列候選卡。](01-sound-library.png)
*搜尋與分類位於左欄，右側卡片顯示 Thinking、Bell ring 等名稱。*

## 為什麼有效（推論）

- 依事件分類可能有助於比較同一操作的不同聲音選項。

## 借鑑要點

- **適合**：設計系統音效規格與原型評審。
- **不適合**：預設對所有操作播放聲音。
- **移植時注意**：提供靜音與音量控制，重要狀態仍保留文字或視覺回饋。

來源包括[枯白分享](https://x.com/Kubai087/status/2134963979588178211)。圖片為公開網站畫面。
