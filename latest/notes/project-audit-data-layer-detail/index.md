# 全專案稽核與修正規劃之四之一：資料層與遷移（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之四：資料層與院方介接](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `DATA`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/DATA.md`。

______________________________________________________________________

## 摘要

- 共 12 則：重大 0、高 0、中 6、低 6；另有最佳化機會 6 則
- 類別：BUG 10、架構 1、測試缺口 1
- 沒有重大或高的發現；中的各則見總表
- 查證：1 則經另一個子代理獨立查證（成立 1），其餘是稽核子代理自己的判斷
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過：`apps/api/src/infra/prisma/` 4 檔；`apps/api/src/repositories/` 45 個 repository 檔（其中 25 個小檔去掉空行與 import 後讀）；`apps/api/scripts/` 的 `db-update.mjs`、`restore-backup.ts`、`guard-dev-migrate.mjs`、`prisma-cli.mjs`、`lib/prisma-engines.mjs`、`lib/update-env.mjs`；`scripts/check-migration-safety.mjs`、`scripts/snapshot-import.mjs`（文件工具，與資料庫無關）；`apps/api/prisma/seed.ts`；`modules/ops/backup.service.ts`、`database-status.service.ts`（備份路徑）。
- `schema.prisma`：以腳本把 111 個 model 的欄位、型別、唯一鍵、索引、外鍵 onDelete 全部列出後逐一看過；model 上方的說明註解沒有逐段讀。
- 遷移 38 份：全部套到記憶體 SQLite 與 schema 比對（欄位、可否為空、索引、外鍵 onDelete／onUpdate，結果 0 差異）；搜尋過全部的 DROP、RENAME、重建表、UPDATE、INSERT、DELETE、ADD COLUMN DATETIME；只有迭代 5 一份重建表（`help_requests`），索引與外鍵都有補回。沒有逐份全文讀。
- 為確認呼叫路徑讀了片段：`help-requests.service.ts`、`speech-consents.service.ts`、`carousel.service.ts`、`clinical-data-import.service.ts`、`hospital-sync.service.ts`、`hospital-lab-sync.service.ts`、`binding.service.ts`、`binding-expiry.task.ts`、`metrics.service.ts`（以 grep 定位）。
- 沒讀：`apps/api/prisma/sop-fixtures.ts`（純測試資料）、`repositories.module.ts`（只有注入宣告）、`docs/requirements/database-policy.md` 全文（只以 grep 查第 7、8 條相關句）。
- 實測（都在稽核暫存目錄的空白檔上，沒碰專案資料庫）：Prisma 6 新連線預設 `foreign_keys=1`、`busy_timeout=5000`、`synchronous=FULL`；`VACUUM INTO` 產出單一檔、非 WAL；互動式交易一開始就拿寫入鎖；連線閒置 330 秒後 PRAGMA 不變。
- 查證後沒有問題的：啟動時套用並回讀四項 PRAGMA，不符拒絕啟動；備份用另一條連線跑 `VACUUM INTO`，是一致快照、不擋寫入；`main.ts` 有 `enableShutdownHooks`，正常停止會關連線；seed 沒有刪除動作、不建帳號、不含預設密碼（正式環境誤跑的防呆見 DEPLOY-02）。

## 發現總表

| 編號    | 類別     | 嚴重度 | 信心   | 查證 | 工作量 | 一句話                                                      |
| ------- | -------- | ------ | ------ | ---- | ------ | ----------------------------------------------------------- |
| DATA-01 | BUG      | 中     | 已確認 | 成立 | 小     | 更新與還原腳本整檔讀進記憶體算雜湊，資料庫超過 2 GiB 就失敗 |
| DATA-02 | BUG      | 中     | 已確認 | —    | 小     | 互動式交易用預設 maxWait 2 秒，寫入連線被佔住就失敗         |
| DATA-03 | 架構     | 中     | 已確認 | —    | 小～中 | db:update 在遷移前用新版 Client 讀寫三張表                  |
| DATA-04 | BUG      | 中     | 已確認 | —    | 小     | 求助的狀態轉換沒有條件式更新                                |
| DATA-05 | BUG      | 中     | 很可能 | —    | 小     | 病人錄音同意可重複登記，撤回只撤最新一列                    |
| DATA-06 | BUG      | 中     | 很可能 | —    | 小     | 還原腳本對目的地與版本的檢查不足                            |
| DATA-07 | 測試缺口 | 低     | 已確認 | —    | 小     | 遷移安全盤點擋不到會讓遷移中途失敗的寫法                    |
| DATA-08 | BUG      | 低     | 已確認 | —    | 小     | 共用目錄檢查在 Windows 路徑上不生效                         |
| DATA-09 | BUG      | 低     | 已確認 | —    | 小     | 排程備份錯過那一分鐘就整天不做                              |
| DATA-10 | BUG      | 低     | 很可能 | —    | 小     | 跑馬燈撤回成待核准只清床號範圍                              |
| DATA-11 | BUG      | 低     | 很可能 | —    | 小～中 | 臨床數值的現行版本沒有唯一限制                              |
| DATA-12 | BUG      | 低     | 待查證 | —    | 小     | 其餘先讀後寫、資料層沒有保護的位置                          |

## 發現明細

### DATA-01 更新與還原腳本整檔讀進記憶體算雜湊，資料庫超過 2 GiB 就失敗

