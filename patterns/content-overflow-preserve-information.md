---
title: 空間不足時保留辨識資訊，並交代剩餘內容與完整值入口
tags: [data-display, navigation, accessibility]
cards: 4
date: 2026-12-08
---

## 問題

尾端省略和硬切邊界都能讓內容塞進容器，卻可能同時藏掉版本差異、精確值，以及「後面還有內容」的線索。需要先區分文字本身太長，還是可捲區域超出可見範圍。

## 共通做法

1. **先決定辨識資訊，再選省略位置。** [語義截斷](../cases/semantic-text-truncation/case.md)按標題、附件版本和路徑選尾端、中間或開頭省略；[029](../cases/kubai-999-029-content-overflow/case.md)比較同一組附件的不同版本，並把換行與降低次要資訊密度放在截斷之前。這兩卡支持文字取捨，不是所有清單都要改字串的規則。
2. **可捲內容在邊緣留下延續線索。** [列表漸變](../cases/kubai-scroll-gradient-affordance/case.md)比較頂端、途中與底端的遮罩；[Fluid Functionalism](../cases/fluid-scrollbar-overflow-signifier/case.md)用並排圖比較硬切與淡出，另說明捲軸懸停增強；[029](../cases/kubai-999-029-content-overflow/case.md)把橫向分頁與箭頭納入檢查。只在仍有內容的方向提示，不能把末列永久藏住。

推論：把「內容取捨」「區域是否可捲」「如何讀到完整值」分開決策，較容易避免以同一種省略號解決所有問題；這不是四卡共同驗證過的固定流程。

## 變體

| 情境 | 可借鑑的呈現 | 證據與邊界 |
| --- | --- | --- |
| 版本、附件與路徑 | 刪重複、留差異；依資訊位置選省略處 | [語義截斷](../cases/semantic-text-truncation/case.md)、[029](../cases/kubai-999-029-content-overflow/case.md)；沒有驗證所有資料都不撞名 |
| 固定高度清單 | 依捲動位置移除已到底的淡出 | [列表漸變](../cases/kubai-scroll-gradient-affordance/case.md)；只見示範片，未操作 |
| 捲軸平時隱藏 | 淡出常駐提示延續，懸停時增強捲軸 | [Fluid Functionalism](../cases/fluid-scrollbar-overflow-signifier/case.md)；靜態圖及原帖說明，未測觸控回退 |
| 被截斷的單項 | 僅溢出時提供全文浮層，另補焦點與觸控入口 | [029](../cases/kubai-999-029-content-overflow/case.md)；作者規格與取樣，不證明Tooltip時序或可及性已通過 |
| 窄工具列 | 標題換行、精簡次要動作，保留必要名稱與狀態 | [029](../cases/kubai-999-029-content-overflow/case.md)；未確認斷點、圖標名稱或精確值存取 |

## 反例與邊界

- **摘要不能代替精確核對。** [029](../cases/kubai-999-029-content-overflow/case.md)的窄版用k縮寫金額，並未展示完整精確值入口；不能作支付或財務確認方案。
- **保留尾碼仍可能撞名。** [語義截斷](../cases/semantic-text-truncation/case.md)提醒不同目錄、節目或系列可能共用尾碼；需增加保留位數或群組資訊。
- **文字列淡出與捲動淡出不同。** [029](../cases/kubai-999-029-content-overflow/case.md)保留圖中的工作區選單，是長名稱在列內淡出；不能單靠它證明橫向分頁的捲動邊界。完整方向示例另見[列表漸變](../cases/kubai-scroll-gradient-affordance/case.md)。
- **四卡均為concept參考。** 三卡含明示未實測或資料邊界；Fluid卡missing為空也不代表實測。沒有讀屏、鍵盤、真實手機或辨識率的驗收證據，見各支持卡的來源範圍。

## 借鑑要點

- **適合**：附件、長名稱、工具列、分頁列與獨立可捲清單。
- **不適合**：不需省略的短內容，或以懸停作為觸控裝置唯一的全文入口。
- **移植時注意**：先定不可丟失的差異與精確值，使用最長真實資料、翻譯及窄寬度測試；另驗證全文可讀可複製、遮罩不擋點擊、捲到邊界後末項完整。這些是移植檢查，不是來源已通過的結果。

## 支持卡片

- [semantic-text-truncation](../cases/semantic-text-truncation/case.md)：以項目差異選省略位置；concept，未操作原示範。
- [kubai-scroll-gradient-affordance](../cases/kubai-scroll-gradient-affordance/case.md)：捲動起點與終點的方向遮罩；concept，未驗證程式與瀏覽器行為。
- [fluid-scrollbar-overflow-signifier](../cases/fluid-scrollbar-overflow-signifier/case.md)：硬切與淡出靜態對照及捲軸說明；concept，非產品實測。
- [kubai-999-029-content-overflow](../cases/kubai-999-029-content-overflow/case.md)：差異、淡出、全文入口與降密度四類策略；concept，取樣與作者Prompt，未驗證時序、精確值或輔助技術。
