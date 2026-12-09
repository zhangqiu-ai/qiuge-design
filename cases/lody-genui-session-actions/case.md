---
title: Lody GenUI：在對話裡操作狀態，再用表單把下一步送回會話
kind: product
product: Lody
author: lody (@lody_ai)
platforms: [web]
tags: [ai-chat, content-editing, feedback]
source: https://x.com/lody_ai/status/2130559798714470749
published_at: "2026-12-09T07:06:54Z"
date: 2026-12-09
missing: ["runtime: 僅核對官方發布與示範影片，未操作產品、驗證版本覆蓋、狀態持久性或API", "motion: 72.330秒影片以12秒間距抽樣六圖，未逐幀驗證事件順序與所有互動；未測鍵盤、讀屏與錯誤恢復"]
---

## 問題

在對話中調整圖形或小工具時，如果每個細節都只能再寫一句提示，使用者很難直接比較狀態；而單純展示一張圖，又無法把下一步操作接回原有會話。

## 做法

[官方發布](https://x.com/lody_ai/status/2130559798714470749)列出 inline elements、live stateful UI、theme-native components、state-driven SVG／wireframes，以及按鈕向 session 回送 prompt 的能力。以下只記錄其影片抽樣可見的展示，並非本庫操作結果。

![對話內的互動格子](01-inline-grid.png)
*3×3節點圖、POWER OUTPUT進度條與A1至C3按鈕都放在同一個對話內卡片。*

- 圖形、目前數值與操作控件收在同一深色區塊；進度條旁同時寫出百分比與已啟用節點數，讓視覺圖形有可讀的文字對照。
- 遊戲下方有預設選單、Reset與Hint開關。不同抽樣畫面出現不同預設與提示狀態，但抽樣不足以重建每次點擊的完整因果。

![將配置送回會話的表單](02-session-launcher.png)
*Custom GenUI Studio Launcher含構想輸入、類型選單、功能勾選與Generate This GenUI按鈕，右上標出lody.sendPrompt。*

- Launcher把下一步拆成輸入想法、選擇類型、勾選Live SVG／Sliders & Presets／Mock Wireframe，再使用主要動作；旁邊提供Try Sample Idea作為較低成本的入口。
- 影片後續抽樣中出現新使用者訊息、Working／Thinking文字，再出現花朵可視化。這支持「表單與會話相接」的展示意圖；未由抽樣獨立證明確切送出時刻或後端執行路徑。

![帶控件的生成圖形](03-stateful-flower.png)
*花朵圖下方有Preset、Palette、圖層開關及Petals、Bloom Radius等滑桿，右側列出目前數值。*

- 生成結果延續對話的暗色外觀；圖形與可調參數保持在一張卡裡，讓結果可繼續調整。
- 影片先展示花朵，再展示帶滑桿的狀態；本輪未測參數範圍、回退、保存或重新載入。

## 為什麼有效（推論）

把細節調整放進結果本身，可能減少重複描述參數的負擔；把較大的後續生成保留為明確按鈕，則讓直接操作與再次請求AI有可辨識的界線。這不是效率提升的實測結論。

## 借鑑要點

- **適合**：圖形探索、資料示意與有有限可調參數的生成內容。
- **不適合**：需要嚴格精度、審計或可重現計算，卻只依賴生成介面外觀的任務。
- **移植時注意**：先界定哪些控件僅改本地狀態、哪些會送出新請求；新增等待、失敗、取消與狀態保存的明確回饋。這些是移植要求，未在來源中驗收。

## 來源與核對範圍

已讀官方完整主文，並以[原帖](https://x.com/lody_ai/status/2130559798714470749)核對發文者、時間與媒體縮圖；[Kubai轉發](https://x.com/Kubai087/status/2130567215229653126)的嵌入原作提供完整72.330秒媒體資料。轉發文字被截斷，未將它當完整原文或作品署名。

kind為product，依據是產品官方發布GenUI及產品內示範；未操作不代表已完成實機驗收。媒體ID為`2130558914408370176`，與原帖ID`2130559798714470749`不同。抽樣六張後保留三張只含工作區的裁圖，移除帳戶、對話訊息與完整Prompt；原始影片及未裁原始影格已刪除。詳見[證據記錄](evidence-2026-12-09.json)。