- 類別：BUG
- 嚴重度：中（稽核原定「高」，查證後調整）
- 信心：已確認（讀過完整路徑；在本機 Node v24 以 2 GiB＋4 KB 的檔案實測 `readFileSync` 丟 `ERR_FS_FILE_TOO_LARGE`）
- 查證（1201）：成立；以稀疏檔實測，讀超過 2 GiB 的檔確實失敗；下修是因為預設設定下錄音開關都關，資料庫要很久才到 2 GiB，失敗時正本沒動、線上備份不受影響。院內若開床邊錄音，應改回高
- 位置：`apps/api/scripts/db-update.mjs:312`、`apps/api/scripts/restore-backup.ts:53`
- 現況：兩處都是 `createHash('sha256').update(readFileSync(path)).digest('hex')`。後端自己的線上備份（`backup.service.ts:31-39`）用串流算，沒有這個問題。
- 問題與觸發情境：資料庫主檔超過 2 GiB → `db:update` 第 3 步 `VACUUM INTO` 完成後算雜湊時丟例外 → catch 把剛做好的備份刪掉、印「備份沒有成功完成，更新到此為止」→ 之後每一次更新都停在同一步；`db:restore` 第 2 步同樣失敗，備份還原不了。照 AI-09 的推算（床邊原音一天約 150 MB），開了床邊錄音約兩週就超過 2 GiB；不開錄音時靠遊戲逐步紀錄與稽核也會在幾年內到。
- 影響：正式主機唯一有備份與驗證關卡的更新路徑，以及唯一的還原腳本，會在資料量最大、最需要它們的時候同時失效；現場只能改用手動 `migrate deploy` 與手動複製檔案，等於繞過規範 18.1 的四道關卡。
- 建議修法：兩處改成 `createReadStream` 逐段餵雜湊（把 `backup.service.ts` 的 `hashFile` 抽到共用的 `.mjs`）；工作量：小。順帶注意 `db-update.mjs:359` 的 `copyFileSync` 與 `PRAGMA integrity_check` 在數十 GB 時要跑很久，停機時間要寫進手冊。
- 驗證方式：在 `verify-iteration7` 類的腳本加一案：以稀疏檔建立 2.1 GiB 的假備份檔跑 `db:restore`，預期印出雜湊而不是 `ERR_FS_FILE_TOO_LARGE`。

### DATA-02 互動式交易用預設 maxWait 2 秒，寫入連線被佔住就失敗

- 類別：BUG
- 嚴重度：中
- 信心：已確認（機制以暫存檔實測：連線被慢查詢佔住時，交易在 2,068 毫秒以 P2028「Unable to start a transaction in the given time」失敗，同時間的一般查詢等到 5,202 毫秒後成功）；實際多常被佔住超過 2 秒待查證
- 位置：`apps/api/src/infra/prisma/prisma.service.ts:18`（沒有設 `transactionOptions`）；只有 `clinical-value.repository.ts:44`、`device-binding.repository.ts:25` 自己調過；其餘約 35 處用預設值，例如 `bedside.repository.ts:117`（每秒一段原音）、`help-request.repository.ts:250`（結案）、`nursing-record.repository.ts:211`（簽核）、`garden`／`mahjong`／`album`／`connect-dots` 的 `transaction()`、`speech.repository.ts:166`
- 現況：連線數固定 1（`sqlite.ts:126`）。`$transaction(async (tx) => …)` 等不到連線 2 秒就放棄；交易本體超過 5 秒也會被回復。仍走寫入連線的重查詢：稽核查詢（`audit-log.repository.ts:77`，SEC-09）、麻將逐步紀錄彙整（`mahjong.repository.ts:109`，GAME-O3）、整段原音組裝（`bedside.repository.ts:165`、`speech.repository.ts:155`，一次最多約 19 MB 的 BLOB）、`gamification.repository.ts:96`、`education.repository.ts:189`、`album.repository.ts:212`。
- 問題與觸發情境：護理師查大範圍稽核或開一位玩了一年麻將的病人詳細資訊（或另一個行程短暫握有寫入鎖，寫入敘述卡在 busy_timeout 5 秒）→ 寫入連線被佔 2 秒以上 → 這段時間內平板送來的床邊錄音段、遊戲步驟、護理師的結案與簽核全部回 500（P2028）；非交易的寫入（例如新求助 `createIfAbsent`）則是排隊，最多等 10 秒。
- 影響：資料量小時幾乎不會發生；隨稽核與遊戲紀錄成長，或現場有人同時跑一次性容器時才出現，而且表現成「偶發 500」，很難從現場回報對回原因。
- 建議修法：（1）`PrismaService` 建構時加 `transactionOptions: { maxWait: 10_000, timeout: 15_000 }`，與一般查詢的等待上限一致；（2）把上列讀取改走 `ReadOnlyPrismaService`（規範 7.1 本來就這樣要求）；（3）`device-binding.repository.ts:20-36` 關於 Supabase 與 PostgreSQL 序列化重試的註解已過時，一併更新。工作量：小。風險：`maxWait` 拉長後，真的卡死時請求會等比較久才失敗，前端要有逾時（NCORE-10）。
- 驗證方式：新增一支驗收腳本：對寫入連線下一個 3 秒的遞迴查詢，同時呼叫 `bedside.addChunk` 與 `helpRequests.resolveWithFollowUps`，預期兩者都成功。
- **修正（1205，迭代 46）**：`PrismaService` 加互動式交易預設值：`maxWait` 10 秒（`SQLITE_TRANSACTION_MAX_WAIT_MS`）、`timeout` 15 秒（`SQLITE_TRANSACTION_TIMEOUT_MS`）。驗收（`verify-iteration46-D`）：寫入連線被佔 3.5 秒時，錄音分段寫入等 3,354 毫秒成功、結案 3,395 毫秒成功（超過舊的 2 秒上限）；對照組沿用舊設定以 P2028 失敗。細節在實作規格書 4.46

