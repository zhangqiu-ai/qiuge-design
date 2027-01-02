# X 點讚與收藏：產品設計收錄

已檢查 152 份歷史彙總、1207 個不同 status ID。台帳識別 479 則設計候選／上下文與核對排除來源。

候選處理：271 則收錄或合併，228 張卡片，175 則不收錄，33 則待核對。

來源為 `MyKnowledgeBase/X/X-*.md`；僅讀取，不修改。摘要用來找帖子，卡片以原帖／官方資料和實際可讀素材為準。初篩不是完整 X 帳戶匯出，也不代表所有候選已取得完整證據。

每日與枯白來源一同檢查：09:00（UTC+8）。機器追蹤與檔案 SHA-256 見 [x-saved-posts.json](x-saved-posts.json)。

## 2026-12-29：上游掃描逾時

- 唯讀核對 `MyKnowledgeBase/X/X-2026-12-29.md`（SHA-256：`393f5a81cb5c0c58a314d198caa41a2fe906341a5eaca95f34a9a43728e0049a`）。輸入記錄 Chrome 插件未能連接、讀取既有 Chrome 窗口兩次逾時，點讚與收藏頁均未訪問，沒有 status ID。實際新增未知，不當作零新增，成功邊界維持 12/28。
- 本次無可核對原帖或媒體，建卡 0、合併 0；新輸入與失敗狀態已記入 JSON ledger。未修改上游 MyKnowledgeBase 或提交 Git。

## 2026-12-28：新存貼文核對

- 唯讀輸入 `MyKnowledgeBase/X/X-2026-12-28.md`，SHA-256：`583c8a3c439d8cfd4d8058364b3a3e3333f92ab96bba19e0196591c0b79ac372`；新增 6 個 status ID，4 則同時點讚與收藏。來源檔記錄同一已登入 Chrome 窗口完成收藏與點讚兩頁掃描，但未提供分列表計數或上限狀態。X 官方 oEmbed 核對六則原帖作者與可讀正文；取樣檢視 QwenDive 與 Motion Skill 官方託管影片，並核對 Skillry Motion 官網。
- 新增 [Skillry Motion](../cases/skillry-motion-script-to-motion-workflow/case.md) 1 張，記錄台詞／鏡頭分類及作者影片中的前後比較。官網描述未當成操作測試；生成流程仍待實測。
- Baye 的兩則模擬器與編譯效能分享、QwenDive 影片、Agent 架構文章及 OpenUI 技術介紹共 5 則不收錄，理由與證據見 JSON。作者效能、功能及跨框架主張沒有獨立驗證。
- 保留既有 pending 未解項；未修改 Kubai 台帳，未提交 Git。

## 2026-12-27：saved-posts 增量核對

- 唯讀核對輸入 `MyKnowledgeBase/X/X-2026-12-26.md`，SHA-256：`e34621afd5edb605ad8f0d7fa215aea335c68bc43eb95aaf1ea49cdea412c49b`。新增 5 個 canonical status ID，3 則同時點讚與收藏。上游完成回報確認兩頁跨過前次成功邊界且未觸及上限，邊界推進至 12/26。
- 新增 [Gakku 故事寫作](../cases/gakku-visual-story-writing/case.md)與 [Cuvii 排版筆記](../cases/cuvii-typography/case.md)兩張，補充 0 張。前者檢視公開影片並裁去人物，完整語音操作未驗證；後者核對官方文章並保存封面，互動樣張未另存。
- Bear Liu 工作方法、lencx 模型介紹與響馬測試分層沒有具體產品介面流程，列不收錄。其他歷史待核對項仍保留。

## 2026-12-28：上游連線失敗

- 核對 `MyKnowledgeBase/X/X-2026-12-27.md`（SHA-256：`ffa9a53263526cdd7f0dcbe4dc5239c08adfa4a313d57d5c28dd45995fab3478`）。最新完成執行因 Chrome 插件連線逾時與 X 連線錯誤，收藏頁不可用、點讚頁回報 `ERR_TUNNEL_CONNECTION_FAILED`；兩頁未掃描，實際新增未知，成功邊界仍為 12/26。沒有可核對的原帖或視覺素材，本次建卡 0、合併 0；未修改 Kubai 台帳。

## 2026-12-14：四則高價值 pending 有界補查

- 僅補查共享元素、漸進模糊、VISIØ引導與Icônes草圖搜尋四則。四段影片均以公開UA／Referer請求首次回覆200；另各一次較高解析度供小字／中間態檢查（前三者中VISIØ不需升級）。先前urllib的403保留於歷史，不能再當作目前素材不可取得。影片均實看取樣，共保留14張關鍵圖；原片與完整Prompt不保留。
- 新增4張saved-only卡：[awe-card-detail-shared-element-comparison](../cases/awe-card-detail-shared-element-comparison/case.md), [awe-progressive-blur-navigation-boundary](../cases/awe-progressive-blur-navigation-boundary/case.md), [visio-onboarding-feature-auth-carousel](../cases/visio-onboarding-feature-auth-carousel/case.md), [icones-sketch-search-result-grid](../cases/icones-sketch-search-result-grid/case.md)。僅寫觀察支持的範圍；未實測登入、CSS、效能、可及性或模型生成宣稱。
- Icônes另核對原作者 `2130833660001788167`、原作者附圖及官方倉庫。lencx與寶玉兩則同canonical，只建一張卡，因此4工作項解除5筆來源pending。
- 當前來源pending 30 筆：歷史16筆、新增14筆尚待內容／媒體核對；tooltip已掛接既有K卡並從pending移除。Liquid Glass兩筆同一產品線索，canonical去重後pending為29組。其餘未在本輪擴大重查，不宣稱全部資源失效。
- `2131935123679613357` → canonical `2131340466368983234` → `andreas-tooltip-group-instant-switch` 已完成saved attribution，僅計一次；缺漏同步既有卡片YAML，沒有重建或編輯其卡。030、patterns與主線已補入Designme／dinggao的連結保持原樣。
- 上游證據明確為：**likes80、bookmarks54均跨Dec7舊成功邊界，未達cap，非partial**；59個新ID、29雙來源，仍不是全帳戶匯出。

## 2026-12-14：saved-source 補掃恢復與增量核對

- 唯讀 SHA 掃描 134 份歸檔：僅新增 `X-2026-12-13.md`，原 133 份未變、無刪除；新增 59 個 status ID（29 則雙來源）。live `read_thread` 確認 Dec13 最新 completed turn `01a26fe7-3a4f-79b3-8767-20e34c4b482e`：likes 80／bookmarks 54 均跨 Dec7 邊界，未達上限；擴充逾時後同一登入會話完成，成功邊界更新為 Dec13。這是增量補掃，不是全帳戶匯出。
- 新增 2 張卡：[dinggao 手機 UI 方法](../cases/dinggao-mobile-single-hero-state-method/case.md)、[Designme 三風格比較](../cases/designme-shared-specimen-three-styles/case.md)。前者已讀同文章 lossless 全文、實看靜態圖並保留一張唱盤裁圖；四段文章影片未核對。後者官方頁文字可讀，沒有本地視覺素材；不描述未見動畫。圖片相對路徑與 SHA 見 evidence。
- 8 則來源只補既有卡片 attribution，沒有修改其卡片；Ian 家居延伸與原文、Ayoub、Isaac 配色及兩則轉述、Vane 術語與 dinggao 工作台均查重。Icônes 兩則歸同原作 `2130833660001788167`；Liquid Glass UI 兩入口歸同官方產品，素材仍缺，不另建重複卡。
- 本次 20 則新增 pending：包括影片 403、官方頁無可讀介面、原作或實際素材尚未核對；不把缺漏作為沒有價值。Kubai tooltip `2131935123679613357` 交主線，未改 K 或共用卡片。
- 歷史有界重試恰好 2 則：Greg 精確作者／status 的全文及四張流程圖恢復並實看，屬工作方法而非產品介面，轉不收錄；Addy 仍只有預覽，保留缺漏。沒有重試已刪帖。原 17 pending 解除 1，加本次 20，目前 36 則。
- 未寫 K、patterns、Git、上游、KB、記憶或排程；無應用功能變更，Playwright 不適用。完整報告：`/tmp/dec14-saved-report.json`。

## 2026-12-10：saved-source 增量核對

- 唯讀重算131份來源SHA-256：只有 `X-2026-12-10.md` 新增，內容僅擷取中斷說明；原130份未變、無刪除，1043個status ID不變。已歸檔新增帖子0；實際新增點讚／收藏 **UNKNOWN**。
- 本輪 live `read_thread` 核對最新實際排程 `01a25ec1-a329-7fe2-9721-717a048eb3b2`，觸發 `2026-12-10T07:01:18.245+00:00`、完成 `2026-12-10T07:03:48+00:00`：擴充可見，但開啟收藏與列出分頁仍逾時，登入／驗證狀態未核實；兩列表未完成掃描，未達cap。**保留Dec7成功邊界**，不把錯誤檔當成功覆蓋。
- 新／變更摘要無設計線索，新增卡片0、補充卡片0、新素材0。唯讀檢查全部卡片及K台帳；沒有新候選可產生同流程或canonical ID碰撞，沒有saved attribution交接。
- 昨日23則有界重試已解除5則，餘18則pending原樣保留。本輪歷史重試0，未見公開原文／文章／歷史媒體障礙改變；不盲目重試已刪帖、停權或相同登入障礙。
- 來源檔SHA、核對時間、URL與上游turn見JSON；本輪未下載媒體，無需新增影格檢視。未改K、patterns、上游、KB、記憶或排程，未執行Git操作。

## 2026-12-09：上游增量未知；歷史23則完成有界核對

- 唯讀SHA核對130份來源：只新增錯誤紀錄 `X-2026-12-09.md`，原129份不變，1043個status ID不變。最新實際automation x turn `01a2599e-d648-79c1-b097-bb9ce066596c`（觸發 `2026-12-09T07:05:11.490+00:00`）仍為Chrome擴充逾時；Dec8–9實際新增 **UNKNOWN**，保留Dec7成功邊界，不宣稱掃描恢復。
- 歷史23則全部核對：22則官方原帖各一次，015延伸文章沿用當日已核實的官方登入導向；按具體缺漏補官方syndication或文章入口，每個小尺寸媒體網址只請求一次，沒有反覆重試同一網址。逐ID的HTTP、回應SHA、時間及結果見JSON `latest_retry`。
- 恢復6張照片：FreeCAD兩張、best-cad三張、Rex架構圖一張，均逐張實看。另恢復Baocut四段影片及Rex一段480×270影片，各看三張取樣共15張；不是全片驗證，原片已刪除。
- 新增 [FreeCAD聊天與模型預覽](../cases/freecad-agent-model-preview/case.md)：只收錄靜態並置／模型視口，保留一張裁圖，移除聊天提示詞、帳戶及診斷文字。未測指令因果、幾何正確性或錯誤恢復。
- best-cad原帖 `2128338687045857426` 三圖為倉庫與工程圖輸出，沒有具體操作流程；Rex原作 `2128542537535365125`、轉述 `2128688426455343424`／`2128871993495994442` 的影片取樣為模糊終端宣傳及產品網址，另附架構圖不是UI。四則依實際素材不收錄，不再沿用403理由，也不因未實測排除。
- 解除5則、餘18則pending：8則官方刪帖／停權、7則文章全文仍不可讀、Cumora歷史版本素材1則、Baocut與lencx轉述全文2則。文章預覽、教學取樣及現行版本不替代缺失全文或歷史證據。
- 保留的六個當日K引用／原作ID與全部X彙總無交集；沒有新增已歸檔的當日來源ID。新卡與現有卡已查重；沒有保留完整Prompt。

## 2026-12-08：上游擷取失敗，增量未知

- 唯讀重算129份來源SHA-256：只新增 `X-2026-12-08.md`，內容僅為擷取中斷說明；原128份未修改、無刪除。新增status ID為0，但實際新增點讚／收藏數量為 **UNKNOWN**，不能解讀為沒有更新。
- live `read_thread` 已核對真正automation x turn `01a25472-b8c8-7f23-a44c-32fdb8a9e3f8`，觸發時間 `2026-12-08T06:58:54.277+00:00`：Chrome能顯示收藏頁，擴充開啟／列出／連接標籤頁逾時；點讚與收藏掃描均未完成，追加0帖。未看到登入或驗證提示；保留 **Dec7成功URL邊界**，不以今日錯誤檔更新成功邊界。Dec7的成功紀錄保留為歷史，不代表今日恢復。
- 本輪沒有可進行原文／官方發布／素材視覺核對的新候選，新增與補充卡片均0；未下載媒體、保存完整提示詞或原片，也未將未測試單獨當作concept依據。
- 比對全部 X 來源與台帳，本日新 Kubai／引用 ID 無已歸檔的點讚／收藏交集；既有共用卡片的當前缺漏已同步。
- 歷史pending有界上限2、實際重試0：未見403、登入或刪帖障礙條件改變；23則 pending 全部保留，沒有以缺證據作排除；上游、來源彙總、記憶與排程保持唯讀。

## 2026-12-07：saved-source 增量核對

- 唯讀重算128份來源SHA-256：僅新增 `X-2026-12-07.md`，原127份未變、無刪除；12個新status ID，4則原始標記為「点赞、收藏」。live `read_thread` 核對真正automation x turn `01a24f4b-322c-7da2-9a3b-b39b79bf9b73`：12新增、likes38／bookmarks31，均跨舊邊界且未達cap；前一日臨時生成式UI問答不作擷取依據。仍不是完整帳戶匯出。
- 新增4張卡、12張裁圖：
  - [Codepilot 宣傳動效：用景深把注意力移到當前狀態](../cases/codepilot-promo-depth-focus/case.md)。
  - [Paper：用任務決定電子紙頁面的資訊層級](../cases/paper-task-shaped-epaper-pages/case.md)。
  - [Game-Anything：把排序策略、資源消耗與原因放進同一遊戲畫面](../cases/game-anything-sorting-cost-feedback/case.md)。
  - [extract-taste 示範：把來源、設計規格與新場景放在同一畫布](../cases/extract-taste-evidence-specimen-canvas/case.md)。
- Codepilot為宣傳景深／運鏡concept；不以批准／建置畫面當執行證據。Paper為有官方購買入口的實體product，但未驗證出貨；裁掉行程人名與命名區，未建立字幕和畫面間的生成因果。Game-Anything另讀官方README並實看sorter GIF，不以取樣聲稱同回合、演算法正確或學習有效。extract-taste另核對Ibelick原帖 `2129174397495747053` 與官方倉庫索引，未執行skill。三段影片與一段GIF各看四張取樣，沒有逐幀驗證。
- Dinggao `2129450720747466978` 原帖只有ArticleEntity標題／預覽；直接article轉登入，保留全文與內文素材pending。其餘7則為生活反思、市場復盤、模型架構、資源清單或工程／影片工作流，未見具體產品介面，不擴展研究或建立卡片；Dan Koe長文亦未宣稱全文可讀。
- 與全部卡片及 Kubai 兩帳查重，無同產品同流程或 ID 碰撞；Ibelick 原作 ID 另記於 Viking 來源的 canonical_source_id。歷史 pending 本次零重試，22則保留，加本日1則為23。
- 新卡 evidence 記原始媒體 URL、取樣、裁切與 SHA；來源彙總、上游與記憶保持唯讀。原片與完整提示詞不保留；原文／素材缺口與未完成隊列留在 JSON 台帳。

## 2026-12-06：saved-source 增量核對

- 共用 [Juice 卡片](../cases/juice-prompt-starters-loading/case.md) 由 Kubai 來源補入三方向成果與寬窄預覽，並核對原作者公開研究預覽入口；改列 product，未實測生成、響應式或恢復。本次 X 新增 1 張，共用補充 1 張；不重建同產品卡片。

- 唯讀重算127份來源SHA：僅新增 `X-2026-12-06.md`，原126份未變、無刪除；5個新增status ID，LoopX原始標記為「点赞、收藏」。live `read_thread` 找到真正automation x擷取turn `01a24a24-22bc-7641-aa64-8f47d54a277f`：5新增、1雙來源、likes33／bookmarks30，兩列表跨舊邊界且未達cap。較新的生成式UI問答不作掃描依據；仍不是完整X匯出。
- 新增 [LoopX跨Goal注意事項與任務診斷](../cases/loopx-global-attention-goal-task-context/case.md)：官方全文、直接回覆、倉庫及指南已核對。原帖60秒影片實看四張取樣，為宣傳示意；另逐張實看三張官方指南介面圖並裁去側欄／帳戶區及輸入提示，保留三張素材。分類product依公開產品與文件，未操作；現行指南圖片拍攝版本不明，不推定與收藏時期完全相同。
- 另4則不收錄：短片開場剪法圖解、AI原生SDLC工程文章解讀、PaddleOCR解析輸出對照、Cua Driver能力／接入介紹。前者18秒影片與PaddleOCR 13秒GIF各實看四張取樣；無可收錄的具體產品操作流程，不以原文效果宣稱當成驗證。
- 與全部既有卡片及 Kubai 兩帳本查重；本日5則與新 Kubai／wibus ID無交集。歷史 pending 本次零重試，22則原有待核對來源保留；共用卡片的當前缺漏已同步。
- 來源彙總、記憶及排程保持唯讀；收錄證據保存在卡片目錄，來源 SHA、決策、點讚／收藏標記與未完成隊列保存在 JSON 台帳。

## 2026-12-05：saved-source 增量與有界補查

