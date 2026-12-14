---
title: 減少 AI Slop 感：先收斂系統與結構，再做視覺減法
tags: [visual, content-editing, data-display]
cards: 34
date: 2026-12-14
---

## 問題

AI 或 Vibe Coding 生成的介面常見的情況是：同一屬性隨手取值（圓角、間距、顏色各不相同），用錯元件，每個區塊都附說明，還疊上漸層、發光、徽章與標籤。只說「去掉 AI 味」或「再精緻一點」沒辦法執行，也容易把個人風格偏好當成禁令。各卡片的共同主張是把這種不滿拆成有順序、可逐項檢查的修改。

## 共通做法

[粗原型工作法](../cases/ian-rough-prototype-before-production/case.md)將「定標準、拿真內容試、留流程結論」放在正式程式與樣式之前；這是作者公開方法，不是完整課文或效果實驗。用於先判斷方向，不能把原型當成正式驗收。

[Google AI 視覺語言](../cases/google-ai-energy-visual-language/case.md)提供產品家族的變體：個別工具採主色及輪廓，再把手選的色相配對落成token；AI提示依任務強弱出現。官方文章支持設計規格，未逐項驗證跨版本呈現。

下列順序是收錄者把各卡片串起來的審稿流程（推論）。各步驟的內容都來自卡片，排列順序則是本文的歸納；[ui-visual-refinement-sequence](../cases/ui-visual-refinement-sequence/case.md)明確給出「結構 → 視覺 → 狀態」；[Niall官網工作法](../cases/niall-reference-skeleton-visual-copy/case.md)則是「定基調 → 拼骨架 → 補視覺 → 改文案」，不將兩者視為同一套固定順序。

1. **先定頁面定位與內容主次**：先確認頁面給誰用、做什麼，再查內容順序、首屏與模組主次（[ui-visual-refinement-sequence](../cases/ui-visual-refinement-sequence/case.md) 第一輪；[kubai-anti-slop-product-directives](../cases/kubai-anti-slop-product-directives/case.md) 第 5 條「先確定頁面定位」；[kubai-design-principles-ai](../cases/kubai-design-principles-ai/case.md) 的「先釐清使用者與用途」）。
2. **把散落的值收斂成 token**：深淺模式的灰階色、功能色與主題色用變數管理；圓角、描邊、投影與間距也收進全域變數（kubai-anti-slop-product-directives 第 1、3、4 條；[kubai-layered-design-system](../cases/kubai-layered-design-system/case.md) 的色彩層與樣式層）。品牌差異集中放在主題變數，元件只負責組合與行為（[astryx-theme-component-contract](../cases/astryx-theme-component-contract/case.md)，`product` 卡，元件可及性未驗證）。配色可從一個主色加多階中性色開始，依用途命名，再用灰階與對比檢查（[isaac-color-for-designers](../cases/isaac-color-for-designers/case.md)，`concept` 卡，含收錄者對色階做法的修正）。
3. **修正元件語義**：參考成熟元件庫，寫出元件語義與 Do／Don't 範例，依語義選元件，再改掉用錯的地方（kubai-anti-slop-product-directives 第 2 條）。kubai-layered-design-system 把這一步放在「語義決策」層，用決策樹記錄「何時用什麼」，並往上連到範式（例如登入窗、多條件表格）。
4. **統一對齊，再建立字級層次**：同一資訊層級採同一種對齊；字級只用少數幾級，卡片標題要比區塊標題低（[kubai-alignment-type-hierarchy](../cases/kubai-alignment-type-hierarchy/case.md)；[kev-type-spacing-design-baselines](../cases/kev-type-spacing-design-baselines/case.md)）。嵌套元素的間距依語義層級分配（kubai-anti-slop-product-directives 第 4 條）。
5. **先刪文案，看結構是否站得住**：刪去標語、提示文字與次要標籤；頁面因此看不懂的話，改的是布局，不是把字補回去（[layout-before-helper-copy](../cases/layout-before-helper-copy/case.md)）。只顯示完成任務所需的內容（[agent-ui-copy-essential-information](../cases/agent-ui-copy-essential-information/case.md)）。標題與關鍵的鍵值對保留，說明文字改寫成書面語，並依使用頻率收進 tooltip 或 alert（kubai-anti-slop-product-directives 第 5 條）。
6. **最後做裝飾減法，並逐項記錄**：大面積強調色、發光與粗圖表收斂後，顏色只留給資料和狀態，資訊位置不動（[ember-dashboard-visual-subtraction](../cases/ember-dashboard-visual-subtraction/case.md)）。裝飾標籤、重複按鈕與配圖逐一檢查（kev-type-spacing-design-baselines）。可以把設計警訊清單反過來當審查問題，記下每個元素幫助什麼、刪掉後會失去什麼（[kubai-anti-slop-review](../cases/kubai-anti-slop-review/case.md)）。發布前清掉虛構數據、評價和標誌牆（kubai-design-principles-ai）。
7. **在複合畫面檢查主題傳播**：單一按鈕換色成功不代表整體套用了；要到登入、成員、指標等組合面板裡找出沒跟著切換的圖表與狀態（[component-theme-propagation-review](../cases/component-theme-propagation-review/case.md)）。
8. **收尾才做幾何細修與互動狀態**：嵌套圓角依「內圓角 = 外圓角 − 間距」計算，連續圓角作為漸進增強（[kubai-999-004-nested-continuous-corners](../cases/kubai-999-004-nested-continuous-corners/case.md)）。圖文按鈕可以先模糊內容再比較視覺重量，做光學對齊（[kubai-optical-alignment-blur](../cases/kubai-optical-alignment-blur/case.md)）。最後補齊 hover、loading、空白、錯誤與手機適配（ui-visual-refinement-sequence 第三輪）。

