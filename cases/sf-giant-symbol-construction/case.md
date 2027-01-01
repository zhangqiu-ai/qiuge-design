---
title: SF Builder：以量測、中心線與字重主稿建構系統符號
kind: product
product: SF Giant
author: Edward Sanchez（SF Giant）；枯白 Kubai（分享）
platforms: [ios, macos]
tags: [visual, accessibility, content-editing]
source: https://x.com/Kubai087/status/2138454320194662721
date: 2027-01-01
published_at: 2026-12-31
missing: ["Kubai 貼文已由官方 oEmbed 核對文字；連結所指文章與官網未保存貼文附件"]
---

## 問題

自製系統符號若只照外觀描出路徑，放進文字或工具列後可能和既有符號的尺度、筆畫重量不合；彎折、填色與多種字重也會暴露線寬或間距問題。

## 做法

![SF Giant 的蜜蜂符號](01-bee.png)
*官網文件的橘色身體與白色翅膀蜜蜂示例；此圖呈現完成符號，不是 SF Builder 編輯畫面的截圖。*

SF Giant 的官方網站將 SF Builder 說明為 coding agent 的符號繪製流程。先描述符號所需的視角與辨識細節，並找相近 SF Symbols 作參考；再以超過 7,500 個 SF Symbols 的量測值引導筆畫粗細、間距與整體尺度。筆畫以中心線表達，由工具沿中心線兩側描出外輪廓，並垂直於路徑量測寬度，讓彎曲段維持一致。對稱圖形可沿中央翻轉，比對兩側輪廓差異。

字重處理以 Ultralight、Regular、Black 三份主稿為起點，混合出其餘字重，並檢查各字重的輪廓與填色。官方示例特別指出，噴泉盆沿下的線條在填色版本會成為留白；水流用較細筆畫，使其在 Black 字重仍彼此分開。上述為作者產品文件陳述，沒有在本次安裝或執行 Builder。

## 為什麼有效（推論）

量測基準把符號與系統字體周邊的比例、筆畫視為同一套規格；中心線表達把線條方向與描邊厚度拆開調整；三份主稿則讓粗細過渡有明確端點。對稱疊合和逐字重檢查把容易只靠肉眼漏掉的偏差變成可見比較。這些是對工具流程的設計解讀，不代表已做可用性測試。

## 借鑑要點

- **適合**：要製作一組可隨字級與字重使用的介面符號，且需要描繪工具協助檢查曲線或對稱性時。
- **不適合**：單張展示插畫、沒有系統符號相容需求，或無法取得一致參考規格的情境。
- **移植時注意**：依目標平台重新量測基準，不直接複製 SF Symbols 規格；在實際尺寸與填色／描邊版本檢查細節、負空間及相鄰筆畫，並把自動生成結果交由設計者確認。

## 來源與核對

- [Kubai 分享帖（指定 ID）](https://x.com/Kubai087/status/2138454320194662721)：官方 oEmbed 顯示 Kubai 分享 SF Giant 擴展包與圖標設計經驗文章；本卡的建構細節來自官網文件。
- [Edward Sanchez 的正式發布帖](https://x.com/edwardsanchez/status/2137944230199001183)：Kubai 貼文的短連結直接指向此帖及作者的圖標文章；兩個短連結均已解析。
- [SF Giant 官網](https://sfgiant.app/)及[官方文件](https://sfgiant.app/docs/#sf-builder)：本次直接讀取公開頁面；蜜蜂原圖取自官方文件 `docs/art/bee.png`。中心線、量測、對稱檢查、三主稿／九字重與噴泉細節均依官網 SF Builder 段落核對。
- [Edward Sanchez：The Art and Psychology of Icons](https://edwardsanchez.design/what-i-know-about-icons-708ef3bbd978)：作者既有圖標原則文章，補充其符號設計背景；本卡的流程細節以 SF Giant 官網為證。
- 去重檢查：在 `cases` 與 `patterns` 搜尋 SF Giant／sfgiant 未找到同產品卡。既有圖標狀態、Kubai Icons 風格生成及 IconKit 轉換卡分別處理狀態語義、另一套圖標資產生成流程與既有 SVG 轉換，設計問題不同，因此本卡獨立記錄 SF Builder 的筆畫建構和字重檢查方法。