- 唯讀重算126份來源SHA：只新增 `X-2026-12-05.md`，原125份未變、無刪除，12個新URL與4則雙來源。已讀最新ad-hoc final，另向前找到automation x heartbeat turn `01a24504-c7e0-75c3-a8cd-e5a22088b873`，確認likes49／bookmarks31、兩頁跨舊邊界、無cap；不等同完整X匯出。
- 新增 [Stringers風格庫](../cases/stringers-style-gallery-specimen-copy/case.md) 與 [技能教學卡片導覽](../cases/design-skill-guide-category-progress-cards/case.md)，兩段官方影片各實看四張取樣，保留各三張設計區。Stringers由作者全文及公開入口回覆支持product；教學示範為concept，不因未操作而分類。
- Rex兩則轉述與官方發布帖全文可讀，官網公開下載頁HTTP200；發布影片兩尺寸皆403、blackanger單圖403，保留媒體pending，不據文字推定跨裝置操作。Greg長文僅title／preview，直接article轉登入，保留全文及文章內素材pending。
- Juice發布帖 `2128907172826288167`（原始「点赞、收藏」）與Ding `2128910723875287473`（原始「点赞」）已依指定側線[既有卡](../cases/juice-prompt-starters-loading/case.md)整合，同一canonical原帖，不另建卡。側線保留約12.5／13.5秒輸入區與18.5秒等待的三張畫面；本支先前403保留在歷史，不再當成當前媒體缺漏。現行missing依卡片：未操作產品、未證實類型按鈕／送出行為及結果／錯誤恢復；不採信model benchmark。Airband、VISUALOS 及 006／021 的核對結果記於枯白來源追蹤檔。
- 其餘5則不收錄：本地Agent設定指示、開發環境求助、協議工程討論、目錄組織解讀與fframes宣傳。fframes唯一影片實看四張取樣，為品牌／效能／工程示意，無具體產品操作流程，不把效能宣稱當成驗證。
- 歷史FreeCAD與best-cad各一次原文及逐張官方附圖重試：FreeCAD第二圖恢復，為README中的聊天與模型；第一圖仍403，best-cad三圖皆403，兩則維持pending。未重試其他歷史候選。
- 只改X兩帳與兩個新卡目錄；未操作Git、KB、記憶、排程、Kledger或patterns。無應用功能變更，使用來源SHA、帳本與素材／連結驗證；未新增原片、完整提示詞或模擬憑證。完整分工報告見 `/tmp/dec05-saved-report.json`。

## 2026-12-04：saved-source 分工檢查

- 全部 125 份來源唯讀重算 SHA-256：僅新增 `X-2026-12-04.md`，原 124 份未變、無刪除；13 個新 status ID 均核對官方來源，不以摘要替代原文。
- live `read_thread` 最新 final（turn `01a23fd6-d63f-72d1-b76e-6c94d0c6ba15`）：13 新增、1 則雙來源，Chrome／X 正常；兩頁跨 Dec3 成功邊界、無 cap，不等同完整 X 匯出。
- 新增 7 張卡、21 張裁圖；其中 5 則當日來源、1 則 Chromium 官方引用上下文、1 則歷史工業插件。所有新卡明示公開示範與未實測邊界；每段影片實看 4 張取樣，並未逐秒觀看全片。無新增原片或完整提示詞。
- 當日另外 3 則不收錄：工程流程圖、CAD 輸出圖與模型觀點未展示可借鑑的產品操作。5 則 pending：FreeCAD／best-cad 圖片部分 403、HTML-in-Canvas 轉述正文截短、Addy 文章僅 title／preview、Forma 另一帖作者刪帖；不能將缺漏當作沒有設計價值。
- 歷史有界重試 2 則：工業插件 `2128002315445837986` 影片已恢復，轉收錄；Baocut `2128196006265164000` 影片可讀但為教學圖解，syndication 仍只提供截短正文與 NoteTweet ID，保留全文缺漏及 pending。保留原失敗證據。
- Chromium 原帖 `2128494879529394356` 是 `2128563226766115002` 的引用上下文，非獨立新增點讚；已核對官方原文及影片。已核對素材不會解除轉述全文缺漏。
- canonical、同產品流程及 K 兩帳本查重無重疊；與主線指定 Simple3D／Prompt／Icons／Ian ID 無交集。只寫 X 兩帳、新卡／素材／evidence；未動 Git、KB、Kledger、patterns、排程或記憶。內容維護無應用功能變更，Playwright 不適用。

- [Hindsight 更新展示：以章節進度串接功能示例](../cases/hindsight-release-chapter-visual-examples/case.md)
- [HeyPCB 展示：Agent 步驟清單與工程畫布並排](../cases/heypcb-agent-step-ledger-canvas/case.md)
- [設計詞彙圖解：分類、具體示例與需求句並列](../cases/design-vocabulary-category-example-request/case.md)
- [Forma 展示：語意選擇器、模型與匯出結果對照](../cases/forma-semantic-selector-model-preview/case.md)
- [Editroom 展示：多軌素材與具名游標保留剪輯脈絡](../cases/editroom-agent-cursor-multitrack-context/case.md)
- [HTML-in-Canvas 示範：將輸入狀態與繪製事件並排](../cases/html-in-canvas-live-paint-event-inspector/case.md)
- [工業 Agent 插件：連接、案例與客戶端同步分區](../cases/industrial-agent-connect-examples-client-sync/case.md)

## 2026-12-01：saved-source 分工檢查

- 全部122份唯讀SHA比對：只新增 `X-2026-12-01.md`，原121份未變、無刪除；24個URL已初篩。
- live `read_thread` 最新完成turn `01a23064-d709-7253-974f-87180e855de5`：Chrome恢復，新增24則（5則雙來源），兩頁無cap，跨Nov29成功邊界；不代表完整X歷史。
- 六則非Kubai增量與一則歷史pending完成收錄，共新增七張卡、18張去識別化圖片；10段影片各檢視四張取樣，未保存原始影片。Mika兩張宣傳靜態圖403，保留缺漏；未安裝或執行產品。
- 兩則有界歷史重試：Lumimax引用比較影片已核對，轉收錄；Cumora原帖只連官方倉庫，當前README不證明收藏時期版本，維持pending。未重探刪帖／停權。
- Kubai `2127454896228364693`、`2127034023092605166` 已整合：氣泡新卡與026既有卡來源皆完成；`open_card_gaps` 已依實際卡片重建並同步003／006修訂。
- 未改patterns、Kubai、Git、KB、記憶或排程；內容維護無應用功能變更，Playwright不適用。

- [Agent 職位名冊：用角色職責與模型標籤輔助點名](../cases/agent-role-roster-mention-picker/case.md)
- [Glisse：以背景透視與實色動作維持玻璃元件層級](../cases/glisse-translucent-component-hierarchy/case.md)
- [Mika：把技能整理、學會確認與記憶開關分開](../cases/mika-learning-feedback-memory-controls/case.md)
- [iOS 介面詞彙示範：用元件名稱加觸發描述需求](../cases/ios-layout-vocabulary-behavior-examples/case.md)
- [Oil UI 動效示範：用原位確認與側邊購物袋串接操作](../cases/oil-motion-feedback-continuous-cart/case.md)
- [Amark：在 Agent 旁編輯文件，將選區與快捷動作留在內容側](../cases/amark-agent-editor-selection-context/case.md)
- [Lumimax：用來源欄與行內引用支撐跨文件比較](../cases/lumimax-cross-document-citation-comparison/case.md)

## 2026-11-30：saved-source 分工檢查

- 唯讀重算全部 121 份來源 SHA：只新增 `X-2026-11-30.md`，原120份未修改、無刪除。live 上游最新 turn 回報 Chrome 插件未連線，未掃描點讚／收藏；新增未知，保留 Nov29 成功邊界，不能記為沒有更新。
- 歷史 `2106255245861167371` 原文與官方影片已核對，檢視四張取樣、保留三張去識別化影格，合併[Alma 既有同流程卡](../cases/alma-mobile-agent-native-remote-views/case.md)。已解除素材留存與同流程整合缺漏；未操作 App，互動驗證缺漏保留於卡片。
- 另兩則各一次有界重試：Cumora `2089329138406760639` 原帖仍只提供開源連結，缺歷史版本；文章 `2124087160907403401` 仍只有標題／preview，缺全文。兩則維持 pending，其餘未重試。
- 297 候選、188 收錄／合併、97 排除、12 pending、158 引用卡；新增零張，補充一張，保留三張圖片。canonical 與產品流程已對照 X、Kubai 兩帳本，無新增共用來源需交接。未改 patterns、Kubai、Git、KB、記憶或排程，無新增原始影片。此為內容與素材維護，無應用功能變更。

## 2026-11-29：saved-source 分工檢查

- 唯讀比對全部 120 份來源 SHA-256：僅新增 `X-2026-11-29.md`（7 個唯一 URL）；原 119 份未變，無刪除。live `read_thread` 已讀到 Nov29 上游 final：兩列表跨過舊邊界、無 cap、Chrome／X 正常；不代表完整 X 歷史。
- 新增 [Captae：以下載佇列與階段詳情區分讀取、傳輸和入庫](../cases/captae-download-queue-stage-inspector/case.md)。核對官方完整原帖、逐張檢視五張原圖與官方 v0.3.0 發布，留存兩張相關原圖；未安裝或實測。
- Topinspo `2126496619701108743` 及直接回覆 `2126496623559872554` 已核對官方原文、作者與時間；新影片實際檢視六張取樣、保留五張去除完整提示詞／示例密鑰字串的裁圖，已補入既有 [同流程卡](../cases/ian-design-terminology-comparison/case.md)。兩個 ID 分別保留「点赞、收藏」「点赞」，不另建卡。Kubai `2126884429918503170` 也已補入原始「点赞」來源，對應[預約付款新卡](../cases/kubai-scheduled-payment-accordion-continuity/case.md)；主線已核對完整原文與附片，四張影格保留身份去識別化。
- 其餘三則增量摘要是開發模型分工、基礎設施費用與成本觀點，未見具體介面做法，不公開私人收藏摘要。
- 有界重試三則文章：`2055980925452968351`、`2124087160907403401`、`2088831092379775198`。官方 SSR 仍只有 ArticleEntity 標題／preview，直接文章 HTTP 200 為通用殼，維持 pending；其餘歷史刪帖／停權證據保留。
- 今日共新增兩張卡片、補充一張既有卡；四則候選完成來源決策。帳本合計 297 候選、187 收錄／合併、97 排除、13 pending、158 引用卡。Captae 對應等待與進度回饋、Topinspo 補充對應視覺減法；已補入對應模式並更新支持卡片與證據邊界。
- 來源台帳、模式與卡片已整合；只修改本次收錄範圍，未修改 KB、記憶或排程，未新增原始影片。

## 2026-11-28：增量與一次性歷史補查

- 全部 119 份來源 SHA 已比對，只有 `X-2026-11-28.md` 新增（8 URL）；Nov27 的 15 則增量未變。上游今日正常、跨過舊邊界且無 cap，不代表完整 X 歷史。
- 今日新增：[rikyu-logo-construction-result-preview](../cases/rikyu-logo-construction-result-preview/case.md)、[opengame-template-gallery-persistent-composer](../cases/opengame-template-gallery-persistent-composer/case.md)、[animation-recreation-frame-comparison-method](../cases/animation-recreation-frame-comparison-method/case.md)。shadcn 原帖合併既有 UI SDK canonical 來源，保留當日「点赞、收藏」原始標記。
- 主線歷史補查：Codexsplit（Aug12 點讚）已建卡；Ailu（Aug17 點讚、收藏）文章僅預覽，保留 pending。
- 歷史 12 pending 全部有界重試：6 刪帖、1 停權、2 文章全文缺漏、Cumora 歷史版本缺漏、Alma 取樣已核對、待去識別化素材與同流程卡整合、Lumimax 跨文件引用影片未核對。後兩者部分素材已恢復，不能沿用舊 403 結論。加上 Ailu 共 13 pending。
- Codexsplit 已補入[等待與進度回饋模式](../patterns/waiting-feedback.md)，更新支持卡片數與驗證邊界。四張新卡的 12 張圖片完成獨立視覺複核，修正帳號遮蔽與圖說方位；來源知識庫、記憶與排程未修改。

## 設計卡片

