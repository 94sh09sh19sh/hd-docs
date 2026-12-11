# 全專案稽核與修正規劃之六之一：架構與跨切面效能（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之六：架構、效能與測試](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `ARCH`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/ARCH.md`。

______________________________________________________________________

## 摘要

- 共 10 則：重大 0、高 0、中 5、低 5；另有最佳化機會 6 則
- 類別：可維護性 4、架構 2、效能 2、效能／架構 1、測試缺口 1
- 沒有重大或高的發現；中的各則見總表
- 這一包沒有送獨立查證的發現，全部是稽核子代理自己的判斷
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 讀過：`apps/api/src/app.module.ts`、`main.ts`、`infra/prisma/*`（4 檔）、`common/date.util.ts`、`config/configuration.ts`（環境變數部分）、`config/time-zone.ts`（匯出）、所有排程與背景工作檔（`binding-expiry.task.ts`、`rules-sweep.task.ts`、`performance.module.ts`、`backup.service.ts`、`export-log.service.ts`、`hospital-sync.service.ts`／`hospital-lab-sync.service.ts` 的排程段、`bedside.service.ts` 巡檢段、`ai-job-queue.service.ts` 排程段）、`nav-item.guard.ts`、`feature-flag.guard.ts`、`static-server.ts` 標頭段、`operations.dto.ts`、`packages/shared/src/index.ts`、`package.json`（根、shared、三個 app）、`vite.config.ts`、病人端 `mahjong-sync.ts` 全檔與 `App.tsx` 輪詢段、`offline-shell.ts` 前景回報段、護理端 `realtime-context.tsx` 輪詢段、`Workbench.tsx` 重取段。
- 已有其他包量過、本包只引用的：PAT-O1、SEC-O1、SEC-O2、NCORE-O1、NCORE-O2、NCORE-O6、PAT-O2、AI-O1、AI-O4、GAME-01、TEST-01、TEST-04、TEST-05、DEPLOY-07、DEPLOY-09、DEPLOY-14、SEC-17。
- 沒做到：沒有實跑負載（請求數是讀程式推估）；建置產物是 11/24、11/25 的舊檔，沒有再建置一次；API 回應體積沒有逐支量；`DESIGN.md` 只看日期與用途，沒逐段比對。

## 發現總表

| 編號    | 類別       | 嚴重度 | 信心   | 查證 | 工作量 | 一句話                                                                            |
| ------- | ---------- | ------ | ------ | ---- | ------ | --------------------------------------------------------------------------------- |
| ARCH-01 | 效能／架構 | 中     | 已確認 | —    | 中     | 讀寫只有兩條單一連線，熱路徑全部排在寫入連線上                                    |
| ARCH-02 | 架構       | 中     | 已確認 | —    | 中     | 134 個 DTO 沒有一個綁 shared 的請求型別，契約漂移編譯器抓不到                     |
| ARCH-03 | 架構       | 中     | 已確認 | —    | 小～中 | 沒有全域例外過濾器與請求日誌，唯一鍵衝突多數變 500                                |
| ARCH-04 | 效能       | 中     | 很可能 | —    | —      | 平板佔 94% 請求；既有推送串流沒涵蓋求助與問卷狀態，護理端串流連著也照樣補拉       |
| ARCH-05 | 可維護性   | 中     | 已確認 | —    | 中     | 五支離線同步同一模式抄五次，錯誤分類已經分歧                                      |
| ARCH-06 | 效能       | 低     | 已確認 | —    | 小     | shared 是 `export *` 桶狀檔且沒標無副作用，病人端產物帶進成效、規則、營運參數程式 |
| ARCH-07 | 可維護性   | 低     | 已確認 | —    | 小     | shared 有 52 個沒人用的匯出、343 個只有後端用的值匯出                             |
| ARCH-08 | 可維護性   | 低     | 已確認 | —    | 中     | 「當地今天」有四種算出方式散在約 30 處，只靠啟動時區檢查讓它們剛好一致            |
| ARCH-09 | 可維護性   | 低     | 已確認 | —    | 小     | 根目錄 README 停在迭代 19，之後的模組一個字都沒有；沒有 lint 與格式化設定         |
| ARCH-10 | 測試缺口   | 低     | 已確認 | —    | 小     | 建置只型別檢查 `src`，後端與根目錄腳本沒有任何檢查入口                            |

## 發現明細

### ARCH-01 讀寫只有兩條單一連線，熱路徑全部排在寫入連線上