### DATA-03 db:update 在遷移前用新版 Client 讀寫三張表

- 類別：架構
- 嚴重度：中
- 信心：已確認（機制以暫存檔實測：對少一欄的 `audit_logs` 做 `create` 得到 P2022，一列都沒寫入；`count` 不受影響）；目前 38 份遷移沒有動過這三張表，所以還沒發生
- 位置：`apps/api/scripts/db-update.mjs:117-131`（`updateRun.findFirst`、`updateRun.create`、稽核）、`:302`（`backupRun.create`）、`:467`（`auditLog.create`）；`apps/api/scripts/guard-dev-migrate.mjs:61`
- 現況：流程是「開更新紀錄 → 備份 → 驗證 → 套用遷移」。前三步用的是新版映像檔裡依新 schema 產生的 Prisma Client，面對的卻是還沒遷移的舊資料庫。
- 問題與觸發情境：某一版的遷移替 `update_runs`、`backup_runs` 或 `audit_logs` 加了欄位（例如稽核要多記一個來源欄）→ 現場跑 `db:update` → 第 2 步 `updateRun.findFirst` 或 `create` 的 SQL 帶到新欄位 → P2022 → 「更新中止，資料庫沒有被改動」→ 重跑結果相同，永遠到不了遷移那一步。
- 影響：只在那一版的現場更新發生，但發生時沒有腳本內的解法，現場只能手動 `migrate deploy`（跳過備份與驗證關卡）。開發機因為先跑 `migrate dev` 所以測不出來。
- 建議修法：更新紀錄、備份紀錄與稽核在遷移前改用 `$executeRaw` 只寫「這個腳本第一版就有的欄位」，或把寫紀錄移到遷移之後、遷移前的資訊先放記憶體（失敗時改寫到 BACKUP_DIR 的文字檔）；另在 `check-migration-safety.mjs` 加一條：遷移碰到這三張表就提示要同步檢查 `db-update.mjs`。工作量：小到中。
- 驗證方式：驗收腳本準備一個「`audit_logs` 少一欄」的舊庫與一份補欄位的遷移，跑 `db:update`，預期成功並留下更新紀錄。

### DATA-04 求助的狀態轉換沒有條件式更新

- 類別：BUG
- 嚴重度：中
- 信心：已確認（服務與 repository 路徑都讀過，中間沒有交易或條件）；並行情境沒有實際重現
- 位置：`apps/api/src/repositories/help-request.repository.ts:165-186`（`updateStatus` 只以 id 更新）、`:250-265`（`resolveWithFollowUps` 的 `update` 只以 id）、`:315-331`（`cancelOpenForBinding` 先查 id 再更新）；`apps/api/src/modules/help-requests/help-requests.service.ts:279-291`（接手）、`:313-329`（到達）、`:574-581`（取消）、`:355`～`:456`（結案）
- 現況：四個動作都是 `requireOpen(id)` 讀一次狀態，之後 `update({ where: { id } })`。同一個 repository 的 `updateOpenByPatient`（`:192`）與護理紀錄、衛教、跑馬燈都已經用 `updateMany` 帶狀態條件，只有這幾支沒有。
- 問題與觸發情境：甲在護理站結案、乙同時在另一台按「到達床邊」或「我接手」：乙的 `requireOpen` 讀到未結案 → 甲的結案交易提交 → 乙的 `updateStatus` 把狀態寫回 ACKNOWLEDGED。結果這一則回到未處理清單，`resolvedAt`、處理方式都還在；臨床組再結案時因為求助處置草稿的唯一鍵撞到而回 409「這一次結案沒有寫入」，這一則就結不了案，要等解除綁定時被改成取消。乙按的是「取消」時，已結案的變成已取消，從成效指標的分母消失。兩人同時「我接手」則兩邊都成功，處理者指名留後寫的那一位。寫入連線排隊時（DATA-02 的情境）兩個請求的讀取會連著執行，這個時間窗會變大。
- 影響：需要兩人在同一則求助上幾乎同時操作，機率低；發生時留下一則無法結案的求助，以及計分與指標錯誤。
- 建議修法：`updateStatus` 加一個「期望的目前狀態」參數，改用 `updateMany({ where: { id, status: { in: [...] } } })`，沒改到就回 409；`resolveWithFollowUps` 交易內第一步改成帶狀態條件的 `updateMany`，`count` 為 0 就丟出；`cancelOpenForBinding` 改成一個帶狀態條件的 `updateMany`。動 `help-request.repository.ts` 與 `help-requests.service.ts`。工作量：小。風險：`registerArrival` 目前允許對已接手的再登記到達，條件要含 ACKNOWLEDGED。
- 驗證方式：在求助的驗收腳本加：先結案，再以舊快照直接呼叫 repository 的接手與取消，預期回傳沒改到、資料庫狀態仍是 RESOLVED。
- **修正（1204，迭代 45）**：與 CARE-03 一起修：`help-request.repository` 加條件式的狀態轉換與到達登記，結案交易第一步帶狀態條件，解除綁定時的取消查改讀在同一交易、改的那步帶狀態條件；沒改到回 409。以舊快照直接呼叫資料層改不到。細節在實作規格書 4.45

### DATA-05 病人錄音同意可重複登記，撤回只撤最新一列

