---
title: SQ-Palma：用具象手勢呈現 AI Agent 狀態
kind: product
product: SQ-Palma
author: 三秋十李 Sergio（@LgyLight）
platforms: [web]
tags: [ai-chat, visual, feedback]
source: https://x.com/Kubai087/status/2137784746088559043
date: 2026-12-30
missing: ["runtime: 未安裝套件或操作元件；畫面、狀態映射、效能與跨平台行為僅依作者示範及官方文件記錄", "native-platforms: 官方 README 將部分原生端封裝標記為 experimental，未在本卡驗證"]
---

## 問題

常見的發光球或抽象圖形不容易直接傳達 AI Agent 正在做什麼。SQ-Palma 以手勢和文字標籤把等待、思考、搜尋、工具呼叫等狀態具象化。

## 做法

![Searching 狀態的橙色手勢](01-searching-state.jpg)
*原始示範影片 10 秒畫面：橙色立體手勢搭配 Searching 標籤與簡短狀態說明。*

![Tool Calling 狀態的握持手勢](02-tool-calling-state.jpg)
*原始示範影片 11 秒畫面：手勢轉為精準抓握姿態，標籤為 Tool Calling。*

![Quicksand 材質變體](03-shader-variants.jpg)
*原始示範影片 19 秒畫面：紫色線框手部搭配 Quicksand 標籤，底部標出 WGSL shaders 與 Three.js 數量。*

示範影片先以「Another glowing orb?」對照發光球，再切到「Give AI a hand」及多個手勢樣本。狀態名稱直接放在手部下方，素材也展示不同著色器外觀。官方原帖稱元件提供 10 種狀態、15 個即時 WGSL 著色器，並以一個 `.riv` 檔案提供主要動畫資產；這些數量與支援平台屬作者說明，未在本卡逐項安裝驗證。

## 為什麼有效（推論）

- 手部姿勢提供比抽象光球更具體的視覺線索，狀態標籤則補足姿勢本身可能存在的多義性。
- 相同角色以不同姿勢表達多種工作狀態，有機會在維持視覺一致性的同時，讓狀態變化更容易辨識。

## 借鑑要點

- **適合**：需要在聊天或 Agent 工作區持續呈現等待、搜尋、工具呼叫與完成狀態的介面。
- **不適合**：狀態不明確、使用者需讀取精確進度，或 3D 動畫會分散主要內容注意力的場景。
- **移植時注意**：文字標籤要和手勢一併呈現；對照真實工作狀態定義映射，避免只靠姿勢猜意義；為減少動態效果及低效能裝置準備替代呈現。

## 來源與查證

- [Kubai 引用貼文](https://x.com/Kubai087/status/2137784746088559043)，ID `2137784746088559043`。X 官方 oEmbed 確認作者為枯白 Kubai，文字稱這是效果很好的 3D 手部元件，連到作者原帖。
- [三秋十李 Sergio 原帖](https://x.com/LgyLight/status/2137568584507544028)，ID `2137568584507544028`。X 官方 oEmbed 確認作者為三秋十李 Sergio（@LgyLight），原文說明 SQ-Palma 是面向 AI Agent 的 3D 手部元件，並列出狀態、著色器與框架資訊。
- [作者的英文示範貼文](https://x.com/LgyLight/status/2137470014550855842)，ID `2137470014550855842`，由 X 官方 oEmbed 確認同一作者及「Give AI a hand」說明。其 X 官方 CDN 影片 media ID 為 `2137468498309988352`，時長 34 秒、1920 × 1080。從 `video.twimg.com` 取回影片，逐秒抽樣檢視並保留 10、11、19 秒影格；雜湊見 [evidence.json](evidence.json)。
- [作者的 SQ-Palma GitHub 專案](https://github.com/sanqiushili/sq-palma)提供 README、示範站與套件；本卡只記錄影片可見狀態，沒有把 README 的支援聲明寫成獨立驗收結果。
