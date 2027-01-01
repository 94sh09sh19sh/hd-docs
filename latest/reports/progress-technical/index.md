# 血液透析平板照護輔助系統 — 技術進度報告

**適用讀者**：接手或協作的工程師

**報告日期**：2027-01-01

**版本**：迭代 55 完成（1214；收案名單：研究參與多「未收案」、登記收案與補登、已退出選保留的重新收案（新權限 `research:enroll`、2 條路由）、未收案的不寫生命徵象與院方數值與檢驗、不能錄音、人工輸入擋、平板看營運參數、研究取出在快照上拿掉未收案與選刪除還在等的病人並出未收案的單位層級筆數；判斷集中在 `ParticipationPolicyService`，整套掛在營運參數「收案名單」後面、預設關著（清冊 Q-45 沒答）；多 2 條路由、2 種稽核動作、1 個權限碼、2 個營運參數、1 支只加欄的遷移）；迭代 54A 完成（1214；改部署到 Linux 主機的準備：範本與註解兩種主機都寫、兩個讀檔附加檔加附加群組 `HD_HOSPITAL_FILES_GID`、抓取腳本 `hd-hospital-fetch` v0.4.0（systemd timer）、開發機 WSL2 的 Ubuntu＋Docker Engine 演練環境驗過四個假設；路由、表、遷移不變）；迭代 53.2 完成（1214；稽核 G2 錄音與退出研究：撤回錄音同意時選已錄的錄音刪除或保留（`speech_consents.withdraw_recordings`）、事後刪單則錄音（每則只留誰何時，2 條路由）、自寫 FLAC 無損壓縮原音並解回比對才刪段落（`voice_audio_archives`、60 秒排程）、系統狀態的原音總量、病人退出研究（新權限 `research:withdraw`、3 條路由；綁定解除、錄音同意撤回、院方同步與檢驗讀檔跳過）、病歷號有金鑰雜湊的排除名單（`research_exclusions`）、選刪除 24 小時後照共用清單整人刪除並留無識別墓碑（`patient_erasure_tombstones`、60 秒排程）、刪除清單守門 `check:erasure`；多 5 條路由、3 張表、5 種稽核動作、1 個權限碼、1 支只加表與欄的遷移）；迭代 53.1 完成（1213；稽核 G2 計分、遊戲指標與設定：「有玩任一款遊戲的療程比例」加連點成畫（啟動時記一筆定義變更）、觀察期與已計分期間重疊照舊放行但回重疊清單、獎勵制度關著的時段不計分（`reward_periods.exclude_paused_spans`，已結算的不重算）、已結算期間接受更正時件數一起重算、麻將每桌彙總表 `mahjong_table_summaries`（完成那一步同交易寫、舊的桌由啟動時的背景工作補算，狀態評估彙整改讀它）、臨時密碼 7 天內有效（由 `password_reset_at` 算，沒有新欄）、院方可能範圍與人工輸入允許範圍可調（`clinical_value_ranges`，2 條路由）；多 2 條路由、2 張表、1 種稽核動作、2 支只加表與欄的遷移）；迭代 53 完成（1213；稽核 G2 求助與院方同步：下機或逾時時沒人接手的求助留著標「平板已收回」（`binding_released_at`）、護理端串流條數與 `nurseOnline`、沒人接手再響一次的 15 秒排程（`reminded_at`）、平板依沒人在看／緊急／逾時提示呼叫鈴、低收縮壓低門檻不高於高門檻、同類求助一律併入且急迫度只升不降、補改結果時草稿補建／作廢（`nursing_records.voided_at`）／恢復、有平板時結束體重太早或體重差太多先待確認下機（1 條路由）、適足性的檢驗值只有採檢日時比同一院內日、換床被擋時兩台互換就對調床號其餘標不一致；多 1 條路由、6 種稽核動作、3 個營運參數、1 支只加欄的遷移，表數不變）；迭代 50 完成（1205；稽核 G8 測試、工具與結構：GitHub Actions 跑 `npm run gate` 靜態那一半、`packages/shared` 80 項 `node:test` 單元測試接進 gate、驗收假通過寫法清掉與稽核斷言綁本次資料、競態與全路由越權驗收（找到並修好登入暫停、改密碼、綁定到期等五個問題）、文件工具的敏感掃描與同步凍結把關、壞掉的 JSON 本文回中文、護理端輸入框與顯示照伺服器時區、遊戲補送收成 `game-flush.ts`、根目錄 `.mjs` 型別檢查入口；沒有新路由、表、遷移與稽核動作）；迭代 52 完成（1205；稽核 G1 傳輸加密那一半：護理端比照病人端走 HTTPS 並同源轉送 `/api/`、後端的埠只綁主機本機、伺服器憑證到期警示與外殼安裝檔核對值（2 條路由）、`shell.pin` 釘 commit；沒有遷移）；迭代 51 完成（1205；稽核 G1 帳號那一半：帳號停用、恢復與重設密碼（新權限 `nurse:account-manage`，護理長與護理站管理者；4 條路由；`nurses.password_reset_at`）、登出清空即時層與晚到回應丟掉、所有登入失效的 401 統一回登入、總覽螢幕顯示用角色 `WALL_DISPLAY`；多三種稽核動作、一個權限碼、一種角色、一支遷移）；迭代 49 完成（1205；稽核 G5、G6 AI 內容、指標與院方資料、資料層：AI 閘道呼叫端金鑰與請求上限、撤回錄音同意立刻停錄、床邊原音序號＝秒、已核可衛教可撤下（`WITHDRAWN`，1 條路由）、跑馬燈同時核准與草稿匯入放進交易、初稿與 SOP 回答的數值比對（`ai_invocations.fact_check_dropped`）、適性出題第二順位；遊戲使用率分母看開關、連點成畫時鐘換算、圖 4 跨期間結案、相簿依顯示的版本判、對外報表比對範圍與 CSV 防護、結算回覆小撇步先讀後寫；匯入時間解析、班表重建與床位衝突、病歷號正規化、檢驗補讀、同步整體逾時、七處外鍵改 `RESTRICT`（重建 5 張表）、護理師精簡欄位、備份逾期旗標；多兩種稽核動作、兩支遷移）；迭代 48 完成（1205；稽核 G7 伺服器、容器與設定：compose 補列 14 個設定值並加三方對齊檢查、本文上限只對兩支匯入放寬、helmet 明寫、轉送收尾與第一位元組逾時、網頁安全標頭（完整 CSP 先 Report-Only）、逐字稿端點跟開關、被拒絕的存取寫稽核（`ACCESS_DENIED`、`DEVICE_AUTH_FAILED`，有節流）、正式環境 `JWT_SECRET` 至少 32 位元組、版本標記取 `HD_IMAGE_TAG`、磁碟量資料庫與備份目錄取小、容器唯讀與資源上限與健康檢查、閘道獨立網路、Node 24 與基底摘要與 Python 雜湊、`.dockerignore` 子目錄、`check:container` 讀合併設定；多兩種稽核動作，院內要重建全部映像）；迭代 47 完成（1205；稽核 G3、G4 平板與求助、護理端：換人與換版清乾淨（`session-steps.ts`、`version-watch.ts`）、建置識別碼雜湊 public、送出時間改伺服器時鐘（`server-clock.ts`）與後端 `resolveRaisedAt` 夾回、床邊上傳排程、開機離線快照、IndexedDB 第 3 版、四款遊戲分包；規則門檻與營運參數交叉檢查、類別改組要確認並留稽核、壞輸入回 400／404、串流身分重查與寫入上限、營運參數記憶體快取、求助清單去重、規則定時比對先查比過沒有；護理端送出鎖與送出前對最新（`submit-guard.tsx`）、行內表單失敗不清空、空白文字、跑馬燈清空上下架、取消求助與改角色確認、草稿卡換則停頓、同事清單（`GET /shifts/colleagues`）、稽核查詢按查詢才送、預填 409、開關讀取失敗沿用、總覽音效監看、未簽核修改暫存、趨勢圖年份與斷線、三個千行管理頁拆檔、簡易版送出中件數；多一條路由）；迭代 46 完成（1205；稽核批次 F：平板求助與問卷狀態改推送（`HELP_UPDATED`、`SYMPTOM_ACCEPTED`）、串流連著時輪詢 30 秒、串流看門狗、最後上線時間 30 秒內不重寫；唯讀連線 N 條（`SQLITE_READER_CONNECTIONS`）、平板與重查詢改走唯讀、交易等候 10 秒、11 個索引、distinct 改 groupBy；成效儀表板與獎勵總覽在資料庫彙總、`reward_periods` 存件數；衛教輪播清單只帶 30 天內的退回（`GET /carousel/items/history`）、臨床數值查詢加 `codes`、`since`；shared 可搖樹、護理端 15 頁分割、字型拆兩檔、Service Worker 離線殼層（院內 http 不生效）、四款遊戲同步收成 `game-sync.ts`；「當地今天」收成 shared `local-day.ts`、刪 37 個死匯出、後端專用值搬到 `@hd/shared/server`；多兩支遷移、一條路由）；迭代 45 完成（1204；稽核批次 E：求助狀態轉換改條件式寫入（409 `HELP_REQUEST_STATE_CHANGED`）、未接手的同類求助合併；錄音同意與臨床數值現行版本加部分唯一索引，綁定解除、床位分配、調班核示查與寫同一交易；院方同步零寫入示警、四種數值共用資料時間、開始時間更正不重複、生命徵象更正留前一版（`dialysis_vital_revisions`）、讀檔模式剛配平板或上一輪失敗照樣補；AI 佇列巡檢回收、優先順序、每件工作總時限與送模型次數上限，SOP 查詢改非同步（`GET /sop/queries/:id`）；計分的認領、期間重疊、AI 退回、計分起點；取出指令八則（對照目錄、中斷清理、CSV 防公式等）；多一張表、三支遷移、一條路由、一種稽核動作）；迭代 44 完成（1204；稽核批次 D：登入連錯暫停與每來源上限、首次登入改密碼由後端強制（正式環境一律）、登入階段閒置逾時與護理端閒置登出、分頁之間的登入狀態同步、名冊與系統帳號保護；平板重發金鑰（`POST /devices/:id/rotate-key`）、停用與報廢擋裝置驗證、跨綁定重送回 409；正式環境 onprem 推論端點只准院內位址（後端與 AI 閘道）、`check:egress` 涵蓋全部相依與疊加檔並加 `--config-dir`；多一支遷移、一條路由、一種稽核動作；傳輸加密與帳號停用重設待決定）；迭代 43 完成（1204；稽核批次 C：`npm run gate` 一鍵跑型別檢查（含後端驗收腳本）、`check:all` 與全部靜態驗收，`verify:all` 照清單分層、API 層自己起臨時後端；API 驗收擋非本機與正式環境；135 個 DTO 綁 shared 型別並加鍵集合比對；全域例外過濾器（唯一鍵衝突 409）、`X-Request-Id` 與結構化存取日誌、健康檢查多回版本與資料庫延遲；沒有新表、新遷移、新路由）；迭代 42.1 完成（1204；`@hd/shared` 兩組常數的目標、實際脫水量上限 8000 → 15000 mL（院方的可能範圍與人工輸入），體重 20.0～200.0 kg 定案；沒有改規模）；迭代 42 完成（1202；院方數值多一級「明顯填錯」：超出可能範圍的照寫、照顯示，病人端加一行提示、護理端標「院方數值待確認」，判斷規則、適足性、體重差不拿來算，結束體重不算下機；判斷只在 `@hd/shared` 一處、讀取時算不存旗標；多一種稽核動作，沒有新表、新遷移、新路由）；迭代 40 完成（1202；稽核批次 A：總覽快取每 30 秒定時核對、推播失敗補發、跨午夜療程留在總覽與規則比對、平板兩層錯誤邊界與求助失敗路徑、護理端共用的病人範圍載入、AI 初稿綁定預填；多一個營運參數，沒有新表、新遷移、新路由）；迭代 41 完成（1202；稽核批次 B：更新與還原腳本雜湊改串流、遷移前不用新版 Client、還原前檢查殘留檔、正式環境擋破壞性指令、排程備份補做、相依套件鎖定檔更新；沒有新表、新遷移、新路由）；迭代 39 完成（1201；公告與院內衛教拿掉 AI 生成、改護理師直接寫（院內衛教要選附錄 C.6 主題，「你知道嗎」照舊 AI），護理紀錄的 AI 初稿在記錄建立時就自動排程（含結案自動建立的求助處置，交易結束後才排）；沒有新表、新遷移、新路由）；迭代 38 完成（1201；資料取出的假名化級加 `--hb-compatible`：病人表的病歷號換成和實驗室 Hb 資料相同的代號，與實驗室原始程式逐筆相同、跨次取出相同；金鑰由實驗室保管人當場輸入、不存主機，這一欄不記對照表；`export_runs` 加兩欄的一支遷移；表 111、遷移 38、路由 248）；迭代 37 完成（1201；AI 閘道處理思考型模型：思考預設開到最高、輸出上限另加思考額度、只回傳回答，被截斷或空白照實記成失敗；`config.yaml` 多 `reasoning`、`reasoning_budget_tokens`；表、遷移、路由不變）；1201 隨版本帶入的跑馬燈草稿改由實驗室模型重寫（13 則；資料檔與產生腳本，規模不變）；迭代 36.1 完成（1126；compose 常駐服務 `restart: always`，Quit Docker Desktop 或重新開機後服務自己回來；`check:container` 加一條；表、遷移、路由不變）；迭代 36 完成（1125；護理端意見表單連結：營運參數多一個文字參數「意見表單網址」（`operational_settings` 加一欄 `text_value`，只加一欄的遷移），護理端專業版右上角與簡易版登出旁一項「意見」，網址空白就不出現、新分頁開、不帶參數；系統本身不連那個網址；表 111、遷移 37、路由 248）；迭代 35 開發機部分完成（1125；床邊對話轉成護理紀錄的句子：臨床組與「還沒選」送出後錄床邊對話、停了整段轉寫，AI 挑出原句放在求助處置草稿旁、護理師按「加入」才進草稿；語氣、聲音事件、推估的到床邊只存不顯示；護理人員錄音同意由系統管理者登記；1125 兩個決定：SenseVoiceSmall 跟著辨識端點走（DEP-16 不開例外）、護理人員同意看「整台」；五張新表、開關「床邊對話記錄」預設關；表 111、遷移 36、路由 245）；迭代 34 開發機部分完成（1124；「其他」按住說話與語音閘道：病人端按住說話、錄音同意登記、新服務語音閘道、四張新表、外殼 0.4.0；1124 四個決定定了：契約不升版、外殼打 `v0.4.0`、DEP-16 不開例外（切句交給辨識端點）、原音存原始 PCM，真模型 1125 在實驗室 3090 量過（開 VAD 回字約 0.3 秒、靜音生出句子 0 次；只留 Breeze-ASR-26、音量門檻改 50、詞庫改短詞），對真實病人錄音要院內辨識端點；表 106、遷移 35、路由 236）；迭代 33 完成（1124；求助一點送出與倒數自動送出：類別一點就送出、改急迫度與類別都更新同一則，倒數跑完送出系統類別「病人還沒選」（緊急），倒數期間回首頁只記稽核；開關預設關、營運參數 8 秒（5～15）；`help_requests` 加三欄的一支遷移，表 102、遷移 34、路由 230）；迭代 32.3 完成（1124；維運小修正：院方數值被擋的稽核同一次療程、同一欄、同一個值與原因只記一次，`db-update` 分開印能登入的帳號與系統帳號，部署範本與 compose 只改註解；沒有遷移，表 102、遷移 33、路由 228）；迭代 32.2 完成（1124；院方的理想體重、目標脫水量、結束體重、實際脫水量超出常見範圍照寫，只擋負數與讀不懂的值，四個值分開判斷；沒有遷移，表 102、遷移 33、路由 228）；迭代 32.1 完成（1111；三班時間：「未更新」提示時段預設 8～23 時、工作量歸班改照 12:45、17:45，療程的分班界線照留；一支只改值的遷移，表 102、遷移 33、路由 228）；迭代 32 完成（1111；院方資料改讀檔：本系統只讀主機上兩支抓取腳本的資料夾、唯讀掛載，透析清單讀當天段落合起來照舊同步，檢驗資料第一次有來源、開關關著不出現；表 102、遷移 32、路由 228）；迭代 30.5 完成（1111；連點成畫點數由少到多與揭圖：遊戲模式 8～25 點、圖版面 `P-` 開頭 20 張、標準模式與 R1 不揭圖、練習期內不排標準模式；沒有遷移與新端點，表 101、遷移 31、路由 226 不變）；迭代 30.4 完成（1110；連點成畫 B 部分：標準版 A 點完接圓、方交替的 50 點，一支只做加法的遷移，表 101、遷移 31、路由 226 不變）；迭代 31 完成（master；連點成畫之三——常模對照：規則引擎第五項、常模表另開一張表、教育年數由護理端登記、真實病人擋在每一次查表，只對合成資料執行）；迭代 30 完成 A 部分（連點成畫之二——標準模式的時窗與固定版面 A1～A4、快照第 2 版、護理端跟自己比、五個營運參數；B 部分等 Q-40 第 2 題）；迭代 29 完成（連點成畫之一——遊戲模式、兩張新表、伺服器重算點擊、護理端只多「本月連點成畫 N 盤」；迭代 28 蒐集資料的完整取出——欄位的匯出分類與 `check:export`、院內主機上只讀的取出指令與一次性的 `data-export`、取出紀錄與系統管理唯讀頁；迭代 27.2 病人平板進度條寫出剩餘時間與結束時間、血壓單位；迭代 27.1 病人平板頂列固定一列、任務醒著才自動出現、`demo:patient` 午夜前後照常跑；迭代 27 病人平板固定橫放、麻將放寬到 4×12；迭代 26 管理儀表板的資料補齊與圖、對外報表的修正、處理者指名與「獎勵制度」開關）

**Repo**：`94sh09sh19sh/hd-tablet-care`

## 摘要

- 報告日期 1214，對應迭代 55 完成（master；55 多兩條路由、兩種稽核動作、一個權限碼、兩個營運參數、一支只加欄的遷移，表數不變；54A 只改註解、設定範本與兩個讀檔附加檔，54B（2027-01-01）只加現場腳本，規模都不變；53.2 多五條路由、三張表、五種稽核動作、一個權限碼、一支遷移；53.1 多兩條路由、兩張表、一種稽核動作、兩支遷移；53 多一條路由、六種稽核動作、三個營運參數、一支遷移，表數不變）；迭代 50 完成時含迭代 49、51、52（52 多兩條路由，50 沒有改規模）；37、39、41、42.1、43 沒有改規模，38 只多一支遷移，40 只多一個營運參數，42 只多一種稽核動作，44 多一支遷移、一條路由、一種稽核動作，45 多一張表、三支遷移、一條路由、一種稽核動作，46 多兩支遷移、一條路由，47 多一條路由，48 多兩種稽核動作（47、48 都沒有遷移），49 多一條路由、兩種稽核動作、兩支遷移，51 多四條路由、三種稽核動作、一個權限碼、一種角色、一支遷移；寫給接手或協作的工程師
- 需求來源六份，衝突時以實作規格書為準（資料庫使用規範、部署規範優先權等同），動工前至少讀前三份（第 1 節）
- 七條不可違反的約束：前端不碰資料庫、身分驗證自建、存取控制在後端、業務邏輯不嵌資料庫語法、測試資料虛構、零院外連線、模型呼叫一律經 `AiGatewayService`（第 3 節）
- 迭代 55 完成時的規模：269 條路由、117 張表、198 種稽核動作、34 個權限碼、9 種角色、28 個功能開關、57 個營運參數（56 個整數、1 個文字）。迭代 54A 完成時（與 53.2 相同）：267 條路由、196 種稽核動作、33 個權限碼、55 個營運參數，其餘相同。迭代 53.1 完成時：262 條路由、114 張表、191 種稽核動作、32 個權限碼。迭代 53 完成時：260 條路由、112 張表、190 種稽核動作，其餘相同。迭代 52、50 完成時的規模：259 條路由，其餘同迭代 51（52 多兩條路由，50 沒有改規模）。迭代 51 完成時的規模（36.1、37、39、41、42.1、43 沒有改規模，38 只多一支遷移，40 多一個營運參數，42、44、45 各多一種稽核動作、48、49 各多兩種、51 多三種，44、45、46、47、49 各多一條路由、51 多四條，45 另多一張表，51 另多一個權限碼與一種角色）：257 條路由、112 張表、184 種稽核動作、32 個權限碼、9 種角色、28 個功能開關、52 個營運參數（51 個整數、1 個文字；第 6 節「規模」）
- 已完成範圍：迭代 24～55 在第 6 節，迭代 1～23 收進子文件《技術端進度報告之一》
- 第 7 節高風險三項：1010 迭代 18 完成實作，對真實病人開啟仍要 Q-02、Q-03；1028 迭代 31 加第四項（連點成畫常模對照），另要 Q-40 第 1、3 題
- 第 9 節已知粗糙處八項，第 1、7、8 項已解除（第 1 項重複病歷號回 500 由 1204 迭代 43 的全域例外過濾器解除）；授權判斷本身沒有問題
- 第 12 節下一階段（首波試用前的待辦，1201 改寫）、第 13 節每次動工前的自我檢查

