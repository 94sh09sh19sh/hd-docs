# 全專案稽核與修正規劃之五之二：績效指標與遊戲化（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之五：AI、績效與遊戲化](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `GAME`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/GAME.md`。

______________________________________________________________________

## 摘要

- 共 14 則：重大 0、高 0、中 7、低 7；另有最佳化機會 3 則
- 類別：BUG 11、漏洞 2、效能 1
- 沒有重大或高的發現；中的各則見總表
- 這一包沒有送獨立查證的發現，全部是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 2 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 讀完：`apps/api/src/modules/performance/` 全部 8 檔（metric-calc、metrics.service、rewards.service、external-reports.service、staffing.service、performance.controller、performance.module、dto）。
- 讀完：`modules/gamification`（service、controllers）、`modules/garden`（service、controllers）、`modules/album`（service、controllers）、`modules/connect-dots`（service、controllers）、`modules/mahjong`（service、controllers）；各 module.ts 只看了 performance.module（排程在裡面），其餘 module.ts 只有註冊，未逐行讀。
- 讀完：`packages/shared/src/` 的 performance.ts、gamification.ts、garden.ts、mahjong.ts、connect-dots.ts、connect-dots-trend.ts；album.ts 讀了第 290 行起的執行邏輯（前段是 60 張圖卡的種子資料，未逐行讀）。
- 追呼叫路徑時讀的 repository：performance.repository（第 100～900 行）、garden.repository（第 60～240 行）、album／mahjong／connect-dots repository 的相關方法、carousel-item.repository 的核准與退回、feature-flags.service 的 `enabledSince`、binding.service 的到期掃描、schema.prisma 的相關模型。
- 美術資料：garden-art\*.ts、connect-dots-pictures.ts 沒有逐行讀；確認插畫是函式、用到才算，整個 `@hd/shared` 載入約 70ms，沒有效能問題。各級點數的圖都有（8、12、16、20 點各 3 張，25 點 8 張），`connectDotsPictureFor` 不會拿到空陣列。
- 以已建好的 CJS 量測（唯讀）：4×12 麻將發牌中位數 2.9ms、最壞 10ms；連點成畫隨機版面中位數 1.1ms。交易裡算牌面不會卡住寫入。
- 沒讀：gamification.repository 全文（只看圖譜）、病人端與護理端畫面、`patient-detail` 的麻將狀態評估彙整（範圍外，只讀了連點成畫門檻那一段）。

## 發現總表

| 編號    | 類別 | 嚴重度 | 信心   | 查證 | 工作量 | 一句話                                                                  |
| ------- | ---- | ------ | ------ | ---- | ------ | ----------------------------------------------------------------------- |
| GAME-01 | 效能 | 中     | 很可能 | —    | 小     | 成效儀表板用 Prisma `distinct` 撈遊戲紀錄，長期間時在記憶體去重上百萬列 |
| GAME-02 | BUG  | 中     | 已確認 | —    | 中     | 遊戲使用率的分母不看開關，任一款不含連點成畫                            |
| GAME-03 | BUG  | 中     | 很可能 | —    | 中     | 退回產生失敗或產生中的跑馬燈被算成 AI 退回與計分事件                    |
| GAME-04 | BUG  | 中     | 已確認 | —    | 小     | 兩位護理師認領同一筆未指名事件都能被接受                                |
| GAME-05 | BUG  | 中     | 很可能 | —    | 小     | 新期間與已結算的計分期重疊時再計一次分                                  |
| GAME-06 | BUG  | 中     | 很可能 | —    | 中     | 連點成畫標準版的施測時點混用兩個時鐘                                    |
| GAME-07 | BUG  | 中     | 很可能 | —    | 小～中 | 計分期間的起點跟著開關最後一次切換移動                                  |
| GAME-08 | BUG  | 低     | 很可能 | —    | 中     | 過去的療程事後被取消，花園的療程次數倒退                                |
| GAME-09 | BUG  | 低     | 已確認 | —    | 小     | 日期檢查接受不存在的日子                                                |
| GAME-10 | 漏洞 | 低     | 已確認 | —    | 中     | 對外報表的推算防護範圍                                                  |
| GAME-11 | 漏洞 | 低     | 已確認 | —    | 小     | 對外報表 CSV 的公式防護與欄位檢查                                       |
| GAME-12 | BUG  | 低     | 已確認 | —    | 小     | 圖 4 第一週少算跨期間的結案                                             |
| GAME-13 | BUG  | 低     | 已確認 | —    | 小     | 相簿「答對了沒」用目前版本的答案判                                      |
| GAME-14 | BUG  | 低     | 已確認 | —    | 小     | 送花重送時回「沒有送出」                                                |