- 類別：BUG
- 嚴重度：中
- 信心：很可能（程式路徑已讀；重複登記要兩個請求交錯，沒有重現）
- 位置：`apps/api/src/modules/speech/speech-consents.service.ts:41-47`（先查有效同意、再建立，中間沒有交易）；`apps/api/src/repositories/speech.repository.ts:84-93`（`withdrawActive` 只更新最新那一列的 id）、`:54-56`（`hasActiveConsent` 數全部未撤回的列）；`apps/api/prisma/schema.prisma:599`（`speech_consents` 只有一般索引）
- 現況：登記是 `findActiveConsent` → `createConsent`；撤回是找最新一列有效的、只把那一列標成撤回。護理人員的同意（`bedside.repository.ts:360`）撤回時是一次更新全部有效列，兩邊寫法不一致。
- 問題與觸發情境：登記鈕連按兩下，或第一下回應慢又按一次（寫入連線排隊時兩個請求的查詢會連著執行）→ 同一位病人兩列有效同意 → 之後病人要撤回，護理師按撤回 → 只撤掉較新那一列 → `hasActiveConsent` 仍為真 → 平板照樣出現按住說話、求助時照樣開始床邊錄音。回傳的畫面資料會顯示仍有一份有效同意，護理師若沒注意就以為已撤回。
- 影響：牽涉錄音同意，發生時是在病人已表示不同意之後繼續錄音；需要重複登記這個前提，機率低。
- 建議修法：`withdrawActive` 改成 `updateMany({ where: { patientId, withdrawnAt: null } })`（比照護理人員版）；登記改在一個互動式交易內先查後建（交易一開始就拿寫入鎖，會排隊）；可再用原生 SQL 遷移加部分唯一索引 `(patient_id) WHERE withdrawn_at IS NULL`（加之前先清重複列，否則遷移會失敗）。工作量：小。
- 驗證方式：驗收腳本直接建兩列有效同意，呼叫撤回一次，預期 `hasActiveConsent` 為假。
- **修正（1204，迭代 45）**：登記改在交易內先查後建（撞唯一索引當成已登記），撤回一次撤全部有效列；遷移先清重複（較舊的有效列標撤回）再加「每位病人只有一列有效同意」的部分唯一索引。細節在實作規格書 4.45

### DATA-06 還原腳本對目的地與版本的檢查不足

- 類別：BUG
- 嚴重度：中
- 信心：很可能（腳本與備份流程已讀；`-wal` 殘留造成錯配是 SQLite 官方說明記載的行為，沒有在本專案重現）
- 位置：`apps/api/scripts/restore-backup.ts:50`（只檢查主檔不存在）、`:62-66`（複製後直接以 Prisma 開啟）、`:94-95`（「直接啟動服務即可」）；`apps/api/src/modules/ops/backup.service.ts:109-110`；`apps/api/src/repositories/backup-run.repository.ts:47`；`apps/api/scripts/db-update.mjs:121`、`:302`
- 現況：手冊（`docs/deployment/ref-upgrade-2.md:53`）要求回退時把 `hd.db`、`-wal`、`-shm` 三個檔一起移走；腳本本身不檢查。腳本也不看備份裡 `_prisma_migrations` 與目前程式的遷移清單是否一致。
- 問題與觸發情境：（1）後端被強制結束（斷電、逾時被砍）後留下 `-wal`，操作者只移走主檔就把備份還原到同一路徑 → 目的檔不存在，檢查通過 → SQLite 開檔時看到旁邊有 `-wal` 就當成這個資料庫的日誌套用 → 舊庫的頁面混進剛還原的備份，輕則 `integrity_check` 不通過，重則通過檢查但內容是兩份資料庫的混合。（2）更新當天出事，拿 `hd-before-update-*.db` 還原、映像檔維持新版 → 腳本印「直接啟動服務即可」→ 後端啟動時不檢查待套用的遷移 → 碰到新欄位的寫入全部 P2022。（3）備份是在 `backup_runs` 那一列還是 RUNNING 時拍的快照，還原後第一次啟動 `failInterrupted` 會把它標成「服務於備份進行中停止」；更新前備份裡的 `update_runs` 那一列則永遠停在 RUNNING。
- 影響：只在還原時發生，但那正是最不能再出錯的時候；（1）需要操作者偏離手冊，（2）（3）照手冊做也會遇到。
- 建議修法：`restore-backup.ts` 在複製前檢查 `<to>-wal`、`<to>-shm`、`<to>-journal` 都不存在，存在就中止並說明要三個一起移走；複製後讀備份的 `_prisma_migrations` 與 `prisma/migrations` 目錄比對，備份較舊就把第 5 步改成「先跑 `db:update` 再啟動」；`failInterrupted` 略過檔案還在、雜湊檔相符的那一列，或還原腳本順手把快照內 RUNNING 的備份列與更新列標成完成。工作量：小。
- 驗證方式：擴充迭代 7 的還原驗收：目的地預先放一個 `-wal` 檔，預期腳本中止；用舊版備份還原，預期提示要先套用遷移。

### DATA-07 遷移安全盤點擋不到會讓遷移中途失敗的寫法