> **1010 補記**：同一天完成**迭代 17.8**（護理紀錄移到主列、DART／SOAP 分段與複製貼上、緊急回報的圖示自畫）、**迭代 18**（規則引擎與三項高風險功能，加上適足性推估）與**迭代 18.1**（書面確認閘門從 `.env` 改放進系統管理、四條規則換成依文獻選的建議門檻），見第 6、7 節；同日再完成**迭代 19**（管理儀表板、獎勵制度與對外揭露：資料分級守衛、十張新表、23 條路由、對外展示環境），見第 6 節「迭代 19」；遊戲化寫成兩份其他文件並排成迭代 20～23，同日完成**迭代 20**（遊戲化之一：平板現有功能的遊戲化——完成記號、我的衛教小本子、病友小撇步、跑馬燈的「你知道嗎」、被聽見的回覆；三個開關、三張新表、8 條路由），見第 6 節「迭代 20」；同日再完成**迭代 21**（遊戲化之二：透析小花園、送花、共同花園——平板與後端跑同一支計算、斷線照序號補送、JSON 盤面快照的唯一例外、程式產生的植物插畫；三個開關、六張新表、8 條路由），見第 6 節「迭代 21」。
>
> **1011 補記**：完成**迭代 22**（遊戲化之三：麻將連連看——保證有解的發牌、最多轉兩個彎的連線、卡住自動重排、CC0 牌面清過 SVG 並改深棕；今日牌局與人數門檻；狀態評估彙整讀的時候才算；社工、醫師兩個唯讀角色與「病人詳細資訊」一頁；兩個開關、`game_events` 加十二欄、6 條路由），見第 6 節「迭代 22」。
>
> 同日再完成**迭代 23.1**：迭代 23（記憶相簿）因為畫圖量大切成三次子迭代（《[迭代 23 的三次子迭代](https://94sh09sh19sh.github.io/hd-docs/latest/notes/iteration-23-split/index.md)》）。23.1 只有內容與圖：子文件《[記憶相簿的主題](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-album/index.md)》、`@hd/shared` 的 `album.ts`（起始 60 張的預設內容，還沒有程式讀它）、圖卡產生器 `scripts/album-art/`（白名單元素與屬性、全部避開紅色的色票）與第一批 30 張 SVG（`apps/patient-pwa/src/assets/album/`）、`verify:iteration23-1`；**沒有新的資料表、端點與畫面**。
>
> 同日再完成**迭代 23.2**：第二批 30 張 SVG（每個主題 5 張，照子文件第 4 節的順序接在各主題第一批後面），起始 60 張畫完、合計約 500 KB；`verify:iteration23-2`（由 23-1 複製，步驟 4 改成 60 張都要有圖檔，並比對產生器的順序與 `ALBUM_SEED_CARDS` 相同）。第一批沒有改；仍然**沒有新的資料表、端點與畫面**。
>
> 同日再完成**迭代 23.3**，迭代 23 做完：四張新表只做加法（`album_cards`、每一版 `album_card_versions`、選項 `album_card_options`、每看完一張的 `album_responses`）；預設 60 張啟動時只補資料表裡還沒有的代號；開關 8 上架中不到 60 張或有主題沒有時開不了；病人端相簿（不論對錯都翻、答案只用粗框、三個貼紙、每張跳得過、沒有「錯」與輸入框）；出卡順序沒有亂數、平板與伺服器同一支計算；共同記憶照最低人數門檻、「想起某個人」不彙總；護理端「可以聊的話題」與「記憶相簿的圖卡」（改字就是新的一版、下架隨時可以）；字型子集重做。後端路由 203 → 209 條、90 張表、150 種稽核動作、九個遊戲化開關到齊。細節在實作規格書 4.23。
>
> **1017～1018 補記**：完成**迭代 24**（遊戲化之五：花園與相簿的擴充，切成四次子迭代）。24.1 花 12 → 36 種、24 種小訪客的清單與插畫；24.2、24.3 相簿第三、四批共 60 張，120 張、十二個主題畫完；24.4 程式——種子袋每次療程補到 3 顆（`@hd/shared` 的常數、不是營運參數）、小訪客（平板點開花園時送一步 `LOOK`，一半的機會加保底、照花園編號算、沒點不離開）、花園快照第 2 版（第 1 版由程式升級）、花園圖鑑照分類排並列出空格、相簿圖鑑「我的相簿」（從作答算、空格連代號都不給）；一張新表 `garden_visitors`、`game_events.visitor_code`、一支新端點（210 條路由）。見第 6 節「迭代 24」
>
> **1018 補記（迭代 25）**：緊急通報三次子迭代同一天做完（實作規格書 4.25）。25.1 `realtime-context.tsx` 的 `pruneAlerts`；25.2 院方 API 多收十二欄（`dialysis_vital_records` 加四欄、新表 `dialysis_session_settings`）、`GET /help-requests/:id/bedside`、兩版共用的 `bedside-brief.tsx`；25.3 `nursing_records.source_help_request_id` 與記錄類型 `HELP_RESPONSE`、結案同一個交易建草稿、三支護理紀錄端點。路由 210 → 214、92 張表、151 種稽核動作
>
> **1018 補記（迭代 26）**：管理儀表板、獎勵制度與對外揭露的更新三次子迭代同一天做完（實作規格書 4.26）。26.1 指標 9 → 52 條（`METRIC_DEFINITIONS` 多 `section`、`countLike`、`shiftScoped`、`requiresAnyFlag`）、三張新表（`metric_definition_changes`、`device_connection_gaps`、`external_report_suppressions`）與 `external_report_baselines`、對外報表的次要遮蔽與跨報表比對；26.2 `dashboard-charts.tsx`（自己畫 SVG、不加套件）、可列印版；26.3 `REWARD_PROGRAM` 取代 `REWARD_SCORING`、`handler_declarations`、名冊身分、`/handlers` 六條、計分事件改讀指名。路由 214 → 221、97 張表、157 種稽核動作
>
> **1018 補記（迭代 27）**：病人平板固定橫放（實作規格書 4.27）。外殼的 `sensorLandscape` **迭代 10 起就在**，核對釘住的 v0.3.0 之後不改版、`shell.pin` 不動；病人端 `@media (orientation: portrait)` 七段拿掉；`MAHJONG_LEVELS` 在五級之後加 4×10、4×12（`MAHJONG_MAX_COLS` 8 → 12）；發牌原本 40 次放不下就落到「左右相鄰」的保險（4×8 有 35%、4×12 有 81%），改成先多試 40 次「深的先放」——原本放得下的牌面不變。新增 `verify:iteration27`；16、17-4、22 三支隨需求改（實作規格書之一第二十一次）。
>
> 本版由 0930 定版（迭代 14.5 時點）改寫。0930 之後的主要變化： **1001 第二次進院 B 級部分成功**——容器在院內主機上起來，護理端登入 `Failed to fetch`（`CORS_ORIGINS` 不放行護理端的來源），見部署手冊第二次進院紀錄、第二次進院紀錄之一； **1005 新版需求**：院方透析清單 API 全面取代手動輸入、輪播換成「本次透析」面板與跑馬燈、跑馬燈內容 AI 生成護理師核准，排成**迭代 15～17，同日完成**（實作規格書 0.5、4.13～4.15）。三個迭代都在模擬院方 API 上驗收；院方 API 的實際長相要第三次進院以探測工具看一次（實作規格書 4.19）。
>
> 0909 之後的完整脈絡：需求於 0910 改為 v2.0（SaMD 三項改為有條件納入、資料庫改 SQLite、封閉網路）；迭代 3～6 完成資料層遷移、AI 輔助內容、求助處理與班表、閒置輪播與檔案匯入；迭代 7～10 是第一次進院前的缺陷修正、介面重做、內容資料化與安裝包；**0922 第一次進院失敗之後**，迭代 11～14 把交付方式換成 Docker ＋ `git clone`、外殼 App 搬到獨立 repo、新增 Python 的 AI 閘道、介面極簡重設計，14.1～14.5 是實際操作後的修正。迭代編號在 0919、0926、1005 各重排一次：原「規則引擎」與「管理儀表板」現在是**迭代 18、19**，對照表見實作規格書 4.0.1、4.0.3、4.0.4。1010 沒有改號，新的事排成 17.8 與 20～23（4.0.5）。

______________________________________________________________________

## 1. 專案脈絡

需求來源在 `docs/requirements/`，共六份文件。前五份**優先權不同，衝突時有明確的裁決順序**：

| 文件                                                                                                                            | 角色                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [`srs.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/srs/index.md)                                             | 功能需求來源（FR 編號皆引用自此）。v2.0 共六組：P 病人端、N 護理端、M 管理與營運、X 對外揭露、S 系統、R 高風險控制措施 |
| [`implementation-spec.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/index.md)             | 範圍界定、技術棧與迭代 3～23 規劃，**衝突時以此為準**                                                                  |
| [`database-policy.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)                     | 資料治理強制規則，**優先權等同實作規格書**                                                                             |
| [`deployment-spec.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/deployment-spec/index.md)                     | 部署形態、環境界線與交付方式（0912 新增，0926 改版為 v3.0：Docker ＋ `git clone`），**優先權等同實作規格書**           |
| [`fde-assessment.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/fde-assessment/index.md)                       | 背景脈絡與選型理由                                                                                                     |
| [`open-questions.md`](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/index.md)                       | 唯一的待確認事項總表（Q-01～Q-38）。程式裡的暫定值多半對應其中一項                                                     |
| [`../notes/uiux-design-baseline.md`](https://94sh09sh19sh.github.io/hd-docs/latest/notes/uiux-design-baseline/index.md)         | 介面設計基準（0919 新增，0927 改為極簡方向）。**動介面前先讀**，可執行版在 `.claude/skills/hd-uiux/`                   |
| [`../reference/kiosk-shell-contract.md`](https://94sh09sh19sh.github.io/hd-docs/latest/reference/kiosk-shell-contract/index.md) | 病人端外殼 App 契約（0927 新增）。外殼在另一個私人 repo，兩邊只靠這一份帶版本號的契約對齊                              |

動工前請至少讀完前三份。這個專案有不少「看起來繞路」的設計，幾乎都源自這些文件的硬性約束。系統實體與邏輯架構見[架構圖](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/architecture-diagrams/index.md)（**2026-09-29 依 0926 改版重繪**：應用伺服器改為 Docker 容器・`git clone`，後端與 AI 推論端點之間多一格 AI 閘道服務，過渡期的線改為「開發機 → SSH 通道 → 實驗室個人容器裡的 AI 閘道」，並把建置期才有的對外連線與執行期零連外分開畫；**1005 補上迭代 15、16**：臨床資料匯入改標院方資料同步、平板多一條院內 SSE，兩張圖都只改標籤）。圖片走 repo 相對路徑，文件站上就是 repo 裡的這兩個檔案。

______________________________________________________________________

## 2. 架構

```
v0/
├── apps/
│   ├── api/            NestJS — 後端唯一入口：身分驗證、裝置綁定、症狀回報、緊急通報、
│   │                            即時狀態、稽核、MDM／模型／臨床資料三個介面層、功能開關、
│   │                            備份、背景佇列、衛教、回饋、護理記錄、適足性、SOP 查詢、
│   │                            院方資料同步（迭代 15）、病人端首頁的面板與跑馬燈（迭代 16）；
│   │                            另有模擬院方 API 與探測工具兩支獨立進入點（迭代 15）
│   ├── nurse-pwa/      React PWA — 護理站主控台（專業版）、簡易版工作台（simple/）與常駐總覽螢幕（:5173）
│   └── patient-pwa/    React PWA — 病人端平板 Kiosk，裝在外殼 App 裡（:5174）
├── packages/
│   └── shared/         前後端共用型別、常數與業務規則（@hd/shared），含外殼契約 kiosk-shell.ts
├── services/
│   ├── ai-gateway/     Python（FastAPI ＋ LangChain）— 後端與推論端點之間的轉送，迭代 13
│   └── shell-builder/  在院內主機上離線建置、簽章外殼 APK 並寫下載頁，迭代 12；shell.pin 釘住外殼版本
├── deploy/             hospital.env.example — 院內部署的設定範本（只列容器需要的變數）
├── Dockerfile、docker-compose.yml   正式部署與開發機部署實測共用，迭代 11
├── scripts/            盤點腳本（check:*）、圖示與字型產生、文件站同步
└── docs/               需求、報告、參考、測試與部署文件
```

npm workspaces monorepo，另有兩個容器服務。約 58,500 行 TypeScript（版控內全部 `.ts`／`.tsx`，含驗收腳本與產生的圖示資料；用同樣的計數方式，0930 時約 50,800 行、0923 時約 44,600 行）＋約 900 行 Python（AI 閘道）。 compose 另有一個只在 `simulation` 設定檔才起來的 `hospital-api-sim`（模擬院方 API，與 `api` 同一個映像檔，不開埠）。外殼 App（Kotlin）在另一個私人 repo `hd-kiosk-shell`，本 repo 以 `services/shell-builder/shell.pin` 釘住它的 tag（目前 `v0.3.0`）。

**技術棧**：NestJS 11 · Prisma 6 · SQLite（測試與正式皆同）· React 19 · Vite 6 · TypeScript 5.7 · dnd-kit（簡易版拖曳）· Lucide 圖示與 Noto Sans TC 子集（自帶，不經 CDN）

**部署與周邊**：Docker ＋ compose（專案名稱固定 `hd-tablet-care`，資料與金鑰兩個 external 資料卷）· AI 閘道 Python ＋ FastAPI ＋ LangChain · 外殼 App Android（Kotlin）

### 資料流

```
病人端 PWA ─┐                   ┌─→ Repository 層 ─→ Prisma ─→ SQLite 檔案（專案目錄外）
            ├─→ 後端 API ───────┤
護理端 PWA ─┘  （SSE 回推）     ├─→ AiGatewayService ─→ LlmProviderPort ─→ mock
                                │                                       └─→ lab／onprem ─→ ai-gateway 容器 ─→ 推論端點
                                └─← HospitalSyncService ←─ 院方透析清單 API（每 3 分鐘、唯讀）
                                                         └ 開發與模擬部署：hospital-api-sim
```

**前端一律不直接碰資料庫，也不直接碰模型。** 兩個 PWA 都沒有資料庫或模型相關套件；後端是唯一開啟資料庫檔案的常駐寫入行程，也是唯一呼叫模型的地方。 **0927 起後端也不直接連推論端點**（DEP-41）：`lab`／`onprem` 一律打 AI 閘道，模型名稱只寫在閘道的 `config.yaml`。病人端的正式建置與後端同一個來源：`patient-web` 以伺服器憑證提供 HTTPS，並把 `/api/` 轉送給 `api`（迭代 12），外殼只需信任一張院內 CA。 **1005 迭代 15 起院方 API 由後端拉取**（本系統不回寫院方任何資料）；同步寫入的每一筆都走與護理師操作相同的服務，見 5.21。平板除了原本每 3 秒的輪詢，另訂閱 `GET /device/stream`（SSE，事件只通知「有新資料」、不帶數值）。

______________________________________________________________________

## 3. 七條不可違反的約束

前五條出自《資料庫使用規範》，後兩條出自 SRS v2.0 的 FR-S07 與 FR-S03／S06。動任何一處之前先確認不會踩到：

| #   | 約束                                  | 為什麼                                                                     | 現況                                                                                |
| --- | ------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1   | **前端不得直接碰資料庫**              | 授權與驗證只能發生在後端                                                   | 兩個 PWA 只呼叫後端 REST                                                            |
| 2   | **身分驗證一律自建**                  | 病人不登入的身分模型與任何託管身分服務都不合；託管服務也都在院外           | 自建 JWT ＋ `nurse_sessions` 表（可主動作廢）；病人端用裝置綁定核發的 Session Token |
| 3   | **存取控制寫在後端應用層**            | 授權必須可追溯到「哪位護理師、何時、為哪位病人」，要在自己可掌控的程式碼裡 | 全部在守衛 ＋ service 層；唯讀角色由全域守衛預設全擋                                |
| 4   | **不得在業務邏輯中嵌入資料庫語法**    | 換 ORM／資料庫時的隔離層                                                   | `PrismaService` **只注入 Repository 層**，controller/service 一律不得取用           |
| 5   | **測試資料必須虛構**                  | 開發機不是院內環境；過渡期 AI 走院外實驗室 API                             | seed 用 faker，病歷號固定 `HD-TEST-*`；院外 provider 由 AI 閘道強制合成資料檢查     |
| 6   | **零院外連線**                        | 所有資料不出醫院網路（FR-S07）                                             | `npm run check:egress` 盤點 0 筆；推播整條移除，即時通知只走院內 SSE                |
| 7   | **模型呼叫一律經 `AiGatewayService`** | 去識別化、合成資料檢查、呼叫紀錄必須集中在一處，漏一處就等於沒有           | 業務模組只注入閘道，不得直接注入 provider                                           |

額外：**即時同步不依賴任何資料庫平台功能**（第 3 條的延伸）。即時狀態快取層是行程內實作。

### 不被任何一種資料庫綁死的設計

正式環境原訂為醫院 MSSQL，0910 改為 SQLite。當初為相容 SQL Server 設下的約束全部保留，理由改為「萬一日後要遷，不要被卡死」：

- **不使用 Prisma `enum`** — 狀態欄位以字串承載，合法值由 `@hd/shared` 常數 ＋ class-validator 在應用層把關
- **不使用 JSON 欄位** — 結構化關聯資料一律正規化。例如問卷答案是獨立的 `symptom_answers` 表，護理記錄的範本勾選是獨立的 `nursing_record_fields` 表
- **不使用資料庫專屬預設值** — UUID 由 Prisma client 產生
- **控制級聯路徑** — 同一張表只留一條級聯刪除路徑，其餘外鍵一律 `NoAction`
- **不用 `Float` 承載臨床數值**（《資料庫使用規範》6.2）— 目前 schema 裡沒有任何 `Float` 欄位；適足性等計算結果以整數存

______________________________________________________________________

## 4. 資料模型

共 117 張表，52 個 migration：`init`、`iteration3_closed_network`、`iteration4_ai_content`、`iteration5_help_resolution_shifts_baseline`、`iteration6_carousel_file_import`、`iteration7_update_runs`、`iteration9_navigation_content`、`iteration9_help_category_label`、`iteration10_kiosk_foreground`、`iteration12_kiosk_shell_version`、`iteration14_beds`、`iteration15_hospital_api`、`iteration17_marquee_approval`、`iteration17_7_device_targets`、`iteration17_8_nursing_record_format`、`iteration18_rule_engine`、`iteration18_1_rule_gate`、`iteration19_performance_rewards_external`、`iteration20_gamification_existing`、`iteration21_garden_gifts_shared`、`iteration22_mahjong_trends`、`iteration23_memory_album`、`iteration24_seed_bag_visitors`、`iteration25_emergency_quick_view`、`iteration26_1_dashboard_data`、`iteration26_3_handler_declarations`、`iteration27_1_patient_task_timing`、`iteration28_export_runs`、`iteration29_connect_dots`、`iteration30_4_connect_dots_part_b`、`iteration31_connect_dots_norm`、`iteration32_hospital_files`、`iteration32_1_stale_alert_hours`、`iteration33_help_countdown`、`iteration34_push_to_talk`、`iteration35_bedside_transcript`、`iteration36_feedback_form_url`、`iteration38_export_hb_compatible`、`iteration44_nurse_session_activity`、`iteration45_data_guard`、`iteration45_hospital_sync`、`iteration45_ai_game`、`iteration46_query_indexes`、`iteration46_reward_period_counts`、`iteration49_ai_content`、`iteration49_clinical_restrict`、`iteration51_nurse_password_reset`、`iteration53_help_sync`、`iteration53_1_scoring`、`iteration53_1_value_ranges`、`iteration53_2_voice_research`、`iteration55_enrollment`（前五個是 SQLite 遷移時整組重建的，舊資料依《資料庫使用規範》第 15 條不搬；迭代 7 起一律只做加法，`check:migration` 把關；迭代 45 前兩支在既有表建唯一索引前先清重複，`check:migration` 登記成已知例外；迭代 46 兩支只加索引與兩個可空欄位；迭代 49 的 `ai_content`、迭代 51 只加欄，迭代 53 只加欄與一個索引，迭代 53.1 兩支、53.2 一支只加表與欄，`clinical_restrict` 把七處臨床紀錄對上層的外鍵由級聯改 `RESTRICT`、重建 5 張表（資料不動），`check:migration` 登記成已知例外，換版前先備份並確認還原得起來）。逐欄說明見《[資料字典](https://94sh09sh19sh.github.io/hd-docs/latest/reference/data-dictionary/index.md)》。

| 分類                                                                                                              | 表                                                                                                                                      | 加入於    |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| 帳號與登入憑證                                                                                                    | `nurses`、`nurse_sessions`                                                                                                              | 迭代 1    |
| 主檔                                                                                                              | `patients`、`devices`                                                                                                                   | 迭代 1    |
| 排班與綁定                                                                                                        | `treatment_sessions`、`device_bindings`                                                                                                 | 迭代 1    |
| 稽核軌跡                                                                                                          | `audit_logs`                                                                                                                            | 迭代 1    |
| 病人自述內容                                                                                                      | `symptom_reports`、`symptom_answers`、`help_requests`                                                                                   | 迭代 2    |
| 系統治理                                                                                                          | `feature_flags`、`ai_invocations`、`backup_runs`                                                                                        | 迭代 3    |
| 院方臨床數值                                                                                                      | `clinical_value_imports`、`clinical_values`                                                                                             | 迭代 3    |
| 背景佇列                                                                                                          | `ai_jobs`                                                                                                                               | 迭代 4    |
| 衛教、測驗與回饋                                                                                                  | `education_contents`、`education_completions`、`quiz_attempts`、`quiz_answers`、`feedback_responses`、`feedback_answers`                | 迭代 4    |
| 護理記錄與計算                                                                                                    | `nursing_records`、`nursing_record_fields`、`adequacy_calculations`                                                                     | 迭代 4    |
| SOP 文件與查詢                                                                                                    | `sop_documents`、`sop_sections`、`sop_queries`、`sop_query_citations`                                                                   | 迭代 4    |
| 求助處理與可設定暫代值                                                                                            | `help_resolution_options`、`operational_settings`、`help_request_follow_ups`                                                            | 迭代 5    |
| 護理師班表與成效基準                                                                                              | `nurse_shifts`、`shift_bed_assignments`、`shift_change_requests`、`baseline_measurements`                                               | 迭代 5    |
| 閒置輪播與檔案匯入                                                                                                | `carousel_items`、`carousel_view_events`、`import_field_mappings`                                                                       | 迭代 6    |
| 版本更新紀錄                                                                                                      | `update_runs`                                                                                                                           | 迭代 7    |
| 導覽版位                                                                                                          | `nav_placement_settings`                                                                                                                | 迭代 9    |
| 求助類別與處理方式                                                                                                | `help_categories`、`help_request_methods`                                                                                               | 迭代 9    |
| 透析前問卷（版本化）                                                                                              | `questionnaire_versions`、`questionnaire_items`、`questionnaire_item_options`、`questionnaire_item_triggers`、`symptom_answer_options`  | 迭代 9    |
| 衛教題庫（版本化）                                                                                                | `quiz_topics`、`quiz_bank_versions`、`quiz_bank_questions`、`quiz_bank_question_options`                                                | 迭代 9    |
| 回饋題目（版本化）                                                                                                | `feedback_form_versions`、`feedback_form_items`                                                                                         | 迭代 9    |
| 床位與輪播播放範圍                                                                                                | `beds`、`carousel_item_targets`                                                                                                         | 迭代 14   |
| 院方資料同步                                                                                                      | `hospital_api_fetch_runs`、`dialysis_vital_records`                                                                                     | 迭代 15   |
| 跑馬燈只在某幾台平板播                                                                                            | `carousel_item_device_targets`                                                                                                          | 迭代 17.7 |
| 護理記錄依格式分段（DART／SOAP）                                                                                  | `nursing_record_sections`                                                                                                               | 迭代 17.8 |
| 規則引擎（判斷輔助）                                                                                              | `rule_definitions`、`rule_versions`、`rule_version_parameters`、`rule_evaluations`、`rule_evaluation_inputs`、`rule_evaluation_reviews` | 迭代 18   |
| 書面確認閘門的登記紀錄（只增不改）                                                                                | `rule_gate_changes`                                                                                                                     | 迭代 18.1 |
| 規則版本的常模表（連點成畫常模對照；一列一組、沒有病人的資料）                                                    | `rule_version_norm_strata`                                                                                                              | 迭代 31   |
| 指標與每日快照（全單位、透析班別；不記個人）                                                                      | `metric_definitions`、`metric_snapshots`                                                                                                | 迭代 19   |
| 獎勵制度（沒有總分、沒有排名欄）                                                                                  | `reward_rules`、`reward_periods`、`reward_scores`、`score_disputes`                                                                     | 迭代 19   |
| 臨時調動候補的技能標記                                                                                            | `nurse_skill_tags`                                                                                                                      | 迭代 19   |
| 對外報表（只存聚合值）                                                                                            | `external_reports`、`external_report_metrics`、`external_report_items`                                                                  | 迭代 19   |
| 平板現有功能的遊戲化（預設小撇步、病人選的小撇步、護理師的回覆；沒有自由文字欄）                                  | `peer_tip_presets`、`peer_tip_submissions`、`nurse_replies`                                                                             | 迭代 20   |
| 透析小花園、送花、共同花園（盤面快照是 JSON 的唯一例外；送花沒有護理師欄、共同花園的格子沒有病人欄）              | `game_saves`、`game_events`、`garden_collection`、`flower_gifts`、`shared_gardens`、`shared_garden_plots`                               | 迭代 21   |
| 麻將連連看（沒有新表：`game_events` 加十二欄；狀態評估陳述讀的時候才算，不存）                                    | `game_saves`、`game_events`                                                                                                             | 迭代 22   |
| 老台灣記憶相簿（圖卡是資料、改字就是新的一版；「想起某個人」不彙總、沒有護理師欄位）                              | `album_cards`、`album_card_versions`、`album_card_options`、`album_responses`、`game_saves`                                             | 迭代 23   |
| 花園的小訪客（圖鑑只記第一次點開；種子袋不另存，`game_events` 加 `visitor_code`）                                 | `garden_visitors`、`game_events`                                                                                                        | 迭代 24   |
| 這次透析的設定（院方 API 一次透析一個值的那幾欄；值變了才覆蓋，不是歷程）                                         | `dialysis_session_settings`                                                                                                             | 迭代 25   |
| 平板斷線的一段、指標的變更紀錄、對外報表沒有呈現的那一格與當下抄的基準                                            | `device_connection_gaps`、`metric_definition_changes`、`external_report_suppressions`、`external_report_baselines`                      | 迭代 26   |
| 一件事的處理者（指名、改指名都寫稽核）                                                                            | `handler_declarations`                                                                                                                  | 迭代 26   |
| 資料取出紀錄（取出指令留下、後端收進來）                                                                          | `export_runs`                                                                                                                           | 迭代 28   |
| 連點成畫（每盤一筆、每一下一筆；接著點用 `game_saves` 一列，快照只有盤號與下一號；沒有臨床數值、沒有護理師欄位）  | `connect_dots_boards`、`connect_dots_taps`、`game_saves`                                                                                | 迭代 29   |
| 按住說話與病人的錄音同意（原音一秒一段 BLOB、轉寫完不刪）                                                         | `speech_consents`、`help_voice_recordings`、`help_voice_chunks`、`help_voice_segments`                                                  | 迭代 34   |
| 床邊對話記錄與護理人員的錄音同意（原音不刪；語氣、聲音事件、推估的到床邊只存不顯示；「不要記錄」連已收的一起刪）  | `staff_speech_consents`、`bedside_recordings`、`bedside_chunks`、`bedside_segments`、`bedside_suggestions`                              | 迭代 35   |
| 院方更正生命徵象時留的前一版（蓋掉非空值才留，只補空白不留；記哪一輪抓取）                                        | `dialysis_vital_revisions`                                                                                                              | 迭代 45   |
| 麻將每桌彙總（完成那一步同交易寫入，病人＋桌號唯一；舊的桌由啟動時的背景工作從 `game_events` 補算；逐步紀錄不刪） | `mahjong_table_summaries`                                                                                                               | 迭代 53.1 |
| 院方可能範圍與人工輸入允許範圍的調整值（數值＋種類唯一；沒有列＝照 `@hd/shared` 的常數）                          | `clinical_value_ranges`                                                                                                                 | 迭代 53.1 |
| 原音無損壓縮檔（一則錄音一列 FLAC，解回與原 PCM 相同才刪段落；壓不成記失敗、段落照留）                            | `voice_audio_archives`                                                                                                                  | 迭代 53.2 |
| 退出研究的排除名單（只有病歷號的有金鑰雜湊，金鑰在資料庫以外）、整人刪除後的無識別紀錄（各表列數，沒有病人識別）  | `research_exclusions`、`patient_erasure_tombstones`                                                                                     | 迭代 53.2 |

迭代 10、12 沒有新表，只在 `devices` 加欄位：前景回報三欄（迭代 10）、`shell_version` 與 `shell_contract_version`（迭代 12）；迭代 14 另加 `devices.bed_no`。迭代 15 除了兩張新表，另加 `patients.preferred_device_id`（配給病人的平板）、`treatment_sessions` 五欄（`source`、`bed_no`、`expected_end_at`、`nurse_modified_at`、`bed_nurse_modified_at`）與 `beds.source`；迭代 16 沒有動 schema（跑馬燈播放紀錄沿用 `carousel_view_events`）；迭代 17 在 `carousel_items` 加七欄（核准狀態、核准者、核准時間、生成它的背景工作、公告事由、衛教主題、來源）；迭代 17.8 在 `nursing_records` 加 `record_format`，並以一次性的遷移把護理長沒改過的護理紀錄版位移到主列；迭代 18 只有六張新表（規格書列四張，門檻與引用資料各拆一張明細表）；迭代 20 另在 `carousel_items` 加 `peer_tip_preset_id`（可為空），我的衛教小本子不另存、由作答紀錄算；迭代 25 在 `dialysis_vital_records` 加四欄（血流量、透析液流量與溫度、靜脈壓）、`nursing_records` 加 `source_help_request_id`；迭代 26 在 `external_reports` 加兩欄（附基準、互減拿掉的格數）、`nurses` 加 `roster_added_by_id`；迭代 27 沒有動 schema。全部只做加法。迭代 45 除了一張新表，在 `help_requests` 加兩欄（重複次數、最後一次重複時間）、`hospital_api_fetch_runs` 加兩欄（零寫入、更正筆數），`ai_jobs`、`carousel_items`、`reward_periods` 各加一欄（優先順序、退回時間、計分起點）；另加三個唯一索引（錄音同意每位病人一列有效、臨床數值同鍵一列現行，這兩個是部分唯一索引，只寫在遷移裡；生命徵象同療程同紀錄時間一列），遷移在建索引前先清重複（前兩個標撤回或被覆蓋、不刪，生命徵象刪院方更正留下的副本）。迭代 53 沒有新表：`help_requests` 加兩欄（平板收回時間、提醒時間）與索引 `(status, reminded_at, raised_at)`，`treatment_sessions` 加四欄（待確認下機的結束體重、原因、時間，被否決的結束體重），`nursing_records` 加 `voided_at`。迭代 53.1 除了兩張新表，在 `reward_periods` 加 `exclude_paused_spans`（遷移時還沒結算的設 true，已結算的維持 false、不重算）；臨時密碼到期由迭代 51 的 `nurses.password_reset_at` 算，沒有新欄。

### 值得注意的地方

| 表                                                          | 值得注意的地方                                                                                                                                                                                                                                                                           |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `nurses`                                                    | `role` / `status` 為字串；`canApproveNurses` 支援單獨分享審核權限                                                                                                                                                                                                                        |
| `nurse_sessions`                                            | 存 JWT 的 `jti`，讓 token **可被主動作廢**（變更密碼、降權時）                                                                                                                                                                                                                           |
| `devices`                                                   | `apiKeyHash` 用 SHA-256（金鑰是 256-bit 隨機值，非使用者密碼）；MDM 狀態欄位。`bed_no`（迭代 14）＝平板貼在哪一床，**病人本身不存床號**：病人在哪一床＝他那台平板在哪一床                                                                                                                |
| `treatment_sessions`                                        | `@@unique([patientId, scheduledDate, shift])`                                                                                                                                                                                                                                            |
| `device_bindings`                                           | 綁定「病人＋平板＋療程時段」三者；`sessionTokenId` 存 jti，token 本身不寫入資料庫                                                                                                                                                                                                        |
| `symptom_reports`                                           | `clientReportId` **唯一鍵** → 離線補傳的冪等保證；`reportedAt`（病人填寫時間）與 `receivedAt`（伺服器收到）分開存                                                                                                                                                                        |
| `help_requests`                                             | `clientRequestId` 唯一鍵防重複；`routedTo` 記錄當下計算的分派結果供事後稽核                                                                                                                                                                                                              |
| `audit_logs`                                                | 關聯欄位皆正規化為外鍵；另冗餘記錄 `actorLabel`、`deviceSerialNo`，避免帳號日後異動導致軌跡失真                                                                                                                                                                                          |
| `ai_invocations`                                            | 每次模型呼叫一列（provider、模型、耗時、是否去識別化、是否被擋）。迭代 4 的每一份 AI 產出都要能追回對應的一列                                                                                                                                                                            |
| `clinical_values`                                           | 每筆帶資料時間；覆蓋時保留前一版                                                                                                                                                                                                                                                         |
| `ai_jobs`                                                   | 重新啟動時仍在執行的工作標為失敗，不會卡在「產生中」                                                                                                                                                                                                                                     |
| `nursing_records`                                           | 簽核後不可改；記下起點（AI 初稿／預填／手寫）與 AI 初稿的處置（原樣採用／修改後採用／未採用）                                                                                                                                                                                            |
| `adequacy_calculations`                                     | 結果以整數存，並指回五筆原始 `clinical_values`；記公式版本 `DAUGIRDAS2-SPKTV-v1`                                                                                                                                                                                                         |
| `quiz_attempts`、`education_contents`、`feedback_responses` | 記下當時的題庫、主題、規則版本字串；暫定內容換掉後舊紀錄仍可回溯                                                                                                                                                                                                                         |
| `help_requests`                                             | 迭代 5 擴充五欄。`arrivedAt` 與 `acknowledgedAt` **是兩個獨立欄位，不互相填補**——理由見 5.15                                                                                                                                                                                             |
| `help_resolution_options`、`operational_settings`           | Q-13／Q-14 的暫代值存這裡，不寫死在程式。停用選項不刪列，既有紀錄才查得到文字；`operational_settings.updatedAt` 可為空，空＝從未被改過                                                                                                                                                   |
| `nurse_shifts`                                              | 起訖時間逐筆存，不由班別反推（跨日班與臨時調整都靠它）；取消不刪列。屬 L2，一般護理師只查得到自己的                                                                                                                                                                                      |
| `baseline_measurements`                                     | **只新增不覆寫**，舊版標 `superseded` 保留；估算值（`source=ESTIMATED`）在所有畫面帶警告；背書者必填                                                                                                                                                                                     |
| `carousel_view_events`                                      | **沒有病人、綁定、平板或卡片內容欄位**，這是刻意的（見 5.19）。要做個人層級的閱讀分析前，先回頭讀規範第 11 條                                                                                                                                                                            |
| `import_field_mappings`                                     | 檔案欄位名稱是資料不是程式；`(profile_code, target_field)` 唯一。兩個目標欄位不得同時對應到同一個檔案欄位，設定時就擋下                                                                                                                                                                  |
| `backup_runs`                                               | `sha256` 存完整雜湊；0929 起同一串另寫在 `BACKUP_DIR` 裡的 `<檔名>.sha256`（格式同 `sha256sum`）。**資料庫壞掉、服務起不來時這張表就查不到**，還原時的雜湊從那個檔拿                                                                                                                     |
| `beds`                                                      | 床位清單是資料（系統管理可改）。~~預設 15 床~~ 1005 迭代 15 起全新環境不預設，院方資料出現的床號自動加進來（只新增、不再啟用停用的床）。有病人正在治療的床拿不掉，否則那位病人會從床位圖上消失                                                                                           |
| `treatment_sessions`                                        | 迭代 14.2 起可「重新開啟」：今天已下機或已取消的療程回到已排班、`ended_at` 清空，**沿用同一筆**（唯一鍵不動），當天的症狀回報與求助仍掛在它底下                                                                                                                                          |
| `treatment_sessions`                                        | 迭代 15：`source` 分人工與院方；`expected_end_at` 只當「預計結束」，**不拿它判定下機**（可能是預排值，院方欄位要第三次進院確認；1007 迭代 17.5 起只記錄，透析一律開始後四小時結束）；`nurse_modified_at`／`bed_nurse_modified_at` 有值時，同步不再改它的狀態／床位——**護理師的更正優先** |
| `hospital_api_fetch_runs`                                   | 每次抓取一列（結果、重試次數、筆數、被拒的透析數、耗時、是否模擬），回應只存雜湊、**不存本文**——院方回應裡有姓名與病歷號                                                                                                                                                                 |
| `dialysis_vital_records`                                    | 院方每一筆血壓、脈搏與累積脫水量，掛在療程與那一次抓取底下；**只收有綁定平板的病人**，沒配平板的病人的數值不寫進資料庫                                                                                                                                                                   |
| `carousel_items`                                            | 迭代 17 起 `approval_status` 是病人端唯一的閘門：`listPlayable` 只取 `APPROVED`。既有內容遷移時標為已核准，新列預設待核准                                                                                                                                                                |

______________________________________________________________________

## 5. 幾個關鍵機制

### 5.1 護理端身分驗證（自建）

`.env` 的 `SUPER_ADMIN_WORK_ID` / `SUPER_ADMIN_INITIAL_PASSWORD` 只在**資料庫尚無任何使用者**時觸發 bootstrap，建立第一個 `SUPER_ADMIN` 並標記 `passwordChangeRequired`。

一般護理師以工作ID 申請 → `PENDING` → 管理者核准 → `ACTIVE` 才能登入。

登入態 = JWT ＋ `nurse_sessions` 表比對。這讓 token 可以被主動作廢：**變更密碼**與**權限縮減**都會呼叫 `revokeAllForNurse()`，避免舊 token 沿用舊權限。

登入失敗時，帳號不存在與密碼錯誤回傳**完全相同**的訊息，且帳號不存在時仍會比對一次假雜湊，讓回應時間對齊 — 不從時間差洩漏帳號是否存在。

**角色**：0910 新增護理長、醫院管理層、稽核，共六種。`HOSPITAL_VIEWER`、`AUDITOR` 是唯讀角色，由 `common/guards/read-only-role.guard.ts` **預設全擋**，只有明確標示開放給唯讀角色的端點才放行，不靠前端藏按鈕。權限碼 17 個（Iteration 2 時 9 個）。

### 5.2 裝置綁定（SRS 4.3／4.4）

九步驟完整實作。三種失效條件：正常下機、手動解除、逾時（`BINDING_MAX_HOURS` 預設 6）。

**重複綁定阻擋**在 Repository 層以 **Serializable 交易** 完成：衝突檢查與寫入在同一個交易裡，避免兩個並行請求同時通過檢查。序列化失敗（`P2034`）會退避重試最多 4 次 — 交易是原子的，中止後沒有殘留寫入，所以重試安全。

被擋下的嘗試**本身也寫稽核**（`BINDING_REJECTED_DUPLICATE_PATIENT` / `BINDING_REJECTED_DEVICE_BUSY`）。

### 5.3 病人端授權

兩層：

1. **裝置身分** — `x-device-serial` ＋ `x-device-key`（MDM 佈建時寫入 Kiosk 網址）
1. **Session Token** — 綁定核發的限時 JWT，`x-session-token`

寫入端點用 `DeviceSessionGuard`，**一次查詢同時完成兩層驗證**：綁定紀錄本身已 include device，所以裝置金鑰比對不需要再查一次 `devices` 表。

病人ID、療程時段、平板序號**一律由後端從綁定紀錄取得**，平板送上來的 body 不能指定要寫給哪一位病人。迭代 4 的衛教閱讀、測驗、回饋端點沿用同一套守衛。

### 5.4 即時狀態快取層

`modules/realtime/realtime-state.service.ts`。設計要點：

- **只服務當日**排班（透析中心的看板本來就只看當班），跨日自動重建；查其他日期直接回頭讀資料庫
- **write-through**：任何寫入方（症狀回報、求助、綁定異動、排班異動）寫完資料庫後呼叫 `refreshTreatmentSession()`，由本層重算該列並廣播
- 傳輸用 **SSE**，全程在院內。護理端以 `fetch` ＋ `ReadableStream` 消費而非 `EventSource`，因為 EventSource 無法設定 `Authorization` 標頭（用網址參數傳 token 會讓權杖出現在存取紀錄裡）
- 前端有 15 秒輪詢作為串流不可用時的保險，以及指數退避重連

**要橫向擴充時**：把 `Map` 換成 Redis hash、`Subject` 換成 Redis pub/sub，呼叫端介面不變（Redis 同樣必須在院內）。

### 5.5 離線韌性（病人端）

`offline-queue.ts` ＋ `symptom-sync.ts`。

**症狀回報：先入列、再送出。** 即使當下網路正常，也一律先寫入 IndexedDB 才發請求，成功才移除。這樣平板在請求途中斷電或被 Kiosk 重新載入，資料仍在。後端以 `clientReportId` 去重。

補傳時若綁定仍是同一筆，會改用**最新的** Session Token（避免暫存期間 token 已輪替）。

**求助不入列。** SRS 4.4 明文要求離線期間須明確提示無法通知護理站 — 讓病人誤以為已送達比誠實說明更危險。

綁定失效時：盡力補傳 → 清空佇列（平板是共用裝置，前一位病人的資料不得殘留）。

### 5.6 裝置管控介面層（0919 起不走 MDM）

`MdmProviderPort` 抽象介面 ＋ `MockMdmProvider`。所有呼叫一律經介面，業務邏輯不碰實作細節。

**0919 起這一層的語意變了，介面沒變。** 平板管控改走免 MDM 路線（自包 WebView 外殼＋Android 內建螢幕固定），因此 `MockMdmProvider` **不再是「等著被真 MDM 換掉的模擬品」，它就是這項功能的正式實作**：裝置佈建狀態的紀錄與稽核（FR-S01）。稽核說明欄的 `[mock]` 前綴要移除——它已經不是模擬品，而且那個前綴會出現在護理師看得到的畫面上（FR-S10）。

原因：Android Enterprise 有三處必須連往院外（首次佈建連 Google、後端設定政策要呼叫 `googleapis.com`、遠端鎖定命令靠 FCM 送達），與封閉網路前提直接衝突。完整選型見《[平板管控：免 MDM 的全院內方案](https://94sh09sh19sh.github.io/hd-docs/latest/notes/mdm-offline-plan/index.md)》。

取得 Android Enterprise 權限（Q-11）後，新增一個實作同介面的 provider 並替換 `MdmModule` 的注入即可，**其餘商業邏輯與稽核軌跡不需更動**。

**迭代 12 起外殼 App 另有契約**（見 6「迭代 12」）：前景回報多帶外殼版本、契約版本與是否釘選，護理端裝置管理據此標出「版本正常／外殼過舊／版本不相容／未回報版本」。 **迭代 14.1 補了兩件模擬 MDM 的事**：`MdmProviderPort` 新增 `simulated` 與選用的 `restoreDevice`，後端啟動時把資料庫的納管狀態交回模擬 MDM（不分環境；否則重新啟動後已納管的平板鎖不了、解不開）；開發環境另外自動納管 seed 的平板，照樣經介面、照樣寫稽核，**正式環境不做**。

### 5.7 SQLite 連線與唯讀通道（迭代 3）

- 連線時套用並回讀四項必開設定（`journal_mode=WAL`、`foreign_keys=ON`、`busy_timeout=5000`、`synchronous=FULL`），缺一項就拒絕啟動
- **寫入連線固定一條**：實測 Prisma 預設連線池有多條連線時，事後下的 PRAGMA 只會落在其中一條
- 統計、報表、稽核查詢、AI 呼叫紀錄、備份歷程清單走 `query_only` 的唯讀連線，不與臨床寫入競爭
- 資料庫檔案與 `BACKUP_DIR` 必須在**專案目錄外的本機磁碟**；相對路徑、專案目錄內、網路路徑、雲端同步資料夾，後端與 seed 一律拒絕啟動
- Prisma CLI 以 `CHECKPOINT_DISABLE=1` 關閉使用統計回報，否則 `prisma generate` 會連到院外

### 5.8 功能開關中心（FR-S08，迭代 3）

`modules/feature-flags/`，定義在 `shared/platform.ts`。

- 迭代 3 的十個開關：高風險三項（`RISK_STRATIFICATION`、`INTRA_DIALYSIS_ALERT`、`DOSE_REFERENCE`）、AI 兩項（`AI_FEATURES`、`REAL_PATIENT_DATA_TO_AI`）、輪播三層、績效兩項（`PERF_INDIVIDUAL_L3`、`REWARD_SCORING`；**1018 迭代 26.3 起 `REWARD_SCORING` 停用，換成 `REWARD_PROGRAM`「獎勵制度（含處理者身分）」**，開啟條件只說明不擋）。**全部預設關閉**。之後又加三個：迭代 9 的 `HANDHELD_FEATURES`，迭代 14.2 的 `HELP_NON_CLINICAL_GROUP`（求助畫面顯示「其他」那一框，預設關閉），1005 的 `LAB_VALUE_FEATURES`（需要抽血數值的功能：透析適足性，預設關閉；院方透析清單 API 沒有抽血數值），1007 迭代 17.7 的 `MANUAL_PATIENT_CREATE`（護理師自己新增病人，預設關閉；兩個版本同一個開關，**新增病人的端點不跟著擋**，見實作規格書 3.7）。 **1005 迭代 16**：輪播三層停用（`RETIRED_FEATURE_FLAG_KEYS`，資料表的列與切換紀錄保留、後端載入時略過），換成 `TODAY_PANEL`（「本次透析」面板，**預設開啟**——9.1 起「預設全關」的唯一例外由它承接）與 `MARQUEE`（跑馬燈，預設關閉，速度要先經長者看過）
- **`HELP_NON_CLINICAL_GROUP` 是唯一不擋後端的開關**：它只決定平板上有幾顆按鈕。平板停在舊畫面時病人按下去的求助照樣要送到，擋掉就是把求助丟掉
- 開啟條件由後端逐項判定，不靠人記得。例如 `REAL_PATIENT_DATA_TO_AI` 只在 `LLM_PROVIDER=onprem` 時可開；高風險三項（1010 迭代 18 起加上 `ADEQUACY_PREDICTION`，共四項）只要求那一項有規則版本——**書面確認閘門（18.1 起在系統管理登記，存 `rule_gate_changes`；18 時是 `.env` 的 `HIGH_RISK_WRITTEN_CONFIRMATION`）與書面依據擋在每一次比對**，缺一則真實病人一律擋下、只對合成資料執行（見第 7 節）
- 開關關閉時，`feature-flag.guard.ts` 讓相關端點回 404，前端相關元素**完全不渲染**（不是 disabled）
- 切換須填核准依據並寫稽核，條件不符被拒的嘗試也寫（`FEATURE_FLAG_CHANGE_REJECTED`）。AI 兩項需 `system:configure`，其餘需 `feature-flag:manage`

### 5.9 模型供應者介面層與 AI 閘道（FR-S03／S04／S06，迭代 3）

- `LlmProviderPort` 三個實作，以 `LLM_PROVIDER=mock|lab|onprem` 切換，預設 `mock`。模擬實作在 `modules/llm/mock-llm.provider.ts`，實驗室 API 與院內地端推論走 `http-llm.provider.ts`。**端點、金鑰、模型 ID 全由環境變數提供，不寫在程式碼裡**
- 所有模型呼叫一律經 `modules/ai/ai-gateway.service.ts`：合成資料檢查（院外 provider 遇到非合成資料直接擋下，記 `AI_INVOCATION_BLOCKED`）、去識別化（`deidentify.ts`）、寫一列 `ai_invocations` 與 `AI_INVOKED` 稽核
- 閘道有兩個入口：`invoke()` 給 HTTP 端點，失敗拋例外；`attempt()`（迭代 4 新增）給背景工作，被擋或失敗時也回傳該次呼叫的紀錄 id，才能寫回工作結果
- 切換 provider 只改設定：`verify:iteration4` 以備份還原檔另起一個 `LLM_PROVIDER=lab` 的後端，接到腳本內的本機假端點，驗證同一份程式只改環境變數即可切換，且帶真實病人資料的請求一次都沒送出去
- **迭代 13 起 `lab`／`onprem` 的另一端是 AI 閘道容器**，不是推論端點本身；`LLM_MODEL_ID` 接閘道時留空，`/ai/status` 顯示閘道回報的模型。正式環境設定（`DEPLOYMENT_ENV=production`）下 `LLM_PROVIDER=lab` 直接拒絕啟動（DEP-40）
- **迭代 17.3 起閘道多一道用語把關**：系統提示最後附上 `ZH_TW_SYSTEM_RULE`；輸出經 `@hd/shared` 的 `findZhTwIssues` 查到簡體字、中國大陸用語或台灣不這樣寫的字形，就記一列 `FAILURE`（留 `outputText`，`errorMessage` 開頭「輸出含簡體字或中國大陸用語」）、把 `zhTwRetryNote` 附進提示重送；背景用途最多 3 次、`SOP_ANSWER` 2 次，最後一次仍不合格也記成 `SUCCESS` 照樣交出（後端日誌留一行 `WARN`）。**前端不留痕跡**：退回的那幾列與對應的稽核在資料庫照記，`AiInvocationRepository.query`、`AuditLogRepository.query` 套 `common/zh-tw-retry.ts` 的條件濾掉；`toAiInvocationEntry` 以 `withoutZhTwRetryNote` 截掉提示後面的重寫附註

### 5.10 臨床資料來源介面層（FR-S05，迭代 3）

`modules/clinical-data/`：`ClinicalDataSourcePort` ＋ `ManualEntryAdapter` ＋ `FileImportAdapter`（迭代 6）＋ **`HospitalApiAdapter`（迭代 15，在 `modules/hospital-sync/`）**，三者共用 `clinical_value_imports`／`clinical_values`。 1005 起院方 API 是唯一的日常來源，人工輸入與檔案匯入只留在專業版當備援（FR-S05）；院方 API 那一支的同步機制見 5.21。

- 一批**全有或全無**：任何一筆驗證失敗就整批不寫入，記 `CLINICAL_VALUES_IMPORT_REJECTED`。臨床數值只對一半比完全沒有更危險
- 每筆帶資料時間；同一數值覆蓋時保留前一版
- 迭代 4 的適足性計算從這裡讀五項輸入

### 5.11 備份與還原（FR-S09，迭代 3）

`modules/ops/`。

- 用 SQLite 線上備份（`VACUUM INTO`），不用檔案複製：WAL 模式下 `-wal`／`-shm` 與主檔是一組，只複製主檔會拿到不一致的狀態
- 每日排程 ＋ 系統管理頁手動觸發，歷程寫 `backup_runs` 與稽核
- 還原用 `npm run db:restore`，還原前先停後端。演練步驟見測試手冊第 12 章
- **0929 起每份備份旁邊另寫 `<檔名>.sha256`**（線上備份與更新前強制備份都寫，備份失敗一併刪除）。備份歷程只顯示前 12 碼，而且資料庫壞掉時連歷程都看不到——還原要的雜湊從這個檔拿
- 容器部署下資料庫在 `hd-tablet-care-data` 資料卷，`BACKUP_DIR` 是繫結掛載的主機目錄——**它是資料卷裡的資料庫唯一看得見的出口**

### 5.12 常駐總覽螢幕（FR-N12，迭代 3）

護理端 `/wall` 路由（`pages/WallDisplayPage.tsx`），不帶導覽列的獨立全螢幕版面。推播移除後，這是唯一保證通報被看見的地方。

- Wake Lock 防休眠，只在 HTTPS 或 localhost 下可用；不支援時要在作業系統關閉休眠
- 新通報發提示音，無人接收時每 60 秒再提醒
- 斷線閒置看門狗：最慢 45 秒判定斷線，全畫面紅框閃爍與橫幅，指數退避重連
- 連不上伺服器時**保留登入權杖**（迭代 3 修掉的既有問題），每 5 秒重試，恢復後自動回到原畫面
- JWT 預設 8 小時到期，到期後出現全螢幕的逾時提示；長時間顯示用的帳號做法待 Q-10
- **迭代 14.3 起這套斷線示警不再只有總覽螢幕有**：專業版每一頁與簡易版都掛上 `connection-status.tsx`（閃爍紅框＋紅底橫幅，見 6「迭代 14.3」）。總覽螢幕維持原本那一套

### 5.13 背景佇列（迭代 4）

`modules/ai-jobs/`、`ai_jobs` 表，前端進度顯示在 `nurse-pwa/src/ai-job.tsx`。

- 生成類請求只在 `ai_jobs` 排入一列就回應；後端依序處理
- **模型呼叫不在任何資料庫交易內**。SQLite 只有一個寫入者，在交易裡等模型等於鎖住所有臨床寫入
- 重新啟動時，執行中被中斷的工作標為失敗（`AI_JOB_FAILED`），前端顯示「請重新送出」
- 前端依序顯示「前面還有 N 件」→「AI 產生中」→ 結果

### 5.14 零院外連線盤點（FR-S07，迭代 3）

`npm run check:egress`（`scripts/check-zero-egress.mjs`），不需啟動後端。掃程式、套件設定、Service Worker 與前端資源（字型、CDN、分析工具），找出任何指向院外網域的相依。目前 0 筆。

______________________________________________________________________

### 5.15 求助的四段生命週期（FR-N10，迭代 5）

一筆求助從三段變四段：**按下求助 → 確認通報 → 到達床邊 → 結案登記**。

`acknowledged_at` 與 `arrived_at` 是兩個獨立欄位、兩個獨立端點，刻意不合併。理由寫在 SRS 5.2：只記確認時間的話，一旦這個數字被拿去算績效，最省力的做法就會變成「先按確認再慢慢走過去」，指標就失去意義。分開記錄讓這種情況看得見。

因此程式裡有一條看起來多餘的規則：直接按「我到床邊了」而沒按過「我接手」時，系統會順手補上確認時間，但補的是**現在**、不是到達時間。兩個欄位不互相填補，否則分開記錄就失去意義了。

結案要求 `handling_method_code`、`outcome_code`、`follow_up_required` 三欄齊備，DTO 層先擋一次、service 再對 `help_resolution_options` 查一次（選項是否仍啟用）。`resolution_note` 降為選填補充。勾了「需追蹤」就必須填追蹤事項，通報更新與追蹤事項建立在**同一個交易**裡。

### 5.16 可設定的暫代值（迭代 5）

迭代 5 的外部依賴有三項還沒回覆（Q-13 選項清單與再發期間、Q-14 勞動條件、Q-15 班別）。規格說「要做成可設定，不寫死」，實作上多出兩張表：`help_resolution_options` 與 `operational_settings`。

- 啟動時 `OperationalSettingsService.onModuleInit()` **缺哪一筆補哪一筆**，既有值不覆蓋；選項清單只在整張表是空的時候才寫入預設值——護理部改過的清單不該被下一次重新啟動蓋掉
- 每個參數都帶著 `basis`（「這是勞基法第 34 條」還是「這是開發端猜的」）一起回傳，並原樣顯示在設定畫面上。要改的人得先看得到這個數字現在是誰說的
- 每次變更**必須填理由**，理由連同新舊值寫入 `OPERATIONAL_SETTING_UPDATED` 稽核

### 5.17 勞動條件硬性檢查（FR-M04，迭代 5）

這是管理與營運一節唯一的 P0 硬性擋下項。判定函式 `evaluateLabourRules()` 放在 `@hd/shared`，前後端共用同一份——畫面上的提示與後端擋下的理由不會不一致。

六條規則：單一班次工時、兩班間隔、單日工時、任意連續七日工時、連續出勤日數、同時段重複排班。**規則的數值全部從 `operational_settings` 讀，程式裡沒有寫死任何一個數字。**

回應不是一句「違反規定」，而是逐條列出規則、上限、這張班表實際會到多少：

```
【兩班之間最短間隔】兩班之間至少須間隔 11 小時，這一筆與前後班次只隔 0 小時。
【單日工時上限】2026-10-31 當日工時上限為 12 小時，加上這一筆會到 16 小時。
```

兩個容易漏掉的地方：

- **檔案匯入要把同一份檔案裡的其他班次也算進去**。否則一次匯入七天連班會整批過關，分七次匯入反而被擋——那等於沒有檢查
- **換班核准要對接手的人重跑一次檢查**。換班最容易換出違規班表

被擋下的嘗試會寫入 `NURSE_SHIFT_REJECTED_LABOUR_RULE`（`outcome=FAILURE`）。事後檢討「那週的班為什麼排不出來」時，看得到系統擋了幾次、擋的是哪一條。

### 5.18 成效基準（FR-M07，迭代 5）

全系統唯一「過了時點就再也拿不到」的資料。系統上線後「病人按鈴到護理師到床邊要多久」會自動被記錄，但**上線前的數字不存在於任何地方**——它只存在於現在正在發生的紙本與口頭流程裡。

因此這個模組的重點不在功能複雜度，在三件事：

1. **建檔進度要看得見**：`/baselines/overview` 逐指標列出「尚未建檔」與「只有估算值」兩種缺口。上線前只有這個畫面會提醒人去補
1. **估算值要標得出來**：來不及實測時的退路（`source=ESTIMATED`）是允許的，但該筆在所有畫面上都帶著「引用時必須標明是估算」的提示。把退路做進系統，是為了讓它留下痕跡，不是讓它變方便
1. **背書者必填**：沒有出處的數字，被院長室問到「這數字哪來的」就答不出來

數值以「整數＋小數位數」記錄（規範 6.2），小數位數超過指標定義時視為格式錯誤、**不四捨五入**。同一指標同一班次再次建檔時舊版標記 `superseded` 保留，不覆寫。

### 5.19 閒置輪播（FR-P09～P11、FR-P13，迭代 6）

> **1005 迭代 16 拿掉輪播**，下面是迭代 6～15 的做法，留著對帳用。現行的病人端首頁見本節末「迭代 16 起：本次透析面板與跑馬燈」；「卡片在後端組好」「開關關閉時後端不送」「`muted` 與 `helpButtonAlwaysVisible` 寫進契約」三個決定原樣沿用。

`modules/carousel/` ＋ `patient-pwa/CarouselScreen.tsx`。三層內容、一個端點： `GET /device/carousel` 回傳行為參數、開著的層、組好的卡片，以及 `questionnaireDue`。

三個決定值得知道：

- **卡片在後端組好**。FR-P11 要求輪播畫面不得出現姓名與病歷號，把這條規則放在後端就只在一處判定；放在前端，就得寄望每一個畫面元件都記得它。驗收腳本因此能直接掃描回應內容來驗這一條。
- **開關關閉時後端不送該層的卡片**，不是前端不顯示。`enabledLayers` 與 `cards` 同時為空。
- **`muted` 與 `helpButtonAlwaysVisible` 是回應的一部分**，值固定為 `true`。它們不是設定，是把 FR-P13 的兩條 P0 要求寫進契約——契約裡有，驗收腳本就驗得到。

行為參數（閒置門檻 60 秒、卡片間隔、細節頁逾時、夜間模式起訖、問卷到期間隔）全部走迭代 5 的 `operational_settings`，不另立設定表。夜間模式的起始晚於結束時代表跨過午夜，這是「18 時到隔天 7 時」最自然的寫法。

病人端的閒置偵測在 `App.tsx`：`pointerdown`／`keydown`／`touchstart` 三種事件在**捕捉階段**重設計時器；輪播畫面本身也在捕捉階段收下 `pointerdown`，點在卡片以外的任何地方立即退出，**沒有確認對話框**。求助按鈕不在輪播元件裡——它留在主畫面原處，輪播進行中只是把 `z-index` 抬到遮罩之上，因此位置與尺寸完全不變。

**迭代 16 起：本次透析面板與跑馬燈**（SRS FR-P09～P11 的 1005 改寫）。`modules/patient-home/` ＋ `patient-pwa/TodayPanel.tsx`、`LineChart.tsx`、`Marquee.tsx`。 `GET /device/home` 回傳行為參數、面板、跑馬燈與 `questionnaireDue`：

- **面板只有畫面要用的欄位**：開始與預計結束時間、血壓與累積脫水量的點（只有時間與值）、設定脫水量、五個數字（各帶資料時間）。取捨表標「不顯示」的東西沒有欄位可以放，後端也不讀。讀到 0 的一律不送。資料是這次療程的 `dialysis_vital_records`（迭代 15）與 `clinical_values`
- **跑馬燈**：在架上、指定給這一床或全部床位的衛教與公告，一則「標題：內容」；**夜間一則都不送**。速度、開頭靜止、兩則間隔是營運參數（`MARQUEE_*`）
- **圖自己用 SVG 畫**，字是疊在上面的 HTML、以像素定位（不用 `viewBox` 縮放）；**沒有刻度、格線、警戒線、正常範圍**，線的顏色是 `--c-chart-line` 不是語意色（`check:ui:design` 擋）
- **跑馬燈用 Web Animations**：先靜止、再以「每秒幾字 × 字級」等速左移到整則離開、空白、下一則；不能點（`pointer-events: none`）；沒有內容、夜間、減少動態效果時整條不出現
- **即時**：迭代 15 的 `VITALS_UPDATED` 推送一到平板就重取；推送斷了還有每分鐘一次的保底
- 播放紀錄寫進原本的 `carousel_view_events`，`layer` 記 `MARQUEE`（**Schema 不變**）；`POST /device/marquee/plays`

### 5.20 檔案匯入與可設定的欄位對應（FR-S05，迭代 6）

`FileImportAdapter` 收的是寬表：一列一位病人在某個資料時間的多項數值。

- **欄位名稱不寫死**：`import_field_mappings` 一列一個目標欄位，比對時忽略大小寫與全形半形空白。院方把「理想體重」改成「理想體重(kg)」那天，改的是一列設定
- **Excel 用 `exceljs`，CSV 自己解析**（約二十行，支援引號與欄內逗號）。「欄位裡有逗號就靜默切錯」這種錯誤不會有任何錯誤訊息，值得用那二十行換掉
- **Excel 日期儲存格**在 exceljs 會以 UTC 解讀，但檔案上寫的是現場的時刻，因此把 UTC 的年月日時分當成當地時間重組一次，與班表匯入的處理一致
- **全有或全無**與重複匯入偵測沿用迭代 3 的 `ClinicalDataImportService`，一行都沒改： adapter 只負責「把來源轉成標準化數值並逐列指出格式問題」
- 檔案以 base64 夾在 JSON 裡送上來，不走 multipart。上限 2 MB，少一種請求形式就少一套解析與錯誤處理

### 5.21 院方資料同步（FR-S15／S16，迭代 15）

判準只有一句：**院方 API 判斷得出來的事，就不要求護理師操作。** `modules/hospital-sync/` 依營運參數的頻率（預設 3 分鐘）向院方透析清單 API 拉一次，把病人主檔、床位、病人在哪一床、療程開始與下機、四種數值一律由 API 判斷；護理師只做三件事：每位病人配一次平板、更正、以及 API 判斷不了時的處理。

- **格式是讀同院 IDH 系統的程式推出來的**，不是院方文件：陣列沒有欄位名稱，只能靠位置認欄位（`@hd/shared` 的 `hospital-api.ts`，51 欄）。少欄或多欄的列不認，**那一次透析整個不寫入**——臨床數值只對一半比沒有更危險
- **同步不另開寫入路徑**：建排班、綁定、換床、寫數值都呼叫護理師拖曳時用的那幾支服務，操作者是登入不了的系統帳號 `SYSTEM-HOSPITAL-SYNC`，稽核記成「院方資料同步」。簡易版與專業版因此看到的是同一套資料、同一種稽核
- **護理師的更正優先**：提前結束或換床之後，同一筆療程的狀態與床位不再被同步改回去（`nurse_modified_at`、`bed_nurse_modified_at`）
- **判斷不了的標出來，不猜**：預計結束時間可能是預排值，不拿它判定下機，過了很久還沒有結束體重就標「待確認下機」（1007 迭代 17.5 起「預計結束」一律是開始後四小時）；平板沒自動接上時標出原因（平板正在別人的療程中、不在線上、停用或尚未佈建、院方的床位是停用的床或認不出來）；**還沒配平板的病人不算問題**，首波只有少數病人用平板，其餘只出現在床位圖上；超過設定時間沒更新，床位圖上方出現提示，這段期間護理師可到專業版手動處理
- **正式環境的兩道防線**：啟動時位址的主機是 `hospital-api-sim` 就拒絕；抓到的回應帶 `x-hd-simulated` 就整次作廢。模擬部署要以 `HD_SIMULATION_DEPLOYMENT=yes` 明示
- **推送**：有新資料時護理端串流多一種 `HOSPITAL_SYNC` 事件；平板訂閱 `GET /device/stream`，**事件只說「有新資料」、不帶數值**，平板收到後自己重取 `GET /device/home`
- **探測工具** `npm run probe:hospital-api` 與同步共用解析程式，**只印結構與型別，不印任何值與位址**；位址在探測時當場輸入，不寫進 `.env`（部署手冊《從零部署本系統》V-30a）

實作位置與開發機怎麼開見 6「迭代 15」。

______________________________________________________________________

## 6. 已完成範圍

> **迭代 1～23 收在子文件**：《[技術端進度報告之一：迭代 1～23 的完成範圍](https://94sh09sh19sh.github.io/hd-docs/latest/reports/progress-technical-iterations-1-23/index.md)》，各迭代的小節標題照舊；本報告其他地方寫的「見第 6 節「迭代 19」」，到子文件找同名的小節。
>
> **收入方式：一次性收入**（1015）。**迭代 24 起做完的迭代照舊寫在本節**、排在「規模」之前，不再搬進子文件；子文件不再追加，只在更正時改。下方「規模」與「共用常數的角色」是跨迭代的總表，留在本節，照舊每個迭代補一欄。

### 迭代 24（1017～1018）：遊戲化之五——花園與相簿的擴充

使用者 1015 看過迭代 21～23 之後的六個決定（《[透析中的遊戲化之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-expansion/index.md)》），實作規格書 4.24。畫圖的量大，照迭代 23 的做法切成四次子迭代：

| 子迭代       | 做了什麼                                                                                                                                  | 驗收                                           |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| 24.1（1017） | `garden.ts` 的花 12 → 36 種、`VISITOR_CATALOG` 24 種；插畫拆成畫具與色票、起始 12 種、新的 24 種花、24 種訪客四支；「欒」「蕎」進字型子集 | `verify:iteration24-1`                         |
| 24.2（1017） | 相簿第三批 30 張（學校、街上與市場、田裡與海邊）；開關的門檻只看起始的六個主題                                                            | `verify:iteration24-2`                         |
| 24.3（1017） | 相簿第四批 30 張（聽的看的、穿的戴的、洗澡與打扮），120 張八週不重複                                                                      | `verify:iteration24-3`                         |
| 24.4（1018） | 種子袋、小訪客、兩個圖鑑；`garden_visitors` 與 `game_events.visitor_code`；`GET /device/games/album/collection`                           | `verify:iteration24`、`verify:iteration24:api` |

**接手時要知道的幾件事**：

- **袋子裡有幾顆不存**：快照只存「第幾次療程種了幾顆」（`sown`），換了一次療程自然是 3 顆——這就是「補到」而不是「累加」，不靠任何上限判斷
- **小訪客的判斷是平板送的一步**（`LOOK`），不是伺服器讀花園時自己算：斷線時點開花園照樣會來，連線後伺服器照序號重算出同一隻（月份也照那一步的時間）。來不來、來哪一隻照快照裡的花園編號（`key`）與第幾次療程的雜湊，**沒有亂數**
- **第一次點開花園就寫存檔**（原本第一步之後才寫）：花園編號是伺服器給的亂數，要寫下來才固定
- 門口一欄改成 240px、澆水與養分兩欄；最壞的情形量過剛好不捲動，**門口再加東西要先量**
- 相簿圖鑑要連線（平板快照沒有貼紙）；花園圖鑑把平板快照裡的 `bloomed`、`met` 疊上去，斷線照樣翻得到

### 迭代 25（1018）：緊急通報——頂端橫幅、床邊前速覽、護理紀錄連動

使用者 1015 操作護理端後提出的四件事（《[緊急通報的處理流程與護理紀錄連動](https://94sh09sh19sh.github.io/hd-docs/latest/notes/emergency-handling-redesign/index.md)》），實作規格書 4.25。三次子迭代同一天做完、程式一筆 commit：

| 子迭代 | 做了什麼                                                                                                                                                                                                                                                                        | 驗收                                                               |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 25.1   | `realtime-context.tsx` 的 `pruneAlerts`：開場快照、狀態推送、求助推送、輪詢補位快照四處修剪頂端橫幅；`HelpRequestAlerts` 不動                                                                                                                                                   | `verify:iteration25` 步驟 1、`verify:iteration14-4`                |
| 25.2   | `HospitalApiColumn` 多十二個位置、`hospital-api.format.ts` 多讀；`dialysis_vital_records` 加四欄、新表 `dialysis_session_settings`；`GET /help-requests/:id/bedside`（`help-bedside.service.ts`）；`bedside-brief.tsx`；簡易版紅框與格子只開速覽、`id-card`；專業版「病人簡介」 | `verify:iteration25` 步驟 2～4、`verify:iteration25:api` 步驟 2、3 |
| 25.3   | `nursing_records.source_help_request_id`（唯一）、`HELP_RESPONSE`；`HelpResponseDraftService`、`nursing-records/help-response.ts`；結案同一個交易建草稿、補改重組；`help-candidates`、`help-responses`、`:id/template` 三支                                                     | `verify:iteration25` 步驟 5、6、`verify:iteration25:api` 步驟 4～8 |

**接手時要知道的幾件事**：

- **橫幅的修剪有 5 秒寬限**（`PRUNE_GRACE_MS`）：後端寫進資料庫到快取更新之間有幾毫秒，那段時間發出的快照時間已晚於送到時間、裡面卻還沒有它；沒有寬限的話，那一則緊急的會被誤拿掉
- **速覽只讀**：不寫稽核、不改狀態；整個簡易版只有速覽的「我接手」呼叫 `actions.acknowledge`（`verify:iteration25` 數這個）
- **蓋在平板區上的層要寫明格子**：`.wb-brief-layer` 用 `grid-row: -2 / -1`，所以 `.wb > .wb-map`、`.wb > .wb-rail` 也寫明自己的格子，不然自動排版把平板區擠到右欄
- **段落在交易之前組好**（要讀院方量測與問卷），`resolveWithFollowUps` 多收一個 `draft`、在同一個交易裡 `createNursingRecordIn`；唯一鍵擋下時整筆不成立、回 409
- **改套範本之後補改不重組**（`regenerate` 看 `templateCode`）；`recompose` 只動草稿、AI 初稿作廢、呼叫紀錄照留
- **速覽的院方欄位認不出就當沒有值**（`lenient`），不像其他欄位整次透析退回；第三次進院用探測工具看它們的實際單位

### 迭代 26（1018）：管理儀表板、獎勵制度與對外揭露的更新與修正

使用者 1017 要求更新迭代 19（《[管理儀表板、獎勵制度與對外揭露的更新與修正](https://94sh09sh19sh.github.io/hd-docs/latest/notes/management-rewards-disclosure-update/index.md)》），實作規格書 4.26。三次子迭代同一天做完、各一筆程式 commit：

| 子迭代 | 做了什麼                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 驗收                                                                                            |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 26.1   | `METRIC_DEFINITIONS` 9 → 52 條（多 `section`、`countLike`、`shiftScoped`、`requiresAnyFlag`），分母依療程、有配平板＝有過綁定；成效回應多 `coverage`、`trend`、`sparklines`、`changes`、`categories`、`outcomes`、`quizTopics`、`games`，每一列帶 `availability`；工作量多 `severity`、`weekHour`、`concurrency`、`paperwork`，班表關著時沒有那兩欄；新表 `metric_definition_changes`、`device_connection_gaps`（`DeviceRepository` 更新最後連線時補記）、`external_report_suppressions`、`external_report_baselines`；對外報表的次要遮蔽、跨報表比對、依月份；`TREATMENT_SHIFT_START_HOURS` | `verify:iteration26` 步驟 1～6、`verify:iteration26:api` 步驟 1～6                              |
| 26.2   | 圖表色 token（`--c-chart-*`、`--c-heat-*`）；`dashboard-charts.tsx`（只用 React 畫 SVG）；成效、工作量、簡報、對外報表改成圖；`GET /external-reports/:id/printable`；`npm run showcase` 60 天合成資料                                                                                                                                                                                                                                                                                                                                                                                        | `verify:iteration26` 步驟 7、`verify:iteration26:api` 步驟 7、`check:ui:design` 的 `panel` 設定 |
| 26.3   | `REWARD_PROGRAM` 取代 `REWARD_SCORING`；`handler_declarations`（五個各自唯一的外鍵，一筆事一位）、`nurses.status` 多 `ROSTER`、`ROSTER_PENDING`；`/handlers` 六條；接手、結案、簽核、審閱、完成追蹤帶 `handlerNurseId`；`handler-picker.tsx`；`PerformanceRepository.rewardEvents` 改讀指名、預設規則五條                                                                                                                                                                                                                                                                                    | `verify:iteration26` 步驟 8、9、`verify:iteration26:api` 步驟 8～13                             |

**接手時要知道的幾件事**：

- **指標的真本只有 `METRIC_DEFINITIONS`**：快照、對外報表、簡報都指著代號，迭代 19 的九條代號不能改名；新指標加在這裡，標好級別、方向、可不可以對外
- **算不出來就寫原因**：`availability` 是「開關關著」「還沒開始記」「沒有資料來源」時，畫面與報表都不寫 0；班表關著時回應裡**沒有**「每位當班護理師」的欄位（不是 null），`verify:iteration26` 數這個
- **斷線紀錄以「把最後連線時間從舊值改掉」的那一個請求為準**，兩個請求同時進來不會記兩次；還沒回來的那一段當場算、不寫
- **圖的元件不得引用語意色**（`dashboard-charts.tsx` 與 `.dash-` 開頭的樣式），線型與花紋照系列的順序；新圖一律用這支，不要引入圖表套件
- **處理者要在同一個請求裡帶、先檢查再動手**：開關關著帶了回 409、不在名單上回 400；**計分不讀四個帳號欄位**（`verify:iteration26` 步驟 8 檢查原始碼）
- **開關關著時「獎勵制度」頁的版位也改不了**（導覽守衛先擋），腳本與手動測試都要先開開關再設版位

### 迭代 27（1018）：病人平板固定橫放

1014 使用者定正式版病人平板固定橫放（清冊 Q-33 第 2 題），1017 排成迭代 27（實作規格書 4.27）。不切子迭代，程式一筆 commit；手動測試在《[迭代 27 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-27/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                      |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 外殼       | **沒有改**。`AndroidManifest.xml` 的 `MainActivity`、`ProvisioningActivity` 從迭代 10 起就是 `sensorLandscape`，v0.3.0 也是；`verify:iteration27` 第 1 步用 `git show <SHELL_TAG>:…` 讀釘住的 tag 核對                                        |
| 病人端     | `styles.css` 七段 `@media (orientation: portrait)` 拿掉；註解與營運參數說明裡的「直放」「800×1280」改掉；`vmin`／`vh` 的數值不動                                                                                                              |
| 麻將       | `MAHJONG_LEVELS` 多 `{4,10,connect}`、`{4,12,connect}`；`MAHJONG_MAX_COLS` 12（1280×800 牌桌內容區實量 1192×528px）；`placeWithRetries` 先照原本亂序試 40 次，再「深的先放」（`placeSolvable(…, deepFirst)`）試 40 次，最後才 `placeAdjacent` |
| 工具與腳本 | `demo:patient` 拿掉 `--portrait`；`verify:iteration27`（不需要後端，七步）；16、17-4、22 三支的直放與 4×8 檢查改掉                                                                                                                            |

**接手時要知道的幾件事**：

- **再加級只能加在 `MAHJONG_LEVELS` 最後**：快照與 `game_events.level` 存的是編號，插在中間會讓舊存檔換了一級；`MAHJONG_MAX_COLS` 要跟著最大的那一級，後端 `@Max` 照它算
- **4×12 已經是 1280×800 的上限**：一列 13 張 80px 放得下、取偶數 12（卡住時的最後保險要靠偶數行）；要再大只能加列，高度只剩 528px，四列 452px 已經用掉大半
- **發牌的改法刻意不動原本放得下的牌面**：同一個種子先跑原本的 40 次，亂數的消耗順序一樣；只有原本會落到保險的那幾桌換掉。改發牌時用 `verify:iteration27` 第 4 步看「沒有一桌落到保險」
- 後端路由、資料表、稽核動作、權限、開關、營運參數都沒有增減，下面規模表沒有它那一欄

### 迭代 27.1（1027）：病人平板頂列一列、任務醒著才出現、午夜前後的鎖

使用者 1025 看過迭代 27 之後的病人平板提出三件事，同日定案（實作規格書 4.27.1，分析與量測在《[迭代 27.1 修正紀錄](https://94sh09sh19sh.github.io/hd-docs/latest/notes/iteration-27-1-fixes/index.md)》）。不切子迭代；手動測試在《[迭代 27.1 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-27-1/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 共用定義   | `hospital-api.ts` 加 `PATIENT_TASK_PROMPT_RULES`（醒著 2 分鐘、求助後 15 分鐘、間隔 20 分鐘、最多 2 次、截止 `DIALYSIS_SESSION_MINUTES - 15`）；`operations.ts` 兩個時點預設 180／150、上限接截止；`DeviceHelpRequestView` 拿掉 `outcomeSummary`                                                                                                         |
| 後端       | `help-requests.service.ts` 不再組結案那一句；遷移 `…_iteration27_1_patient_task_timing` 只改值（仍是舊預設或超過 225 的改成新預設，每一筆先寫 `OPERATIONAL_SETTING_UPDATED` 稽核）；`hospital-api-sim-schedule.ts` 抽出排法，開始時間不早於啟動那天 00:00                                                                                                |
| 病人端     | `HomeScreen.tsx` 狀態一次一句、任務圖示一次一個；`styles.css` 基本資訊區 `nowrap`、欄距 24px、進度條 `flex: 1 1 0` 最窄 100px、姓名最寬 4em；`patient-tasks.ts` 的 `taskToPrompt`／`recordPrompt`／`dismissPrompt`；`App.tsx` 記最後一次碰平板的時間、碰完 1.5 秒才換畫面；`device.ts` 首頁快取帶 `bindingId`，開機時清掉上一位留下的 `hd.session.` 資料 |
| 工具與腳本 | `demo:patient` 午夜前後照常跑；15:api、16:api、24、25:api 的時段限制保留、訊息統一；`verify:iteration27-1`（不需要後端，八步）、`verify:iteration27-1:api`（暫存資料庫實套遷移）；5、14、20 三支隨需求改（實作規格書之一第二十二次）                                                                                                                     |

**接手時要知道的幾件事**：

- **頂列的寬度沒有餘裕**：1280×800 的最壞組合（床號 A12、姓名 4 個字、1 個任務、遊戲、「護理師收到了」）實量只餘 59px。基本資訊區要加任何東西，先照實作規格書 4.27.1 驗收現況的量法重量
- **自動出現的紀錄掛在 `hd.session.` 底下**：Session 失效一起清掉；「閒置回首頁」與「自己按回首頁」分開記，前者算一次但下次醒著還會出現，後者不再出現
- **時點只看這次綁定的首頁資料**：首頁資料沒回來就不判斷任務到期，不要再加 `??` 的寫死分鐘數
- 後端路由、資料表、稽核動作、權限、開關、營運參數的數目都沒有增減；遷移多一個

### 迭代 27.2（1027）：病人平板進度條的剩餘時間與結束時間、血壓單位

使用者 1025 指出進度條沒有時間、血壓沒有單位（實作規格書 4.27.2，判斷與量測在《[迭代 27.2 修正紀錄](https://94sh09sh19sh.github.io/hd-docs/latest/notes/iteration-27-2-fixes/index.md)》）。欄距 24px 隨 27.1 先做，其餘同日做完；手動測試在《[迭代 27.2 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-27-2/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 共用定義   | `hospital-api.ts` 的 `dialysisProgress().remainingMinutes` 改成結束時刻與現在時刻的分相減（先捨去秒）、夾在 0～240；新增 `remainingTimeText`（「剩 2 小時 19 分」，0 回 `null`）                                                                                                                                        |
| 病人端     | `HomeScreen.tsx` 收 `startedAt`、`endsAt`（取代 `progress`），用 `useMinuteClock` 那個 `now` 跑 `dialysisProgress`；拿掉 `clock` 圖示、三條刻度、底下一行字、`aria-valuetext`；`styles.css` 進度條改上下兩層、最窄 6.8em、`container-type: inline-size`，≤ 12.2em 收結束時間；`TodayPanel.tsx` 血壓圖 `unit="毫米汞柱"` |
| 圖示       | `sync-icons.mjs` 拿掉 `clock`，重產病人端 `icon-data.ts`（61 個）                                                                                                                                                                                                                                                       |
| 工具與腳本 | `verify:iteration27-2`（不需要後端，六步）；`verify:iteration27-1` 的「最窄 100px」隨需求改（實作規格書之一第二十三次）                                                                                                                                                                                                 |

**接手時要知道的幾件事**：

- **剩餘分鐘是時分相減，不是毫秒相減再進位**：畫面上「13:25 結束」與現在時間減得出來的才對；後端即時總覽送給護理端的 `remainingMinutes` 同一支，護理端目前沒有畫面顯示它
- **頂列最壞組合（A12）進度條區塊實量 159px、最窄 136px，只餘 23px**；基本資訊區要加東西先重量（量法在實作規格書 4.27.2 驗收現況）
- 容器查詢的門檻寫成 em（`--t-meta` 是固定 20px）；改進度條的字級要一起改最窄與門檻，`verify:iteration27-2` 第 4 步會擋
- 後端路由、資料表、遷移、稽核動作、權限、開關、營運參數都沒有增減

### 迭代 28（1027）：蒐集資料的完整取出

院方 1026 要求系統蒐集的資訊日後全部取得出來、供後續計畫分析（實作規格書 4.28，規劃在《[蒐集資料的完整取出](https://94sh09sh19sh.github.io/hd-docs/latest/notes/data-extraction-plan/index.md)》，與規劃不同的地方在它第 11 節）。三次子迭代同一天做完；院內的步驟在部署手冊[《取出資料》](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-data-export/index.md)，手動測試在《[迭代 28 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-28/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 共用定義   | `data-export.ts`：十二類（中文類名）、五種匯出分類、98 張表每張的類別、中文名稱與每一欄的分類（不 import 任何東西，腳本直接轉譯載入）；取出紀錄的狀態、等級、範圍與 `ExportRunEntry`；稽核動作 `DATA_EXPORT_RECORDED`                                                                                                                                                                                 |
| 盤點       | `check:export`（納入 `check:all`）：有表沒歸類、欄位沒登記、登記了卻不在、資料字典那一格不一致都擋                                                                                                                                                                                                                                                                                                    |
| 取出指令   | `apps/api/scripts/data-export.mjs`（純 Node、只用 Prisma 的原生查詢）：`--list`、`--all`／`--category`／`--tables`、`--with-parents`、`--from-backup`、`--level full`／`pseudonymized`、`--keep-free-text`；用途、核准文號、經手人、等級缺一不跑，印摘要後要打 yes；正本只下一道 `VACUUM INTO`，其餘讀快照；輸出包、SHA256SUMS、假名化金鑰與對照表在輸出包外；紀錄附加到備份目錄的 `export-log.jsonl` |
| 部署       | compose 的 `data-export`（`export` 設定檔、`network_mode: none`、不掛金鑰資料卷）、`HD_EXPORT_DIR` 必填；映像檔多帶資料字典；`check:container`、`check:egress` 跟著改（實作規格書之一第二十四次）                                                                                                                                                                                                     |
| 後端       | 新表 `export_runs`（遷移 `iteration28_export_runs`）；`ExportLogService` 啟動時與每小時收紀錄、寫稽核；`GET /ops/exports`（唯讀，**取出本身沒有端點**）                                                                                                                                                                                                                                               |
| 護理端     | 系統管理多一個分頁「資料取出紀錄」（唯讀、沒有按鈕、表名寫中文）                                                                                                                                                                                                                                                                                                                                      |
| 工具與腳本 | `verify:iteration28`（不需要後端）、`verify:iteration28:api`（要 Prisma，真的跑取出指令八組）                                                                                                                                                                                                                                                                                                         |

**接手時要知道的幾件事**：

- **加表、加欄要同一個 commit 登記**：`data-export.ts` 補一筆、資料字典那一格補上，不然 `check:all` 不過
- **假名化級把值裡的 UUID 全部換掉**：要分析的表必須同一次取；對照表只記病人、護理師、平板的識別碼與直接識別的原值
- **取出紀錄不在匯出目錄**：在備份目錄的 `export-log.jsonl`，api 讀得到的地方；收過沒有看 `run_id`，檔案不改
- ~~**開發機的資料庫這一次沒有套上 27.1 與 28 的遷移**（開著的開發後端鎖著它），下次開發前先停掉再 `npm run prisma:deploy -w @hd/api`~~ 1028 已套上（30 個遷移全套）；鎖住它的是舊 session 留在背景的 `dev:api` watcher，跑 `:api` 回歸前先確認 3000 埠沒有人占著
- 1028 補：容器裡實跑（分冊 `al17`～`al19`）與取出紀錄頁（`al20`～`al22`）在開發機走過；系統管理「資料取出紀錄」的結果、等級、核准文號、經手人四欄改成不折行（實作規格書 4.28 驗收現況）
- 後端路由 221 → 222、資料表 97 → 98、稽核動作 157 → 158、遷移多一個；權限、角色、開關、營運參數沒有增減

### 迭代 29（1027）：連點成畫之一——遊戲模式

第四款遊戲的第一次（實作規格書 4.29，設計在《[透析中的遊戲化之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-benchmark/index.md)》3.1、6.1），沒有任何評估輸出。手動測試在《[迭代 29 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-29/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 共用定義   | `connect-dots.ts`：25 點版面產生器（版面代號 R1、保底 R1F）、點擊判斷（HIT／WRONG／REPEAT／EMPTY，離圓心 38px 內算點到）、快照、揭圖（由種子從 `ALBUM_SEED_CARDS` 抽）、中斷門檻 30 秒；`GameCode.CONNECT_DOTS`、開關 `CONNECT_DOTS`（預設關）、首頁 `connectDots`、病人詳細資訊算它一個相關開關 |
| 後端       | 新表 `connect_dots_boards`、`connect_dots_taps`（遷移 `iteration29_connect_dots`，只做加法）；`GET`／`POST /device/games/connect-dots`（掛開關）；存檔沿用 `game_saves`；**點到哪一個由伺服器依版面重算**；病人詳細資訊「本月連點成畫 N 盤」                                                     |
| 病人端     | 遊戲選單一顆（`waypoints`；五顆時排 3 ＋ 2，1028 截圖時補）、`ConnectDotsGame`、`connect-dots-sync.ts`（先存本機、照順序入列、綁定失效時先補送）；點錯畫面不變、沒有計時與動畫                                                                                                                   |
| 匯出登記   | 兩張表歸「遊戲」、每一欄登記匯出分類；資料字典第三十二章                                                                                                                                                                                                                                         |
| 工具與腳本 | `verify:iteration29`（不需要後端，九步）、`verify:iteration29:api`（全新資料庫，腳本自己在 3290～3339 埠起後端，六步）；`check:ui:design` 補兩組對比；`verify:iteration22`、`23` 隨新開關改（實作規格書之一第二十五次）                                                                          |

**接手時要知道的幾件事**：

- **版面由種子重算、不存**：改 `connectDotsLayout` 的規則等於改了每一盤舊資料的版面，要加新的版面代號（R2），R1 不動
- **牌面固定 1140×456px、不縮放**：落點換算成牌面座標才比得了；換解析度或改圓的大小要重算自身基準
- 揭圖不參照圖卡資料表，下架的圖卡也可能出現；沒有給小花園養分、沒有進管理儀表板、不寫稽核
- **對真實病人收資料前要先有 Q-38 的答覆**；分層變項的欄位沒有留
- 後端路由 222 → 224、資料表 98 → 100、功能開關 23 → 24、遷移多一個；稽核動作、權限、角色、營運參數沒有增減

### 迭代 30（1028）：連點成畫之二——標準模式與跟自己比（A 部分）

之五的第二次（實作規格書 4.30，設計在《[透析中的遊戲化之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-benchmark/index.md)》3.2、4、6.2）。**B 部分（圓、方交替）沒做**：Q-40 第 2 題還沒問，repo 與鏡像是公開的，先不寫成程式。手動測試在《[迭代 30 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-30/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 共用定義   | `connect-dots.ts`：四套固定版面 `CONNECT_DOTS_FIXED_LAYOUTS`（A1～A4，距離總和 75.7～76.2 格）、`connectDotsBoardLayout`、輪替 `connectDotsFixedLayoutFor`、START 可帶 `layout`、快照第 2 版（那一盤多 `layout`，第 1 版升級補 null）、`DeviceConnectDotsState.standard`（時窗）、說明多「照您自己的速度」；新檔 `connect-dots-trend.ts`：`evaluateConnectDotsTrends`（固定算式、前 10 盤練習、取前 6 次中位數、附施測時點）；五個營運參數 |
| 後端       | `ConnectDotsService` 讀取與送出都回這次療程的時窗；START 收到時三條都核過（時窗裡、這個月還沒有、輪到的那一套）才記 `mode = STANDARD`，否則照平板畫的那一套記 `GAME`；`PatientDetailService.gameTrends` 多 `connectDots` 一段（「連點成畫」開著才有），同一筆調閱稽核                                                                                                                                                                      |
| 病人端     | 開始時 `connectDotsStartLayout(state.standard, now)` 決定帶不帶代號；牌面照那一盤的版面畫；開始了標準版就拿掉本機的時窗。**畫面沒有任何不同**                                                                                                                                                                                                                                                                                              |
| 護理端     | 狀態評估彙整那張卡多一段連點成畫標準版（同一個 `.trend-statement` 排法），不用紅色、沒有常模                                                                                                                                                                                                                                                                                                                                               |
| 工具與腳本 | `verify:iteration30`（不需要後端，八步）、`verify:iteration30:api`（全新資料庫，3340～3389 埠，五步）；舊腳本都不必改                                                                                                                                                                                                                                                                                                                      |

**接手時要知道的幾件事**：

- **固定版面的代號用過就不改內容**：要換加 A5 起；輪替看 `mode = STANDARD` 的列數
- **平板說要標準版不算數**：伺服器照自己的時窗、月份與輪替再核一次；不合的照樣記，只是 `GAME`，兩邊盤面才一樣
- 「前 10 次只當練習」看的是 `board_no`（不分模式），與資料字典 1027 的寫法不同，實作時改（4.30 開發端判斷 ⑤）
- B 部分要一支只做加法的遷移（B 的完成時間、B−A、B÷A 要分開記），答覆回來再開（**1110 做成迭代 30.4**，下一節）
- 後端路由、資料表、遷移、稽核動作、權限、角色、功能開關都沒有增減；營運參數 41 → 46

### 迭代 30.4（1110）：連點成畫之二之一——B 部分

實作規格書 4.30.4（開發端判斷①～⑨、驗收現況）；1110 醫師放行自製的圓、方交替版面（清冊 Q-40 第 2 題）。手動測試在《[迭代 30 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-30/index.md)》§30.6。

- 共用套件：四套固定 B 版面 B1～B4（寫死、距離總和都是 160.3 格、第一個點在四個不同象限）；快照第 3 版多記 `b`（第 1、2 版補 null）；平板多一種步驟 `START_B`
- B 部分 50 點全點（1 圓、1 方、2 圓……25 方）、**不畫線**（50 點擠在 90 格裡排不出線不穿點）；A 點完先一張圖解與「接著點」
- 伺服器：時窗多給 B 的代號、核標準模式多一條；舊版平板只帶 A 照樣算標準版、只是沒有 B
- 遷移 `iteration30_4_connect_dots_part_b`：`connect_dots_boards` 加 17 欄、`connect_dots_taps` 加 `part`；表 101 不變、遷移 30 → 31、路由 226 不變
- 護理端跟自己比多兩句（B 點完的時間、B−A），B 沒有常模；算式 `CONNECT-DOTS-TREND-v2`
- 驗收：`verify:iteration30-4`（八步）、`verify:iteration30-4:api`（五步）通過；`verify:iteration29:api`～`31:api`、`verify:acceptance`、`check:all` 照樣通過

### 迭代 30.5（1111）：連點成畫之二之二——點數由少到多、揭圖要像連出來的

實作規格書 4.30.5（規劃時的判斷①～⑦、實作時的判斷⑧～⑭、驗收現況）；使用者 1110 提出。手動測試在《[迭代 30 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-30/index.md)》§30.7。

- 共用套件：`connectDotsLevelFor(completed)`（0～1 盤 8、2～3 盤 12、4～5 盤 16、6～7 盤 20、8 盤起 25），點數看快照、不另給欄位；新檔 `connect-dots-pictures.ts` 20 張圖（外框頂點就是點、底色與細節只在外框裡）；版面代號多 `P-` 加圖的代號，同一級照盤數輪替
- 揭圖：`connectDotsRevealFor` 只有圖版面有圖，標準模式與 R1 回 null；`connectDotsRevealCode`（從相簿抽）拿掉；說明那一句拿掉「點完會看到一幅畫」
- 快照仍是第 3 版（`layout` 多認 `P-`，點數照圖驗，B 只跟固定版面）；開始那一步不帶版面照舊是 R1（還沒更新的平板）
- 伺服器：`point_count` 8～25、`reveal_code` 記圖的代號或空字串；練習期（營運參數，預設 10 盤）內或未到 25 點不給時窗、收到固定版面也記成遊戲模式
- 病人端：開始時帶快照選圖；點完牌面原地換成 `GardenArt` 畫的圖與首尾接起來的外框，那一句與「開始一盤」在頂列（`.cd-again` 行高 1.2，頂列與玩的時候同高）
- 驗收：`verify:iteration30-5`（七步）、`verify:iteration30-5:api`（三步）通過；舊腳本五支刻意改（之一第二十八次）；`verify:iteration29:api`～`31:api` 照樣通過

### 迭代 31（1028）：連點成畫之三——常模對照

之五的第三次（實作規格書 4.31，設計在《[透析中的遊戲化之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-benchmark/index.md)》4、5、6.3），**高風險**（SRS FR-N21，受 FR-R01～R08 約束）：只對合成資料病人執行，真實病人等 Q-02 書面確認與 Q-40 第 1、3 題。手動測試在《[迭代 31 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-31/index.md)》。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 共用定義   | `rules.ts`：第五項 `CONNECT_DOTS_NORM`、新種類 `TMT_A_NORM`（門檻：練習幾盤、最近幾天內）、`requiresNormTable`；常模表 `RuleNormStratum`（年齡、教育年數範圍、平均與標準差，十分之一秒）與 `parseNormTableText`／`validateNormStrata`（重疊擋下）／`findNormStratum`／`normPercentile`（常態換算、封頂 1～99）／`ageInYears`；結論字多四個、常模對照另擋 300 秒切點；預設規則 NORM-TMTA-01（草稿、示範常模表 8 組）；開關、稽核動作、匯出登記 |
| 後端       | 遷移 `iteration31_connect_dots_norm`（新表、`patients` 加三欄，`ADD COLUMN` 不重建表）；`RulesService`：只補沒有的預設代號（`seedMissingDefaults`）、建版本驗常模表、沒有常模表標不了生效、**真實病人在查表當下再核出處與常模表**、常模對照要「連點成畫」也開著、定時比對多讀最近 62 天有標準版的病人、`GET`／`PUT /rules/norm-profile/:patientId`（教育年數，寫稽核）；評估器 `evaluateTmtANorm`（純函式，記在那一盤上）                     |
| 護理端     | 病人趨勢「判斷輔助」那張卡多教育年數那一塊（`NormProfileBlock`）；「看依據」多常模表與三種偏差；沒有對到組寫「沒有對照」；系統管理建版本多一格常模表；`useNormFeatureOn`                                                                                                                                                                                                                                                                      |
| 病人端     | 不變                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 工具與腳本 | `verify:iteration31`（不需要後端，八步）、`verify:iteration31:api`（全新資料庫，3390～3439 埠，七步）；`verify-iteration18.mjs` 預設規則與功能的數目改成七條、五項                                                                                                                                                                                                                                                                            |

**接手時要知道的幾件事**：

- **預設常模表是開發端編的整數，不是常模**：不取自任何文獻（備註寫明）；臨床端書面提供正本後以新版本貼上、附出處、標為生效
- 百分位是**常態換算**，TMT 時間右偏；要用百分位切點就加一種規則種類，不要改 `TMT_A_NORM`
- 對到組就是 `met = true`（每一則都要檢視）；沒有那個年齡的組是 `met = false`；沒有出生日期、或要教育年數而沒填，**不留紀錄**（填了下一輪就比）
- 教育年數只有常模對照讀；院方資料同步不碰
- 後端路由 224 → 226、資料表 100 → 101、稽核動作 158 → 159、功能開關 24 → 25、遷移多一個；權限、角色、營運參數沒有增減

### 迭代 32（1111）：院方資料改讀檔——透析清單與檢驗資料

實作規格書 4.32（開發端判斷①～⑪、驗收現況）；1108 定案、1110 排、1111 做。手動測試在《[迭代 32 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-32/index.md)》（`ap1`～`ap20`）。

| 部分       | 做了什麼                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 共用定義   | `hospital-api.ts`：`HospitalDataMode`（API／FILE）、`HospitalScriptResult` 與中文、模擬標記檔名、兩個狀態檔名、去重的鍵、檢驗欄位對照表的預設值與 `parseLabFieldMap`；`operations.ts`：「讀檔頻率」改名、三個新營運參數與 `inHourWindow`；`platform.ts`：第四種臨床數值來源 `HOSPITAL_LAB_FILE`（院方檢驗）；四種稽核動作                                                                                                                                        |
| 設定與部署 | `HOSPITAL_DIALYSIS_LIST_DIR`、`HOSPITAL_LAB_DIR`、兩個狀態檔、`HOSPITAL_LAB_FIELD_MAP`；與 `HOSPITAL_API_BASE_URL` 二選一（`assertHospitalSourceExclusive`）；compose 兩個附加檔唯讀掛載、`COMPOSE_FILE` 帶進來、模擬部署的具名資料卷附加檔；映像檔先建 `/sim-files`                                                                                                                                                                                             |
| 後端       | `hospital-files.ts`（只讀：從檔尾每次往回讀 1 MB、遇到前一天就停；合段落；狀態檔；檢驗月份檔；錯誤翻成不含路徑的中文）；`HospitalSyncService` 拿到清單那一步分成 `fetchApi`／`readFiles`，之後的 `validateRows`／`apply` 共用；內容雜湊沒變就不寫入；狀態現況看腳本的 `last_success_at` 與示警時段；`HospitalLabSyncService` 與 `HospitalLabFileAdapter`（第四個實作）；系統帳號抽成 `HospitalSyncActor`；開關關著時臨床數值清單、匯入批次與判斷輔助濾掉院方檢驗 |
| 護理端     | 系統管理「院方資料同步」那張卡：來源、抓取腳本的狀態、提示時段、「內容沒變」、檢驗資料一段（讀檔紀錄與「立即讀檢驗資料」）；簡易版的「未更新」提示照用 `stale`                                                                                                                                                                                                                                                                                                   |
| 工具       | 探測工具在讀檔模式下只讀檢查兩個資料夾、只印結構；模擬院方 API 多寫檔模式（`HOSPITAL_API_SIM_FILES_DIR`，照契約寫兩種留底與狀態檔、放模擬標記檔）；`hospital-file-sim-writer.ts` 給模擬與驗收共用                                                                                                                                                                                                                                                                |
| 驗收       | `verify:iteration32`（不需要後端，九步）、`verify:iteration32:api`（三個全新資料庫，九步，含 2 GB 的月份檔）通過；`verify:acceptance` 通過；`verify:iteration15:api` 有一步在午夜到 05:10 之間造不出來（舊腳本的限制，見 4.32 驗收現況）                                                                                                                                                                                                                         |

**接手時要知道的幾件事**：

- **1111 稍晚學長答 `hb` 不用這邊處理**（院方 API 之二 A-5）：檢驗資料那一半（`HospitalLabSyncService`、`docker-compose.lab-files.yml`）程式照留、院內不掛，`HD_LAB_DIR` 留空；之後要讀先重問 I-9、I-12、I-13
- **合段落有一條契約沒寫的規則**（判斷①）：病人開始之後，舊段落裡沒有紀錄時間的預排列拿掉；開始時間在已經有紀錄之後才改的情形沒處理
- 讀檔模式的「資料多舊」來自抓取紀錄的 `script_last_success_at`，不是本系統讀成功的時間；看不到狀態檔時退回當月檔的修改時間
- 透析清單的狀態檔要在透析清單資料夾裡：抓取腳本的 `status_file` 部署時要改（第五次進院任務二之三 A-13）
- Docker Desktop 上 `create_host_path: false` 沒有效、`COMPOSE_FILE=` 空白的一行會讓 compose 讀不到設定檔（1111 實測）
- 後端路由 226 → 228、資料表 101 → 102、稽核動作 159 → 163、營運參數 46 → 49、遷移多一個；權限、角色、功能開關沒有增減
- **1111 開會**：三班是 08:00～12:00、13:30～17:30、18:00～22:00，`TREATMENT_SHIFT_START_HOURS` 的 12、17 分得對；提示時段預設值、分班界線同一天做成迭代 32.1（下一小節），抓取腳本時段是《之四》T-15；四小時照班別還是照開始時間待 Q-34 第 4 題，答「照班別」改的是 `plannedDialysisEndMs`（**1118 開會答照病人上機開始算，不改**）。下一次進院同一趟把腳本跑起來、換新 tag、首波上線（第五次進院任務二之三第 0.3 節），新 tag 出發前要整輪重做第三次進院之七～之九
- **1114 學長答《院方 API 之二》15 題**（之二之一第 3.6 節）：F-6 只在 07:00～23:00 抓——T-15 做成 `hd-hospital-fetch` v0.3.0 的 `fetch_hours`（時段外不打院方 API、不寫狀態檔，結束碼 0），狀態檔另加 `non_numeric_id_rows`，測試 72 項；K-2 整個 `API_Fetch` 搬到 C 槽、狀態檔改放指定資料夾（第四次進院 B-14a～B-14c）。學長的去重交接文件是「鍵見過就跳過」，腳本維持「內容變了再寫、讀的人以後面為準」：結束體重、結束血壓、實際脫水量、結束時間是整場共用欄、下機後才回填既有列（1029 探測進行中 34 場全空），跳過的話 `mergeDialysisSegments()` 永遠拿不到結束體重。本系統的程式不必改：K-3、K-4、F-2 的答案都是迭代 32 已經做的

### 迭代 32.1（1111）：三班時間

實作規格書 4.32.1（開發端判斷①～⑤、驗收現況）；1111 開會答 Q-34 第 2 題，同一天做。手動測試在《[迭代 32 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-32/index.md)》§32.8（`ap21`～`ap24`）。

- 「未更新」提示時段預設 0～24 → **8～23 時**；遷移 `iteration32_1_stale_alert_hours` 只改還是 0、24 的值、各寫一筆系統稽核（照 27.1 的做法），院內主機還沒裝過 32，換版時後端啟動直接補 8、23，現場不必多一步
- 分班界線**拆成兩套**（判斷①）：療程的開始時間照留 12、17 時（院方資料自動建立的療程、簡易版拖病人上平板，簡易版改用 `@hd/shared` 同一支）；工作量（簽核與審閱落在哪一班、熱圖的虛線）改照分鐘、以兩班空檔的中點 12:45、17:45 為界（`TREATMENT_SHIFT_WORK_START_MINUTES`、`taipeiMinuteOfDay`）
- 三班時間寫成 `TREATMENT_SHIFT_TIMES` 一處，給第 4 項答「照班別」時用；第 4 項答覆前不動（`plannedDialysisEndMs` 照舊開始後四小時）
- 新增 `verify:iteration32-1`（六步）、`verify:iteration32-1:api`（七步，要 Prisma、不必開後端）；迭代 32 的兩支腳本刻意改兩處（之一第二十九次），`verify:iteration32:api` 九步照樣通過
- 路由、表、稽核動作、營運參數個數不變；遷移多一個（33）

### 迭代 32.2（1124）：院方數值超出範圍改成放行

實作規格書 4.32.2（做法、驗收現況）；1118 開會醫師建議不要擋、1120 使用者定 0.11 第 3 列 ②，1124 使用者開口才做。手動測試在《[迭代 32 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-32/index.md)》§32.9（`ap25`～`ap28`）。

- 院方資料這條路的判斷寫在 `hospital-api.adapter.ts` 的 `hospitalValueProblem()`：只擋負數與讀不懂的值（換算後不是整數或超過整數欄上限），不再用 `CLINICAL_VALUE_DEFINITIONS` 的常見範圍；範圍本身沒改，人工輸入、檔案匯入、院方檢驗照舊用它
- 四個值分開判斷：同步時 `partitionHospitalValues()` 分成兩包，被擋的那包單獨送匯入服務（照舊記一筆被拒的稽核，不寫值），其餘照寫；介面層「一包有一個不合格就整包拒絕」的約定不動
- 認不出的字串照舊在 `hospital-api.format.ts` 讓那一次透析整個不要（32 的資料契約）；同一個原因每 3 分鐘再記一筆是迭代 32.3 第 1 列（1124 做完，見下一節）
- 用到這四個值的地方逐一看過（適足性、體重增幅規則、床邊速覽、病人端面板），不必改；病人端面板 1280×800 實際量，整數 4 位以內放得下
- 新增 `verify:iteration32-2`（五步）、`verify:iteration32-2:api`（五步，接假的院方 API、要 Prisma、不必開後端）；`verify:iteration32`、`32-1`、`verify:iteration32:api` 照樣通過
- 路由、表、稽核動作、營運參數、遷移個數都不變

### 迭代 33（1124）：求助一點送出與倒數自動送出

實作規格書 4.33（做法、驗收現況）；SRS FR-P06 1123 改寫、附錄 C.2 的 `SX_UNSPECIFIED`、FR-M05 1123 補，1124 使用者開口才做。手動測試在《[迭代 33 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-33/index.md)》（`aq1`～`aq18`）。

- 狀態機在 `@hd/shared` 的 `help-countdown.ts`（純函式）：`helpFlowOnPick`／`OnSeverity`／`OnTick`／`OnHome` 回送出、更新、開了又關或不做；`HelpTask.tsx` 只照它做，秒數是 null 時整段不走（迭代 14.2 的流程原樣）
- 「病人還沒選」是 `HELP_CATEGORY_UNSPECIFIED`（臨床組、緊急），不進 `help_categories`：`ContentLabelSnapshot` 與 `PerformanceRepository.helpCategories()` 補上它，`RESERVED_HELP_CATEGORY_CODES` 擋護理部建同一個代號；送出「還沒選」不看開關（平板可能停在切換前的畫面）
- 開關 `HELP_COUNTDOWN`（病人端畫面那一組、預設關、隨時可開）、營運參數 `HELP_COUNTDOWN_SECONDS`（8、5～15）；首頁 `behaviour.helpCountdownSeconds`，關著是 null
- 端點兩條：`PATCH /device/help-requests/:id`（`updateOpenByPatient` 把「還沒結案」寫在同一個 UPDATE 的條件裡；換類別沒帶急迫度用新類別的預設；分派重算；點類別的時間只記第一次）、`POST /device/help-requests/dismissed`（只記稽核、回 204）。更新推 `refreshTreatmentSession`、不推 `HELP_REQUEST`（總覽螢幕以 id 判斷新通報，不重響）
- 遷移 `iteration33_help_countdown`：`help_requests` 加 `opened_at`、`category_chosen_at`、`auto_raised`，只做加法；匯出分類「一般」；稽核動作加兩種（病人改同一則、開了又關）
- 護理端：`pruneAlerts` 在狀態推送時把頂端橫幅換成最新的那一份；緊急通報頁件數不變、內容變了也重拉；工作量 `unspecified`（開關開著才有，`unspecifiedMonths` 每月一列）與 `UnspecifiedCard`（百分比堆疊＋看表格）
- 新增 `verify:iteration33`（八步，不需要後端）、`verify:iteration33:api`（八步，自己起後端接假院方 API、要 Prisma）；`demo:patient` 上用無頭 Chrome 截 1280×800 六張

### 迭代 40（1202）：稽核批次 A——資料不寫到錯的病人、求助一定有人看到

實作規格書 4.40（範圍 17 列、沒做的、驗收現況）；《全專案稽核與修正規劃》第 4 節批次 A。四個子代理分後端求助、病人端、護理端、AI 初稿並行改，主對話整合。手動測試在《[迭代 40 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-40/index.md)》（`ax1`～`ax16`）。

- 後端：`realtime-reconcile.task.ts` 每 30 秒呼叫 `RealtimeStateService.reconcile()`，整批重算總覽快取逐列比、實質變化才推，快取沒看過的待處理求助補發；單列寫入序號與重建世代號防舊結果蓋新；快取成員加 `listCarryOver`（前一日仍進行中或平板還綁著），規則定時比對加 `inProgressSessionsOn`（前一日）；`raise` 推播失敗重試一次、不回 500；`HELP_REQUEST` 事件加 `escalated`；`symptoms.service.ts` 照問卷宣告的版本驗
- 營運參數 `HELP_UNACKNOWLEDGED_CALL_BELL_SECONDS`（預設 90、30～600），經 `PatientHomeBehaviour.helpUnacknowledgedCallBellSeconds` 給平板
- 病人端：`ErrorBoundary.tsx`（`ContentBoundary`、`RootBoundary`）、`crash-recovery.ts`、`device-error.ts`（`classifyDeviceError`）、`help-safety.ts`；自動送出再試在 `@hd/shared` 的 `help-countdown.ts`（`HELP_AUTO_RETRY_*`，`helpFlowFailed` 多一個必填的 `nowMs`）；`wipeLocalSession` 給換人與 401 共用；圖示 `bell-electric`
- 護理端：`patient-scope-core.ts`、`patient-scope.ts`（`useRequestGate`、`useScopedLoad`）、`pending-actions.ts`（`flushPendingActions`）；`realtime-context.tsx` 的 `discoverAlerts`；`api.ts` 的 `request()` 預設 15 秒逾時
- AI 初稿：草擬開始時記下預填與範本、寫回時比對；`AiGatewayService.wouldBlock`；`HelpResponseDraftService.onRecomposed`／`notifyRecomposed`；`AiJobRepository` 加只看排隊中的查詢
- 新增 `verify:iteration40`（病人端、護理端各 10 步，不需要後端）、`verify:iteration40:api`（求助 12 步、AI 初稿 5 步）；迭代 9、21、27.1、33、39 的驗收照新行為改（實作規格書之一第三十八次）

### 迭代 41（1202）：稽核批次 B——升級與還原不會壞在半路

實作規格書 4.41；《全專案稽核與修正規劃》第 4 節批次 B。在另一個 clone（同一個 master）與迭代 40 並行做。手動測試在《[迭代 41 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-41/index.md)》（`ay1`～`ay9`）。

- `scripts/lib/hash-file.mjs`、`src/infra/file-hash.ts`：雜湊改串流（DATA-01，2 GiB 以上的資料庫檔）；`db-update.mjs`：遷移前只用原生 SQL 碰舊表（DATA-03）、遷移中途失敗導向還原備份（DEPLOY-03）；`restore-backup.ts`：還原前檢查殘留檔與版本（DATA-06）
- `prisma-cli.mjs` 白名單與 `seed.ts`：正式環境擋破壞性指令（DEPLOY-02）；`check-migration-safety.mjs` 擋會讓遷移中途失敗的寫法（DATA-07）；`backup.service.ts` 排程備份錯過補做、失敗重試（DATA-09）
- `package-lock.json`：`npm audit fix`（不加 `--force`）修正式相依的已知弱點（DEPLOY-04）；DEPLOY-05（換 Node 主版號）另排
- 部署手冊 W-19、W-20、備份與關機、疑難排解跟著改；新增 `verify:iteration41`、`verify:iteration41:api`；`verify:iteration32-3` 第 2 步改認原生 SQL（第三十九次）

### 迭代 51（1205）：帳號停用與重設、登出清乾淨、總覽螢幕顯示用帳號（稽核 G1 帳號那一半）

實作規格書 4.51；稽核 G 批明細 G1 的帳號那一半（SEC-03＝NADMIN-04、NCORE-18、NCORE-O5 剩下、NCORE-11 剩下），照母文件第 6 節第 3 題的決定（護理長與管理者都可以操作）。與迭代 49 同一個工作目錄（U 包）；傳輸加密那一半是迭代 52，在獨立 clone 做。牽涉安全細節的做法只寫在私人紀錄 `deploy/records/1201-project-audit/SEC.md`、`NADMIN.md`、`NCORE.md`，這裡只寫結構。

- shared：新檔 `account-management.ts`（`accountActionBlock`，後端與畫面共用同一支規則）；`Permission.NURSE_ACCOUNT_MANAGE`（`nurse:account-manage`，給護理長與護理站管理者，不隨審核權限分享）；`NurseRole.WALL_DISPLAY`（列在唯讀角色，權限只有病人監看）；三種稽核動作；`NurseProfile.passwordResetAt`、`NurseAuthErrorCode.ACCOUNT_SUSPENDED`；導覽「帳號審核」兩種權限任一即可
- 後端：`GET /nurses/accounts`、`POST /nurses/:id/suspend`、`/reactivate`、`/reset-password`；`nurse.repository.ts` 條件式改狀態、重設；守衛每個請求看帳號狀態；遷移 `iteration51_nurse_password_reset`（`nurses.password_reset_at`）；總覽、即時串流、院方同步現況、今天的花瓶四支加 `@AllowReadOnlyRoles()`（其他唯讀角色沒有病人監看權限，仍是 403）
- 護理端：`NursesPage.tsx` 加「停用與密碼」欄（臨時密碼只放在畫面記憶體）、`ChangePasswordPage.tsx`；新檔 `realtime-reset.ts`（登出後的空狀態、世代閘門），`realtime-context.tsx` 登出全清、晚到的回應丟掉；`api.ts` 的 `classifyAuthFailure` 與新訊號 `session-ended`，`auth-context.tsx` 回登入並說原因、總覽螢幕例外（`isWallScreen`）；`App.tsx` 顯示用帳號不論網址只畫總覽螢幕
- 新增 `verify:iteration51-U`（`verify:iteration51:api`）：步驟 11 原本找改名前的 `keepsOwnAuthAlarm`（144 過 1 紅），1205 晚在 `4708dde` 改認 `isWallScreen` 後通過；顯示用帳號那一段的後端驗收（步驟 12）還沒補；`verify-iteration44-nurse.mjs` 兩項、`verify-iteration25.mjs` 一項跟著新寫法改
- 待使用者確認：非最高權限只能處理權限不超過自己的帳號（護理長與管理者因此互相不能處理）；待決定：臨時密碼有效期限、顯示用帳號的登入時效；「以 ○○ 身分簽核」沒做
- 院內換版：一支只加欄的遷移；帳號停用與重設、顯示用帳號的建法在部署手冊《本系統換版與退回之一》1.6

### 迭代 52（1205）：護理端改加密傳輸、伺服器憑證到期警示、外殼來源核對

實作規格書 4.52；稽核 G 批明細 G1 的傳輸加密那一半（SEC-01＝DEPLOY-01、DEPLOY-10、PAT-13＝DEPLOY-13、SEC-15＝PAT-20、NCORE-16），照母文件第 6 節第 2 題的決定，在獨立 clone 做。結構：nurse-web 比照 patient-web 以同一張伺服器憑證走 HTTPS 並轉送 `/api/`，護理端改同源建置；api 的埠只綁 `127.0.0.1`；後端新模組 `transport-security`（2 條路由：伺服器憑證到期、外殼安裝檔核對值）；靜態服務每小時重讀憑證；`shell.pin` 加 `SHELL_COMMIT`。沒有遷移；`packages/shared` 只有加法。安全細節只寫在私人紀錄 `deploy/records/1201-project-audit/SEC.md`、`DEPLOY.md`。

### 迭代 55（1214）：收案名單——只蒐集收案者的研究資料

實作規格書 4.55；IRB 送審稿 v3 寫「不蒐集未收案病人的個人資料」，系統原本沒有收案概念。清冊 Q-45 沒答，照開發端建議做、**掛在營運參數「收案名單」後面預設關著**。結構：

- 判斷：`ParticipationPolicyService`（全域，跟 `ResearchExclusionService` 同一個模組）：擋＝收案名單開著而且未收案；`initialStatus()` 給院方同步與 `PatientsService` 建主檔時用
- 院方同步：`HospitalSyncService.syncDialysis` 未收案的跳過 `storeVitals`、`importValues`；`HospitalLabSyncService` 未收案的不寫、記下檔案，收案後 `reopenFilesWithNewPatients` 重讀；`ClinicalDataImportService`、`SpeechConsentsService.register` 擋；`BindingService` 看營運參數 `UNENROLLED_TABLET_ALLOWED`
- 收案：`ResearchService.enroll`（未收案、補登、重新收案三種）、`enrollmentList`；`ResearchExclusionService.remove`；`patients` 四欄；`research/participation.ts` 組研究參與（病人詳細資訊共用）
- 研究取出：`apps/api/scripts/lib/research-scope.mjs`（快照上照 `PATIENT_ERASURE_PLAN` 與 `PRAGMA foreign_key_list` 拿掉範圍外病人、稽核列直接拿掉、未收案每月筆數）；`data-export.mjs` 多一步、`未收案統計.csv`、manifest `researchScope`
- 護理端：系統管理分頁 `SystemEnrollmentPanel`（`research:enroll`）；`researchStatusText` 多未收案與收案日；錄音同意卡一句
- 規模：2 條路由（269）、2 種稽核動作（198）、1 個權限碼（34）、2 個整數營運參數（57）、1 支只加欄的遷移（52），表數不變
- 驗收：`verify:iteration55:api` 六步全過（含取出範圍與整人刪除 55 張表逐表一致）

### 迭代 54A（1214）：改部署到 Linux 主機——範本、抓取腳本與開發機演練環境

實作規格書 4.54 的 54A；1213 醫師要求改部署到院內一台 Linux 主機（Q-44），下一個 tag 直接上新主機。54B（現場腳本、診斷包、從零演練）2027-01-01 做完（下一節）；**1228 第六次進院看過新主機**：六個閘門都過（Ubuntu 22.04.4、x86-64、Docker 26.1.4、Compose 2.27.1），現場腳本要守 DEP-49（同機的 IDH 系統與抓取腳本不可以停），見《[第六次進院紀錄](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/record-6-1228/index.md)》。

- 範本與註解：`deploy/hospital.env.example` 路徑例、`JWT_SECRET`（`openssl`）、`COMPOSE_FILE`（Linux 冒號、Windows 分號）兩種都寫；compose 與 `Dockerfile` 註解的 `<設定目錄>/.env` 一律寫斜線；`data-export.mjs` 補 `sha256sum -c`
- 唯一的設定變動：`docker-compose.dialysis-files.yml`、`lab-files.yml` 給 `api` 加 `group_add: ["${HD_HOSPITAL_FILES_GID:-1000}"]`（空白＝容器本來的群組），範本多一格；Linux 主機上 `api`（編號 1000）以部署帳號的群組唯讀讀抓取腳本寫的留底（640）
- 抓取腳本 `hd-hospital-fetch` v0.4.0：`systemd/` 單元檔範本（`Type=oneshot`、`TimeoutStartSec=600`、`UMask=0027`）、`install-systemd.sh`／`uninstall-systemd.sh`、`config.example.linux.json`；非 Windows 上 Windows 路徑當設定錯誤（結束碼 2）
- 開發機演練環境（A8）：WSL2 的 Ubuntu 26.04、Docker Engine 29.1.3、Compose 2.40.3；驗過目錄擁有者（DEP-37 第 6 項）、`COMPOSE_FILE` 與資料夾不存在、systemd 三輪與時段外與鎖檔、容器讀留底三種做法（選附加群組）
- 驗收：`verify:iteration32`、`32-3` 改成兩種寫法都比對（實作規格書 1.1 第五十三次）；`npm run gate` 通過；抓取腳本測試 83 項在 Linux 通過

### 迭代 54B（2027-01-01）：Linux 新主機的現場腳本與從零演練

實作規格書 4.54 的 54B。`deploy/linux/` 九支 bash 腳本：前置檢查、產生 `.env`、從零部署十步、換版與退回、看狀態與診斷檔、讀檔開關、核對同機程式、手打 compose 的入口，另有一支共用函式；都守 DEP-49。抓取腳本 `v0.4.1`（排程優先用系統的 Python）。

- 在與新主機同版本的環境（Ubuntu 22.04、Docker 26.1.4、Compose 2.27.1）從零走兩次，第二次照第七次進院冊逐塊照抄
- 演練抓到五個問題都修了，其中兩個會讓部署失敗：外殼 `v0.4.0` 的註解被當成院外網址、Compose 2.27.1 不讀 `--env-file` 裡的 `COMPOSE_FILE`
- 新增 `verify:iteration54`；沒有新路由、沒有遷移
- DEP-22 要實機的那幾項用平板 `TB-00` 走完，都過；抓到重新開機後 App 不會自己出來（Android 10 起擋背景程式開畫面），外殼 `v0.4.1` 加 `SYSTEM_ALERT_WINDOW` 修好，`shell.pin` 改釘 `v0.4.1`
- **沒做的**：GitHub 部署金鑰登記；正式 tag 還沒打

### 迭代 53.2（1214）：錄音與退出研究（稽核 G2 第三段）

實作規格書 4.53.2；1209 使用者定撤回錄音同意時選原音去留（清冊 Q-41），1213 看 IRB 送審稿 v3 後定不做時間型清除、做無損壓縮與總量、刪單則錄音、退出研究與整人刪除。結構：

- 錄音刪除：`VoiceRecordingRepository.erase`（一個交易；段落、句子、壓縮檔、還沒加入的建議刪掉，轉寫與語氣清空，`erased_at`／`erased_by_id`／`erase_reason`）、`VoiceErasureService`、`HelpRecordingsController`；撤回同意帶 `recordings`；錄到一半被刪的不再收段、不寫回
- 無損壓縮：`apps/api/src/common/flac.ts` 自寫 FLAC（固定預測 0～4 階、Rice、CRC、MD5；ffmpeg 解回逐位元組相同）、`VoiceArchiveService`（`voice-audio-archive` 60 秒、每輪 10 則、讓出事件迴圈）、`assembleAudio` 先讀壓縮檔；`DatabaseStatus.audioStorage`
- 退出研究：`patients` 六欄、`ResearchService`、`ResearchController`、權限 `research:withdraw`；`BindingService.releaseForResearchWithdrawal`；`SpeechConsentsService.withdrawWithChoice`；綁定、錄音同意、人工輸入與檔案匯入（`ClinicalDataImportService`）擋已退出的病人
- 排除名單：`ResearchExclusionService`（全域模組；HMAC-SHA256、金鑰在 `RESEARCH_KEY_DIR`）；`HospitalSyncService.withoutWithdrawn`、檢驗讀檔、新增病人先比對。compose 的 api 多掛 `${HD_EXPORT_KEY_DIR:-hd-export-keys}:/export-keys`，`check:container` 准 api 多掛這一個
- 整人刪除：`packages/shared/src/patient-erasure.ts` 清單（56 步）、`PatientErasureService`（一個交易、稽核去識別、刪對照表的列，啟動時比對清單與實作）、`PatientErasureTask`（`patient-erasure` 60 秒）、墓碑；守門 `scripts/check-patient-erasure.mjs` 掛 `check:all`
- 規模：5 條路由（267）、3 張表（117）、5 種稽核動作（196）、1 個權限碼（33）、1 支只加表與欄的遷移（51）、2 支排程；營運參數、角色、功能開關不變；`packages/shared` 只有加法
- 驗收：`verify:iteration53-2:api` 七步 66 項全過；舊腳本的改動見實作規格書 1.1 第五十二次。畫面四處沒有截圖，列在 4.53.2「之後補」

### 迭代 53.1（1213）：計分、遊戲指標與設定（稽核 G2 第二段）

實作規格書 4.53.1；稽核 G 批明細 G2 的 GAME-02、05、07、O2、O3 剩下，加迭代 51 的臨時密碼期限與清冊 Q-43 第 4 題，照 1209、1213 使用者的決定一次做完七列（53.2 照舊是規劃）。結構：

- 指標：`GAME_ANY_PERCENT.requiresAnyFlag` 加 `CONNECT_DOTS`，`metric-calc` 的 `anyGame` 合併四款（`SessionActivityIds.connectDots`、`GamesOn.connectDots`）；`seedMetricChanges` 啟動時記一筆定義變更（之前沒人玩過連點成畫的環境不記），已核准報表與每日快照不變
- 獎勵：`RewardsService.periodEvents` 從 `count_from` 起再扣掉「獎勵制度」關著的時段（`flagToggles` 取稽核軌跡，只扣關閉紀錄到下一次開啟之間，`pausedSpansOf`），結算、自我檢視、未指名比例、更正申請都走它；`reward_periods.exclude_paused_spans` 讓已結算的不重算；`RewardSelfView.pausedSpans`／`pausedNote`；建立觀察期回 `overlapsScoredPeriods`，護理端用 shared `scoredPeriodsOverlapping` 送出前提示；`applyDisputeRecalculation` 同一交易換計分並更新存下的件數（觀察期也是），件數統一走 `eventStats`，`replaceNurseScores` 拿掉；總覽 `countsFrozen`
- 麻將：`mahjong_table_summaries`，`MahjongService.submitEvents` 完成那一步同交易 `writeTableSummary`；`PatientDetailService.gameTrends` 改讀彙總表；`MahjongSummaryBackfillTask` 啟動時從 `game_events` 補算（每輪 200 桌、每桌一個交易），中位數與四捨五入跟 `mahjongTableRecords` 同一套，所以不在遷移 SQL 裡算
- 帳號：shared `TEMPORARY_PASSWORD_VALID_DAYS`（7）、`temporaryPasswordExpiresAt`、`temporaryPasswordExpired`；`AuthService` 登入時密碼對了才判（401 `TEMPORARY_PASSWORD_EXPIRED`、不算連錯），`NurseAuthGuard` 對已登入的那一段也擋；`NurseProfile.temporaryPasswordExpiresAt`
- 數值範圍：`clinical_value_ranges`、`ClinicalValueRangeRepository`、`ClinicalValueRangesService`（營運模組，啟動時與每次改完把設定放進 shared 的 `setClinicalValueRangeOverrides`，後端是唯一寫入者）；`hospitalValueImplausible` 讀生效的那一組，人工輸入、檔案匯入、院方檢驗讀檔改用 `outOfManualRange`；`GET`、`PUT /clinical-value-ranges`（讀取所有護理端帳號，改要 `operational-setting:manage`、理由必填），稽核 `CLINICAL_VALUE_RANGE_UPDATED`；護理端 `SystemValueRangesPanel`
- 規模：2 條路由（262）、2 張表（114）、1 種稽核動作（191）、2 支只加表與欄的遷移（50）、1 支啟動時跑一次的背景工作；營運參數、權限碼、角色、功能開關不變；`packages/shared` 只有加法
- 驗收：`verify:iteration53-1:api` 七步 55 項全過；改了八支舊腳本（實作規格書 1.1 第五十一次）。畫面三處沒有截圖，列在 4.53.1「之後補」

### 迭代 53（1213）：求助與院方同步（稽核 G2 第一段）

實作規格書 4.53；稽核 G 批明細 G2 的 CARE-04、05、07、10、14 與 HOSP-07、10、11，照 1209、1213 使用者逐題的決定，一次做完九列（53.1 同日另做，見上一節；53.2 照舊是規劃）。結構：

- 求助：`HelpRequestRepository.closeOutForBinding` 取代綁定失效時的一律取消（沒人接手的留著、記 `binding_released_at`）；`raiseOrMerge` 同類別一律併、急迫度只升不降、附註接在後面；`RealtimeStateService` 記護理端串流條數（控制器 `defer`＋`finalize`，總覽螢幕顯示用帳號也算），三個平板端回應帶 `nurseOnline`；新排程 `HelpReminderTask`（`help-unacknowledged-reminder`，15 秒，以資料庫時間條件式寫 `reminded_at`，重送帶 `reminder: true`，每則一次）
- 草稿：`HelpResponseDraftService.afterOutcomeAmended` 補建、作廢（`nursing_records.voided_at`，不另開狀態）、恢復；簽核擋作廢的、成效不算
- 規則：`validateRuleParameters` 加低門檻不高於高門檻，`RuleVersionEntry.parameterProblems`
- 院方同步：結束體重出現且有平板時兩道檢查（兩個新營運參數，體重差是整數公斤），療程記待確認與被否決的值，`PatientLiveState.dischargeHold` 與新路由 `POST /treatment-sessions/:id/discharge-hold/overrule`；`placeTablet` 被擋後 `resolveBlockedPlacements`（兩台互換走 `DeviceRepository.swapBeds`，其餘 `AutoBindIssue.TABLET_BED_MISMATCH`），總覽多 `hospitalBedNo`；適足性依匯入來源判同一次療程
- 病人端：`help-safety.ts` 的 `helpCallBellNotice` 判三種提示；被後端併進同一則時不補改急迫度
- 規模：1 條路由（260）、6 種稽核動作（190）、3 個整數營運參數（共 55）、1 支只加欄與索引的遷移（48），表數不變；`packages/shared` 只有加法
- 驗收：`verify:iteration53:api` H 68 項、S 40 項，`verify:iteration53` 病人端 53 項、護理端 83 項；整套回歸改了十二支舊腳本（實作規格書 1.1 第五十次）。待決定：升級給特定的人（Q-19 第 5 題）、提醒要不要不只一次

### 迭代 50（1205）：測試、工具與結構（稽核 G8）

實作規格書 4.50；稽核 G 批明細 G8（TEST-02、03、07、08、09～15、O3、O4、O5、ARCH-09，與 TEST-04、ARCH-03、05、08、10 剩下），在獨立 clone 做，三個子代理分包。回歸：`.github/workflows/gate.yml`（push master、PR、手動；Linux 容器 Node 24、台北時區；只跑 gate 靜態那一半）；`npm run test:unit`（`packages/shared/test/` 6 支 80 項，進 gate）；harness 加 `note`、`skip`、`auditFor()`，`scripts/lib/harness.mjs` 的 `mustMatch`／`mustSlice` 取代約 140 處截取；新驗收 `verify-iteration50-hardening`、`-races`（259 條路由五種身分、求助與綁定競態、院方壞本文），找到並修好 K1～K5（登入暫停的並行計數、改密碼 401 被當登入失效、同時改密碼、資料級別守衛不寫拒絕稽核、綁定到期掃描誤結束療程）。結構：本文解析器包一層回中文並帶識別碼、識別碼中介層最先掛；護理端 `server-time-zone.ts` 的輸入框與顯示函式；病人端 `game-flush.ts`；`tsconfig.scripts.json` 與 `typecheck:scripts`（剩 23 個錯，還沒接進 gate）。文件工具：`scripts/lib/sensitive-scan.mjs` 共用掃描、截圖登記、`docs:sync`／`docs:freeze` 推前把關、閱讀統計收集端限量（要重新部署），細節只寫在私人紀錄 `deploy/records/1201-project-audit/TEST.md`。沒有新路由、表、遷移與稽核動作。沒做：ARCH-07 剩下的 266 個後端專用值。

### 迭代 49（1205）：AI 內容、指標與院方資料、資料層（稽核 G5、G6）

實作規格書 4.49；稽核 G 批明細 G5（AI-10、06、15、07、12、16、13、05、11；GAME-02、06、12、13、10、11、08、09、14；DATA-12 剩下）與 G6（HOSP-13～16、DATA-O4、DATA-O6、HOSP-O1、O2、O4、O5、HOSP-18 剩下、DATA-09 剩下）。三個子代理同時在主工作目錄做：I AI 內容、M 遊戲與指標、H 院方資料與資料層。不成立：AI-16 快照那一半、4.45 記下的內容文字快取問題（迭代 46 已修）。安全細節（閘道驗證、數值比對、撤回同意、對外報表比對、Hb 輸出順序）只寫在私人紀錄 `AI.md`、`GAME.md`、`HOSP.md`。

- AI 閘道（I）：`config.yaml` 加 `caller_token`（院內必填，值＝後端 `LLM_API_KEY`）、`max_request_bytes`、`max_tokens_limit`；`selftest.py` 加 [7b]；`HttpLlmProvider` 收到 401 寫明兩邊不符
- AI 內容（I）：新檔 `modules/ai/output-fidelity.ts`（`extractFacts`、`unsupportedFacts`），護理紀錄初稿丟掉對不上的段、SOP 回答對不上只列原文，丟段數寫 `ai_invocations.fact_check_dropped`；`BedsideService.consentLost` 與 `stopWithoutConsent()`、停止原因 `CONSENT_WITHDRAWN`；`bedside.repository.ts` 的 `placeChunksBySecond`（序號＝秒、缺號補靜音）與 `resumeSeq`；衛教 `WITHDRAWN`（`POST /education/contents/:id/withdraw`、兩欄）；跑馬燈 `approve`、`replaceTargets`、`importBundle` 放進交易；內容發布撞號 `publishOrConflict` 回 409；`quiz.ts` 第二順位上限
- 遊戲與指標（M）：`metric-calc.ts` 的 `flagOnIntervals`、`sessionWindow`（遊戲使用率分母看那款開著的時段）、`isDateOnly` 嚴格；圖 4 改用 `helpRequestsResolvedIn`；`connect-dots.service.ts` 的 `connectDotsBatchClock`（平板帶 `sentAt`，偏差超過 5 秒整批減掉）與不可信批次降級；相簿 `answeredCorrectly` 依顯示的版本；花園 `gardenOrdinal`、送花重送回同一朵；對外報表比對擴大到重疊與包含、核准時再比、核示條件式、`csvCell`；結算、回覆、小撇步待核准放進交易
- 院方資料與資料層（H）：新檔 `hospital-sync/run-timeout.ts`（每一輪整體上限、檢查點）、`common/medical-record-no.ts`（正規化，多位不猜、相近的記稽核）、`repositories/nurse-brief.ts`（`NURSE_BRIEF`，換掉 17 支 repository）；檢驗月份檔串流、對不到的病人下一輪補讀；同步現況快取 10 秒；匯入時間解析錨定與 12 小時制、CSV 嚴格 UTF-8；班表取消後重建、匯入床位衝突與勞動條件範圍；Hb 相容模式輸出依代號排序；資料庫狀態回 `hoursSinceSuccessfulBackup`、`backupOverdue`；schema 七處外鍵改 `RESTRICT`，遷移 `iteration49_clinical_restrict` 重建 5 張表（`check-migration-safety.mjs` 登記成已知例外）
- **指標數字會變**：GAME-02 只在期間內某款遊戲關過的那幾期（驗收資料麻將本期 25.0% → 50.8%、上一期 0.0% → 沒有資料），GAME-12 只在頭尾兩週；已核准的對外報表與每日快照不變
- 新增 `verify:iteration49-I`（87 項）、`-M`（74 項）、`-H`（74 項），合成 `verify:iteration49:api`；`verify-iteration18.ts` 收尾照順序先刪原音與症狀回報、`verify-iteration45-S.ts` 加 `forgetStatusCache`；舊驗收 `verify-iteration5.ts`、`25.ts` 配合迭代 47 改成以伺服器收到的時間為起點，`verify-iteration18／18-1／19／31.mjs` 的靜態比對配合迭代 47 改寫
- 只做一部分：DATA-O4（求助、護理紀錄等迭代 47 的檔與 AI 工作還沒換）、DATA-09 護理端面板仍用瀏覽器時鐘；待決定：見實作規格書 4.49
- 院內換版：三支遷移中外鍵那支重建 5 張表（換版前多備份一次並驗證還原）、AI 閘道 `caller_token` 與 `LLM_API_KEY` 同一組；部署手冊《本系統換版與退回之一》1.6

### 迭代 48（1205）：伺服器、容器與設定（稽核 G7）

實作規格書 4.48；稽核 G 批明細 G7 的 17 則（DEPLOY-04 剩下、DEPLOY-O1 評估後不做；DEPLOY-15 只做後端；SEC-17 完整 CSP 先 Report-Only）。在獨立 clone 做，起點 `71a00e6`、主 commit `94bccd9`，收尾修正 `962ad75`、`6860469`、`8a1f4ba`。牽涉安全細節的做法只寫在私人紀錄 `deploy/records/1201-project-audit/SEC.md`、`DEPLOY.md`，這裡只寫結構。

- 設定：compose 的 api environment 補 14 個漏列的變數（`VAR: ${VAR:-}`，空白＝程式預設，預設值只留程式一處）；部署範本補語音閘道、記憶體上限、登入與閒置、資料層、AI 上限、`HD_GIT_COMMIT`；`.env.example` 補齊；`configuration.ts` 的 `assertJwtSecretStrength`（正式環境少於 32 位元組拒絕啟動）
- 後端：新檔 `app-setup.ts` 的 `configureApp`（`main.ts` 與驗收共用：本文上限只對臨床數值檔案匯入 3mb、班表匯入 512kb 放寬，helmet 逐項）；新檔 `modules/audit/denied-access-audit.service.ts`（守衛拒絕寫稽核、節流）；逐字稿控制器掛功能開關；`database-status.service.ts` 量兩處取小；`readAppVersion()`／`appVersion()` 優先 `HD_IMAGE_TAG`，啟動日誌與 `db-update` 印 commit；`apps/api/package.json` 加 `express`（路由專用解析器）
- 靜態伺服器：轉送在請求端中止時收掉上游、上游閒置逾時；雙協定入口第一位元組逾時；網頁送防嵌入等標頭、完整 CSP 以 Report-Only 送（`STATIC_CSP_CONNECT_SRC`）
- 容器：`x-hardening`（唯讀、`tmpfs /tmp`、拿掉權限、日誌輪替）、記憶體上限三格、api healthcheck 與兩個 web `depends_on: service_healthy`、閘道獨立網路 `hd-tablet-care-gateways`；Dockerfile 改 `node:24-bookworm-slim@sha256:…`、OCI 版本標籤、`ENV TS_NODE_TRANSPILE_ONLY=true`（1g 上限下還原腳本不再因型別檢查吃光堆積）；兩個閘道 `--require-hashes`、shell-builder 釘摘要；根 `package.json` engines `>=24.0.0`（`@types/node` 仍 22）
- 守門：`check:container` 新增設定三方對齊（程式讀的變數都在 compose、compose 代換的都在範本）、`.dockerignore` 子目錄樣式、FROM 帶摘要、Python 帶雜湊、依合併規則檢查四種疊加組合（不用 `docker compose config`，沒有 Docker 也能跑）
- shared：`AuditAction` 加 `ACCESS_DENIED`、`DEVICE_AUTH_FAILED`
- 新增 `verify:iteration48`（靜態 49 項）與 `verify:iteration48:api`（行程內起後端 53 項）；`verify-iteration13.mjs` 的 Python 鎖版本判斷先接回續行、拿掉 `--hash=`（含 CRLF）、`check-container.mjs` 必排清單不寫安裝包字樣（`verify:iteration11`）
- 院內換版：重建全部映像、`JWT_SECRET` 至少 32 位元組、選填 `HD_GIT_COMMIT`；部署手冊《本系統換版與退回之一》1.5

### 迭代 47（1205）：平板與求助、護理端（稽核 G3、G4）

實作規格書 4.47；稽核 G 批明細 G3 的 20 則與 G4 的 20 則（NADMIN-01 剩下＝CARE-09）。主 commit `e1e3a32`、驗收登記 `d698828`。四個子代理同時在主工作目錄做：S 後端求助與規則、P 病人端、A 護理端管理頁、N 護理端核心。沒有 schema 變更。

- 病人端（P）：新檔 `session-steps.ts`（綁定甲直接換乙時先清再套）、`version-watch.ts`（30 秒查新版，閒置才 `location.reload()`）、`server-clock.ts`（偏移量，來回 >3 秒不採用、\<1 秒不換）、`bedside-uploads.ts`（同時 1 段、退避、最多 120 段）、`lazy-view.tsx`（四款遊戲分包）；`vite.config.ts` 建置識別碼雜湊 public；`device.ts` 療程快照；`offline-queue.ts` IndexedDB 第 3 版（遊戲佇列索引、每位每款 2,000 步）；花園與麻將序號同步取得；主包 595.21 → 357.75 kB
- 後端求助與規則（S）：shared `validateRuleParameters` 兩條、`OPERATIONAL_SETTING_CONSTRAINTS`；`resolveRaisedAt` 早於收到 2 分鐘以上改用收到時間；類別改組 `confirmGroupChange`（409）與稽核前後值；DTO 與 `Object.hasOwn`、處理者宣告先查存在；串流 `takeUntil` 作廢訊號與每 3 次心跳重查、`limitStreamBacklog`（500）；營運參數全表快取；求助清單趨勢與題庫去重；規則定時比對先查比過沒有、逐位病人 try/catch
- 護理端管理頁（A）：新檔 `submit-guard.tsx`（`useSubmitGuard`、`useFormAction`、`mergeWithLatest`）、`submit-guard-core.ts`、`trend-chart-core.ts`；後端 `VisibleText()`、結案選項小字沿用、跑馬燈上下架可清空；SystemPage、SystemContentPanel、PerformancePage 拆檔
- 護理端核心（N）：新檔 `simple/action-queue.ts`、`feature-flags-state.ts`、`nursing-draft-store.ts`；`ConfirmButton` 加 `backLabel`；`GET /shifts/colleagues`；預填同一份自報 409（行程內排隊）；`wall-alarm.ts` 監看音效狀態
- 新增 `verify:iteration47-S`（106 項）、`-P`（8 步）、`-A`（後端 27 項＋前端）、`-N`（62 項）；十支舊腳本跟著拆檔或新寫法改讀的檔（`verify-iteration17`、`21`、`22`、`26`、`33`、`35`、`36`、`40-patient`、`46-F` 與 `check-ui-leaks`），斷言不變
- 院內換版：沒有遷移；平板第一次換到這版要重新載入一次，本機資料庫自動升第 3 版

### 迭代 46（1205）：效能與可維護性（稽核批次 F）

實作規格書 4.46（範圍十九列、前後對照、不在這一批、待決定、遷移與換版注意、代價與注意）；批次 F 主要編號 6 則加各主文件屬效能與可維護性的中、低與最佳化項共 34 則（ARCH-07、GAME-O1、GAME-O3 只做一部分）。1205 使用者「排迭代並修正全專案稽核修正F，請善用多對話與子代理」，三個子代理（推送與輪詢、資料層連線、成效與內容查詢）加一個新對話（前端建置與離線同步）分檔並行，第二階段一個子代理收時區與 shared 匯出，主對話整合驗收登記與文件。

- 推送與輪詢：`DeviceStreamEvent` 加 `HELP_UPDATED`、`SYMPTOM_ACCEPTED`（只帶種類與伺服器時間），`HELLO` 帶 `heartbeatSeconds`；shared `devicePollDelayMs`、`deviceStreamRefetch`、`deviceStreamWatchdogMs` 三支純函式；平板輪詢裡遊戲補送背景跑；`DeviceRepository.touchLastSeen`／`recordForegroundReport` 記憶體比對 30 秒內不寫；護理端 `RealtimeLinkContext`（心跳不觸發重繪）、`MemoTabletCell`、總覽螢幕 `WallClock`、簡易版 `simple/refresh-plan.ts`
- 資料層：`ReadOnlyPrismaService` 改成 N 個單一連線的 PrismaClient 加代理（挑執行中查詢最少的那條），`PrismaService` 全域 `transactionOptions`；`nurse-session.repository.findByTokenIdWithNurse` 一次查完登入驗證；`NursingRecordRepository.sign` 同交易刪未加入建議、啟動收拾一次；11 個索引；distinct 改 groupBy
- 成效與內容：`performance.repository` 純讀改唯讀、`sessionActivity` 改 groupBy；`reward_periods.event_count`、`unnamed_count`；`ContentLabelService` 版本快取與世代號、補種完作廢；`GET /carousel/items/history`、`GET /clinical-values` 加 `codes`、`since`
- 前端：shared `sideEffects: false` 與 99 處純函式標記；護理端 `lazy-page.tsx` 分割 15 頁、`noto-sans-tc.css` 兩檔字型（`scripts/split-nurse-font.py`）、`sw-template.js` 與 `offline-shell.ts`；病人端 `game-sync.ts`（`createGameSync`，錯誤分類只用 `classifyDeviceError`，網路錯誤時放棄排著的補送）
- 可維護性：shared `local-day.ts`，後端 `appTimeZone()` 取設定，登入、`/auth/me`、`HELLO` 回 `timeZone`；刪 37 個死匯出；`@hd/shared/server`（`package.json` 的 `exports` 加 `./server` 並加 `typesVersions`）搬 85 個後端專用值，主入口不轉出
- 新增 `verify:iteration46`（前端建置與同步，靜態）與 `verify:iteration46:api`（推送與輪詢、資料層連線、成效與內容查詢、時區與 shared 入口四支行程內起後端）；二十多支舊腳本跟著改（第四十四次）

### 迭代 45（1204）：資料正確性（稽核批次 E）

實作規格書 4.45（範圍十九列、不在這一批、待決定、遷移與換版注意、代價與注意）；稽核之一第 3 批、之四第 2、4、5 批、之五第 2、6 批共 29 則。1204 使用者「排迭代並修正全專案稽核修正 E，請善用多對話與子代理」，三個子代理（求助與資料層、院方同步、AI 佇列與計分）加一個新對話（取出指令）在同一個工作目錄分檔案並行，主對話整合遷移檢查、取出登記與文件。取出指令的細節在私人紀錄 deploy/records/1201-project-audit/HOSP.md。手動測試在《[迭代 45 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-45/index.md)》。

- 求助與資料層：`help-request.repository` 的 `transitionFrom`、`registerArrivalIfOpen`（只改指定狀態，改不到回 409 `HELP_REQUEST_STATE_CHANGED` 帶目前狀態）、`raiseOrMerge`（交易內合併未接手的同類求助，`repeat_count`、`last_repeated_at`，稽核 `HELP_REQUEST_REPEATED`，推播帶 `escalated`）；`speech.repository`、`clinical-value.repository` 交易內查寫並分批，遷移 `20261205100000_iteration45_data_guard` 先清重複再建兩個部分唯一索引；`device-binding.repository` 的 `release`、`nurse-shift.repository` 的 `replaceBedsIfFree`、`decideChangeRequestIfPending`；護理端求助頁 409 先重新整理
- 院方同步：`hospital_api_fetch_runs.nothing_applied`、`vital_corrected_count`，`latestApplied` 只看有寫入的輪次、簡易版過期提示加「（格式不符）」；`hospital-clinical-value.repository.ts`（新，沿用當天院方現行值的資料時間）；`dialysis-vital-record.repository` 的 `restampDialysisStart`、`applyCorrections` 與新表 `dialysis_vital_revisions`，遷移 `20261205100100_iteration45_hospital_sync` 先刪院方更正留下的副本再建（療程、紀錄時間）唯一索引；讀檔模式的雜湊含有效綁定的療程，寫入出錯的那一輪不存雜湊（`latestFileApplied`）
- AI 與計分：`ai-job-queue.service.ts` 單件出錯不停、巡檢 `AI_JOB_SWEEP_INTERVAL`；`modules/ai/ai-call-budget.ts`（`AsyncLocalStorage` 把每件工作的總時限 `AI_JOB_TIME_LIMIT` 與送模型次數 `AI_JOB_MAX_MODEL_CALLS` 帶到閘道，各功能的工作程式不必轉手），`ai_jobs.priority`；SOP 查詢先回原文段落、背景補答案，`GET /sop/queries/:id` 輪詢、`SOP_ANSWER_TIMEOUT`；`decideDispute` 互動式交易、計分期重疊 409、`carousel_items.rejected_at`、`reward_periods.count_from`、跑馬燈撤回同交易清播放範圍；遷移 `20261205100200_iteration45_ai_game` 只做加法並補新欄位的值
- 取出指令：`data-export.mjs` 假名化級的識別欄位處理、`--hb-compatible` 不能與 `--keep-free-text` 合用、原音不出內容、快照放暫存空間（`HD_EXPORT_WORK_DIR`）、未完成標記與中斷收尾、下次啟動清殘留、對照目錄 `HD_EXPORT_KEY_DIR`（沒設時用 Docker 資料卷）、CSV 文字值防公式；`packages/shared/src/data-export.ts` 欄位分類改 11 格；`check-export.mjs` 加名稱規則；`hospital-api-probe.ts` 的單位後綴過濾
- 新增 `verify:iteration45:api`（求助與資料層、院方同步、AI 佇列與計分三支行程內起後端，取出一支直接跑取出指令）；`verify:iteration4:api`、`13`、`17-3`、`34`、`35`、`28`、`38`、`32` 跟著改（第四十三次）

### 迭代 44（1204）：帳號與傳輸（稽核批次 D）

實作規格書 4.44（範圍十二列、不在這一批、代價與注意、驗收現況）；稽核之二第 3、5、6 批與之三的 NCORE-03、NCORE-11、NADMIN-05。1204 使用者「排迭代並修正全專案稽核修正 D」，四個子代理分檔案同時做，撞額度後新對話接手、主對話整合。安全細節在私人紀錄 deploy/records/1201-project-audit/。手動測試在《[迭代 44 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-44/index.md)》。

- 帳號後端：`modules/auth/login-throttle.service.ts`（工作 ID 連錯暫停，記憶體）、`auth-rate-limit.guard.ts`（每來源上限，只套 login、register）、`nurse-session-cleanup.task.ts`（每天 3 點）、`common/system-accounts.ts`；`nurse-auth.guard.ts` 檢查閒置（`nurse_sessions.last_activity_at`，遷移 `20261204120000_iteration44_nurse_session_activity`，最多每 60 秒寫一次）與首次改密碼（403 `PASSWORD_CHANGE_REQUIRED`）；設定 `LOGIN_MAX_FAILURES`、`LOGIN_LOCKOUT_DURATION`、`AUTH_SOURCE_LIMIT_PER_MINUTE`、`NURSE_SESSION_IDLE_TIMEOUT`、`NURSE_IDLE_LOGOUT_MINUTES`、`PASSWORD_CHANGE_ENFORCED`；shared 加 `LoginResponse.idleLogoutMinutes`、`CurrentNurseProfile`、`NurseAuthErrorCode`
- 護理端：`api.ts` 的 `sessionBinding`／`sessionToken()`／`onAuthSignal`、`auth-context.tsx` 監聽 storage、`idle-logout.tsx`（`SessionGuard`，/wall 不計時）、`realtime.ts` 改用本分頁權杖、登入頁 429
- 平板：`DeviceRepository.rotateApiKey`（交易內換雜湊與綁定的 Session Token 識別碼）、`devices.controller` 的 `rotate-key`、`device-auth.guard.ts` 的 `assertDeviceUsable`；`symptoms.service`、`help-requests.service` 跨綁定重送 409；`DevicesPage.tsx` 重發金鑰與自動隱藏的佈建 QR；shared 加 `DeviceKeyRotationResponse`、`DEVICE_KEY_ROTATED`
- AI 與出站：`configuration.ts` 的 `assertLlmEndpointAllowed`；AI 閘道 `config.py`（`AI_GATEWAY_REQUIRE_INTERNAL`、`allowed_external_hosts`）、`llm_factory.py` 與 `app.py` 的 httpx 不讀代理環境變數、`selftest.py` [5b]；`scripts/check-zero-egress.mjs` 改寫成可匯出的函式（lockfile、疊加檔、Dockerfile 逐條、IP 換算、`--require-build`、`--config-dir`、`--allow-host`）
- 新增 `verify:iteration44`（護理端靜態、出站檢查）、`verify:iteration44:api`（帳號、平板、AI 設定三支，都自己起後端或只解析設定）；`verify:iteration15:api`、`14-1`、`17-6` 跟著改（第四十二次）

### 迭代 43（1204）：之後每一批都有回歸可靠（稽核批次 C）

實作規格書 4.43（重現、範圍十六列、沒做的、驗收現況）；稽核之六第 1、2、4、5 批。1204 使用者「排迭代並修正全專案稽核修正 C」，四個子代理分檔案同時做、主對話整合。手動測試在《[迭代 43 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-43/index.md)》（`ba1`～`ba8`）。

- 一鍵入口：根 `typecheck`（建 shared → `tsc --noEmit` 後端含 `scripts`、兩個前端）、`gate`（`typecheck`＋`verify:all --static`）、`verify:all`（`scripts/verify-all.mjs`＋清單 `scripts/verify-manifest.mjs`，與 `package.json` 對帳；`--static`／`--api`／`--docker`、`--only`、`--from`）；`scripts/lib/temp-api.mjs` 起臨時資料庫與後端（3310 埠、固定管理者帳密，需要時加模擬院方 8190 埠）；`scripts/lib/nested-regression.mjs` 讓巢狀回歸在 `VERIFY_NO_REGRESSION=1` 時略過；`scripts/lib/shared-dist.mjs` 的 `loadShared()` 擋過期的 shared（37 支改用）
- 驗收共用：`apps/api/scripts/lib/harness.ts`、`fixtures.ts`、`scripts/lib/harness.mjs`；30 支 API 驗收加 `assertSafeTarget`／`assertNotProduction`；`harness.temporarily()` 的復原紀錄在 `apps/api/scripts/.verify-journal/`（不進版控）；`demo-patient.ts` 正式環境拒跑、刪資料夾前核對路徑
- 契約：DTO 123 個 `implements`、9 個註解指定聯集契約、3 個註明沒有契約；shared 新增 42 個請求與查詢型別；`scripts/check-dto-contract.mjs` 掛進 `check:all`；`UpsertHelpResolutionOptionDto` 補 `hint`（NADMIN-01）
- 錯誤與日誌：`common/filters/all-exceptions.filter.ts`（`APP_FILTER`）、`common/middleware/request-context.middleware.ts`（`AppModule` 掛中介層）；CORS 開放讀 `X-Request-Id`；`/health` 在唯讀連線跑 `SELECT 1`（`DatabaseMaintenanceRepository.ping()`）
- 新增 `verify:iteration43`、`verify:iteration43:api`；`verify:iteration20` 的 DTO 比對容許 `implements`，防呆與共用載入套到多支舊腳本（第四十一次）

### 迭代 42.1（1204）：脫水量的界線改 15000 mL

實作規格書 4.42.1（實作結果、驗收現況）、0.18、0.19；清冊 Q-43 第 1～3 題。1202 開會醫師定脫水量大於 15000 mL 才算明顯填錯，1204 使用者定人工輸入一起改（8000 是開發端自訂）。手動測試在《[迭代 42 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-42/index.md)》（`az11`、`az12`）。

- `@hd/shared`：`HOSPITAL_VALUE_PLAUSIBLE_RANGES` 與 `CLINICAL_VALUE_DEFINITIONS` 的 `UF_TARGET`、`UF_VOLUME` 上限 8000 → 15000；兩組照舊分開、值相同。判斷在讀取時做，換版即生效、不必遷移
- 模擬院方 API 的 `HOSPITAL_API_SIM_HIGH_UF=<病人名>`（目標脫水量 12 公升，看兩端不標示）
- `verify:iteration42` 界線案改 15000／15001；`verify:iteration42:api` 加第五位（12 公升不標示、不記稽核）與人工輸入 12000 mL；`verify:iteration32-2` 靜態與 api 改 0～15000 mL

### 迭代 42（1202）：院方數值明顯填錯時兩端標示、不拿來計算

實作規格書 4.42（漏洞五列、分級、範圍九列、實作結果、驗收現況）；SRS 0.14、實作規格書 0.17。1202 使用者問迭代 32.2「填錯照樣給病人看」合不合理，照開發端建議排成小迭代、同日開口做完。手動測試在《[迭代 42 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-42/index.md)》（`az1`～`az10`）。

- `@hd/shared`：`HOSPITAL_VALUE_PLAUSIBLE_RANGES`（與 `CLINICAL_VALUE_DEFINITIONS` 的人工輸入範圍分開，暫定值相同，醫師答 Q-43 只改這一組）、`hospitalValueImplausible()`（全系統唯一的判斷）、`HOSPITAL_VALUE_TO_CONFIRM_LABEL`；`PanelNumber.toConfirm`、`PANEL_NUMBER_TO_CONFIRM_NOTE`；`PatientLiveState.hospitalValuesToConfirm`；速覽 `idealWeightToConfirm`、`ufTargetToConfirm`；稽核動作 `HOSPITAL_VALUE_IMPLAUSIBLE`
- 後端在讀取時判斷、不存旗標（不必遷移，32.2 之後寫進去的值一併適用）：`patient-home.service.ts`（面板提示、理想體重明顯填錯時「相差」不出現）、`rules/evaluators.ts` 的 `evaluateIdwg()`（資料不足）、`adequacy.service.ts`、`hospital-sync.service.ts`（結束體重明顯填錯不算下機；稽核同一次療程、同一欄位、同一個值一筆，不寫值）、`realtime-state.service.ts`（每列帶旗標；理想體重往回看 60 天，其餘只認排班那一天）、`help-bedside.service.ts`；`clinical-value.repository.ts` 加 `latestCurrentByPatients`
- 前端：病人端 `TodayPanel.tsx` 一行 `.panel-number-note`；護理端簡易版 `TabletCell.tsx` 的 `bed-note`、專業版 `OverviewPage.tsx` 的 `pill-warn`、`WallDisplayPage.tsx` 狀態列、`bedside-brief.tsx` 的「（待確認）」；`status-visuals.ts` 的 `HOSPITAL_VALUE_CONFIRM_VISUAL`；圖示 `file-question-mark`（`sync-icons.mjs` 登記）
- 模擬院方 API 的 `HOSPITAL_API_SIM_IMPLAUSIBLE=<病人名>`（理想體重 250 kg、目標脫水量 74.6 公升）
- 新增 `verify:iteration42`（七步，不需要後端）、`verify:iteration42:api`（八步，接假院方 API、要 Prisma）；`verify:iteration40:api` 的假資料庫補一個相依（實作規格書之一第四十次）

### 迭代 39（1201）：跑馬燈不等 AI、護理紀錄初稿提早算

實作規格書 4.39（為什麼會等那麼久、範圍、做法、代價、驗收現況）；SRS 0.13（FR-N04、N05、N15、N17）。1201 使用者問「AI 按下去最久等約五分鐘才看到失敗」，查出院內一次模型呼叫最多等 300 秒、跑馬燈兩層重寫最多 9 次、背景佇列一次只做一件；定案公告與院內衛教拿掉 AI、護理紀錄初稿提早算。手動測試在《[迭代 39 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-39/index.md)》（`aw1`～`aw12`）。

- 跑馬燈：`MARQUEE_DRAFT_KINDS` 只剩「你知道嗎」、新增 `MANUAL_CAROUSEL_KINDS`；`POST /carousel/drafts` 對公告與院內衛教回 400，升級前排進去的輪到時 `AiJobFailure`；`POST /carousel/items` 多收 `itemKind`、`topicCode`（院內衛教必選 C.6 主題）；退回不再自動補一份、產生失敗的也退得掉；公告的提示 `announcementPrompt` 拿掉
- 護理端：專業版一張「寫一則」表單；簡易版「＋」一律出現、`NewDraftForm` 改手寫（主題、標題、內容），`actions.writeItem` 用專業版同一支 `createCarouselItem`；「你知道嗎」另要 AI 開著
- 護理紀錄：`NursingRecordsService.autoDraft` 給事件記錄、依自報預填、依求助建立共用；結案自動建立的經 `HelpResponseDraftService.onAutoCreated`／`notifyAutoCreated` 在交易結束後排（`help-requests` 不能依賴 `nursing-records`）；AI 總開關關著、已在排、已簽核的不排；稽核寫「建立時自動排入背景佇列」
- `marquee:bundle` 改成在開發機直接經 `AiGatewayService`（記憶體裡的替身紀錄）生成，不再走後端草稿端點
- 新增 `verify:iteration39`（六步，不需要後端）、`verify:iteration39:api`（22 項，要後端）；迭代 4、13、14、14.2、17、17.6、20 的驗收照新行為改預期

### 迭代 38（1201）：取出時病歷號換成實驗室 Hb 相容代號

實作規格書 4.38（為什麼對不上、範圍、做法、代價、驗收現況）；SRS FR-S19；資料庫使用規範 20.2、20.3；部署手冊《[取出資料之一](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-data-export-hb/index.md)》U-10。1201 使用者指出取出的假名化資料對不上實驗室既有的 Hb 假名化資料，照 1128 評估的建議加開關。手動測試在《[迭代 38 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-38/index.md)》（`av1`～`av10`）。

- 新模組 `apps/api/scripts/lib/hb-deid.mjs`：`hbCode`、`parseHbKey`、`hbKeyFingerprint`，純 Node.js；運算與實驗室原始程式逐位相同（細節在私人紀錄）
- `data-export.mjs`：`--hb-compatible`（只給假名化級、範圍要有病人表）；金鑰在互動式終端機畫面不顯示地打兩次（貼上多行不吃字、Ctrl-C 中止），環境變數 `HB_DEID_KEY`、`HB_DEID_SALT` 只給驗收腳本；取之前把病人表全部算一次，不合 1～8 位純數字或兩個病歷號撞同一個代號就不取，名單只寫在主機；`patients.medical_record_no` 的處理方式「Hb 相容代號」、不記對照表；輸出資料夾 `-hb`、manifest 的 `hbCompatible`、讀我一段
- 取出紀錄：`export-log.jsonl` 多 `hbCompatible`、`hbKeyFingerprint`；遷移 `iteration38_export_hb_compatible`（`export_runs` 加兩欄，只加欄）；稽核與護理端「資料取出紀錄」寫明
- 新增 `verify:iteration38`（四步，讀原始碼與設定）、`verify:iteration38:api`（七步，與原始程式逐筆比對、`VERIFY_KEEP=1` 留工作目錄給手動測試）；`v0.5.0` 映像檔的容器裡用虛擬終端機實際打過一次金鑰
- 規模：路由 248、表 111、遷移 38

### 迭代 37（1201）：思考型模型——思考開到最高、截斷照實回報

實作規格書 4.37（為什麼空白、範圍、做法、代價、驗收現況）；3.4 第 12 條；部署規範 5.3、5.4。1201 實驗室重寫跑馬燈草稿時 gpt-oss 等思考型模型回空白，使用者定排迭代、讓模型盡量完整思考。手動測試在《[迭代 37 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-37/index.md)》（`au1`～`au13`）。

- 閘道新模組 `services/ai-gateway/gateway/reasoning.py`：`plan_reasoning` 決定思考程度（`auto`＝`high`，後端帶 `reasoning_effort` 就照後端）與上限（回答長度＋`reasoning_budget_tokens`，預設 16384），Ollama 模型資訊（`/api/show`，唯讀、快取 300 秒）標明不思考的不加；`split_answer` 拿掉 `<think>`，沒有結尾當截斷
- `config.py`：`reasoning` 收 `auto`／`high`／`medium`／`low`／`off`（舊的 `true`、`false` 照讀）；Ollama 的 `num_ctx` 至少比思考額度多 4096，不夠是設定有誤，沒填＝額度＋16384
- `app.py`：回傳的 `finish_reason` 照上游（不再寫死 `stop`）；模型不收思考程度字串（HTTP 400）就改送 `true` 重送一次並記住；紀錄檔多記思考與回答的字數，不記內容；`/health` 多回報 `reasoning`
- 後端 `HttpLlmProvider`：`finish_reason: length` 與空白回答丟錯，呼叫紀錄記失敗；各項功能的 `maxOutputTokens` 意思不變（回答多長）
- 範本：兩份 `config.yaml` 的 `num_ctx` 改 32768；院內逾時閘道 300、後端 330，實驗室 600、630
- 新增 `verify:iteration37`（三步，跑閘道自我測試並查範本）、`verify:iteration37:api`（三步，假閘道）；閘道自我測試加第 [7] 段；`verify:iteration13:api` 的假端點補 `/api/show`（實作規格書 1.1 第三十六次）
- 實驗室實測：`gpt-oss:20b`、`gpt-oss:120b`、`qwen3:30b-a3b`、`gemma4:31b` 都寫得出回答（1201 前空白或只有推想過程），一次 12～56 秒；`qwen2.5:72b-instruct` 上限不變
- 規模不變：路由 248、表 111、遷移 37

### 迭代 36.1（1126）：容器的重新啟動策略改成 `always`

實作規格書 4.36.1（範圍、兩種策略的對照表、做法、驗收現況）；部署規範 DEP-21 第 4 項；院內主機現況 ST-24。1116 演練 SY-07 發現 Quit Docker Desktop 再開服務不回來，1126 使用者定不等院內實測。手動測試在《[迭代 36 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-36/index.md)》§36.4（`at13`～`at17`）。

- `docker-compose.yml`：`x-app`、`ai-gateway`、`speech-gateway` 改 `restart: always`；`data-export`、`shell-builder` 照舊 `"no"`
- `check:container`：常駐六個服務（含設定檔裡的三個）一定是 `always`，否則擋
- `verify:iteration32-3` 第 3 步改比 32.3 那一個 commit（`a95ece2`）與開工前：拿現在的 compose 比，迭代 34 之後就一直沒過
- 代價：`stop` 暫停的服務在 Docker 重新啟動後會回來，要它不回來用 `down`（《[備份、還原與關服務](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-backup-shutdown/index.md)》0.2）；`docker compose run --rm` 的一次性容器策略是 `no`，`db-update` 與遷移不受影響
- 規模不變：路由 248、表 111、遷移 37

### 迭代 36（1125）：護理端意見表單連結

實作規格書 4.36（做法、驗收現況、與範圍表不同的地方）；SRS FR-N23 第一段；《[護理師回饋](https://94sh09sh19sh.github.io/hd-docs/latest/notes/nurse-feedback-plan/index.md)》6.1。1125 開會醫師建議、使用者同日開口。手動測試在《[迭代 36 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-36/index.md)》（`at1`～`at12`）。

- 共用 `operations.ts`：`OperationalTextSettingKey`（目前只有 `NURSE_FEEDBACK_FORM_URL`）與它自己的定義表、`feedbackFormUrlProblem`（空白可以存、只收 `https://`、500 字、沒有空白與帳密、要有帶點的網域；前後端共用）、`NurseFeedbackLinkView`
- 後端 `OperationalSettingsService` 加 `listText`、`updateText`（理由、稽核新舊值，沿用「調整營運參數」）、`feedbackLink`（讀出來再檢查一次，壞的回 `null`）；`ensureDefaults` 一併補文字參數那一列。路由三條：`GET`／`PUT /operational-text-settings[/:key]`（營運參數管理權限）、`GET /nurse-feedback-link`（所有護理端帳號，`@AllowReadOnlyRoles`）
- 遷移 `iteration36_feedback_form_url`：`operational_settings` 加 `text_value`（`TEXT`，可空），只加一欄；資料取出歸「一般」
- 護理端：`feedback-link.tsx`（一分鐘重讀、切回視窗與同一台存了之後立刻重讀）、專業版右上角與簡易版 `.wb-me` 各一處；系統管理 `SystemFeedbackFormCard.tsx`（營運參數分頁最上面）
- 新增 `verify:iteration36`（七步，不需要後端）、`verify:iteration36:api`（五步，自起後端、要 Prisma）；無頭 Chrome 截護理端 1366×768（兩版）、1280×800（簡易版）

### 迭代 35（1125）：床邊對話轉成護理紀錄的句子（開發機部分）

實作規格書 4.35（做法、驗收現況、1125 使用者定的兩題、與範圍表不同的地方）；SRS FR-P21、FR-N05 與 FR-N10 補、FR-N22（護理人員那一半）、FR-S20、FR-S21。手動測試在《[迭代 35 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-35/index.md)》。

- 共用 `bedside.ts`：600 秒、180 秒沒人說話、RMS 50、平板 90 秒沒送、護理師最後一句之後 60 秒裁掉、`avg_logprob` 低於 -1.0 不挑；七種狀態、八種停止原因、三種建議與它們依 DART／SOAP 放哪一段；`isFaithfulExcerpt`（只刪字、不加字）；給護理端的 `BedsideTranscriptView` 刻意沒有語氣與推估的欄位
- 後端 `speech` 模組多 `BedsideService`（開始、一秒一段、停、不要記錄；每 5 秒巡一次停止條件與簽核後的建議；背景一次一件整段處理）、`bedside-pick.ts`（組提示、解析、詞庫挑句、推估到床邊與離開）、`StaffSpeechConsentsService`；`BedsideRepository`。開始錄的條件含**那一床此刻當班的負責護理師都登記了同意**（1125 定「整台」）
- AI 閘道加兩個選項：`omitContent`（呼叫紀錄不存提示與輸出）、`verbatim`（不附台灣用語規則、只試一次）；AI 用途 `BEDSIDE_SENTENCE_PICK`，模擬供應者照關鍵字挑句、含「加字測試」的那一句故意多一個字
- 語音閘道：`/v1/bedside`（整段辨識、逐句詞庫、音量語速停頓、語氣）、`emotion_endpoint`（SenseVoiceSmall 官方 `api.py`，跟著辨識端點走、只准院內位址、不通只留空）、`bedside_max_seconds` 620、`bedside_timeout_seconds` 300；自我測試 `[12]`。後端 `SPEECH_GATEWAY_BEDSIDE_TIMEOUT_SECONDS`（預設 420，compose 帶入）
- 遷移 `iteration35_bedside_transcript`：五張新表（`staff_speech_consents`、`bedside_recordings`、`bedside_chunks` 原音 BLOB、`bedside_segments`、`bedside_suggestions`），只加表；資料取出登記，原音「直接識別」、逐字稿與建議「自由文字」；稽核動作加六種（停止、不要記錄、整理完、加入、登記與撤回護理人員同意），不寫字；開關 `BEDSIDE_TRANSCRIPT`
- 路由加九條：平板四條（`/device/help-requests/:id/bedside` 開始、`chunks`、`stop`、`discard`）、`GET /help-requests/:id/bedside-transcript`、`POST /bedside-suggestions/:id/added`、`/staff-speech-consents` 三支
- 病人端：`bedside-capture.ts`（先問後端才開麥克風、一秒一段；後端支援重問接著錄，但病人端只在送出那一刻問一次，平板重開後不會再問，要不要補等使用者）；`PatientShell` 錄音時多一列 `.app-recording`（求助區位置與尺寸不變）。護理端：`bedside-suggestions.tsx`（求助處置草稿旁）、系統管理 `StaffSpeechConsentCard`；病人的那一張卡改名「錄音同意（病人）」
- 新增 `verify:iteration35`（八步，不需要後端）、`verify:iteration35:api`（九步，自起後端、假院方 API、假語音閘道、模擬 AI）；`verify:iteration34` 兩條原始碼比對跟著新寫法改。病人端錄音那一列還沒在 1280×800 截圖看過

### 迭代 34（1124）：「其他」按住說話與語音閘道（開發機部分）

實作規格書 4.34（做法、驗收現況、1124 使用者定的四題）；SRS FR-P20、FR-N22（病人的那一半）、FR-S20。手動測試在《[迭代 34 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-34/index.md)》（`ar1`～`ar20`）。

- 共用 `speech.ts`：16 kHz 一秒一段、30 秒、3 次、碰一下不算；`shellSupportsMicrophone`（外殼 0.4.0 起）；轉寫接進說明的規則
- 新服務 `services/speech-gateway`（FastAPI，compose 的 `ai` profile、不開埠、不含模型）：並送設定裡的 whisper-server 端點、依 `avg_logprob` 取有把握的那個（1125 實測後範本只設 Breeze-ASR-26 一個）、音量門檻（1125 由 200 改 50）、`no_speech_prob` 與幻覺句黑名單、詞庫比對；公開位址判設定有誤；映像檔建置最後跑自我測試
- 後端 `speech` 模組：`SpeechGatewayClient`（健康檢查給開關、轉寫）、`HelpVoiceService`（按下、一秒一段、放開；少收的段回 409 `missing`；轉寫走 `updateByPatient` 接進同一則）、`SpeechConsentsService`；`SPEECH_GATEWAY_URL` 只准院內位址
- 遷移 `iteration34_push_to_talk`：四張新表（`speech_consents`、`help_voice_recordings`、`help_voice_chunks` 原音 BLOB、`help_voice_segments`），只加表；資料取出登記，原音「直接識別」；稽核動作加三種（按住說話、登記同意、撤回）
- 病人端：`PushToTalk.tsx`（pointer 按住、抓住指標）、`voice-capture.ts`（`getUserMedia`＋`public/voice-worklet.js`、補送、放開就關麥克風）；護理端排班與指派頁 `SpeechConsentCard`；圖示 `mic`
- 外殼 `hd-kiosk-shell` 0.4.0（`MicrophoneChromeClient`、`RECORD_AUDIO`）：1124 打 `v0.4.0`、`shell.pin` 改釘，契約仍是第 1 版；`verify:iteration14-1` 改成只要求 0.3.0 以上；`check:egress` 加掃語音閘道
- 新增 `verify:iteration34`（八步，不需要後端）、`verify:iteration34:api`（八步，自起後端與假語音閘道）；`demo:patient` 接假語音閘道、無頭 Chrome 假麥克風截 1280×800 五張

### 迭代 32.3（1124）：維運小修正

實作規格書 4.32.3（做法、驗收現況）；院內主機現況 ST-21、ST-22、ST-30，1123 寫進需求文件、1124 使用者開口才做。手動測試在《[迭代 32 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-32/index.md)》§32.10（`ap29`～`ap33`）。

- 稽核去重：`hospital-sync.service.ts` 的 `reportedValueRejections`，鍵「療程｜數值種類」、值「值｜原因」，相同就不送被擋的那包；這一欄讀得懂了就刪掉鍵；稽核寫成了才記；換日清掉，後端重新啟動後再記一次（不存資料庫）
- `db-update` 第 4 步分三行印：其他筆數、能登入的帳號（不是系統帳號且 `ACTIVE`）、系統帳號（三個 `SYSTEM-` 帳號，腳本不依賴建置結果所以抄一份，`verify:iteration32-3` 比對 `@hd/shared`）；`backupVerifyResult` 照舊一行、開頭「完整性檢查 ok」；空資料庫判定只看能登入的
- `deploy/hospital.env.example`、`docker-compose.yml` 只改註解（`<主機>`、區網 IP、PowerShell 產生 `JWT_SECRET`）；驗收腳本拿 32.3 開工前的版本比對註解以外沒動
- 新增 `verify:iteration32-3`（四步）、`verify:iteration32-3:api`（六步，接假的院方 API、要 Prisma、不必開後端）；32.2 兩支跟著新寫法調一條；`verify:iteration32-2`、`32-2:api`、`32:api`、`32-1:api`、`check:egress`、`check:container` 照樣通過
- 路由、表、稽核動作、營運參數、遷移個數都不變

### 規模

| 量測     | Iteration 2 時點 | 迭代 4 完成 | 迭代 5 完成 | 迭代 6 完成 | 迭代 7 完成 | 迭代 9 完成 | 迭代 10 完成 | 迭代 14.5 完成 | 迭代 17 完成 | 迭代 18.1 完成 | 迭代 19 完成 | 迭代 21 完成 | 迭代 22 完成 | 迭代 23 完成 | 迭代 24 完成 | 迭代 25 完成 | 迭代 26 完成 | 迭代 28 完成 | 迭代 29 完成 | 迭代 30 完成 | 迭代 31 完成 | 迭代 32 完成 | 迭代 33 完成 | 迭代 34 開發機部分 | 迭代 35 開發機部分 | 迭代 36 | 迭代 40 完成 | 迭代 42 完成 | 迭代 44 完成 | 迭代 45 完成 | 迭代 46 完成 | 迭代 48 完成 | 迭代 51 完成 | 迭代 52、50 完成 | 迭代 53 完成 | 迭代 53.1 完成 | 迭代 53.2 完成 | 迭代 55 完成 |
| -------- | ---------------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------ | -------------- | ------------ | -------------- | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------------ | ------------------ | ------- | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ---------------- | ------------ | -------------- | -------------- | ------------ |
| API 路由 | 43               | 78          | 90          | 107         | 109         | 116         | 117          | 124            | 136          | 158            | 181          | 197          | 203          | 209          | 210          | 214          | 221          | 222          | 224          | 224          | 226          | 228          | 230          | 236                | 245                | 248     | 248          | 248          | 249          | 250          | 251          | 252          | 257          | 259              | 260          | 262            | 267            | 269          |
| 資料表   | 10               | 29          | 36          | 39          | 40          | 54          | 54           | 56             | 58           | 67             | 77           | 86           | 86           | 90           | 91           | 92           | 97           | 98           | 100          | 100          | 101          | 102          | 102          | 106                | 111                | 111     | 111          | 111          | 111          | 112          | 112          | 112          | 112          | 112              | 112          | 114            | 117            | 117          |
| 稽核動作 | 32               | 52          | 66          | 68          | 74          | 82          | 84           | 90             | 109          | 121            | 141          | 145          | 147          | 150          | 150          | 151          | 157          | 158          | 158          | 158          | 159          | 163          | 165          | 168                | 174                | 174     | 174          | 175          | 176          | 177          | 177          | 179          | 184          | 184              | 190          | 191            | 196            | 198          |
| 權限碼   | 9                | 17          | 20          | 21          | 21          | 23          | 23           | 23             | 23           | 23             | 30           | 30           | 31           | 31           | 31           | 31           | 31           | 31           | 31           | 31           | 31           | 31           | 31           | 31                 | 31                 | 31      | 31           | 31           | 31           | 31           | 31           | 31           | 32           | 32               | 32           | 32             | 33             | 34           |
| 角色     | 3                | 6           | 6           | 6           | 6           | 6           | 6            | 6              | 6            | 6              | 6            | 6            | 8            | 8            | 8            | 8            | 8            | 8            | 8            | 8            | 8            | 8            | 8            | 8                  | 8                  | 8       | 8            | 8            | 8            | 8            | 8            | 8            | 9            | 9                | 9            | 9              | 9              | 9            |
| 功能開關 | —                | 10          | 10          | 10          | 10          | 11          | 11           | 12             | 12           | 14             | 14           | 20           | 22           | 23           | 23           | 23           | 23           | 23           | 24           | 24           | 25           | 25           | 26           | 27                 | 28                 | 28      | 28           | 28           | 28           | 28           | 28           | 28           | 28           | 28               | 28           | 28             | 28             | 28           |
| 營運參數 | —                | —           | 6           | 12          | 12          | 20          | 20           | 22             | 27           | 28             | 28           | 34           | 41           | 41           | 41           | 41           | 41           | 41           | 41           | 46           | 46           | 49           | 50           | 50                 | 50                 | 51      | 52           | 52           | 52           | 52           | 52           | 52           | 52           | 52               | 55           | 55             | 55             | 57           |

（迭代 51 那一欄含迭代 49：49 多一條路由（`POST /education/contents/:id/withdraw`）、兩種稽核動作（`EDUCATION_CONTENT_WITHDRAWN`、`PATIENT_MRN_LOOKALIKE`）、兩支遷移；51 多四條路由（`GET /nurses/accounts`、`POST /nurses/:id/suspend`、`/reactivate`、`/reset-password`）、三種稽核動作（`NURSE_SUSPENDED`、`NURSE_REACTIVATED`、`NURSE_PASSWORD_RESET_BY_MANAGER`）、一個權限碼（`nurse:account-manage`）、一種角色（`WALL_DISPLAY`）、一支遷移；49 新的設定值在 AI 閘道的 `config.yaml`（`caller_token`、`max_request_bytes`、`max_tokens_limit`）與程式常數，都不是營運參數；迭代 48 那一欄含迭代 47：47 多一條路由（`GET /shifts/colleagues`，一般護理師選換班接手人用），48 多兩種稽核動作（`ACCESS_DENIED`、`DEVICE_AUTH_FAILED`），兩個都沒有遷移；新的設定值 47 都是程式常數，48 的是 `.env` 選填（空白＝程式預設），都不是營運參數；迭代 46 那一欄多一條路由（`GET /carousel/items/history`），新的三個設定值都是 `.env` 選填、不是營運參數；迭代 45 那一欄多一張表（`dialysis_vital_revisions`）、一條路由（`GET /sop/queries/:id`）、一種稽核動作「還沒人接手，病人又按了同一類求助」，新的設定值都是 `.env` 選填、不是營運參數；迭代 44 那一欄多一條路由（重發平板金鑰）、一種稽核動作；迭代 42 那一欄多一種稽核動作「院方數值超出可能範圍」；迭代 40 那一欄多一個整數營運參數「求助未接手改提示呼叫鈴」；37～39、41 沒有改規模，不另列欄。迭代 36 那一欄的營運參數 51 個含第一個文字參數「意見表單網址」，整數參數仍是 50 個。迭代 21 那一欄含迭代 20：遊戲化兩個迭代合起來多 16 條路由、9 張表、4 種稽核動作（迭代 21 的送花與種花刻意不寫稽核，每一步在 `game_events`）、6 個功能開關、6 個營運參數。迭代 22 沒有新表，`game_events` 加十二欄。迭代 23 四張表、3 種稽核動作、1 個功能開關，沒有新的營運參數（共同記憶沿用迭代 21 的兩個門檻）。）

（「迭代 52、50 完成」那一欄：52 多兩條路由（`GET /api/ops/transport-security`、`GET /api/devices/shell-package`），沒有遷移、稽核動作與權限碼；50 沒有改規模（沒有新路由、表、遷移與稽核動作，只加驗收、單元測試與 CI）。）

（「迭代 53 完成」那一欄：多一條路由（`POST /treatment-sessions/:id/discharge-hold/overrule`）、六種稽核動作（`HELP_REQUEST_BINDING_RELEASED`、`HELP_REQUEST_REMINDED`、`HOSPITAL_DISCHARGE_HELD`、`HOSPITAL_DISCHARGE_OVERRULED`、`NURSING_RECORD_VOIDED`、`NURSING_RECORD_RESTORED`）、三個整數營運參數（`HELP_UNACKNOWLEDGED_REMIND_SECONDS`、`DISCHARGE_MIN_MINUTES_AFTER_START`、`DISCHARGE_MAX_WEIGHT_DIFF_KG`）、一支只加欄與索引的遷移；沒有新表、權限碼、角色與功能開關。路由照後端啟動時印出的清單重數（`Mapped {` 260 行）。）

（「迭代 55 完成」那一欄：多兩條路由（`GET /research/enrollment`、`POST /patients/:id/research/enrollment`）、兩種稽核動作（`RESEARCH_ENROLLMENT_REGISTERED`、`RESEARCH_PARTICIPATION_RESUMED`）、一個權限碼（`research:enroll`）、兩個整數營運參數（`RESEARCH_ENROLLMENT_GATING`、`UNENROLLED_TABLET_ALLOWED`）、一支只加欄的遷移；表、角色、功能開關不變。迭代 54A 規模與 53.2 相同，沒有另開一欄。）

（「迭代 53.2 完成」那一欄：多五條路由（錄音那一列與刪單則、研究參與、退出研究、取消刪除）、三張表（`voice_audio_archives`、`research_exclusions`、`patient_erasure_tombstones`）、五種稽核動作、一個權限碼（`research:withdraw`）、一支只加表與欄的遷移；角色、功能開關、營運參數不變。）

（「迭代 53.1 完成」那一欄：多兩條路由（`GET`、`PUT /clinical-value-ranges`）、兩張表（`mahjong_table_summaries`、`clinical_value_ranges`）、一種稽核動作（`CLINICAL_VALUE_RANGE_UPDATED`）、兩支只加表與欄的遷移；營運參數、權限碼、角色與功能開關不變。）

（迭代 6 沒有新增功能開關：輪播三層的開關在迭代 3 就已建好並預設關閉，這次做的是把它們的「開啟條件」從「功能尚未實作」換成實際判定。迭代 7 只多一張 `update_runs` 與兩個維運端點，新增的六種稽核動作全是更新流程與遷移防呆留下的軌跡。DEP-37 的三處補做沒有動到任何一張表，改的是啟動時的判定與兩個維運端點多回傳的幾個欄位。**迭代 8 一張表都沒動、一個端點都沒加**，因此表上沒有它那一欄。）

**迭代 9 一次多了 14 張表**，但它們幾乎都是同一個形狀：三組「版本表加題目表加選項表」。新增的 8 個營運參數也是同一類東西——**「其他」的提醒門檻、每月加問的間隔、趨勢偏離的三個門檻、抽題規則的三個上限**，全部是護理長會想調、而工程師不該替他決定的數字。

**迭代 10 幾乎沒有動資料模型**：`devices` 多三個欄位、一個平板端端點、兩種稽核動作，就這樣。它的工作量全在 repo 之外——**把已經做好的東西變成一份帶得進院內的檔案**，以及把「帶進去之後會發生什麼」實際試一次。

**迭代 11～14.5 合起來只多 7 條路由、2 張表、6 種稽核動作**，而且全部是加法：迭代 11、13 一條都沒加（它們的工作量在 compose、映像檔與 `services/`）；迭代 12 加一條外殼契約端點；迭代 14 加四條（床位、平板換床、輪播播放範圍、結案後補改處理結果），14.2 加一條重新開啟療程；兩張表是 `beds` 與 `carousel_item_targets`。新增的兩個營運參數是病人端任務的時點（心情、衛教），新增的開關是求助畫面的「其他」那一框。 **簡易版整個工作台沒有新增任何一條「專業版做得到、只是換個端點」的路由**——那是刻意的，見 6「迭代 14」。

**迭代 15～17 合起來多 12 條路由（淨增）、2 張表、19 種稽核動作**：迭代 15 加六條（院方資料同步的狀態、紀錄、手動再抓一次，配平板，帶入最近一筆血壓，平板的推送串流）與兩張表；迭代 16 加兩條（`GET /device/home`、`POST /device/marquee/plays`）、拿掉兩條（`GET /device/carousel`、`POST /device/carousel/view-events`），**一張表都沒加**；迭代 17 加六條（草稿主題、要一份草稿、核准、退回、撤回、上下架時間），在 `carousel_items` 加七欄。功能開關的數字沒變，是因為輪播三層的開關停用、換成面板與跑馬燈，再加上 1005 的「需要抽血數值的功能」（三減三加）；營運參數淨增五個：院方 API 四個（抓取頻率、多久沒更新要提示、待確認下機的時間、床號格式），跑馬燈三個（速度、開頭靜止、兩則間隔），輪播的卡片停留與細節頁退回兩個停用。（路由數 0930 以前沿用各迭代新增的端點累加；迭代 17 那一欄改以控制器實際的路由裝飾器計數，兩種計法在 14.5 時點一致。）

**迭代 17.1～18.1 合起來多 22 條路由、9 張表、12 種稽核動作**：17.1～17.7 多的是平板與內容指定的端點、`carousel_item_device_targets`； 17.8 加兩條（帶入處置後數值、記下複製）與 `nursing_record_sections`、一個營運參數（護理紀錄格式）；18 加九條與六張表、一個開關（`ADEQUACY_PREDICTION`）；18.1 加一條（`PUT /rules/gate`）與 `rule_gate_changes`。 17.7 另加開關 `MANUAL_PATIENT_CREATE`。路由數照後端啟動時印出的清單與路由裝飾器兩種計法對過（1010 都是 158）；測試手冊附錄之前寫的 146 是少算，18.1 收尾時更正。

**迭代 19 多 23 條路由、10 張表、20 種稽核動作、7 個權限碼**，功能開關與營運參數沒有增加（績效兩個開關迭代 3 就建好了，這次把「尚未實作」換成實際的開啟條件）。路由照後端啟動時印出的清單重數：181，與測試手冊附錄逐條對齊。

**迭代 24～26 合起來多 12 條路由、7 張表、7 種稽核動作**，權限碼、角色、功能開關與營運參數都沒有增加：迭代 24 加一條、一張表（`garden_visitors`），沒有新的稽核動作（種子袋與小訪客的每一步在 `game_events`）；迭代 25 加四條、一張表（`dialysis_session_settings`）、一種稽核動作；迭代 26 加七條（26.2 可列印版一條、26.3 處理者指名六條）、五張表、六種稽核動作，功能開關的數字沒變是因為「獎勵制度」取代了「獎勵計分」（一減一加）。路由每一次都照後端啟動時印出的清單重數（210、214、221），與測試手冊的路由表逐條對齊；迭代 27 一樣都沒有增減，所以規模表沒有它那一欄。

**迭代 34、35 合起來多 15 條路由、9 張表、9 種稽核動作、2 個功能開關**，權限碼、角色與營運參數都沒有增加（錄音同意沿用求助處理與系統設定兩個既有權限）：迭代 34 加六條（按住說話三支、病人錄音同意三支）、四張表、三種稽核動作、開關「按住說話」；迭代 35 加九條（平板四條、建議欄兩條、護理人員錄音同意三支）、五張表、六種稽核動作、開關「床邊對話記錄」。路由照後端啟動時印出的清單重數（236、245），與測試手冊的路由表逐條對齊。

**迭代 36 多 3 條路由、0 張表、0 種稽核動作、1 個營運參數**（文字參數，`operational_settings` 加一欄 `text_value`）：意見表單網址的讀與改兩條（營運參數的管理權限）、護理端拿網址一條；改網址沿用「調整營運參數」那一種稽核。路由照開發機後端啟動時印出的清單重數（248），與測試手冊的路由表逐條對齊。

### 共用常數的角色

`packages/shared` 不只是型別。以下**業務規則**放在這裡，前後端共用同一份定義：

- `navigation.ts` — 迭代 9：17 項功能的**預設版位**與主列上限。只在第一次啟動時寫進資料表
- `content.ts` — 迭代 9：SRS 附錄 C 的全部預設內容（求助類別、處理方式與結果、問卷題目、衛教題庫 35 題、回饋題目）。**這是「第一次啟動時寫進資料表的預設值」，不是執行期的資料來源**
- `routeHelpRequest()` — 求助分派規則。前端顯示的分派結果與後端計算結果保證一致。迭代 9 起輸入從「類別」換成「組別」，組別存在資料表裡
- `AuditAction` / `Permission` / `NurseRole` — 動作識別字、權限碼與角色
- `SYMPTOM_TREND_DISCLAIMER` — 非診斷結果提示文字
- `platform.ts` — 功能開關定義與開啟條件、模型與臨床資料介面層的共用型別
- `education.ts` — 衛教主題 `EDU-TOPICS-v1`、題庫 `EDU-QUIZ-v1`、回饋題目與 `PSY-DEV-v1` 偏離規則
- `nursing.ts` — 事件範本 `EVENT-TEMPLATES-v2`（1005 新增「透析中低血壓處置」）、AI 初稿處置、SOP 查詢結果類別
- `operations.ts` — 迭代 5：`evaluateLabourRules()` 勞動條件判定、班別定義、成效基準指標定義，以及三處暫代值的**預設值**（注意：只是預設值，現行值一律讀資料表）。迭代 6 另加六項輪播行為參數的定義（1005 迭代 16 停用其中兩項——卡片停留與細節頁退回，列在 `RETIRED_OPERATIONAL_SETTING_KEYS`；新增跑馬燈的速度、開頭靜止、兩則間隔三項）
- `carousel.ts` — 迭代 6：衛教與公告的內容型別與長度上限、播放紀錄的來源與種類。1005 迭代 16 起只剩護理端內容管理與統計要用的部分（病人端的輪播卡片型別拿掉），~~`marqueeBodyOf()` 決定跑馬燈那一則的「內容」~~。迭代 17 起多核准狀態、來源、長度上限（`marqueeLengthProblem()`，前後端共用）與草稿的請求型別，一句話與 `marqueeBodyOf()` 拿掉
- `hospital-api.ts` — 迭代 15：院方透析清單 API 的 51 欄位置表（**陣列沒有欄位名稱，只能靠位置認**）、同步系統帳號、模擬標頭、抓取結果與「沒有自動接上」的原因、床號正規化。同步與探測工具共用這一份
- `patient-home.ts` — 迭代 16：病人端首頁 `DeviceHomeView`、面板 `DialysisPanelView`（只有畫面要用的欄位）、跑馬燈的行為參數與一則的型別、`marqueeText()`
- `kiosk-shell.ts` — 迭代 12：外殼契約版本、JS 介面型別、由外殼版本推算「版本正常／外殼過舊／版本不相容／未回報」。**契約的程式真本**，文件真本是《病人端外殼 App 契約》，兩者與 `shell.pin` 要一起改
- `beds.ts` — 迭代 14：預設床位（15 床，`01`～`15`）。一樣只是「資料表空的時候寫入的預設值」；1005 起床號照醫院編號、不設上限（原本的 40 床上限已拿掉）

**迭代 4 的暫定內容原本全部在這裡並標版本字串**，改內容要改常數並升版。 **迭代 9 把這件事整個翻過來**：內容搬進資料表，護理長在畫面上改、立刻生效，不必重新部署。

`PRE_DIALYSIS_SYMPTOM_QUESTIONS`、`QUIZ_QUESTIONS`、`FEEDBACK_ITEMS`、`EDUCATION_TOPICS`、 `HELP_REQUEST_CATEGORY_LABELS` 這幾份**還在檔案裡，但只剩一個用途**：把迭代 9 之前那一版補寫成第 1 版，讓既有作答還原得出當時的題目。執行期沒有任何一行程式讀它們——依 3.14 第 5 條，**不得留下「程式讀常數、介面讀資料表」的雙軌**。依《資料庫使用規範》18.2「一次更新只做加法」，它們在下一版才移除。

**改動 `packages/shared` 後必須重跑 `npm run build:shared`**（`npm run dev` 會自動先跑一次）。

______________________________________________________________________

## 7. 🔒 高風險三項：有條件納入，1010 迭代 18 完成實作（原迭代 7 → 11 → 15）

> **編號重排過兩次**：0919 部署前的四個修正迭代占用了 7～10，規則引擎順延為迭代 11；0926 第一次進院失敗之後的四件事又占用了 11～14，再順延為迭代 15；1005 院方 API 等三件事占用 15～17，又順延為**迭代 18**。內容一字未改，只是往後挪。0916 以前的紀錄裡「迭代 7」、0923 以前的「迭代 11」、1005 以前的「迭代 15」指的都是本節，對帳時看實作規格書 4.0.1、4.0.3、4.0.4 的對照表。
>
> **首波試用期間一律不提供服務**：~~這三項尚未實作~~ 1010 起已實作，但開關預設關閉；關著時介面上不出現入口，後端端點一併擋下（DEP-34）。不做灰色按鈕、不做「敬請期待」。

**FR-P03**（風險分層）、**FR-P05**（預警）、**FR-N06**（劑量建議）在 Iteration 2 時因高 SaMD 風險整條排除。0910 起改為**納入**，現排在迭代 18，以自建規則引擎實作並受 FR-R01～R08 約束（實作規格書 1.4、3.6、4.16）。

目前狀態（1010 迭代 18 完成，細節見實作規格書 3.6 末段與 4.16）：

- 後端 `modules/rules/`：評估器是純函式（`evaluators.ts`，六種比對形態），服務只負責挑版本、讀歷史資料、寫執行紀錄與檢視紀錄。**模組不引用 AI 閘道與模型供應者**（`verify:iteration18` 逐檔檢查），文字一律由版本範本組出
- 六條預設規則第一次啟動寫入，**全部是草稿**；兩條收縮壓相關的出處寫同院 IDH 系統、標得了生效，其餘四條沒有出處（迭代 18 是示範值，**18.1 換成依文獻選的建議值**，寫在備註，出處照樣空著；既有資料庫啟動時補一個草稿版本）
- **挑版本**：真實病人只用生效中的版本；合成資料病人有生效的用生效的，沒有就用最新的草稿
- ~~**書面確認閘門在 `.env`**（`HIGH_RISK_WRITTEN_CONFIRMATION`，空值＝沒開），畫面只看得到。~~ **18.1 起閘門在系統管理「判斷規則」登記**（系統管理者、文號＋理由、`rule_gate_changes` 只增不改、寫稽核），設定檔不再有這一項。沒開時真實病人整位不比對：立即比對回 403＋稽核、定時比對略過（一天記一筆）
- 版本一經使用就改不了（條件寫在同一個 `updateMany` 的 where 裡）；沒有出處標不了生效；範本出現結論字詞存不進去
- 每 3 分鐘定時比對＋「立即比對」；同一版規則對同一筆資料（`subject_key`）只比一次，唯一鍵擋重複
- 介面只在專業版：即時總覽的待檢視、病人趨勢的判斷輔助、系統管理「判斷規則」；簡易版、病人端、總覽螢幕都沒有
- FR-N07 的「預測」部分另立開關 `ADEQUACY_PREDICTION`，還要 `LAB_VALUE_FEATURES` 開著
- 對真實病人啟用仍要兩個外部答覆：TFDA 分類書面確認（Q-02，18.1 起文號在系統管理登記）與臨床端的規則門檻值（Q-03，新版本附出處後標為生效）

迭代 18 以外的現有功能照舊維持這條線：

- 求助分派 `routeHelpRequest()` 的輸入**只有**病人自選的類型與急迫度，不讀歷史資料
- 症狀趨勢摘要只做原樣列出與次數統計，不加權、不分級、不預測、不產生建議文字
- 總覽的「病人自述症狀」是把答案原樣呈現，不是系統評估
- 心理社會趨勢只陳述比對事實，不判斷心理狀態、不自動轉介
- 適足性趨勢圖不畫目標線、不標正常範圍
- 相關畫面與每一處 AI 產出固定顯示非診斷結果提示

**接手時請維持這條線。** 若某個需求疑似需要「依資料做出會影響臨床判斷的建議或分級」，而該功能未列於 SRS 5.6 節，應先停下來確認。

______________________________________________________________________

## 8. 效能觀察

**端到端延遲幾乎全部來自資料庫往返，不是即時同步機制。** 這條結論在三種資料庫位置下都成立：

| 量測內容                        | Supabase 孟買    | Supabase 東京    | 本機 SQLite  |
| ------------------------------- | ---------------- | ---------------- | ------------ |
| 驗收腳本量測的單次 API 請求     | 1,741 – 2,249 ms | 702 ms           | **約 2 ms**  |
| 端到端（平板送出 → 護理端收到） | 4,710 – 5,899 ms | 1,856 – 1,893 ms | **約 10 ms** |
| 其中即時狀態同步本身            | 1 – 3 ms         | 2 – 3 ms         | —            |

SRS 第 6 章要求 < 5 秒。孟買時期在門檻邊緣浮動、偶爾超標；東京時期已有餘裕；本機 SQLite 後不再是問題。

> 驗收腳本印出的「單次資料庫查詢往返」其實是一次**完整的已驗證 API 請求**，包含 `NurseAuthGuard` 的 2 次查詢加上端點本身的查詢 — 所以東京時期是純查詢往返（237 ms）的約 3 倍。判讀數字時要注意這一點。

### 寫入路徑已做的最佳化

東京時期端到端 1.9 秒 ≈ 3 趟資料庫往返 × ~237 ms ＋ 應用層處理。當時做的優化改用 SQLite 後仍保留：

- **合併裝置驗證查詢** — `DeviceSessionGuard` 一次查詢同時完成裝置身分與 Session Token 驗證
- **稽核寫入與即時廣播平行進行**
- **`refreshTreatmentSession()` 的四筆查詢併為一批平行發出**
- **清單頁面一律批次查詢**，避免 15 台平板的看板產生 N+1

### 迭代 47 的效能修正（1205，稽核 G3）

- 營運參數放記憶體：平板首頁讀營運參數的查詢 9 → 0 次，回應改前改後相同
- 求助清單：五則求助的清單回應改前改後逐字相同（24,337 字），生效題庫查詢 5 → 1 次
- 規則定時比對：第一輪 12 筆比對結果逐筆相同，第二輪讀歷史 8 → 0 次
- 病人端主包 595.21 → 357.75 kB（gzip 121.96），四款遊戲分包且都在預先快取清單
- 細節在實作規格書 4.47

### 迭代 46 的效能修正（1205，稽核批次 F）

- 寫入連線不再被讀取占住：唯讀連線 3 條、平板與重查詢改走唯讀、交易等候 10 秒。模擬負載（40 台平板每秒輪詢、6 個護理端、每 300 ms 一筆求助、唯讀連線上一直有 3 秒長查詢）下，求助送出 p95 3,087 → 51 ms、平板輪詢 p95 6,068 → 17 ms、護理端 3,096 → 12 ms，錯誤都是 0
- 平板固定請求與寫入：推送為主、30 秒保底輪詢、最後上線時間節流；40 床全綁定＋4 專業版＋2 簡易版每分鐘請求約 2,670 → 420、寫入約 880 → 160（讀程式推估）
- 成效：一年期間成效儀表板、簡報、工作量、對外報表、獎勵總覽改前改後逐欄相同；獎勵總覽 12 期查詢 88 → 4 次
- 前端：病人端主包 668.70 → 596.35 kB、護理端主包 875.18 → 550.96 kB（另 17 個分割塊）、護理端首屏字型 1,684.52 → 608.93 kB
- 細節與量法在實作規格書 4.46

### 資料庫搬遷紀錄

- **2026-09-07**：Supabase `ap-south-1`（孟買）→ `ap-northeast-1`（東京）。Supabase 不支援原地換區，做法是開新專案 ＋ `migrate deploy` ＋ `db:seed`，舊資料未搬移
- **2026-09-10**：迭代 3 改為 SQLite，**測試與正式皆同**（測試放開發者本機、專案目錄外；正式放院內伺服器本機磁碟）。`datasource.provider` 改為 `sqlite`，移除 `directUrl` 與 pooler 參數；既有兩支驗收腳本未修改任何一行即全數通過；`verify:iteration3` 同時送出 40 個請求未出現 `SQLITE_BUSY`
- **2026-09-11**：Supabase 專案刪除，環境變數與設定範本中的 Supabase 欄位一併移除

### 迭代 4 的背景工作

- 驗收標準第 6 條（生成期間臨床寫入不受影響）由 `verify:iteration4` 驗證：背景工作執行中同時送症狀回報，總覽照常即時更新
- 模擬供應者的回應延遲 `LLM_MOCK_LATENCY_MS` 預設 1200 ms，只是讓佇列與進度提示在開發時看得見，**不代表任何真實模型的效能**。真實延遲要等院內 AI 伺服器規格（Q-07）

______________________________________________________________________

## 9. ⚠️ 已知粗糙處

以下都是實測確認過的，不是猜測。第 1～4 項自 Iteration 2 起未處理，2026-09-29 重新確認第 1～3 項仍在。優先權不高但接手時值得知道：

| #   | 問題                                           | 現況                                                                                                                                                                                              | 建議                                                                           |
| --- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1   | ~~**重複病歷號回 500**~~ **1204 迭代 43 解除** | `PatientsService.create` 沒攔 Prisma `P2002`，唯一鍵衝突直接冒成 500。迭代 43 加全域例外過濾器，漏接的 `P2002` 一律回 409「這筆資料已經有人建立了，請重新整理後再試」（訊息通用，沒有點名病歷號） | 攔截後改回 409 ＋ 中文訊息，與其他地方一致                                     |
| 2   | **DevicesPage 未依權限隱藏 UI**                | 一般護理師看得到註冊表單~~與 MDM 按鈕~~，按下去才 403（1007 迭代 17.6 起這一頁的佈建按鈕都移到系統管理，那裡本來就只給有權限的帳號；剩註冊表單）                                                  | 加 `can(Permission.DEVICE_MANAGE)` 條件渲染                                    |
| 3   | **專業版取消排班無 UI**                        | `POST /treatment-sessions/:id/cancel` 端點存在；迭代 14 起簡易版「病人上床」的復原會呼叫它，**專業版仍沒有按鈕**                                                                                  | 在 `ConsolePage` 補一顆按鈕                                                    |
| 4   | **總覽無日期選擇器**                           | `GET /overview?date=` 支援查其他日期，UI 只看當日                                                                                                                                                 | 視需求補                                                                       |
| 5   | **總覽螢幕 8 小時後要重新登入**                | `JWT_EXPIRES_IN` 預設 8 小時，全天開著的總覽螢幕到期後出現逾時提示                                                                                                                                | 待 Q-10 確認螢幕位置與使用方式後，再決定是否給總覽螢幕專用的長效帳號或延長機制 |

| 6 | **目標平板型號未定**（0930 已確定 10 吋；1014 確定正式版固定橫放） | 「不出現捲軸」在開發機 1280×800、800×1280 驗過（14.5 起以無頭瀏覽器精確開這兩個尺寸）；實機沒驗過。1014 起只驗 1280×800，直放的排法留著、不再驗 | 待 Q-33 的型號；定了之後在實機重做截圖驗收（`x150`）。院方若統一調過系統顯示大小，短邊就不是 800 | | 7 | ~~**既有驗收腳本有一處環境相依**~~ **1005 迭代 16 解除** | `verify:iteration14:api` 步驟 4 預設「第二層輪播」開著，但 `verify:iteration6` 跑完會把它關回去，而第二層要有上架中的內容才准開。先跑過迭代 6 的環境裡這一步不通過 | 迭代 16 輪播拿掉、那一步改讀跑馬燈，腳本自己開跑馬燈與取消夜間時段、跑完改回（實作規格書 1.1 的表） | | 8 | ~~**`verify:iteration13` 第 2 步誤判**~~ **1116 解除** | 這一步在 `apps/` 底下找 Ollama 字樣（後端不得直接連推論端點），找到的是迭代 13 自己的驗收程式 `verify-iteration13.ts`，於是不通過。迭代 16 的回歸清單沒有它，迭代 17 回歸時發現（實作規格書 4.15 驗收現況） | 掃描範圍排除驗收程式本身；依實作規格書 1.1，改既有腳本要記下理由。1116 模擬演練時讓院內驗收出紅字才修：範圍排除 `apps/*/scripts/verify-*`（commit `48f310c`，實作規格書之一第三十一次），`v0.5.0` 還沒帶，下一個 tag 起不會出現 |

**授權判斷本身沒有問題** — 全部在後端把關，前端只是沒藏好入口。

______________________________________________________________________

## 10. 開發環境

```
npm install
cp .env.example .env        # 填 DATABASE_URL / JWT_SECRET / SUPER_ADMIN_*，建議一併填 BACKUP_DIR
npm run build:shared
npm run prisma:migrate
npm run db:seed             # 含 4 份虛構 SOP 文件
npm run dev                 # api:3000 · nurse:5173 · patient:5174
```

**必填環境變數**：`DATABASE_URL`（`file:` 加絕對路徑）、`JWT_SECRET`、`SUPER_ADMIN_WORK_ID`、`SUPER_ADMIN_INITIAL_PASSWORD`。

**常用選填**：`BACKUP_DIR`（備份輸出）、`LLM_PROVIDER`（`mock`／`lab`／`onprem`，預設 `mock`）與 `LLM_ENDPOINT`／`LLM_API_KEY`／`LLM_MODEL_ID`、`LLM_MOCK_LATENCY_MS`（預設 1200）、`JWT_EXPIRES_IN`（預設 8 小時）、`BINDING_MAX_HOURS`（預設 6）。

**迭代 8、9 都沒有新增任何環境變數。** 迭代 8 一個端點都沒加；迭代 9 加了不少端點，但它新增的每一個數字都是**營運參數**——「其他」的提醒門檻、每月加問的間隔、趨勢偏離的三個門檻、抽題規則的三個上限，一律存在 `operational_settings`，在護理端改，不在 `.env` 改。 **會被護理長調整的東西不該放在只有工程師動得到的地方。**

**迭代 7 新增的五個（只有正式環境會用到）**：`DEPLOYMENT_ENV=production` 把這台機器標成正式環境（時區不符即拒絕啟動、開發用的遷移指令被擋下、`API_PORT` 沒填即拒絕啟動）、`REQUIRED_TIME_ZONE`（預設 `Asia/Taipei`）、`PRISMA_ENGINES_DIR`（指向安裝包內的 Prisma 引擎，DEP-30；**迭代 11 隨安裝包撤除**）、`LLM_HEALTH_TIMEOUT_SECONDS`（健康檢查逾時，預設 5 秒，與單次生成的 `LLM_TIMEOUT_SECONDS` 分開）、`DB_DISK_MIN_FREE_MB`（資料庫磁碟保留空間下限，預設 1024，DEP-37）。

既有的 `API_PORT` 在正式環境的行為也變了：**開發機留空照舊用 3000，正式環境留空即拒絕啟動**（DEP-37 第 2 項）。

**迭代 11 起院內部署另有一份範本** `deploy/hospital.env.example`，只列 compose 要代換的變數（`HD_IMAGE_TAG`、`HD_BACKUP_DIR`、`HD_CONFIG_DIR`、三個 `HD_*_PORT`、`HD_PUBLIC_API_URL`、`MDM_KIOSK_BASE_URL`、`HD_SHELL_SRC_DIR`、`HD_SHELL_SIGNING` 等），逐項填法見部署手冊《`.env` 怎麼填》（1001 起取代第二次進院之七、之八）；迭代 15 多了 `HOSPITAL_API_BASE_URL` 與 `HD_SIMULATION_DEPLOYMENT` 兩個。**compose 不整份倒進容器**（DEP-13），容器要什麼在 `docker-compose.yml` 明寫；`UPDATE_PROBE_URL` 由 compose 直接給 `db:update`。迭代 12 新增 `KIOSK_SHELL_MIN_VERSION`（最低可用外殼版本，留空用程式預設）；`MDM_KIOSK_BASE_URL` 在正式環境**必須是 `https://`**（迭代 14.1 的佈建 QR code 就是它）。迭代 13 起 `LLM_ENDPOINT` 指向 AI 閘道、`LLM_MODEL_ID` 留空，`LLM_TIMEOUT_SECONDS` 要比閘道 `config.yaml` 的逾時大。迭代 15 新增 `HOSPITAL_API_BASE_URL`（院方 API 的端點，**空白就是不抓**，簡易版照人工流程；院內的值不進 repo、不寫進任何文件）與 `SIMULATION_DEPLOYMENT`（compose 由 `HD_SIMULATION_DEPLOYMENT` 帶入，模擬部署填 `yes` 才准位址指向模擬院方 API）。抓取頻率是營運參數，不在 `.env`。迭代 16、17 沒有新增環境變數：跑馬燈的速度與間隔都是營運參數。

> 資料庫檔案與 `BACKUP_DIR` 必須在**專案目錄外的本機磁碟**。相對路徑、專案目錄內、網路路徑、雲端同步資料夾，後端與 seed 一律拒絕啟動。後端是唯一的寫入者：跑 `prisma:migrate`、`db:seed`、`db:restore` 或任何資料修補腳本前，**先停掉後端**。

### 驗收

```
npm run verify:acceptance   # 迭代 1 — 13 步驟
npm run verify:iteration2   # 迭代 2 — 11 步驟
npm run verify:iteration3   # 迭代 3 — 10 步驟
npm run verify:iteration4   # 迭代 4 — 18 步驟（需先 db:seed，並設定 BACKUP_DIR）
npm run verify:iteration5   # 迭代 5 — 15 步驟
npm run verify:iteration6   # 迭代 6 — 15 步驟
npm run verify:iteration7   # 迭代 7 — 11 步驟
npm run verify:iteration8   # 迭代 8 — 7 步驟（不需後端）
npm run verify:iteration9   # 迭代 9 — 10 步驟
npm run verify:iteration10  # 迭代 10
npm run verify:iteration11  # 迭代 11 — 靜態；加 -- --live 對 Docker 實測
npm run verify:iteration12  # 迭代 12 — 靜態；另有 verify:iteration12:api
npm run verify:iteration13  # 迭代 13 — 靜態；另有 verify:iteration13:api（閘道容器＋假推論端點）
npm run verify:iteration14  # 迭代 14 — 不需後端；另有 verify:iteration14:api
npm run verify:iteration14-1  # 14.1 — 7 步；另有 :api（停掉後端再啟動之後跑）
npm run verify:iteration14-2  # 14.2 — 8 步；另有 :api
npm run verify:iteration14-3  # 14.3 — 6 步（不需後端）
npm run verify:iteration14-4  # 14.4 — 5 步（不需後端）
npm run verify:iteration14-5  # 14.5 — 5 步（不需後端）
npm run verify:iteration15  # 迭代 15 — 7 步（不需後端）；另有 :api 12 步（要模擬院方 API）
npm run verify:iteration16  # 迭代 16 — 7 步（不需後端）；另有 :api 8 步（要模擬院方 API）
npm run verify:iteration17  # 迭代 17 — 8 步（不需後端）；另有 :api 9 步（模型用模擬即可）
npm run verify:iteration17-1  # 17.1 — 6 步（不需後端）
npm run verify:iteration17-2  # 17.2 — 6 步（不需後端）
npm run verify:iteration17-3  # 17.3 — 7 步（不需後端、不需資料庫）
npm run verify:iteration17-4  # 17.4 — 5 步（不需後端）
npm run verify:iteration17-5  # 17.5 — 6 步（不需後端）
npm run verify:iteration17-6  # 17.6 — 6 步（不需後端）
npm run verify:iteration17-7  # 17.7 — 5 步（不需後端；先 build:shared）。17.8 起到 31 每個迭代一支、多半另有 :api，步數與前提見第 6 節與之一各迭代的「工具與腳本」「驗收」那一列
npm run zh-tw:data          # 17.3：改了 packages/shared/zh-tw/ 的詞庫之後重新產生資料檔；-- --check 只比對
npm run demo:patient        # 17.1：一鍵展示病人端（模擬院方資料、另一個全新的資料庫）；-- --screenshot <檔名> 直接截圖
npm run check:all           # 七支盤點腳本（不需後端），0926 起多了 check:container，1027 迭代 28 起多了匯出分類
```

腳本都會建立少量標記過的合成資料並逐項斷言，涵蓋主線流程、錯誤路徑、權限隔離、冪等去重、稽核事件。**改動後請全部跑過。**

最近一次執行（2026-10-28，迭代 31 完成後的全量回歸）：根目錄 `package.json` 的 `verify:*` 全部加 `check:all`，共 77 支，**74 支通過**。後端用乾淨的 `node dist/main.js`（不用 `dev:api` 的 watch：舊 session 留在背景的 watcher 改到 `apps/api/src` 就重新啟動、搶 3000 埠、鎖住 `hd-dev.db`，27.1～29 收尾時因此只跑了非 `:api` 的回歸）；`15:api`、`16:api`、`25:api` 另起模擬院方 API、後端帶 `HOSPITAL_API_BASE_URL` 跑。其餘三支：`verify:iteration13` 照舊不過（第 9 節第 8 項）；`verify:iteration20:api` 寫死九個遊戲化開關，迭代 29 多了連點成畫，改成十個後重跑通過（實作規格書之一第二十七次）；`verify:iteration13:api` 要 Docker 的閘道，這次沒跑（迭代 17 之後沒有動 AI 閘道）。各迭代自己的結果記在實作規格書 4.N 的「驗收現況」。 1005 那一次（迭代 17 完成時）：迭代 15～17 各自的腳本與 `:api` 全綠；既有腳本回歸（`verify:acceptance`、`verify:iteration2`～`12`、`14` 系列與各自的 `:api`、`check:all` 六支）全綠，依實作規格書 1.1 改寫的幾支一併重跑。 **例外是 `verify:iteration13`**：它的第 2 步在 `apps/` 底下找 Ollama 字樣，找到的是迭代 13 自己那支驗收程式，與迭代 15～17 無關，見第 9 節第 8 項；`verify:iteration13:api` 要 Docker Desktop，這次沒跑（迭代 15～17 沒有動 AI 閘道）。結果記在實作規格書 4.13～4.15 各節的「驗收現況」。 0930 那一次（迭代 14.5）：`build`、`check:all` 六支、`verify:iteration8`、`verify:iteration14`、`14-1`～`14-5` 全綠。第 9 節第 7 項的環境相依迭代 16 已解除。

0919 的紀錄仍然成立：九支皆全數通過（`verify:iteration8` 不需要後端在跑，它驗的東西全部在前端原始碼與樣式表裡）；**盤點腳本全綠**——介面技術識別從 22 筆降到 0，遷移安全改成只掃上一次部署之後新增的那幾份（已經套用出去的遷移改不動，把它們掃出來只會得到一份改不動的清單，而**一支永遠是紅的檢查跟沒有那支檢查一樣：沒有人會再看它一眼**）。

**迭代 9 動了六支既有的驗收腳本，而且是非動不可的。** 題目與選項改成資料之後，那幾支腳本原本照共用常數湊一份答案出來，送出去會被後端以「版本不符」擋下——**而擋下是對的**。改法是加一支共用的填答器（`scripts/lib/questionnaire.ts`）：先問後端「現在生效的是哪一版、有哪幾題」，再照那一份填。**斷言一條都沒有放寬**，改的只是「答案從哪裡來」。另外 `verify:iteration4`、`verify:iteration5` 各多了一段：離院衛教與班表、成效基準首波是關閉的，因此先確認關著時真的擋得住，再暫時提供、驗完關回去—— **驗收腳本不該因為預設是關的就跳過那一段，也不該把它留在開著的狀態。**

其中 `verify:iteration2` 改了一處，而且只有這一處：FR-N10 讓「只填自由文字即可結案」不再成立，那一段跟著改成新的結案方式。**迭代 2 原本要驗的行為一條都沒有放寬**——狀態轉換、留下處理者、總覽不再顯示待處理，斷言全部保留。這是目前唯一一次刻意改動既有驗收腳本，理由記在《實作規格書》1.1 節；其餘情況一律不得以「配合新功能」為由修改既有腳本。迭代 6 與迭代 7 都沒有再動過任何一支——迭代 7 的解除綁定回應只多了兩個欄位，既有欄位一個都沒有動，因此既有斷言原封不動仍然成立。

完整的手動測試步驟另有[測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)：主手冊加迭代 3～31 四十五本分冊，**共 1593 個可勾選的測試項**（1028；主手冊 156 項；1005 迭代 17 時 1051 項、0930 定版時 894 項）。迭代 17 起項次改用兩個字母（`aa`）。 0919 以前那幾冊要人眼與實機的部分仍然成立（迭代 3 的總覽螢幕連續 4 小時與拔網路、迭代 6 輪播的四節手指確認、迭代 8 標 ⚠️ 的十一項、迭代 9 的三條畫面護欄）， 0926 之後的幾冊，**腳本驗不到、還沒走的**集中在這幾處：

- **[迭代 11 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-11/index.md)** 的 43 項，對應的實測已在開發機走過一輪（演練紀錄第 8 節）；**斷電重開後服務自己回來**只能在院內那台主機驗（Q-27）
- **[迭代 12 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-12/index.md)** 的 48 項：開發手機從下載頁安裝、釘住後退不出去、契約版本不合時平板上的提示列（§12.5～§12.7）——**要一支真的手機**
- **[迭代 13 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-13/index.md)** 的 47 項：實驗室上的真模型實測與繁中品質紀錄（§13.4），等實驗室連線（1201 以本機轉送接通過一次，只重寫了跑馬燈草稿，§13.4 還沒做）
- **[迭代 14 分冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-14/index.md)** 的 56 項：九項任務由第三者一個動作完成並錄影（`x39`，Q-31）、開發機＋開發手機走一次部署一輪（`x56`）
- **[迭代 15](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-15/index.md)～[17](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-17/index.md)** 共 126 項：模擬部署（`--profile simulation`）走一輪、第三次進院在院內跑探測工具；**長者看跑馬燈速度**（迭代 16 §16.10，做完之前院內的開關保持關閉）；簡易版草稿卡在護理站解析度下實際看過（`aa9`～`aa26`）；實驗室模型重寫隨版本帶入的草稿（`aa32`、`aa33`）
- **[迭代 14.1](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-14-1/index.md)～[14.5](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-14-5/index.md)** 共 95 項：真的平板掃佈建 QR code（`x72`～`x77`）、直式實機（Q-33）、14.3 的四種斷線情境在瀏覽器實際看一次（`x111`～`x128`）、14.4 一次送出九則求助在兩種尺寸下看一次（`x131`～`x139`）、14.5 在暗的透析室裡由醫護看一次白底（`x146`）與 10 吋實機（`x150`）

______________________________________________________________________

## 11. 迭代 3、4 接手的人值得知道的決定

**迭代 3**

- **遷移的驗收標準是「既有腳本一行不改就通過」**。日後動資料層（例如換資料庫、改連線設定）也應以此為準，不要為了讓腳本過而改腳本
- 修掉兩個既有問題：`useAsyncMessage` 每次渲染產生新函式，造成各頁無限重抓；連不上伺服器時誤清登入權杖，使總覽螢幕停在登入畫面無法自行恢復。後者在推播移除後會直接變成漏看通報
- 功能開關的「關閉時完全不出現」同時做在前後端。只做前端等於沒做，只做後端會讓使用者看到一堆按了就 404 的按鈕

**迭代 4**

- `AiGatewayService` 多了 `attempt()`：背景工作要拿到「被擋下／失敗」那一次呼叫的紀錄 id 寫回結果，不能只收到例外。HTTP 端點照舊用 `invoke()`，行為與迭代 3 相同
- 模擬供應者依 `purpose` 組出貼近該功能的範例，並有可設定的回應延遲，讓佇列與進度提示在開發時看得見。實際的推論伺服器不讀 `purpose`
- SOP 查詢是**字詞比對**，不是向量檢索。好處是不需要額外模型、結果可解釋；壞處是換個說法可能就查不到。真實 SOP（Q-17）到位、院內伺服器規格（Q-07）確定後再評估要不要換
- 暫定內容（衛教主題、題庫、回饋題目、偏離規則、事件範本、適足性公式）一律放 `packages/shared` 並標版本，不寫在資料庫種子，也不寫死在元件裡

**新增待確認事項**：Q-23（衛教主題與題庫）、Q-24（回饋題目與偏離判定）、Q-25（事件範本）、Q-26（適足性公式與輸入來源），全部為 D 級，已用暫定值實作。

______________________________________________________________________

## 12. 下一階段

> **1201 改寫本節開頭**：第三次（1029）、第四次（1109）、第五次（1116）進院都做完，1116 換上 `v0.5.0`、B 級、技術面全通；原本「第三次進院之前」那張表的事都做完或移進 ST 編號。院內主機現況與未完成事項的唯一真本是部署手冊《[院內主機現況與未完成事項](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-status/index.md)》（ST-xx），各迭代卡在哪個 Q 看實作規格書 4.18；本節只寫工程師接手要知道的順序。

### 首波試用之前（1201）

目標：首波試用真的開始——平板放到 `A`～`D` 開頭的那一床、指派首波病人、交接（1202 週報下週規劃）。

| 要做的事                                                                                                                                                                                                                                                                                                                                                                                                                                        | 在哪裡                                                                                                                            | 卡在誰                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 下一個 tag：帶進迭代 32.2、32.3、33～36.1 與 1201 重寫的跑馬燈草稿（遷移 34～37，都只做加法），照換版走一次                                                                                                                                                                                                                                                                                                                                     | 院內主機現況 ST-25；部署手冊《[本系統換版與退回](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-upgrade/index.md)》 | 開發端；跟再進院一起帶                                                       |
| 稽核 G2 與 1209 定的幾項排迭代：沒人接手的求助下機時留著（CARE-04）、緊急類求助一送出就提示按呼叫鈴（CARE-10）、低收縮壓「低 ≤ 高」（CARE-05）、院方數值界線可調（Q-43 第 4 題）、「任一款」含連點成畫（GAME-02）、麻將每桌彙總（GAME-O3）、臨時密碼一週期限、撤回同意時病人選原音去留（Q-41）。**1213 排成迭代 53～53.2**，另加 1213 逐題答的伺服器在線偵測、合併求助升級、自動下機兩道檢查、退出研究與整人刪除等；收案名單另排迭代 55（Q-45） | 實作規格書 4.53、4.55                                                                                                             | 無；53、53.1 於 1213 做完，53.2、55 於 1214 做完（55 預設關著，開啟等 Q-45） |
| 再進院當場交接與教學：交接紙、護理長與資訊室各做一次「啟停」與「斷電之後」、教學長三個指令                                                                                                                                                                                                                                                                                                                                                      | ST-05、ST-14、ST-19                                                                                                               | 日期醫師在跟護理長確認                                                       |
| 首波範圍、平板到床與 Wi-Fi 實測、指派病人、床位清單拿掉 `01`～`15`、護理長改管理者密碼、收平板 PIN                                                                                                                                                                                                                                                                                                                                              | ST-01、ST-02、ST-04、ST-06                                                                                                        | 醫師、護理長                                                                 |
| 院內重新開機實測；36.1 的 `always` 換版後才生效，管不到「沒人登入 Windows，Docker Desktop 不會起來」                                                                                                                                                                                                                                                                                                                                            | ST-09、ST-24；實作規格書 4.36.1                                                                                                   | 院方准、挑時段                                                               |
| 開發端的平板：實機驗病人端畫面、量平板麥克風收音（按住說話、床邊對話）                                                                                                                                                                                                                                                                                                                                                                          | 實作規格書 4.34、4.35；清冊 Q-33                                                                                                  | 醫師下次開會帶來；**拿到之前不排新迭代**                                     |
| 院內推論端點的位址與模型：~~院內若用思考型模型（`gpt-oss`），輸出上限會被思考吃光、回空白~~ **1201 迭代 37 修好**，思考型模型可以直接用；剩實際位址與常駐模型                                                                                                                                                                                                                                                                                   | 實作規格書 4.37；清冊 Q-07 第 6、9 題                                                                                             | 院方                                                                         |
| 按住說話混背景聲再量；照《[語音說明之七](https://94sh09sh19sh.github.io/hd-docs/latest/notes/emergency-voice-help-bedside-recording-script/index.md)》錄床邊對話；推論主機上的辨識服務                                                                                                                                                                                                                                                          | 實作規格書 4.34、4.35                                                                                                             | 開發端；辨識服務待院方                                                       |

迭代 28～36.1 的實作範圍在第 6 節；34、35 只完成開發機部分（等平板與院內辨識端點），對真實病人開啟高風險各項仍等 Q-02、Q-03、Q-40（第 7 節）。下面兩張表是排定當時的紀錄，裡面的迭代都已完成。

### 迭代 15～23（1005 第三次重排，1010 補 17.8 與 20～23）

| 迭代       | 主題                                                       | 可否立即開始                                                                                                                                                                                                                                           | 啟用前要等的外部答覆                                                                      |
| ---------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| ~~15~~     | ~~院方 API 介接與自動化（1005）~~                          | **實作完成（1005）**，模擬院方 API 上驗收通過                                                                                                                                                                                                          | 對真實資料啟用：第三次進院的探測（Q-09 第 9 題）、使用報備與連線（Q-35）                  |
| ~~16~~     | ~~病人端「本次透析」面板與跑馬燈（1005）~~                 | **實作完成（1005）**，模擬院方 API 上驗收與開發機截圖通過；跑馬燈速度待長者試看                                                                                                                                                                        | 無；實機待 Q-33，病人試看待 Q-31                                                          |
| ~~17~~     | ~~跑馬燈內容由 AI 生成、護理師核准（1005）~~               | **實作完成（1005）**，驗收通過；隨版本帶入的草稿 1201 已由實驗室模型重寫（13 則）                                                                                                                                                                      | 正式環境的 AI 需 Q-07；在那之前用隨版本帶入的草稿；核准權限 1007 已答（所有護理師，Q-28） |
| ~~17.8~~   | ~~護理紀錄補上線前的缺口、緊急回報的圖示（1010）~~         | **已完成（1010）**，腳本驗收通過                                                                                                                                                                                                                       | 無（Q-37 已結案）                                                                         |
| ~~18~~     | ~~規則引擎與三項高風險功能（原 7 → 11 → 15）~~             | **已完成（1010）**，合成資料驗收與開發機截圖通過；臨床端逐句讀輸出待做                                                                                                                                                                                 | 對真實病人啟用：法務書面確認（Q-02）＋臨床端門檻值（Q-03）                                |
| ~~18.1~~   | ~~書面確認閘門改放進系統管理、四條規則的建議門檻（1010）~~ | **已完成（1010）**，腳本驗收通過                                                                                                                                                                                                                       | 四條規則的門檻請醫師確認（1014 週報、Q-03）                                               |
| ~~19~~     | ~~管理儀表板、獎勵、對外揭露（原 8 → 12 → 16）~~           | **已完成（1010）**                                                                                                                                                                                                                                     | L3 啟用需護理部同意（Q-04）；指標定義（Q-20）與核准角色（Q-21）                           |
| ~~20~~     | ~~遊戲化之一：平板現有功能的遊戲化（1010）~~               | **已完成（1010）**，腳本驗收與開發機截圖通過                                                                                                                                                                                                           | 無；長者在床上看過（Q-31 第 8 題）、預設小撇步與回覆的措辭請護理部看過                    |
| ~~21~~     | ~~遊戲化之二：透析小花園、送花、匿名彙總（1010）~~         | **已完成（1010）**，腳本驗收與開發機截圖通過                                                                                                                                                                                                           | 無；長者看插畫（Q-31 第 8 題）、台灣百合收不收請護理部看                                  |
| ~~22～23~~ | ~~遊戲化之三、之四（1010）：麻將連連看、記憶相簿~~         | **已完成（1011）**；23 切成三次子迭代（《[迭代 23 的三次子迭代](https://94sh09sh19sh.github.io/hd-docs/latest/notes/iteration-23-split/index.md)》），23.1 子文件、60 張的資料、圖卡產生器與第一批 30 張圖、23.2 第二批 30 張圖、23.3 程式 1011 都完成 | 無；開給病人前要長者實際玩過（Q-31 第 8 題）                                              |

迭代 15 的第一項是院方 API 探測工具，要趕在第三次進院前完成（實作規格書 4.19）——**1005 已完成**，指令在部署手冊《從零部署本系統》V-30a；迭代 16、17 都不擋第三次進院。三個迭代的實作位置見 6「迭代 15」～「迭代 17」。

~~迭代 18 與其他迭代沒有相依，外部答覆若提早到齊可隨時往前插隊。~~ 迭代 18 與 18.1 已於 1010 完成，對真實病人啟用仍等 Q-02、Q-03。**1028 迭代 31 加第四項**（連點成畫常模對照，FR-N21）：同一套評估器、版本、閘門與檢視，常模表另開 `rule_version_norm_strata`；真實病人在查表當下再核一次出處與常模表；對真實病人啟用另等 Q-40 第 1、3 題（第 6 節「迭代 31」）。 ~~迭代 19 的成效指標會吃迭代 6 產生的 `carousel_view_events`（迭代 16 起改記跑馬燈每一則的播放），但那張表刻意不含個人層級資料，因此它只回答得了「哪一類內容有人看」這種問題。~~ 迭代 19 已於 1010 完成：九個成效指標讀的是求助、護理紀錄、衛教完成、症狀問卷的時間戳，**沒有用到播放紀錄**（它只回答得了「哪一類內容有人看」，不是成效）。

**1010 的順序**（實作規格書 4.0.5）：17.8 → 18 → 19 → 20～23；~~**做到 21**，下一個是 22（麻將連連看：牌面先用 FluffyStuff 的 CC0 牌面，「萬」字與紅中改深棕）。~~ **1011 全部做完**。**這一次沒有改號**：排在 18 前面的只有小迭代 17.8。 17.8 的兩個技術重點：院內以 `http://<IP>` 開護理端，不是安全來源，**複製要退回 `document.execCommand('copy')`**；護理紀錄的預設版位改主列，但既有環境的版位存在資料表、不會被預設值覆蓋，要一次性的資料遷移。院方建議的血壓正常區間判斷不做（SRS FR-P11 補充說明），程式不動。

**接手時最容易搞混的一件事**：迭代編號重排過三次（0919、0926、1005）。 0916 以前的紀錄裡「迭代 7」、0923 以前的「迭代 11」、1005 以前的「迭代 15」指的都是規則引擎；0923 週報寫的「迭代 11、12 依原排程開始」也是既成紀錄。 **那些舊紀錄不回頭改寫**，對帳時看實作規格書 4.0.1、4.0.3、4.0.4 的對照表。

### 迭代 24～27（1015、1017 排定；1018 四個都完成）

| 迭代 | 主題                                                                                                                             | 可否立即開始                                                                                      | 啟用前要等的外部答覆                                                                                       |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 24   | 遊戲化之五：花園與相簿的擴充（1015）——種子袋、小訪客、兩個圖鑑照分類排、花 36 種、圖卡 120 張；切成四次子迭代（實作規格書 4.24） | **1018 完成**（四次子迭代，見第 6 節「迭代 24」）；長者在床上看新的內容待做                       | 無；新內容開給病人前請社工、護理部、長者看過（Q-31 第 9 題）                                               |
| 25   | 緊急通報：頂端橫幅、床邊前速覽、護理紀錄連動（1015）；切成三次子迭代（4.25）                                                     | 可以，從 25.1 開始；25.1 很小，可以插在 24 前面                                                   | 無；速覽多讀的院方欄位，真實格式等第三次進院的探測（Q-09 第 9 題）                                         |
| 26   | 管理儀表板、獎勵制度與對外揭露的更新與修正（1017）；切成三次子迭代（4.26）                                                       | **1018 完成**（三次子迭代，見第 6 節「迭代 26」）；護理長看圖、護理師實際接一次手待做             | 不擋實作；獎勵制度開關開給護理師前要護理部同意試行，定義與權重、未指名比例的門檻（Q-20），核准角色（Q-21） |
| 27   | 病人平板固定橫放：外殼鎖橫向、拿掉直放排法、麻將放寬（1014 定、1017 排）（4.27）                                                 | **1018 完成**（見第 6 節「迭代 27」）；外殼原本就鎖橫向、不改版；平板實際轉一次、長者看 4×12 待做 | 無；實機待 Q-33 的型號                                                                                     |

**順序**：四個迭代彼此只有 26 依賴 25；~~**27 最好排在第三次進院帶去的 tag 之前**——院內還沒佈建任何平板，那時裝的就是鎖橫向的外殼，不必逐台重裝（部署規範 DEP-20）。~~ 1018：外殼原本就鎖橫向，27 沒有改外殼，與第三次進院無關。測試分冊的項次 24 用 `ah`、25 用 `ai`、26 用 `aj`、27 用 `ak`。

______________________________________________________________________

## 13. 每次動工前的自我檢查

摘自《實作規格書》第 5 章與《資料庫使用規範》第 16 條：

- 新增的資料表／欄位是否已對照 SRS 與稽核軌跡欄位需求
- 有沒有前端程式碼企圖直接碰資料庫檔案
- 存取控制是否寫在後端應用層（不依賴檔案權限或前端隱藏）
- 是否在業務邏輯中直接寫 SQL 或 SQLite 方言
- 新增的臨床數值欄位是否誤用浮點數
- 是否新增了第二個會寫入資料庫的常駐行程
- 是否有任何相依指向院外網域（跑 `npm run check:egress`）
- 呼叫語言模型是否一律經 `AiGatewayService`
- 是否在資料庫交易內等待模型回應
- 本次功能是否觸及有條件納入的項次；若是，功能開關是否預設關閉、前後端是否都擋
- 測試資料是否為虛構合成資料
- MDM 呼叫是否皆透過 `MdmProviderPort`
- schema 是否維持相容約束（無 enum、無 JSON 欄位、單一級聯路徑）
- 新畫面有沒有掛上導覽版位（`@RequireNavItem()`），還是又多了一個關不掉的功能
- 新增的選項或題目是不是寫進資料表，而不是又回到程式常數（跑 `npm run check:ui`）
- 護理長會想調的數字，有沒有放在只有工程師動得到的地方（`.env` 而非營運參數）
- 簡易版要做的事，是不是只呼叫專業版原有的端點；真的要加端點，是不是只做加法（`npm run verify:iteration14`）
- 用到的圖示有沒有在介面設計基準 4.6 登記、由 `sync-icons.mjs` 產生，而不是從套件或 CDN 直接引入
- 動了 `docker-compose.yml`、`Dockerfile` 或 `deploy/hospital.env.example`，有沒有回頭核對部署手冊《從零部署本系統之一》《從零部署本系統》與兩本 `.env` 子手冊（《`.env` 怎麼填》與之一）（`npm run check:container`）
- 動了外殼契約，有沒有三處一起改：契約文件、`kiosk-shell.ts`、`shell.pin`（`npm run verify:iteration12`）
- 院方 API 判斷得出來的事，有沒有又要求護理師操作（SRS FR-S15）；同步要寫的東西，是不是走護理師操作時同一支服務
- 病人端面板有沒有出現判讀：警戒線、正常範圍、紅色、預測（`npm run check:ui:design`）
- 送進 AI 的東西有沒有任何病人資料；病人端看得到的 AI 產出，是不是一定先經護理師核准

______________________________________________________________________

## 版本歷程

| 定版                                                                            | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1230](https://94sh09sh19sh.github.io/hd-docs/1230/reports/progress-technical/) | 2026-12-30 | 迭代 54A 補 1228 第六次進院後 54B 不再被擋、現場腳本要守 DEP-49                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/reports/progress-technical/) | 2026-12-23 | 首波試用之前那一列改成 G2 已排成迭代 53～53.2、收案名單排迭代 55；報告日期 1213、版本改到迭代 53 完成（260 條路由、112 張表、遷移 48、190 種稽核動作、55 個營運參數）；第 4 節補新欄位與遷移，規模表加迭代 53 一欄，第 6 節加迭代 53，第 12 節 G2 那一列標 53 做完；版本改到迭代 53.1 完成（262 條路由、114 張表、遷移 50、191 種稽核動作）；第 4 節加兩張表與一欄，第 6 節加迭代 53.1，規模表加一欄，第 12 節 G2 那一列標 53、53.1 做完；版本改到迭代 53.2 完成（267 條路由、117 張表、遷移 51、196 種稽核動作、33 個權限碼）；第 4 節加三張表，第 6 節加迭代 53.2，規模表加一欄，第 12 節 G2 那一列標 53.2 做完；版本改到迭代 54A 完成（規模不變）；第 6 節加迭代 54A；版本改到迭代 55 完成（269 條路由、117 張表、遷移 52、198 種稽核動作、34 個權限碼、57 個營運參數）；第 6 節加迭代 55，規模表加一欄，遷移清單補 53.2 漏列的一支 |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/reports/progress-technical/) | 2026-12-09 | 版本改到迭代 50 完成（含 49、51、52；259 條路由、112 張表、遷移 47、184 種稽核動作、32 個權限碼、9 種角色）；第 6 節加迭代 42.1（脫水量界線改 15000 mL，人工輸入一起改）與 43～52（稽核批次 C～F、G1、G3～G8：一鍵回歸與 DTO 綁 shared 型別、登入暫停與閒置登出、資料正確性、效能與可維護性、平板與護理端、伺服器與容器、AI 內容與指標、測試與工具、帳號停用與重設、護理端改加密傳輸），規模表與遷移清單跟著改；第 8 節加迭代 46、47 的效能實測（模擬負載下求助送出 p95 3,087 → 51 ms、主包縮小）；第 9 節第 1 項重複病歷號回 500 由迭代 43 解除；第 12 節加稽核 G2 與 1209 定的待排事項（下機時留著沒人接手的求助、緊急類一送出就提示按呼叫鈴、院方數值界線可調、撤回同意時病人選原音去留等）                                                                                                                                         |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/reports/progress-technical/) | 2026-12-02 | 版本改到迭代 42 完成（248 條路由、遷移 38、175 種稽核動作、52 個營運參數）；第 6 節加迭代 36、36.1、37～42，規模表與遷移清單跟著改；第 9 節第 7、8 項解除；第 12 節 1201 改寫成「首波試用之前」：下一個 tag 換版、再進院交接與教學、首波範圍與平板到床、院內重新開機實測，院內思考型模型回空白已由迭代 37 修好                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| [1125](https://94sh09sh19sh.github.io/hd-docs/1125/reports/progress-technical/) | 2026-11-25 | 版本改到迭代 35 開發機部分（遷移 36）；第 6 節加迭代 32.2、32.3、33～35，規模表、遷移清單與分類表跟著改；加 1125 按住說話實驗室實測                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/reports/progress-technical/) | 2026-11-18 | 版本改到迭代 32.1（遷移 33）；第 6 節加迭代 32.1：提示時段預設 8～23 時、分班界線拆成療程與工作量兩套；部署手冊 1117 重寫、1118 拆檔，舊冊號的稱呼與連結改指到內容現在所在的那一份                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| [1111](https://94sh09sh19sh.github.io/hd-docs/1111/reports/progress-technical/) | 2026-11-11 | 第三次、第四次進院；院方 API 改讀檔；迭代 30.4、30.5、32 完成；檢驗資料先不讀                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [1028](https://94sh09sh19sh.github.io/hd-docs/1028/reports/progress-technical/) | 2026-10-28 | 對到迭代 31：迭代 27.1～31 的完成範圍與規模（226 條路由、101 張表、159 種稽核動作、25 個功能開關）；第 10 節 1028 全量回歸的結果；Q-38 題數                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| [1021](https://94sh09sh19sh.github.io/hd-docs/1021/reports/progress-technical/) | 2026-10-21 | 對到迭代 27：迭代 24～27 的完成範圍與規模（221 條路由、97 張表）；第 6 節迭代 1～23 收進子文件之一；第 4 節表數與遷移清單照實際重數                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| [1014](https://94sh09sh19sh.github.io/hd-docs/1014/reports/progress-technical/) | 2026-10-14 | 對到迭代 23：規則引擎與書面確認閘門、對外報表與展示環境、遊戲化四款的模組與離線補送、病人詳細資訊與社工醫師唯讀帳號；1014 正式版病人平板固定橫放                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| [1007](https://94sh09sh19sh.github.io/hd-docs/1007/reports/progress-technical/) | 2026-10-07 | 改寫到迭代 17.7：迭代 15～17 的架構、資料表與端點；17.1～17.7 工程上要知道的事（每一次一張表）；資料表 59 張、遷移 14 個；驗收腳本清單補到 `verify:iteration17-7`；開放議題與下次進院清單更新                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [0930](https://94sh09sh19sh.github.io/hd-docs/0930/reports/progress-technical/) | 2026-09-30 | 改寫到迭代 14.5：迭代 11～14 與 14.1～14.5 的實作、規模表、驗收腳本清單與手動測試 894 項；已知問題第 6 項改為平板型號未定（尺寸 0930 已確定）；Q-27、Q-32 的 0930 答覆                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [0923](https://94sh09sh19sh.github.io/hd-docs/0923/reports/progress-technical/) | 2026-09-23 | 補上迭代 7～10：部署前的缺陷修正與資料保護、兩端介面重新設計、導覽版位與內容資料化、離線安裝包與平板佈建。規模表加一欄（資料表 40 → 54、營運參數 12 → 20），共用常數那一節改寫——附錄 C 的內容搬進資料表之後，那幾份常數只剩「把舊版補寫成第 1 版」一個用途                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [0916](https://94sh09sh19sh.github.io/hd-docs/0916/reports/progress-technical/) | 2026-09-16 | 改寫到迭代 6：封閉網路化、AI 輔助與護理記錄、求助處理與班表、閒置輪播與檔案匯入；資料庫改為 SQLite、推播改為院內 SSE 與常駐總覽螢幕，並換上重繪的架構圖                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [0909](https://94sh09sh19sh.github.io/hd-docs/0909/reports/progress-technical/) | 2026-09-09 | 首次定版                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