## 發現明細

### GAME-01 成效儀表板用 Prisma `distinct` 撈遊戲紀錄，長期間時在記憶體去重上百萬列

- 類別：效能
- 嚴重度：中
- 信心：很可能（Prisma 6 的 `distinct` 在 SQLite 是先 SELECT 全部列、在查詢引擎記憶體去重，這是官方文件寫明的行為；列數是估算）
- 位置：`apps/api/src/repositories/performance.repository.ts:230`（sessionActivity）、`:245`～`:256`；`apps/api/src/modules/performance/metrics.service.ts:299`（上一期再撈一次）、`:804`
- 現況：`gameEvent.findMany({ where: { treatmentSession: { scheduledDate }, gameCode }, select: { treatmentSessionId }, distinct: ['treatmentSessionId'] })`，album_responses、symptom_reports、quiz_attempts 同樣；feedbackResponse 連 distinct 都沒有。
- 問題與觸發情境：game_events 是麻將每一對、每一次點錯、花園每一步各一列。估 50 位病人、每週 3 次、每次幾十步，一年約 50 萬～100 萬列。管理層把期間拉到 366 天（`DASHBOARD_MAX_RANGE_DAYS`）看成效或簡報：`loadInputs` 撈一次，遊戲對照的 `loadSessionInputs` 再撈前一年一次，一個請求在記憶體物化兩百萬列只為了得到幾千個療程 ID。對外報表依月份分組一年期也走同一條。
- 影響：醫院管理層開成效與簡報頁變慢（數秒）、主機記憶體尖峰；同一台主機跑臨床服務。資料越累積越慢，沒有清理。
- 建議修法：改成 `groupBy({ by: ['treatmentSessionId'], where })`（SQL GROUP BY）或 `$queryRaw` 的 `SELECT DISTINCT`；feedbackResponse 同樣。只動 `performance.repository.ts` 的 `sessionActivity`，工作量小。注意 `groupBy` 回傳形狀不同，`ids()` 要跟著改。
- 驗證方式：產生 50 萬列假的 game_events，量 `GET /performance/effectiveness?from=...&to=...`（366 天）前後的回應時間與 RSS；擴充 verify-iteration26 系列確認數字不變。
- **修正（1205，迭代 46）**：成效儀表板的 `distinct` 全改 `groupBy`（症狀、回饋、測驗、花園、麻將、相簿），衛教完成改查「有完成紀錄的平板綁定」。驗收（`verify-iteration46-G`）：一年期間（9,386 次療程、23.6 萬列遊戲紀錄）成效儀表板改前改後逐欄完全相同。效益有限：單支查詢獨立量三次，`distinct` 214～223 毫秒對 `groupBy` 159～232 毫秒，差別不顯著，整頁查詢數仍是 43 次；改法的好處是不把期間內全部逐步紀錄回給查詢引擎。從療程側 `EXISTS` 的寫法試過，一年期間跑超過數分鐘，不採用。細節在實作規格書 4.46

