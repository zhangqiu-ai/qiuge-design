---
title: 等待與進度回饋：依任務長短與可預期性選擇等待呈現
tags: [feedback, ai-chat, data-display, visual]
cards: 23
date: 2026-12-14
---
## 問題

同樣是「請稍候」，按鈕同步、整區載入、檔案匯入、AI 生成與多步 Agent 工作的時長、可量化程度和失敗方式都不同。一律用全頁轉圈或裝飾動畫，使用者看不出任務還在進行、做到哪裡、結果會出現在哪，以及失敗後怎麼恢復。

## 共通做法

1. **依任務特性選型，而不是全站統一一種載入**：短操作用原地 Spinner 加結果提示；結構已知的大區塊用 Skeleton；上傳／匯入用 Progress；高成功率且可退回的動作用樂觀更新（[017](../cases/kubai-999-017-waiting-states/case.md)）。教程詞典同樣把 Spinner（只表示處理中）、Progress Bar（可量化）、Skeleton（對應最終骨架）、Loading Button 分成不同詞條（[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md)）。
2. **極短等待不顯示獨立載入狀態**：017 作者建議 300ms 內通常不顯示，避免閃現；卡片註明這是作者建議，不是通用效能標準（[017](../cases/kubai-999-017-waiting-states/case.md)）。
3. **等待提示與結果共用同一位置或容器**：Skeleton 與實際列表占同一區域（[017](../cases/kubai-999-017-waiting-states/case.md)）；點陣等待與圖片揭示在同一外框內完成（[024](../cases/kubai-999-024-dot-matrix-image-reveal/case.md)）；輸入框粒子揉成光團再展開成結果卡片（[粒子過渡](../cases/kubai-ian-prompt-to-card-morph/case.md)）；匯入進度卡原位換成完成提示（[017](../cases/kubai-999-017-waiting-states/case.md)）。
4. **只有可信的數據才畫成比例**：進度「只使用可信數據」（[017](../cases/kubai-999-017-waiting-states/case.md)）、「進度不可測時不要偽造百分比」（[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md)）、裝飾性動態不能提供完成百分比（[024](../cases/kubai-999-024-dot-matrix-image-reveal/case.md)）。有比例時，趣味場景要與百分比並存（[小鎮下載](../cases/kubai-playful-download-progress/case.md)）。
5. **能顯示部分成果就顯示部分成果**：Generative UI 先出 KPI 卡與圖表框架、再補表格列，以 DOM diff 更新而非整頁替換（[pi](../cases/pi-generative-ui-progressive-widget-render/case.md)）；幾何重播讓線段逐步出現，並以 `06／67` 實體數和底部進度同步前移（[OMNICAD](../cases/omnicad-geometry-replay-progress/case.md)）；長回答逐段成長，程式碼區塊另以底色分區（[浮望](../cases/fuwang-chat-growing-response-scroll/case.md)）。
6. **多步 Agent 工作要把「正在做什麼」寫成可讀的動作行**：小圖標＋動作名稱＋對象組成一行插在對話中，子任務逐項回報完成並列出仍在處理的項目（[工具呼叫](../cases/agent-toolcall-inline-status-rendering/case.md)）；Orbs 以 Solving、Searching、Connecting 等動詞標示狀態（[Beam／Orbs](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md)）。
7. **把等待動態限制在局部，主要內容與入口保持固定**：Border beam 只在輸入框邊緣移動、文字區不變（[Beam／Orbs](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md)）；Live Activity 概念固定箭頭、主值、時間的槽位，只讓距離數字變化（[Live Activity](../cases/live-activity-stable-micro-status/case.md)）；長回答期間側欄與輸入區留在邊緣（[浮望](../cases/fuwang-chat-growing-response-scroll/case.md)）。
8. **失敗與恢復是等待設計的一部分**：樂觀變更失敗後原列顯示 Couldn’t save 與 Retry（[017](../cases/kubai-999-017-waiting-states/case.md)）；錯誤卡、重試入口與重試中狀態分開畫（[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md)）。幾乎每張卡的「移植時注意」都要求補逾時、取消、失敗、重試與減少動態版本。

[028](../cases/kubai-999-028-layout-shift/case.md)進一步區分：等待時鎖住按鈕當前尺寸、只換載入圖示，結果確定後再平滑改寬；表單提示／錯誤共用預留行，數字另處理位數增加。這些是作者規格與影片對照，未量測CLS或執行期行為。

