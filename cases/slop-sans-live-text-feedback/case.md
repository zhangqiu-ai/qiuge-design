---
title: "Slop Sans：在文字中即時標示可疑套話"
kind: concept
product: "Slop Sans"
author: "Michael（@michael_chomsky）"
platforms: [web]
tags: [feedback, content-editing, accessibility]
source: https://x.com/michael_chomsky/status/2135554079753711864
date: 2026-12-24
published_at: "2026-12-23T01:52:23.946+00:00"
missing: ["作者展示的檢測比例未附測試方法；未驗證正確率、誤報率與輔助技術讀取方式"]
---

## 問題

寫作時要找出可能由 AI 生成的套話，若另開檢查面板，標記可能會和原文脫節。

## 做法

影片先比較一般字體與 Slop Sans。切換字體後，句中的片語「thrilled to announce」與「game-changing」下方出現紅色波浪線；接著在文字欄輸入另一句話，符合作者規則的片段也以底線標出。

![標題字體](01-headline.jpg)
*開場先展示沒有標記的標題字體。*

![句中標記](02-underlined-phrase.jpg)
*一整句文字中只有特定片語下方出現紅色波浪線。*

![字體比較](03-font-comparison.jpg)
*一般字體與 Slop Sans 並排，差異落在文字內的標記。*

![輸入時標記](04-live-typing.jpg)
*新輸入的文字仍在原欄位中，波浪線跟著可疑片語出現。*

![作者的說明頁](05-claim-card.jpg)
*結尾列出字體名稱與作者網站。*

作者稱模型預測被編碼進 OpenType 定位表，可不靠 JavaScript 顯示底線；影片中的介面演示不證明模型判斷準確或適用於其他字體環境。

## 為什麼有效（推論）

- 標記留在原句下方，可能比把整段送到另一個評分面板更容易回到需檢查的文字。
- 底線容易被理解成拼字或語法錯誤提示，因此用途與判斷不確定性應有清楚說明。

## 借鑑要點

- **適合**：可由作者自行判斷的寫作提示或低風險草稿輔助。
- **不適合**：把模型標記當成抄襲判定、作者身分證據或自動拒稿依據。
- **移植時注意**：提供停用和替代顯示方式；不要只靠顏色或底線傳達判斷，並測試拼字檢查器、螢幕閱讀器和不同字型的相容性。

原帖由 [Michael](https://x.com/michael_chomsky/status/2135554079753711864)發布；枯白引用 [Kubai 帖](https://x.com/Kubai087/status/2135589713641898078)。24 秒影片抽樣與素材雜湊見[證據](evidence.json)。