### GAME-02 遊戲使用率的分母不看開關，任一款不含連點成畫

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/performance/metric-calc.ts:411`、`:481`～`:484`；`packages/shared/src/performance.ts:378`～`:388`；`apps/api/src/modules/performance/metrics.service.ts:293`～`:307`；`apps/api/src/repositories/performance.repository.ts:230`
- 現況：`ratio(sessionsWith(inputs.activity.mahjong), tabletCount)`，分母是期間內所有有配平板的療程；`anyGame` 只合併花園、麻將、相簿；`GAME_ANY_PERCENT.requiresAnyFlag` 也只列這三個開關。
- 問題與觸發情境：規畫文件 `docs/notes/management-rewards-disclosure-update.md:208`「圖 6：分母是有配平板、而且那款遊戲開著的療程」（data 子文件第 60 行同）。實作規格 4-26 寫的分母沒有這個條件，兩份不一致。情境一：10/15 開啟麻將，看 10/1～10/31，分母含 10/1～10/14 根本不能玩的療程，使用率少一半。情境二：圖 6 的上一期（9 月）麻將整段關著，回 0.0% 而不是「沒有資料」，啞鈴圖顯示「從 0 長到 x%」。情境三：只玩連點成畫的療程，在「有玩任一款遊戲」裡算沒玩；只開連點成畫時整個遊戲區塊不出現。
- 影響：遊戲化成效（平板使用意願）是研究與管理判斷依據，每一款上線的那一期都會失真。
- 建議修法：先請文件負責人定案哪一份為準；若照規畫文件，需要開關的歷史（目前 feature_flags 只有 `changedAt`，要從稽核軌跡或新增變更表取開關的開啟區間），分母只取那款開著期間的療程，上一期整段關著時回 null；任一款加上 CONNECT_DOTS（sessionActivity 加 connect_dots_boards），或在定義說明寫明不含。工作量中。
- 驗證方式：在期間中段開啟麻將，確認分母只含開啟後的療程；上一期關著時圖 6 顯示「沒有資料」。
- **修正（1205，迭代 49）**：照規畫文件圖 6 的定義（分母是有配平板、而且那款遊戲開著的療程）修：功能開關的開關歷史取稽核軌跡，療程時段與開著的時段有交集才進分母，那次療程真的玩過也算開著；任一款＝三款至少一款開著；上一期整段關著時圖 6 顯示「沒有資料」。連點成畫照迭代 29 判斷⑦不進儀表板，只把四條遊戲指標的定義說明寫明「那款開著」「不含連點成畫」。**數字會變**：驗收資料（麻將期間中開、關、再開）麻將使用率本期 25.0%（31/124）→ 50.8%（31/61），上一期 0.0% → 沒有資料；整段開著的小花園、任一款前後相同。只有期間內某款關過的那幾期會變；**已核准的對外報表與每日快照不變**，之後新產生的才照新定義。待決定：連點成畫要不要算進「任一款」。驗收：`verify-iteration49-M`。細節在實作規格書 4.49
- **1209 使用者定**：連點成畫算進「任一款」（推翻迭代 29 判斷⑦裡「不進儀表板」對「任一款」的部分），「任一款」改四款至少一款開著；已核准報表與每日快照照舊不變。排進 G2，還沒做
- **1213**：排成迭代 53.1（實作規格書 4.53.1 第 1 列），還沒做

### GAME-03 退回產生失敗或產生中的跑馬燈被算成 AI 退回與計分事件

- 類別：BUG
- 嚴重度：中
- 信心：很可能（repository 與指標路徑已讀；carousel service 是否把 FAILED 交給 `reject` 依程式註解「迭代 39：產生失敗的也收得掉」判斷，未讀 carousel.service）
- 位置：`apps/api/src/repositories/carousel-item.repository.ts:185`～`:196`；`apps/api/src/repositories/performance.repository.ts:350`～`:353`（AI 內容退回）、`:721`～`:730`（計分事件）
- 現況：`reject` 接受 PENDING、GENERATING、FAILED 三種狀態，一律改成 REJECTED。指標與計分只看 `source = AI_GENERATED、approvalStatus = REJECTED、updatedAt 在期間內`。
- 問題與觸發情境：AI 閘道斷線一晚，20 則「你知道嗎」產生失敗；隔天護理師把 20 則失敗的收掉 → `AI_CONTENT_REJECTED_COUNT` 多 20、`AI_CONTENT_REJECT_PERCENT` 暴增（定義是「退回率高代表 AI 寫得不合用」，其實是沒寫出來），每一則還產生一筆「審閱一則跑馬燈內容：退回」的計分事件（RW-CAR-01），有指名就計分。取消產生中的那一則同樣。
- 影響：AI 成效指標失真；獎勵制度對沒有審閱內容的操作計分。
- 建議修法：退回時記下退回前的狀態（新增欄位如 `rejectedFrom` 或 `reviewedAt`，只在 PENDING → REJECTED 時寫），指標與 `rewardEvents` 只認 PENDING 退回的那幾列；或 FAILED／GENERATING 改成另一個狀態（例如 DISCARDED）。動 carousel-item.repository、performance.repository，可能要 migration，工作量中。
- 驗證方式：建一則 FAILED 再收掉，確認成效的 AI 退回數與自我檢視的計分事件都不增加。
- **修正（1204，迭代 45）**：跑馬燈加退回時間 `rejected_at`，只有待核准改退回才寫；成效的 AI 退回數與計分事件改認退回時間，收起產生失敗或產生中的不再算。遷移把既有有標題有內容的退回列補上時間。細節在實作規格書 4.45

### GAME-04 兩位護理師認領同一筆未指名事件都能被接受

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/performance/rewards.service.ts:413`～`:427`（申請時只看已接受的）、`:455`～`:485`（核示不檢查）；`apps/api/src/repositories/performance.repository.ts:765`～`:771`
- 現況：`fileDispute` 只在送出時檢查 `acceptedClaims` 有沒有這一筆、以及「自己」有沒有處理中的申請；`decideDispute` 接受時不再檢查；`acceptedClaims` 用 `new Map(rows...)`，同一個鍵後面的蓋掉前面的。
- 問題與觸發情境：A、B 兩人都認領同一筆未指名的求助處置紀錄（兩件都 OPEN）。護理長先接受 A：計分期已結算時 A 重算、得到這一筆的點數。再接受 B：Map 裡這一筆變成 B（findMany 未排序，通常照插入順序），B 重算也得到這一筆；A 的計分列沒有重算，仍含這一筆 → 同一件事兩個人各得一次分。若 Map 剛好留 A，B 的申請顯示「已接受」卻沒有點數。
- 影響：獎勵計分錯誤、更正申請結果與點數對不起來；觀察期結束後才看得出。
- 建議修法：`decideDispute` 接受 MISSING_EVENT 時，在同一個交易裡查這一筆是否已有 ACCEPTED 的認領，有就回 409；同時把同一筆其他 OPEN 的認領一併標為不接受或提示護理長。資料庫可加部分唯一索引（periodId、eventSource、eventId、status＝ACCEPTED、kind＝MISSING_EVENT）。工作量小。
- 驗證方式：兩個帳號認領同一筆，接受第一件後接受第二件要被擋下；擴充獎勵制度的驗收腳本。
- **修正（1204，迭代 45）**：核示改互動式交易：先條件式更新（只改還在處理中的申請）拿寫入鎖，接受認領時再查同一筆有沒有別件已接受（有就整個退回、回 409），同一筆其他處理中的認領一併標不接受並附說明。兩件同時核准只有一件成功。細節在實作規格書 4.45

