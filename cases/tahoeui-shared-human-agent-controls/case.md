---
title: Tahoe UI：讓人與 Agent 共用同一組可操作控制項
kind: product
product: Tahoe UI
author: z1hanhuang（GitHub：bravohenry）
platforms: [web]
tags: [ai-chat, collaboration, content-editing]
source: https://github.com/bravohenry/tahoeui
date: 2026-12-28
published_at: "2026-12-26T21:44:19+00:00"
missing: ["verification: 來源示例使用腳本與樣本資料，尚未執行真實 Agent 或安裝驗證"]
---

## 問題

當 Agent 需要改動圖表範圍或其他介面狀態時，若只能透過對話操作，使用者難以直接檢查並接手調整。Tahoe UI 將 React 元件、Agent UI SDK 與 Vercel AI SDK 放在同一個整合方案中，並以人與 Agent 共用介面作為主張。

## 做法

官方 README 將專案定位為「One React interface for people and agents」，列出 26 個可編輯元件。它建議先用 `tahoeui list` 查找元件、以 `tahoeui add <name>` 安裝，再閱讀元件 props 並組合現有元件；系統映射檔 `system.json` 對應元件檔案與依賴。

README 的整合範例讓同一個 `weeks` 狀態驅動週期 Tabs。人的 `onSelect` 與 Agent 的 range action 共用同一個 setter，因此兩種操作都反映到相同控制項與圖表範圍。元件指南另列出 Conversation、Message、Composer、ToolCall 等對話與工具狀態元件，並明確註明權限仍由應用程式負責。

官方 README 描述的示例流程是 Agent 將每客戶成本圖表帶到前景，使用者選擇 12 週檢視趨勢，之後可直接改動 Agent 的工作而不用再發提示。README 同時說明線上模板使用樣本資料與腳本化回覆，尚不能安裝，因此這是展示流程，不代表已驗證的真實模型或正式產品操作。

![淺色成長儀表板與對話](01-growth-board-light.webp)
*左側是週期選擇、通路篩選、指標與每週註冊圖表，右側保留對話和修改建議。*

![深色成長儀表板與對話](02-growth-board-dark.webp)
*深色版本維持相同的圖表與對話排列，湖藍色強調通路名稱。*

## 為什麼有效（推論）

- 同一份狀態由人與 Agent 操作，可減少對話意圖與畫面實際狀態之間的落差，也保留直接接手修正的路徑。
- 先列舉、安裝並檢查現有元件，再組合而後補寫自訂 UI，能讓 Agent 在既定技術與元件邊界內工作。這是文件所建議的工作法，實際一致性仍需在具體應用中驗證。
- 把批准、工具進度與可編輯圖表放在同一介面，讓 Agent 行動可見；權限檢查仍須由宿主應用實作。

## 借鑑要點

- **適合**：Agent 會修改篩選器、時間範圍或其他使用者本來也能操作的介面狀態，而且使用者需要檢查與接手。
- **不適合**：把共用控制項誤當成授權機制，或在沒有可見結果與回退路徑時讓 Agent 靜默改動資料。
- **移植時注意**：讓人與 Agent 呼叫同一個狀態更新入口，並顯示更新後的控制項值；將授權、資料持久化與錯誤恢復留給應用層明確處理。展示頁使用樣本資料與腳本回覆，不能當作模型端到端能力證據。

來源：[Tahoe UI 官方 GitHub README](https://github.com/bravohenry/tahoeui)、[官方文件與示例入口](https://www.z1han.com/tahoeui)、[發現頁](https://tech.sinsc.com/items/ls22y8h0alm0x1h2xhsyki4yw)。[Kubai 的引用](https://x.com/Kubai087/status/2137103444758720808)引用 [z1hanhuang 原帖](https://x.com/z1hanhuang/status/2136941203300212798)。公開貼文資料確認引用關係。兩張儀表板圖取自官方 README 的原始 WebP。
