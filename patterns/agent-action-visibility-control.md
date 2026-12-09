---
title: Agent 動作的可見與可控：工具狀態、提問、批准與風險確認
tags: [ai-chat, feedback, permissions]
cards: 21
date: 2026-12-09
---

## 問題

Agent 會連續讀檔、執行命令、操作瀏覽器或裝置，還會修改共用的工作物。使用者需要知道它正在做什麼、做完了哪些、哪裡需要自己決定，也要能在有外部後果的動作前喊停，同時不讓 Agent 搶走自己的前景工作。21 張卡片中有 11 張是 `kind: product`，其餘是概念稿、元件示範或文字建議，大多也沒有驗證過實際執行行為。

## 共通做法

1. **把動作摘要插回對話脈絡，而不是另開日誌**：一個動作佔緊湊的一行（圖標 + 動作名稱 + 對象），沿對話往下累積，上方的回答不會消失（[工具呼叫行內狀態](../cases/agent-toolcall-inline-status-rendering/case.md)）。工具卡把名稱、狀態、耗時、arguments 與 result 分層呈現，展開就能查看細節（[Peek UI](../cases/peek-ui-component-gallery/case.md)）。成果預覽也和對話放在同一屏（[Codex 內嵌預覽](../cases/codex-inline-browser-task-preview/case.md)）。
2. **多任務逐項回報，分開「已完成」與「仍在處理」**：子任務以名稱逐一回報完成，同時列出還在跑的項目（[工具呼叫行內狀態](../cases/agent-toolcall-inline-status-rendering/case.md)）。任務列用綠勾加 Completed 與編號區分完成狀態（[Beautiful UI](../cases/beautifului-agent-approval-task-components/case.md)）。任務數量多時，改用狀態欄看板掃描工作分布（[Dashi Taskboard](../cases/dashi-taskboard-agent-status-columns/case.md)）。
3. **觀察和動作分開記錄，並配上當時的畫面**：AndroMeld 在左側依時間排列 Observe screen 與 Tap 紀錄，右側並排手機畫面，方便回看 Agent 看見什麼、點了什麼（[AndroMeld](../cases/andromeld-action-timeline/case.md)）。
4. **提問時一次一題，選項旁寫明影響**：每個選項並列名稱、範圍或代價說明，可加上「推薦」標記，底部保留自由輸入與 Skip（[Codex 規劃提問](../cases/codex-planning-choice-question-card/case.md)）。多題放在同一張卡片裡依序切換，並顯示 1/3、2/3 題數（[Beautiful UI](../cases/beautifului-agent-approval-task-components/case.md)）。
5. **把批准內容集中在一張獨立的卡片裡**：發布動作、公開範圍、高風險標記與費用放在同一個容器，底部並列 Deny、Always allow 與 Allow once，與一般狀態卡分開（[Peek UI](../cases/peek-ui-component-gallery/case.md)）。
6. **讓高危確認的按鈕語義保持穩定**：作者批評把「拒絕」做成主按鈕的寫法，偏好讓「執行」維持主位，再用紅色標示風險（[高危操作確認](../cases/agent-risk-confirmation-button-semantics/case.md)）。這是單一作者的偏好，詳見反例。
7. **修改提案逐項列出，方便分項審查**：一個修改佔一列，同列寫「要改什麼／改後結果／程式碼位置」（[修改方案比較表](../cases/codex-change-proposal-comparison-table/case.md)）。Agent 的成果直接落在使用者熟悉的工作物上，例如剪輯時間線與 Inspector 的局部 AI Edit，人可以用原本的工具檢查（[Palmier Pro](../cases/palmier-agent-editable-timeline/case.md)）。
8. **背景執行要標示 Agent 的作用範圍**：用第二個游標加上發光外框標出目標視窗，避免打斷前景（[Bridge](../cases/bridge-background-agent-separate-cursor/case.md)）。瀏覽器任務放進按任務命名的背景分頁組（[Kaze](../cases/kubai-kaze-nondisruptive-browser/case.md)）。
9. **離線通知依嚴重程度升級通道**：一般消息走 webhook 與應用內通知，P1 發簡訊，P0 打電話（[通知分級](../cases/agent-notification-severity-routing/case.md)）。

[HeyPCB](../cases/heypcb-agent-step-ledger-canvas/case.md)把Running／Finished工具步驟留在工程畫布旁；[Editroom](../cases/editroom-agent-cursor-multitrack-context/case.md)在時間線上用具名游標標記執行者。兩者為公開提供的product，但本次僅觀察展示取樣：完成標籤不證明板層正確，游標不證明並行修改或衝突處理已驗證。