### GAME-05 新期間與已結算的計分期重疊時再計一次分

- 類別：BUG
- 嚴重度：中
- 信心：很可能（程式已確認；SRS FR-M09 與實作規格沒有寫重疊規則，可能是沒想到而非刻意）
- 位置：`apps/api/src/repositories/performance.repository.ts:601`～`:605`；`apps/api/src/modules/performance/rewards.service.ts:264`～`:266`、`:300`～`:307`
- 現況：`overlappingOpenPeriod` 只找 `status: OPEN` 的期間。
- 問題與觸發情境：10/1～10/31 計分期已結算；護理長再開「第四季」10/1～12/31 計分期 → 結算時 `countedEvents` 重撈 10 月的事件，10 月每一筆再寫一次計分。或者只是起訖打錯（11/1 打成 10/25）。
- 影響：同一件事在兩期都有點數；若點數用於考核或獎金，金額重複。
- 建議修法：計分期與任何已結算的計分期重疊一律擋下（觀察期要不要放行請護理部定）；改 `overlappingOpenPeriod` 的條件或新增一支查詢。工作量小。
- 驗證方式：結算一期後建立重疊的計分期要回 409。
- **修正（1204，迭代 45）**：建立計分期時與已結算、已計分的期間重疊回 409，並指出是哪一期；觀察期照舊放行（不計分，不會重複計分），要不要也擋待護理部定。細節在實作規格書 4.45
- **1213 使用者定**：觀察期與已計分的期間重疊照舊放行，建立時提醒與哪一期重疊。排成迭代 53.1（實作規格書 4.53.1 第 2 列），還沒做