| 卡片 | 標籤 |
| --- | --- |
| [21st 元件探索：由分類網格進入聚焦預覽與提示詞複用](../cases/21st-component-discovery-preview-prompt/case.md) | search, content-editing |
| [Agent 通知需求：依嚴重程度升級觸達方式](../cases/agent-notification-severity-routing/case.md) | feedback |
| [Agent 工作區：依主要操作者配置中央內容](../cases/agent-primary-vs-editor-primary-workspace/case.md) | ai-chat, content-editing |
| [高危操作確認：穩定按鈕語義並明示執行風險](../cases/agent-risk-confirmation-button-semantics/case.md) | permissions, feedback, visual |
| [Agent 職位名冊：用角色職責與模型標籤輔助點名](../cases/agent-role-roster-mention-picker/case.md) | ai-chat, navigation |
| [Agent 工具呼叫：把動作、耗時與子任務結果放回對話](../cases/agent-toolcall-inline-status-rendering/case.md) | ai-chat, feedback |
| [AI 介面文案：把說明限制在完成任務所需的資訊](../cases/agent-ui-copy-essential-information/case.md) | content-editing, visual |
| [AlignUI 帳戶設定：分組摺疊並保留每組完成狀態](../cases/alignui-account-setup-progressive-sections/case.md) | onboarding, forms |
| [Alma widget：把生成結果變成對話內可操作的樹狀圖](../cases/alma-inline-interactive-tree-widget/case.md) | ai-chat, data-display, feedback |
| [Alma 手機 Agent：在原生對話與遠端終端之間切換](../cases/alma-mobile-agent-native-remote-views/case.md) | navigation, ai-chat, content-editing |
| [Amark：在 Agent 旁編輯文件，將選區與快捷動作留在內容側](../cases/amark-agent-editor-selection-context/case.md) | content-editing, ai-chat |
| [Andreas 工具列 Tooltip 比較：首次等待，組內切換立即接續](../cases/andreas-tooltip-group-instant-switch/case.md) | feedback, navigation, accessibility |
| [AndroMeld：把代理看見與點擊的歷史放進時間軸](../cases/andromeld-action-timeline/case.md) | feedback, ai-chat |
| [動畫還原示範：把位移、文案與進場順序分開檢視](../cases/animation-recreation-frame-comparison-method/case.md) | visual, content-editing |
| [answer-me-with-html：把長篇回答拆成可掃讀的視覺模組](../cases/answer-html-structured-visual-response/case.md) | data-display, ai-chat |
| [App 圖標圖庫：用展示層架、詳情頁與色彩索引串連探索](../cases/app-icon-shelf-detail-color-index/case.md) | search, visual |
| [App shell：固定側欄開關，讓動態分頁自行調整](../cases/app-shell-stable-sidebar-toggle/case.md) | navigation, feedback |
| [狀態圖標分析：以負空間與縮小檢視校正視覺重量](../cases/apple-status-icon-optical-balance-analysis/case.md) | visual, data-display |
| [AR Gallery 示範：模型清單、可旋轉預覽與資產資訊分欄](../cases/ar-gallery-model-roster/case.md) | data-display, navigation |
| [Astryx：以主題變數維持元件一致性，保留組合與覆寫入口](../cases/astryx-theme-component-contract/case.md) | visual, accessibility |
| [卡片到詳情：以並排對照交代共享元素轉場](../cases/awe-card-detail-shared-element-comparison/case.md) | navigation, visual |
| [漸進模糊：讓滾動內容在導航下方逐步退場](../cases/awe-progressive-blur-navigation-boundary/case.md) | visual, navigation, accessibility |
| [Ayoub 四款 SwiftUI 示範：把動效接到操作與物件狀態](../cases/ayoub-four-swiftui-motion-demos/case.md) | visual, feedback, data-display |
| [BaoCut 原型：把 Agent 主入口與專案工具串在同一側欄](../cases/baocut-agent-entry-and-project-context/case.md) | ai-chat, navigation |
| [BaoCut 圖標：先比較語義方向，再以小尺寸及 Dock 校準](../cases/baocut-icon-variant-size-review/case.md) | visual |
| [BaoCut 畫面翻譯：逐塊審查文字並交付可編輯專案](../cases/baocut-screen-text-review-export/case.md) | content-editing, ai-chat, data-display |
| [BaoCut 字幕樣式：先定預覽與選取，再驗收文字位置](../cases/baocut-subtitle-style-preview/case.md) | content-editing, feedback, visual |
| [BaoCut 原型：讓浮水印預覽、屬性與時間範圍相互對照](../cases/baocut-watermark-preview-inspector/case.md) | content-editing, feedback |
| [baoyu-design：將匯入的設計系統帶入本地原型迭代](../cases/baoyu-design-imported-system-local-preview/case.md) | content-editing, visual |
| [baoyu-design：分享角色、原位留言與即時權限變更](../cases/baoyu-design-local-review-sharing/case.md) | collaboration, permissions, content-editing |
| [Beam／Orbs：用邊界光束與帶動詞的球體呈現等待](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md) | feedback, ai-chat |
| [BentoSlides：單檔簡報保留編輯、播放與分享入口](../cases/bentoslides-file-editor-share-entry/case.md) | content-editing, collaboration, navigation |
| [背景 Agent 操作：把工作視窗與使用者前景分開](../cases/bridge-background-agent-separate-cursor/case.md) | ai-chat, feedback |
| [通話預約概念：日期、時段與聯絡資料逐步展開](../cases/call-booking-progressive-slot-picker/case.md) | forms, feedback |
| [Captae：以下載佇列與階段詳情區分讀取、傳輸和入庫](../cases/captae-download-queue-stage-inspector/case.md) | feedback, data-display, navigation |
| [細胞結構原型：模型、細胞器說明與比較入口分區](../cases/cell-architecture-model-exploration/case.md) | data-display, navigation |
| [ChunUI：用元件示例與能力表交代主題和狀態](../cases/chunui-component-demo-catalog/case.md) | data-display, feedback |
| [Cindy artifact 預告：在同一工作區切換文件、設計與動效成果](../cases/cindy-artifact-editor-surface-preview/case.md) | content-editing, ai-chat |
| [Claude artifact：從內容選單安裝成獨立桌面視窗](../cases/claude-artifact-install-as-desktop-app/case.md) | permissions, content-editing, feedback |
| [Claude Design：用有狀態的原型驗證，再以差異交接實作](../cases/claude-design-stateful-prototype-workflow/case.md) | content-editing |
| [Codepilot 宣傳動效：用景深把注意力移到當前狀態](../cases/codepilot-promo-depth-focus/case.md) | visual, feedback |
| [修改方案審查：把改什麼、結果與位置放在同一列](../cases/codex-change-proposal-comparison-table/case.md) | data-display, ai-chat |
| [Codex 內嵌預覽：讓執行結果留在對話脈絡內](../cases/codex-inline-browser-task-preview/case.md) | ai-chat, feedback |
| [Codex 規劃提問：在選項旁直接說明範圍與代價](../cases/codex-planning-choice-question-card/case.md) | ai-chat, forms |
| [Codex 三欄工作區：對話旁保留成果預覽與變更入口](../cases/codex-project-chat-artifact-workspace/case.md) | navigation, ai-chat, data-display |
| [Codexsplit 配置示範：依接入方式分組，區分已儲存、待測試與已連線](../cases/codexsplit-provider-setup-method-groups/case.md) | forms, feedback, permissions |
| [Component Gallery：以元件名稱組織跨系統範例](../cases/component-gallery-named-component-index/case.md) | search, data-display |
| [設計系統檢查：在複合面板中查漏主題色](../cases/component-theme-propagation-review/case.md) | visual |
| [COSS UI 與 HeroUI：以元件目錄對照風格與狀態](../cases/coss-heroui-component-state-gallery/case.md) | data-display, visual |
| [儀表板布局比較：依工作任務選擇資訊骨架](../cases/dashboard-task-layout-comparison/case.md) | data-display |
| [Dashi Taskboard：以狀態欄呈現 Agent 任務](../cases/dashi-taskboard-agent-status-columns/case.md) | data-display, ai-chat |
| [設計方案比較：以共用任務和並排縮圖呈現差異](../cases/design-skill-comparison-shared-scenarios/case.md) | data-display |
| [設計技能教學展示：分類、卡片與章節進度保持同一位置](../cases/design-skill-guide-category-progress-cards/case.md) | data-display, navigation, visual |
| [設計詞彙圖解：分類、具體示例與需求句並列](../cases/design-vocabulary-category-example-request/case.md) | data-display, visual |
| [Designme：用同一決策元件比較三種風格](../cases/designme-shared-specimen-three-styles/case.md) | visual, ai-chat, data-display |
| [dinggao：在分屏工作台試看元件，再選擇複用內容](../cases/dinggao-component-preview-reuse-workbench/case.md) | content-editing, visual, navigation |
| [dinggao 手機 UI 方法：單一主角與核心操作區](../cases/dinggao-mobile-single-hero-state-method/case.md) | visual, ai-chat, feedback |
| [拖曳折疊：以足夠的位移觸發收起](../cases/drag-threshold-collapse/case.md) | navigation |
| [dsh-noema：讓跨會話記憶可在設定頁檢視](../cases/dsh-noema-memory-settings/case.md) | ai-chat |
| [雙 Agent 桌面概念：先選工具，再搜尋模型](../cases/dual-agent-searchable-model-picker/case.md) | forms, ai-chat |
| [Eagle 視覺記憶：以參考證據、反例與人工確認累積設計偏好](../cases/eagle-visual-preference-evidence-loop/case.md) | visual, search, collaboration |
| [EasyColab：在工作區內搜尋並匯入模型](../cases/easycolab-model-import-search-dialog/case.md) | forms, search |
| [可編輯 Artifact：把測試結果與修改意見留在同一文件](../cases/editable-artifact-review-contract/case.md) | collaboration, content-editing |
| [Editroom 展示：多軌素材與具名游標保留剪輯脈絡](../cases/editroom-agent-cursor-multitrack-context/case.md) | content-editing, collaboration |
| [Electronics 101：把可操作電路、原理圖與課程放在同一頁](../cases/electronics-101-circuit-linked-explanations/case.md) | data-display, navigation, feedback |
| [Ember 儀表板：保留資訊結構，減少裝飾與競爭色](../cases/ember-dashboard-visual-subtraction/case.md) | visual, data-display |
| [Evil Buttons：把可試用按鈕、說明與取用命令放在同一卡片](../cases/evilbuttons-live-component-catalog/case.md) | visual, feedback |
| [extract-taste 示範：把來源、設計規格與新場景放在同一畫布](../cases/extract-taste-evidence-specimen-canvas/case.md) | content-editing, visual |
| [Fable 介面示範：以中性卡片與單一亮色統一多種控制項](../cases/fable-lime-ui-state-mosaic/case.md) | visual, feedback |
| [UI 轉 Figma 示例：行動助手與管理首頁分開編排](../cases/figma-ui-output-summary-and-details/case.md) | data-display, ai-chat |
| [Fluid Functionalism：用淡出邊緣提示清單仍可捲動](../cases/fluid-scrollbar-overflow-signifier/case.md) | feedback |
| [Forma 展示：語意選擇器、模型與匯出結果對照](../cases/forma-semantic-selector-model-preview/case.md) | data-display, content-editing |
| [FreeCAD Agent 示範：把文字執行脈絡與模型預覽並置](../cases/freecad-agent-model-preview/case.md) | data-display, ai-chat |
| [浮望示範：讓長篇回答成長時保留對話閱讀區](../cases/fuwang-chat-growing-response-scroll/case.md) | ai-chat, feedback, content-editing |
| [Game-Anything：把排序策略、資源消耗與原因放進同一遊戲畫面](../cases/game-anything-sorting-cost-feedback/case.md) | feedback, data-display |
| [高山花卉網頁示範：全幅插畫、海拔章節與比較表](../cases/gemini-alpine-essay-editorial-hierarchy/case.md) | visual, data-display, navigation |
| [手勢底部面板：讓拖曳、邊界與慣性使用同一套物理感](../cases/gesture-sheet-momentum-rubberband/case.md) | feedback, accessibility |
| [Glisse：以背景透視與實色動作維持玻璃元件層級](../cases/glisse-translucent-component-hierarchy/case.md) | visual, forms |
| [元件工作台：把風格、畫幅與動效播放放在同一預覽](../cases/guizang-component-motion-workbench/case.md) | content-editing, visual, feedback |
| [gzh-design：以整套閱讀元件區分主題，而非只換色](../cases/gzh-design-theme-components-mobile-reading/case.md) | content-editing, data-display |
| [手繪圖標庫：用風格分組與搜尋結果網格探索素材](../cases/handdrawn-icons-search-style-grid/case.md) | search, visual |
| [手寫式 AI 輸出：標註與逐行呈現共用一種筆記語言](../cases/handwritten-streaming-ai-explanation/case.md) | ai-chat |
| [Hark：將對話與持續更新的資料卡並排](../cases/hark-chat-persistent-data-cards/case.md) | ai-chat, data-display |
| [Hermes Desktop Bot Mode：把 Agent 設定變成具名角色](../cases/hermes-desktop-named-bot-profiles/case.md) | ai-chat |
| [HeroUI 主題示範：以固定元件樣本對照風格與明暗](../cases/heroui-theme-shared-specimen-light-dark/case.md) | visual, data-display |
| [HeyPCB 展示：Agent 步驟清單與工程畫布並排](../cases/heypcb-agent-step-ledger-canvas/case.md) | ai-chat, feedback, data-display |
| [Hindsight 更新展示：以章節進度串接功能示例](../cases/hindsight-release-chapter-visual-examples/case.md) | data-display, onboarding |
| [HTML-in-Canvas 示範：將輸入狀態與繪製事件並排](../cases/html-in-canvas-live-paint-event-inspector/case.md) | feedback, accessibility, forms |
| [花叔設計工作流：先取品牌色，再用三個方向澄清需求](../cases/huashu-brand-reference-variants/case.md) | visual |
| [Ian 設計詞彙工具：選詞後切換兩種可見狀態](../cases/ian-design-terminology-comparison/case.md) | data-display, navigation, visual |
| [智慧家居首稿：先分構圖、拆卡片框，再用紅框修材質](../cases/ian-smart-home-first-draft-method/case.md) | visual, data-display, forms |
| [Icônes：以草圖輸入連動相似圖標網格](../cases/icones-sketch-search-result-grid/case.md) | search, forms, data-display |
| [工業 Agent 插件：連接、案例與客戶端同步分區](../cases/industrial-agent-connect-examples-client-sync/case.md) | onboarding, permissions, feedback |
| [iOS 介面詞彙示範：用元件名稱加觸發描述需求](../cases/ios-layout-vocabulary-behavior-examples/case.md) | visual, navigation |
| [iOS 狀態頁示例：以大數值、區間條與明細分級](../cases/ios-status-summary-card-hierarchy/case.md) | data-display |
| [介面配色基礎：收斂彩度、建立色階，再用灰階與對比檢查](../cases/isaac-color-for-designers/case.md) | visual, accessibility, feedback |
| [Juice：從任務提示到多方向成果與尺寸預覽](../cases/juice-prompt-starters-loading/case.md) | ai-chat, forms, feedback |
| [Kami：用字級、間距與淡分隔保留內容層級](../cases/kami-content-first-document-hierarchy/case.md) | data-display, visual |
| [999 小技巧 001：有按壓手感的擬物按鈕](../cases/kubai-999-001-tactile-buttons/case.md) | feedback, visual |
| [遞進圓角與連續曲率：先理順嵌套，再修飾輪廓](../cases/kubai-999-004-nested-continuous-corners/case.md) | visual, forms |
| [書頁式卡片：沿左側逐層翻開，保留原本占位](../cases/kubai-999-006-book-card/case.md) | visual, feedback, accessibility |
| [響應式 Wiki：桌面分區捲動，手機保留章節入口](../cases/kubai-999-008-responsive-wiki/case.md) | navigation, data-display |
| [枯白 009：依資訊、風險與任務長度選擇浮層](../cases/kubai-999-009-overlay-selection/case.md) | feedback, forms, data-display |
| [999 小技巧 010：分層建立液態玻璃材質](../cases/kubai-999-010-liquid-glass/case.md) | visual, accessibility |
| [枯白 012：讓訊息材質與對話動效使用同一套語言](../cases/kubai-999-012-message-bubble/case.md) | ai-chat, visual |
| [枯白 015：用共享元素連接操作前後的介面狀態](../cases/kubai-999-015-continuity/case.md) | navigation, visual, search, data-display |
| [枯白 016：依觸發來源與是否需後續處理區分 Toast 與 Notification](../cases/kubai-999-016-toast-vs-notification/case.md) | feedback, navigation, accessibility, visual |
| [枯白 017：依任務選 Spinner、Skeleton、Progress 與樂觀更新](../cases/kubai-999-017-waiting-states/case.md) | feedback, data-display, accessibility |
| [枯白 026：浮層先避邊、再限高，保留內容與操作入口](../cases/kubai-999-026-overlay-collision-avoidance/case.md) | navigation, feedback, accessibility |
| [Kubai 圖標作品展示與工程檔贈送](../cases/kubai-icon-asset-release/case.md) | visual |
| [Kubai Icons 的圖標庫與風格一致生成工作流](../cases/kubai-icons-generation-workflow/case.md) | visual, content-editing |
| [設計系統分層：從色彩變數一路維護到語義決策](../cases/kubai-layered-design-system/case.md) | visual, content-editing |
| [雜誌式教程索引：先看設計，再取用指令](../cases/kubai-magazine-design-notes/case.md) | navigation, data-display, ai-chat |
| [預約付款概念：在同一卡片展開排程、日期與重複設定](../cases/kubai-scheduled-payment-accordion-continuity/case.md) | forms, visual, feedback |
| [慢放 UI 微回饋：讓形變對應操作與結果](../cases/kubai-slowed-ui-microfeedback/case.md) | feedback, visual |
| [Kuse：在網站生成入口提供模板與風格選擇](../cases/kuse-website-template-style-choice/case.md) | onboarding |
| [先改布局再補提示：把介面減法變成審稿規則](../cases/layout-before-helper-copy/case.md) | visual, navigation |
| [側欄學習慣用寬度：吸附後仍可停留解鎖微調](../cases/lencx-sidebar-learned-width-snap/case.md) | navigation, feedback, accessibility |
| [UI Design 5.0／4.0：用獨立樣本格分開材質、讀值與機械意象](../cases/levi-ui-optical-mechanical-specimen-gallery/case.md) | visual, data-display, feedback |
| [Liquid Gooey：以黏合與分離交代控制項的展開](../cases/liquid-gooey-detached-control-motion/case.md) | visual, feedback |
| [Live Activity 概念：在固定小區域內持續更新狀態](../cases/live-activity-stable-micro-status/case.md) | feedback, data-display, visual |
| [llm_wiki：在聊天輸入處選擇檔案與技能並回看引用](../cases/llm-wiki-file-skill-chat-context/case.md) | ai-chat, navigation |
| [LoopX：把跨 Goal 注意事項、任務與執行診斷分層](../cases/loopx-global-attention-goal-task-context/case.md) | ai-chat, feedback, navigation |
| [Lumimax：用來源欄與行內引用支撐跨文件比較](../cases/lumimax-cross-document-citation-comparison/case.md) | data-display, ai-chat |
| [Lumina 概念：用模式切換與剖面滑桿探索生物構造](../cases/lumina-creature-anatomy-cross-section/case.md) | data-display, forms |
| [Magazine Layout：以寬度滑桿對照區域重排與 CSS](../cases/magazine-responsive-layout-breakpoint-preview/case.md) | visual, data-display |
| [郵件原文與翻譯切換：保留閱讀區與頂部操作脈絡](../cases/mail-original-translation-switch/case.md) | content-editing, feedback, visual |
| [麥田：把單期表現、平台趨勢與發布日曆分層呈現](../cases/maitian-cross-platform-dashboard-calendar/case.md) | data-display, navigation, content-editing |
| [Matteo 的流體訊息氣泡：短訊息合併、展開與重新聚合](../cases/matteo-fluid-expandable-message-bubbles/case.md) | visual, data-display, feedback |
| [Mika：把技能整理、學會確認與記憶開關分開](../cases/mika-learning-feedback-memory-controls/case.md) | feedback, ai-chat, permissions |
| [行動測試示範：以裝置與語言標籤並列差異](../cases/mobile-agent-testers-device-language-comparison/case.md) | data-display, accessibility |
| [Mono Charts：在每張圖卡中保留指標、圖例與複製入口](../cases/mono-charts-contextual-chart-gallery/case.md) | data-display |
| [Morphicons：在同一預覽位置比較圖標變形與彈性](../cases/morphicons-icon-transition-playground/case.md) | feedback, visual |
| [Motion 術語短片：情境、名稱與示例同屏對照](../cases/motion-taxonomy-labeled-examples/case.md) | data-display, visual |
| [動效詞彙表：把感覺轉成可指定的行為](../cases/motion-vocabulary-actionable-brief/case.md) | visual |
| [幕境 MuJing：字幕列表原位練習並回放對應片段](../cases/mujing-contextual-subtitle-practice/case.md) | content-editing, data-display, navigation |
| [Muse Charm 概念硬體：以輕觸啟動對話](../cases/muse-charm-touch-conversation-entry/case.md) | onboarding |
| [Nowdex 異常狀態：把問題、修復與回報入口放在同一條路徑](../cases/nowdex-error-recovery-next-action/case.md) | feedback, forms |
| [Oil UI 動效示範：用原位確認與側邊購物袋串接操作](../cases/oil-motion-feedback-continuous-cart/case.md) | feedback, visual |
| [OJO 展示：把團隊能力、需求稿與裝置預覽接成流程](../cases/ojo-agent-team-to-canvas-prototype/case.md) | ai-chat, content-editing |
| [OMNICAD：幾何重播同時呈現實體數與進度](../cases/omnicad-geometry-replay-progress/case.md) | feedback, data-display |
| [一鍵發：以來源、目的地與執行區組織跨平台搬運](../cases/one-click-post-source-destination-transfer/case.md) | content-editing, forms, feedback |
| [Open Design：把團隊與 Agent 放進同一共享畫布](../cases/open-design-shared-agent-canvas/case.md) | collaboration |
| [OpenBot：把每日摘要分成總數、時軸與待處理動作](../cases/openbot-daily-brief-action-summary/case.md) | ai-chat, data-display, feedback |
| [OpenGame 示範：瀏覽遊戲模板時保留生成輸入區](../cases/opengame-template-gallery-persistent-composer/case.md) | search, ai-chat, content-editing |
| [OpenMotion：從模板預覽銜接到可編輯時間軸](../cases/openmotion-template-preview-studio/case.md) | content-editing, search, navigation |
| [OpenWiki：先決定保存，再交給系統整理](../cases/openwiki-clipboard-save/case.md) | content-editing |
| [Palmier Pro：讓 Agent 與人共用可檢查的剪輯時間線](../cases/palmier-agent-editable-timeline/case.md) | content-editing, ai-chat, data-display |
| [Paper：用任務決定電子紙頁面的資訊層級](../cases/paper-task-shaped-epaper-pages/case.md) | data-display, ai-chat |
| [個人站工作流：先確認 DESIGN.md，再以頁面差異逐項修正](../cases/personal-site-design-brief-before-code/case.md) | visual |
| [pi Generative UI：逐步呈現資料卡，再補入圖表與表格](../cases/pi-generative-ui-progressive-widget-render/case.md) | feedback, data-display |
| [野餐介面宣傳：讓平面清單變成連續的微縮場景](../cases/picnic-ui-to-miniature-scene/case.md) | visual, data-display |
| [作品集概念：以黑白留白與產品截圖建立作品敘事](../cases/portfolio-monochrome-product-proof-layout/case.md) | visual, data-display |
| [作品集還原示範：大字介紹與專案縮圖分段呈現](../cases/portfolio-preview-project-grid/case.md) | navigation, visual |
| [Ports 選單列：以連接埠為索引並列程序與資源狀態](../cases/ports-menubar-process-identity/case.md) | data-display, navigation |
| [稜鏡式顏色選擇器：讓操作幾何、色碼與數值同步](../cases/prism-color-picker-variants/case.md) | forms, visual, feedback |
| [QCam：把提詞稿與即時播放控制疊在相機上方](../cases/qcam-teleprompter-script-controls/case.md) | content-editing, feedback, navigation |
| [Ramka：大圖與縮圖列共用目前圖片脈絡](../cases/ramka-lightbox-image-context/case.md) | navigation, data-display |
| [Rare UI 參考工作流：以相同使用情境約束動效](../cases/rare-ui-scenario-motion-reference/case.md) | visual |
| [Raycast：以 Enter 與 Command K 區分主動作與更多操作](../cases/raycast-command-primary-secondary/case.md) | navigation, accessibility, ai-chat |
| [README 重整：先修資訊順序，再補視覺素材](../cases/readme-information-order-audit/case.md) | data-display |
| [參考圖還原：先拆結構與資產，再校準畫布和視窗](../cases/reference-ui-structure-asset-calibration/case.md) | visual, content-editing |
| [Rikyū：在同一畫布對照 Logo 構造與成品](../cases/rikyu-logo-construction-result-preview/case.md) | visual, content-editing |
| [Ryugi 共頁審查：文件內提問、旁開設計與人手驗收](../cases/ryugi-shared-document-review/case.md) | collaboration, content-editing, ai-chat |
| [情境詞彙遊戲：在生活插圖中高亮物件並逐題回想](../cases/scene-vocabulary-highlight-and-recall/case.md) | forms, feedback, data-display |
| [ScreenKite：從檔案管理員拖素材到時間線，再在預覽調整](../cases/screenkite-drop-assets-into-timeline/case.md) | content-editing, feedback |
| [SEESAW 參考工作流：說清楚借鑑哪一部分](../cases/seesaw-reference-selection-brief/case.md) | visual |
| [shadcn/ui 示範：用同一元件語言容納流程畫布與車隊地圖](../cases/shadcn-workflow-and-fleet-layouts/case.md) | data-display, navigation |
| [分享日子：從模板清單回到大圖預覽再分享](../cases/share-days-card-template-preview/case.md) | content-editing |
| [Siri AI 示範：在卡片網格上方顯示帶脈絡的回答](../cases/siri-contextual-card-editing/case.md) | ai-chat, content-editing |
| [Soft Skeuo：以單一意象與克制材質建立圖標系列](../cases/soft-skeuo-single-metaphor-icons/case.md) | visual |
| [輕擬物圖標：用機窗輪廓框住單一場景](../cases/soft-skeuomorphic-airplane-window-icon/case.md) | visual |
| [Spatial 畫布：內容聚焦與卡片總覽切換](../cases/spatial-canvas-focus-overview/case.md) | navigation |
| [圖標側欄探索：懸停標籤與液滴裝飾](../cases/splash-icon-rail-hover/case.md) | visual |
| [Stageshow：用小型狀態變化讓 Bento 介面示意圖活起來](../cases/stageshow-live-faux-ui-bento/case.md) | visual, feedback |
| [StoryComet：孩子的閱讀獎勵與家長的進度入口](../cases/storycomet-child-parent-learning-loop/case.md) | onboarding |
| [Stringers：從風格卡瀏覽到四屏規範對照](../cases/stringers-style-gallery-specimen-copy/case.md) | search, visual, content-editing |
| [Today 任務介面：以並排手機畫面比較資訊層次](../cases/swiftui-today-layout-comparison/case.md) | data-display, visual |
| [Taste Skill 文字方法：把佈局探索、動態與密度分開調整](../cases/taste-skill-design-parameter-boundaries/case.md) | visual, content-editing |
| [tldraw：在同一畫布以分鏡組織數學解說](../cases/tldraw-storyboard-math-explanation/case.md) | data-display, content-editing |
| [Transitions.dev：讓按鈕、選單與折疊面板保持狀態連續](../cases/transitions-dev-state-preserving-components/case.md) | feedback, visual |
| [Trip Dates：起訖摘要、跨週色帶與晚數捷徑](../cases/trip-date-range-presets/case.md) | forms |
| [UI 元件工程圖：把尺寸、槽位與分層放在一張規格表](../cases/ui-component-dimensional-sheet/case.md) | data-display, collaboration |
| [UI 模式詞典：先看可動範例，再用名稱描述需求](../cases/ui-pattern-dictionary-named-requests/case.md) | search |
| [頁面修整順序：結構、視覺，再補互動狀態](../cases/ui-visual-refinement-sequence/case.md) | visual |
| [Ultramock：在畫布附近調整截圖的展示場景](../cases/ultramock-screenshot-scene-editor/case.md) | content-editing, visual |
| [網址分析首屏：用單一輸入與報告預覽交代服務結果](../cases/url-audit-hero-input-output-preview/case.md) | forms, data-display |
| [UI／UX 術語清單：把說不清的效果換成可執行、可檢查的要求](../cases/vane-ui-ux-terminology/case.md) | visual, feedback, accessibility, ai-chat |
| [Vercel UI SDK：把彈層、選取與鍵盤行為組合成元件](../cases/vercel-ui-sdk-composable-interaction-behaviors/case.md) | accessibility, forms, ai-chat |
| [Vibe Coding 視覺詞典：用前後狀態圖描述等待、恢復與動效邊界](../cases/vibe-coding-dictionary-state-motion-examples/case.md) | feedback, visual, accessibility |
| [VISIØ 引導：功能輪播上方敘事，登入入口維持原位](../cases/visio-onboarding-feature-auth-carousel/case.md) | onboarding, navigation, visual |
| [視覺樣式檢視器：選取頁面元素後產生可交接的修改描述](../cases/visual-style-inspector-prompt-handoff/case.md) | content-editing, ai-chat |
| [VoiceKey 改稿：用摘要卡與清單—詳情分區整理語音記錄](../cases/voicekey-summary-history-detail-layout/case.md) | data-display, navigation |
| [Webcam 滑翔示範：把身體輸入映射到場景中的飛行方向](../cases/webcam-glider-body-input-feedback/case.md) | feedback, accessibility |
| [公眾號封面：同一張圖兼顧橫幅與正方形裁切](../cases/wechat-cover-multiple-crop-safe-area/case.md) | visual |
| [公眾號排版：生成後先進入可視化預覽](../cases/wechat-format-preview-before-publish/case.md) | content-editing |
| [X 情境化按讚：把節慶回饋留在既有動作上](../cases/x-contextual-rocket-like/case.md) | feedback, visual |
| [小伴：從陪伴角色切換到單張圖像教學卡](../cases/xiaoban-companion-learning-cards/case.md) | ai-chat, content-editing, feedback |