[LoopX](../cases/loopx-global-attention-goal-task-context/case.md)將跨 Goal 的「需要你／執行中／觀察中／已安排」、單一 Goal 的任務看板、以及 Lark／Execution Session 詳情分成三個視圖。這是官方指南三張圖的可見分層，不是本次操作出的連續流程；詳情抽屜仍保留任務看板。總覽摘要和阻塞數的統計口徑不可自行視為相同。

[Lody GenUI](../cases/lody-genui-session-actions/case.md)讓圖形控件先留在結果卡中，較大的後續生成則透過Launcher明確送回會話。這是產品官方示範意圖與取樣，不表示控件狀態、送出因果、取消與錯誤均已驗證。

## 變體

| 情境 | 做法 | 例子卡片 |
| --- | --- | --- |
| 單一對話、多工具連續執行 | 行內一行式動作摘要，子任務逐項完成通知 | [工具呼叫行內狀態](../cases/agent-toolcall-inline-status-rendering/case.md)、[Peek UI](../cases/peek-ui-component-gallery/case.md) |
| 同時跑多個長任務 | 狀態欄看板，或帶勾選與編號的任務列 | [Dashi Taskboard](../cases/dashi-taskboard-agent-status-columns/case.md)、[Beautiful UI](../cases/beautifului-agent-approval-task-components/case.md) |
| 裝置或電腦操作需要事後追查 | 觀察／點擊時間軸與裝置畫面並排 | [AndroMeld](../cases/andromeld-action-timeline/case.md) |
| 規劃前需要使用者決定 | 單題選擇卡，附影響說明、推薦、自由輸入與 Skip | [Codex 規劃提問](../cases/codex-planning-choice-question-card/case.md)、[Beautiful UI](../cases/beautifului-agent-approval-task-components/case.md) |
| 有外部後果的動作 | 集中呈現範圍、風險與費用的批准卡；高危對話框維持穩定的主次 | [Peek UI](../cases/peek-ui-component-gallery/case.md)、[高危操作確認](../cases/agent-risk-confirmation-button-semantics/case.md) |
| 多處程式碼或內容修改 | 逐列提案表；成果直接落在可編輯的時間線 | [修改方案比較表](../cases/codex-change-proposal-comparison-table/case.md)、[Palmier Pro](../cases/palmier-agent-editable-timeline/case.md) |
| 開發中需要對照實際結果 | 對話旁內嵌小型預覽 | [Codex 內嵌預覽](../cases/codex-inline-browser-task-preview/case.md) |
| Agent 與人同時使用電腦或瀏覽器 | 第二游標與目標外框；任務命名的背景分頁組 | [Bridge](../cases/bridge-background-agent-separate-cursor/case.md)、[Kaze](../cases/kubai-kaze-nondisruptive-browser/case.md) |
| 使用者不在線 | 依 P0／P1／一般分級選擇通知通道 | [通知分級](../cases/agent-notification-severity-routing/case.md) |
| 選擇委派角色 | 名冊和選單並列職責、模型、工具及只讀標記 | [角色名冊](../cases/agent-role-roster-mention-picker/case.md) |
| 從操作學習與持續記憶 | 整理中、學會確認、不同資料用途開關分開 | [Mika](../cases/mika-learning-feedback-memory-controls/case.md) |
| 每日摘要與待處理事項 | 概覽總數、時間軸、待辦與批准狀態分區 | [OpenBot](../cases/openbot-daily-brief-action-summary/case.md) |
| 跨多個目標回來檢查工作 | 先按是否需要人處理分欄，再看 Goal 任務與連線／Session 詳情 | [LoopX](../cases/loopx-global-attention-goal-task-context/case.md)三張官方指南圖；未操作、版本未明 |

## 反例與邊界

