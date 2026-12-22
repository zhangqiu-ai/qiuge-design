---
title: 動效的空間連續：從觸發處出發，讓狀態變化有來處與去處
tags: [visual, feedback, navigation]
cards: 26
date: 2026-12-14
---

## 問題

選單、詳情頁、Toast、被刪除的卡片如果憑空出現或消失，使用者得自己比對新舊畫面，才知道剛才操作的東西去了哪裡、新表面又跟哪個入口有關。下列卡片從不同元件切入，處理的是同一個問題：狀態變化的起點、路徑和終點，要對應到使用者剛才的操作。

## 共通做法

1. **從觸發處展開，沿原路收回。** 由按鈕叫出的浮層，縮放原點要設在靠近觸發處的那一角，不要用面板中心。Emil 的對照示範中，左欄寫 `transform-origin: center`，右欄寫 `top left`，兩邊完成態一樣，只有中間影格看得出差別（[emil-dropdown-trigger-transform-origin](../cases/emil-dropdown-trigger-transform-origin/case.md)）。Transitions.dev 的加號入口和展開後的選單用同一塊中央區域，收回時也回到按鈕（[transitions-dev-state-preserving-components](../cases/transitions-dev-state-preserving-components/case.md)）。Liquid Gooey 讓次要動作先黏在原按鈕上，再分離出去，原觸發位置換成關閉圖示（[liquid-gooey-detached-control-motion](../cases/liquid-gooey-detached-control-motion/case.md)）。枯白 015 的卡片圖片擴成頭圖，下拉時沿原路收回（[kubai-999-015-continuity](../cases/kubai-999-015-continuity/case.md)）。
2. **用共享元素接起前後兩個狀態。** 枯白 015 的例子包括：列表行的標題變成頁面標題、迷你播放條的封面和按鈕移到完整播放頁、資料卡的小柱接成圖表柱、搜尋時匹配的結果上移而其餘淡出。卡片也提醒，每次只選一個主要錨點（[kubai-999-015-continuity](../cases/kubai-999-015-continuity/case.md)）。
3. **結果留在操作的位置。** 慢放示範中，Publish、Publishing、Published 在同一個按鈕容器裡依序替換（[kubai-slowed-ui-microfeedback](../cases/kubai-slowed-ui-microfeedback/case.md)）。枯白 016 的 Progress Toast 完成後在原位置變形成結果和 Open 按鈕，Undo 之後也是原地變成「Task restored」（[kubai-999-016-toast-vs-notification](../cases/kubai-999-016-toast-vs-notification/case.md)）。
4. **把離場和補位當成同一段過程。** 枯白 014 的卡片離場時會影響周圍元素，刪除後剩下的卡片再重新排列（[kubai-999-014-card-deletion](../cases/kubai-999-014-card-deletion/case.md)）。枯白 016 的 Notification 被移除時向右滑出，下方的卡片跟著補位（[kubai-999-016-toast-vs-notification](../cases/kubai-999-016-toast-vs-notification/case.md)）。書頁卡片只翻動卡片本身，鄰近卡片不動，離開時倒序合上（[kubai-999-006-book-card](../cases/kubai-999-006-book-card/case.md)；12月5日已補核X原帖全文；未新增影片或互動驗證）。
5. **用相對運動表達層級。** 側邊導覽收合時，選單留在下層不動，內容頁從上層滑過去遮住它，對照組則是兩者一起橫移（[batuhan-sidenav-page-overlay](../cases/batuhan-sidenav-page-overlay/case.md)）。
6. **依意圖選曲線和時長，不要全站一條曲線。** 枯白 011 的建議是：入場用 ease-out，退場用 ease-in，畫面內兩點移動用 ease-in-out，持續進度用 linear；overshoot 只用在勾選、按讚這類小回饋，spring 用在鬆手歸位（[kubai-999-011-animation-easing](../cases/kubai-999-011-animation-easing/case.md)）。懸停浮層也照意圖調整等待時間：第一次顯示前先等，之後同組項目直接切換，移出時留緩衝；浮層越大等越久（[kubai-999-025-hover-timing](../cases/kubai-999-025-hover-timing/case.md)）。
7. **手勢鬆開後延續原本的速度。** 拖曳、碰到邊界時的 rubber banding，以及鬆手後保留的動量，要放在同一次手勢裡處理，落點要事先定好（[gesture-sheet-momentum-rubberband](../cases/gesture-sheet-momentum-rubberband/case.md)）。
8. **用共同詞彙寫需求。** 跟 Agent 溝通時用空間一致性、方向感知、layout animation、crossfade 這類名稱，並補上觸發、目標物件、取消和 reduced-motion 規則（[motion-vocabulary-actionable-brief](../cases/motion-vocabulary-actionable-brief/case.md)）。