- 類別：測試缺口
- 嚴重度：低
- 信心：已確認
- 位置：`scripts/check-migration-safety.mjs:35-72`（五條單行規則）、`:79-84`（重建表偵測）
- 現況：擋得住 DROP TABLE、DROP COLUMN、RENAME、沒有預設值的 NOT NULL 新欄位、同一行沒有 WHERE 的 UPDATE／DELETE、重建表樣式（警告）。只在 `check-all.mjs` 與幾支驗收腳本裡被呼叫，沒有掛在 commit 或 CI。
- 問題與觸發情境：擋不到的有：（1）對既有資料表 `CREATE UNIQUE INDEX`——真實資料有重複列時遷移中途失敗，正是 DEPLOY-03 的觸發條件，而 HOSP-08、DATA-05、DATA-11 的修法都會加唯一索引；（2）`INSERT OR REPLACE`／`REPLACE INTO` 蓋掉既有列；（3）`DROP INDEX` 拿掉唯一限制；（4）資料修補用 `CURRENT_TIMESTAMP` 寫 DateTime 欄——Prisma 存的是毫秒整數，文字值在範圍比較時永遠大於整數（`20261010090000…/migration.sql:25`、`20261018150000…/migration.sql:45` 已經這樣寫了 `nav_placement_settings.changed_at`，目前那一欄沒有範圍查詢所以沒出事，之後的遷移已改用毫秒整數）；（5）DATA-03 說的三張表被改動。另外跨行的 UPDATE 會被誤判成沒有 WHERE，所以遷移裡出現「寫成一行」的註解。
- 影響：盤點通過不代表遷移在真實資料上跑得完；目前靠人讀。
- 建議修法：加四條規則（對既有表建唯一索引列為警告並要求附「先檢查重複」的查詢、`REPLACE`、`DROP INDEX`、DateTime 欄位出現 `CURRENT_TIMESTAMP` 或 `datetime(`）；UPDATE／DELETE 改以分號切敘述再判斷。工作量：小。
- 驗證方式：在腳本旁放幾份範例 SQL 當固定案例，由 `check-all.mjs` 一併跑。

### DATA-08 共用目錄檢查在 Windows 路徑上不生效

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/scripts/db-update.mjs:253-255`
- 現況：`resolve(dir).split(/[\/]/)`，字元集合裡只有正斜線；同一支函式第 246 行的雲端同步檢查用的是 `/[\\/]/`，後端啟動時的同一項檢查（`sqlite.ts:93`）用 `sep`。
- 問題與觸發情境：在 Windows 上直接跑（不經容器）且 `BACKUP_DIR` 設成 `C:\Users\Public\hd-backup` → `resolve` 回反斜線路徑 → 切不開 → 沒有任何一段符合 → 檢查通過，更新前備份寫進共用目錄。容器路線是 Linux 路徑，不受影響；後端啟動時也會再檢查一次。
- 影響：只影響非容器路線；屬於防呆失效。
- 建議修法：改成 `/[\\/]/`；更好的做法是把四條限制抽成 `.mjs` 共用，不再手抄兩份。工作量：小。（這個檔含反斜線的正規表示式，修改時用整檔寫入，不要經 heredoc。）
- 驗證方式：迭代 32.3 的一致性檢查加一案：`BACKUP_DIR=C:\Users\Public\x` 預期被擋。

### DATA-09 排程備份錯過那一分鐘就整天不做

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/ops/backup.service.ts:76-92`、`:97`
- 現況：每分鐘比對目前時間是否等於 `BACKUP_DAILY_AT`，相等才跑；「今天跑過了」記在記憶體，而且在開始跑之前就先記。
- 問題與觸發情境：排程那一分鐘後端剛好在重新啟動（主機夜間更新、換版）→ 當天沒有備份、也不會補；那一分鐘剛好有人在手動備份 → 排程那一次拿到「另一個備份正在進行中」→ 只寫一行錯誤紀錄，當天不再試；備份因磁碟暫時不足失敗 → 同樣不重試。畫面上只有「最近一次成功備份」的時間，沒有逾期提示。
- 影響：規範 8.1 要求每日至少一次；漏一天不會有人知道，除非去看時間。
- 建議修法：改成「現在已過排程時間，且今天（當地日期）沒有成功的排程備份就跑」，以 `backup_runs` 判斷而不是記憶體；失敗後隔一段時間重試；`database-status` 加一個「超過 26 小時沒有成功備份」的旗標給護理端顯示。工作量：小。
- 驗證方式：驗收腳本把排程時間設成過去一分鐘再啟動後端，預期一分鐘內補做一次。
- **修正（1205，迭代 49）**：排程補做與失敗重試迭代 41 已做；剩下的逾期提示做完：資料庫狀態多回「距上次成功備份幾小時」與「逾期」旗標（超過 26 小時或從沒成功過，用伺服器時鐘）。護理端系統管理面板目前仍用瀏覽器時鐘自己算 26 小時，改讀伺服器旗標另排。驗收（`verify-iteration49-H`）：從沒成功、2 小時、27 小時、之後失敗四種。細節在實作規格書 4.49

### DATA-10 跑馬燈撤回成待核准只清床號範圍

- 類別：BUG
- 嚴重度：低
- 信心：很可能（repository 行為已確認；重新核准時前端是否沿用殘留的平板範圍待查證）
- 位置：`apps/api/src/repositories/carousel-item.repository.ts:203-218`；`apps/api/src/modules/carousel/carousel.service.ts:326-336`
- 現況：`reopen` 成功後只 `carouselItemTarget.deleteMany`，沒有刪 `carouselItemDeviceTarget`（迭代 17.7 加平板範圍時漏了這一處）；註解與稽核文字都寫「播放範圍回到全部床位」。狀態更新與刪範圍也不在同一個交易。
- 問題與觸發情境：一則只指定給兩台平板的內容被撤回 → 床號範圍清空、平板範圍還在 → 待核准卡片上仍顯示那兩台；重新核准時若畫面把現有的平板範圍帶回送出，這一則仍只在那兩台播，而護理師以為已回到全部床位。
- 影響：內容少播到其他床，不涉及臨床資料。
- 建議修法：`reopen` 用陣列式交易把狀態更新與兩張範圍表的刪除放在一起（狀態沒改到就不刪）。工作量：小。
- 驗證方式：迭代 17.7 的驗收加：指定平板 → 核准 → 撤回，預期 `deviceTargets` 為空。
- **修正（1204，迭代 45）**：撤回改用互動式交易：狀態條件更新成功才刪床號與平板兩種範圍，並一併清掉退回時間。細節在實作規格書 4.45