執行方式也有共識：每輪先列出問題並排序，一次只改影響最大的一項，並記錄數值（ui-visual-refinement-sequence）；內容與視窗固定，只改一個屬性再比較（kev-type-spacing-design-baselines、kubai-999-004 的同位切換補充）。

[互動表格示範](../cases/ian-interactive-table-demo/case.md)把同一訂單資料的常駐篩選與單入口配置切換，並在相關控件旁放短註解。這支持以具體狀態比較規範；教學控制不應直接成為正式產品工具列，資料篩選與後端操作未驗證。

[航班伴侶](../cases/ian-flight-companion-visual-iteration/case.md)先固定模擬資料比較三版構圖，再以局部紅框指定修正，最後把選定風格延伸到航路與客艙；這是概念稿與作者文章，不代表動效或航務資料已驗證。

[字距對照](../cases/ian-letter-spacing-comparison/case.md)固定同一卡片、內容和正文，比較大標題收緊與小型大寫標籤放鬆。這是 concept 教學片，數值及紅色標註不是已核對的 CSS；移植時先固定字體再試值，不能把負字距套用到所有文字。

[extract-taste 示範](../cases/extract-taste-evidence-specimen-canvas/case.md)將來源接觸表、色板、字級、辨識細節與轉用樣例並列，補充把視覺規則變成可檢查對照的方式；concept 片段，不證明擷取或生成精度，也不作他人品牌的再使用授權。

[007的行長對照](../cases/kubai-999-007-typography/case.md)用同一句標題比較末行孤字與重新分行，正文保持原樣；concept示範不證明實際CSS或閱讀效果。[Viewport audit方法](../cases/viewport-audit-breakpoint-evidence/case.md)則把路由、狀態、寬度及before／after證據連起來；只讀官方規格，未執行審查。兩者補充固定參照與驗收範圍，不能把演示或工具規格當作已通過測試。

[Niall官網工作法](../cases/niall-reference-skeleton-visual-copy/case.md)補充先選參考基調、引入Block時沿用專案變數，再分開處理視覺與文案；作者也提醒生成稿可能捏造付費資訊。全文已恢復，但僅實看1/24個文章媒體，不能據此宣稱示例網站或動效已驗證（concept）。

