---
title: "showcase-ui：從真實介面製作產品展示短片"
kind: product
product: showcase-ui（noemuch/skills）
author: Noé Chagué（@noechague）
platforms: [web]
tags: [visual, content-editing, feedback]
source: https://noechague.com/writing/film-the-interface-you-ship
date: 2027-01-02
published_at: 2026-12-31T16:28:38+00:00
missing: ["未實際安裝或執行 Skill"]
---

## 問題

以重繪方式製作產品演示片，容易令畫面偏離實際可操作的介面。單純拍攝操作又可能缺少清晰的敘事、焦點與節奏。

## 做法

作者 Noé Chagué 將自己對一段命令選單影片的修改意見整理成 `showcase-ui` Skill。官方文章說明它從正在運行的介面擷取標記、樣式、字型與圖片，按一份短流程操作真實介面狀態，再組成短片。狀態無法在頁面重現時，流程應回報問題，而非補畫不存在的狀態。

![命令選單的選取列保持清晰，周邊列依距離逐漸模糊。](01-focus-depth.jpg)
*作者示範將焦點放在當前選取列，並以景深引導觀看。*

![方向鍵按下時只改變色調，按鍵本身維持原位。](02-keyboard-feedback.jpg)
*鍵盤輸入以色調回饋呈現，避免做成滑鼠按鈕的下沉效果。*

作者描述的規則包括一個使用者目標、3–8 個動作、12–25 秒，以及每個鏡頭維持單一角度和緩慢移動。片段會先產生影格表供檢視，取得同意後才渲染；文章亦明確列出示範片有超時長、鏡頭數過多等違規，故不能把示範片本身當成完全符合規則的成品。

## 為什麼有效（推論）

以真實執行中的元件作為素材來源，可能減少宣傳畫面與可用產品之間的差距。把規則寫成可檢查條件，也能在渲染前暴露部分節奏與合成問題；審美判斷仍需由人完成。

## 借鑑要點

- **適合**：已能在瀏覽器中操作、需要短篇展示的元件、模式或單一畫面。
- **不適合**：跨多頁旅程、需要指標游標、旁白或配樂的展示；官方文章說明此版本尚未涵蓋這些內容。
- **移植時注意**：先核對實際資料與畫面再發布；影格檢查和技術規則不能代替人工聽看及同意。

## 來源與核實

依作者[官方文章](https://noechague.com/writing/film-the-interface-you-ship)及[官方 Skill 原始碼](https://github.com/noemuch/skills/tree/main/skills/showcase-ui)整理。圖片取自作者文章，原始圖片網址與 SHA-256 見 [evidence.json](evidence.json)。Kubai 的[分享帖](https://x.com/Kubai087/status/2138869510539252157)引用 [Noé 原帖](https://x.com/noechague/status/2138673698341097606)；官方嵌入與引用連結已核對。圖片來自作者文章。未安裝或執行 Skill。
