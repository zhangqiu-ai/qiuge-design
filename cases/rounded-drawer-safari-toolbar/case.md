---
title: Rounded Drawer：讓網頁抽屜延伸至 Safari 工具列下方
kind: product
product: rounded-drawer
author: SkyWT (@skywt2003)
platforms: [web]
tags: [visual, feedback, navigation]
source: https://x.com/skywt2003/status/2130653129641500858
published_at: "2026-12-09T13:17:46Z"
date: 2026-12-09
missing: ["runtime: 未操作元件或在 iPhone Safari 真機驗證；機型覆蓋、圓角精度、iPhone Duo 與六種 pose 均只是作者聲稱", "interaction: 原帖為五張靜態圖，未驗證開關、拖曳、鍵盤、焦點、讀屏及減少動態", "media_id: 公開SSR未回傳五圖的數字媒體ID，證據使用原始media檔名識別，不以貼文ID代替"]
---

## 問題

在行動瀏覽器裡，網頁抽屜與工具列各自占用底部空間，容易出現面板停在工具列上方、圓角與螢幕邊緣不連續的視覺斷層。

## 做法

以下是原作者五張靜態展示圖中的三張裁圖，不是本庫真機測試，也不是動畫連續影格。原圖顯示的機型推測與 Safari 判斷值僅為示範頁輸出。

![緊湊工具列上的抽屜](01-compact-toolbar.jpg)
*白色抽屜沿底部圓角收邊，Safari 的返回、網址與分頁膠囊覆在白色面板之上。*

- 抽屜以白色大面板疊在變暗的原頁之上；標題置中，右上角是圓形關閉入口。正文與底部藍色「確定」按鈕分開，按鈕上方保留大塊空間。
- 面板的視覺底部延伸到瀏覽器工具列後方；操作按鈕則留在工具列上方，沒有把主要動作放到網址膠囊下面。

![展開工具列上的抽屜](02-expanded-toolbar.jpg)
*網址列與瀏覽器操作列分成兩排，白色抽屜仍延伸到底部，藍色按鈕位於兩排工具列上方。*

- 展開工具列的靜態範例中，主要按鈕位置更高，保留給瀏覽器的區域也更高；這三圖不能證明調整發生的即時過程。

![頂部網址列布局的底部區域](03-top-address-bar.jpg)
*原圖網址列位於頂部；此裁圖保留底部單排瀏覽器圖示與其上方的確定按鈕。*

- 同一面板視覺語言用於不同 Safari 布局，工具列位置的差異沒有改成另一套面板樣式。
- [官方元件文件](https://github.com/Skywt2003/rounded-drawer/blob/main/packages/rounded-drawer/README.md)給出具體整合條件：文件設 `viewport-fit=cover`、保持 document 本身不捲動、改用獨立的 viewport 高度捲動容器，並使用預設 body portal；每份文件使用一個 provider。
- 文件將工具列下方渲染與 Motion spring 限於「底部抽屜且沒有 snap points」；其他方向與帶 snap points 的抽屜使用 Base UI 的 viewport 內互動。這是文件規格，未執行驗證。

## 為什麼有效（推論）

面板延伸至工具列下方，可以讓內容背景看起來連續；將操作區與背景延伸分開處理，則可能兼顧視覺完整與點擊空間。這不是轉換率或操作速度的實測結論。

## 借鑑要點

- **適合**：以行動 Safari 為主要情境、希望底部確認面板接近系統 sheet 視覺的網站。
- **不適合**：直接把所有瀏覽器、內嵌 WebView、方向與 snap-point 組合視為同等支援，或把背景延伸等同按鈕可用區域。
- **移植時注意**：先確認頁面捲動與 portal 結構，再分別驗證緊湊、展開、頂部工具列與鍵盤狀態。保留一般 viewport 內抽屜的可用布局；焦點管理、關閉方式及減少動態需另外驗收。

## 來源與核對範圍

已核對 [SkyWT 原帖](https://x.com/skywt2003/status/2130653129641500858)、作者同串回覆、[官方倉庫](https://github.com/Skywt2003/rounded-drawer)與上述元件文件。[Kubai 引用](https://x.com/Kubai087/status/2130660137551741208)只有推薦語，不是作品署名。作者回覆提供 [公開 demo](https://drawer.skywt.net)，並提醒要在 Safari 打開，X 內建瀏覽器不生效；本次未操作 demo。

kind 為 product，依據是作者發布可用元件、公開套件整合方式與實作倉庫，不代表任何手機硬體或相容性宣稱已被本庫證實。作者稱匹配所有 iPhone 圓角並支援 iPhone Duo 六種 pose；[同串限制說明](https://x.com/skywt2003/status/2130653163464388665)又指出雙屏模式無法判斷頁面位於左側或右側，文件亦列 Split View 不完美。本庫只記錄這些說法，未獨立驗證硬體型號、系統版本或覆蓋範圍。

五張原圖已逐張實看，保留三張僅含設計的裁圖；沒有帳戶頭像、私人資料、完整 Prompt 或原始影片。貼文與素材識別、裁切座標及文件雜湊見 [證據記錄](evidence-2026-12-09.json)。