[Ian智慧家居首稿](../cases/ian-smart-home-first-draft-method/case.md)固定同一組虛構客廳資料比較三種構圖，先移除重複模板與搶主角的旋鈕外殼，再用紅框指定局部材質修正；一版先成品質參照，才拉齊其餘方案。這支持結構先於局部質感，不把作者敘述的自查、拖動折射當成實測（concept，5/10文內圖已看）。

[Designme](../cases/designme-shared-specimen-three-styles/case.md)以同一Decision prompt比較三種風格，支持固定內容後再比較視覺的官方方法說明（product；未取得本地畫面或操作）。[dinggao手機方法](../cases/dinggao-mobile-single-hero-state-method/case.md)則把單一主角與核心操作區分開，另寫跨屏狀態規格（concept；全文與一張靜態圖，四段影片未核對）。兩者都不支持把簡化或單一主角當成通用規則。

## 變體

| 情境 | 做法 | 例子卡片 |
| --- | --- | --- |
| 給 Coding Agent 的常駐指令 | 五條指令寫進 `AGENTS.md`：token、元件語義、圓角、間距、文案減法 | [kubai-anti-slop-product-directives](../cases/kubai-anti-slop-product-directives/case.md) |
| 多流程產品，元件變體失控 | 依色彩 → 樣式 → 元件 → 範式 → 語義決策五層維護，各層之間保留映射 | [kubai-layered-design-system](../cases/kubai-layered-design-system/case.md) |
| 多頁、多品牌共用元件 | 主題寫成 CSS custom property 覆寫，元件透過 className 接入 | [astryx-theme-component-contract](../cases/astryx-theme-component-contract/case.md) |
| 生成頁的局部修整 | 分三輪：結構、視覺、狀態，每次只改一項 | [ui-visual-refinement-sequence](../cases/ui-visual-refinement-sequence/case.md) |
| 行銷首屏、卡片集合 | 先調字級與字重，再刪標籤，最後換配圖 | [kev-type-spacing-design-baselines](../cases/kev-type-spacing-design-baselines/case.md) |
| 強調色過量的後台儀表板 | 資訊位置不動，降低彩度，顏色集中到資料與狀態 | [ember-dashboard-visual-subtraction](../cases/ember-dashboard-visual-subtraction/case.md) |
| 提示文字堆疊的入口頁 | 先刪提示，看不懂就改布局 | [layout-before-helper-copy](../cases/layout-before-helper-copy/case.md)、[agent-ui-copy-essential-information](../cases/agent-ui-copy-essential-information/case.md) |
| AI 生成圖標 | 收斂光暈與體積感，陰影用鄰近色相，輸出可調圖層 | [kubai-ai-icon-refinement](../cases/kubai-ai-icon-refinement/case.md) |
| 從零建立或重整配色 | 低彩度中性底、單一主色、十級色階、用途命名，最後檢查灰階與對比 | [isaac-color-for-designers](../cases/isaac-color-for-designers/case.md) |
| 換膚回歸檢查 | 到複合面板檢查圖表與狀態是否跟著切換 | [component-theme-propagation-review](../cases/component-theme-propagation-review/case.md) |
| 固定內容的元件教學對照 | 卡片按鈕底對齊、狀態標記與閱讀／編輯狀態分別比較；先看被選中的是哪一態 | [Ian 詞彙對照](../cases/ian-design-terminology-comparison/case.md) |

## 反例與邊界

- **不同材質可以共享輪廓，不必每版重做識別。** [Cromma Code 圖標](../cases/cromma-code-icon-identity-variants/case.md)的12種材質及單色圖保留連接母題；屬設計者作品的concept研究，未驗證各平台搭載、活動取得或辨識成效。

- **材質與單色識別各有用途。** [Soundscapes 圖標研究](../cases/soundscapes-layered-icon-symbol/case.md)以兩張圖對照斜向層疊母題的材質版與單色輪廓；不應將去裝飾簡化成所有位置都只用同一種形式。這是 concept 視覺研究，發布者的OS版本說法與實際搭載未驗證。