### GAME-06 連點成畫標準版的施測時點混用兩個時鐘

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/api/src/modules/connect-dots/connect-dots.service.ts:143`～`:156`（第幾分鐘、時窗核對）、`:209`～`:210`（間隔）、`:320`～`:323`（時鐘偏差改用伺服器時間）
- 現況：`minute = floor((at − treatmentSession.startedAt) / 60000)`：`at` 是平板時間（偏差 2 天內照用），`startedAt` 是伺服器時間；偏差超過 2 天時 `at` 一律換成伺服器收到的時間 `now`。
- 問題與觸發情境：一、平板時鐘快 40 分鐘（院內網路連不到 NTP 時常見）：第 20 分鐘開始的那一盤被核成第 60 分鐘、記成 STANDARD，`sessionMinute` 也記錯，違反「固定時窗、每月施測時點才比得起來」。二、平板時鐘跑掉超過 2 天又斷線，一盤 25 下排隊後一次補送：每一下都拿到同一個 `now`，間隔全是 0、`completionMs` 約 0、不算中斷 → 這一盤是「點完、沒中斷」的標準版，進入自己的基準；`evaluateConnectDotsTrends` 會寫出「點完用了 0.0 秒，比自己前 3 次的中位數少 100%」並標「達設定幅度」。
- 影響：FR-N20 的「跟自己比」與研究資料（施測時點、完成時間）失真；護理端看到的是錯的事實陳述。
- 建議修法：每次送事件時帶平板「現在」，伺服器算出這一批的時鐘偏差，把 `at` 換算成伺服器時間後再算第幾分鐘；偏差超過門檻時不要逐筆換成 `now`，而是整批套同一個偏差，或把那一盤標為「時間不可信」不列入基準（connect_dots_boards 加旗標）。動 connect-dots.service、DTO、病人端送事件的地方，工作量中。
- 驗證方式：用假時鐘的平板（快 40 分鐘、慢 3 天）各跑一盤標準版，檢查 `session_minute`、`completion_ms` 與趨勢陳述。
- **修正（1205，迭代 49）**：病人端送連點成畫事件時多帶送出那一刻的時間，伺服器比出這一批的時鐘偏差（超過 5 秒才換算）整批減掉，兩下間隔不變。舊版平板沒帶：時間都在兩天內照用；有一步超過兩天就整批套同一個偏差、間隔照平板的，並把這一批標成不可信——開始的那一盤不記第幾分鐘、不當標準模式，標準模式之後碰到改記成遊戲模式（常模對照只讀標準模式）。沒加欄位、沒遷移。驗收（`verify-iteration49-M`）：快 40 分鐘的平板第幾分鐘 59 → 19；慢 3 天補送的一批間隔 0、0 → 1000、1500 毫秒。細節在實作規格書 4.49

### GAME-07 計分期間的起點跟著開關最後一次切換移動

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/api/src/modules/performance/rewards.service.ts:599`～`:602`、`:563`～`:570`、`:475`～`:484`；`apps/api/src/modules/feature-flags/feature-flags.service.ts:156`～`:160`
- 現況：`periodRange` 把起點換成 `enabledSince(REWARD_PROGRAM)`，而 `enabledSince` 回的是開關那一列的 `changedAt`（最後一次切換），每次查詢當下才取。
- 問題與觸發情境：11/1～11/30 計分期進行中，11/20 系統管理者把「獎勵制度」關掉又開啟（誤按或維運）→ `changedAt` 變 11/20，11/30 結算時只算 11/20 之後的事件，11/1～11/19 全部不見；自我檢視、未指名比例、更正申請重算也一起變。
- 影響：已發生的計分事件被默默排除，護理師的點數少算。
- 建議修法：建立期間時把「起算時間」寫進 reward_periods（新欄位），之後一律用那一欄；或記錄開關第一次開啟的時間，不用最後一次切換。工作量小～中（要 migration）。
- 驗證方式：建立期間後切換開關，結算的事件數不變。
- **修正（1204，迭代 45）**：計分期建立時把「獎勵制度」開啟時間寫進新欄位 `count_from`，期間範圍只看它，不再每次查開關最後一次切換的時間。進行中把開關關掉的那段時間要不要排除，待護理部定。細節在實作規格書 4.45
- **1213 使用者定**：獎勵制度關著的時段不計分（開關歷史取稽核軌跡），已結算的期間不重算。排成迭代 53.1（實作規格書 4.53.1 第 3 列），還沒做

### GAME-08 過去的療程事後被取消，花園的療程次數倒退