## 待補素材與全文

卡片收錄不代表全部互動驗證；以下缺漏同步目前卡片YAML。

| 卡片 | 待補內容 |
| --- | --- |
| [21st 元件探索：由分類網格進入聚焦預覽與提示詞複用](../cases/21st-component-discovery-preview-prompt/case.md) | 複用驗證：未執行 Copy prompt 或測試生成程式 |
| [Agent 通知需求：依嚴重程度升級觸達方式](../cases/agent-notification-severity-routing/case.md) | images: 原帖沒有附帶介面圖片或影片，本文保留文字方法或需求觀察 |
| [Agent 工作區：依主要操作者配置中央內容](../cases/agent-primary-vs-editor-primary-workspace/case.md) | usability: 未做兩種配置的任務比較 |
| [Agent 職位名冊：用角色職責與模型標籤輔助點名](../cases/agent-role-roster-mention-picker/case.md) | product: 未確認正式產品名稱或上線狀態；runtime: 未驗證 @ 選擇、跨 Agent 調度或只讀限制 |
| [AI 介面文案：把說明限制在完成任務所需的資訊](../cases/agent-ui-copy-essential-information/case.md) | images：原貼文無圖片或示範介面；成效：未提供文案前後對照或測試 |
| [Alma widget：把生成結果變成對話內可操作的樹狀圖](../cases/alma-inline-interactive-tree-widget/case.md) | 互動驗證：僅核對作者公開影片，未執行產品或驗證功能正確性 |
| [Alma 手機 Agent：在原生對話與遠端終端之間切換](../cases/alma-mobile-agent-native-remote-views/case.md) | 互動驗證：僅觀察作者影片；未操作 App、測試連線切換、端到端加密、圖片傳輸或實際發送指令 |
| [Amark：在 Agent 旁編輯文件，將選區與快捷動作留在內容側](../cases/amark-agent-editor-selection-context/case.md) | runtime: 未執行引用、改寫、同步或撤銷；claim: 作者附圖宣稱同步不打架，未驗證同步正確性 |
| [Andreas 工具列 Tooltip 比較：首次等待，組內切換立即接續](../cases/andreas-tooltip-group-instant-switch/case.md) | verification: 僅觀察作者 Before／After 示範，未操作互動版本或量測實際延時；鍵盤、觸控、離組重置及水平捲動未驗證 |
| [動畫還原示範：把位移、文案與進場順序分開檢視](../cases/animation-recreation-frame-comparison-method/case.md) | 原片對照：未提供參考原片及誤差資料，無法核驗還原精度；互動驗證：未執行作者方法或驗證實際時長／曲線 |
| [App 圖標圖庫：用展示層架、詳情頁與色彩索引串連探索](../cases/app-icon-shelf-detail-color-index/case.md) | 來源識別：圖庫品牌未由原文確認；素材授權未核對 |
| [App shell：固定側欄開關，讓動態分頁自行調整](../cases/app-shell-stable-sidebar-toggle/case.md) | 互動驗證：僅核對作者公開示範，未操作元件、測試鍵盤／窄視窗或量測動畫參數；未確認正式發布 |
| [狀態圖標分析：以負空間與縮小檢視校正視覺重量](../cases/apple-status-icon-optical-balance-analysis/case.md) | 官方設計證據：文章為作者重繪與分析，未確認 Apple 原稿或上線產品；文章素材：08、14、17 號來源下載回應 404；本卡所引六圖皆已取得並檢視 |
| [AR Gallery 示範：模型清單、可旋轉預覽與資產資訊分欄](../cases/ar-gallery-model-roster/case.md) | runtime: 僅核對錄影，未實測模型載入與 iPhone AR |
| [卡片到詳情：以並排對照交代共享元素轉場](../cases/awe-card-detail-shared-element-comparison/case.md) | 互動驗證：僅觀察作者6秒教學影片，未執行元件、測試中斷／鍵盤／減少動態或量測時長 |
| [漸進模糊：讓滾動內容在導航下方逐步退場](../cases/awe-progressive-blur-navigation-boundary/case.md) | 互動驗證：僅觀察作者8秒影片，未測效能、CSS實作、讀屏／鍵盤或降級 |
| [Ayoub 四款 SwiftUI 示範：把動效接到操作與物件狀態](../cases/ayoub-four-swiftui-motion-demos/case.md) | 未操作 SwiftUI build；上架與正式產品狀態未確認；影片未呈現手指與裝置姿態，觸發方式依作者說明；取消、失敗與減少動態效果未展示 |
| [BaoCut 原型：把 Agent 主入口與專案工具串在同一側欄](../cases/baocut-agent-entry-and-project-context/case.md) | implementation: 原帖為原型，CLI 與 API 整合未驗證 |
| [BaoCut 圖標：先比較語義方向，再以小尺寸及 Dock 校準](../cases/baocut-icon-variant-size-review/case.md) | export: 未驗證輸出檔格式與系統實際顯示 |
| [BaoCut 字幕樣式：先定預覽與選取，再驗收文字位置](../cases/baocut-subtitle-style-preview/case.md) | fix-verification: 原帖記錄預覽文字過高的修正要求，未提供本次可驗證的修復測試 |
| [BaoCut 原型：讓浮水印預覽、屬性與時間範圍相互對照](../cases/baocut-watermark-preview-inspector/case.md) | 互動／交付：僅核對作者公開原型與文字，未操作原型或驗證正式匯出 |
| [baoyu-design：將匯入的設計系統帶入本地原型迭代](../cases/baoyu-design-imported-system-local-preview/case.md) | 匯入互動：附圖未展示完整 Design System 匯入與選擇流程；未執行工具 |
| [Beam／Orbs：用邊界光束與帶動詞的球體呈現等待](../cases/beam-orbs-labeled-ai-waiting-feedback/case.md) | lifecycle: 原片未呈現真實任務的觸發、取消、完成與失敗 |
| [背景 Agent 操作：把工作視窗與使用者前景分開](../cases/bridge-background-agent-separate-cursor/case.md) | 行為驗證：僅讀作者文章與公開圖，未測試背景輸入隔離或 App 相容性 |
| [通話預約概念：日期、時段與聯絡資料逐步展開](../cases/call-booking-progressive-slot-picker/case.md) | runtime: 概念動畫未驗證時區、占位衝突與寄信 |
| [Captae：以下載佇列與階段詳情區分讀取、傳輸和入庫](../cases/captae-download-queue-stage-inspector/case.md) | 互動驗證：僅核對作者五張公開展示圖及官方發布，未安裝或測試下載、取消、重試、搜尋與轉檔；圖中數據不代表實測結果 |
| [細胞結構原型：模型、細胞器說明與比較入口分區](../cases/cell-architecture-model-exploration/case.md) | accuracy: 教學精度未核驗，作者亦明說僅前兩個模型完成 |
| [ChunUI：用元件示例與能力表交代主題和狀態](../cases/chunui-component-demo-catalog/case.md) | device: 未安裝 Demo 或驗證真機及訂閱流程 |
| [Cindy artifact 預告：在同一工作區切換文件、設計與動效成果](../cases/cindy-artifact-editor-surface-preview/case.md) | 互動驗證：僅核對官方公開原文及影片取樣，未操作產品或執行程式 |
| [Claude artifact：從內容選單安裝成獨立桌面視窗](../cases/claude-artifact-install-as-desktop-app/case.md) | 互動驗證：僅核對官方 beta 示範；未實際安裝、測試 Windows、連接器、通知、選單列或權限拒絕流程 |
| [Codepilot 宣傳動效：用景深把注意力移到當前狀態](../cases/codepilot-promo-depth-focus/case.md) | motion: 僅實看36秒影片的四張時間取樣，未核對逐幀銜接或無縫循環；interaction: 宣傳合成畫面不證明批准、建置或檔案修改真的執行 |
| [修改方案審查：把改什麼、結果與位置放在同一列](../cases/codex-change-proposal-comparison-table/case.md) | images: 原帖未附表格範例，僅可核對文字建議 |
| [Codex 內嵌預覽：讓執行結果留在對話脈絡內](../cases/codex-inline-browser-task-preview/case.md) | 互動驗證：單張公開截圖，未測試內嵌瀏覽器 |
| [Codex 規劃提問：在選項旁直接說明範圍與代價](../cases/codex-planning-choice-question-card/case.md) | 互動驗證：單張圖未核實複選、鍵盤或跳過後行為 |
| [Codexsplit 配置示範：依接入方式分組，區分已儲存、待測試與已連線](../cases/codexsplit-provider-setup-method-groups/case.md) | verification: 僅核對原帖與影片抽樣，未安裝或實測配置、連線與重啟行為；未核對全片逐段操作 |
| [COSS UI 與 HeroUI：以元件目錄對照風格與狀態](../cases/coss-heroui-component-state-gallery/case.md) | accessibility: 未測鍵盤、螢幕閱讀器與錯誤狀態 |
| [Dashi Taskboard：以狀態欄呈現 Agent 任務](../cases/dashi-taskboard-agent-status-columns/case.md) | runtime: 未驗證狀態同步、拖曳或完成條件 |
| [設計方案比較：以共用任務和並排縮圖呈現差異](../cases/design-skill-comparison-shared-scenarios/case.md) | 評測重現：未執行原作者測試或取得完整提示與環境 |
| [設計技能教學展示：分類、卡片與章節進度保持同一位置](../cases/design-skill-guide-category-progress-cards/case.md) | release: 原帖展示作者製作的技能介紹影片，未提供此教學介面的可操作發布證據；interaction: 未驗證卡片切換、分類導覽或鍵盤操作；不是 Google 產品操作驗收 |
| [設計詞彙圖解：分類、具體示例與需求句並列](../cases/design-vocabulary-category-example-request/case.md) | runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [Designme：用同一決策元件比較三種風格](../cases/designme-shared-specimen-three-styles/case.md) | 視覺素材：官方頁文字可讀，未取得本地介面截圖或核對動畫；互動驗證：未操作風格切換、同步回答、CLI 或元件程式 |
| [dinggao：在分屏工作台試看元件，再選擇複用內容](../cases/dinggao-component-preview-reuse-workbench/case.md) | verification: 未操作線上工作台、複製、付費解鎖或生成結果；影片未呈現游標與輸入事件，不能確認拖動觸發、阻尼參數或實測幀率 |
| [dinggao 手機 UI 方法：單一主角與核心操作區](../cases/dinggao-mobile-single-hero-state-method/case.md) | 互動素材：文章四段影片未核對；靜態預覽不證明搓盤、抬針或跨屏狀態聯動；方法重現：未執行生成、去背、瀏覽器檢查或效能量測 |
| [雙 Agent 桌面概念：先選工具，再搜尋模型](../cases/dual-agent-searchable-model-picker/case.md) | runtime: 原帖為預告，未驗證搜尋、切換與相容性 |
| [EasyColab：在工作區內搜尋並匯入模型](../cases/easycolab-model-import-search-dialog/case.md) | verification: 未執行登入、模型下載、Token 儲存或跨平台驗收 |
| [可編輯 Artifact：把測試結果與修改意見留在同一文件](../cases/editable-artifact-review-contract/case.md) | images: 原帖未附介面圖片；只能核實文字中的欄位與評註構想 |
| [Editroom 展示：多軌素材與具名游標保留剪輯脈絡](../cases/editroom-agent-cursor-multitrack-context/case.md) | version-match: 當前官方公開提供證據不代表示範影片與現行版本相同；runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [Electronics 101：把可操作電路、原理圖與課程放在同一頁](../cases/electronics-101-circuit-linked-explanations/case.md) | 互動驗證：僅核對官方公開原文及影片取樣，未操作產品或執行程式 |
| [extract-taste 示範：把來源、設計規格與新場景放在同一畫布](../cases/extract-taste-evidence-specimen-canvas/case.md) | interaction: 僅作者14.805秒示範四張取樣，未執行skill或驗證畫布元件互動；motion: 畫布標註幀率與剪接節奏不等於本次量測，未逐幀驗證還原精度 |
| [Fable 介面示範：以中性卡片與單一亮色統一多種控制項](../cases/fable-lime-ui-state-mosaic/case.md) | prompt: 原帖未提供生成方法或設計規格；runtime: 影片不能證明所有元件已實作可用 |
| [UI 轉 Figma 示例：行動助手與管理首頁分開編排](../cases/figma-ui-output-summary-and-details/case.md) | figma: 未核對原檔圖層、可編輯性或轉換速度 |
| [Forma 展示：語意選擇器、模型與匯出結果對照](../cases/forma-semantic-selector-model-preview/case.md) | runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [FreeCAD Agent 示範：把文字執行脈絡與模型預覽並置](../cases/freecad-agent-model-preview/case.md) | runtime: 僅核對轉述原帖及兩張附圖，未執行FreeCAD或MCP，不能確認指令到模型的因果、正確性及失敗恢復；provenance: 圖片內為freecad-mcp README示例；未核對原始示例版本與拍攝平台，小尺寸文字不可可靠辨識 |
| [浮望示範：讓長篇回答成長時保留對話閱讀區](../cases/fuwang-chat-growing-response-scroll/case.md) | 發布／互動：畫面側欄標示浮望，但原帖未交代正式產品或發布狀態；未操作 App，未核對手動捲動中斷跟隨、鍵盤與減少動態效果 |
| [Game-Anything：把排序策略、資源消耗與原因放進同一遊戲畫面](../cases/game-anything-sorting-cost-feedback/case.md) | interaction: 僅官方README GIF四張影格取樣，未實際遊玩、驗算比較次數或驗證學習成效；version: 現行main素材與收藏帖截圖可能不同版本；不將GIF當成同一回合的完整錄影 |
| [高山花卉網頁示範：全幅插畫、海拔章節與比較表](../cases/gemini-alpine-essay-editorial-hierarchy/case.md) | 互動驗證：僅核對官方公開原文及影片取樣，未操作產品或執行程式 |
| [手勢底部面板：讓拖曳、邊界與慣性使用同一套物理感](../cases/gesture-sheet-momentum-rubberband/case.md) | parameters: 原帖影片未提供速度門檻與彈簧參數 |
| [Glisse：以背景透視與實色動作維持玻璃元件層級](../cases/glisse-translucent-component-hierarchy/case.md) | runtime: 未安裝、測效能、對比或鍵盤 |
| [元件工作台：把風格、畫幅與動效播放放在同一預覽](../cases/guizang-component-motion-workbench/case.md) | 互動驗證：只有作者公開截圖，未操作工作台、驗證參數、匯出或正式發布；不能從截圖推定點陣動畫過程 |
| [gzh-design：以整套閱讀元件區分主題，而非只換色](../cases/gzh-design-theme-components-mobile-reading/case.md) | 平台保真：未實際貼入公眾號編輯器驗證 |
| [Hark：將對話與持續更新的資料卡並排](../cases/hark-chat-persistent-data-cards/case.md) | motion: 原帖僅取得靜態圖，無法核實所稱動效 |
| [HeroUI 主題示範：以固定元件樣本對照風格與明暗](../cases/heroui-theme-shared-specimen-light-dark/case.md) | verification: 未安裝 Skill、未驗證樣式生成與可及性；僅觀察示範 |
| [HeyPCB 展示：Agent 步驟清單與工程畫布並排](../cases/heypcb-agent-step-ledger-canvas/case.md) | version-match: 當前官方公開提供證據不代表示範影片與現行版本相同；runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [Hindsight 更新展示：以章節進度串接功能示例](../cases/hindsight-release-chapter-visual-examples/case.md) | runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [HTML-in-Canvas 示範：將輸入狀態與繪製事件並排](../cases/html-in-canvas-live-paint-event-inspector/case.md) | runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [花叔設計工作流：先取品牌色，再用三個方向澄清需求](../cases/huashu-brand-reference-variants/case.md) | images: 原帖沒有附帶介面圖片或影片，本文保留文字方法或需求觀察 |
| [Ian 設計詞彙工具：選詞後切換兩種可見狀態](../cases/ian-design-terminology-comparison/case.md) | coverage: 未逐一驗證作者所稱首批 50 個示例；未操作複製功能、鍵盤操作與降低動效模式；未驗證與 denotes.dev 的部署關係；Nov28 詞彙：影片取樣只證明可見狀態；未測就地編輯儲存、密鑰查看／複製、鍵盤、降低動效或安全性；未逐項清點作者所稱 85 個詞彙；Dec1 詞彙：僅核對影片取樣，未逐項清點100詞；未測表格凍結、懸停值、字數計算、錄音權限、取消送出、鍵盤或降低動效 |
| [智慧家居首稿：先分構圖、拆卡片框，再用紅框修材質](../cases/ian-smart-home-first-draft-method/case.md) | article-images: 10 張文內圖選看並保存 5 張，其餘 5 張未下載／未實看；interaction: 未執行原型，拖動、折射變化與後續多屏動效未驗證 |
| [Icônes：以草圖輸入連動相似圖標網格](../cases/icones-sketch-search-result-grid/case.md) | 互動驗證：已核對原作與lencx演示，未操作網站、量測延遲／準確率或測試鍵盤／觸控；寶玉轉載影片未另驗 |
| [工業 Agent 插件：連接、案例與客戶端同步分區](../cases/industrial-agent-connect-examples-client-sync/case.md) | version-match: 當前官方公開提供證據不代表示範影片與現行版本相同；runtime: 僅核對公開展示，未安裝、操作或測試實際功能 |
| [iOS 介面詞彙示範：用元件名稱加觸發描述需求](../cases/ios-layout-vocabulary-behavior-examples/case.md) | runtime: 未執行示範，未確認 Apple 原生實作與鍵盤行為 |
| [iOS 狀態頁示例：以大數值、區間條與明細分級](../cases/ios-status-summary-card-hierarchy/case.md) | runtime: 未執行 App 或核對系統數值 |
| [介面配色基礎：收斂彩度、建立色階，再用灰階與對比檢查](../cases/isaac-color-for-designers/case.md) | dark-mode: 原文只有文字，無深色模式配圖；validation: 作者未提供可用性或成效數據 |
| [Juice：從任務提示到多方向成果與尺寸預覽](../cases/juice-prompt-starters-loading/case.md) | verification: 已核對公開研究預覽入口及作者試用成果影片；未操作類型按鈕、驗證生成重現性、響應式、SEO、錯誤與取消；生成頁隱私及權限文案未驗證 |
| [Kami：用字級、間距與淡分隔保留內容層級](../cases/kami-content-first-document-hierarchy/case.md) | comparison: 未取得完整前後版本與閱讀測試 |
| [遞進圓角與連續曲率：先理順嵌套，再修飾輪廓](../cases/kubai-999-004-nested-continuous-corners/case.md) | compatibility: 11 月 23 日瀏覽器支援公告僅為作者當時說法；未查核官方支援文件或實機測試 |
| [書頁式卡片：沿左側逐層翻開，保留原本占位](../cases/kubai-999-006-book-card/case.md) | verification: 原帖全文已恢復；未操作翻頁、中斷、鍵盤、觸控或測效能，舊證據未記媒體ID故未確認與當前素材同ID |
| [999 小技巧 010：分層建立液態玻璃材質](../cases/kubai-999-010-liquid-glass/case.md) | verification: 已取得官方直接作者 Prompt 全文；未操作示範、測試鍵盤、可及性、瀏覽器相容性或效能；既有影片未重新觀看 |
| [枯白 012：讓訊息材質與對話動效使用同一套語言](../cases/kubai-999-012-message-bubble/case.md) | verification: 已取得官方直接作者 Prompt 全文；未操作示範、測試鍵盤、可及性、瀏覽器相容性或效能；既有影片未重新觀看 |
| [枯白 015：用共享元素連接操作前後的介面狀態](../cases/kubai-999-015-continuity/case.md) | Dec2 延伸文章：ZacharyZhang長文僅取得title／preview；官方article單次嘗試轉登入導引，未取得完整正文與文章內媒體 |
| [枯白 017：依任務選 Spinner、Skeleton、Progress 與樂觀更新](../cases/kubai-999-017-waiting-states/case.md) | verification: 官方直接作者 Prompt 全文已復核；未操作等待策略、離線回退、鍵盤、讀屏或減少動態行為 |
| [枯白 026：浮層先避邊、再限高，保留內容與操作入口](../cases/kubai-999-026-overlay-collision-avoidance/case.md) | verification: 僅核對官方原文、作者同串 Prompt 與影片抽樣；未操作示範或實測碰撞、鍵盤、焦點與輔助技術行為 |
| [Kubai 圖標作品展示與工程檔贈送](../cases/kubai-icon-asset-release/case.md) | assets: 未收錄工程檔、領取結果與使用授權 |
| [Kubai Icons 的圖標庫與風格一致生成工作流](../cases/kubai-icons-generation-workflow/case.md) | licensing-Dec4: 本次僅記作者公開說明；未比對授權文件版本或驗證Skill重發布邊界，不替代逐項授權核對；release: 雙色正式發布版本與 Skill 安裝／生成未驗證；本次引用帖及靜態截圖不能代替發布與執行驗收；frameworks: 2026-12-02 Svelte／Solid／SwiftUI 支援為作者公告，正式套件版本與安裝／執行未驗證 |
| [設計系統分層：從色彩變數一路維護到語義決策](../cases/kubai-layered-design-system/case.md) | images: 原帖為文字方法，沒有附帶介面圖片或影片；validation: 未附實際系統或前後效果，沒有可用性或維護成本的驗證 |
| [雜誌式教程索引：先看設計，再取用指令](../cases/kubai-magazine-design-notes/case.md) | Dec4-library: 未操作新增集合搜尋、收藏、複製或安裝，也未審核集合內容、外部資源授權及鍵盤／讀屏行為；copy: 已見複製入口；本次點擊後剪貼簿未取得內容，未驗證成功；export: Get all tips 要求登入，未驗證下載內容或 Agent 自動讀取；mobile-fix: 11 月 23 日點按閃跳修正與 Safari 取色改善為作者公告；未重現前後或實機驗證 |
| [預約付款概念：在同一卡片展開排程、日期與重複設定](../cases/kubai-scheduled-payment-accordion-continuity/case.md) | attribution: 原帖未標明原始介面設計者與產品，尚未確認；verification: 僅官方影片抽樣與文字核對；未操作付款，未量測曲線、時長或驗證提交結果 |
| [慢放 UI 微回饋：讓形變對應操作與結果](../cases/kubai-slowed-ui-microfeedback/case.md) | attribution: 片尾署名 Kabarza，未核對原始發布頁與元件實作；behavior: 未操作元件，長按取消、失敗及鍵盤狀態未驗證 |
| [先改布局再補提示：把介面減法變成審稿規則](../cases/layout-before-helper-copy/case.md) | images: 原帖為文字指令，未附實際頁面的前後對照 |
| [UI Design 5.0／4.0：用獨立樣本格分開材質、讀值與機械意象](../cases/levi-ui-optical-mechanical-specimen-gallery/case.md) | media: 5.0與4.0官方6秒影片原尺寸及720p版本均HTTP403；僅取得並檢視兩張官方影片封面，未觀察動效時序；runtime: 未執行示例或驗證WebGL2、取色準確率、效能、拖曳、選區及鍵盤操作；不代表Apple官方規範或正式產品 |
| [Liquid Gooey：以黏合與分離交代控制項的展開](../cases/liquid-gooey-detached-control-motion/case.md) | 產品上線狀態：僅核對公開元件示範，未執行元件或驗證正式產品 |
| [Live Activity 概念：在固定小區域內持續更新狀態](../cases/live-activity-stable-micro-status/case.md) | 互動／上線：僅核對作者公開動態展示，未確認實際 App、系統 Live Activity 實作、點擊或背景更新行為 |
| [llm_wiki：在聊天輸入處選擇檔案與技能並回看引用](../cases/llm-wiki-file-skill-chat-context/case.md) | 行為驗證：未執行 @檔案、/skill 或寫檔；僅檢視發布示範 |
| [LoopX：把跨 Goal 注意事項、任務與執行診斷分層](../cases/loopx-global-attention-goal-task-context/case.md) | interaction: 未安裝或操作產品，未驗證任務轉移、批准、通知送達與執行恢復；version: 官方現行指南圖未標示拍攝版本，不推定與收藏帖當時介面完全相同 |
| [Lumimax：用來源欄與行內引用支撐跨文件比較](../cases/lumimax-cross-document-citation-comparison/case.md) | runtime: 未測引用點開、原文定位、上傳、衝突檢測或知識庫正確性；scope: 僅核對續帖影片四張取樣；其餘功能宣稱非驗收 |
| [Lumina 概念：用模式切換與剖面滑桿探索生物構造](../cases/lumina-creature-anatomy-cross-section/case.md) | accuracy: 生成的幻想生物未經解剖或教材精度核驗 |
| [Magazine Layout：以寬度滑桿對照區域重排與 CSS](../cases/magazine-responsive-layout-breakpoint-preview/case.md) | 互動驗證：僅核對官方公開原文及影片取樣，未操作產品或執行程式 |
| [郵件原文與翻譯切換：保留閱讀區與頂部操作脈絡](../cases/mail-original-translation-switch/case.md) | release: 作者當時表示此小動效尚未發布；產品名稱未確認，未測實際翻譯、錯誤或設定保存；mapping: 問答頁提供原作者影片與直接答覆，但未回傳Kubai問題至影片的直接reply_to欄位 |
| [麥田：把單期表現、平台趨勢與發布日曆分層呈現](../cases/maitian-cross-platform-dashboard-calendar/case.md) | media: 原始高畫質影片下載不完整，改用官方 606×360 版本；裁圖小字辨識有限；verification: 未安裝麥田或發布助手，未驗證平台資料、轉化計算與實際發布行為 |
| [Matteo 的流體訊息氣泡：短訊息合併、展開與重新聚合](../cases/matteo-fluid-expandable-message-bubbles/case.md) | interaction: 影片未明示點擊、長按或自動合併的觸發條件，未操作原型；implementation: 未確認產品、程式碼、動畫參數、訊息排序或減少動態支援；ios 僅指視覺語境，非已上線平台 |
| [Mika：把技能整理、學會確認與記憶開關分開](../cases/mika-learning-feedback-memory-controls/case.md) | media: 同帖兩張靜態宣傳圖回應403，未保留；六段影片已各檢視四張取樣；runtime: 未驗證實機操作、記憶權限與資料刪除 |
| [行動測試示範：以裝置與語言標籤並列差異](../cases/mobile-agent-testers-device-language-comparison/case.md) | verification: 未執行測試工具，未逐項重現作者所報問題 |
| [Mono Charts：在每張圖卡中保留指標、圖例與複製入口](../cases/mono-charts-contextual-chart-gallery/case.md) | runtime: 未測元件互動、CLI 安裝與真實資料映射 |
| [Morphicons：在同一預覽位置比較圖標變形與彈性](../cases/morphicons-icon-transition-playground/case.md) | package: 未核對套件體積、演算法與無依賴聲明 |
| [Motion 術語短片：情境、名稱與示例同屏對照](../cases/motion-taxonomy-labeled-examples/case.md) | parameters: 原帖未提供逐項曲線、時長與互動程式 |
| [Muse Charm 概念硬體：以輕觸啟動對話](../cases/muse-charm-touch-conversation-entry/case.md) | images: 已下載並檢視原帖影片四張影格，但均為舞台演說或大會標誌，未顯示本文硬體操作，故不作介面證據；verification: 硬體發布資訊未以 Meta 官方消息獨立核實 |
| [Oil UI 動效示範：用原位確認與側邊購物袋串接操作](../cases/oil-motion-feedback-continuous-cart/case.md) | runtime: 未操作官網、驗證提交、鍵盤或降低動效；motion: 影片取樣未量測時長、曲線或中斷行為 |
| [OJO 展示：把團隊能力、需求稿與裝置預覽接成流程](../cases/ojo-agent-team-to-canvas-prototype/case.md) | runtime: 僅官方展示，未驗證團隊執行與畫布編輯；plugin: 未安裝新插件，未驗證外部Agent連結專案、資料讀寫與原型生成 |
| [OMNICAD：幾何重播同時呈現實體數與進度](../cases/omnicad-geometry-replay-progress/case.md) | 互動驗證：僅核對作者公開影片，未執行產品或驗證功能正確性 |
| [一鍵發：以來源、目的地與執行區組織跨平台搬運](../cases/one-click-post-source-destination-transfer/case.md) | 互動驗證：僅核對公開原帖與單張圖片；未安裝插件、測試登入授權、內容轉換、發布或失敗恢復 |
| [OpenBot：把每日摘要分成總數、時軸與待處理動作](../cases/openbot-daily-brief-action-summary/case.md) | 互動驗證：僅觀察官方示範，未測帳戶連線、待辦保存、批准權限、支付或失敗恢復 |
| [OpenGame 示範：瀏覽遊戲模板時保留生成輸入區](../cases/opengame-template-gallery-persistent-composer/case.md) | 互動驗證：僅檢視公開示範影片，未操作產品或驗證生成／匯出結果 |
| [OpenMotion：從模板預覽銜接到可編輯時間軸](../cases/openmotion-template-preview-studio/case.md) | 互動驗證：僅觀察作者發布影片，未執行模板重建、時間軸編輯或匯出；不採信宣傳中的還原率 |
| [Paper：用任務決定電子紙頁面的資訊層級](../cases/paper-task-shaped-epaper-pages/case.md) | interaction: 未操作實體裝置、語音生成或MCP連線；僅宣傳影片四張取樣與官網；availability: 官網提供購買與未來出貨文案，未驗證實際出貨或硬體刷新表現 |
| [pi Generative UI：逐步呈現資料卡，再補入圖表與表格](../cases/pi-generative-ui-progressive-widget-render/case.md) | runtime: 僅核對作者文章與動圖，未執行擴充 |
| [作品集概念：以黑白留白與產品截圖建立作品敘事](../cases/portfolio-monochrome-product-proof-layout/case.md) | 交付驗證：僅為生成案例圖，未開啟或操作作品集 |
| [作品集還原示範：大字介紹與專案縮圖分段呈現](../cases/portfolio-preview-project-grid/case.md) | comparison: 未與原網站逐項對照或實測導覽 |
| [稜鏡式顏色選擇器：讓操作幾何、色碼與數值同步](../cases/prism-color-picker-variants/case.md) | 互動驗證：僅核對三段公開示範，未操作元件、測試鍵盤或核對光學模型；未確認正式發布 |
| [Ramka：大圖與縮圖列共用目前圖片脈絡](../cases/ramka-lightbox-image-context/case.md) | 互動驗證：未安裝元件、測試虛擬列表規模、焦點回復、鍵盤、縮放或減少動態 |
| [Raycast：以 Enter 與 Command K 區分主動作與更多操作](../cases/raycast-command-primary-secondary/case.md) | motion: 影片是帶講解的剪輯，三張關鍵影格不是同一次完整操作 |
| [參考圖還原：先拆結構與資產，再校準畫布和視窗](../cases/reference-ui-structure-asset-calibration/case.md) | execution: 未執行原帖的還原工作流或量測差異 |
| [Rikyū：在同一畫布對照 Logo 構造與成品](../cases/rikyu-logo-construction-result-preview/case.md) | 互動驗證：僅檢視公開示範影片，未操作產品或驗證生成／匯出結果 |
| [shadcn/ui 示範：用同一元件語言容納流程畫布與車隊地圖](../cases/shadcn-workflow-and-fleet-layouts/case.md) | implementation: 未核對元件來源、真實資料與互動行為 |
| [分享日子：從模板清單回到大圖預覽再分享](../cases/share-days-card-template-preview/case.md) | images: 已遮除示範中人物名稱與頭像，局部視覺細節不保留 |
| [Siri AI 示範：在卡片網格上方顯示帶脈絡的回答](../cases/siri-contextual-card-editing/case.md) | release: 無官方產品版本證據，保守視為示範；interaction: 關鍵影格無法核實全局手勢與直接編輯的完整步驟 |
| [Soft Skeuo：以單一意象與克制材質建立圖標系列](../cases/soft-skeuo-single-metaphor-icons/case.md) | 交付驗證：未取得技能輸出檔案或驗證小尺寸效果 |
| [輕擬物圖標：用機窗輪廓框住單一場景](../cases/soft-skeuomorphic-airplane-window-icon/case.md) | prompt: 原帖未提供可重現的完整提示詞 |
| [Stringers：從風格卡瀏覽到四屏規範對照](../cases/stringers-style-gallery-specimen-copy/case.md) | interaction: 未安裝 Skill、操作多選或驗證複製與換膚；公開入口本次 TLS 連線失敗，發布證據來自作者原帖與直接入口回覆 |
| [Today 任務介面：以並排手機畫面比較資訊層次](../cases/swiftui-today-layout-comparison/case.md) | product: 原文未交代影片中任務 App 的產品身分 |
| [Taste Skill 文字方法：把佈局探索、動態與密度分開調整](../cases/taste-skill-design-parameter-boundaries/case.md) | images: 原帖未附同頁參數比較或成品素材；parameters: 原帖未給出可直接重現的參數範圍 |
| [tldraw：在同一畫布以分鏡組織數學解說](../cases/tldraw-storyboard-math-explanation/case.md) | runtime: 未驗證腳本操控、離線行為或影片輸出 |
| [Transitions.dev：讓按鈕、選單與折疊面板保持狀態連續](../cases/transitions-dev-state-preserving-components/case.md) | runtime: 未實測鍵盤、減少動態效果與複製出的程式碼 |
| [網址分析首屏：用單一輸入與報告預覽交代服務結果](../cases/url-audit-hero-input-output-preview/case.md) | 產品識別：貼文所述 design.md 服務與附圖的品牌分析文案不一致，待核對 |
| [UI／UX 術語清單：把說不清的效果換成可執行、可檢查的要求](../cases/vane-ui-ux-terminology/case.md) | examples: 原帖為純文字清單，沒有圖例、參數或成效數據 |
| [Vibe Coding 視覺詞典：用前後狀態圖描述等待、恢復與動效邊界](../cases/vibe-coding-dictionary-state-motion-examples/case.md) | 行為驗證：來源為圖解教程，未執行示例或測量性能；卡片選存六張相關圖，不是全文十八張圖的副本 |
| [VISIØ 引導：功能輪播上方敘事，登入入口維持原位](../cases/visio-onboarding-feature-auth-carousel/case.md) | 發布／互動：未確認正式產品或測試生成宣稱，未實測登入、暫停、輪播手勢或失敗恢復 |
| [視覺樣式檢視器：選取頁面元素後產生可交接的修改描述](../cases/visual-style-inspector-prompt-handoff/case.md) | runtime: 未驗證生成描述與實際修改是否一致 |
| [VoiceKey 改稿：用摘要卡與清單—詳情分區整理語音記錄](../cases/voicekey-summary-history-detail-layout/case.md) | 比較驗證：僅比較作者公開截圖，未執行新舊版本 |
| [Webcam 滑翔示範：把身體輸入映射到場景中的飛行方向](../cases/webcam-glider-body-input-feedback/case.md) | 互動驗證：未實際測試姿勢控制、延遲或替代輸入 |
| [X 情境化按讚：把節慶回饋留在既有動作上](../cases/x-contextual-rocket-like/case.md) | images: 原帖未附素材，無法核對火箭動畫的觸發與結束影格 |

