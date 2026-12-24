---
title: 編輯時保留結果：讓參數、來源與預覽可以就地對照
tags: [content-editing, forms, visual]
cards: 10
date: 2026-12-14
---

## 問題

調整濾鏡、色彩或曲面貼花時，如果控制面板遮住作品，使用者就得記住前一個狀態，再猜數值改變了什麼。這八張卡把主要結果與控制同時留在畫面中，但控制的形式隨任務改變。

## 共通做法

1. **讓調整入口靠近可比較的結果。** [ASCII Dither](../cases/ascii-dither-figma-plugin/case.md)用大圖預覽配右側參數列；[Quick Hues](../cases/quick-hues-color-editing/case.md)讓色彩模型與花形作品並排；[Simple 3D](../cases/simple3d-extrusion-decals/case.md)在曲面預覽旁保留來源曲線，貼花浮窗與曲面同時顯示。這是畫面配置，不證明即時渲染效能。
2. **控制方式跟著正在編輯的對象走。** ASCII與Dither兩張面板的專屬項目不同，不能把字元取樣當成所有濾鏡通用參數；Quick Hues以空間模型補數值與滑桿；Simple 3D另開平面貼花浮窗調整文字。來源分別見[濾鏡](../cases/ascii-dither-figma-plugin/case.md)、[色彩](../cases/quick-hues-color-editing/case.md)、[曲面](../cases/simple3d-extrusion-decals/case.md)。
3. **保留同一參照，辨認變的是哪一部分。** ASCII Dither比較同一山景；Quick Hues保留同一花形輪廓並改色；Simple 3D右側保留來源曲線和文字。推論：固定來源有助於把變化歸因到參數，但沒有控制變量的成效測試（[ASCII](../cases/ascii-dither-figma-plugin/case.md)、[Quick Hues](../cases/quick-hues-color-editing/case.md)、[Simple 3D](../cases/simple3d-extrusion-decals/case.md)）。

[Lody GenUI](../cases/lody-genui-session-actions/case.md)把花朵圖、Preset、圖層開關與滑桿放在同一對話卡；另一個Launcher用明確按鈕送出新請求。可借鑑本地調整與再次生成的界線，但影片取樣不證明狀態持久性或完整事件因果。

[dinggao工作台](../cases/dinggao-component-preview-reuse-workbench/case.md)將大預覽與速度、裝置畫框及四種複用選項並排；複製按鈕寫明Prompt與Source。這是預覽與交付選擇的變體，不表示速度控制能改作品內容，也未驗證複製結果（product，僅官方素材與取樣）。

[030流式文字](../cases/kubai-999-030-streaming-text/case.md)固定同一段示例內容與對話位置，共用Unit／Speed，切模式時再換Edge、Flicker、Blur或Distance等專屬項目。可借鑑把模糊的質感要求拆成可比較維度；取樣不證明每個滑桿與結果的因果，調參面板也不應直接進正式產品（concept）。

[Brand Assets Generator](../cases/brand-assets-generator-image-mapping/case.md)在展開素材格時仍保留畫布，選定新圖後保留原有幾何覆蓋；選圖與隨機化範圍分開命名。只有預設圖分支經觀察，上傳、復原與輸出不能由按鈕存在推定成功（product）。

## 變體

| 編輯任務 | 結果與控制的安排 | 參考 |
| --- | --- | --- |
| 網點／字元紋理 | 大圖預覽、單欄參數、模式專屬項目與輸出入口 | [ASCII Dither](../cases/ascii-dither-figma-plugin/case.md) |
| 多色向量配色 | 空間色彩模型、滑桿／讀值與原作品並排 | [Quick Hues](../cases/quick-hues-color-editing/case.md) |
| 曲面與貼花 | 三維預覽、平面貼花浮窗及原曲線並存 | [Simple 3D](../cases/simple3d-extrusion-decals/case.md) |

## 反例與邊界