- **主按鈕該是「執行」還是「拒絕」，卡片之間沒有共識**：[高危操作確認](../cases/agent-risk-confirmation-button-semantics/case.md)的作者支持讓「執行」當主按鈕，但卡片本身也提醒，讓危險動作最醒目可能增加誤按，不適合當成通則。那是一張手繪比較稿，作者自己也說沒有截圖。
- **授權語義有陷阱**：[Peek UI](../cases/peek-ui-component-gallery/case.md) 提醒，不要把示範中的 Always allow 當成安全策略，也不要把自動拒絕的倒數當成使用者同意。[Beautiful UI](../cases/beautifului-agent-approval-task-components/case.md) 提醒，三題問答不等於高風險操作的授權。[Codex 規劃提問](../cases/codex-planning-choice-question-card/case.md) 則提醒，跳過不能視為同意。
- **狀態不等於事實**：「已呼叫」不能畫成「已完成」（[工具呼叫行內狀態](../cases/agent-toolcall-inline-status-rendering/case.md)）。Agent 回答成功也不代表測試通過（[Dashi Taskboard](../cases/dashi-taskboard-agent-status-columns/case.md)）。提案裡的「結果」是預期，必須標示清楚（[修改方案比較表](../cases/codex-change-proposal-comparison-table/case.md)）。縮小的預覽不能當成驗收依據（[Codex 內嵌預覽](../cases/codex-inline-browser-task-preview/case.md)）。
- **背景隔離未經驗證**：Bridge 的作者自己說第二游標只是視覺表達，而且不是所有 App 都適用（[Bridge](../cases/bridge-background-agent-separate-cursor/case.md)）。Kaze 分開分頁也不代表帳戶、權限或資料隔離（[Kaze](../cases/kubai-kaze-nondisruptive-browser/case.md)）。
- **通知分級可能造成騷擾**：原帖沒有定義分級規則和升級超時。不要把每次進度更新都升級成電話（[通知分級](../cases/agent-notification-severity-routing/case.md)）。
- **不需要時別用**：單步即時回答不需要動作記錄；選項之間沒有實質差異時不要提問；只有一個簡單改動時不需要提案表。
- **證據強度**：10 張是 `kind: concept`，AndroMeld、Palmier Pro、Dashi Taskboard、Kaze、Mika、Lumimax、OpenBot、HeyPCB、Editroom 與 LoopX 是 `product`；Mika僅公開展示，未測記憶權限或刪除。[通知分級](../cases/agent-notification-severity-routing/case.md)與[修改方案比較表](../cases/codex-change-proposal-comparison-table/case.md)只有文字，沒有附圖。Beautiful UI、Peek UI、Codex 規劃提問、Codex 內嵌預覽、Bridge 與 Dashi 的 `missing` 都記著互動或執行行為未驗證。所有「降低不確定性」「更易掃讀」的說法都是卡片中的推論，沒有使用者研究或數據支持。

- **標籤不等於權限或能力證明**：[角色名冊](../cases/agent-role-roster-mention-picker/case.md)的只讀標記尚未驗證實際限制；[Mika](../cases/mika-learning-feedback-memory-controls/case.md)的學會確認與記憶開關也不證明技能保存、讀寫範圍或資料已刪除。

- **引用可見不等於來源已可追溯**：[Lumimax](../cases/lumimax-cross-document-citation-comparison/case.md)把來源位置、口徑與引用編號放回回答，但尚未測點開後是否定位正確，也未驗證文件內容或數值；不能用引用樣式代替結果正確性。

- **分層不代表已打通執行。** [LoopX](../cases/loopx-global-attention-goal-task-context/case.md)的三圖分別支持注意事項總覽、任務看板與診斷抽屜；未測任務轉移、批准、通知送達或恢復，也不將原帖的立體宣傳片當實機流程。草稿／立即發送只是可見標記，尚未測點擊後果。

## 借鑑要點

- **適合**：多工具、多子任務、執行時間長的 Agent 對話與工作台；動作有外部後果、需要人工批准的流程；Agent 操作裝置、瀏覽器或桌面，與使用者並行工作的場景。
- **不適合**：單步即時問答；必須逐字稽核原始命令的場景（摘要不能取代完整記錄）；把通知、問答或倒數當成授權的設計。
- **移植時注意**：
  - 為每個動作定義進行中、成功、失敗、取消四種狀態，摘要旁保留展開完整參數與結果的入口；遮蔽命令與 URL 裡的憑證和私人路徑。
  - 批准卡要寫清楚動詞、對象、範圍、成本與有效期，區分一次授權和持續授權；檢查預設焦點、Enter 行為與取消路徑。需要時為高風險操作加一道獨立確認，按鈕主次要用真實使用測試，不要照搬單一偏好。
  - 提問的推薦選項要附理由，並且可以拒絕；選項編號如果對應快捷鍵，要另外實作並測試；能平行回答的題目可以合併。
  - 修改提案的位置要連到實際檔案與行號；窄螢幕改用帶欄位名的逐項卡片；成果要落在可撤銷、可限定範圍的工作物上。
  - 背景執行要持續顯示目標 App 或分頁和任務狀態，並提供暫停、接管、停止與清理控制；畫面上的標記必須和實際輸入目標一致。
  - 推論：可以把上述元件串成一條鏈：提問 → 提案 → 批准 → 行內執行狀態 → 時間軸回查 → 依嚴重度通知。卡片各自只覆蓋其中一段，沒有任何一張卡片驗證過整條流程。