9. **把表面、內容與背景分開排節奏。** [枯白027](../cases/kubai-999-027-refined-entrances/case.md)要求透明度先完成，工具列容器先延展、內容再跟上；前景可回彈，背景只退後與模糊。橫向子選單壓縮寬度，向下選單壓縮高度；這些是作者規格與影片觀察，未驗證實際參數。

推論：這些做法的共同前提是，每個移動的元素都要回答兩件事：它從哪裡來（觸發處或舊狀態），要到哪裡去（新位置、原路收回，或由鄰居補位）。答不出來的動畫，多半只是裝飾。

[Ayoub四款SwiftUI示範](../cases/ayoub-four-swiftui-motion-demos/case.md)以杯子姿態、整車轉向把手、箱體揭曉獎卡、圖表與讀值並存，補充「操作物件留在前後狀態」的做法。作者描述觸發，影片僅支持畫面變化；不是實機姿態、解鎖或量測資料的驗收（concept）。

[Ian禮品卡許願](../cases/ian-gift-card-wish-redeem/case.md)用同一追光與卡片表達聚焦、錯誤與結果，但它是戲謔原型，不能把假成功視為錯誤恢復。[Andreas Tooltip](../cases/andreas-tooltip-group-instant-switch/case.md)則在首次等待後立即接續組內提示；只有替換，不支持整個提示框連續滑動或水平捲動的推定。兩張均concept，未量測或操作。

## 變體

| 情境 | 做法 | 例子卡片 |
| --- | --- | --- |
| 按鈕叫出的下拉選單、Popover | 縮放原點設在靠近觸發處的那一角，收合時反向 | [emil](../cases/emil-dropdown-trigger-transform-origin/case.md)、[transitions-dev](../cases/transitions-dev-state-preserving-components/case.md) |
| 浮動動作群 | 先黏著原按鈕，再分離成獨立控制項 | [liquid-gooey](../cases/liquid-gooey-detached-control-motion/case.md) |
| 列表 → 詳情、迷你播放器 → 全頁 | 共享標題、圖片或封面，沿原路返回 | [kubai-015](../cases/kubai-999-015-continuity/case.md) |
| 提交、上傳、可撤銷操作 | 在同一個容器原地變形，文案和圖示跟著狀態替換 | [kubai-slowed](../cases/kubai-slowed-ui-microfeedback/case.md)、[kubai-016](../cases/kubai-999-016-toast-vs-notification/case.md) |
| 刪除卡片或通知 | 離場效果之後接剩餘項目的補位 | [kubai-014](../cases/kubai-999-014-card-deletion/case.md)、[kubai-016](../cases/kubai-999-016-toast-vs-notification/case.md) |
| 懸停翻開的卡片 | 只動卡片本身，鄰近卡片和命中區留在原位 | [kubai-006](../cases/kubai-999-006-book-card/case.md) |
| 可收合側欄 | 選單在下層不動，內容頁從上層滑過去遮住 | [batuhan](../cases/batuhan-sidenav-page-overlay/case.md) |
| 底部面板、可拖小窗 | 跟手拖曳、邊界阻力、鬆手保留動量後吸附 | [gesture-sheet](../cases/gesture-sheet-momentum-rubberband/case.md) |
| 工具列提示、資料卡 | 第一次延遲顯示，同組接續項目直接切換，移出時留緩衝 | [kubai-025](../cases/kubai-999-025-hover-timing/case.md) |
| 條件式排程表單 | 原卡片增高、逐步換入日期與頻率，底部動作跟隨 | [預約付款](../cases/kubai-scheduled-payment-accordion-continuity/case.md) |
| 元件入場與選取工具列 | 依展開方向壓縮，容器先入場、內容延後，背景不回彈 | [kubai-027](../cases/kubai-999-027-refined-entrances/case.md) |
| 購物加入與詳情 | 原按鈕確認，再於同頁顯示購物袋 | [Oil UI](../cases/oil-motion-feedback-continuous-cart/case.md) |
| 示範詞彙與互動溝通 | 名稱並排呈現選單、卡片與照片的狀態變化 | [iOS詞彙](../cases/ios-layout-vocabulary-behavior-examples/case.md) |