- **畫面可見，不等於輸出可用。** ASCII Dither未安裝、未驗證匯入／匯出；Quick Hues未測色彩精度與復原；Simple 3D只見Developer VM，未核對公開提供及矢量圖層輸出。這些數值／按鈕都不能作執行驗收，見[濾鏡](../cases/ascii-dither-figma-plugin/case.md)；另見[色彩](../cases/quick-hues-color-editing/case.md)與[曲面](../cases/simple3d-extrusion-decals/case.md)各自缺漏。
- **靜態對照不等於操作前後。** ASCII與Dither兩張截圖有不同設定，未看到一次切換如何保留參數；不將它們寫成已驗證的模式狀態保存（[ASCII Dither](../cases/ascii-dither-figma-plugin/case.md)）。
- **選取高亮不等於材質。** 曲面上的藍色／黃色高亮會隨編輯狀態改變，不能照搬成最終輸出顏色（[Simple 3D](../cases/simple3d-extrusion-decals/case.md)）。
- **證據限制。** ASCII Dither、Quick Hues、Lody、dinggao及Brand Assets Generator為product但未實測；Simple 3D、Forma與030為concept。全部只支持公開畫面與取樣觀察，沒有證明低延遲、可及性或學習效率。

- **部位名與模型對照也需要驗證。** [Forma](../cases/forma-semantic-selector-model-preview/case.md)把具名部位、模型與匯出比較並列；目前僅展示片取樣，不證明選擇器實際命中、修復或匯出成功，旁列指標也不是獨立基準測試。

## 借鑑要點

- **適合**：參數會改變可見作品、且需要反覆比較的創作工具。
- **不適合**：單一簡單欄位也引入龐大空間控制，或為保留預覽而把必要控制縮得無法操作。
- **移植時注意**：先定編輯範圍與參照物，再選控制方式；窄視窗可分層顯示，但應保留回到結果的明確入口。另測重設、撤銷、鍵盤等效操作、輸出一致性及未保存狀態。以上是移植建議，來源未驗證。

## 支持卡片

- [ascii-dither-figma-plugin](../cases/ascii-dither-figma-plugin/case.md)：預覽與模式專屬參數並排；product，靜態公開圖片，未操作或驗證現行上架。
- [quick-hues-color-editing](../cases/quick-hues-color-editing/case.md)：色彩模型、數值與作品並排；product，示範影片取樣，未測精度或插件操作。
- [simple3d-extrusion-decals](../cases/simple3d-extrusion-decals/case.md)：曲面預覽與貼花浮窗共存；concept，Developer VM示範，未核對公開提供或矢量輸出。

- [forma-semantic-selector-model-preview](../cases/forma-semantic-selector-model-preview/case.md)：具名部位與模型／匯出示例對照；concept，未驗證選取、修復、匯出或比較指標。

- [lody-genui-session-actions](../cases/lody-genui-session-actions/case.md)：對話內的圖形與參數同卡、Launcher另行送出生成；product，官方影片取樣，未測狀態保存或API。

- [dinggao-component-preview-reuse-workbench](../cases/dinggao-component-preview-reuse-workbench/case.md)：大預覽旁保留速度、裝置畫框、複用格式與明確複製入口；product，未操作工作台或驗證輸出。

- [kubai-999-030-streaming-text](../cases/kubai-999-030-streaming-text/case.md)：共同節奏／粒度與模式專屬參數分組，固定內容比較；concept，未操作Playground或真實串流。

- [brand-assets-generator-image-mapping](../cases/brand-assets-generator-image-mapping/case.md)：選圖面板與畫布同屏、換圖後保留程序構圖；product，僅觀察預設素材選擇，未驗證輸出。

- [kubai-999-034-layered-wave-light](../cases/kubai-999-034-layered-wave-light/case.md)：分層光效參數與卡片預覽；concept，未操作 Playground。

- [jackywine-live2d-workbench](../cases/jackywine-live2d-workbench/case.md)：角色畫布與多組面部滑桿同屏，背景縮圖另開；concept，僅影片抽樣，未操作工具。
