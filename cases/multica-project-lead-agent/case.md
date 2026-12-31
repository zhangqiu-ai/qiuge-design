---
title: "Multica Projects：讓 Lead Agent 先提計畫，再建立共享 Issues"
kind: "product"
product: "Multica"
author: "Jiayuan (JY) Zhang"
platforms: ["web"]
tags: ["ai-chat", "collaboration", "content-editing"]
source: "https://x.com/jiayuan_jy/status/2137881101792387276"
date: 2026-12-31
published_at: "2026-12-29"
missing: ["runtime: 依官方文件示範與截圖整理，未登入操作或驗證實際執行與權限"]
---

## 問題

跨多個階段的目標需要拆成不同人或 Agent 可接手的工作；若每一步都先由人手動建立任務，專案目標與執行進度容易分散。Multica Projects 將目標交給 Lead Agent 規劃，再把工作整理成團隊可追蹤的 Issues。

## 做法

![Multica 官方 Projects 文件示範：左側 Lead Agent 對話提出兩項工作並詢問是否建立，右側 Issues 列出一項進行中與一項待辦。](01-project.jpg)
*左側對話先提出由 Engineer 建置匯出、Reviewer 檢查檔案的兩項工作，等使用者同意後，右側 Issues 顯示兩項分別處於 In Progress 與 Todo。*

- 官方文件示範頁以三欄呈現工作區導覽、Lead Agent 對話及專案資訊。專案導覽在左，中央對話包含使用者目標、Agent 的拆解計畫與確認問題，右側可切換 Overview 和 Issues。
- 示範中的 Lead Agent 先列出兩個不同角色的工作，詢問「Shall I create them and start?」。使用者回覆同意後，對話表示已建立兩項 Issue，並顯示其中一項已開始。
- Multica 文件說明，成員各自與自己的 Lead Agent 私下對話；Overview、Issues、Activity 和 Resources 則由有權存取專案的人共用。原始 X 發文也將 Projects 描述為以專案目標和持續脈絡組織 Agent 協作。

## 為什麼有效（推論）

- 計畫先在對話中被看見並取得確認，再轉成共用 Issues，讓人可以在任務進入團隊工作區前校正拆解方向。
- 將私人協調對話和共用的任務、資源分開，可能有助於讓個人決策過程保持私密，同時讓團隊依共享成果協作。這是依官方文件所述的存取邊界推論，尚未獨立測試權限行為。

## 借鑑要點

- **適合**：有多項相依或可分工工作，需要 Lead Agent 規劃、派工與追蹤的專案。
- **不適合**：只有單一明確交付物、直接建立一張 Issue 就足夠的工作。
- **移植時注意**：呈現計畫和預計建立的 Issues，並在建立前提供清楚的確認點。區分私人對話與共享資訊，避免 Agent 把個人訊息直接複製到團隊可見內容。

## 來源與核對範圍

- [原始 X 貼文 2137881101792387276](https://x.com/jiayuan_jy/status/2137881101792387276)：以 X 官方 oEmbed 核對作者為 Jiayuan (JY) Zhang、日期為 2026-12-29，內容介紹 Multica Projects beta 的 Lead Agent 與目標拆解。貼文短連結導向 [Multica 官方帳號的發布貼文](https://x.com/MulticaAI/status/2137875733179707786)。
- 官方帳號貼文附有產品影片連結；目前 X 媒體端點回應 403，未能取得該片。改檢視 [Multica 官方 GitHub](https://github.com/multica-ai/multica) 所連結的 [Projects 文件](https://multica.ai/docs/projects) 及其官方示範圖，並將該圖保存於本卡。圖像原始位置為 `apps/docs/public/videos/demos/project-light.jpg`。
- 卡片只記錄官方貼文、官方文件及可見示範畫面支持的內容；未登入產品或測試實際執行、多人權限與版本狀態。
