# 完整手動測試手冊之一：API 路由表

上層文件：《[完整手動測試手冊](manual-test-guide.md)》§09 · API 附錄（怎麼帶憑證、`h1`、`h2` 兩項仍在主手冊）

> **收入方式：永久收入**（1015 起）。路由表原本在主手冊 §09，整張搬來這裡，**往後只在本頁維護**。
>
> **怎麼維護**：新迭代加了端點就在下表補列，拿掉的加刪除線並註明哪個迭代拿掉；路由數**照後端啟動時印出的清單重數**（數 `Mapped {` 的行數），不要只累加。數字一改，下方說明、主手冊檔頭「對應版本」與 §09 第一段三處一起改。

## 摘要

- 主手冊 §09 路由表的永久收入（1015 起），往後只在本頁維護
- 目前 269 條，逐條對齊後端啟動時印出的清單（數 `Mapped {` 的行數；1214 照原始碼路由裝飾器重數也是 269）；迭代 55 加 2 條（收案名單、登記收案）、迭代 53.2 加 5 條（錄音那一列與刪單則、研究參與、退出研究、取消刪除）、迭代 53.1 加 2 條（數值範圍的讀與改）、迭代 53 加 1 條（院方已有結束體重時的「還在透析」）、迭代 52 加 2 條（伺服器憑證、外殼安裝檔核對值）、迭代 49 加 1 條（撤下衛教）、迭代 51 加 4 條（帳號清單、停用、恢復、重設密碼）；迭代 47 加 1 條（換班時選接手同事），迭代 48 沒有增減
- 每一列寫方法與路徑、需要的權限、說明；拿掉的端點加刪除線並註明哪個迭代拿掉
- 新迭代加了端點就補列；數字一改，本頁說明、主手冊檔頭與 §09 第一段三處一起改
- 怎麼帶憑證與 `h1`、`h2` 兩項仍在主手冊 §09

---