- **減法不能變成圖標必須扁平的規則。** [App 圖標審稿](../cases/kubai-app-icon-composition-review/case.md)把主體、細節量、偏角裁切、陰影色相與外觀模式分開比較；參考拼貼同時含角色、抽象與擬物形式。這是 concept 方法卡，作者建議與靜態例圖不證明辨識或點擊成效，也沒有逐張作者／版本資訊。

- **刪多少，各卡說法不一**：layout-before-helper-copy 主張先把提示全部刪掉；agent-ui-copy-essential-information 則把權限、付款、刪除與錯誤恢復說明排除在外；kubai-anti-slop-review 明確反對把清單當成禁用表，只刪「確認無助理解」的裝飾。kev-type-spacing-design-baselines 也提醒，刪標籤前要確認它不是必要的狀態資訊。
- **收進 tooltip 的代價**：kubai-anti-slop-product-directives 本身就指出，tooltip 會降低觸控與鍵盤使用者的可發現性，關鍵資訊不能只放在 hover 裡。
- **數值不一致**：間距起點，kubai-anti-slop-product-directives 用 4 的倍數，ui-visual-refinement-sequence 用 8 的倍數；字級 12／14／16px 與字重 400／500 都只是作者示例。kubai-anti-slop-product-directives 也提到，密集資料介面可能需要 2px 級的微調。
- **系統的完整度**：kubai-layered-design-system 的作者說完整系統不是必要前提；kubai-anti-slop-product-directives 認為一次性原型先建 token 未必划算。
- **減色不能減掉語義**：ember-dashboard-visual-subtraction 與 component-theme-propagation-review 都提醒，警示、成功與資料系列的顏色不應一律淡化或換成品牌色。isaac-color-for-designers 同樣把紅、綠留給錯誤與成功，並要求不只靠顏色傳達。
- **收斂配色有失去個性的風險**（推論）：isaac-color-for-designers 的規則若全數照做，容易趨同為灰白底加單一藍色按鈕；品牌個性需要另外定義。
- **不適合的情境**：品牌官網與敘事型頁面需要的文案量和表現力，與文案減法相反（kubai-anti-slop-product-directives）。不要拿這套流程硬套「高級風」（ui-visual-refinement-sequence）。
- **證據強度**：34 張卡中 Google AI 視覺語言、astryx-theme-component-contract、Ian 詞彙對照、Chrome 擴充管理列表與Designme為 `kind: product`；其中 Google 未逐一核對發布版本或狀態動效，其餘分別未驗證元件可及性、詞彙示範互動及實際列表操作；Designme只有官方文字、未取得畫面或操作；其餘都是 `kind: concept`，多數是純文字方法或改版演示，沒有成效數據。以下卡片的 `missing` 不為空：kubai-layered-design-system（無圖、無驗證）、layout-before-helper-copy、agent-ui-copy-essential-information（無圖、無成效）、kev-type-spacing-design-baselines（無實作檔、無驗證）、kubai-optical-alignment-blur 與 kubai-ai-icon-refinement（作者出處未確認）、kubai-999-004-nested-continuous-corners（瀏覽器相容性未查核）、isaac-color-for-designers（無深色模式配圖、無成效）。

- **比較頁不等於效果驗收**：[Ian 詞彙對照](../cases/ian-design-terminology-comparison/case.md) 的大彩色標籤、錯位按鈕可能是刻意保留的反例；不能因詞條建議減法就把示範目前狀態寫成改善結果。必要狀態仍需文字，密鑰遮罩也不代替存取控制；卡片為 product、公開部署不代表已操作儲存與複製。

- **字體樣張的比較條件**：[六字體樣張](../cases/athrix-six-font-shared-specimens/case.md)雖共用標題與正文，底色、字重與部分間距仍不同，不能把行數或重量差異全歸因於字體。原圖授權標籤未經核驗，不作採用許可。

- **先驗證評審問題，不湊固定缺陷數**：[Chrome 擴充管理列表](../cases/chrome-extension-dashboard-review-layers/case.md)的原帖只有找問題的提問，沒有作者答案。單張大視窗、少量資料與本地隱私遮罩都不足以判定有缺陷；先檢查任務、入口與狀態，再用操作及不同資料量驗證。這是邊界補充，不是改善成效證據。