## 待核對來源

當前30筆來源／29組canonical待核對；tooltip已解除來源pending，未實測邊界仍保留於卡片缺漏表。

| 原帖 | 來源彙總 | 原因 |
| --- | --- | --- |
| [X 2067039941960327204](https://x.com/dotey/status/2067039941960327204) | X-2026-07-30.md, X-2026-08-04.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2088093704376762378](https://x.com/IndieDevHailey/status/2088093704376762378) | X-2026-08-17.md | primary_text: This post is from a suspended account. Learn more；primary_media: 原帖不可公開取得 |
| [X 2103327328420217240](https://x.com/Lakr233/status/2103327328420217240) | X-2026-09-30.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2055980925452968351](https://x.com/MinLiBuilds/status/2055980925452968351) | X-2026-07-05.md | primary_article_text: Dec12 lossless檢查3個同文章版本均無content_state或plain_text，仍只有預覽；primary_media: 文章內素材未完整核對 |
| [X 2088566304777048130](https://x.com/SevenXL77/status/2088566304777048130) | X-2026-08-17.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2088566363107242092](https://x.com/SevenXL77/status/2088566363107242092) | X-2026-08-17.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2089329138406760639](https://x.com/yetone/status/2089329138406760639) | X-2026-08-18.md | historical_primary_media: Dec9原帖無附帶媒體，收藏時期版本與具體互動仍缺 |
| [X 2115667965328977920](https://x.com/dotey/status/2115667965328977920) | X-2026-11-01.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2117442507306901741](https://x.com/dotey/status/2117442507306901741) | X-2026-11-03.md | primary_text: This post was deleted by the post author. Learn more；primary_media: 原帖不可公開取得 |
| [X 2124087160907403401](https://x.com/dashiAIxz/status/2124087160907403401) | X-2026-11-25.md | primary_article_text: Dec9官方文章未取得全文，不能把預覽當全文；primary_media: 文章內素材未能完整核對 |
| [X 2088831092379775198](https://x.com/gengdaJ/status/2088831092379775198) | X-2026-08-17.md | primary_article_text: Dec9官方文章未取得全文，不能把預覽當全文；primary_media: 文章內素材未能完整核對 |
| [X 2127945353873768523](https://x.com/ZacharyZhang/status/2127945353873768523) | X-2026-12-02.md | primary_article_text: Dec9官方文章未取得全文，不能把預覽當全文；primary_media: 文章內素材未能完整核對 |
| [X 2128196006265164000](https://x.com/dotey/status/2128196006265164000) | X-2026-12-03.md | primary_text: Dec9仍無完整轉述正文／NoteTweet全文；12張影片取樣不代替全文 |
| [X 2128563226766115002](https://x.com/lencx_/status/2128563226766115002) | X-2026-12-04.md | primary_text: 兩次SSR無目標Tweet；官方syndication只有截短正文和NoteTweet ID，未得轉述全文 |
| [X 2128026328871952420](https://x.com/addyosmani/status/2128026328871952420) | X-2026-12-04.md | primary_article_text: Dec14 lossless同文章版本仍只有標題／預覽，未得全文；primary_media: 文章內素材未完整核對 |
| [X 2128425258000454011](https://x.com/lxfater/status/2128425258000454011) | X-2026-12-04.md | primary_text: 官方SSR HTTP404；一次官方syndication明示作者刪帖；primary_media: 官方原帖不可取得 |
| [X 2131710656105550309](https://x.com/yaohongan2025/status/2131710656105550309) | X-2026-12-13.md | 原帖為付費數據轉述；未核對被引用原作與付費牆介面，不推定轉換成效 |
| [X 2131332432007950709](https://x.com/yhslgg/status/2131332432007950709) | X-2026-12-13.md | 公眾號聚合首頁影片曾HTTP403（舊請求方式）；本輪未以修正後請求重查，正文可讀，未觀察實際佈局 |
| [X 2131672833235550620](https://x.com/jaywcjlove/status/2131672833235550620) | X-2026-12-13.md | Agent Screen能力說明已讀；實際介面與原作尚未核對 |
| [X 2131627608525746579](https://x.com/xqliu/status/2131627608525746579) | X-2026-12-13.md | genoffice轉述可讀，附圖與官方編輯流程未核對 |
| [X 2131680227768275035](https://x.com/ianneo_ai/status/2131680227768275035) | X-2026-12-13.md | Icon Museum官方頁無可讀內容，圖牆與探索流程未核對 |
| [X 2130707717618892983](https://x.com/meow2149/status/2130707717618892983) | X-2026-12-13.md | UI Harness轉述全文可讀，未核對官方示範介面；能力介紹不代替UI觀察 |
| [X 2131266229151334648](https://x.com/ianneo_ai/status/2131266229151334648) | X-2026-12-13.md | 縮小退場為轉述建議；被引用原作2111001941677617197與影片未核對 |
| [X 2131206500379246710](https://x.com/ianneo_ai/status/2131206500379246710) | X-2026-12-13.md | Winkfold官方入口工具無法讀取；未觀察頭像生成與選擇流程 |
| [X 2130857062200680552](https://x.com/ricouii/status/2130857062200680552) | X-2026-12-13.md | Liquid Glass UI影片曾HTTP403（舊請求方式）；本輪未以修正後請求重查；官方文件文字可讀，尚未觀察實際材質與狀態 |
| [X 2130941879516852703](https://x.com/double_asa/status/2130941879516852703) | X-2026-12-13.md | QuotaView設計規範發布全文可讀，原作與實際材質／規範圖尚未核對 |
| [X 2130457145963421992](https://x.com/dashiAIxz/status/2130457145963421992) | X-2026-12-13.md | UIKit Gallery官方入口僅Loading文字，未取得介面證據 |
| [X 2130474174502371429](https://x.com/ponzi_btc_eth/status/2130474174502371429) | X-2026-12-13.md | 與RicoUI同Liquid Glass UI文件；官方文字可讀，素材與實際狀態待核對 |
| [X 2129924134339850447](https://x.com/leaf_sanren/status/2129924134339850447) | X-2026-12-13.md | Editroom操作轉述可讀；本帖影片未檢視，不以舊卡素材替代，候選連回既有同產品卡 |
| [X 2129818387123749269](https://x.com/I_am_oil_oil/status/2129818387123749269) | X-2026-12-13.md | Oil UI更新全文可讀，影片曾HTTP403（舊請求方式）；本輪未以修正後請求重查；尚未核對本版介面變化 |

## 2026-11-15 增量檢查

新增彙總 5 則：4 則為雲端額度、代理架構或測試工程；另核對 AxtonLiu 的父子會話管理原帖與引用圖，因屬流程經驗、缺少具體介面證據，暫不建卡。本來源本次新增 0 張、補充 0 張；13 則歷史待核對來源保持在佇列內。

已逐項重查這 13 則官方嵌入資料：12 則仍回傳不可見／刪除提示，1 則仍僅有文章連結；保留待核對狀態，不視為已取得全文。

## 2026-11-16 增量檢查

新增彙總 5 則，依摘要初篩為調試、網路、投資、銷售與代理架構，沒有具體介面設計線索，未列入原帖收錄佇列。本來源本次新增 0 張、補充 0 張；未將摘要當作原帖核實證據。

13 則歷史待補來源已重查：10 則仍為官方不可見提示，1 則只返回文章連結，2 則本次未取得有效回應；保留原有待核對狀態。

## 2026-11-17 增量檢查

4 則新增彙總中，微動效與麥田工作台各對應一張新卡；前者與 Kubai 每日來源共用同一卡片，沒有重複建卡。已核對官方文字與可下載的影片。另兩則為剪輯教學與診斷工具，未列入介面案例。正文或畫質不足的部分在各卡 missing 保留。

歷史 13 則待補來源已重查：11 則官方不可見提示，1 則僅有文章連結，1 則請求 503。未視為沒有更新，亦未清除既有待補佇列。

## 2026-11-18 增量檢查

上游當日彙總沒有新增帖子，收藏來源本次新增 0 張、補充 0 張；來源知識庫維持唯讀，未將此結果當成 X 全帳戶無更新。歷史待補佇列另行保留。

13 則歷史來源重查後，12 則仍為官方不可見提示，1 則只返回文章連結；未解除原有缺漏。

## 2026-11-19 增量檢查

獨立核對 111 份 SHA-256：新增 X-2026-11-19.md，其餘 110 份未變，無刪除。8 個新增 status ID 中，6 個非 Kubai、2 個 Kubai 交由主線。三個非 Kubai 設計線索已核對官方資料：OpenMotion 新建 1 張；Web 指引是工程流程，語音陪伴未取得操作素材，這次不建卡。另三則摘要為研究、生活與程式維護，未列設計候選。

[OpenMotion 卡片](../cases/openmotion-template-preview-studio/case.md)保存三張裁切影格；未實測重建、編輯或匯出，不採信宣傳還原率。未保存完整提示或原始影片。

13 則歷史 pending 各查詢一次官方 syndication：9 則 TweetTombstone、1 則只有文章連結、3 則連線 503；解除 0 則。保留既有缺漏，未反覆重試。來源知識庫維持唯讀；本庫收錄與追蹤變更經統一校驗後提交推送。


兩則Kubai教程站來源已與主線核對並合併既有卡片，保留點讚／收藏出處。本來源本輪新增1張卡片、補充1張既有卡片的來源；13則歷史待補仍保留。

## 2026-11-20 增量檢查

獨立核對 112 份 SHA-256：新增 X-2026-11-20.md，其餘 111 份未變，無刪除。4 個新增 canonical status ID 中，fishjar `2123287630582563293` 原頁 503、官方嵌入正文截斷，尚未取得 Meta 文章全文；lxfater `2123625468729413925` 已讀完整原帖與第二張回饋圖，但第一張官方圖片下載 503。兩則均列 pending_verification，不以不完整來源推論缺乏設計價值。

HackGHT 完整原帖只是日後開源預告，本次排除；Kubai `2123266417671958600` 已由主線核對，新增1張共用卡片、補充0張。歷史 13 則各查官方 syndication 一次：11 則 TweetTombstone、1 則仍只有文章連結、1 則連線 503，解除 0 則；加上本次兩則，待核對共 15 則。

### 新增待核對來源

| 來源 | 缺漏 |
| --- | --- |
| [fishjar 2123287630582563293](https://x.com/fishjar/status/2123287630582563293) | 原頁 SSR 503；嵌入正文截斷於「普通的 app 模擬器（如」；Meta 原文章全文及完整素材未取得。 |
| [lxfater 2123625468729413925](https://x.com/lxfater/status/2123625468729413925) | 第一張官方圖片 HXiiG-kWoAAO6In.jpg 下載 503；第二張使用者回饋圖不能代表第一張內容。 |

來源知識庫維持唯讀；本庫經統一校驗後提交推送，未保存原始影片、完整提示詞或附圖中的帳號資料。


主線已核對本日設計系統原帖，與Kubai來源共用一張新卡片，不重複建卡。本來源新增1張共用卡片、補充0張；兩則新候選因正文／圖片不足保留待查，加上13則歷史待補共15則。

## 2026-11-21 增量檢查

唯讀重算 112 份 X-*.md 的 SHA-256，全部與上次一致；新增、變更、刪除均為 0，沒有新 status ID，沒有新增 Kubai 待轉交 ID。本來源新增 0 張、補充 0 張卡片。這只代表本地彙總未變，不代表 X 全帳戶沒有更新。

15 則 pending 各一次官方重查：13 則使用 syndication（12 則 TweetTombstone、1 則仍僅有文章連結／預覽），另兩則使用官方原頁 SSR 並取得完整 NoteTweet。前 13 則保留 pending，不以不可讀或截斷內容作排除判斷。

- fishjar `2123287630582563293`：本次已讀完整原帖及 [Meta 官方文章](https://engineering.fb.com/2026/11/13/android/cuttlefish-on-mac/)，並逐張檢視封面與三張內圖；內容為虛擬化移植與平台整合，素材為桌面示意及架構圖，未展示具體介面操作流程，轉為 not_selected。
- lxfater `2123625468729413925`：本次取得完整原帖與昨日缺少的第一張圖片，兩張圖均已檢視；第一張是 GitHub 宣傳摘要，第二張是 Reddit 回饋，未呈現掃描報告或人工確認介面，轉為 not_selected。未驗證其合規主張或過審成效。

本次解除 2 則，剩餘 13 則待核對。只更新 saved-source 台帳；未修改來源知識庫、Kubai 台帳或卡片，未操作 Git。未留存原始影片、完整提示詞或回饋截圖中的帳號資料。

## 2026-11-22 增量檢查（saved-source 分工）

唯讀 SHA-256 掃描 113 份彙總：新增 X-2026-11-22.md，其餘 112 份未變，無刪除；本地新增 9 個 canonical status ID，不代表全帳戶匯出。

- 新增 [稜鏡式顏色選擇器](../cases/prism-color-picker-variants/case.md)：三段官方示範逐段檢視，保存六張影格，保留未實測缺漏。
- 新增 [App shell 固定側欄開關](../cases/app-shell-stable-sidebar-toggle/case.md)：檢視 39.783 秒示範的 20 張取樣，保存四張設計區影格。
- Obsidian／Grok Bot `2124068063826067500`、stitch-skills `2124133258027728994`、Modern Web Guidance `2123642745420169556`：官方原文與外連已讀，屬整合／技能／工程介紹，沒有具體介面案例，本次不收錄。
- Lumimax `2123645210697884105`：完整原文及同串資料已讀；主圖和另外五張圖已檢視，回答缺漏與衝突提示的兩張官方圖片回應 403，引用示範影片未核對，保留 pending_verification，不作最終排除。
- 13 則歷史 pending 各查官方 syndication 一次：12 則 TweetTombstone、1 則文章預覽，解除 0；加入 Lumimax 後本分工共 14 則 pending。沒有進入私密帳戶或繞過限制。

### 交主線補 saved attribution

Ian 視覺層級 `2124008184063086861`（Kubai RT `2124008455245820268`）、既有 Ian 詞彙工具 `2123582654503366977`、Kubai 圖標預告 `2123750291065712709` 全部交主線。本分工未修改 hierarchy／terminology／Kubai 卡片，未新增這三項 processed_posts；後續不能因本地檔案 hash 已更新而跳過 attribution。

僅更新 saved-source 台帳及兩個新案例目錄；未提交、推送或修改來源知識庫。未保存原始影片、完整提示詞或私人帳戶資料。逐帖 canonical 對照保留於來源 JSON。


本日3則共用來源已與主線合併：視覺層級、既有詞彙工具及雙色圖標預告，對應2張既有卡片，沒有重複建卡。收藏來源本輪新增2張、補充2張，14則待核對；原知識庫保持唯讀。新來源台帳的重複Markdown網址已正規化為canonical URL。

## 2026-11-23 增量檢查

12 則增量摘要初篩；6 則非 Kubai 設計候選核對官方原文，3 張新卡、2 則無新增介面方法不收錄、1 則缺關鍵圖片保留 pending。5 則非設計摘要不加入公開候選台帳；Kubai 交主線。

唯讀重算 114 份來源 SHA-256，僅新增 X-2026-11-23.md；原有檔案無變更或刪除。14 則既有 pending 各一次官方重試（7 Tweet、7 TweetTombstone）；文章全文、引用鏈與關鍵影片仍缺，因此全部保留 pending。5 則先前受限來源現在有公開短文或截斷正文，已更正其目前缺漏；未繞過私人帳號。

- [HeroUI 主題示範：以固定元件樣本對照風格與明暗](../cases/heroui-theme-shared-specimen-light-dark/case.md)：原帖 `2124548375853084935`，發佈 2026-11-22T16:59:39.660000+00:00；verification: 未安裝 Skill、未驗證樣式生成與可及性；僅觀察示範。
- [EasyColab：在工作區內搜尋並匯入模型](../cases/easycolab-model-import-search-dialog/case.md)：原帖 `2124314607837958408`，發佈 2026-11-22T01:30:45.022000+00:00；verification: 未執行登入、模型下載、Token 儲存或跨平台驗收。
- [行動測試示範：以裝置與語言標籤並列差異](../cases/mobile-agent-testers-device-language-comparison/case.md)：原帖 `2124442800930591106`，發佈 2026-11-22T10:00:08.637000+00:00；verification: 未執行測試工具，未逐項重現作者所報問題。

- COSS `2124354985848897813`、`2124373735683789034`：完整原文只有使用心得／推薦，無新增流程，不重複建卡。
- `2124437302068011026`：完整原文介紹 fast-anything，原圖 HTTP 403；保留 pending。
- Kubai `2124440619120759238` 已併入既有教程站卡片，與 Kubai 來源共用。

本來源新增三張非重疊卡片，保留9張抽樣圖片；未保存原始影片或完整提示詞，來源知識庫維持唯讀。提交與推送結果以 Git 紀錄為準。


本日Kubai正式版來源已併入既有教程站卡片，保留點讚／收藏出處。本來源新增3張、補充1張共用卡片；14則歷史候選重查後保留未完成部分，再加1則缺圖候選，共15則待查。部分原文已恢復，缺漏已按本次實際結果更新，不沿用已失效的不可見理由。

## 2026-11-24 增量檢查（saved-source 分工）

唯讀比對 115 份 X-*.md SHA-256：只新增 X-2026-11-24.md，114 份舊檔未變，無刪除；新增 9 個 canonical status ID。8 則非 Kubai 摘要中有 3 則具體介面候選，其餘 5 則為語言練習、CLI 能力、購買／支付經驗及網路用途，未加入設計候選台帳。摘要僅作發現線索。

- 新增 [Live Activity 固定狀態元件](../cases/live-activity-stable-micro-status/case.md)：官方影片 24 張取樣逐張檢視，保存 3 張匿名設計區影格；展示持續更新與固定槽位，未驗證實際 iOS 能力或正式上線。最高解析度影片 403，改用同一官方貼文列出的 960×720 版本成功核對。
- 新增 [浮望長篇回答與捲動](../cases/fuwang-chat-growing-response-scroll/case.md)：官方影片 47 張取樣逐張檢視，保存 3 張回答區影格；未將平滑感當成幀率測量，也未推定自動捲動機制或發布狀態。
- [一鍵發 2124846250826842387](https://x.com/Mileson07/status/2124846250826842387)：完整原文可讀；原圖與 name=orig 形式均 403，未取得關鍵介面圖片，新增 pending。
- 有界重試 Alma `2106255245861167371` 與 fast-anything `2124437302068011026` 各一次官方 SSR：全文可讀，但影片／圖片仍 403，兩則維持 pending。其餘 13 則歷史 pending 未重試；目前共 16 則 pending。

### 共用來源核對

[Kubai PWA 更新 2124901875090968996](https://x.com/Kubai087/status/2124901875090968996)：摘要提及語言切換提示、行動底部導覽與閱讀改進。來源為 X-2026-11-24.md，原始來源欄精確為「点赞」。已核對官方同ID原文並併入既有教程站卡片，processed_posts 保留本日點讚來源，不重複建卡或下載相同素材。

新增三則台帳的 saved_via 保留原始「点赞」，另存逐檔 saved_via_raw，不轉寫成「點讚」。六張保留圖片均只含設計區，去除聯絡人姓名、人像、車牌、歷史與底部執行資訊；沒有保存完整提示詞、原始影片或私人帳戶資料。未修改來源知識庫，提交推送結果以 Git 紀錄為準。此為內容／素材更新，未改應用功能，使用帳本一致性、連結與圖片驗證。逐帖決策保留於來源 JSON。


2026-11-24主線核對完成：本來源新增2張，補充1張共用教程站卡片的點讚出處；新增一鍵發布缺圖候選，總計16則待查。兩則歷史候選原文可讀、媒體仍403；其餘未重試者保留原狀。來源知識庫115份SHA未變；未推進完整X帳戶覆蓋邊界。

## 2026-11-25 增量檢查（saved-source 分工）

唯讀比對 116 份封存 SHA-256：只有 X-2026-11-25.md 新增，原有 115 份未變或刪除。六則摘要有三則具體或待核實設計線索；其餘為設備工具、雲端網路及模組整理，不加入公開設計候選。沒有新增 Kubai 來源 ID；未修改 Kubai 卡片或台帳。

- [Claude 桌面安裝](../cases/claude-artifact-install-as-desktop-app/case.md)：官方影片觀察選單、確認框與獨立視窗，保存三張裁切影格；去除完整提示文字，未操作安裝或授權。
- [元件動效工作台](../cases/guizang-component-motion-workbench/case.md)：核對官方單圖，保存一張設計區；明暗、畫幅、播放速度與參數為可見控制，不推定已可用。
- `2124087160907403401`：官方原帖及文章預覽可讀，文章頁沒有可讀全文；新增 pending，不從預覽或回覆推定教學內容。
- 歷史 `2115516478254624914`：完整原文及官方影片恢復可讀，六張取樣逐張檢視，新增 [Alma 手機 Agent](../cases/alma-mobile-agent-native-remote-views/case.md)，保存三張去除任務、路徑與內容的設計區。沒有驗證網路、加密或實際操作。
- 歷史 `2114624187449127136`：完整原文及附圖可讀，確認是 CLI 權限及內部提示比較，無具體介面做法，不收錄、不保存提示圖片。

兩則歷史 pending 各一次官方重試，均解除待查；其餘 14 則歷史 pending 未重試，加上本日文章共 15 則。共新增三張卡片、保留七張圖片，無既有卡片改寫。僅刪除本次下載的兩個暫存原始影片，歷史素材保留。未修改 KB／記憶／排程，提交與推送結果以 Git 紀錄為準。本次為案例內容與素材更新，無應用功能變動，以台帳、圖片、來源雜湊與範圍檢查驗證。逐帖決策保留於來源 JSON。


## 2026-11-26 增量檢查（saved-source 分工）

唯讀重算全部 117 份來源 SHA-256：新增 X-2026-11-26.md，其餘 116 份未修改，無刪除。新檔僅記錄 Chrome 插件不可用，沒有可初篩的帖子。**新增點讚／收藏未知，上游覆蓋未完成；不能記為 X 無更新。** 本次沒有發現可交主線的新 Kubai ID。

歷史 pending 三則各一次官方 SSR 重試，另取兩張官方原圖與一個直接文章頁：

- `2124846250826842387`：原圖 HTTP 200，逐圖檢視後新增 [一鍵發：來源、目的地與執行區](../cases/one-click-post-source-destination-transfer/case.md)；保留發佈時間 `2026-11-23T12:43:18+00:00`。一張設計區圖片已裁去歷史與帳戶側欄，遮除卡片身分和連結；未驗證插件與發布行為。
- `2124437302068011026`：完整原文與原圖 HTTP 200，圖為效能工具 README 與終端輸出，未提供本庫範圍內的具體產品介面流程，改為不收錄；不保存原圖至倉庫。
- `2124087160907403401`：原帖仍只有文章預覽，直接文章頁 HTTP 200 但無可讀全文；維持 pending，保留原缺漏。其餘十二則 pending 未重試。

總候選仍為 277，170 則收錄／合併、94 則排除、13 則待查，共引用 145 張卡片。新增一張、更新零張既有卡片；無新影片或完整提示詞。歷史來源紀錄與完整 published_at 均保留；重試前欄位快照另存 verification_history。來源知識庫、記憶與排程維持唯讀；提交與推送結果以 Git 紀錄為準。以來源 SHA、台帳計數、卡片連結、圖片實際檢視及寫入範圍驗證；無應用功能變更。逐帖決策保留於來源 JSON。


## 2026-11-27 增量檢查（saved-source 分工）

唯讀重算全部 118 份來源 SHA-256：新增 `X-2026-11-27.md`，原 117 份未修改，無刪除。新檔 15 則唯一 ID，14 則非 Kubai；其中 7 則具體設計候選已核對官方完整原文與可取得媒體。其餘 7 則為生活、教育工具清單、安裝、基礎設施或能力串接線索，未見足夠具體介面設計，不將私人摘要複製到公開候選台帳。

**上游已恢復**：依主線讀取的 Nov27 上游 final，Chrome／X 正常、無 cap，已補掃至上次成功邊界，追加 15 則與目前來源檔相符。Nov26 的未知狀態保留在歷史紀錄；當前不再標記插件仍不可用，也不宣稱完整 X 帳戶歷史已覆蓋。

新增卡片：

- [Electronics 101：把可操作電路、原理圖與課程放在同一頁](../cases/electronics-101-circuit-linked-explanations/case.md)。
- [Magazine Layout：以寬度滑桿對照區域重排與 CSS](../cases/magazine-responsive-layout-breakpoint-preview/case.md)。
- [高山花卉網頁示範：全幅插畫、海拔章節與比較表](../cases/gemini-alpine-essay-editorial-hierarchy/case.md)。
- [Cindy artifact 預告：在同一工作區切換文件、設計與動效成果](../cases/cindy-artifact-editor-surface-preview/case.md)。
- [OMNICAD：幾何重播同時呈現實體數與進度](../cases/omnicad-geometry-replay-progress/case.md)。
- [Alma widget：把生成結果變成對話內可操作的樹狀圖](../cases/alma-inline-interactive-tree-widget/case.md)。

既有 [UI SDK 卡片](../cases/vercel-ui-sdk-composable-interaction-behaviors/case.md)補充宝玉整理與 shadcn 原作者行為組合示意，避免同產品同流程重複建卡；`2126071164044792271` 只補充配音工具鏈，原文核對後不收錄。每段保存的影片均為 3 張影格，無新原始影片或完整提示詞；Cindy 裁去聊天、帳戶頭像與 URL，並明記動效場景尚未生成。

歷史 pending 各一次有界重試：`2106394380299022620` 追到 Alma 作者 `2033111675256324301` 並建卡；`2089329138406760639` 取得當前官方 README 與桌面圖，但歷史版本未核對且含人名訊息，維持 pending、不存入卡片；`2055980925452968351` 原文可讀，文章仍僅預覽／通用頁殼，維持 pending。作者與精確 UTC 發布時間記於各來源及卡片，先前欄位保存在 verification_history。

Kubai `2125599807125561658` 在本檔來源為「点赞、收藏」，已核對官方問題、同頁原作者影片與直接答覆，保存於 `mail-original-translation-switch` 卡片與來源台帳。側欄／Logo 對應 `2126237506362622019 → 2126094700218294448`、`2126204254100848980 → 2086794677693690213` 未出現在目前 X-*.md，沒有新增 saved provenance。

本來源新增7張（含1張歷史回補及1張Kubai共用）、補充1張既有卡；來源、卡片相對連結、作者時間、計數、素材格式及全部來源SHA已驗證，逐帖決策見 `x-saved-posts.json`。無應用功能變更，未修改 KB、記憶或排程。


主線補齊Kubai問題出處：`2125599807125561658` 與原作者影片／直接答覆核對，新增[郵件原文與翻譯切換](../cases/mail-original-translation-switch/case.md)，保留問題至影片未返回直接reply-to的缺漏。本來源合計新增7張（含1張歷史回補及1張Kubai共用）、補充1張；12則仍待查。上游已恢復並補掃至前次成功邊界，不能據此宣稱全帳戶歷史完整。


### 2026-12-01 主線整合完成

- 補入[流體訊息氣泡](../cases/matteo-fluid-expandable-message-bubbles/case.md)：與Kubai來源共用、六張已去識別影格；另在[026既有卡](../cases/kubai-999-026-overlay-collision-avoidance/case.md)補上當日原始「点赞」來源，不重建卡。
- 本來源新增8張（含1張歷史Lumimax補查與1張Kubai共用卡）、另合併1張既有卡的來源；24張圖片／影格。全部候選305則，197收錄／合併、97排除、11待核對，共引用167張。
- 上游Chrome已恢復，24個新增URL與當日檔相符，已跨Nov29成功邊界；清除當前外掛離線缺口，保留Nov30歷史失敗記錄，不宣稱完整X匯出。
- Amark圖中「同步不打架」是作者宣稱，未驗證；Lumimax圖說依實際保留比較表修正，不補不存在的分節。素材、模式、來源與本地連結已整合，提交結果以Git為準。

## 2026-12-02：歷史來源核對與增量收錄

- 唯讀重算123份來源SHA-256：僅新增 `X-2026-12-02.md`，原122份未變、無刪除。上游live `read_thread`確認14則新增、2則雙來源，兩頁跨過上次成功邊界，未達掃描上限；不代表完整X匯出。
- 新增[Ramka燈箱](../cases/ramka-lightbox-image-context/case.md)與[OpenBot每日摘要](../cases/openbot-daily-brief-action-summary/case.md)，共六張去識別影格。官網提供公開套件／下載入口，標為product；未實測互動或整合。
- [Ian詞彙既有卡](../cases/ian-design-terminology-comparison/case.md)補入五種閱讀與輸入詞彙，核對完整原帖、作者回覆與16張影片取樣，保留六張影格。表格圖保留的是隨表格滾走反例；字數與波形不代表真實儲存或錄音已測。
- Kubai `2127947988446449877`（点赞）完整推薦正文已核對，合併[015延伸參考](../cases/kubai-999-015-continuity/case.md)。ZacharyZhang `2127945353873768523`（点赞、收藏）僅取得title／preview，官方article轉登入導引，未取得全文或文章內媒體；保留pending與卡片missing，不推定跨端實作細節。
- NitroUI原文及影片取樣只有宣傳畫面，無具體介面流程，不收錄。歷史Cumora及Hailey各重試一次，仍分別缺歷史版本／原帖因停權不可讀，維持pending。
- 本來源新增2張、補充2張既有卡，新增12張圖片／影格；最後311候選、201收錄／合併、98排除、12待核對，共引用169張卡片。來源紀錄與原始点赞／收藏標記見JSON。未修改上游KB，無應用功能變更。


## 2026-12-03：saved-source 增量與有界補查

- 唯讀重算124份來源SHA：僅新增 `X-2026-12-03.md`，原123份未變、無刪除；7個新canonical ID均為原始「点赞」。上游最新final turn `01a23ab5-7d29-7730-88f7-9d5986f466ae`確認兩頁跨Dec2成功邊界、無cap；不代表完整X匯出。
- 共享候選先交主線：Leviwoyun `2128151449372905974`（UI Design5.0；引用4.0 `2128116931588952448`），同作者系列已出現在Kubai台帳。後續已授權本分工專屬完成，處理結果見下方補充；不再等待主線研究。
- Baocut `2128196006265164000`：官方SSR兩次均無目標Tweet，未取得完整原文與媒體清單；新增pending，不以摘要建立介面卡。
- 工業插件 `2128002315445837986`：完整NoteTweet可讀；官方1152×720及576×360影片各一次403，尚未檢視關鍵操作介面；新增pending，不推定一鍵接入的實際流程。
- 並行Agent `2128218433359606181`：完整原文已讀，兩段418.933秒與386.066秒影片各檢視8張取樣，為編排／隔離／流程／權限的工程示意講解，未呈現具體產品介面流程，不收錄。第二段720p403後使用同帖360p成功；未逐幀觀看全片。
- 其餘三則已取得完整原文，題材為審查觀點、職業與工程技能介紹，無具體介面線索，不公開其私人收藏摘要。
- 歷史 `2055980925452968351`、`2124087160907403401` 各一次SSR重試：原帖可讀、ArticleEntity仍只含標題及preview；缺全文與文章內素材，維持pending。本次未再試直接文章頁，也未重試其餘歷史候選。
- 含後續UI Design補充，本分工新增1張、更新0張既有卡，保存2張官方封面；共316台帳來源（含引用背景）、203收錄／合併、99不收錄、14待查、170引用卡。共享候選已完成，沒有剩餘交接研究項。當前卡片缺漏依所引用卡片frontmatter同步，保留歷史記錄。
- 素材檢視證據：`/tmp/qiuge-dec03-saved/2128218433359606181-0-sheet.jpg`、`...-1-sheet.jpg`，共16張帶時間取樣；僅供不收錄判斷，未放入案例。已刪除本次下載原始影片，沒有新增原片、完整提示詞或帳戶內容至倉庫。未操作Git／KB／排程／記憶／patterns／Kubai台帳。內容台帳維護，無應用功能變更。


### Dec3 UI Design 5.0／4.0 專屬補充完成

- 新增 [同系列概念卡](../cases/levi-ui-optical-mechanical-specimen-gallery/case.md)：5.0 `2128151449372905974` 與直接引用4.0 `2128116931588952448` 合併，不以相同作者的早期Skill廣告當同流程既有卡。
- 兩則官方完整NoteTweet均已讀，**沒有原帖全文缺口**；5.0保留 `X-2026-12-03.md` 原始「点赞」。唯讀掃全部124份來源未找到4.0獨立收藏記錄，故其archive_files/saved_via為空，以quoted_context標識，不冒用5.0的点赞。
- 兩張官方影片封面已實際檢視，無帳戶、私人內容或完整prompt，可直接保存；兩段6秒影片各試原尺寸與720p均403。保存的是封面，並非影片取樣或已觀察的動效過程；卡片將靜態布局、作者聲稱與缺影片/未執行分開。
- 新增2筆來源、1張卡、2張封面與evidence；總316筆來源、203收錄／合併、99排除、14待查，引用170張卡。影片/實作缺漏保留於card與open_card_gaps，不等同缺全文；兩則決策為collected_or_merged（有限靜態參考），不保留模糊handoff。
- 原作者均為Leviwoyun，不是Kubai；本輪未發現可確認的Kubai轉帖ID，不虛構Kledger來源。原作者metadata與素材核對證據見 `/tmp/dec03-saved-report.json` 與卡片 `evidence.json`。未修改Kledger、patterns、Git或KB。


### 2026-12-04 主線共享缺漏同步

003官方全文已恢復、教程索引集合頁與Icons作者說明已整合；本來源所引用卡片的當前缺漏以JSON及卡片frontmatter為準。缺影片、未測操作與未核對授權版本均不因原文恢復而解除。

本次分類補核：HeyPCB、Editroom及EngiAxis Connector有官方公開服務／分發證據，標product；更新說明動畫、詞彙／HTML教學與未確認交付的Forma GUI仍標concept。分類不以是否本次操作為依據，現行版本與影片對應仍未驗證。


## 2026-12-11：saved-source 唯讀增量核對

- 唯讀重算132份 X-*.md SHA-256：僅新增 `X-2026-12-11.md`，131份舊檔未變、無刪除；1043個 canonical status ID 不變，今日沒有可驗證的新／變更帖子線索。
- live `read_thread` 最新完成 turn `01a263e8-b588-7071-acb3-f3478d09b104` 確認 Dec11 仍因 Chrome 擴充逾時中斷；兩列表均未掃描，登入／驗證狀態未核實。**Dec8–11 實際新增量未知**，保留 Dec7 成功邊界，不記為 X 無更新。
- 唯讀掃描全部 cases 與 K 台帳的 canonical ID；新增候選集合為空，沒有重複建卡或新增 K 交接項。18則歷史 pending 無已知條件變化，未盲目重試刪帖、停權或相同全文障礙；原缺漏與先前核對日期完整保留。已檢視 `/tmp/qiuge-dec09/fetch.py`，本輪沒有需要重用的請求。
- 新增0張、合併0張、下載0份素材、原文／媒體請求0次；361候選維持221收錄／合併、122排除、18待查，共引用186張卡片。本輪不產生未經原文與媒體核對的卡片，未保留原始影片或完整提示詞。
- 僅更新本來源兩份台帳與暫存報告；KB、K、patterns、記憶、automation與Git均未操作。內容台帳核對無應用功能變更，以SHA、JSON計數、canonical集合與寫入範圍驗證。證據及精確計數：`/tmp/dec11-saved-report.json`。


## 2026-12-12：saved-source 增量與 lossless 有界補查

- 唯讀重算133份來源SHA：新增 `X-2026-12-12.md` 僅為中斷紀錄，132舊檔未變、無刪除；1043 canonical status ID不變。live `read_thread` 最新完成 turn `01a2690c-733c-7da1-a873-1182a355682f` 確認擴充可列分頁，但開收藏及讀既有X分頁均逾時；兩列表未掃描、登入／驗證未核實。**Dec8–12新增量未知**，保留Dec7成功邊界。
- 讀過指定lossless helper後，僅選MinLiBuilds `2055980925452968351` 與Vane `2129450720747466978` 各一次精確作者/status官方重試。MinLi三個文章版本均無全文，維持pending；Vane四版本中一個恢復90 blocks／2665字元全文，未再以最後的preview覆蓋rich版本。
- 新增 [dinggao分屏預覽與複用工作台](../cases/dinggao-component-preview-reuse-workbench/case.md)：讀完整文章，實看4張圖、兩段7.2秒影片各5張取樣；保留兩圖與六影格。預覽、速度控制、畫框與四種複用頁籤可見；未實測操作、複製、付費或生成，影片觸發與阻尼參數未驗證。原始「点赞、收藏」、文章與status ID、發布時間、response及媒體SHA記於JSON／evidence。
- 全cases與K台帳唯讀canonical去重，另查產品與流程，沒有同流程卡；既有同作者術語／復刻方法不當成本產品重複。新候選0、歷史補收1、新卡1、更新既有卡0；361候選為222收錄／合併、122排除、17待查，引用187張卡。
- 完整提示內容已從暫存文章移除；本輪原始影片與多餘取樣已刪除。來源彙總、記憶與排程保持唯讀。內容更新無應用功能變動；新卡及追蹤檔由主線整合，並以SHA、JSON計數、來源／素材與寫入範圍驗證。

## 2026-12-17

新增 [漸進披露](../cases/ian-progressive-disclosure-options/case.md)、[版面術語](../cases/awe-layout-pattern-vocabulary/case.md)、[雙語字幕](../cases/orange-ai-bilingual-subtitle-overlay/case.md)，並掛接既有 030。Nate 網頁 iOS 影片待核對。原文與影片取樣以 JSON 台帳記錄。

## 2026-12-18

新增 Vitro 來源掛接 [既有卡片](../cases/vitro-icon-workbench/case.md)，沒有重複建卡。其他四則為 CI、訂閱、寫作工作流與 API 能力評論，未見具體產品介面方法。歷史待核對佇列保留。

## 2026-12-19

新增 [WeduBoard 圈選與題卡](../cases/weduboard-lasso-question-review/case.md)。Jimmy 的設計規範文章及 Eze 的記憶工具文章未取得完整原文與畫面，保留待核對。Kubai 官方首頁此次讀取未取得時間線，官網最新篇號仍為 033；031 原帖仍待定位。

## 2026-12-20

唯讀核對全部 139 份來源雜湊，新增 X-2026-12-19.md，舊檔無變更。上游最新完成回報新增五則、雙來源一則，兩頁跨成功邊界。五則官方 oEmbed 分別為數學啟蒙、SEO 接法、廣告 API 額度、程式碼協作與語音模型組合，未見具體介面方法；新增 0 張、補充 0 張。既有待核對項保留。

## 2026-12-21

新增 [語音助手狀態](../cases/leo-duplex-voice-assistant-states/case.md)及 [ChatGPT 生成式介面](../cases/chatgpt-intelligent-ui-composed-answers/case.md)，語音開源說明併入同卡。三則無具體介面方法的來源排除，Thilon 長文待核對。上游兩頁跨成功邊界，七則新增、兩則雙來源。

## 2026-12-22

唯讀核對新增 X-2026-12-21.md，既有 140 份雜湊未變。新增 [Lumi 圖表回答](../cases/lumi-interactive-generated-answers/case.md)與 [DuplexVoice 話輪](../cases/duplexvoice-turn-taking/case.md)，補充 [OpenAI Intelligent UI](../cases/chatgpt-intelligent-ui-composed-answers/case.md)來源 1 張。其餘四則為 API、發布與模型觀點，未見具體介面方法。上游兩頁跨舊邊界，新增七則、一則雙來源。Lumi 互動、DuplexVoice 實機與介面素材仍待驗證。

## 2026-12-23

新增 [Nian 串流介面測試](../cases/readex-streaming-ui-test/case.md) 1 張，補充 0 張。課程與記憶方案各一則排除。新增歸檔一份，舊檔雜湊核對；上游三則點讚，收藏無新增。

## 2026-12-24：唯讀增量篩查

- 新增 [daisyuisdk 串流生成介面](../cases/blues-daisyui-generative-ui/case.md)與[本機語音模型管理清單](../cases/local-speech-model-options/case.md)兩張；將觀默 `2135564550095142988` 合併到[既有 028 並行任務反例](../cases/kubai-999-028-layout-shift/case.md)，因它分享的是同一段原作影片。
- 另外七則官方原文及其附圖／影片核對後未見具體 UI/UX 方法。影片和截圖只作本輪篩查，不保存不相關素材。
- 唯讀 SHA 核對 142 份舊彙總未變；新增 `X-2026-12-23.md` 一份。當日 10 個 status ID 均按原始「点赞」記錄，詳細來源、處理決策、素材證據及缺漏見 JSON。


## 2026-12-24 輸入檢查與三則指定歷史補查

- 新輸入 `X-2026-12-24.md` SHA-256：`6ba8eb70b40f1fcaf6c72f0dc3d707271e05df23a35ab44df2108a0316c86ca1`。內容只有 Chrome 插件與讀取窗口連續逾時紀錄，兩列表未掃描；status ID 為 0、實際新增量未知。這不是零新增證據，成功邊界為 2026-12-23（已核對上游完成回報）。
- 僅對指定的三則歷史 ID 各做一次官方 oEmbed 與媒體重試。三則 oEmbed 均 HTTP 200；影片使用 Mozilla/5.0 User-Agent 與 `https://x.com/` Referer 均 HTTP 200，並已抽樣檢視。
- `2131332432007950709` 顯示公眾號對標庫的內容、指標與設定畫面；`2130857062200680552` 顯示 Liquid Glass 元件；`2129818387123749269` 顯示 Oil UI 生成頁面。三則都保留 `pending_verification`，因只做影片抽樣，未完整逐幀核對或操作，介面行為及版本差異仍有缺口。
- 沒有新增或修改案例，沒有觸及 Kubai 檔案或 Git。

## 2026-12-25 歷史素材補收

新增 [公眾號對標庫](../cases/wechat-benchmark-dashboard-overview/case.md)與 [Liquid Glass 元件圖鑑](../cases/liquid-glass-component-specimen-gallery/case.md)兩張，補充 0 張。影片取樣支持畫面配置，操作、資料口徑與完整狀態仍待驗證。Oil UI 影片僅呈現成品比較，生成流程差異待核對。新輸入無貼文資料，當日新增量未知。

## 2026-12-26 增量篩查

唯讀核對 145 份歸檔，新增 `X-2026-12-25.md`，舊檔雜湊未變。上游已補掃跨過 12/23 邊界，10 則新增，其中 3 則雙來源，成功邊界推進至 12/25。

新增 [播放器設計規範對照](../cases/jack-design-system-shared-player-specimens/case.md)、[訂閱日曆](../cases/idea-subscription-calendar-overview/case.md)、[Animate UI 元件預覽](../cases/animate-ui-motion-primitives/case.md)三張。Ian 的日曆重現併入同卡，補充一張；六則缺少具體設計方法而排除。影片取樣與官網核對範圍、來源與缺漏見 JSON 和各卡片。

## 2026-12-28 歷史補查

新增 [Peach Canvas](../cases/peach-canvas-simulator-review/case.md) 1 張，補充 0 張。官方 oEmbed、文件與首頁畫布配圖支持佈局描述，原帖影片完整流程仍待核。HTML-in-Canvas 轉述的官方嵌入仍截斷，保留待核。兩則來源的待核狀態均保留。

## 2026-12-30 增量檢查

唯讀核對 149 份彙總 SHA-256，無新增、修改或缺失檔案。本輪新增卡片 0、補充 0。12/29 上游掃描失敗，實際新增量未知；32 筆待核維持原狀，成功邊界仍為 12/28。


## 2026-12-31 增量檢查

唯讀核對新增 `X-2026-12-30.md`，17 個不同 status ID。新增 [Nyatabi 操作分流](../cases/nyatabi-agent-operation-controls/case.md)、[Multica Projects](../cases/multica-project-lead-agent/case.md)、[Mobile Runner](../cases/mobile-runner-cross-device-agent-testing/case.md)、[Nudge 通知清單](../cases/nudge-topic-notification-inbox/case.md)共 4 張，補充 0 張。12 則未提供具體設計方法。Orange AI 剪輯長文無法取得，保留待核。

上游檔案沒有跨過舊邊界的掃描完成紀錄，成功邊界維持 12/28。Multica 影片回應 403，改核對官方倉庫圖片。Nudge 私人通知明細未保存。各來源與缺漏見 JSON。

## 2027-01-01 增量檢查

唯讀核對 151 份彙總，新增 `X-2026-12-31.md`，舊檔未變。八則核對官方嵌入及可取得媒體，新增 [Quiet](../cases/quiet-research-notes-board/case.md)與 [Video Studio](../cases/video-studio-agent-review-timeline/case.md)兩張，補充 0 張。六則未見具體介面設計方法。

Quiet 圖片來自官方 README，Video Studio 保留原帖四張附圖；實際操作未驗證。上游兩列表是否跨越舊邊界仍未知，成功邊界維持 12/28。逐帖決策與缺漏見 JSON。

## 2027-01-02 增量檢查

唯讀核對 152 份彙總，新增 `X-2027-01-01.md`，舊檔雜湊未變。兩則均核對官方嵌入及影片抽樣，新增 [VoiceDive](../cases/voicedive-voice-desktop-control/case.md)與 [Mira Live](../cases/mira-live-mobile-remote-desktop/case.md)兩張，補充 0 張。

VoiceDive 影格裁切至語音浮層，Mira 桌面畫面已像素化保護個人資訊。實際連線與操作未測。上游成功邊界維持 12/28，兩列表是否完整掃過仍未知。