## 支持卡片

- [agent-toolcall-inline-status-rendering](../cases/agent-toolcall-inline-status-rendering/case.md)：在對話中插入一行式工具動作，子任務逐項回報完成。concept
- [agent-risk-confirmation-button-semantics](../cases/agent-risk-confirmation-button-semantics/case.md)：比較高危確認對話框的按鈕主次與風險色，有爭議。concept
- [beautifului-agent-approval-task-components](../cases/beautifului-agent-approval-task-components/case.md)：單題確認卡附題數進度，任務列區分完成狀態。concept，`missing` 未驗證後端
- [peek-ui-component-gallery](../cases/peek-ui-component-gallery/case.md)：批准卡集中呈現範圍、風險、費用與三種決定；工具卡分層呈現參數與結果。concept，`missing` 未驗證執行
- [codex-change-proposal-comparison-table](../cases/codex-change-proposal-comparison-table/case.md)：建議修改提案用「改什麼／結果／位置」逐列呈現。concept，僅有文字
- [codex-planning-choice-question-card](../cases/codex-planning-choice-question-card/case.md)：選項旁說明範圍與代價，附推薦、自由輸入與 Skip。concept，`missing` 未驗證互動
- [codex-inline-browser-task-preview](../cases/codex-inline-browser-task-preview/case.md)：成果預覽與對話、輸入區同屏。concept，`missing` 未測試
- [bridge-background-agent-separate-cursor](../cases/bridge-background-agent-separate-cursor/case.md)：第二游標與目標視窗外框，標示背景 Agent 的作用範圍。concept，`missing` 未驗證隔離
- [kubai-kaze-nondisruptive-browser](../cases/kubai-kaze-nondisruptive-browser/case.md)：Agent 任務放進按任務命名的背景分頁組。product，僅有作者文字
- [andromeld-action-timeline](../cases/andromeld-action-timeline/case.md)：觀察／點擊時間軸與手機畫面並排。product
- [palmier-agent-editable-timeline](../cases/palmier-agent-editable-timeline/case.md)：Agent 成果落在可檢查的剪輯時間線與局部 AI Edit。product
- [dashi-taskboard-agent-status-columns](../cases/dashi-taskboard-agent-status-columns/case.md)：用狀態欄看板掃描多個 Agent 任務。product，`missing` 未驗證同步
- [agent-notification-severity-routing](../cases/agent-notification-severity-routing/case.md)：依 P0／P1／一般分級選擇通知通道。concept，僅有文字

- [agent-role-roster-mention-picker](../cases/agent-role-roster-mention-picker/case.md)：角色職責、模型、工具與只讀標記並列；concept，未驗證調度與權限
- [mika-learning-feedback-memory-controls](../cases/mika-learning-feedback-memory-controls/case.md)：技能整理、完成與記憶資料用途開關分開；product，未實測保存或刪除

- [lumimax-cross-document-citation-comparison](../cases/lumimax-cross-document-citation-comparison/case.md)：回答把來源欄與引用編號帶到比較表，作為可檢查成果的邊界補充；product，未驗證引用定位或正確性

- [openbot-daily-brief-action-summary](../cases/openbot-daily-brief-action-summary/case.md)：總數、時間軸與待辦分層，勾選後剩餘數變化；product，僅觀察示範，批准標籤不證明實際授權或支付。

- [heypcb-agent-step-ledger-canvas](../cases/heypcb-agent-step-ledger-canvas/case.md)：工程畫布旁保留工具步驟狀態；product，不是同一塊板的連續生成驗收。
- [editroom-agent-cursor-multitrack-context](../cases/editroom-agent-cursor-multitrack-context/case.md)：多軌素材上保留具名游標與預覽；product，未驗證每個游標的修改、並行或衝突處理。

- [loopx-global-attention-goal-task-context](../cases/loopx-global-attention-goal-task-context/case.md)：跨 Goal 注意事項、Goal 任務與連線／Session 診斷分層；product，僅現行官方指南三圖，未確認拍攝版本或互動／執行結果。

- [lody-genui-session-actions](../cases/lody-genui-session-actions/case.md)：將卡片內狀態調整與送回會話的新生成分開；product，未測API、持久性與完整事件。