## 反例與邊界

- **幾乎全是概念示範。** 21 張卡片裡 Transitions.dev 與 Ramka 是 `kind: product`，而且兩者的鍵盤操作、reduced-motion 和實際時長都還沒實測（記在 `missing`）。其餘都是 `concept`，沒有任何一張附可用性或效能數據；「比較順」「體驗更好」都是作者的主觀說法。
- **互動本身也沒驗證。** Emil、Batuhan、kubai-025、kubai-slowed 和 gesture-sheet 的 `missing` 都寫明：沒操作過元件，也沒量過時長、曲線或速度門檻。kubai-slowed 的影片是慢放的，而且各段倍率不一致，不能從影片秒數推算實際時長。
- **原點規則的適用範圍。** 全頁切換和置中對話框沒有局部的觸發來源，Emil 的卡片並沒有證明這些情境也該從某個角展開。選單往上開、靠右對齊或撞到邊界翻向時，原點要重算，這是移植建議，原影片沒有示範。
- **不要硬接。** 把語義無關的元素硬做成形變，或讓所有內容同時移動，都是反例（kubai-015）。大面積面板不適合套彈簧（kubai-011）。高頻操作、批次刪除不適合長動畫或材質化離場（kubai-014、kubai-slowed、transitions-dev）。
- **動畫不能冒充狀態。** 形變結束不代表資料已經存好或刪掉。文案和圖示要由真實的狀態機驅動，也要補上取消、失敗和撤銷（kubai-slowed、kubai-014）。
- **減少動態效果和替代操作。** 幾乎每張卡都要求提供 reduced-motion 版本，但只有 kubai-016 寫出具體的退化方式。拖曳和懸停不能是唯一入口，要有按鈕、鍵盤或點擊的替代方案（gesture-sheet、kubai-025、liquid-gooey）。被遮住的側欄要處理 Tab 順序、指標命中和輔助技術能否看到（batuhan）。

- **先處理碰撞，再談展開方向**：[kubai-026](../cases/kubai-999-026-overlay-collision-avoidance/case.md) 示範靠邊翻向、限高內捲與避開固定播放器。11月30日已補核作者官網，明確要求翻向後同步調整縮放原點；此為文字規格，未驗證實際定位、鍵盤或焦點行為。

- **不同示範的回彈規則不能硬合成單一數值**：[027](../cases/kubai-999-027-refined-entrances/case.md) 的較大搜尋面板仍展示少量overshoot與硬彈簧，和011對大面積表面的保守建議需依元件情境分辨；不將「越大越克制」解讀成影片所有大元件完全無回彈。片中含慢放與重播，圖中數值是作者展示，不是量測結果。

- **脈絡連續不一定需要形變。** [Ramka](../cases/ramka-lightbox-image-context/case.md)以大圖與縮圖的目前外框維持位置脈絡；保留影格沒有證明共享元素動畫，勿從狀態相連推定轉場或手勢已實測。