### DATA-11 臨床數值的現行版本沒有唯一限制

- 類別：BUG
- 嚴重度：低
- 信心：很可能
- 位置：`apps/api/src/repositories/clinical-value.repository.ts:53-69`、`:75-97`；`apps/api/prisma/schema.prisma:942`（`content_hash` 只有一般索引）、`:967`（`clinical_values` 沒有唯一鍵）；`apps/api/src/modules/clinical-data/clinical-data-import.service.ts:104-117`；`apps/api/src/modules/hospital-sync/hospital-lab-sync.service.ts:358`
- 現況：重複匯入靠 `findImportByContentHash` 先查；同病人同數值同時間的現行值靠 `findCurrentAt` 先查；兩者與 `commitBatch` 之間沒有交易。覆蓋舊值有條件式更新（`:87-93`），新增沒有。
- 問題與觸發情境：（1）同一份檔案連送兩次且兩個請求交錯，或院方同步與護理師手動輸入同時寫同一個鍵 → 兩邊都查不到既有值 → 同一個鍵出現兩列現行值，趨勢圖與規則比對各算一次；之後再匯入同一鍵時 `findCurrentAt` 回兩列，覆蓋只指向其中一列。（2）檢驗讀檔對同一位病人一次送進約一千個以上的鍵時，`OR: keys` 會超過 SQLite 的運算式深度上限（1000）而整位病人失敗；手動匯入有 200 筆上限不受影響，讀檔那一支沒有分段（待查證實際檔案會不會這麼大）。
- 影響：機率低；發生時臨床數值重複，要人工找出來。HOSP-03 是另一個來源的重複（資料時間不固定），兩者修法可以一起做。
- 建議修法：查重與寫入放進同一個互動式交易（`commitBatch` 開頭重查一次現行值，有就中止）；`findCurrentAt` 以 200 個鍵為一段分批查；長期用原生 SQL 加部分唯一索引 `(patient_id, value_code, measured_at) WHERE superseded_by_id IS NULL`。工作量：小到中。
- 驗證方式：驗收腳本並行送兩個相同批次，預期一個成功、一個被拒，現行值只有一列。
- **修正（1204，迭代 45）**：`findCurrentAt` 以 200 組鍵分段；`commitBatch` 在交易內重查內容雜湊與同鍵現行值，寫入順序改成先標取代、再寫新值、再補指向；同一批同鍵（只有院方資料會送）接成一串、後送取代先送；遷移先清重複再加現行值的部分唯一索引。院方同步走同一條路徑，一起生效。細節在實作規格書 4.45

### DATA-12 其餘先讀後寫、資料層沒有保護的位置

- 類別：BUG
- 嚴重度：低
- 信心：待查證（只確認 repository 這一側沒有條件或唯一鍵，服務層是否另有保護沒有逐一讀）
- 位置：`apps/api/src/repositories/performance.repository.ts:620-635`（結算不帶「還沒結算」的條件：連按兩次，計分期第二次撞唯一鍵回 500，觀察期第二次蓋掉結算人與時間）；`device-binding.repository.ts:232-242`（解除不帶狀態條件：手動解除與逾時掃描同時，後寫的蓋掉解除原因與時間）；`nurse-shift.repository.ts:130-163`（床位衝突檢查與整組取代不在同一個交易，同一床可分給兩人）；`nurse-shift.repository.ts:188-197`（調班核示不帶狀態條件）；`gamification.repository.ts:142-154`（回覆先查後建，`nurse_replies` 只有一般索引，連點會回兩次）；`carousel-item.repository.ts:99-112`（同一則小撇步兩位病人同時選會建兩份待核准）
- 現況：寫法與 DATA-04 相同，後果較輕。
- 問題與觸發情境：見各位置括號內。
- 影響：管理操作或低風險資料，機率低。
- 建議修法：比照護理紀錄與衛教的做法，一律 `updateMany` 帶目前狀態；需要先查後建的放進互動式交易。可以在修 DATA-04 時一起掃過。工作量：小。
- 驗證方式：各自的驗收腳本加「同一動作送兩次，第二次回 409」。
- **修正（1204，迭代 45）**：只做一部分：平板解除綁定只結束仍在使用中的（手動解除與逾時同時發生時只有一次生效）；床位衝突檢查與整組取代放進同一個交易（班次已取消也擋）；調班核示帶「待核示」條件、與班次異動同一個交易，沒改到回 409。結算（`performance.repository`）、回覆（`gamification.repository`）、小撇步待核准（`carousel-item.repository`）三處沒動；班表匯入的床位寫入本來就不查衝突，不在這一則列的位置，也沒動。細節在實作規格書 4.45
- **修正（1205，迭代 49）**：剩下三處做完：結算在交易裡先條件式更新（只改進行中的），沒改到回 409、計分在那之後才寫，連按兩次第二次不再撞唯一鍵、觀察期不蓋掉結算人與時間；護理師回覆的查與建放進同一個交易，第二下回 409；小撇步待核准的查、排序與建放進同一個交易。班表匯入的床位衝突另由 HOSP-14 一起做。驗收：`verify-iteration49-M`。細節在實作規格書 4.49