- 類別：BUG
- 嚴重度：低
- 信心：很可能（取決於院方同步是否會把過去的療程改成取消）
- 位置：`apps/api/src/repositories/garden.repository.ts:75`～`:88`；`packages/shared/src/garden.ts:638`～`:651`、`:732`～`:737`、`:781`
- 現況：`ordinal` 是「到這一次為止、沒取消的療程數」，每次當場算；`advanceGarden` 碰到比快照小的次數什麼都不做，澆水、種子袋、小訪客都用 `ordinal` 判斷是不是同一次療程。
- 問題與觸發情境：病人在第 k 次療程玩過（快照 ordinal＝k、watered＝k、sown.ordinal＝k）。之後院方把上週一筆重複建立的療程改成取消，下一次療程算出來 ordinal 還是 k → 花園不長、澆水回「這次澆過了」、種子袋顯示「這次的種子種完了」、小訪客不來，整整一次療程。
- 影響：病人端體驗錯誤一次療程，不影響資料安全。
- 建議修法：快照另記「上一次是哪一次療程」（排班日期＋班別的雜湊，不放資料表編號），次數只拿來算成長；或 ordinal 取 max(快照 ordinal＋1, 當場算)，前提是確認換了療程。工作量中。
- 驗證方式：建三次療程、玩第二次，取消第一次，第三次要能澆水與種植。
- **修正（1205，迭代 49）**：花園的「第幾次療程」取「當場數的」與「存檔的次數＋這一次還沒碰過花園就加 1」較大者，以前的療程被取消也不倒退；沒改快照格式、沒遷移，只有以前的療程被取消時與原本不同。驗收（`verify-iteration49-M`）：取消第一次後第三次療程 2（整次不長）→ 3。細節在實作規格書 4.49

### GAME-09 日期檢查接受不存在的日子

- 類別：BUG
- 嚴重度：低
- 信心：已確認（node 實測 `Date.parse('2026-02-30')` 得 2026-03-02）
- 位置：`apps/api/src/modules/performance/metric-calc.ts:99`～`:101`；用到它的 `resolveDateRange`、`rewards.service.ts:241`、`external-reports.service.ts:76`
- 現況：`DATE_ONLY.test(value) && !Number.isNaN(Date.parse(value))`；V8 對 ISO 日期只擋到 31 日以上。
- 問題與觸發情境：建立計分期 `startDate: 2026-02-30` → 存成 3/2，畫面寫 2/30；儀表板 `from=2026-02-29`（2026 不是閏年）→ `datesBetween` 從 "2026-02-29" 跳到 "2026-03-02"，3/1 那一天的走勢點不見、標籤寫「2/29」。
- 影響：小瑕疵；對外報表的期間文字與實際範圍不一致。
- 建議修法：`isDateOnly` 改成解析後 `toISOString().slice(0, 10) === value`。工作量小。
- 驗證方式：`from=2026-02-30` 要回 400。
- **修正（1205，迭代 49）**：日期解析後換回字串要一模一樣，2026-02-30、2026-02-29 回 400；儀表板、對外報表、計分期建立三處共用。驗收：`verify-iteration49-M`。細節在實作規格書 4.49

### GAME-10 對外報表的推算防護範圍

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/GAME.md`「GAME-10」
- **修正（1205，迭代 49）**：已修：產生與核准時都和期間有重疊的其他報表比對，相減會露出小格的就擋；核示改成條件式，同時兩次只有一次生效。只部分重疊（不互相包含）的兩段不比。驗收：`verify-iteration49-M`。細節在實作規格書 4.49

### GAME-11 對外報表 CSV 的公式防護與欄位檢查

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/GAME.md`「GAME-11」
- **修正（1205，迭代 49）**：已修：CSV 每格加公式防護（數值照原樣），收件人與用途也過禁止欄位檢查。驗收：`verify-iteration49-M`。細節在實作規格書 4.49

