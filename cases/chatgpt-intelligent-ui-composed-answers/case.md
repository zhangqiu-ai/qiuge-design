---
title: "ChatGPT Intelligent UI：用基礎元件組合文字、圖解與互動"
kind: product
product: "ChatGPT"
author: "OpenAI"
platforms: [web]
tags: [ai-chat, data-display, content-editing]
source: https://openai.com/index/how-we-built-intelligent-ui/
date: 2026-12-21
missing: ["互動：圖為官方文章示例的本地渲染，未驗證 ChatGPT 各平台的即時生成"]
---

## 問題

純文字難以同時表達尺寸關係、比較與可操作的示例。每種問題都依賴固定卡片，也會限制可組合的內容。

## 做法

OpenAI 說明其回應格式結合 Markdown、JavaScript 與 JSX，讓模型使用 box、text 等基礎元件組合介面。文章示例將手錶尺寸標在圖上，並把季節落日示意與日期滑桿放在解說旁。作者說明由編譯器、執行環境及各平台的渲染器處理呈現。

![手錶圖用標線呈現錶殼直徑、錶耳長度與錶帶寬度。](01-watch-diagram.png)
*手錶圖用標線呈現錶殼直徑、錶耳長度與錶帶寬度。*

![三個季節位置示意以不同落點對照西南、正西與西北。](02-sunset-diagram.png)
*三個季節位置示意以不同落點對照西南、正西與西北。*

## 為什麼有效（推論）

讓圖解、文字與控制圍繞同一問題，可能減少使用者自行將數值對回圖形的負擔。元件預設也有助於維持視覺一致。

## 借鑑要點

- **適合**：需要圖解、比較或簡單互動的知識回答。
- **不適合**：只需短文字的對話，或無法驗證生成內容的高風險操作。
- **移植時注意**：限制元件與可執行能力，處理串流未完成、鍵盤操作及不同平台的呈現。先測量延遲與資源成本。

## 來源與核實

[OpenAI 工程文章](https://openai.com/index/how-we-built-intelligent-ui/)為主要來源，經[相關分享](https://x.com/vikingmute/status/2134282778959282361)發現。圖為文章內的 SVG 示例渲染，未作為產品實機截圖。

## 2026-12-22 來源補充

[Shane Wei 分享](https://x.com/szw666888/status/2134512365559558195)連到同一篇 OpenAI 工程文章。另見 [Lumi 對話圖表示例](../lumi-interactive-generated-answers/case.md)，其實作範圍尚未驗證。