## 最佳化機會

### DATA-O1 走寫入連線的讀取搬到唯讀連線

- 位置：`audit-log.repository.ts:77`（SEC-09）、`mahjong.repository.ts:86-176`、`album.repository.ts:152-249`、`gamification.repository.ts:96-138`、`education.repository.ts:189`、`carousel-view-event.repository.ts:36`、`content.repository.ts:416-443`、`garden.repository.ts:96-113`、`bedside.repository.ts:165`、`speech.repository.ts:155`
- 依據：規範 7.1 與 `3-09-sqlite-settings.md:23` 要求統計與報表走唯讀連線；連線只有一條，上列每一支執行時所有寫入都在排隊（DATA-02）。病人端小本子開著時每 3 秒呼叫一次 `notebookAnswers`（PAT-15）。
- 做法：這幾個 repository 注入 `ReadOnlyPrismaService`，純讀取的方法改用它；交易內的讀取不動。工作量：小。預期效益：寫入連線只剩短寫入，P2028 與排隊的機會大幅降低。
- **修正（1205，迭代 46）**：走寫入連線的純讀取搬到唯讀連線：麻將、相簿、遊戲化、衛教、花園、床邊、語音與處理者共 28 支，加上內容、跑馬燈檢視、成效與獎勵。「寫完立刻讀」的路徑不動（寫入先提交才讀，WAL 下新的讀取看得到）。驗收：`verify-iteration46-D`（28 支純讀取與寫入連線逐支結果相同）、`verify-iteration46-G`（`performance.repository` 寫入連線用量 44 → 30 處，含寫入本身）。細節在實作規格書 4.46

### DATA-O2 期間查詢缺索引

- 位置與缺的索引：`performance.repository.ts:142`（`help_requests.raised_at`）、`:681`（`help_requests(status, resolved_at)`）、`:171`與`:692`（`nursing_records(status, signed_at)`）、`:187`（`nursing_records(record_type, created_at)`）、`:209`（`symptom_reports(report_type, reported_at)`）、`:202`（`education_completions.completed_at`）、`:317`（`quiz_attempts.submitted_at`）、`:388`（`peer_tip_submissions.submitted_at`）、`:396`（`nurse_replies.created_at`）；`device_bindings.treatment_session_id` 完全沒有索引（`garden.repository.ts:29`、`mahjong.repository.ts:147`、`device-binding.repository.ts:149` 與 `:175` 都以它查）；`audit_logs` 只有單欄索引，帶動作篩選再依時間排序時要整批排序（建議 `(action, occurred_at)`）。多餘的：`nurse_shifts(nurse_id, shift_date)` 是唯一鍵 `(nurse_id, shift_date, shift_type)` 的前綴。
- 依據：現有索引多以 `patient_id` 開頭，成效儀表板與每日快照的查詢不帶病人，只能整表掃描；`nursing_records` 的時間欄排在長文字欄後面，掃描時要讀過溢位頁。以 15 床、一天約 45 次療程估，這幾張表一年各數千到兩萬列，目前掃一次在幾十毫秒內，兩三年後儀表板一次請求（兩期、各十多支查詢）才會到秒級。
- 做法：一份只加索引的遷移。工作量：小。預期效益：儀表板與快照的查詢時間不隨年數成長；不急。
- **修正（1205，迭代 46）**：加 11 個索引，遷移 `20261206100000_iteration46_query_indexes`（只加索引、不動資料，migrate diff 零漂移）。驗收（`verify-iteration46-D`）：11 個索引都在、`EXPLAIN` 用得到。細節在實作規格書 4.46

### DATA-O3 其他在記憶體去重的 distinct

- 位置：`rule.repository.ts:411-443`（三支，定時比對時跑）、`mahjong.repository.ts:94-103`、`album.repository.ts:201-206`、`handler.repository.ts:73-77`、`bedside.repository.ts:287-291`
- 依據：與 GAME-01 同一個成因（Prisma 的 `distinct` 在 SQLite 上是全部撈回來再去重）。`patientIdsWithAdequacy` 沒有任何條件，會撈整張 `adequacy_calculations`。
- 做法：改 `groupBy({ by: [...] })`。工作量：小。預期效益：回傳列數從「全部紀錄」降到「不同的病人數」。
- **修正（1205，迭代 46）**：規則三支（有臨床數值、有適足性、有標準版看板的病人）、麻將每日計數、相簿同伴計數、處理者近期護理師、床邊簽核後的建議清理改用 `groupBy`（規則三支加排序）。驗收（`verify-iteration46-D`）：7 組 `groupBy` 與 `distinct` 結果相同。細節在實作規格書 4.46

### DATA-O4 include 整列護理師