> 表中各迭代的操作步驟分別在[迭代 3](iteration-3.md)～[迭代 53](iteration-53.md) 各分冊（索引見[主手冊 §13](manual-test-guide.md#13--迭代-3-53-分冊)）。本表逐條對齊後端啟動時印出的路由清單（目前 267 條；1214 迭代 53.2 加 5 條（`GET`、`POST erase` `/help-requests/:id/recordings`，`GET /patients/:id/research`、`POST …/research/withdrawal`、`POST …/research/cancel-erasure`），照原始碼的路由裝飾器整份重數（`@Get／@Post／@Patch／@Put／@Delete／@Sse` 從迭代 53.1 的 262 變 267），沒有拿掉的端點；1213 迭代 53.1 加 2 條（`GET`、`PUT /clinical-value-ranges`），照後端啟動清單重數 262；1213 迭代 53 加 1 條（`POST /treatment-sessions/:id/discharge-hold/overrule`），用全新的資料庫在行程內起一次後端重數（`Mapped {` 260 行），與上一次的 259 加 1 一致，迭代 50 之後沒有拿掉的端點；1205 迭代 52 加 2 條（`GET /ops/transport-security`、`GET /devices/shell-package`），照原始碼的路由裝飾器整份重數 259，迭代 50 沒有增減；1205 迭代 49 加 1 條（`POST /education/contents/:id/withdraw`）、迭代 51 加 4 條（`GET /nurses/accounts`、`POST /nurses/:id/suspend`、`/reactivate`、`/reset-password`），照原始碼的路由裝飾器整份重數：迭代 47、48 commit 之後是 252、迭代 49、51 改完是 257，差的就是這五條，沒有拿掉的端點；1205 迭代 47 加 1 條（`GET /shifts/colleagues`），迭代 48 沒有增減，照原始碼的路由裝飾器整份重數：`@Get／@Post／@Patch／@Put／@Delete／@Sse` 在迭代 46 收尾的版本是 251、在迭代 47、48 都 commit 之後是 252，差的就是這一條，沒有拿掉的端點；1205 迭代 46 加 1 條（`GET /carousel/items/history`），用全新的資料庫起一次後端重數（`Mapped {` 251 行），與上一次的 250 加 1 一致，沒有拿掉的端點；1204 迭代 45 加 1 條（`GET /sop/queries/:id`），照原始碼的路由裝飾器重數：`@Get／@Post／@Patch／@Put／@Delete` 從 247 變 248，加 2 支 `@Sse` 共 250，與上一次的 249 加 1 一致，沒有拿掉的端點；1204 迭代 44 加 1 條（`/devices/:id/rotate-key`），用全新的資料庫起一次後端重數（`Mapped {` 249 行），與表一致，迭代 37～43 沒有動到路由；1125 迭代 36 加 3 條（`/operational-text-settings` 兩支、`/nurse-feedback-link`），用開發機的資料庫起一次後端重數（`Mapped {` 248 行），與表一致；1125 迭代 35 加 9 條（`/device/help-requests/:id/bedside` 四支、`/help-requests/:id/bedside-transcript`、`/bedside-suggestions/:id/added`、`/staff-speech-consents` 三支），用全新的資料庫起一次後端重數（`Mapped {` 245 行），與表一致；1124 迭代 34 加 6 條（`/device/help-requests/:id/voice` 三支、`/speech-consents` 三支），照 `demo:patient` 後端啟動時印出的清單重數（`Mapped {` 236 行），與表一致；1124 迭代 33 加 2 條（`PATCH /device/help-requests/:id`、`POST /device/help-requests/dismissed`），照原始碼的路由裝飾器整份重數 230（同一個數法在迭代 33 之前是 228，與上一次的清單一致），同日迭代 32.2、32.3 沒有動到路由；1111 迭代 32 加 2 條（`/hospital-sync/lab-runs`、`/hospital-sync/lab-run`），同日迭代 32.1 沒有動到路由；1028 迭代 31 加 2 條（`/rules/norm-profile/:patientId`），照清單重數過（`Mapped {` 226 行），與表一致；1028 迭代 30 沒有動到路由；1027 迭代 29 加 2 條（`/device/games/connect-dots`），照清單重數過（`Mapped {` 224 行），與表一致；1027 迭代 28 加 1 條（`/ops/exports`），照清單重數過（`Mapped {` 222 行），與表一致；1018 迭代 27 沒有動到後端的路由，沒有增減；1018 迭代 26.3 加 6 條（`/handlers`）、26.2 加 1 條（可列印版），照清單重數過（`Mapped {` 221 行），與表一致；1018 迭代 25 加 4 條、照清單重數過（`Mapped {` 214 行），與表一致；1018 迭代 24.4 加 1 條、照清單重數過（`Mapped {` 210 行），與表一致；1011 迭代 23 加 6 條、照清單重數過（`Mapped {` 209 行），與表一致；1011 迭代 22 加 6 條、照清單重數過（`Mapped {` 203 行），與表一致；1010 迭代 21 加 8 條、照清單重數過（`Mapped {` 197 行），與表一致；迭代 20 加 8 條；迭代 19 加 23 條；迭代 18.1 加一條、迭代 18 加九條、迭代 17.8 加兩條；**1010 迭代 18.1 收尾時照清單重數一次**：之前寫的 146 條少算了 11 條，表裡也漏列迭代 15 的「確認下機」，已補上；1005 補齊迭代 10～17 新增的 22 條，1006 迭代 17.1 拿掉一條）；日後新增端點時，以那份清單為準回頭補這張表。

| 方法／路徑 | 需要的權限 | 說明 |
|---|---|---|
| `POST /api/auth/register` | 公開 | 護理師註冊申請 |
| `POST /api/auth/login` | 公開 | 登入，回傳 JWT。1213 迭代 53.1 起主管重設的臨時密碼超過 7 天，帳密對了也回 401 `TEMPORARY_PASSWORD_EXPIRED`（不算連錯）；已用臨時密碼登入的那一段過期後，每個請求回同一個 401 |
| `POST /api/auth/logout` | 登入態 | 撤銷本次權杖 |
| `POST /api/auth/change-password` | 登入態 | 撤銷該帳號所有權杖 |
| `GET /api/auth/me` | 登入態 | 取得自己的檔案與權限清單 |
| `GET /api/nurses/pending` | nurse:approve | 待審核清單 |
| `GET /api/nurses` | nurse:approve | 全部帳號 |
| `POST /api/nurses/:id/approve` | nurse:approve | 核准 |
| `POST /api/nurses/:id/reject` | nurse:approve | 駁回（需 reason） |
| `PATCH /api/nurses/:id/permissions` | nurse:grant-permission | 調整角色／審核權限。迭代 51 起可指派「總覽螢幕（顯示用）」 |
| `GET /api/nurses/accounts` | nurse:account-manage | （迭代 51）帳號清單，給停用、恢復、重設密碼用；護理長與護理站管理者有這個權限 |
| `POST /api/nurses/:id/suspend` | nurse:account-manage | （迭代 51）停用（理由選填）：那個帳號所有登入立刻失效、之後登入被擋；不能對自己、系統帳號、最高權限（除非自己也是）與權限比自己大的帳號 |
| `POST /api/nurses/:id/reactivate` | nurse:account-manage | （迭代 51）恢復停用的帳號，原密碼照用 |
| `POST /api/nurses/:id/reset-password` | nurse:account-manage | （迭代 51）重設密碼：回臨時密碼一次、所有登入失效，本人登入後只能先改密碼。1213 迭代 53.1 起臨時密碼 7 天內有效，帳號清單帶 `temporaryPasswordExpiresAt` |
| `GET /api/patients` | 登入態 | 病人清單 |
| `POST /api/patients` | patient:manage | 建立病人 |
| `GET /api/devices` | 登入態 | 平板清單（指派時需要） |
| `POST /api/devices` | device:manage | 註冊平板，回傳一次性金鑰 |
| `GET /api/devices/mdm/console` | device:manage | 模擬 MDM 控制台狀態 |
| `POST /api/devices/:id/mdm/enroll` | device:manage | MDM 註冊 |
| `POST /api/devices/:id/mdm/unenroll` | device:manage | MDM 解除註冊 |
| `POST /api/devices/:id/mdm/lock` | device:manage | 遠端鎖定 |
| `POST /api/devices/:id/mdm/unlock` | device:manage | 解除鎖定 |
| `POST /api/devices/:id/mdm/kiosk` | device:manage | 設定 Kiosk 網址 |
| `GET /api/treatment-sessions?date=` | 登入態 | 當日排班 |
| `POST /api/treatment-sessions` | schedule:manage | 建立排班 |
| `POST /api/treatment-sessions/:id/cancel` | schedule:manage | **取消排班（UI 未提供）** |
| `GET /api/bindings` | 登入態 | 近期綁定紀錄 |
| `POST /api/bindings` | binding:manage | 指派平板 |
| `POST /api/bindings/:id/release` | binding:manage | 解除（reason: MANUAL_RELEASE ／ NORMAL_DISCHARGE）。1213 迭代 53 起這次綁定還沒人接手的求助不取消（記 `bindingReleasedAt`、留在清單上標「平板已收回」），已接手的照舊取消；院方已有結束體重待確認時，這一支就是「確認下機」、會清掉待確認 |
| `GET /api/device/session` | 裝置金鑰 | 平板輪詢綁定狀態 |
| `GET /api/device/session/context` | 裝置＋Token | 取得本次綁定病人資料 |
| `POST /api/device/session/cleared` | 裝置金鑰 | 回報本地資料已清除 |
| `POST /api/device/symptom-reports` | 裝置＋Token | 送出症狀問卷 |
| `GET /api/device/symptom-reports/mine` | 裝置＋Token | 本次綁定已送出的回報 |
| `POST /api/device/help-requests` | 裝置＋Token | 送出求助。迭代 45 起同一次綁定、還沒人接手、類別與急迫度相同、沒帶說明或說明相同的，併進原本那一則（回 `duplicate`、`merged` 都是 true，護理端再響一次）。1213 迭代 53 起同類別還沒人接手的一律併：急迫度較高就往上調（只升不降，回 `severityRaised`）、附註不同接在後面，接起來超過 300 字另建；回應帶 `nurseOnline`（目前有沒有護理端開著） |
| `GET /api/device/help-requests/mine` | 裝置＋Token | 本次綁定的求助狀態。1213 迭代 53 起每一則帶 `nurseOnline` |
| `PATCH /api/device/help-requests/:id` | 裝置＋Token | 迭代 33：送出之後改同一則（類別、急迫度、說明）；只改這次綁定、還沒結案的 |
| `POST /api/device/help-requests/dismissed` | 裝置＋Token | 迭代 33：倒數期間按回首頁（開了又關），只記一筆稽核、回 204 |
| `POST /api/device/help-requests/:id/voice` | 裝置＋Token | 迭代 34：按下「按住說話」（`clientId` 重送不重複）；擋開關、倒數、錄音同意、「其他」、這次綁定沒結案的、三次用完 |
| `POST /api/device/help-requests/:id/voice/:recordingId/chunks` | 裝置＋Token | 迭代 34：一秒一段的原音（base64 的 16 kHz 16 位元 PCM，最多 32000 位元組）；同一個序號只存一次 |
| `POST /api/device/help-requests/:id/voice/:recordingId/finish` | 裝置＋Token | 迭代 34：放開；少收的段回 409 與 `missing`，收齊了送語音閘道轉寫、接進同一則的說明；重送照上一次的結果回 |
| `POST /api/device/help-requests/:id/bedside` | 裝置＋Token | 迭代 35：求助送出後問「錄不錄床邊對話」；擋開關、病人錄音同意、類別（臨床組與「還沒選」）、這次綁定沒結案的、那一床此刻當班的負責護理師都登記了同意（1125「整台」）。重問拿回同一列與下一個序號 |
| `POST /api/device/help-requests/:id/bedside/:recordingId/chunks` | 裝置＋Token | 迭代 35：一秒一段的原音（格式同迭代 34）；同一個序號只存一次；回 `recording: false` 表示後端已經停了 |
| `POST /api/device/help-requests/:id/bedside/:recordingId/stop` | 裝置＋Token | 迭代 35：「結束記錄」；停了排進整段處理 |
| `POST /api/device/help-requests/:id/bedside/:recordingId/discard` | 裝置＋Token | 迭代 35：「不要記錄」；連這一則已收的原音、逐字稿、建議、推估一起刪，只留一列；記稽核 |
| `GET /api/symptom-reports/treatment-session/:treatmentSessionId` | patient:monitor | 某次療程的所有回報 |
| `GET /api/symptom-reports/trend/:patientId` | patient:monitor | 症狀趨勢摘要。迭代 47 起天數只收 1～365 的整數，其他回 400 |
| `GET /api/help-requests?status=` | patient:monitor | 通報清單（含趨勢摘要） |
| `GET /api/help-requests/:id` | patient:monitor | 單筆通報 |
| `POST /api/help-requests/:id/acknowledge` | help-request:handle | 接手。1018 迭代 25.2 起簡易版只在床邊前速覽的「我接手」呼叫（點紅框只開速覽）。迭代 26.3 起可帶 `handlerNurseId`（「獎勵制度」開著時按名字就是接手；關著時帶了回 409、指名的人不在名單上回 400） |
| `POST /api/help-requests/:id/resolve` | help-request:handle | 處理完成。1018 迭代 25.3 起臨床組（結果不是「病人自行取消」）在同一個交易裡建立「求助處置」護理紀錄草稿，建不起來時整筆不成立（409）。迭代 26.3 起可帶 `handlerNurseId`（接手時沒指名的在結案補選） |
| `POST /api/help-requests/:id/cancel` | help-request:handle | 取消。迭代 45 起接手、到達、結案、取消都改成「只改指定狀態」：別台先接手、結案或取消時回 409（`code` 是 `HELP_REQUEST_STATE_CHANGED`、帶目前狀態；以前「已由某人接手」與對已結案、已取消再操作是 400），重複登記到達仍是 400 |
| `GET /api/overview?date=` | patient:monitor | 多病人即時總覽。迭代 51 起總覽螢幕顯示用帳號也讀得到（唯讀角色開放這一支） |
| `GET /api/realtime/stream` | patient:monitor | 即時串流（SSE，不是一般的 JSON 回應）。迭代 51 起總覽螢幕顯示用帳號也連得上。迭代 47 起登出、改密碼、帳號停用、登入階段到期時串流結束；對端不收、排隊超過上限的連線會被切斷 |
| `GET /api/audit-logs` | audit:read | 稽核軌跡（可篩 action／deviceSerialNo／日期／分頁） |
| `GET /api/health` | 公開 | 健康檢查，不需要任何憑證 |
| `GET /api/feature-flags/enabled` | 登入態（唯讀角色亦可） | （迭代 3）目前開著的功能開關，前端用來決定要不要畫出入口 |
| `GET /api/feature-flags` | feature-flag:manage | （迭代 3）十個開關的完整狀態與開啟條件 |
| `PUT /api/feature-flags/:key` | feature-flag:manage | （迭代 3）切換開關（需 reason；AI 那兩項另需 system:configure） |
| `GET /api/ai/status` | system:configure | （迭代 3）目前供應者、健康檢查與可用模型 |
| `POST /api/ai/test-invocations` | system:configure＋AI 開關 | （迭代 3）介面層連線測試，走與正式功能相同的閘道 |
| `GET /api/ai/invocations` | ai-invocation:read（唯讀角色亦可） | （迭代 3）AI 呼叫紀錄 |
| `GET /api/ops/database` | backup:manage | （迭代 3）SQLite 必開設定與檔案大小（**不含檔案路徑**） |
| `GET /api/ops/runtime` | backup:manage | （迭代 7）服務實際跑在哪個時區、哪個帳號底下，Prisma 引擎是不是自帶的 |
| `GET /api/ops/updates` | backup:manage | （迭代 7）歷次版本更新紀錄；由更新腳本寫入，這裡只讀 |
| `GET /api/ops/exports` | backup:manage | （迭代 28）資料取出紀錄；取出指令留在備份目錄的紀錄由後端收進來，這裡只讀。**取出本身沒有端點**（DEP-47） |
| `GET /api/ops/transport-security` | backup:manage | （迭代 52）病人端、護理端正在送的伺服器憑證：到期日、剩幾天、等級（OK／WARNING／CRITICAL／EXPIRED／UNREACHABLE）、涵蓋的名稱；`?refresh=1` 立刻重測，否則沿用一小時內的結果 |
| `GET /api/backups` | backup:manage | （迭代 3）備份歷程 |
| `POST /api/backups` | backup:manage | （迭代 3）立即線上備份（`VACUUM INTO`） |
| `POST /api/clinical-values/manual-entries` | clinical-value:manage | （迭代 3）人工輸入臨床數值，整批全有或全無 |
| `GET /api/clinical-values` | patient:monitor | （迭代 3）臨床數值清單（含被覆蓋的前一版）。迭代 46 起多兩個選填查詢：`codes`（逗號分隔的大寫代號，只回這幾種）、`since`（台北日期 `YYYY-MM-DD`，只回資料時間在那天 00:00 以後的）；都不帶時照舊回整份，格式不對回 400 |
| `GET /api/clinical-value-imports` | clinical-value:manage | （迭代 3）最近的匯入批次 |
| `GET /api/ai-jobs/:id` | patient:monitor | （迭代 4）背景工作進度 |
| `GET /api/education/patients/:patientId` | patient:monitor | （迭代 4）衛教內容、完成紀錄、測驗與知識點 |
| `POST /api/education/contents` | education:manage＋AI 開關 | （迭代 4）產生個人化衛教，排入佇列 |
| `POST /api/education/discharge-summaries` | education:manage＋AI 開關 | （迭代 4）產生離院衛教重點，排入佇列 |
| `POST /api/education/contents/:id/approve` | education:manage | （迭代 4）核可，病人端可見。迭代 26.3 起可帶 `handlerNurseId`（審閱的人） |
| `POST /api/education/contents/:id/reject` | education:manage | （迭代 4）退回（需 note）。迭代 26.3 起可帶 `handlerNurseId` |
| `POST /api/education/contents/:id/withdraw` | education:manage | （迭代 49）撤下已核可的衛教（原因必填 300 字內），病人端不再顯示；不是已核可的回 409 |
| `GET /api/device/education` | 裝置＋Token | （迭代 4）已核可的衛教內容與適性測驗題目 |
| `POST /api/device/education/contents/:id/complete` | 裝置＋Token | （迭代 4）我看完了 |
| `POST /api/device/quiz-attempts` | 裝置＋Token | （迭代 4）送出測驗作答 |
| `POST /api/device/feedback-responses` | 裝置＋Token | （迭代 4）送出情緒／滿意度回饋 |
| `GET /api/device/feedback-responses/mine` | 裝置＋Token | （迭代 4）本次療程是否已填 |
| `GET /api/psychosocial/overview` | patient:monitor | （迭代 4）心理社會彙總 |
| `GET /api/psychosocial/patients/:patientId` | patient:monitor | （迭代 4）單一病人的回饋與暫定規則比對 |
| `GET /api/adequacy/patients/:patientId` | patient:monitor | （迭代 4）透析適足性趨勢。1005 起受「需要抽血數值的功能」開關控制，預設關閉 |
| `POST /api/adequacy/calculations` | clinical-value:manage | （迭代 4）計算 URR 與 spKt/V。同上 |
| `GET /api/nursing-records?treatmentSessionId=` | patient:monitor | （迭代 4）護理記錄清單 |
| `GET /api/nursing-records/:id` | patient:monitor | （迭代 4）單筆護理記錄 |
| `POST /api/nursing-records/events` | nursing-record:write | （迭代 4）以快速範本建立事件記錄 |
| `POST /api/nursing-records/prefills` | nursing-record:write | （迭代 4）依病人自報建立預填草稿。迭代 47 起同一份自報第二次回 409（同時到也只建一筆） |
| `POST /api/nursing-records/:id/ai-draft` | nursing-record:write＋AI 開關 | （迭代 4）AI 草擬初稿，排入佇列。迭代 39 起記錄建立時已自動排，這一支留作重試 |
| `POST /api/nursing-records/:id/sign` | nursing-record:write | （迭代 4）簽核，之後不可修改。迭代 17.8 起有格式的記錄送 `sections`（只送 `finalText` 時照段名拆回）。迭代 26.3 起可帶 `handlerNurseId`：求助處置紀錄指的是那一次求助的處理者，其他紀錄是簽核的人 |
| `POST /api/nursing-records/:id/post-vitals` | nursing-record:write | （迭代 17.8）把事件時間之後的院方量測補進反應那一段（只有草稿） |
| `POST /api/nursing-records/:id/copied` | patient:monitor | （迭代 17.8）按了複製：只寫稽核（整份或哪一段），不送內容 |
| `GET /api/sop/documents` | sop:query | （迭代 4）收錄的文件 |
| `POST /api/sop/queries` | sop:query | （迭代 4）SOP／藥品劑量查詢。迭代 45 起要問模型的查詢當下只回原文段落、結果標「正在產生回答」（`outcome` 是 `PENDING`），回答用下一支輪詢；同一位護理師同時只能一題在等（409） |
| `GET /api/sop/queries/:id` | sop:query | （迭代 45）輪詢一題 SOP 查詢的結果，直到不是「正在產生回答」；只看得到自己問的，別人的回 404 |
| `POST /api/help-requests/:id/arrive` | help-request:handle | （迭代 5）登記到達床邊時間，只能登記一次 |
| `GET /api/help-requests/follow-ups/open` | patient:monitor | （迭代 5）待追蹤事項清單 |
| `POST /api/help-requests/follow-ups/:followUpId/close` | help-request:handle | （迭代 5）結束追蹤事項（完成或取消）。迭代 26.3 起完成時可帶 `handlerNurseId` |
| `GET /api/help-resolution-options` | 登入態 | （迭代 5）結案畫面用：只有啟用中的處理方式與處理結果 |
| `GET /api/help-resolution-options/all` | operational-setting:manage | （迭代 5）設定畫面用：含已停用者 |
| `PUT /api/help-resolution-options` | operational-setting:manage | （迭代 5）新增或停用一個選項（代號限大寫英數與底線）。迭代 47 起修改時沒帶小字就沿用原本的，明確送 null 才清 |
| `GET /api/operational-settings` | 登入態 | （迭代 5）營運參數現值（再發判定期間、勞動條件上下限、輪播門檻等） |
| `GET /api/clinical-value-ranges` | 登入態 | （迭代 53.1，清冊 Q-43 第 4 題）院方數值的可能範圍（四個值）與人工輸入的允許範圍（十個值）：目前範圍、預設、改過沒有、最後變更的人與時間；所有護理端帳號都讀得到（人工輸入的錯誤訊息照新範圍寫） |
| `PUT /api/clinical-value-ranges` | operational-setting:manage | （迭代 53.1）改一種數值的一組範圍：本文 `{ code, kind, min, max, reason }`，上下限是十進位字串、小數位數照數值定義、下限要小於上限、不能負數；理由 2～500 字；`min`、`max` 都給 null＝回到預設（刪掉那一列）。稽核 `CLINICAL_VALUE_RANGE_UPDATED` 寫前後範圍與理由；改完後端判斷與驗證馬上照新的 |
| `PUT /api/operational-settings/:key` | operational-setting:manage | （迭代 5）調整某一項營運參數（**理由必填**）。迭代 47 起與相關參數互相矛盾（例如連點成畫標準版起晚於止）回 400 並寫出兩個值；不存在的鍵（含 `constructor` 這類名稱）回 404 |
| `GET /api/operational-text-settings` | operational-setting:manage | （迭代 36）文字的營運參數（目前只有意見表單網址）：現值、依據、最後變更 |
| `PUT /api/operational-text-settings/:key` | operational-setting:manage | （迭代 36）改意見表單網址（**理由必填**）；空白＝入口不出現；只收 `https://`、500 字以內、沒有空白與帳密；記稽核（新舊值） |
| `GET /api/nurse-feedback-link` | 登入態（含唯讀角色） | （迭代 36）護理端導覽列「意見」的網址，只有 `{ url }`；沒填或壞的網址回 `null`；平板的身分拿不到 |
| `GET /api/shifts?from=&to=` | 登入態 | （迭代 5）班表；一般護理師只讀得到自己的班 |
| `POST /api/shifts` | shift:manage | （迭代 5）手動建立班次，違反勞動條件即擋下 |
| `POST /api/shifts/imports` | shift:manage | （迭代 5）班表檔案匯入，整批全有或全無。迭代 48 起這一支的本文上限放寬到 512 KB |
| `POST /api/shifts/:id/beds` | shift:manage | （迭代 5）指定當班負責床位（整組取代，不累加） |
| `POST /api/shifts/:id/cancel` | shift:manage | （迭代 5）取消班次（轉為已取消，不從表上消失） |
| `GET /api/shifts/change-requests` | 登入態 | （迭代 5）調班申請；一般護理師只看得到自己送出的 |
| `GET /api/shifts/colleagues` | 登入態 | （迭代 47）換班「接手的人」選單：啟用中、角色為護理師／組長／護理長、不含自己，只回 id 與姓名、依筆畫排；不要求 shift:manage。班表版位關著時跟整個 `/shifts` 一起 404 |
| `POST /api/shifts/change-requests` | 登入態 | （迭代 5）提出調班申請，**只能對自己的班次**。迭代 47 起換班的接手人照上一支的條件擋（停用或唯讀角色回 404） |
| `POST /api/shifts/change-requests/:id/decide` | shift:manage | （迭代 5）核准或駁回調班申請 |
| `GET /api/baselines/metrics` | 登入態 | （迭代 5）五條成效指標的定義與量測方式 |
| `GET /api/baselines/overview` | 登入態 | （迭代 5）建檔進度：還差幾項、哪幾項只有估算值 |
| `GET /api/baselines` | 登入態 | （迭代 5）歷次建檔紀錄（含已被取代的） |
| `POST /api/baselines` | baseline:manage | （迭代 5）建檔一條成效基準（背書者必填） |
| ~~`GET /api/device/carousel`~~ | 裝置＋Token | （迭代 6）本次綁定的輪播內容與行為參數。**迭代 16 拿掉**，改為 `GET /api/device/home` |
| ~~`POST /api/device/carousel/view-events`~~ | 裝置＋Token | （迭代 6）回報瀏覽事件。**迭代 16 拿掉**，改為 `POST /api/device/marquee/plays` |
| `GET /api/carousel/items` | carousel-content:manage | （迭代 6）跑馬燈內容清單（含已下架；迭代 17 起含待核准與核准狀態）。迭代 46 起退回與產生失敗的只帶最近 30 天（以最後更新時間算），更早的用下一支分頁看 |
| `GET /api/carousel/items/history` | carousel-content:manage | （迭代 46）30 天以前退回與產生失敗的跑馬燈內容，由新到舊分頁；查詢 `offset`、`limit`（1～100，預設 20），回 `{ items, total, nextOffset }`（沒有下一頁時 `nextOffset` 是 null）；開關關著的種類照清單規則不列 |
| `POST /api/carousel/items` | carousel-content:manage | （迭代 6）新增或修改跑馬燈內容（帶 id 為修改）；迭代 17 起新增的一律待核准，護理師沒有 AI 時用它寫公告；迭代 39 起多收 `itemKind`（公告或院內衛教）與 `topicCode`（院內衛教必填），AI 開不開都用它寫 |
| `GET /api/carousel/view-stats?days=` | carousel-content:manage | （迭代 6）依卡片種類彙總的瀏覽狀況 |
| `POST /api/clinical-values/file-imports` | clinical-value:manage | （迭代 6）Excel／CSV 匯入，整批全有或全無。迭代 48 起這一支的本文上限放寬到 3 MB（檔案 2 MB 的 base64），檔案超過 2 MB 回中文「檔案超過 2 MB 上限，請分批匯入」；其他端點照舊 100 KB |
| `GET /api/import-field-mappings` | clinical-value:manage | （迭代 6）匯入欄位對應設定 |
| `PUT /api/import-field-mappings/:targetField` | clinical-value:manage | （迭代 6）修改某一個欄位的對應名稱或啟停用 |
| `GET /api/navigation` | 登入態 | （迭代 9）護理端畫導覽列用的清單。**關閉的功能不會出現在這裡** |
| `GET /api/navigation/placements` | nav-placement:manage | （迭代 9）設定畫面用：含關閉的功能、目前版位與上一次的理由 |
| `PUT /api/navigation/placements/:key` | nav-placement:manage | （迭代 9）改一項功能的版位（主列／更多選單／關閉），**理由必填** |
| `GET /api/content/help-categories` | 登入態 | （迭代 9）求助類別（只有啟用中的），畫面上顯示文字用 |
| `GET /api/content/help-categories/all` | content:manage | （迭代 9）求助類別全部，含已停用 |
| `PUT /api/content/help-categories` | content:manage | （迭代 9）新增或修改一個求助類別（帶識別碼為修改）。迭代 47 起顯示文字去空白後不能空；既有類別從臨床組改到非臨床組要帶 `confirmGroupChange: true`，沒帶回 409 說明後果；稽核寫組別與預設急迫度的前後值 |
| `GET /api/content/questionnaire` | 登入態 | （迭代 9）目前生效的透析前問卷與它的版本號 |
| `PUT /api/content/questionnaire/items` | content:manage | （迭代 9）改一題問卷題目，**整份複製成新版本再套上改動** |
| `GET /api/content/quiz-bank` | 登入態 | （迭代 9）目前生效的衛教題庫與知識點 |
| `PUT /api/content/quiz-topics` | content:manage | （迭代 9）新增或修改一個衛教知識點 |
| `PUT /api/content/quiz-questions` | content:manage | （迭代 9）改一題題庫題目，版本號跟著遞增 |
| `GET /api/content/feedback-form` | 登入態 | （迭代 9）目前生效的回饋題目與三個門檻 |
| `PUT /api/content/feedback-items` | content:manage | （迭代 9）改一題回饋題目，版本號跟著遞增 |
| `GET /api/content/other-usage` | content:manage | （迭代 9）「其他」被選用的次數；用得太多代表清單不夠用 |
| `GET /api/education/topics` | education:manage | （迭代 9）產生衛教內容時可選的主題（停用的不出現） |
| `GET /api/device/content/questionnaire` | 裝置＋Token | （迭代 9）平板取問卷題目；取到之後存在本機供離線使用 |
| `GET /api/device/content/help-categories` | 裝置＋Token | （迭代 9）平板取求助類別；改過的文字下一次取得就生效 |
| `POST /api/device/foreground` | 裝置金鑰 | （迭代 10）平板回報是否在最上層、是否釘選；迭代 12 起附外殼版本與契約版本 |
| `GET /api/device/shell-contract` | 公開 | （迭代 12）外殼契約版本握手。路徑與回應格式任何版本都不得變更 |
| `GET /api/beds` | 登入態 | （迭代 14）床位清單 |
| `PUT /api/beds` | operational-setting:manage | （迭代 14）調整床位清單；有病人正在治療的床拿不掉 |
| `POST /api/devices/:id/bed` | device:manage | （迭代 14）平板換床（簡易版拖曳） |
| `GET /api/devices/shell-package` | device:manage | （迭代 52）外殼安裝檔的核對值：後端讀病人端下載頁旁的 `shell.json`，三個 SHA-256 要是 64 碼十六進位，不對整份不收；護理端「新增裝置」顯示，佈建平板時以這裡為準 |
| `POST /api/devices/:id/rotate-key` | device:manage | （迭代 44）重發平板金鑰：新金鑰只回一次、舊金鑰立即失效、寫稽核（`DEVICE_KEY_ROTATED`）；綁著病人時綁定保留、那次綁定的 Session Token 一起作廢，平板重新掃佈建 QR code 後恢復；報廢的回 400 |
| `PUT /api/carousel/items/:id/targets` | carousel-content:manage | （迭代 14）指定在哪幾床播 |
| `POST /api/help-requests/:id/outcome` | help-request:handle | （迭代 14）結案後補改處理結果。1018 迭代 25.3 起還沒簽核、沒改套範本的求助處置草稿跟著重組。1213 迭代 53 起改成需要草稿的結果時沒有草稿就補建、作廢過的恢復；改成「病人自行取消」時護理師沒動過的草稿作廢（內容不刪） |
| `POST /api/treatment-sessions/:id/reopen` | schedule:manage | （迭代 14.2）重新開啟今天已下機或取消的排班，沿用同一筆 |
| `POST /api/treatment-sessions/:id/complete` | binding:manage | （迭代 15）確認下機：沒有綁定平板的療程（待確認下機）；簡易版與專業版共用。1010 才補進這張表 |
| `POST /api/treatment-sessions/:id/discharge-hold/overrule` | binding:manage | （迭代 53，稽核 HOSP-07）院方已有結束體重、平板先不解除（待確認下機）時按「還在透析」：本文 `{ weightPostX10 }` 帶畫面上看到的那個值，記成被否決的值、清掉待確認，之後院方給同一個值不再觸發；值已換或已處理回 409；稽核 `HOSPITAL_DISCHARGE_OVERRULED`。「確認下機」走原本的解除綁定。簡易版與專業版排班主控台共用 |
| `GET /api/hospital-sync/status` | patient:monitor | （迭代 15）院方資料最後一次更新、是否超過提示時間。迭代 49 起快取到下一輪結束或 10 秒；迭代 51 起總覽螢幕顯示用帳號也讀得到 |
| `GET /api/hospital-sync/runs` | operational-setting:manage | （迭代 15）最近幾次抓取的結果（不含回應內容） |
| `POST /api/hospital-sync/run` | ~~operational-setting:manage~~ patient:monitor | （迭代 15）手動再抓一次。**迭代 17.2 起一般護理師也能按**：簡易版病人框的重新整理就是這一支。迭代 32 起讀檔模式下就是馬上重讀一次檔 |
| `GET /api/hospital-sync/lab-runs` | operational-setting:manage | （迭代 32）最近幾次讀院方檢驗資料的結果（只有筆數與原因，不含病歷號與檢驗值） |
| `POST /api/hospital-sync/lab-run` | operational-setting:manage | （迭代 32）馬上讀一次院方檢驗資料 |
| ~~`PUT /api/patients/:id/preferred-device`~~ | ~~binding:manage~~ | ~~（迭代 15）把平板配給病人，之後他每次透析自動接上~~ **迭代 17.1 拿掉**：平板每次透析由護理師配（`POST /api/bindings`） |
| `GET /api/patients/:id/latest-vital` | nursing-record:write | （迭代 15）院方最近一筆血壓，低血壓處置範本帶入用 |
| `GET /api/device/stream` | 裝置金鑰 | （迭代 15）平板的 SSE：只通知「療程變了」「有新數值」，不帶數值 |
| `GET /api/device/home` | 裝置＋Token | （迭代 16）病人端首頁：本次透析面板、跑馬燈與行為參數、問卷是否到期 |
| `POST /api/device/marquee/plays` | 裝置＋Token | （迭代 16）每播完一則記一筆播放（不含病人） |
| `GET /api/carousel/draft-topics` | carousel-content:manage | （迭代 17）可以要草稿的衛教主題 |
| `POST /api/carousel/drafts` | carousel-content:manage | （迭代 17）要一份 AI 草稿；AI 總開關關閉時不存在。迭代 39 起只收「你知道嗎」，公告與院內衛教回 400 |
| `POST /api/carousel/items/:id/approve` | carousel-content:manage | （迭代 17）核准即上架，可帶修改與播放床位；超過標題 12 字、內容 60 字擋下。迭代 26.3 起可帶 `handlerNurseId`（審閱的人）。迭代 47 起上下架時間沒改不帶、送 `null` 清掉、送新值改掉 |
| `POST /api/carousel/items/:id/reject` | carousel-content:manage | （迭代 17）退回（產生中的也能取消；迭代 39 起產生失敗的也能收起，衛教退回不再自動補一份）。迭代 26.3 起可帶 `handlerNurseId`（產生中的取消不記） |
| `POST /api/carousel/items/:id/reopen` | carousel-content:manage | （迭代 17）撤回成待核准，病人端立刻收不到 |
| `PUT /api/carousel/items/:id/schedule` | carousel-content:manage | （迭代 17）上下架時間 |
| `GET /api/rules/admin` | feature-flag:manage | （迭代 18）書面確認閘門的狀態、每一條判斷規則與它的版本。不跟著開關擋 |
| `PUT /api/rules/gate` | system:configure | （迭代 18.1）登記（文號＋理由）或取消登記（理由）書面確認閘門；狀態沒變回 409；寫稽核。迭代 18 時閘門在主機設定檔 |
| `POST /api/rules/definitions/:id/versions` | system:configure | （迭代 18）以舊版為底建立新版本（草稿）；範本有結論式的字、門檻超出範圍、劑量調整參考沒有條文都擋下 |
| `PUT /api/rules/versions/:id` | system:configure | （迭代 18）修改**還沒被用過**的草稿；用過的回 409 |
| `POST /api/rules/versions/:id/activate` | system:configure | （迭代 18）標為生效；沒有書面依據出處回 409，同一條規則原本生效的那一版同時停用 |
| `GET /api/rules/outputs/pending` | patient:monitor | （迭代 18）符合、還沒有人檢視的輸出（即時總覽的待檢視）；四項開關全關時 404 |
| `GET /api/rules/outputs?patientId=` | patient:monitor | （迭代 18）一位病人的比對結果（含未符合的）；四項全關時 404。迭代 47 起 `patientId` 帶成陣列（重複參數）回 400 |
| `GET /api/rules/outputs/:id` | patient:monitor 或 audit:read | （迭代 18）依據展開：門檻、引用的資料、版本、書面依據出處、檢視紀錄。所屬那一項關著時 404（稽核角色不受影響） |
| `POST /api/rules/outputs/:id/review` | patient:monitor | （迭代 18）已檢視、是否採納、未採納原因（選填）；寫稽核 |
| `POST /api/rules/evaluate` | patient:monitor | （迭代 18）立即比對一位病人；真實病人在書面確認閘門沒開時回 403 並寫稽核 |
| `GET /api/rules/norm-profile/:patientId` | patient:monitor | （迭代 31）連點成畫常模對照的分組：年齡（依出生日期）、教育年數、最近一次登記的人與時間；「連點成畫常模對照」或「連點成畫」關著時 404 |
| `PUT /api/rules/norm-profile/:patientId` | patient:monitor | （迭代 31）登記或清掉教育年數（0～30 的整數或 null）；同一個值 409；寫稽核 `PATIENT_EDUCATION_UPDATED` |
| `GET /api/showcase` | 公開 | （迭代 19）是不是對外展示環境（只回是或否），護理端依它畫左下角的標記 |
| `GET /api/performance/effectiveness?from=&to=` | performance:l1-read（L1） | （迭代 19）成效儀表板：九個指標、對照成效基準（差多少只在有基準、量的是同一件事、樣本至少 5 時才算）、每日快照、量不到的基準。醫院管理層也看得到 |
| `GET /api/performance/brief?from=&to=` | performance:l1-read（L1） | （迭代 19）簡報模式：對照基準的、其他數字、未達成事項 |
| `GET /api/performance/workload?from=&to=` | performance:l2-read（L2） | （迭代 19）各班工作量：依透析班別，沒有任何一位護理師 |
| `POST /api/performance/snapshots` | system:configure | （迭代 19）手動補記每日指標快照（平常排程每小時看一次） |
| `GET /api/rewards` | reward:self | （迭代 19）計分規則（含已停用）、計分期間、兩個績效開關的狀態。**迭代 26.3 起整組 `/rewards` 跟著「獎勵制度」開關**（關著時 404）；回應改帶開關開啟的那一天、建不建得出計分期與原因，每一期多事件數與未指名的比例。1213 迭代 53.1 起已結算、有存件數的期間帶 `countsFrozen: true` |
| `POST /api/rewards/rules` | reward:manage | （迭代 19）建立計分規則（草稿）；以舊版為底時沿用代號、版本加一 |
| `POST /api/rewards/rules/:id/publish` | reward:manage | （迭代 19）公告草稿（要理由）；同代號原本公告中的那一版停用；已公告的回 409 |
| `POST /api/rewards/rules/:id/retire` | reward:manage | （迭代 19）停用（要理由） |
| `POST /api/rewards/periods` | reward:manage | （迭代 19）開始觀察期或計分期；與進行中的期間重疊回 409。迭代 26.3 起起日早於「獎勵制度」開啟的那一天回 400；計分期要至少結算過一個觀察期、至少一條已公告的規則（否則 409）。1213 迭代 53.1 起觀察期與已結算、已計分的期間重疊照舊放行，回應帶 `overlapsScoredPeriods`；之後建立的期間扣掉「獎勵制度」關著的時段（`exclude_paused_spans`） |
| `POST /api/rewards/periods/:id/close` | reward:manage | （迭代 19）結算；過了訖日才能結算。迭代 26.3 起計分期一律寫計分，只計有帳號的人（名冊身分照記、不計分），事件讀處理者指名 |
| `GET /api/rewards/me?periodId=` | reward:self（L3 限本人） | （迭代 19）自己的計分、每一筆原始事件（不含病人）、更正申請；每次查看寫稽核。1213 迭代 53.1 起帶 `pausedSpans`、`pausedNote`（獎勵制度關閉、不計分的那幾天） |
| `POST /api/rewards/disputes` | reward:self | （迭代 19）更正申請：這一筆不該算（只能指自己的事件）、少算了一筆。迭代 26.3 起「少算了一筆」可帶一筆沒有指名的事件（認領）；指到有指名的回 400 |
| `GET /api/rewards/disputes` | reward:manage | （迭代 19）全部更正申請 |
| `POST /api/rewards/disputes/:id/decide` | reward:manage | （迭代 19）接受或不接受；不能處理自己的；已結算的計分期替那位護理師重算。1213 迭代 53.1 起已結算的期間（觀察期也是）接受時，同一個交易一起重算存下的件數與沒有指名的件數 |
| `GET /api/rewards/individual?periodId=&purpose=&purposeNote=` | performance:l3-read（L3） | （迭代 19）個人層級計分；個人層級總開關關著 403 並寫稽核，沒宣告用途 400；沒有總分與排名 |
| `GET /api/staffing/skills` | shift:manage | （迭代 19）每位可排班護理師的技能標記；跟著「班表」的版位 |
| `PUT /api/staffing/skills/:nurseId` | shift:manage | （迭代 19）整組換掉一位護理師的技能標記 |
| `GET /api/staffing/change-requests/:id/candidates?purpose=` | shift:manage＋performance:l3-read（L3） | （迭代 19）臨時調動候補：違反勞動條件的另列；同 L3 的總開關與用途 |
| `GET /api/external-reports` | external-report:generate 或 approve | （迭代 19）對外報表清單；跟著「對外報表」的版位 |
| `POST /api/external-reports` | external-report:generate | （迭代 19）產生（待核准）：只有聚合值、樣本少於 5 的分組不存、訖日最晚昨天、含禁止欄位整份不產生 |
| `POST /api/external-reports/:id/decide` | external-report:approve | （迭代 19）核准或退回；產生者自己回 403 |
| `GET /api/external-reports/:id/export` | external-report:generate 或 approve | （迭代 19）取出 CSV；未核准回 409 並寫稽核 |
| `GET /api/external-reports/:id/printable` | external-report:generate 或 approve | （迭代 26.2）可列印版：與 CSV 同一道門（未核准回 409 並寫稽核）；只有核准的那幾格、不呈現的分組與原因、指標定義，不寫產生者與核准者 |
| `GET /api/device/education/notebook` | 平板（Session Token） | （迭代 20）我的衛教小本子：只有已經懂的主題與一句重點，沒有錯題；「現有功能的小幅遊戲化」關著時 404 |
| `GET /api/device/peer-tips` | 平板（Session Token） | （迭代 20）病友小撇步的選單（最多四則、這次選過了沒）；「病友小撇步」關著時 404 |
| `POST /api/device/peer-tips` | 平板（Session Token） | （迭代 20）選一則（**只收識別碼**，多帶欄位 400）；同一次透析同一則回 `duplicate`；替那一則開一份待核准的跑馬燈草稿（已有就不再開） |
| `POST /api/device/nurse-replies/seen` | 平板（Session Token） | （迭代 20）病人看到護理師的回覆了；只動這位病人自己的；「護理師回貼圖」關著時 404 |
| `GET /api/patients/:patientId/nurse-replies` | patient:monitor | （迭代 20）這位病人的回覆（回了什麼、誰、病人看到了沒）；**沒有未讀數或待回覆清單的端點**；開關關著時 404 |
| `POST /api/patients/:patientId/nurse-replies` | patient:monitor | （迭代 20）回一張貼圖或預設回覆（沒有自由文字）；只回得了寫了字的那一份心情問卷，一份只回一次（409）；寫稽核 |
| `GET /api/content/peer-tip-presets` | content:manage | （迭代 20）預設小撇步（含停用的、選過幾次）；「病友小撇步」關著時 404 |
| `PUT /api/content/peer-tip-presets` | content:manage | （迭代 20）新增、改字、停用（識別碼不可改、53 字以內、要理由）；寫稽核 |
| `GET /api/device/games/garden` | 平板（Session Token） | （迭代 21）點開花園：快照（推進到這一次療程）、序號、第幾次療程、這次做完的任務；「透析小花園」關著時 404；存檔格式不對 422 |
| `POST /api/device/games/garden/events` | 平板（Session Token） | （迭代 21）種、澆水、給養分（一次最多 50 步）：照序號套用、`clientId` 去重；序號接不上回 `conflict` 與伺服器那一份；做不了的一步記成沒有套用 |
| `POST /api/device/games/garden/gift` | 平板（Session Token） | （迭代 21）送一朵開好的花給護理站；推給總覽螢幕的花瓶；「送花」關著時 404 |
| `GET /api/device/games/garden/shared` | 平板（Session Token） | （迭代 21）這個月、當下這一班的共同花園（只有花，沒有人數與種花的人）；跨月時補做歸檔；要小花園與「病人之間的互動」都開著 |
| `POST /api/device/games/garden/shared` | 平板（Session Token） | （迭代 21）種到大家的花園：班別由後端依這一次療程決定（請求裡的班別被忽略）；回 `PLANTED`／`PLOT_TAKEN`／`FULL`／`CONFLICT` |
| `GET /api/device/games/garden/collection` | 平板（Session Token） | （迭代 21）台灣花卉圖鑑與「我們的花園」（只列這位病人那個月透析過的班別的歸檔）；1018 迭代 24.4 起多 `visitors`（點開過的小訪客與第一次的時間），畫面上叫「圖鑑」、照分類排。種、澆水、給養分那一支（`POST …/garden/events`）同日起多收 `LOOK`（點開花園時判斷一次小訪客）與 `VISITOR`（點開訪客），第 4 顆種子以「沒有種子」記成沒有套用 |
| `GET /api/flower-gifts/today` | patient:monitor | （迭代 21）總覽螢幕「今天的花瓶」：花與床號，沒有病人姓名、沒有收花的人；「送花」關著時 404。迭代 51 起總覽螢幕顯示用帳號也讀得到 |
| `GET /api/patients/:patientId/flower-gifts` | patient:monitor | （迭代 21）這位病人送過的花（病人趨勢那一格）；回「謝謝你的花」走 `POST /api/patients/:patientId/nurse-replies`（`FLOWER_GIFT`） |
| `GET /api/device/games/mahjong` | 平板（Session Token） | （迭代 22）麻將的存檔（還沒消完的那一桌、序號）與當下這一次療程的今日牌局識別；「麻將連連看」關著時 404；存檔格式不對 422 |
| `POST /api/device/games/mahjong/events` | 平板（Session Token） | （迭代 22）開桌、消一對、點錯、提示（一次最多 50 步）：照序號套用、`clientId` 去重；序號接不上回 `conflict`；每一步寫 `game_events`（「狀態評估彙整」關著時照樣寫） |
| `GET /api/device/games/mahjong/daily-peers` | 平板（Session Token） | （迭代 22）今日牌局的人數句：照最低人數門檻，湊不到改這星期，再湊不到回 `null`；要「麻將連連看」與「病人之間的互動」都開著 |
| `GET /api/speech-consents` | help-request:handle | （迭代 34）每位病人的錄音同意（有效的那一份、最近一次撤回） |
| `POST /api/speech-consents/:patientId` | help-request:handle | （迭代 34）登記病人的錄音同意（簽的時間、同意書編號選填）；已有有效的回 409；記稽核 |
| `POST /api/speech-consents/:patientId/withdraw` | help-request:handle | （迭代 34）登記撤回；記稽核。1214 迭代 53.2 起本文 `{ recordings }`：`DELETE`（沒帶就是這個）＝這位病人所有求助的原音、逐字稿、語氣、推估、還沒加入的建議一起刪（每則只留誰、何時，稽核 `PATIENT_RECORDINGS_ERASED`）；`KEEP`＝照留。已退出研究的病人登記同意回 409 |
| `GET /api/help-requests/:id/recordings` | help-request:handle | （迭代 53.2）這一則的錄音那一列：按住說話幾次、有沒有床邊對話、還有沒有東西可刪、最近一次誰何時刪的與原因；沒有內容 |
| `POST /api/help-requests/:id/recordings/erase` | help-request:handle | （迭代 53.2）病人事後要求刪這一則的錄音（按住說話與床邊對話都刪，範圍同上）；回刪了幾段幾句；沒有東西可刪也回 200、不寫稽核；稽核 `HELP_RECORDING_ERASED` 不寫內容 |
| `GET /api/patients/:id/research` | patient-detail:read | （迭代 53.2）研究參與：參與中或已退出、退出時間、選擇、誰登記、預定刪除時間；迭代 55 多未收案、收案時間與登記者、同意書版本與簽署日、現在有沒有在蒐集（`collecting`） |
| `POST /api/patients/:id/research/withdrawal` | research:withdraw | （迭代 53.2，護理長與管理者）登記退出研究：本文 `{ choice: RETAIN／DELETE, reason }`（2～500 字）。病歷號雜湊進排除名單、正在進行的綁定解除、錄音同意撤回（錄音照留）；選刪除 24 小時後整人刪除。已退出回 409；之後 `POST /api/bindings` 回 409「這位病人已退出研究」 |
| `POST /api/patients/:id/research/cancel-erasure` | research:withdraw | （迭代 53.2）24 小時內取消刪除：不刪、改成保留，仍是已退出；沒有等待中的刪除或已到時間回 409 |
| `POST /api/patients/:id/research/enrollment` | research:enroll | （迭代 55，護理長與管理者）登記收案：本文 `{ consentVersion, consentSignedOn }`（版本 1～40 字、簽署日 YYYY-MM-DD 不晚於今天）。未收案 → 參與中；參與中沒有收案登記 → 補登；已退出選保留 → 重新收案（移出排除名單）；已收案、選刪除還在等 409 |
| `GET /api/research/enrollment` | research:enroll | （迭代 55）收案名單：兩個營運參數現在的值、每位病人的研究參與（未收案在前）；只是名單，不寫稽核 |
| `GET /api/help-requests/:id/bedside-transcript` | patient:monitor | （迭代 35）草稿旁的建議欄：狀態、建議句子（時間、原句、種類、建議段落、加入過沒有）、整段轉寫；**沒有語氣、聲音事件、推估的到床邊**（FR-S21）。迭代 48 起「床邊對話記錄」開關關著時回 404「此功能未啟用」 |
| `POST /api/bedside-suggestions/:id/added` | nursing-record:write | （迭代 35）護理師按了「加入」記一筆；字由畫面接進編輯框，簽核才存；記稽核 |
| `GET /api/staff-speech-consents` | system:configure | （迭代 35）每位護理人員的錄音同意（有效的那一份、最近一次撤回） |
| `POST /api/staff-speech-consents/:nurseId` | system:configure | （迭代 35）登記護理人員的錄音同意；已有有效的回 409；記稽核 |
| `POST /api/staff-speech-consents/:nurseId/withdraw` | system:configure | （迭代 35）登記撤回；之後那一床不再錄，已收的不刪；記稽核 |
| `GET /api/patient-detail/patients` | patient-detail:read | （迭代 22）選病人用的清單（姓名、病歷號）；社工、醫師也可以；相關的遊戲化開關都關著時 404 |
| `GET /api/patient-detail/patients/:patientId` | patient-detail:read | （迭代 22）病人詳細資訊與「最近幾次有沒有玩」；**每一次調閱寫稽核**（`PATIENT_DETAIL_VIEWED`） |
| `GET /api/patient-detail/patients/:patientId/game-trends` | patient-detail:read | （迭代 22）狀態評估彙整（讀的時候由固定算式算）；**每一次調閱寫稽核**（`GAME_TREND_VIEWED`）；「狀態評估彙整」關著時 404 |
| `GET /api/patient-detail/patients/:patientId/album` | patient-detail:read | （迭代 23）記憶相簿的回應主題（「可以聊的話題」：說過家裡有的、用過的、想起某個人的；沒有答對率）；**每一次調閱寫稽核**（`ALBUM_TOPICS_VIEWED`）；「老台灣記憶相簿」關著時 404 |
| `GET /api/device/games/album` | 平板（Session Token） | （迭代 23）相簿的存檔（還沒看完的那一次、序號）、上架中的圖卡、這一次的幾張（下架了也給）、伺服器排好的下一次；「老台灣記憶相簿」關著時 404；存檔格式不對 422 |
| `POST /api/device/games/album/events` | 平板（Session Token） | （迭代 23）看完一張（作答、貼紙、跳過；一次最多 50 張）：照序號套用、`clientId` 去重；序號接不上回 `conflict`；每一張寫 `album_responses` |
| `GET /api/device/games/album/peers?card=` | 平板（Session Token） | （迭代 23）共同記憶的人數句：同一班說「有」或點「我家也有」的其他病人，照最低人數門檻，湊不到改這星期，再湊不到回 `null`；「想起某個人」不算；要「老台灣記憶相簿」與「病人之間的互動」都開著 |
| `GET /api/device/games/connect-dots` | 平板（Session Token） | （迭代 29）連點成畫的存檔（還沒點完的那一盤：編號、第幾盤、下一個號碼；序號）；版面由這一盤的編號算，不在回應裡；「連點成畫」關著時 404；存檔格式不對 422 |
| `POST /api/device/games/connect-dots/events` | 平板（Session Token） | （迭代 29）開始一盤、點一下（落點座標、是不是鍵盤按的；一次最多 50 步）：照序號套用、`clientId` 去重；序號接不上回 `conflict`；點到哪一個由伺服器依版面重算；每一盤寫 `connect_dots_boards`、每一下寫 `connect_dots_taps` |
| `GET /api/device/games/album/collection` | 平板（Session Token） | （迭代 24.4）相簿圖鑑「我的相簿」：照主題、照圖卡的固定順序，翻開過答案的每一張（目前那一版的名稱、說明、最後一次點的貼紙；「想起某個人」照收），**還沒收到的格子是 `null`、連代號都不給**；只算上架中的；沒有選了什麼與對錯。「老台灣記憶相簿」關著時 404 |
| `GET /api/content/album-cards` | content:manage | （迭代 23）記憶相簿的全部圖卡（目前的版本、上架狀態、看過幾次）；「老台灣記憶相簿」關著時 404 |
| `PATCH /api/content/album-cards/:code` | content:manage | （迭代 23）改名稱、說明、選項的字、答案（改了就是新的一版）或上架／下架；**要理由、寫稽核**（`ALBUM_CARD_UPDATED`）；代號不能改、沒有刪除 |
| `GET /api/help-requests/:id/bedside` | patient:monitor | （迭代 25.2）床邊前速覽：這一次求助、本次透析每一筆院方量測（讀到 0 的欄改成 null、全 0 的那一筆不送）、透析前與理想體重、目標與設定脫水量、每次透析一個值的設定、透析前問卷、本次與前 3 次療程的求助、待追蹤事項；**只讀，不算確認通報**；沒有預測、分級、正常範圍 |
| `GET /api/nursing-records/help-candidates?treatmentSessionId=` | patient:monitor | （迭代 25.3）「依求助建立」：這次療程已結案、還沒有記錄的求助 |
| `POST /api/nursing-records/help-responses` | nursing-record:write | （迭代 25.3）依一則已結案的求助建立求助處置記錄（規則同結案時自動建立的）；已經有一筆回 409、沒結案的回 400 |
| `GET /api/handlers/candidates` | patient:monitor | （迭代 26.3）名字名單：最近 12 小時被指名過的人（最多 6 位）與全部，都依姓名筆畫；不讀班表。**整組 `/handlers` 跟著「獎勵制度」開關**（關著時 404） |
| `POST /api/handlers/declarations` | patient:monitor | （迭代 26.3）事後補選或更正處理者（原本已經有人的記成更正）；寫稽核。迭代 47 起指名的那一則不存在回 404 |
| `POST /api/handlers/self-report` | patient:monitor | （迭代 26.3）「我不在名單上」：姓名＋工作 ID；已經有帳號或名冊身分的直接指名那一位，沒有的建一筆待確認的名冊身分。迭代 47 起指名的那一則不存在回 404、不建名冊身分 |
| `GET /api/handlers/roster` | nurse:approve | （迭代 26.3）名冊身分與待確認的名冊身分（誰加的、被指名過幾筆） |
| `POST /api/handlers/roster` | nurse:approve | （迭代 26.3）新增名冊身分（沒有密碼、登不進去）；工作 ID 已經有人回 409 |
| `POST /api/handlers/roster/:id/decide` | nurse:approve | （迭代 26.3）確認或不確認「我不在名單上」送來的；不能確認自己 |
| `POST /api/nursing-records/:id/template` | nursing-record:write | （迭代 25.3）求助處置草稿改套既有範本：事件時間與量測不動，D／S 段最前面留病人按下求助的那一句；寫稽核（`NURSING_RECORD_TEMPLATE_APPLIED`）；已簽核的回 409 |

---

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/testing/api-routes/) | 2026-12-23 | 260 條（照後端啟動清單重數）；加 POST /treatment-sessions/:id/discharge-hold/overrule；解除綁定、平板送出求助、我的求助、補改結果四條補註迭代 53 的行為改變；262 條；加 GET、PUT /clinical-value-ranges；登入、重設密碼、獎勵總覽、開始期間、我的計分、更正核示六條補註迭代 53.1 的行為改變；267 條；加錄音那一列與刪單則、研究參與、退出研究、取消刪除五條；撤回錄音同意補註迭代 53.2 的選擇；迭代 53.2 那一句補重數方式：原始碼路由裝飾器 262 → 267；269 條（照原始碼路由裝飾器重數）；加收案名單、登記收案兩條，研究參與補註 |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/testing/api-routes/) | 2026-12-09 | 路由數改到 259、分冊範圍寫到迭代 52：迭代 44 加重發平板金鑰、45 加 SOP 查詢輪詢、46 加跑馬燈退回紀錄分頁、47 加換班選接手同事、49 加撤下衛教、51 加帳號清單與停用、恢復、重設密碼四條、52 加伺服器憑證與外殼安裝檔核對值，迭代 43、48、50 沒有增減；既有路由補上各迭代的行為改變，例如求助同類重按併成一則、別台先接手或結案回 409、SOP 查詢先回原文、兩條匯入放寬本文上限、床邊對話開關關著時逐字稿 404、總覽螢幕顯示用帳號讀得到的幾支 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/testing/api-routes/) | 2026-12-02 | 路由數改到 248（迭代 36 意見表單網址加 3 條，迭代 37～42 沒加）、分冊範圍寫到迭代 36；迭代 39 改了四條的說明：護理紀錄 AI 草擬留作重試、跑馬燈 AI 草稿只收「你知道嗎」、公告與院內衛教由護理師直接寫、產生失敗的也能收起 |
| [1125](https://94sh09sh19sh.github.io/hd-docs/1125/testing/api-routes/) | 2026-11-25 | 路由數改到 245（迭代 33～35 加 17 條）、分冊範圍寫到迭代 35 |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/testing/api-routes/) | 2026-11-18 | 路由數改到 228（1111 迭代 32 加 2 條）、分冊範圍寫到迭代 32 |
| [1111](https://94sh09sh19sh.github.io/hd-docs/1111/testing/api-routes/) | 2026-11-11 | 迭代 32 加 2 條（檢驗資料的讀檔紀錄與立即讀），共 228 條 |
| [1028](https://94sh09sh19sh.github.io/hd-docs/1028/testing/api-routes/) | 2026-10-28 | 迭代 28～31 新增的路由：資料取出紀錄、連點成畫的存檔與事件、常模對照的分組，對到 226 條 |
| [1021](https://94sh09sh19sh.github.io/hd-docs/1021/testing/api-routes/) | 2026-10-21 | 首次定版。1015 起永久收入主手冊 §09 的路由表；迭代 24～26 補到 221 條，照後端啟動清單重數 |

[← 回上層文件](manual-test-guide.md)　[← 回進度首頁](../index.md)