- 類別：效能／架構
- 嚴重度：中
- 信心：已確認（連線結構）／待查證（實際延遲，沒有實跑）
- 位置：`apps/api/src/infra/prisma/sqlite.ts:122-131`（`connection_limit=1`）、`apps/api/src/infra/prisma/read-only-prisma.service.ts:18`、`apps/api/src/infra/prisma/sqlite.ts:166-169`（WAL、`synchronous` 預設 FULL）
- 現況：寫入連線與唯讀連線各固定 1 條。46 個 repository 中只有 16 個注入唯讀連線（統計、報表、部分歷程）；平板 `GET /device/session`、`/symptom-reports/mine`、`/help-requests/mine`，護理端每個請求的身分查詢（SEC-O1）、總覽快照、簡易版 7 支端點都在寫入連線上。`performance.repository.ts` 一個檔裡 44 次用寫入連線、45 次用唯讀連線。
- 問題與觸發情境：Prisma 在單一連線下所有查詢排成一列。依 ARCH-04 的估算，40 床全綁定＋6 台護理端約每秒 44 個請求，平板每次 session 輪詢約 5 次查詢（SEC-O2），寫入連線每秒約 150～200 次查詢、其中約每秒 15 筆 FULL 同步寫入。任何一支慢查詢（例如 NCORE-O1 的全病人主檔、AI-O1 的內容快照整份重讀）排到前面，後面的求助寫入就跟著等；唯讀那條同理，GAME-01 一年期間的成效查詢會擋住所有其他報表。
- 影響：尖峰時（上機、交班）求助送出與總覽更新的延遲；目前床數小時不明顯，接院方全院資料後變大。
- 建議修法：先減量（ARCH-O1：平板節流寫入、改推送），再把純讀的熱路徑（裝置與護理師身分驗證、清單查詢）移到唯讀連線，並把唯讀連線放寬到 2～4 條（WAL 下多讀不互擋；PRAGMA 要逐條套用，`applyReaderPragmas` 需改成每條連線都設）。工作量：中。風險：讀寫分離後同一請求「寫完立刻讀」的路徑要留在寫入連線，否則讀到舊值。
- 驗證方式：加一支壓測腳本：模擬 40 台平板輪詢＋一支一年期成效查詢，量求助 `POST` 的 p95；改前改後對照。
- **修正（1205，迭代 46）**：唯讀連線改成 3 條（`SQLITE_READER_CONNECTIONS`，可設 1～4），每條各自一個單一連線的客戶端，呼叫端挑執行中查詢最少的；稽核查詢、護理端身分查詢、平板端、成效、內容與各遊戲的純讀取改走唯讀連線，寫入連線只留寫入與緊接著要寫的檢查讀取。壓測（40 台平板每秒輪詢、6 個護理端、每 300 毫秒一筆求助，唯讀連線上一直有 3 秒長查詢）：求助寫入 p95 3087 → 51 毫秒、平板輪詢 p95 6068 → 17 毫秒，錯誤 0。唯讀連線上不能用批次 `$transaction([...])`（目前沒人用）。驗收：`verify-iteration46-D`（53 項）、`-R`（65 項）、`-G`（52 項）。細節在實作規格書 4.46

### ARCH-02 134 個 DTO 沒有一個綁 shared 的請求型別，契約漂移編譯器抓不到