[Grok Bot手錶示範](../cases/grok-bot-watch-voice-session/case.md)把Calling...文字、角色與紅色電話圖示放在同一小螢幕；內容出現後角色縮到角落，底部控制仍保留。這支持連線狀態與會話識別的配置，不證明聲音、取消、辨識或工具執行成功（product，僅實拍取樣）。

[030流式文字](../cases/kubai-999-030-streaming-text/case.md)把字到達的節奏、釋出單位及入場材質分開調整：先buffer再逐步顯示，快慢輸出以粒度調節；程式碼、數字與URL不按一般句讀拆分。約0.4秒緩衝與0.3秒收尾是作者示範預設，不是通用延遲目標。概念示範及官方指南支持方法，未操作真實串流或驗證捲動與Markdown。

## 變體

| 情境 | 做法 | 例子卡片 |
| --- | --- | --- |
| 短暫同步、提交按鈕 | 原地 Spinner／Loading Button，結束給結果提示 | [017](../cases/kubai-999-017-waiting-states/case.md)、[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md) |
| 結構已知的列表或頁面 | Skeleton 對齊最終版面，原位換成內容 | [017](../cases/kubai-999-017-waiting-states/case.md)、[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md) |
| 可量化的上傳、匯入、下載 | 進度條或進度卡，可加主題場景但保留百分比 | [017](../cases/kubai-999-017-waiting-states/case.md)、[小鎮下載](../cases/kubai-playful-download-progress/case.md) |
| 高成功率、可退回的變更 | 樂觀更新，失敗回退並在原列給 Retry | [017](../cases/kubai-999-017-waiting-states/case.md) |
| 單一產出、時長不定的 AI 生成（圖片、卡片） | 同容器內的不定狀態動態，結果在同處揭示 | [024](../cases/kubai-999-024-dot-matrix-image-reveal/case.md)、[粒子過渡](../cases/kubai-ian-prompt-to-card-morph/case.md) |
| 短時 AI 處理、搜尋 | 邊界光束或帶動詞的小型指示 | [Beam／Orbs](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md) |
| 結果可分段到達（儀表板、長文、圖形） | 先出框架或已完成部分，逐步填充 | [pi](../cases/pi-generative-ui-progressive-widget-render/case.md)、[浮望](../cases/fuwang-chat-growing-response-scroll/case.md)、[OMNICAD](../cases/omnicad-geometry-replay-progress/case.md) |
| 多工具、多子任務的 Agent | 對話內動作行＋逐項完成回報 | [工具呼叫](../cases/agent-toolcall-inline-status-rendering/case.md) |
| 持續進行、反覆查看的活動 | 固定槽位的小型狀態，只更新主值 | [Live Activity](../cases/live-activity-stable-micro-status/case.md) |
| 外部服務配置後的連線檢查 | 待測試與已連線在同一模型列替換，保留重新測試；儲存與應用另列狀態 | [Codexsplit](../cases/codexsplit-provider-setup-method-groups/case.md) |
| 多檔讀取、下載及入庫 | 逐列顯示排隊、暫停、重試與傳輸量，詳情另列處理階段 | [Captae](../cases/captae-download-queue-stage-inspector/case.md) |

## 反例與邊界

- **只見活動片段，不代表生成流程已閉環。** [點陣等待視窗](../cases/gemini-dither-waiting-window/case.md)只有固定輪廓內的亮暗變化，沒有輸入、結果、取消或錯誤；Gemini歸屬僅為發布者說法。可借鑑視覺節奏，不作真實進度或平台已上線的證明。

- **能量意象不等於真實進度。** [Google AI 視覺語言](../cases/google-ai-energy-visual-language/case.md)的官方文章按語音與處理階段描述脈動、聚集與退去；本卡只讀文字與靜態圖，沒有看片量測時序。可借鑑按任務調整提示強度，不能據此推定處理百分比或發布覆蓋。