### GAME-12 圖 4 第一週少算跨期間的結案

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/performance/metric-calc.ts:636`～`:658`；`apps/api/src/modules/performance/metrics.service.ts:334`
- 現況：`outcomeWeeks(inputs.help, ...)`，`inputs.help` 是期間內「按下」的求助，再依「結案時間」分週。
- 問題與觸發情境：期間 10/1～10/31；9/30 23:50 按下、10/1 00:10 結案的那一件不在第一週；10/31 按下、11/1 結案的也不在任何一週。晚班跨午夜與週末前後最常見。
- 影響：處理結果走勢的頭尾兩週偏低。
- 建議修法：另撈「期間內結案」的求助給圖 4，或在說明寫清楚「期間內按下、期間內結案」。工作量小。
- 驗證方式：建一筆跨期間的求助，確認第一週的件數。
- **修正（1205，迭代 49）**：圖 4 改用「期間內結案的求助」分週（不論何時按下），補上跨期間結案漏算的；依結案時間分週是原本的定義，指標表格的處理結果三類沒動。**數字會變**：只有頭尾兩週會多算跨期間結案的幾件（驗收：9/30 23:50 按下、10/1 00:10 結案，10/1 那週 0 → 1）；圖 4 只在儀表板、不對外，已核准報表與每日快照不受影響。待決定：要不要改成依按下時間分週（數字會再不同）。驗收：`verify-iteration49-M`。細節在實作規格書 4.49
- **1209 使用者定**：維持依結案時間分週，結案

### GAME-13 相簿「答對了沒」用目前版本的答案判

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`packages/shared/src/album.ts:626`；`apps/api/src/modules/album/album.service.ts:127`～`:165`
- 現況：`correct = step.choice === card.answer`，`card` 是伺服器目前的版本；`step.version`（平板顯示的版本）只寫進 `card_version`，不拿來判。
- 問題與觸發情境：護理長把某張圖卡的答案改掉（新的一版）時，正在看那一張或斷線排隊中的平板仍顯示舊版，病人選了舊版的正確答案 → 記成答錯。
- 影響：研究用的 `correct` 欄位小量錯誤；病人端與護理端都不顯示對錯，不影響畫面。
- 建議修法：依 `step.version` 從 album_card_versions 取那一版的答案判；找不到那一版時記 null。工作量小。
- 驗證方式：舊版平板送出舊答案，`correct` 為 true。
- **修正（1205，迭代 49）**：改依平板顯示的那一版在版本表裡的正解判，找不到那一版或那一版沒有正解記成不知道；選項合不合法仍照目前那一版檢查（原本如此）。驗收（`verify-iteration49-M`）：舊版平板選舊版正解 false → true。細節在實作規格書 4.49

### GAME-14 送花重送時回「沒有送出」

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/garden/garden.service.ts:179`～`:181`、`:219`～`:224`
- 現況：clientId 已存在時回 `flower: null`、`giftId: null`，`ignored` 因此是 1。
- 問題與觸發情境：病人按「送給照顧我的護理師們」，伺服器已寫入但回應在路上斷掉；平板重送同一個 clientId → 回 `ignored: 1, flower: null`。平板若依 `flower` 顯示「花已經放進護理站的花瓶了」，這一次會顯示失敗，病人以為沒送到（花其實已送出、花園裡也沒了）。
- 影響：病人端提示錯誤，資料正確。
- 建議修法：重送時查出那一筆 game_event 的 `flowerCode` 與 `applied` 回給平板。工作量小。
- 驗證方式：同一個 clientId 送兩次，第二次回同樣的花。
- **修正（1205，迭代 49）**：重送同一個識別碼時查出當初那一步，當初真的送出（同一位病人、送花、已套用、花的代號合法）就回同一朵，不再推一次花瓶。驗收：`verify-iteration49-M`。細節在實作規格書 4.49

## 最佳化機會

### GAME-O1 成效儀表板與簡報每次都從原始紀錄重算

- 位置：`apps/api/src/modules/performance/metrics.service.ts:268`、`:426`、`:776`
- 依據：`effectiveness` 一次發 20 幾個查詢、逐列撈期間內所有求助、紀錄、事件；`brief` 整個再呼叫一次 `effectiveness`；`paperwork` 又撈一次 `aiContent`。期間 366 天時每次開頁都重來。每日快照已經存在，但只用在三條走勢。
- 做法：期間超過 31 天時，已過完的日子改讀 metric_snapshots（件數類可直接加總；中位數類仍需原始值，可只重算最近的部分）；`paperwork` 重用 `inputs.aiContent`。
- 工作量：中。預期效益：一年期間的回應時間從秒級降到百毫秒級，主機尖峰記憶體下降。
- **修正（1205，迭代 46）**：**只做一部分**。做了：數字一致的部分，工作量頁的文書量重用已算好的 AI 內容、簡報不再算它用不到的五塊（查詢 43 → 31，工作量 34 → 29）。沒做：「已過完的日子改讀每日快照」。理由：(1) 快照記了不回頭改，之後補登、取消、補指名的數字會和原始紀錄重算的不同；(2) 快照存的是當時的定義（例如迭代 45 改了 AI 退回的計算方式）；(3) 快照只往回補 60 天；(4) 走勢、類別、處理結果週次、覆蓋率、遊戲對照都要逐筆原始列，讀快照省不掉。要做須先決定儀表板是否改成「快照為準」（數字會與即時算的不同），理由在實作規格書 4.46。驗收：`verify-iteration46-G` 儀表板、簡報、工作量、對外報表三種、獎勵總覽 12 期，改前改後逐欄相同。細節在實作規格書 4.46
- **1209 使用者定**：維持即時算、不改讀快照，結案

