---
title: "Demo Soundtrack：先標記互動事件，再分配音效語意"
kind: concept
product: null
author: "枯白 Kubai（@Kubai087）"
platforms: [web]
tags: [feedback, visual]
source: https://x.com/Kubai087/status/2130926447623827784
published_at: "2026-12-10T07:23:50+00:00"
date: 2026-12-10
missing: ["audio: 本輪未試聽，音色、音量與同步僅依官方文件說明，未驗證聽感", "runtime: 僅檢視示範六張時間取樣與README，未執行合成、任務App或驗證事件因果、幀同步及無障礙；不把演示App當上線產品"]
---

## 問題

產品示範影片裡，如何讓打開面板、調整選項與失敗等不同事件有可辨認的回饋，而非每次都套用同一種點擊聲？

## 做法

[作者原帖](https://x.com/Kubai087/status/2130926447623827784)與[直接回覆](https://x.com/Kubai087/status/2130926503944991111)連到[開源專案](https://github.com/kubai087/demo-soundtrack)。以下畫面來自55.233秒的任務App示範，並非產品操作驗收。

![](01-validation-error.png)
*約5秒：Priority仍為None，底部出現「Choose a priority first」，旁邊標示error音效類別；視覺錯誤訊息獨立存在。*

![](02-share-panel.png)
*約15秒：任務列表下方展開Share task區塊，包含連結欄位、Copy link與Done，畫面標示swoosh-up。*

![](03-priority-step.png)
*約35秒：Priority已是High，滑桿旁顯示tick標籤；這是離散取樣，不能據此斷言每一格都有準確同步的聲音。*

![](04-cue-monitor.png)
*約45秒的監看區：上方列曲風、調性與BPM，下方列出近期音效時間與類別，將配樂狀態和事件記錄分開。*

[官方README](https://github.com/kubai087/demo-soundtrack/blob/main/README.md)描述的方法：

- 先找點擊及UI變化的時間，記錄每個事件的時間與音效類別，再合成及合併到影片；有示範原始碼時讀取時間軸，僅有錄影時檢視候選影格。
- 按動作語意區分按鈕、滑桿步進、展開、關閉、完成與錯誤；七種背景曲風另行選擇，並非用節拍取代事件時間。
- 文件稱事件音效播放時會降低背景配樂。這是規格說明，本輪未試聽或量測。

## 為什麼有效（推論）

先定事件再選聲音，可能讓回饋與操作意義一致；畫面仍提供錯誤文字與狀態，避免只靠聲音理解結果。監看事件時間可協助人工核對，但畫面標籤不證明聲音已同步。

## 借鑑要點

- **適合**：可取得時間軸、需要凸顯狀態變化的介面示範影片。
- **不適合**：把影片後製聲音直接當成正式App的通知或無障礙設計，也不宜每次游標移動都加聲。
- **移植時注意**：先做事件表，保留視覺等效提示，再試聽音量、重複頻率與同步；未經試聽不要宣稱更自然或更清楚。

[來源與裁切證據](evidence-2026-12-10.json)。同內容自轉發[合併於此](https://x.com/Kubai087/status/2131016734165623009)。