- **證據強度偏低**：22 張中 [pi](../cases/pi-generative-ui-progressive-widget-render/case.md) 與 [Captae](../cases/captae-download-queue-stage-inspector/case.md) 、[Mika](../cases/mika-learning-feedback-memory-controls/case.md) 與 [Dots Engine](../cases/dots-engine-loader-gallery/case.md)，以及 [Juice](../cases/juice-prompt-starters-loading/case.md) 與 [Google AI 視覺語言](../cases/google-ai-energy-visual-language/case.md) 為 `kind: product`；pi未執行擴充、Captae未安裝，Mika未驗證實際技能保存，Juice未操作生成與恢復，Google未逐一核對版本或動效；另有[Grok Bot手錶示範](../cases/grok-bot-watch-voice-session/case.md)為product，僅實拍取樣、未操作或驗證發行版本；其餘皆為 `kind: concept`。[Beam／Orbs](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md) 未呈現觸發、取消、完成與失敗；[024](../cases/kubai-999-024-dot-matrix-image-reveal/case.md) 未驗證解碼時序與降級；[浮望](../cases/fuwang-chat-growing-response-scroll/case.md) 無法確認是自動跟隨還是手動捲動；[OMNICAD](../cases/omnicad-geometry-replay-progress/case.md) 是重播展示，不證明即時狀態；[Live Activity](../cases/live-activity-stable-micro-status/case.md) 未確認系統實作。所有「減少重找、降低不確定」的效果都只是各卡的推論。
- **裝飾動態 vs. 真實進度**：[粒子過渡](../cases/kubai-ian-prompt-to-card-morph/case.md) 是固定約 5 秒的動畫，未接真實串流；其推論認為 3–5 秒短等待顯示百分比往往不準。[024](../cases/kubai-999-024-dot-matrix-image-reveal/case.md) 則提醒不要把長動畫當成必要等待，短等待與減少動態應簡化過渡。推論：兩者不衝突，裝飾動態只適合時長短且不可量化的等待，不能拉長實際等待。
- **時長上限**：粒子過渡明列不適合超過 10 秒的長任務；Beam／Orbs 不適合用無限旋轉掩蓋卡住或斷線；小鎮下載不適合進度不確定或需頻繁取消重試的任務。
- **不該出現中間態的情境**：pi 不適合需要原子提交的交易確認；017 不適合把扣款、不可逆刪除做成樂觀更新。
- **部分結果的誤讀**：pi 要求未知值不可先顯示為零；工具呼叫卡要求不把「已呼叫」畫成「已完成」；浮望要求使用者往上讀時停止跟隨，並提供回到最新位置的入口（移植建議，非影片已驗證）。

- **儲存不等於連線或已生效**：[Codexsplit](../cases/codexsplit-provider-setup-method-groups/case.md) 的抽樣畫面只支持待測試與已連線的結果狀態，未核對完整測試過程，也未實測後端或應用重啟。不能把結果標籤當作操作成功的獨立證據。

- **效果庫的分類不是任務狀態證明**：[Dots Engine](../cases/dots-engine-loader-gallery/case.md)以相同卡片規格比較模式、排列及點形，並區分Loaders／Progress／Results；目前只看公開畫廊與靜態截圖，沒有證明每種效果能表達真實進度或全部範例已測。

- **品牌等待語句不是進度證據**：[Juice](../cases/juice-prompt-starters-loading/case.md)宣傳片從任務類型提示與輸入列剪接到「Juicing your style」狀態塊，沒有生成結果、取消或錯誤。僅作入口／等待構圖參考，不推定點擊因果、處理時間或完整生成流程。

## 借鑑要點

- **適合**：同時存在短操作、內容載入、匯入與 AI 生成的工作台或 Agent 介面；需要先盤點每個等待點再選型的規格撰寫（[詞典](../cases/vibe-coding-dictionary-state-motion-examples/case.md)）。
- **不適合**：用單一全頁 Spinner 覆蓋所有等待；用裝飾動畫或假百分比代表未知進度；把高風險不可逆動作做成樂觀更新；需要一次原子提交的流程顯示中間態。
- **移植時注意**（Agent 建 UI 的檢查清單，推論整理）：
  1. 對每個操作寫出 觸發 → 等待 → 成功／失敗 → 恢復，先判斷：預期時長、可否量化、結果能否分段、能否退回。
  2. 依上方變體表選型；300ms 門檻、5 秒、10 秒等數字都來自概念卡，需用自己的資料校準。
  3. 等待元件放在結果將出現的位置，保留尺寸，避免結果抵達時版面跳動。
  4. 有部分成果就先顯示，並明確區分載入中、部分資料、完成；未知值不顯示為零。
  5. 定義逾時、取消、錯誤與重試；失敗時保留使用者原輸入（[粒子過渡](../cases/kubai-ian-prompt-to-card-morph/case.md)）。
  6. 提供讀屏播報、靜態替代與 `prefers-reduced-motion` 降級，並在低階裝置測試動態負載。

## 支持卡片