### GAME-O2 獎勵總覽每一期都重撈計分事件

- 位置：`apps/api/src/modules/performance/rewards.service.ts:151`、`:164`～`:168`
- 依據：`overview` 對每一個期間各跑一次 `rewardEvents`（7 個查詢），兩年月結就是 24 期、160 幾個查詢；每位護理師開「獎勵制度」頁都觸發。
- 做法：已結算的期間在結算時把 eventCount、unnamedCount 寫進 reward_periods，總覽只即時算進行中的那一期。
- 工作量：小。預期效益：總覽頁查詢數與期間數脫鉤。
- **修正（1205，迭代 46）**：`reward_periods` 加 `event_count`、`unnamed_count`（遷移 `20261206100100_iteration46_reward_period_counts`），結算時計分事件只撈一次並存件數；總覽已結算且有值的不重撈，進行中與迭代 46 以前結算的（空值）照舊即時算。驗收（`verify-iteration46-G`）：12 期獎勵總覽查詢 寫入 4 加唯讀 84 → 唯讀 4，期間數再多也不變；存下的件數與即時算的完全相同。待決定：已結算期間的件數凍結在結算那一刻，結算後再補指名總覽不再跟著變（計分本來就凍結在結算那一刻，兩者一致；自我檢視頁那一期的件數照舊即時算），理由在實作規格書 4.46。細節在實作規格書 4.46
- **1213 使用者定**：維持件數凍結在結算那一刻，結案；總覽補「件數以結算時為準」，更正申請重算時件數一起更新（實作規格書 4.53.1 第 4 列）

### GAME-O3 遊戲逐步紀錄沒有留存政策

- 位置：game_events、connect_dots_taps、album_responses（`apps/api/prisma/schema.prisma:2804`、`:3285`、`:3039`）
- 依據：每一步一列、永不刪除；平板連線紀錄有 365 天留存（`metrics.service.ts:158`），遊戲紀錄沒有。成效儀表板（GAME-01）、病人詳細資訊的麻將狀態彙整（`mahjong.repository.ts:109` 撈這位病人全部步驟）都會隨年數變慢。
- 做法：請研究端定留存年限；狀態彙整與使用率改讀每盤、每療程的彙總（connect_dots_boards 已是這種形狀，麻將可加每桌彙總表）。
- 工作量：中。預期效益：查詢量與資料庫大小可預期。
- **修正（1205，迭代 46）**：**只做一部分**。做了：麻將 `eventFacts` 改走唯讀連線。沒做：(1) 遊戲逐步紀錄的留存年限，要研究端定；(2) 麻將每桌彙總表：狀態彙整要每桌「找到一對的時間」與「點擊落點」的中位數，SQLite 沒有中位數彙總、Prisma 也寫不出，用既有欄位只能先查完成的桌號再撈那幾桌（省下的只是沒完成的桌，量很小）；真正有效的是加每桌彙總表並在桌完成時寫入（類似 `connect_dots_boards`），屬加表加寫入路徑，待決定，理由在實作規格書 4.46。驗收：`verify-iteration46-D`。細節在實作規格書 4.46
- **1209 使用者定**：逐步紀錄不刪、不設年限；先加麻將每桌彙總表（桌完成時寫入，狀態彙整改讀彙總）。排進 G2，還沒做
- **1213**：麻將每桌彙總表排成迭代 53.1（實作規格書 4.53.1 第 5 列），還沒做

## 版本歷程

| 定版                                                                                          | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/project-audit-features-game-detail/) | 2026-12-09 | GAME 各則補上修正紀錄：迭代 45 做完 GAME-03～05、07；迭代 46 做完 GAME-01、GAME-O2，GAME-O1、O3 只做一部分；迭代 49 做完 GAME-02、06、08～14，GAME-02、12 的指標數字會變；新增「1209 使用者定」：GAME-O1 維持即時算、GAME-12 維持依結案時間分週，兩則結案，GAME-02 連點成畫算進「任一款」、GAME-O3 逐步紀錄不刪並先加麻將每桌彙總表，排進 G2、還沒做 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-features-game-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之五之二（績效指標與遊戲化）完整版，共 14 則（中 7、低 7）與最佳化 3 則，沒有重大或高；遊戲核心由伺服器重算沒問題，問題集中在重複計分、跑馬燈失敗算成退回、使用率分母不看開關與一年期間的查詢效能；兩則牽涉安全細節只列主題                                                                                                 |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
