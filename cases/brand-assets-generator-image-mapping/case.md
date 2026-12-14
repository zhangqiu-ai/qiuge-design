---
title: Brand Assets Generator：讓素材選擇與幾何覆蓋共用一張持續可見的畫布
kind: product
product: Brand Assets Generator
author: Yordan Stoyanov
platforms: [web]
tags: [content-editing, data-display, visual]
source: https://brand-generator.stoyanov.works/
published_at: "2026-12-13T02:04:45+00:00"
date: 2026-12-14
missing: ["verification: 僅觀察公開桌面工具的預設圖選擇與畫布更新；未驗證自有圖片上傳、PNG 輸出、行動版或鍵盤操作", "license: 未找到並核對原始碼倉庫與授權，不能由索引摘要認定開源"]
---

## 問題

把一張素材變成有幾何圖形與座標線條的品牌氛圍圖時，如何讓創作者換素材、調整參數，又一直看得到構圖結果？

## 做法

![](01-default-canvas.png)
*預設畫面：左側窄控制欄，右側深色工作區保留直立畫布；乾葉圖上疊白色圓、連線、座標與細噪點。*

![](02-preset-picker.png)
*展開 Select preset image 後，左欄出現具名素材格，畫布仍留在原位作參照。*

![](03-selected-image.png)
*選擇 YS_Blue_Bloom 後，左欄標示所選名稱，右側換為藍黃花形素材，仍保有幾何覆蓋與座標視覺。*

- 左欄把 Image、Pixelate、Frame Text、Crosshair Frame、Chain、Detection、Shapes、Connections、Palette、Artboard Size 與 Texture / Noise 分組，部分可展開／收起；不是一次展開全部欄位。
- 圖片區先提供作者預設素材，再以 OR 分隔 Your Image／Replace Image。這次只觀察預設素材分支，不推定自有圖片上傳結果。
- Randomize All 與 Randomize All + Image 分成兩個入口，旁有說明後者會連同預設圖一起更換；本次未觸發隨機化。
- 控制項同時顯示滑桿、數值與短說明，例如 Image Opacity 0.85、Chain Count 11；畫布右上有 Download PNG。按鈕存在不等於已驗證匯出。

## 為什麼有效（推論）

- 選素材時保留大畫布，可把「選了什麼」與「組成什麼畫面」直接對照，減少在設定頁和結果頁之間切換。
- 把會連圖片一起改變的隨機化入口獨立命名，可讓探索範圍較容易預期；沒有使用研究或效率數據。

## 借鑑要點

- **適合**：以素材加程序圖形、紋理和排版產出視覺的創作工具。
- **不適合**：需要精確還原品牌規範，卻沒有可鎖定參數、復原或輸出校對的工作。
- **移植時注意**：讓換圖與調參共享預覽，但要補復原、素材來源授權、匯出尺寸與色彩檢查。幾何疊加是一種視覺方法，不能直接等同完整品牌識別設計。

## 來源與核對

[Kubai 推薦帖](https://x.com/Kubai087/status/2131933312604414446)發布於 2026-12-13 02:04:45 UTC，原文僅稱「可基于素材快速生成高级的品牌/运营氛围配图」，展開連結指向[工具本身](https://brand-generator.stoyanov.works/)，不是 Kubai 的作品。公開頁標示「Tool created by Yordan Stoyanov」，HTML metadata 也署名同一作者；沒有跟進整個作者網站。

`published_at`記推薦帖時間，並非工具首發日期。本次公開頁可直接載入，顯示 v1.1 與更新紀錄，因此標 product；不以未做完整測試為由標 concept。未核對開源倉庫或授權，索引「開源」描述不作已知事實。只觀察同一個選圖→畫布更新流程，保留三張 1440×1000 視窗中的 x=0、y=0、w=1440、h=930 裁圖，裁除底部聯絡資訊。紀錄見 [evidence-2026-12-14.json](evidence-2026-12-14.json)。