- **固定位置不代表換圖更容易理解。** [作品導覽分片換圖](../cases/kubai-real-world-metaphor-project-index/case.md)維持列表與預覽框的位置，但過渡中混合多張圖片；適合作品瀏覽的局部動效參考，不能據此推定精準比較或快速切換任務更有效。原介面作者與上線狀態未確認。

## 借鑑要點

- **適合**：有明確觸發按鈕的選單和浮層、列表到詳情、原地提交、可撤銷操作、卡片或通知的移除、可收合側欄、可拖曳的面板。
- **不適合**：沒有局部來源的全頁切換、高頻或批次操作、必須精確即時操作的控制項，以及為了好看硬接兩個不相關的元素。
- **移植時注意**：
  - 先寫下每個狀態變化的「觸發 → 起點 → 終點 → 返回路徑」，再挑一個主要的連續錨點。
  - 浮層的縮放原點要跟著實際開啟方向和碰撞後的翻向重算。
  - 刪除時分開定義三個時機：資料刪除、視覺離場、補位，並決定焦點接下來落在哪裡。
  - 曲線依意圖分類（入場、退場、場內移動、歸位）。比較曲線時先固定距離和時長；連續點擊、途中反向、快速開關都要實測。
  - 有具體數值的只有 kubai-016 的概念預設，而且只是該卡的示範值：Toast 入場 `500ms`、退場 `220ms`；外框寬度以 `380ms` `cubic-bezier(0.32, 0.72, 0, 1)` 過渡；通知移除時向右滑出 `48px`；reduced-motion 下移除位移、縮放和模糊，只保留約 `150ms` 淡入淡出。kubai-025 的懸停延時示範值：首次顯示 `300–500ms`，移出緩衝 `150–300ms`。kubai-011 的 overshoot 約越過終點 10%。kubai-006 的翻頁公式是 `angle(n) = 42° × 0.7ⁿ`、`delay(n) = 28ms × n`。這些都不是通用標準。

共享元素的並排對照補充：[awe 卡片詳情](../cases/awe-card-detail-shared-element-comparison/case.md)以相同列表比較瞬間換頁與山景連續展開；中間取樣支持物件對應，未量測作者所述 400ms，返回動畫也未逐幀核對。此為 concept，不代表元件或鍵盤行為通過驗證。

## 支持卡片

- [emil-dropdown-trigger-transform-origin](../cases/emil-dropdown-trigger-transform-origin/case.md)：用 `transform-origin` 對照示範從觸發處縮放；concept，沒有程式碼也沒有驗證互動。
- [kubai-999-015-continuity](../cases/kubai-999-015-continuity/case.md)：用共享元素接起列表、詳情、播放器、圖表和選單；concept。
- [transitions-dev-state-preserving-components](../cases/transitions-dev-state-preserving-components/case.md)：選單 morph 和手風琴保持入口與結果的空間關係；product，執行期行為未測。
- [kubai-999-014-card-deletion](../cases/kubai-999-014-card-deletion/case.md)：離場效果、對周圍的影響和補位設計成同一段過程；concept。
- [kubai-999-016-toast-vs-notification](../cases/kubai-999-016-toast-vs-notification/case.md)：原地變形、通知移除後補位，並給出時長、曲線和 reduced-motion 的預設值；concept。
- [kubai-999-006-book-card](../cases/kubai-999-006-book-card/case.md)：翻開時鄰近卡片和占位不動，離開時倒序合上；concept，官網與X原帖全文均已補核，互動仍未實測。
- [kubai-slowed-ui-microfeedback](../cases/kubai-slowed-ui-microfeedback/case.md)：形變附著在原控件上，狀態依序在原地替換；concept，作者出處和行為未驗證。
- [liquid-gooey-detached-control-motion](../cases/liquid-gooey-detached-control-motion/case.md)：用黏合到分離的過程交代動作從原按鈕延伸出來；concept。
- [batuhan-sidenav-page-overlay](../cases/batuhan-sidenav-page-overlay/case.md)：側欄收合時下層不動、上層滑過，用來表達層級；concept，互動未驗證。
- [kubai-999-011-animation-easing](../cases/kubai-999-011-animation-easing/case.md)：依入場、退場、移動、歸位選擇曲線；concept。
- [kubai-999-025-hover-timing](../cases/kubai-999-025-hover-timing/case.md)：依意圖調整懸停等待、接續切換和移出緩衝；concept，延時沒有實測。
- [gesture-sheet-momentum-rubberband](../cases/gesture-sheet-momentum-rubberband/case.md)：拖曳、邊界阻力和慣性放在同一次手勢裡；concept，參數缺漏。
- [motion-vocabulary-actionable-brief](../cases/motion-vocabulary-actionable-brief/case.md)：用空間一致性、layout animation 等詞彙寫可實作的需求；concept。