- 位置：`help-request.repository.ts:7-25`（一則求助帶最多 6 列完整的 `Nurse`）、`carousel-item.repository.ts:6-15`（病人端 `listPlayable` 每次取首頁都帶 3 列）、`device-binding.repository.ts:6-14`、`audit-log.repository.ts:7-9` 等以 `xxxBy: true` 帶出的地方
- 依據：`Nurse` 列含 `passwordHash`；目前靠 mapper 不輸出，但每次查詢都把雜湊讀進記憶體，日後有人把整列直接回傳就會外洩。
- 做法：定義共用的 `NURSE_BRIEF = { select: { id, workId, displayName, status } }` 取代 `true`。工作量：中（型別會連動 mapper）。預期效益：少一類外洩途徑，查詢結果也變小。
- **修正（1205，迭代 49）**：只做一部分：新增共用的 `NURSE_BRIEF`（識別碼、工號、姓名、狀態、角色），換掉 17 支 repository（班表、平板配對、稽核、備份、臨床數值、欄位對應、適足性、基準量測、床邊、跑馬燈、衛教、AI 呼叫、語音、功能開關、遊戲化、成效等）。還沒換：AI 工作（整列傳給 AI 閘道，要改型別）、求助、處理者、規則、營運參數、護理紀錄（迭代 47 的檔，收完再套）、SOP、導覽版位；登入守衛本來就要整列，不改。驗收（`verify-iteration49-H`）：班表與平板配對的護理師只有五欄、五支查詢的回應沒有密碼雜湊。細節在實作規格書 4.49

### DATA-O5 沒有留存或清除的資料表

- 位置：`ai_invocations.content_expires_at`（`ai-gateway.service.ts:189` 寫入，整個 `apps/api/src` 沒有任何依它清除 `prompt_text`、`output_text` 的程式）、`carousel_view_events`（只增不刪，病人端目前是否仍在送待查證）、`hospital_api_fetch_runs`（每 3 分鐘一列，一年約 17 萬列）、`nurse_sessions`（過期的不清）
- 依據：`device_connection_gaps` 有 365 天留存（`performance.repository.ts:475`），其餘沒有；遊戲與原音見 GAME-O3、AI-09。
- 做法：留存期限定案（Q-05）後，比照連線紀錄加每日清除；`content_expires_at` 到期就把兩個文字欄清空、保留其餘欄位。工作量：小。預期效益：主檔成長可預期，也讓「內容到期」這個欄位名實相符。
- **1213 使用者定**：IRB 送審稿 v3 定研究資料留到 2045-12-31，這幾張表不做時間型清除（抓取紀錄與連線狀態屬 IRB 的系統運作紀錄）；受試者要求的刪除（單則錄音、退出研究選刪除）排成迭代 53.2。`content_expires_at` 的清除照舊等 Q-05 第 3 題
- **修正（1214，迭代 53.2）**：照 1213 的決定不做時間型清除；受試者要求的刪除做成退出研究選刪除的整人刪除（登記後 24 小時、可取消，照共用清單在一個交易裡刪、稽核去識別、只留無識別墓碑）與事後刪單則錄音。驗收：`verify-iteration53-2` 步驟 2、5。細節在實作規格書 4.53.2

### DATA-O6 外鍵的刪除行為混用

- 位置：`schema.prisma:296`、`:369`、`:457`、`:517`（`patients → treatment_sessions → device_bindings → symptom_reports／help_requests → 原音` 一路 Cascade），同一批表指向 `patients`、`treatment_sessions` 的其他外鍵則是 NoAction
- 依據：目前 `apps/api/src` 沒有任何刪除病人、療程、綁定、平板的程式，所以沒有實際問題；但日後有人加「刪除平板」或手動清資料時，刪一台平板會連鎖刪掉它所有綁定底下的症狀回報與求助。
- 做法：臨床紀錄對上層一律改 Restrict，要刪就明確寫出順序。工作量：中（SQLite 要重建表，屬於 DATA-07 說的高風險遷移，不急）。預期效益：誤刪時得到錯誤而不是靜默連鎖。
- **修正（1205，迭代 49）**：七處連鎖刪除改 Restrict（療程→病人；平板配對→病人、平板、療程；症狀回報、求助→平板配對；求助原音→求助）。遷移 `20261208100200_iteration49_clinical_restrict` 重建 5 張表、資料不動；這是高風險遷移，院內換版前先備份並確認還原得起來（部署手冊換版那一節）。原型實測：舊遷移建庫每表一列 → 套新遷移 → 八張表列數不變、外鍵檢查 0。驗收（`verify-iteration49-H`）：刪病人與平板被擋、資料還在、外鍵刪除行為是 RESTRICT。細節在實作規格書 4.49

## 版本歷程

| 定版                                                                                       | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/notes/project-audit-data-layer-detail/) | 2026-12-23 | DATA-O5 補 1213 定案：依 IRB 不做時間型清除；DATA-O5 補修正（1214，迭代 53.2）：不做時間型清除，受試者要求的刪除做成整人刪除與刪單則錄音                                                                                                                                                                                                                        |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/project-audit-data-layer-detail/) | 2026-12-09 | DATA 各則補上修正紀錄：迭代 45 做完 DATA-04（同 CARE-03）、05、10、11，DATA-12 只做綁定解除一處；迭代 46 做完 DATA-02 與 DATA-O1～O3（互動式交易等待 10 秒、逾時 15 秒，28 支純讀取搬唯讀連線，加 11 個索引）；迭代 49 做完 DATA-09 備份逾期旗標、DATA-12 剩下的結算等三處、DATA-O6 七處連鎖刪除改 Restrict，DATA-O4 共用 `NURSE_BRIEF` 只換掉 17 支 repository |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-data-layer-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之四之一（資料層與遷移）完整版，共 12 則（中 6、低 6）與最佳化 6 則，沒有重大或高；38 份遷移與 schema 零漂移，問題集中在升級與還原腳本（資料庫超過 2 GiB 失敗、遷移前用新版讀寫、還原不檢查殘留檔）與求助狀態先讀後寫                                                                                                                  |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