- [kubai-999-017-waiting-states](../cases/kubai-999-017-waiting-states/case.md)：Spinner、Skeleton、Progress、樂觀更新的選型與失敗 Retry，300ms 建議。`concept`
- [vibe-coding-dictionary-state-motion-examples](../cases/vibe-coding-dictionary-state-motion-examples/case.md)：等待類型詞條、Loading Button、錯誤與重試流程、減少動態。`concept`，未執行示例
- [kubai-999-024-dot-matrix-image-reveal](../cases/kubai-999-024-dot-matrix-image-reveal/case.md)：AI 圖片等待點陣在同一外框揭示結果。`concept`，未驗證時序與降級
- [kubai-ian-prompt-to-card-morph](../cases/kubai-ian-prompt-to-card-morph/case.md)：輸入框→光團→結果卡片的連續形變，標明 10 秒以上不適用。`concept`，固定時長、未接真實生成
- [kubai-playful-download-progress](../cases/kubai-playful-download-progress/case.md)：主題化進度條仍保留百分比。`concept`，未證明連接真實下載
- [beam-orbs-labeled-ai-waiting-feedback](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md)：局部邊界光束與帶動詞的狀態球。`concept`，缺完整生命週期
- [pi-generative-ui-progressive-widget-render](../cases/pi-generative-ui-progressive-widget-render/case.md)：Agent 生成儀表板先出框架再補資料、DOM diff 更新。`product`，未執行擴充
- [omnicad-geometry-replay-progress](../cases/omnicad-geometry-replay-progress/case.md)：部分幾何成果配合實體數與進度條。`concept`，重播展示
- [fuwang-chat-growing-response-scroll](../cases/fuwang-chat-growing-response-scroll/case.md)：長回答逐段成長時保留閱讀區與輸入區。`concept`，未驗證捲動跟隨
- [agent-toolcall-inline-status-rendering](../cases/agent-toolcall-inline-status-rendering/case.md)：工具動作行與子任務逐項完成回報。`concept`
- [live-activity-stable-micro-status](../cases/live-activity-stable-micro-status/case.md)：固定槽位的持續狀態小元件。`concept`，未確認系統實作

- [codexsplit-provider-setup-method-groups](../cases/codexsplit-provider-setup-method-groups/case.md)：模型列區分待測試與已連線，保留重測入口；供應商儲存與應用採用分開。`concept`，僅影片抽樣、未實測

- [captae-download-queue-stage-inspector](../cases/captae-download-queue-stage-inspector/case.md)：讀取、傳輸及入庫分階段，逐項狀態與恢復提示並列；product，僅靜態圖與官方發布資料，未實測

- [mika-learning-feedback-memory-controls](../cases/mika-learning-feedback-memory-controls/case.md)：技能整理中到學會確認提供下一步，另列持續記憶開關；product，完成標記不是保存驗收

- [oil-motion-feedback-continuous-cart](../cases/oil-motion-feedback-continuous-cart/case.md)：加入商品的確認留在原按鈕，狀態與後續購物袋分開；concept，未驗證真實提交

- [kubai-999-028-layout-shift](../cases/kubai-999-028-layout-shift/case.md)：載入、錯誤、數字與選中態先定占位；concept，含錯誤反例，未量測CLS或操作Demo。
- [dots-engine-loader-gallery](../cases/dots-engine-loader-gallery/case.md)：固定卡片規格比較載入模式與變體；product，未安裝、逐項清點或驗證效能／可及性。

- [juice-prompt-starters-loading](../cases/juice-prompt-starters-loading/case.md)：任務類型提示與獨立等待狀態的宣傳示範；product，12/6已核對公開研究預覽入口，另有試用成果片；入口／等待的原宣傳片仍未展示完整生成或恢復過程。

- [google-ai-energy-visual-language](../cases/google-ai-energy-visual-language/case.md)：官方文章描述按任務呈現AI能量與語音狀態；product，靜態配圖與文字規格，動效及版本覆蓋未驗證。

- [gemini-dither-waiting-window](../cases/gemini-dither-waiting-window/case.md)：固定點陣視窗內亮暗變化；concept片段研究，發布歸屬、完整生成與恢復未驗證。

- [grok-bot-watch-voice-session](../cases/grok-bot-watch-voice-session/case.md)：連線文字配角色、逐字稿出現後讓出閱讀區；product，未操作裝置或驗證連線與工具執行。

- [kubai-999-030-streaming-text](../cases/kubai-999-030-streaming-text/case.md)：buffer、粒度與五種入場分開調整；concept，主文與指南及11幀取樣，未驗證真實傳輸或閱讀成效。

- [blues-daisyui-generative-ui](../cases/blues-daisyui-generative-ui/case.md)：渲染結果與原始串流並排，示範中間態和保留表單值；concept，未操作 runtime 或驗證狀態保存。