## 借鑑要點

- **適合**：審查或修改 AI 生成的產品介面，例如後台、設定頁、表單與儀表板；也適合把規則寫成 Agent 讀得到的專案指令。
- **不適合**：品牌敘事頁、需要法定揭露或風險說明的流程，以及一次性原型。另外，不能拿它取代使用者研究、可及性測試或效能量測（kubai-design-principles-ai）。
- **移植時注意**（Agent 操作建議，推論）：
  - 先盤點現有值。把畫面上出現的顏色、圓角與間距列出來，合併成 token 後再改畫面，不要從零憑空訂一套。
  - 元件的 Do／Don't 要寫進 repo 文件。沒有寫進去，Agent 仍會照訓練資料的平均習慣選元件（kubai-anti-slop-product-directives）。
  - 每刪一段文案或一個裝飾，就寫一行說明它原本承擔什麼用途（標籤、狀態、後果或輔助）。風險與後果的說明留在操作附近。
  - 前後比較時固定內容與視窗，一次只改一個屬性。完成後再用長翻譯、文字放大、深色模式對比、焦點與鍵盤操作檢查一遍。
  - 連續圓角保留 `border-radius` 作為回退；相容性要查官方文件，不要沿用卡片中作者當時的說法。

## 支持卡片

- [kubai-anti-slop-product-directives](../cases/kubai-anti-slop-product-directives/case.md)：五條反 Slop 指令（token、元件語義、圓角、間距、文案減法），是本模式的骨架。`concept`
- [kubai-layered-design-system](../cases/kubai-layered-design-system/case.md)：色彩 → 樣式 → 元件 → 範式 → 語義決策的五層維護。`concept`，missing 不為空
- [astryx-theme-component-contract](../cases/astryx-theme-component-contract/case.md)：主題變數與元件組合分離的實際系統。`product`
- [kubai-alignment-type-hierarchy](../cases/kubai-alignment-type-hierarchy/case.md)：先統一對齊，再建立有限字級。`concept`
- [kev-type-spacing-design-baselines](../cases/kev-type-spacing-design-baselines/case.md)：字級、留白、刪裝飾、換照片的分步改版。`concept`，missing 不為空
- [ui-visual-refinement-sequence](../cases/ui-visual-refinement-sequence/case.md)：結構 → 視覺 → 狀態三輪，每次只改一項。`concept`
- [layout-before-helper-copy](../cases/layout-before-helper-copy/case.md)：刪提示後看不懂就改布局。`concept`，missing 不為空
- [agent-ui-copy-essential-information](../cases/agent-ui-copy-essential-information/case.md)：文案限於完成任務所需，並保留風險說明。`concept`，missing 不為空
- [kubai-anti-slop-review](../cases/kubai-anti-slop-review/case.md)：把警訊清單反過來當審查問題，而不是禁用表。`concept`
- [kubai-design-principles-ai](../cases/kubai-design-principles-ai/case.md)：釐清用途、控制裝飾密度、清掉虛構數據。`concept`
- [ember-dashboard-visual-subtraction](../cases/ember-dashboard-visual-subtraction/case.md)：資訊位置不動，收斂競爭色。`concept`
- [kubai-ai-icon-refinement](../cases/kubai-ai-icon-refinement/case.md)：圖標的光影減法與分層輸出。`concept`，missing 不為空
- [component-theme-propagation-review](../cases/component-theme-propagation-review/case.md)：在複合面板檢查主題傳播，並區分品牌色與語義色。`concept`
- [kubai-999-004-nested-continuous-corners](../cases/kubai-999-004-nested-continuous-corners/case.md)：等距內縮圓角與連續曲率。`concept`，missing 不為空
- [kubai-optical-alignment-blur](../cases/kubai-optical-alignment-blur/case.md)：模糊內容後比較視覺重量，做光學對齊。`concept`，missing 不為空

