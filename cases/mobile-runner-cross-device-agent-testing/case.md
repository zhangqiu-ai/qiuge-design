---
title: "Mobile Runner：並排裝置畫面、測試結果與人工接管"
kind: product
product: Mobile Runner
author: nassim-arifette（官方 GitHub 專案）
platforms: [web]
tags: [feedback, data-display, ai-chat]
source: https://x.com/QingQ77/status/2137787390366482843
date: 2026-12-31
published_at: "2026-12-29"
missing: ["runtime: 未安裝或操作產品；截圖取自官方倉庫展示素材"]
---

## 問題

跨 iOS 與 Android 檢查同一個操作流程時，需要快速對照裝置畫面，也要看清 Agent 正在操作哪台裝置，以及每台測試的結果。

## 做法

![兩台不同平台裝置在 Studio 網格中並排顯示。](01-cross-platform-grid.png)
*左側列出執行中的裝置，中央並排顯示 Android 與 iPhone 畫面，頂部提供 Grid、Compact、Focus 檢視和 Run test。*

![測試結果在兩台裝置旁分步呈現。](02-parallel-test-results.png)
*兩台裝置的畫面並排，右側 Test 面板逐步列出等待文字、點按、耗時與各裝置通過狀態。*

![人接管其中一台裝置時，Agent 操作被明確阻擋。](03-human-takeover.png)
*裝置上方標示 You have control、被阻擋的 Agent 點按與 Hand back，另一台仍標示 Agent 可執行 Take over。*

## 為什麼有效（推論）

- 並排裝置畫面與逐步結果讓人可以對照同一流程在不同平台的狀態；是否提升測試效率仍需實際比較。
- 以裝置為單位呈現人工接管狀態，能指出目前控制權屬於誰。截圖只證明介面有這些標示，沒有驗證競態、取消或錯誤恢復。

## 借鑑要點

- **適合**：需要跨平台比對、查看 Agent 測試步驟，並在必要時直接接手的測試工作台。
- **不適合**：把模擬器截圖當成真實裝置或正式環境的完整驗收證據。
- **移植時注意**：清楚標示每台裝置的測試狀態和控制權；接管後要阻擋該裝置上的 Agent 操作，並提供明確交還入口。

## 來源與核對範圍

- [X 收藏來源](https://x.com/QingQ77/status/2137787390366482843)：X 官方嵌入確認發文者為 Geek Lite 並核對正文。該帖的容量與效能數字未納入本卡結論。
- [Mobile Runner 官方 GitHub](https://github.com/nassim-arifette/mobile-runner)：README 說明 Studio 顯示瀏覽器中的即時裝置畫面，並提供測試面板及接管功能；三張圖均來自倉庫的 `assets/screenshots/`。
- 本卡只記錄官方截圖與文件可見內容，未安裝或執行產品，也未核驗模擬器容量、效能或 MCP 操作結果。