- [kubai-999-026-overlay-collision-avoidance](../cases/kubai-999-026-overlay-collision-avoidance/case.md)：補充浮層靠邊翻向、限高及固定列避讓的邊界；concept，未實測互動與定位

- [kubai-scheduled-payment-accordion-continuity](../cases/kubai-scheduled-payment-accordion-continuity/case.md)：排程開關帶出日期與頻率，容器增高時底部動作跟隨；concept，原設計者未確認、未量測或提交驗證

- [kubai-999-027-refined-entrances](../cases/kubai-999-027-refined-entrances/case.md)：入場位移、沿軸壓縮、透明度與內容延遲協作；concept，影片含慢放，未驗證實際互動或參數

- [oil-motion-feedback-continuous-cart](../cases/oil-motion-feedback-continuous-cart/case.md)：原按鈕確認與側邊購物袋保留商品脈絡；concept，未驗證提交或時序
- [ios-layout-vocabulary-behavior-examples](../cases/ios-layout-vocabulary-behavior-examples/case.md)：名稱配快捷選單、卡片堆疊與照片展開狀態；concept，非Apple規範或原生實作驗收

- [matteo-fluid-expandable-message-bubbles](../cases/matteo-fluid-expandable-message-bubbles/case.md)：短訊息拆分與融合共用材質和連接輪廓；concept，未確認觸發手勢或訊息規則

- [ramka-lightbox-image-context](../cases/ramka-lightbox-image-context/case.md)：大圖與縮圖目前狀態同步，作為脈絡連續的邊界補充；product，未驗證鍵盤、焦點、虛擬列表效能或轉場。

- [kubai-real-world-metaphor-project-index](../cases/kubai-real-world-metaphor-project-index/case.md)：固定列表與預覽框，局部水平分片換圖；concept，原設計者、事件綁定與執行行為未確認。

- [ayoub-four-swiftui-motion-demos](../cases/ayoub-four-swiftui-motion-demos/case.md)：物件姿態、視角與揭曉保持狀態關聯；concept，四段分區影格，不證明手勢因果、實機與領取成功。

- [ian-gift-card-wish-redeem](../cases/ian-gift-card-wish-redeem/case.md)：同一追光沿聚焦、錯誤、長按與完成切換；concept，原型不證明真實兌換或正確恢復。
- [andreas-tooltip-group-instant-switch](../cases/andreas-tooltip-group-instant-switch/case.md)：群組內的提示即時替換，補意圖延時的邊界；concept，未量測／驗證輸入與離組重置。

- [awe-card-detail-shared-element-comparison](../cases/awe-card-detail-shared-element-comparison/case.md)：同內容左右對照列表到詳情，保留山景物件對應；concept，未實測曲線、快速中斷或焦點。

- [kubai-999-035-number-transitions](../cases/kubai-999-035-number-transitions/case.md)：數量與總額同向滑動，位數變化時緩動容器寬度；concept，未操作示範。
