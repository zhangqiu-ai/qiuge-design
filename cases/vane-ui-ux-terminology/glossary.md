# UI／UX 術語對照表

術語與分類取自 [@VaneAILab 的清單](https://x.com/VaneAILab/status/2130259942645100819)；英文名、需求句與卡片連結由收錄者補寫。使用方式與修正見[卡片](case.md)。

- 用 `rg '關鍵字' cases/vane-ui-ux-terminology/glossary.md` 查單一術語，不必整份載入。
- 標 ◇ 的是判斷依據，拿來審查，不要直接當實作指令。
- 沒標出處的數值只是起點，要在目標產品驗證。

## 1. 操作手感與交互精度

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 觸摸容差 touch slop | 位移未超過門檻算點擊，超過才開始拖曳。 |
| 滯回機制 hysteresis | 進入與離開狀態用兩個不同門檻，在邊界附近不來回跳。 |
| 輸入緩衝 input buffering | 動畫進行中的按鍵先排隊，結束後接著執行，不丟失。 |
| 手勢消歧 gesture disambiguation | 寫明單擊、長按、滑動各自的判定條件與優先順序。 |
| 指標捕獲 pointer capture | 拖曳開始後，游標離開元素仍持續跟手，直到放開。 |
| 指標取消 pointer cancellation | 放開時才觸發；按下後移出元素再放開，不執行。 |
| 觸覺回饋 haptics | 只在跨檔位、確認、失敗時輕震；不支援時靠視覺回饋。 |
| 慣性滾動 momentum scrolling | 放手後依離手速度逐漸減速，可隨時按住停下。 |
| 滾動吸附 scroll snap | 捲動停止時對齊最近項目，不攔截使用者繼續捲動。 |
| 橡皮筋效應 rubber banding | 拉過邊界時阻力漸增，放手彈回。[手勢面板](../gesture-sheet-momentum-rubberband/case.md) |
| 懸停意圖 hover intent | 停留一小段時間才顯示提示，移出留緩衝。[懸停延時](../kubai-999-025-hover-timing/case.md) |
| 安全三角 safe triangle | 斜向移往子選單時，沿途不切換其他項目。[級聯選單](../kubai-999-002-menu-safe-triangle/case.md) |
| 熱區擴展 hit area | 圖示大小不變，可點區域向外擴，且不與鄰近熱區重疊。 |
| 磁吸檔位 magnetic detents | 接近關鍵值時輕吸附，仍可停在其他值。[側欄寬度](../lencx-sidebar-learned-width-snap/case.md) |
| 軸向鎖定 axis lock | 判定主方向後只沿該軸移動，直到放開。 |
| 滾動穿透遏制 scroll containment | 彈窗捲到底時，背景頁不跟著捲（`overscroll-behavior: contain`）。 |

## 2. 響應速度與動效

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| ◇ 感知延遲 perceived latency | 使用者操作後是否立刻看到回應？等待時知道在做什麼嗎？[等待狀態](../kubai-999-017-waiting-states/case.md) |
| 幀間隔穩定性 frame pacing | 動畫只改 `transform`／`opacity`，在低階裝置檢查是否掉幀。 |
| 彈簧動畫 spring | 放手歸位用彈簧，一般入場不晃。[緩動選型](../kubai-999-011-animation-easing/case.md) |
| 可中斷動畫 interruptible | 播放中再次操作，從目前位置轉向，不等播完。 |
| 速度連續性 velocity continuity | 動畫起始速度等於手指離開時的速度。 |
| 對象恆常性 object constancy | 排序、篩選時同一項目移動過去，不要消失再出現。[拖曳排序](../kubai-999-005-drag-sort/case.md) |
| 空間連續性 spatial continuity | 從哪裡展開就往哪裡收回；前進、返回方向相反。[動效模式](../../patterns/motion-spatial-continuity.md) |
| 樂觀更新 optimistic update | 先顯示結果，失敗時還原並在原處給重試；不可逆操作不用。 |
| 漸進式渲染 progressive rendering | 先出主要內容，次要區塊後補，補入時不推擠版面。 |
| ◇ 多爾蒂閾值 Doherty threshold | 常用操作能否在約 400ms 內給出回應？ |
| FLIP 動畫 FLIP | 版面改變時量測前後位置，用 `transform` 過渡。 |
| 共享元素轉場 shared element | 列表縮圖直接變形成詳情頁主圖，返回時縮回原位。[連續性](../kubai-999-015-continuity/case.md) |
| 投機性預載 speculative prefetch | 懸停或按下時預取目標資料；省流量模式停用，不預取有副作用的請求。 |
| 防閃爍載入延遲 | 很快完成就不顯示載入圈；一旦顯示，保留短暫最短時間。 |

## 3. 狀態管理與體驗連續性

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 滾動錨定 scroll anchoring | 上方插入內容時，正在讀的段落位置不動。 |
| 滾動位置恢復 scroll restoration | 從詳情返回列表，回到原捲動位置。 |
| 狀態持久化 persistence | 重新整理後保留檢視方式、篩選與草稿。 |
| 狀態恢復 state restoration | 重開應用回到上次的頁面、選取與未完成內容。 |
| 焦點管理 focus management | 每次開關浮層、刪除項目後，指定焦點移到哪裡。 |
| ◇ 任務恢復延遲 resumption lag | 中斷後回來，看得出做到哪、下一步是什麼嗎？ |
| 焦點陷阱 focus trap | 對話框內 Tab 循環，且 Esc 或關閉鈕可離開。 |
| 焦點歸還 focus return | 關閉浮層後，焦點回到開啟它的按鈕。 |
| 漫遊索引 roving tabindex | 整組元件只占一個 Tab 停靠點，組內用方向鍵移動。[行為組合](../vercel-ui-sdk-composable-interaction-behaviors/case.md) |
| URL 狀態真源 URL as state | 篩選、排序、分頁寫進網址，可分享、可上一頁；不放個資。 |

## 4. 軟體架構與可靠性

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 優雅降級 graceful degradation | 不支援特效或效能不足時，退回可用的基礎版。 |
| 漸進增強 progressive enhancement | 先做無特效也能完成任務的版本，再疊加效果。 |
| 本地優先 local-first | 讀寫先落本機，背景同步，並顯示同步狀態。 |
| 離線優先 offline-first | 斷網照常編輯，連線後同步並提示衝突。 |
| 冪等性 idempotency | 重複送出只生效一次；介面防連點，後端也去重。 |
| 競態條件 race condition | 切換搜尋詞時取消或忽略舊請求，舊結果不覆蓋新結果。 |
| 最終一致性 eventual consistency | 同步完成前標明資料可能不是最新。 |
| 有限狀態機 finite state machine | 列出所有狀態與轉換，不允許「載入中又顯示錯誤」之類組合。 |
| CRDT 協同 | 多人同時編輯可自動合併，並顯示他人位置。 |
| 單一資料源 single source of truth | 同一資料只存一處，其他畫面由它推導。 |
| 過期重驗證 stale-while-revalidate | 先顯示快取，背景更新；更新時不打斷閱讀。 |
| 虛擬化渲染 virtualization | 長列表只渲染可見項；另驗頁內搜尋、鍵盤與讀屏。 |

## 5. 人機交互與認知

| 術語 | 可交給 Agent 的要求或審查問題 |
| --- | --- |
| 直接操縱 direct manipulation | 在物件上直接拖曳、縮放並即時看到結果，另備鍵盤替代。 |
| ◇ 自然映射 natural mapping | 控制項的位置與方向，和它影響的結果一致嗎？ |
| ◇ 可供性 affordance | 這個物件實際上允許哪些操作？ |
| ◇ 意符 signifier | 不試按，看得出哪裡能點、能拖、能捲嗎？[捲動提示](../kubai-scroll-gradient-affordance/case.md) |
| ◇ 執行鴻溝 gulf of execution | 想做某事時，找得到入口嗎？ |
| ◇ 評估鴻溝 gulf of evaluation | 做完後，看得出成功、失敗或進行中嗎？ |
| ◇ 模式錯誤 mode error | 目前處於哪種模式是否明顯？誤觸後果大嗎？ |
| ◇ 認知卸載 cognitive offloading | 有沒有要求使用者記住前一頁的資訊？ |
| ◇ 認知黏滯性 viscosity | 改一個決定，要連帶重做多少步？ |
| ◇ 過早承諾 premature commitment | 是否在資訊不足時就要求選定？能否稍後再改？ |
| ◇ 心智模型 mental model | 用語與流程符合使用者原本的理解嗎？ |
| ◇ 希克定律 Hick's law | 同一步的選項能否分組、預設或延後？ |
| ◇ 泰斯勒定律 Tesler's law | 這份複雜度能由系統承擔，而不是丟給使用者嗎？ |
| ◇ 雅各布定律 Jakob's law | 偏離常見慣例有足夠理由嗎？ |

## 6. 信息架構與導航

| 術語 | 可交給 Agent 的要求或審查問題 |
| --- | --- |
| ◇ 信息氣味 information scent | 連結文字能讓人預判點進去會看到什麼嗎？ |
| ◇ 信息覓食 information foraging | 快速掃讀標題，能判斷哪裡值得細看嗎？ |
| 漸進式披露 progressive disclosure | 預設只露常用項，進階項收在明確入口後。 |
| 分面導航 faceted navigation | 多個維度可組合篩選，顯示已選條件並能逐項清除。 |
| ◇ 語義距離 semantic distance | 介面用詞是使用者會說的話，還是內部術語？ |
| 命令面板 command palette | ⌘K 開啟搜尋，直達頁面與動作，全程可用鍵盤。[Raycast](../raycast-command-primary-secondary/case.md) |
| ◇ 尋路定位 wayfinding | 看得出在哪、從哪來、能去哪嗎？ |
| 零結果救援 zero-results recovery | 搜不到時保留關鍵字，提供修正、清除篩選或相近結果。[空狀態](../kubai-999-022-empty-states/case.md) |

## 7. 視覺感知與注意力

| 術語 | 審查問題 |
| --- | --- |
| ◇ 變化盲視 change blindness | 畫面切換時，重要變化有沒有過渡或標記？ |
| ◇ 無意視盲 inattentional blindness | 關鍵提示是否在使用者正在看的地方附近？ |
| ◇ 注意力捕獲 attentional capture | 閃動或彈出的東西，值得打斷目前任務嗎？ |
| ◇ 凸顯效應 pop-out | 最重要的項目是否只靠一個特徵就跳出來？ |
| ◇ 圖底關係 figure–ground | 前景浮層與背景分得清嗎？ |
| ◇ 視覺重量 visual weight | 瞇眼看，最重的是不是最重要的？ |
| ◇ 視覺節奏 visual rhythm | 間距是否依層級重複，而非每處不同？ |
| 感知均勻性 perceptual uniformity | 用 OKLCH 建色階，各級明暗差看起來平均。[配色基礎](../isaac-color-for-designers/case.md) |
| ◇ 格式塔原則 Gestalt | 相關的靠近、不相關的拉開了嗎？ |
| ◇ 孤立效應 von Restorff | 想讓人記住的項目，是否是唯一不同的？ |
| ◇ 旗幟盲區 banner blindness | 重要內容會不會長得像廣告而被略過？ |

## 8. 人體工學

| 術語 | 可交給 Agent 的要求或審查問題 |
| --- | --- |
| ◇ 菲茨定律 Fitts's law | 常用操作夠大、夠近嗎？破壞性操作有拉開嗎？ |
| ◇ 導引定律 steering law | 選單或滑軌是否逼人沿著窄通道移動？ |
| 無限邊緣 infinite edge | 全螢幕桌面應用可把常用目標貼齊螢幕邊；視窗化與觸控不適用。 |
| 拇指熱區 thumb zone | 手機主要操作放在下半部，並顧及左右手。 |
| 最小觸控目標 target size | iOS 至少 44pt、Android 48dp；WCAG AA 下限為 24 CSS px。 |
| ◇ 雙手非對稱分工 bimanual | 一手定位、一手精修的工具，有沒有支援修飾鍵或雙指？ |

## 9. 視覺工藝與字體排版

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 光學對齊 optical alignment | 依視覺重心微調，例如播放三角略向右移。[光學對齊](../kubai-optical-alignment-blur/case.md) |
| 光學居中 optical centering | 先幾何居中，再按肉眼微調並記下偏移值。 |
| 光學尺寸 optical size | 可變字型開啟 `font-optical-sizing: auto`，大小字用不同字形。 |
| 字形超調 overshoot | 自繪字形或圖示時，圓形略超出方形邊界，看起來才等高。 |
| 基線對齊 baseline | 同列不同字號用 `align-items: baseline`。 |
| 等寬數字 tabular figures | 計時、表格與金額用 `font-variant-numeric: tabular-nums`。[排版](../kubai-999-007-typography/case.md) |
| 字偶間距 kerning | 大標題保留字型內建 kerning，再視需要收緊字距。[字距對照](../ian-letter-spacing-comparison/case.md) |
| 標點懸掛 hanging punctuation | 段首引號可外懸；瀏覽器支援不一，要有回退。 |
| 同心圓角 concentric radius | 內圓角 = 外圓角 − 內距，接近零時重審結構。[嵌套圓角](../kubai-999-004-nested-continuous-corners/case.md) |
| 超橢圓圓角 squircle | 支援時用連續曲率，以 `border-radius` 回退。 |
| OKLCH 色空間 | 色階與主題色用 OKLCH 定義，對比另外計算。 |
| ◇ 同時對比 simultaneous contrast | 顏色是在實際背景上判斷的，還是看單獨色票？ |
| 孤字抑制 widow control | 標題 `text-wrap: balance`，正文 `text-wrap: pretty`。 |

## 10. 無障礙與包容性設計

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 動態字號 dynamic type | 跟隨系統字級，放大到 200% 不截斷、不重疊。 |
| ◇ 情境性能力受限 situational impairment | 單手、強光、靜音環境下，還能完成主要任務嗎？ |
| 減弱動態效果 reduced motion | `prefers-reduced-motion` 時移除大位移與縮放，保留必要的狀態變化。 |
| 鍵盤焦點可見 focus visible | 用 `:focus-visible` 顯示清楚的焦點環，對相鄰色至少 3:1。 |
| 非純色編碼 not color alone | 狀態另加圖示或文字，圖表直接標示。 |
| 鏡像布局 RTL mirroring | 用邏輯屬性（`margin-inline` 等），並用長譯文測試。 |

## 11. AI 交互設計

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 混合主動性 mixed-initiative | 人與 AI 都能提出下一步，使用者隨時可接手。 |
| 可調節自主性 adjustable autonomy | 依風險分成只建議、執行前詢問、自動執行，且可更改。 |
| ◇ 信任校準 trust calibration | 介面有沒有標出來源、不確定與未驗證的部分？ |
| 人在回路 human-in-the-loop | 付款、發布、刪除前停下來等人批准。[風險確認](../agent-risk-confirmation-button-semantics/case.md) |
| 幽靈文本 ghost text | 灰字行內補全，Tab 接受、繼續打字即忽略。 |
| 差異審閱 diff review | 以前後差異呈現修改，可逐塊接受或拒絕。[修改方案表](../codex-change-proposal-comparison-table/case.md) |
| 上下文顯性化 visible context | 列出 AI 目前讀到的檔案與選取範圍，可移除。 |
| 生成式界面 generative UI | 依任務產生控制項，但限用既有元件並提供文字回退。[漸進渲染](../pi-generative-ui-progressive-widget-render/case.md) |

更多做法見 [Agent 動作的可見與可控](../../patterns/agent-action-visibility-control.md)。

## 12. 容錯與反饋設計

| 術語 | 可交給 Agent 的要求 |
| --- | --- |
| 撤銷優於確認 undo over confirm | 可逆操作直接執行並給撤銷，不彈確認框。[浮層選擇](../kubai-999-009-overlay-selection/case.md) |
| 刻意摩擦 intentional friction | 只在不可逆或高風險操作前增加確認步驟。 |
| 寬容輸入 forgiving input | 自動處理空格、大小寫與常見格式，送出前顯示解讀結果。 |
| 早獎勵晚懲罰 reward early, punish late | 離開欄位才報錯；修正時一對就清除錯誤。 |
| 打擾梯度 interruption levels | 依嚴重程度選行內、輕提示、橫幅或對話框。[通知分級](../agent-notification-severity-routing/case.md) |
| 防呆設計 poka-yoke | 用限定選項、範圍與預設，讓錯誤輸入無法發生。 |

## 13. 設計系統與行為倫理

| 術語 | 可交給 Agent 的要求或審查問題 |
| --- | --- |
| 語義設計令牌 semantic tokens | 元件只引用用途名（`text-secondary`），不直接寫色值。[分層](../kubai-layered-design-system/case.md) |
| 容器查詢 container queries | 元件依父容器寬度換版，不看整個視窗。 |
| 無頭元件 headless components | 行為與可及性用無樣式元件庫，外觀自訂。 |
| ◇ 峰終定律 peak–end rule | 最關鍵的一刻與結束畫面，有沒有被好好設計？ |
| ◇ 冷靜技術 calm technology | 資訊能留在外圍，需要時才進入注意力中心嗎？ |
| 欺騙性設計 dark patterns（原文作「暗黑模式反模式」） | 不做虛假倒數、隱藏費用、難以取消或羞辱式拒絕；與深色模式無關。 |