- 類別：架構
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/*/dto/*.dto.ts`（16 檔、1,438 行、134 個 `*Dto` 類別）；`packages/shared/src/*.ts`（79 個 `*Request` 介面）；實例 `apps/api/src/modules/operations/dto/operations.dto.ts:52` 對 `packages/shared/src/operations.ts:86`
- 現況：前端用 shared 的 `XxxRequest` 介面組請求，後端另寫 `XxxDto` 類別加 class-validator 裝飾器，再由全域 `ValidationPipe({ whitelist, forbidNonWhitelisted })` 擋多餘欄位。134 個 DTO 類別裡 `implements` 任何 shared 介面的是 0 個；名稱對得上（`XxxDto`↔`XxxRequest`）的有 77 對。shared 另有 16 個 `*Request` 介面完全沒人用（ARCH-07）。
- 問題與觸發情境：shared 介面加欄位、前端照送，後端 DTO 沒跟上，`forbidNonWhitelisted` 讓請求 400，型別檢查全部通過。NADMIN-01 就是這個情境：shared `UpsertHelpResolutionOptionRequest` 有 `hint`，DTO 沒有，停用／啟用按鈕一定失敗。反方向（DTO 加必填、shared 沒加）也一樣只在執行時才炸。
- 影響：每次改請求欄位都要記得改兩處；驗收腳本又多半只驗靜態文字（TEST-02），漏掉的機率高。
- 建議修法：77 對全部改成 `export class XxxDto implements XxxRequest`（可分批，從護理端系統管理與平板求助相關的先做）；其餘 57 個 DTO 補對應的 shared 介面或註明「只給腳本用」。工作量：中（機械性，但每一對要對一次 optional／nullable 寫法）。風險：`implements` 只檢查 DTO 是否「至少有」介面的欄位，DTO 多出的欄位不會被抓，可再加一支檢查腳本比對兩邊的鍵集合。
- 驗證方式：改完 `npm run build` 應該直接在 `UpsertHelpResolutionOptionDto` 報缺 `hint`；之後在 `check:all` 加鍵集合比對。
- **修正（1204，迭代 43）**：135 個 DTO 中 123 個 `implements` shared 型別、9 個以註解指定聯集契約、3 個註明沒有契約；新增 `scripts/check-dto-contract.mjs` 掛進 `check:all`。「改完 build 就報缺 hint」實測不成立（選填欄位 `implements` 不檢查），由鍵集合比對抓到並補上。細節在實作規格書 4.43

### ARCH-03 沒有全域例外過濾器與請求日誌，唯一鍵衝突多數變 500

- 類別：架構
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/main.ts:9-18`（只有 helmet、CORS、全域前綴）、`apps/api/src/app.module.ts:125-143`（只有 APP_PIPE 與 6 個 APP_GUARD，沒有 APP_FILTER、APP_INTERCEPTOR）；已知變 500 的位置：`modules/patients/patients.module.ts:44-51`（SEC 交接）、`modules/schedule/schedule.module.ts:92-108`（HOSP 交接）、`modules/content/content.service.ts:225`（AI-16、NADMIN 交接）
- 現況：`prisma/schema.prisma` 111 個 model、97 個唯一鍵；只有 13 個檔各自判斷 `P2002`（6 個 service、7 個 repository），其他寫入撞唯一鍵就是未處理例外。日誌只有 77 處 `this.logger.*`，都是 Nest 預設的純文字；沒有任何請求存取日誌、沒有請求識別碼，5xx 時伺服器端只有 Nest 預設的堆疊輸出。錯誤回應格式是 Nest 預設的 `{statusCode, message, error}`，前端直接把 `message` 顯示給使用者（PAT-02 的英文「Internal server error」就是從這裡來）。
- 問題與觸發情境：兩位護理師同時建同一筆（病歷號、排班、問卷版本）→ 第二位拿到 500 與英文訊息，而不是 409「已經有人建了」；平板求助 `createIfAbsent` 後續稽核或推送丟例外 → 回 500 但資料已寫入（PAT 交接）。出事時沒有請求識別碼，護理師回報的時間點對不到伺服器日誌。
- 影響：使用者看到難懂的錯誤、重試造成重複；現場排錯只能靠稽核表推測。
- 建議修法：加一個 `APP_FILTER`：`P2002`→409、`P2025`→404、其他未知錯誤→500 並統一中文訊息；加一個 `APP_INTERCEPTOR` 產生請求識別碼（放回應標頭 `X-Request-Id`）、記一行結構化存取日誌（方法、路由樣板、狀態碼、耗時、護理師 ID 或裝置序號；**不記查詢參數與本文**，避免病歷號進日誌）。工作量：小～中。風險：13 個已經自己接 P2002 的地方行為要維持（過濾器只接漏網的）。
- 驗證方式：擴充 API 驗收腳本：同一病歷號建兩次應回 409；檢查回應有 `X-Request-Id`，日誌同一行可找到。
- **修正（1204，迭代 43）**：全域例外過濾器（409／404／500 中文訊息帶識別碼）、請求識別碼中介層與一行一個請求的結構化日誌；壞掉的 JSON 本文仍回英文 400（在過濾器之前），留待之後。細節在實作規格書 4.43
- **修正（1205，迭代 50）**：剩下的做完：三個本文解析器包一層，解析失敗與本文太大回中文 400／413 並帶識別碼；請求識別碼中介層改在最前面掛，這類請求也有 `X-Request-Id` 與一行存取日誌；路徑參數解碼失敗（`%FF`）也回中文。驗收：`verify-iteration50-A`（6 種錯誤，21 項）。細節在實作規格書 4.50

### ARCH-04 平板佔 94% 請求；既有推送串流沒涵蓋求助與問卷狀態，護理端串流連著也照樣補拉

- 類別：效能
- 嚴重度：中
- 信心：很可能（讀程式推估，沒有實跑）
- 位置：`apps/patient-pwa/src/App.tsx:94`（3 秒）、`:293-313`（輪詢迴圈）、`:423`（60 秒首頁）；`apps/patient-pwa/src/offline-shell.ts:82`（30 秒前景回報）；`apps/nurse-pwa/src/realtime-context.tsx:16`、`:236`（不論串流是否連著都每 15 秒 `overview`＋`hospitalSyncStatus`）；`apps/nurse-pwa/src/connection-status.tsx:24`（15 秒健康檢查）；`apps/nurse-pwa/src/simple/Workbench.tsx:48`（15 秒 7 支）；`packages/shared/src/hospital-api.ts:498-502`（平板推送事件只有 HELLO、SESSION_CHANGED、VITALS_UPDATED、PING）
- 現況（輪詢總表，每分鐘請求數）：
- 已綁定平板：session 20（每次都寫 `touchLastSeen`）、問卷清單 20、求助清單 20、前景回報 2（每次都寫）、首頁 1 → 約 63 次，其中寫入約 22 次（35%）。未綁定平板約 22 次。小本子／小撇步開著再加 20（PAT-15）。
- 護理端專業版（含總覽螢幕）：overview 4、院方同步狀態 4、健康檢查 4、開關 1、意見連結 1、規則待審 1 → 約 15 次；總覽螢幕另加花瓶 1。
- 護理端簡易版：上面 15 次＋7 支端點每 15 秒 28 次 → 約 43 次；草稿產生中每 3 秒再加（NCORE-O1、NADMIN-O3）。
- 其他短期輪詢：AI 工作 1 秒（`ai-job.tsx:5`，只在等待中）、床邊建議 10 秒、平板管理 15 秒、跑馬燈草稿 3 秒。
- 估算：40 床全綁定＋4 台專業版＋2 台簡易版 ≈ 2,520＋60＋86 ≈ 2,670 次／分（約每秒 44 次），寫入約 880 次／分（33%），平板佔 94%。
- 問題與觸發情境：平板每 3 秒拉兩份清單，是為了看到「護理師接手、結案」與「問卷已收」；但這兩件事後端都知道何時發生，推送串流（`DeviceEventsService`）已經是現成通道，只是沒有對應事件。護理端串流 `HELLO` 就帶完整快照、之後逐筆推 `PATIENT_STATE`／`HELP_REQUEST`，卻仍無條件每 15 秒補拉一次快照。
- 影響：ARCH-01 的寫入連線負載有九成來自平板；平板電量與 WebView 連線數（PAT-07）也受影響。
- 建議修法：見 ARCH-O1。可由推送取代的：平板兩份清單（加 `HELP_UPDATED`、`SYMPTOM_ACCEPTED` 事件，不帶內容、平板收到再取，符合現有「推送不帶數值」原則）、平板 session 輪詢（串流連著時拉長到 30 秒保底）、護理端 overview 補拉（只在串流斷線時跑）、院方同步狀態（已有 `HOSPITAL_SYNC` 事件）。
- 驗證方式：在模擬環境開 3 台平板，比對改前改後 1 分鐘的 API 存取數（需要 ARCH-O3 的存取日誌）。
- **修正（1205，迭代 46）**：平板改推送為主：求助的接手、到達、結案、補改結果、取消推 `HELP_UPDATED`，問卷新寫入推 `SYMPTOM_ACCEPTED`（只有類型與伺服器時間，不帶內容），平板收到才重取清單；護理端的總覽與院方同步補拉只在串流斷線時跑。已綁定平板每分鐘請求約 63 → 9。驗收：`verify-iteration46-R`。細節在實作規格書 4.46

### ARCH-05 五支離線同步同一模式抄五次，錯誤分類已經分歧

- 類別：可維護性
- 嚴重度：中
- 信心：已確認
- 位置：`apps/patient-pwa/src/mahjong-sync.ts`（132 行）、`connect-dots-sync.ts`（155）、`album-sync.ts`（166）、`garden-sync.ts`（219）、`symptom-sync.ts`（162）；呼叫端 `apps/patient-pwa/src/App.tsx:250-253`
- 現況：四款遊戲各自實作「本機快取讀寫、rebase、`inFlight` 串接的 flush、錯誤分類（5xx 留著、4xx 丟掉改用伺服器版、401/403 當離線）、load、act」。把遊戲名稱換成同一個字後，麻將與連點成畫只差 89 行、與相簿只差 101 行，差異幾乎都是 `apply*Action` 的參數。問卷那一支用另一套分類：400 與 5xx 都移出佇列（PAT-03）。換人時 App 依序呼叫 4 支 flush 再清佇列。
- 問題與觸發情境：修一個同步錯誤要改四到五處；PAT-03（問卷遇 5xx 被丟掉）就是抄寫時分類不一致的結果，PAT-08（輪詢等在補送鏈後面）、PAT-14（連點拿到同一序號）也都要在每一支各修一次。第五款遊戲上線時會再抄一次。
- 影響：病人端離線資料的可靠度取決於每一份抄本是否同步修正。
- 建議修法：抽一支泛型 `createGameSync<State, Action>({ gameCode, cacheKey, apply, submit, fetch, maxBatch })`，四款遊戲各剩 20～40 行設定；錯誤分類收成一個 `classifyDeviceError()`（與 PAT-O4 同一件事），問卷沿用同一個分類。工作量：中。風險：花園多了送花與 `flushThenClearGarden` 清整個遊戲佇列的特例，要保留成掛鉤。
- 驗證方式：既有遊戲驗收腳本（迭代 21～29）全部重跑；加一支離線補送測試：模擬 5xx 時四款遊戲與問卷都保留佇列。
- **修正（1205，迭代 46）**：四款遊戲的離線同步抽成共用的 `createGameSync`（`game-sync.ts`），各款只剩設定與特例（麻將 132 → 57 行、連點成畫 155 → 74、相簿 166 → 89、花園 219 → 150）；錯誤分類統一走 `classifyDeviceError`，四款遇 408、429 以前當 4xx 丟掉、現在留佇列再送（與問卷一致）。換人時的補送清單沒有收成一支（`App.tsx` 那幾行被五支驗收逐字比對，也和輪詢段同時在改），第五款遊戲上線仍要在 `App.tsx` 加兩行。驗收：`verify-iteration46-F`。細節在實作規格書 4.46
- **修正（1205，迭代 50）**：換人時的補送收成一支：新檔 `game-flush.ts` 一張表列四款，輪詢與換人兩處各剩一行，換人時先補送、最後清佇列，一款丟例外不擋其他款；七支驗收的逐字比對改看新結構。驗收：`verify-iteration50` 第 5 步直接跑 `game-flush.ts`。細節在實作規格書 4.50

### ARCH-06 shared 是 `export *` 桶狀檔且沒標無副作用，病人端產物帶進成效、規則、營運參數程式

- 類別：效能
- 嚴重度：低
- 信心：已確認（以 11/24 的產物驗證；再建置一次後比例可能略有不同）
- 位置：`packages/shared/src/index.ts:1-29`、`packages/shared/package.json`（沒有 `sideEffects`）、`apps/patient-pwa/dist/assets/index-Bg7IXFy7.js`（656,683 位元組）
- 現況：病人端原始碼從 shared 匯入 134 個值符號，**沒有一個**來自 performance、rules、operations、platform、data-export；但在病人端產物裡抽各檔 40 個中文字串比對，命中 performance 22、rules 24、operations 35、platform 24、data-export 2。原因是這幾檔頂層有 `Object.fromEntries`、`.map` 算出的常數（performance 7 處、rules 3、operations 14、platform 4），打包器無法證明沒有副作用就整段保留。估計病人端產物約一半（約 32 萬位元組）來自 shared，其中約 11 萬位元組是病人端用不到的。`zh-tw-data.ts`（4,004 行）沒有進產物，`garden-art-*` 是病人端真的要用的。
- 問題與觸發情境：平板每次換版要下載並預先快取（PAT-O2）；護理師用的規則門檻說明、績效計算定義也跟著送到病床邊的平板。內容不是祕密，主要是體積與解析時間。
- 影響：平板首次載入與換版；10 吋平板在 WebView 解析 650 KB 的時間。
- 建議修法：見 ARCH-O5。最小改法：`packages/shared/package.json` 加 `"sideEffects": false`，頂層計算常數加 `/*#__PURE__*/` 或改成函式內延遲計算。工作量：小。風險：若 shared 有真正依賴載入順序的頂層程式（目前沒看到），標了會被刪；改完要跑病人端遊戲驗收。
- 驗證方式：再建置一次後用 `arch-tools/shared-in-bundle.mjs` 量，performance／rules 命中應接近 0。
- **修正（1205，迭代 46）**：`packages/shared` 加 `sideEffects: false`，19 檔頂層計算常數（99 處）加 `/*#__PURE__*/`，不刪匯出、不改值。病人端主包 668.70 → 595.21 kB（gzip 196.60 → 約 173），抽 40 句比對：成效、規則、營運、平台、導覽、護理、衛教的程式在病人端產物的命中全部歸 0（剩下的是病人端真的在用的遊戲與語音）。護理端另做路由分割（NCORE-O2）。驗收：`verify-iteration46-F` 步驟 4。細節在實作規格書 4.46

### ARCH-07 shared 有 52 個沒人用的匯出、343 個只有後端用的值匯出

- 類別：可維護性
- 嚴重度：低
- 信心：已確認（以識別字出現次數判定，動態取用不在範圍）
- 位置：`packages/shared/src/*.ts`（1,261 個匯出：831 值、430 型別）
- 現況：只在自己定義處出現的 52 個（值 36，例如 `NURSE_STATUSES`、`OPERATIONAL_SETTING_KEYS`、`HELP_REQUEST_CATEGORIES`、`marqueeText`；型別 16，多數是後端改用 DTO 後沒刪的 `*Request`）；只在 shared 內部用卻匯出的 140 個；只有驗收或種子腳本用的 9 個；值匯出中只有 API 用、兩個前端都不用的 343 個（performance 46、platform 28、rules 27、operations 24、hospital-api 21、constants 21…）。
- 問題與觸發情境：迭代殘留讓人以為某常數還在用而不敢改；後端專用邏輯放在前後端共用套件，連帶造成 ARCH-06。
- 影響：開發速度與產物體積，不影響行為。
- 建議修法：刪 36 個死值與 16 個死型別；把 343 個後端專用值逐步移到 `@hd/shared/server` 子路徑（`exports` 加一個入口），前端不匯入那個入口。工作量：小（刪）＋中（拆入口）。風險：驗收腳本用正規表示式比對原始碼文字（TEST-02），刪常數可能讓靜態驗收失敗，要一起改。
- 驗證方式：`npm run build` 通過；`arch-tools/shared-dead.mjs` 再跑一次死匯出為 0。
- **修正（1205，迭代 46）**：**只做一部分**。做了：重新計數後刪掉 37 個只在定義處出現的死匯出；新增 `@hd/shared/server` 入口，搬 85 個只有後端用的值（performance 36、rules 17、operations 15、platform 17），主入口不轉出、兩個前端 0 檔匯入；43 支後端原始碼與 6 支驗收腳本的匯入已改。沒做：其餘 26 檔共 266 個後端專用值（其中 114 個被 shared 內部的函式用到，要連同函式逐一判斷後才能搬），留待之後。搬入口對產物大小無影響（ARCH-06 已讓打包器搖掉），是結構分離。驗收：`verify-iteration46-P2`（59 項）。細節在實作規格書 4.46
- **修正（1205，迭代 50）**：其餘 266 個這次也沒做（量大、低嚴重度），另排。理由在實作規格書 4.50

### ARCH-08 「當地今天」有四種算出方式散在約 30 處，只靠啟動時區檢查讓它們剛好一致

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 位置：主機時區取值 `apps/api/src/common/date.util.ts:28`、`modules/ops/backup.service.ts:81`、`modules/rules/evaluators.ts:506`；寫死 +8 小時 `modules/performance/metric-calc.ts:46`、`modules/help-requests/help-bedside.service.ts:27`、`modules/hospital-sync/hospital-api.format.ts:388`（全專案 14 處）；寫死 `Asia/Taipei` 的 Intl 格式 `common/date.util.ts:37`（14 處）；前端用瀏覽器時區 `apps/nurse-pwa/src/components.tsx:108`、`:121`、`pages/ShiftsPage.tsx:644`、`packages/shared/src/operations.ts:1134`
- 現況：後端「今天」有主機時區 getter、+8 位移、Intl 三種寫法；前端再用瀏覽器時區算一次。`config/configuration.ts:241` 在啟動時要求主機時區是 Asia/Taipei，否則拒絕啟動，所以三種後端寫法目前一致。`date.util.ts:20-27` 的註解記錄 0928 曾因用 UTC 取日期出事。
- 問題與觸發情境：護理站電腦時區設錯（英文版 Windows 預設 UTC 或美西）→ 前端 `today()` 與後端不同天，凌晨或深夜查排班、總覽會差一天；後端若日後把時區檢查放寬（例如模擬環境），+8 與主機時區兩派會在 00:00～08:00 分家，成效「今天」與綁定「今天」不同天。
- 影響：跨午夜的班次（NCORE-05 是同類問題）。
- 建議修法：shared 提供唯一的 `localDayOf(at, timeZone)`，後端用設定的時區、前端用伺服器回傳的時區（`HELLO` 已帶 `serverTime`，可再帶時區），刪掉散落的 +8 與 getter 版本。工作量：中。風險：牽涉排班唯一鍵，需逐處對照。
- 驗證方式：把護理端電腦時區改成 UTC，凌晨 1 點開排班頁與總覽，日期應與伺服器一致。
- **修正（1205，迭代 46）**：新增 `packages/shared/src/local-day.ts`（`localDayOf`、`localTodayOf`、`localPartsOf` 等），後端時區統一由 `loadConfig()` 寫入設定，約 20 處分散的「當地今天」改呼叫它，登入、`auth/me`、HELLO 帶 `timeZone` 讓護理端用同一時區。唯一刻意的行為修正：對外報表 CSV 的核准日原本取 UTC 日期，台北凌晨 0～8 點核准會差一天，改為當地日期。驗收（`verify-iteration46-P2`）：台北 00:00～08:00 與 16:00～24:00 每 15 分鐘加換日前後，61 天共 4,347 點，26 組算式新舊全部相同；主機時區改美西時舊寫法有 2,169 點差一天、新寫法不變；紐約換日光節約、印度、尼泊爾全年對 Intl 相同。留待：護理端 `datetime-local` 輸入框預設值與 `toLocaleString` 類顯示仍用瀏覽器時區（要送出端一起改）；病人端時鐘固定台北（原本就不看平板時區）。細節在實作規格書 4.46
- **修正（1205，迭代 50）**：護理端留待的那一半做完：13 處輸入框預設值與送出、13 處顯示改用 `server-time-zone.ts` 的新函式，照伺服器時區，與護理站電腦的時區無關（電腦設成 UTC 時以前差 8 小時）。驗收：`verify-iteration50` 第 4 步（台北、UTC、美西三種電腦時區結果相同、288 點來回）。細節在實作規格書 4.50

### ARCH-09 根目錄 README 停在迭代 19，之後的模組一個字都沒有；沒有 lint 與格式化設定

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 位置：`README.md`（74 KB，最後修改 2026-10-07）、`DESIGN.md`（37 KB，2026-09-27，標明「迭代 14 參考用」）、根目錄（沒有 eslint、prettier、biome、editorconfig 任何設定檔）
- 現況：README 最大的迭代編號是 19，之後 286 個 commit；`speech`、`connect-dots`、`album`、`mahjong`、`garden`、按住說話、床邊對話、相簿、麻將、連點成畫出現 0 次；開頭仍寫「三層輪播內容」、架構段仍寫「閒置輪播與檔案匯入」，迭代 16 已改成本次透析面板與跑馬燈。正面：型別逃生口幾乎為零（`any` 1 處在 `packages/shared/src/rules.ts`、`@ts-ignore`／`as unknown as`／`eslint-disable` 0），四個 tsconfig 都開 `strict`。
- 問題與觸發情境：新進成員或子代理照 README 找模組會找錯；沒有 lint 就沒有自動抓 `no-floating-promises`、React hooks 相依陣列漏寫這類錯（NCORE-12、NADMIN-02 的舊請求覆蓋新資料有一部分是 hooks 相依問題）。
- 影響：開發效率；hooks 類錯誤只能靠人審。
- 建議修法：README 縮成 1～2 頁的入口（目錄結構、模組表、指令），其餘指向 `docs/index.md`；加最小 ESLint 設定，只開 `@typescript-eslint/no-floating-promises` 與 `react-hooks/exhaustive-deps` 兩條，先以警告模式跑。工作量：小。風險：`exhaustive-deps` 第一次會有大量警告，先只看新改的檔。
- 驗證方式：README 模組表與 `app.module.ts` 的 imports 數一致（可加進 `docs:check`）。
- **修正（1205，迭代 50）**：README 前半做完：74 KB 縮成約 100 行的開發入口，後端模組表 42 列由 `verify-iteration50` 第 3 步對照 `modules` 資料夾與 `app.module.ts` 的匯入。lint 沒做：要新增 ESLint 一組開發相依，待決定。細節在實作規格書 4.50

### ARCH-10 建置只型別檢查 `src`，後端與根目錄腳本沒有任何檢查入口

- 類別：測試缺口
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/tsconfig.build.json:4`（exclude `scripts`、`prisma`）、`apps/api/tsconfig.json:24`（include 有 scripts，但沒有任何指令用它）、根目錄 `package.json`（142 個指令：verify 102、check 8、docs 11、db 3；沒有 `typecheck`、`lint`、`test`）
- 現況：根 `build` 依序 `build:shared`→`@hd/api`（`nest build`，只檢查 `src`）→ nurse（`tsc -b && vite build`）→ patient（同）。`apps/api/scripts` 56 個檔中，`.ts` 驗收腳本由 `ts-node --project tsconfig.json` 執行（54 個指令，沒有 transpile-only），**跑的當下**才型別檢查；`data-export.mjs`、`db-update.mjs` 這類 `.mjs` 與根目錄 `scripts/` 80 個 `.mjs` 完全沒有型別檢查。沒有 CI（TEST-04）。
- 問題與觸發情境：shared 改了型別或欄位，`npm run build` 全綠，但驗收腳本要到下次有人跑那一支才報型別錯，`data-export.mjs`（正式環境取出資料用）則要到執行時才炸；TEST-05 的「拿舊 dist 驗新程式」也是同一個缺口。只靠人記得跑的檢查：`check:all`、`docs:check`、`check:egress`、`check:container`、102 支 verify。
- 影響：迭代收尾時才集中發現，或到院內執行取出指令時才發現。
- 建議修法：加 `typecheck` 指令：`tsc --noEmit -p apps/api/tsconfig.json`（含 scripts）＋兩個前端 `tsc -b --noEmit`；把它與 `check:all` 串成一個入口，寫進 hd-docs 收尾流程；與 TEST-O2 的 `verify:all` 合併。工作量：小。風險：第一次跑可能冒出一批腳本型別錯，要先清。
- 驗證方式：故意在 shared 刪一個驗收腳本用到的欄位，`npm run typecheck` 應失敗。
- **修正（1204，迭代 43）**：`npm run typecheck` 含後端驗收腳本與兩個前端，串進 `npm run gate`；根目錄 `.mjs` 仍沒有型別檢查。細節在實作規格書 4.43
- **修正（1205，迭代 50）**：根目錄與後端 `scripts/` 的 `.mjs` 有了入口 `npm run typecheck:scripts`（allowJs＋checkJs）；121 個錯清到 23 個（正式環境用的資料取出與資料庫更新等已清），剩下都在舊的驗收腳本，**還沒接進 gate**，清完才接。細節在實作規格書 4.50

## 最佳化機會

只能做五件時的建議順序（O1～O5），O6 為順手項。

### ARCH-O1 平板改推送為主、輪詢為輔，並節流兩個固定寫入（對應 ARCH-04、ARCH-01）

- 位置：`apps/api/src/modules/realtime/device-events.service.ts:26`、`apps/patient-pwa/src/App.tsx:94`、`:194-208`、`apps/api/src/modules/binding/binding.service.ts:377`、`apps/api/src/modules/devices/devices.service.ts:298`、`apps/nurse-pwa/src/realtime-context.tsx:236`
- 依據：ARCH-04 估算平板佔 94% 請求、寫入連線負載九成來自平板。
- 做法：（1）`DeviceStreamEvent` 加 `HELP_UPDATED`、`SYMPTOM_ACCEPTED`（不帶內容），在求助接手、結案、取消與問卷寫入後發；平板收到才拉清單，串流連著時清單與 session 改 30 秒保底；（2）`touchLastSeen` 與前景回報在記憶體記上次寫入時間，30 秒內不重寫（SEC-O2）；（3）護理端 overview 補拉只在串流斷線時跑。
- 工作量：中（2～3 天）。風險：推送掉包時要靠 30 秒保底；PAT-17（串流沒有心跳逾時）要一起修，否則靜默斷線後只剩保底。
- 預期效益：40 床情境從約 2,670 次／分降到約 450 次／分（每台平板約 9 次：session 與兩份清單各 2 次保底、前景 2、首頁 1）、寫入從約 880 次／分降到約 160 次／分；求助狀態回到平板的延遲從最多 3 秒變成推送即時。
- **修正（1205，迭代 46）**：與 ARCH-04、SEC-O2、PAT-17 一起做：推送新事件、平板串流連著時 session 與兩份清單改 30 秒保底（串流斷線、回到可見、`SESSION_CHANGED` 立刻補跑一次）、`touchLastSeen` 與前景回報 30 秒內不重寫、護理端總覽補拉只在斷線時跑。40 床全綁定加 4 專業版加 2 簡易版：約 2,670 → 約 420 次／分，寫入約 880 → 約 160（稽核預估約 450、約 160，實際略好）。驗收：`verify-iteration46-R`。細節在實作規格書 4.46

### ARCH-O2 DTO 一律 `implements` shared 請求型別，加鍵集合比對（對應 ARCH-02）

- 位置：`apps/api/src/modules/*/dto/*.dto.ts`（134 類別）、`packages/shared/src`（79 介面）
- 依據：0 個 DTO 綁型別；NADMIN-01 已實際出事。
- 做法：77 對名稱相符的直接補 `implements`；新增 `scripts/check-dto-contract.mjs` 用 TypeScript 編譯器 API 比對兩邊欄位名稱集合，掛進 `check:all`。
- 工作量：中（1～2 天）。預期效益：前後端欄位不一致在建置時就失敗，這類 400 不再進到現場。

### ARCH-O3 全域例外過濾器＋請求識別碼＋結構化存取日誌（對應 ARCH-03）

- 位置：`apps/api/src/app.module.ts:125`、新增 `apps/api/src/common/filters/`、`common/interceptors/`
- 依據：97 個唯一鍵只有 13 檔有接；現場排錯（deploy-relay 流程）沒有請求識別碼可對。
- 做法：見 ARCH-03 建議修法；日誌只記路由樣板與 ID，不記本文與查詢參數；同時讓健康檢查端點回傳版本與資料庫延遲，供 DEPLOY-09 的容器健康檢查使用。
- 工作量：小～中（1 天）。預期效益：併發衝突回 409 與中文訊息；現場回報能用識別碼對到日誌；之後量 ARCH-O1 效果有依據。

### ARCH-O4 一鍵檢查入口：型別（含腳本）＋check＋分層 verify（對應 ARCH-10、TEST-04、TEST-05）

- 位置：根 `package.json`、`scripts/check-all.mjs`
- 依據：142 個指令、102 支 verify、沒有 CI；腳本不在型別檢查範圍。
- 做法：`npm run gate` = `build:shared`（保證 dist 是新的）→ `typecheck`（含 `apps/api/scripts`）→ `check:all` → 不需要 Docker 與模擬院方 API 的 verify 子集；收尾流程與 commit 前跑它。之後有 CI 時直接搬過去。
- 工作量：小（半天～1 天，不含清第一次冒出的錯）。預期效益：把「只靠人記得」的檢查收成一個指令。

### ARCH-O5 shared 拆入口並標無副作用，前端路由分割（對應 ARCH-06、ARCH-07、NCORE-O2）

- 位置：`packages/shared/package.json`、`packages/shared/src/index.ts`、兩個前端 `vite.config.ts`
- 依據：病人端產物約 11 萬位元組用不到；護理端 857 KB 單一檔（NCORE-O2）。
- 做法：`sideEffects:false`＋頂層常數標純；`exports` 加 `./server` 入口放 343 個後端專用值；護理端按路由 `React.lazy` 分割（系統管理、成效、獎勵這幾頁最大：`SystemContentPanel.tsx` 1,168 行、`PerformancePage.tsx` 1,131、`SystemPage.tsx` 1,105）。
- 工作量：小（標無副作用）＋中（拆入口、路由分割）。預期效益：病人端產物約少六分之一；護理端首屏只載入總覽相關程式。院內網路快，效益主要在平板換版與舊電腦解析時間，所以排第五。

### ARCH-O6 遊戲同步泛型化（對應 ARCH-05）

- 位置：`apps/patient-pwa/src/*-sync.ts`
- 做法：見 ARCH-05。與 PAT-O4、PAT-03 一起做最省工。
- 工作量：中。預期效益：五支 834 行收成約 250 行，同步錯誤修一次就全部生效。
- **修正（1205，迭代 46）**：同 ARCH-05（四款遊戲接上 `createGameSync`，問卷同步迭代 40 已用同一套分類，本次重測）。驗收：`verify-iteration46-F`。細節在實作規格書 4.46

### 排程工作總表（問題 4，供上面各則引用）

| 工作                                                                                                                                                                                                                             | 位置                                                                                           | 頻率                                    | 防重疊                                            | 啟動時         | 寫入壓力                           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------- | -------------- | ---------------------------------- |
| 綁定逾時掃描                                                                                                                                                                                                                     | `modules/binding/binding-expiry.task.ts:20`                                                    | 60 秒（`BINDING_EXPIRY_SWEEP_SECONDS`） | 有 `running`                                      | 第一個 60 秒   | 只有到期才寫                       |
| 規則定時比對                                                                                                                                                                                                                     | `modules/rules/rules-sweep.task.ts:23`                                                         | 180 秒                                  | 有                                                | 第一個 180 秒  | 開關全關只讀開關                   |
| 每日指標快照＋連線紀錄清理                                                                                                                                                                                                       | `modules/performance/performance.module.ts:31`                                                 | 啟動立即＋每 60 分                      | 有                                                | 立即           | 缺日才寫                           |
| 每日備份                                                                                                                                                                                                                         | `modules/ops/backup.service.ts:76`                                                             | `@Cron` 每分鐘比對時刻                  | 有 `running`                                      | 否             | 另開連線 `VACUUM INTO`，不佔主連線 |
| 取出紀錄收集                                                                                                                                                                                                                     | `modules/ops/export-log.service.ts:152`                                                        | 啟動＋每小時                            | 有 `collecting`                                   | 立即           | 新紀錄才寫                         |
| 院方資料同步                                                                                                                                                                                                                     | `modules/hospital-sync/hospital-sync.service.ts:228`                                           | 啟動 5 秒後＋營運參數（預設 3 分）      | `setTimeout` 串接，不會重疊；手動同步合併到同一次 | 5 秒           | 每輪可能大量寫（療程、生命徵象）   |
| 檢驗資料讀檔                                                                                                                                                                                                                     | `modules/hospital-sync/hospital-lab-sync.service.ts:215`                                       | 啟動 20 秒後＋預設 30 分                | 同上                                              | 20 秒          | 有新檔才寫                         |
| 床邊錄音巡檢                                                                                                                                                                                                                     | `modules/speech/bedside.service.ts:105`                                                        | 5 秒                                    | 沒有旗標，但停止動作是條件更新                    | 立即           | 每次 2 次讀（AI-O4），開關關著也跑 |
| AI 背景佇列                                                                                                                                                                                                                      | `modules/ai-jobs/ai-job-queue.service.ts`                                                      | 事件驅動（建立工作時 kick）             | 單一序列（AI-03）                                 | 立即撿回未完成 | 每件工作數次寫                     |
| SSE 心跳                                                                                                                                                                                                                         | `modules/realtime/realtime.controller.ts:52`、`modules/binding/device-stream.controller.ts:35` | 20 秒（每條串流）                       | 不適用                                            | 不適用         | 無                                 |
| - 結論：排程本身都有防重疊、啟動時錯開（0、5、20 秒），不是 SQLite 壓力來源；壓力來源是 ARCH-04 的請求輪詢。啟動時另有約 18 個 `OnApplicationBootstrap`／`OnModuleInit` 讀庫或種資料，全部排在同一條寫入連線上，只影響啟動時間。 |                                                                                                |                                         |                                                   |                |                                    |

## 版本歷程

| 定版                                                                                           | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1209                                                                                           | 2026-12-09 | ARCH-01～10 補上修正紀錄：迭代 43 做完 DTO 綁 shared 型別加鍵集合比對（ARCH-02）、全域例外過濾器與請求日誌（ARCH-03）、`npm run typecheck` 串進 gate（ARCH-10）；迭代 46 做完唯讀連線改 3 條（ARCH-01）、平板改推送為主（ARCH-04）、四款遊戲共用 `createGameSync`（ARCH-05）、shared 標無副作用（ARCH-06）、「當地今天」統一成 `local-day.ts`（ARCH-08），ARCH-07 刪 37 個死匯出、搬 85 個到 `@hd/shared/server`；迭代 50 補完壞 JSON 本文回中文 400、換人補送收成 `game-flush.ts`、護理端輸入框與顯示照伺服器時區、README 縮成開發入口、`typecheck:scripts` 入口（剩 23 個錯沒接 gate），ARCH-07 其餘 266 個另排 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-arch-structure-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之六之一（架構與跨切面效能）完整版，共 10 則（中 5、低 5）與最佳化 6 則，沒有重大或高；重點是平板輪詢量、只有一條寫入連線、前後端契約沒有編譯期保護、沒有全域例外過濾器；請求數是讀程式推估、沒有實測                                                                                                                                                                                                                                                                                                                                                                                    |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