- [ian-design-terminology-comparison](../cases/ian-design-terminology-comparison/case.md)：同一內容以兩態比較卡片按鈕對齊、狀態標記與閱讀／編輯呈現；product，未逐項清點或驗證互動

- [athrix-six-font-shared-specimens](../cases/athrix-six-font-shared-specimens/case.md)：以共同標題、正文、字母數字符號及尺寸梯度比較英文字體；concept，背景與字重不同，授權、字體檔及中文混排未核對

- [chrome-extension-dashboard-review-layers](../cases/chrome-extension-dashboard-review-layers/case.md)：以導覽、頁面動作及資料列分層提出評審問題，避免從單張圖湊缺陷；product，未操作或驗證響應式

- [ian-interactive-table-demo](../cases/ian-interactive-table-demo/case.md)：固定訂單資料比較篩選與操作配置，就地註解解釋當前規範；concept，未取得可執行Demo或規範原始出處。

- [ian-flight-companion-visual-iteration](../cases/ian-flight-companion-visual-iteration/case.md)：固定資料比較構圖、局部紅框修正並擴展場景；concept，兩張文內圖403、動效未驗證。

- [kubai-app-icon-composition-review](../cases/kubai-app-icon-composition-review/case.md)：把品牌、構圖與外觀模式分開審查；concept 方法卡，避免將裝飾減法泛化成所有圖標都應扁平，作者／版本與實測邊界見卡片。

- [ian-letter-spacing-comparison](../cases/ian-letter-spacing-comparison/case.md)：固定卡片比較標題與小型大寫標籤字距；concept，無可操作示範與CSS，紅標位置存在歧義，未測閱讀成效。

- [extract-taste-evidence-specimen-canvas](../cases/extract-taste-evidence-specimen-canvas/case.md)：來源、風格規格與新場景對照；concept，未執行skill或驗證還原精度。

- [soundscapes-layered-icon-symbol](../cases/soundscapes-layered-icon-symbol/case.md)：彩色材質與單色輪廓共用母題；concept 圖像研究，未確認設計者、系統搭載或小尺寸表現。

- [google-ai-energy-visual-language](../cases/google-ai-energy-visual-language/case.md)：主色、輪廓、手選配色token及按任務呈現AI提示；product，官方說明與靜態圖，未逐項驗證發布與動效。
- [ian-rough-prototype-before-production](../cases/ian-rough-prototype-before-production/case.md)：用粗原型先排除方向，再帶流程結論進正式程式；concept 方法，完整課文與實測仍缺。

- [cromma-code-icon-identity-variants](../cases/cromma-code-icon-identity-variants/case.md)：固定連接母題比較材質與單色輪廓；concept研究，平台搭載與活動流程未確認。

- [kubai-999-007-typography](../cases/kubai-999-007-typography/case.md)：相同標題的行長比較，正文策略另看；concept，未測程式與相容性。
- [viewport-audit-breakpoint-evidence](../cases/viewport-audit-breakpoint-evidence/case.md)：實際斷點、隱藏狀態及前後證據的審查方法；concept文件研究，未執行工具或取得實際審查圖。
- [isaac-color-for-designers](../cases/isaac-color-for-designers/case.md)：介面配色基礎，含彩度收斂、色階、用途命名、狀態、對比與細節；`concept`，missing 不為空。

- [niall-reference-skeleton-visual-copy](../cases/niall-reference-skeleton-visual-copy/case.md)：基調、骨架、視覺、文案分輪處理；concept，作者全文已核對、僅一張文章圖片，未實測。

- [ian-smart-home-first-draft-method](../cases/ian-smart-home-first-draft-method/case.md)：固定資料比較構圖、去框與主角取捨、紅框局部修正；concept，全文及五圖已核對，未操作原型。

- [designme-shared-specimen-three-styles](../cases/designme-shared-specimen-three-styles/case.md)：相同決策任務比較三種風格；product，官方文字，無本地畫面與互動驗證。
- [dinggao-mobile-single-hero-state-method](../cases/dinggao-mobile-single-hero-state-method/case.md)：單一主角／核心操作區與跨屏狀態規格分開；concept，影片及方法重現未驗證。
