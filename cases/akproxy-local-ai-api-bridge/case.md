---
title: "akproxy：用本機 OpenAI 相容入口連接多種模型訂閱"
kind: product
product: akproxy
author: aghub-app
platforms: [macos, windows, linux]
tags: [content-editing, feedback, permissions]
source: https://x.com/Kubai087/status/2137569671981482369
date: 2026-12-29
missing: ["verification: 未執行本機服務或驗證登入與代理流程"]
---

## 問題

只接受 OpenAI 相容 API 的開發工具，難以直接使用不同 AI 服務的既有訂閱或登入。使用者還需要知道本機服務是否啟動，以及要把哪個位址與憑證填進工具。

## 做法

![akproxy 首頁接入區](01-connect-screen.webp)
*官方 GitHub README 所附接入畫面，左側列出上游服務，主區域集中呈現本機 API 位址、遮蔽中的金鑰、環境變數與可切換的 SDK 範例。*

- 頂部以綠色狀態點和「停止」按鈕表示服務正在運行，並把服務控制留在固定位置。
- 首頁主區分成「接入」與「測試」兩個頁籤。接入頁將位址、金鑰、環境變數和 SDK 範例放在同一工作區，並提供各自的複製操作。
- 金鑰預設遮蔽，使用者可選擇顯示或複製。官方 README 說明預設服務位址為 `http://127.0.0.1:8317`，OpenAI 相容端點帶 `/v1`。
- 左側導覽按服務分列 Codex、Grok、Claude、Gemini、Kimi 與 Devin，讓上游登入入口與接入設定並列。

## 為什麼有效（推論）

- 把「上游授權」和「下游接入」放在同一桌面工具內，可能減少使用者在多個設定頁之間搬運資訊的次數。這是依畫面與 README 流程推論，沒有可用性測試資料。
- 遮蔽金鑰、提供本機回環位址及一鍵複製，可降低憑證在設定過程中暴露或抄錯的機會。實際安全性仍取決於本機儲存及服務設定。

## 借鑑要點

- **適合**：需要把多個上游登入或帳號統一轉接到 OpenAI 相容客戶端的桌面工具。
- **不適合**：使用者需要雲端團隊共享、遠端管理或企業級憑證治理的情境，單一本機入口不足以代表這些能力。
- **移植時注意**：清楚標出服務啟停狀態、實際監聽位址及重啟要求；複製範例時保留金鑰遮蔽與 SDK 選擇。不要把本機代理描述成上游模型本身。

來源：[Kubai 分享貼文](https://x.com/Kubai087/status/2137569671981482369)、[akproxy 官方 GitHub 專案與 README](https://github.com/aghub-app/akproxy)。貼文目前無法從公開讀取端點取得，卡片內容與圖片依官方 GitHub README 核對，沒有把貼文當成已讀證據。

X 官方嵌入可讀取 Kubai 的回覆，公開貼文資料指出引用原帖 2137502290613514441。
