# 全專案稽核與修正規劃之一之一：臨床即時流程（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之一：病人安全（臨床即時流程與病人端）](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `CARE`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/CARE.md`。

______________________________________________________________________

## 摘要

- 共 16 則：重大 2、高 1、中 9、低 4；另有最佳化機會 5 則
- 類別：BUG 9、架構 6、漏洞 1
- 重大：CARE-02 求助建立後推播失敗不補送，重送也不再推
- 重大：CARE-10 沒有任何護理端在線、或一直沒人接手時，伺服器不偵測、不升級，平板照樣顯示「已經通知護理站」
- 高：CARE-01 總覽快取的平板連線狀態只在療程有寫入時重算
- 查證：3 則經另一個子代理獨立查證（成立 2、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 1 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 逐檔讀完：`apps/api/src/modules/help-requests/`（service、兩支 controller、dto、`help-response-draft.service.ts:40-161`、`help-bedside.service.ts:30-156`）、`handlers/`（service、controller）、`realtime/`（3 檔）、`rules/`（service、evaluators、mappers、sweep task）、`symptoms/`（service、dto）、`operations/`（兩支 service、controller、dto）、`navigation/`（service、guard）、`patient-home/`（service、controller）、`patient-detail/`（service）、`feedback/`（service、controllers、psychosocial-rule）；`packages/shared/src/help-countdown.ts` 全檔、`rules.ts:1-710`、`patient-detail.ts:60-325`、`patient-home.ts:60-165`。
- 追呼叫路徑讀過：`repositories/help-request.repository.ts`、`handler.repository.ts`、`rule.repository.ts:60-485`、`operational-setting.repository.ts`、`help-resolution-option.repository.ts`（upsert 段）、`nursing-record.repository.ts:95-135`；`binding/binding.service.ts:150-181、300-440`、`binding-expiry.task.ts`、`device-stream.controller.ts`；`audit/audit.service.ts:98-126`；`content/content.service.ts:100-175`；`common/date.util.ts`；`infra/prisma/sqlite.ts:100-145`；`hospital-sync.service.ts:735-746、895-940`；`devices.service.ts:300-430`；`nurse-pwa/src/realtime-context.tsx:60-244`；`patient-pwa/src/App.tsx` 與 `HelpTask.tsx` 的求助段落（以搜尋定位）；`node_modules/@nestjs/core/router/` 的 SSE 寫出段。
- 只看了路由與驗證裝飾器、沒有逐行讀：`rules/rules.controller.ts`、`navigation/navigation.controller.ts`、`patient-detail/patient-detail.controller.ts`、`symptoms/` 兩支 controller、`patient-home/dto/marquee-plays.dto.ts`、各 `*.module.ts`。
- 只略讀：`packages/shared/src/operations.ts`（讀了營運參數的範圍表、`feedbackFormUrlProblem`、`inHourWindow`、`evaluateLabourRules`；型別與說明文字沒逐行讀）、`navigation.ts`、`bedside.ts`（只看匯出清單）、`rules.ts:710-968`（型別與預設規則的種子）。
- 沒有實際執行任何端點或驗收腳本；競態與 500 的結論都是讀程式推得。

## 發現總表

| 編號    | 類別 | 嚴重度 | 信心   | 查證     | 工作量 | 一句話                                                                                     |
| ------- | ---- | ------ | ------ | -------- | ------ | ------------------------------------------------------------------------------------------ |
| CARE-02 | BUG  | 重大   | 已確認 | 成立     | 小     | 求助建立後推播失敗不補送，重送也不再推                                                     |
| CARE-10 | 架構 | 重大   | 已確認 | 部分成立 | 中～大 | 沒有任何護理端在線、或一直沒人接手時，伺服器不偵測、不升級，平板照樣顯示「已經通知護理站」 |
| CARE-01 | BUG  | 高     | 已確認 | 成立     | 小～中 | 總覽快取的平板連線狀態只在療程有寫入時重算                                                 |
| CARE-03 | BUG  | 中     | 已確認 | —        | 小     | 接手、到達、結案、取消先讀後寫，沒有條件式更新                                             |
| CARE-04 | 架構 | 中     | 已確認 | —        | 中     | 綁定逾時或下機時，沒人接手過的求助也被系統直接取消                                         |
| CARE-05 | BUG  | 中     | 已確認 | —        | 小     | 低收縮壓規則的門檻可以互相矛盾，規則存得進去、標得了生效，卻永遠不會符合                   |
| CARE-06 | BUG  | 中     | 已確認 | —        | 小     | 題庫版本不符一律拒收：伺服器手上有舊版題庫，卻不拿來驗離線暫存的問卷                       |
| CARE-11 | 漏洞 | 中     | 已確認 | —        | 小～中 | 護理端串流的身分重新驗證                                                                   |
| CARE-12 | 架構 | 中     | 已確認 | —        | 小     | 倒數自動送出只試一次，失敗就永久停掉，不重試                                               |
| CARE-13 | BUG  | 中     | 已確認 | —        | 小     | 營運參數只逐項驗範圍，幾組互相矛盾的值存得進去，功能靜默失效                               |
| CARE-14 | 架構 | 中     | 已確認 | —        | 中     | 還有未接手的求助時再開一次求助畫面，會再建一則；沒有合併、沒有頻率限制                     |
| CARE-16 | 架構 | 中     | 已確認 | —        | 小     | 病人把同一則求助改成緊急（或從非臨床改成臨床）時，護理端不重新示警                         |
| CARE-07 | BUG  | 低     | 已確認 | —        | 小     | 補改求助結果時 AI 初稿被清掉但不重排，草稿該不該存在也不重新判斷                           |
| CARE-08 | 架構 | 低     | 已確認 | —        | 小     | 求助類別可以從臨床組改到非臨床組，稽核不記這項變更，分派、草稿、規則跟著靜默改變           |
| CARE-09 | BUG  | 低     | 已確認 | —        | 小     | 在系統管理改任何一個結案選項，它的小字提示就被清空                                         |
| CARE-15 | BUG  | 低     | 已確認 | —        | 小     | 幾個端點對壞輸入回 500 而不是 400 或 404                                                   |

## 發現明細

### CARE-01 總覽快取的平板連線狀態只在療程有寫入時重算

- 類別：BUG
- 嚴重度：高
- 信心：已確認（讀過完整路徑）
- 查證（1201）：成立；病人端有離線提示、床邊有實體呼叫鈴，所以不升重大
- 位置：`apps/api/src/modules/realtime/realtime-state.service.ts:282-285`（`composeState` 算 `deviceOnline`）、`:102-107`（`overview` 直接回快取）、`apps/api/src/modules/binding/binding.service.ts:378`（平板輪詢只呼叫 `touchLastSeen`）、`:392-403`（`markDeviceAcked` 之後沒有重算）、`apps/api/src/modules/hospital-sync/hospital-sync.service.ts:909-919`（唯一的定時補算只看「待確認下機」）
- 現況：`deviceOnline`、`deviceLastSeenAt`、`binding.deviceAckedAt` 在 `composeState` 當下用 `Date.now()` 與 `device.lastSeenAt` 算一次後放進 `states`。之後只有那一筆療程發生寫入（問卷、求助、綁定、院方同步有變）才會 `refreshTreatmentSession`。平板每 3 秒的 `getDeviceSession` 只更新 `devices.last_seen_at`，不重算快取；也沒有任何排程會因為「超過 90 秒沒連線」去翻這個旗標。`GET /overview`、串流的 `HELLO`、前端 15 秒輪詢讀的都是這份快取。
- 問題與觸發情境：
- 平板療程中斷線：08:00 綁定並填完透析前問卷（最後一次重算，`deviceOnline = true`）→ 09:10 平板沒電或 Wi-Fi 斷 → 之後這位病人沒有任何寫入 → 總覽、簡易版、總覽螢幕整個療程都顯示「連線中」（`OverviewPage.tsx:157`、`TabletCell.tsx:78`、`WallDisplayPage.tsx:382` 直接用 `state.deviceOnline`）。病人這時按求助送不出去，護理端完全沒有「平板未回應」的提示。
- 反方向：綁定當下平板螢幕關著（`lastSeenAt` 超過 90 秒）→ 快取記成未回應、`deviceAckedAt` 是空的 → 平板醒來開始輪詢也不會翻回來，要等到病人送問卷或求助。
- API 重新啟動或跨日重建時才會全部重算一次。
- 影響：每一位療程中沒有再送資料的病人。平板斷線正是病人無法用平板求助的時候，護理端唯一的提示失效。
- 建議修法：(1) `overview()` 與 `HELLO` 回傳前，用快取裡的 `deviceLastSeenAt` 對現在時間重算 `deviceOnline`（純計算，不讀資料庫）；(2) `lastSeenAt` 本身也要更新：`DeviceRepository.markSeen` 已經知道「距上一次連線超過門檻」（補記斷線那一段），在 `BindingService.getDeviceSession` 於「由離線變上線」與第一次 `markDeviceAcked` 時呼叫 `refreshTreatmentSession`；(3) 加一支每 30 秒的掃描（比照 `refreshDischargeFlags`）：快取裡 `deviceOnline` 為 true、但資料庫 `lastSeenAt` 已超過門檻的療程重算並推 `PATIENT_STATE`。要動 `realtime-state.service.ts`、`binding.service.ts`。工作量：小～中。風險：掃描不要每台平板每 3 秒都推一次事件，只在旗標翻轉時推。
- 驗證方式：擴充 `scripts/verify-iteration17-5.mjs`（已經在測即時層）：綁定後讓模擬平板停止輪詢 100 秒，斷言 `GET /overview` 那一列 `deviceOnline === false` 且串流收到一則 `PATIENT_STATE`；恢復輪詢後翻回 true。

### CARE-02 求助建立後推播失敗不補送，重送也不再推

- 類別：BUG
- 嚴重度：重大（稽核原定「高」，查證後調整）
- 信心：已確認（讀過完整路徑；觸發需要建立之後的資料庫讀取失敗）
- 查證（1201）：成立；推播失敗後快取不更新，15 秒輪詢補不回來，最長延遲沒有上限；最壞情況要「求助倒數自動送出」開著（預設關）而且病人重點同一類別，這時平板會顯示已通知護理站；回 500 時平板顯示的是英文錯誤原文、不是呼叫鈴指引（PAT-02）。觸發要建立後那一步的讀取失敗，機率低
- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:107-151`、`apps/api/src/modules/realtime/realtime-state.service.ts:116-160`、`apps/patient-pwa/src/App.tsx:656-670`
- 現況：

```
if (!created) {
  return { helpRequest: await this.toDeviceViewWithLabels(helpRequest), duplicate: true };
}
await Promise.all([ this.audit.recordByDevice(...), this.contentLabels.snapshot().then((labels) => this.realtime.publishHelpRequest(...)) ]);
```

稽核寫入自己會吞掉例外（`audit.service.ts:105-125`），所以會讓這一段丟例外的只有推播那一支：`contentLabels.snapshot()`（快取 30 秒到期時讀資料庫）與 `refreshTreatmentSession` 的六個查詢。全系統只有一條資料庫連線（`infra/prisma/sqlite.ts:126-131`），別的長交易占住連線超過連線池等待時間時，這些讀取會逾時。

- 問題與觸發情境：

1. 平板送出求助 → `createIfAbsent` 成功（資料庫已有 PENDING 的一則）。
1. 推播的讀取丟例外 → 沒有 `HELP_REQUEST` 事件、`states` 快取沒更新 → 端點回 500。
1. 平板顯示送不出去；倒數模式同一次開啟畫面沿用同一個 `clientRequestId`（`App.tsx:657`），病人再按一次 → 走 `!created` 分支 → 回 200、`duplicate: true`，**沒有推播也沒有重算快取** → 平板顯示已通知護理站。
1. 護理端：沒有橫幅、沒有聲音；15 秒一次的 `GET /overview` 讀的是沒更新的快取，床位圖也不會變紅。要等到這筆療程下一次寫入（例如病人改急迫度）才出現在床位圖上，而且那是 `PATIENT_STATE`，不會響（NCORE-04 同一個缺口）。只有主動開啟求助清單頁（直讀資料庫）才看得到。

- 同一個根因的其他位置（資料庫已寫入、之後的重算或指名丟例外 → 回 500、快取與其他護理站停在舊狀態，重試又被當成重複或「已接手」）：問卷送出 `symptoms.service.ts:69-99`（重送走 `duplicate` 分支也不重算）；接手 `help-requests.service.ts:287-297`（`handlers.declare` 在狀態更新之後才執行，丟例外時沒有稽核也沒有廣播）；結案 `:477-496`；病人改同一則 `:218-229`。
- 影響：機率低（要剛好在建立後的幾個讀取失敗），但結果是「病人看到已通知、護理端沒有任何提示」，屬求助漏接。
- 建議修法：(1) `!created` 分支：那一則仍是 PENDING 時再呼叫一次 `publishHelpRequest`（前端 `setAlerts` 已經以 id 去重，重複事件不會多一張卡）；(2) 推播那一支包 try/catch，失敗時記錯誤、短暫重試一次，仍然回 201 給平板（求助已經成立，不該告訴病人失敗）；(3) 快取自我修復：`overview()` 回傳前用一個查詢（`mapOpenByTreatmentSessionIds`）核對未結案求助的 id 集合，與快取不同的療程就重算。要動 `help-requests.service.ts`、`realtime-state.service.ts`。工作量：小。風險：第 (3) 點讓每次輪詢多一個查詢，護理端連線數 × 每 15 秒一次，可接受。
- 驗證方式：在 `verify-iteration33`（求助倒數）那一支加一段：以測試用的開關讓第一次 `publishHelpRequest` 丟例外，斷言同一個 `clientRequestId` 重送之後串流收到 `HELP_REQUEST`、`GET /overview` 的 `pendingHelpRequestCount` 加一。

### CARE-03 接手、到達、結案、取消先讀後寫，沒有條件式更新

- 類別：BUG
- 嚴重度：中
- 信心：已確認（讀過完整路徑）
- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:278-291`（`acknowledge`）、`:314-329`（`registerArrival`）、`:355`＋`:456-470`（`resolve`）、`:574-581`（`cancel`）、`:723-733`（`requireOpen`）；`apps/api/src/repositories/help-request.repository.ts:165-186`（`updateStatus` 只以 id 為條件）、`:229-268`（`resolveWithFollowUps` 交易內也沒有檢查狀態）
- 現況：四個護理端動作都是 `requireOpen(id)` 讀一次狀態，中間再做幾個查詢（`assertDeclarable`、選項查找、組草稿），最後 `update({ where: { id } })`。只有病人端的 `updateOpenByPatient` 把狀態條件寫進同一個 UPDATE（`:192-198`）。
- 問題與觸發情境：
- 已結案被改回已接手：乙（護理站）按「我接手」→ `requireOpen` 讀到 PENDING → 甲（床邊）的結案交易提交（RESOLVED，臨床組同時建了求助處置草稿）→ 乙的 `updateStatus` 寫入 `status: ACKNOWLEDGED`。結果：一則帶著結案時間、處理方式、追蹤事項的求助回到未結案清單。再結案一次時，草稿的 `help_request_id` 唯一鍵（`schema.prisma:727`）擋下整個交易，回 409「這則求助已經有一筆求助處置記錄」→ 這一則只能取消，結案紀錄與計分以「已取消」收場。`registerArrival` 同樣無條件寫 `status: ACKNOWLEDGED`，同一個交錯也成立。
- 兩人同時接手：甲、乙都讀到 PENDING → 兩個都回 200、畫面都顯示自己接手；`acknowledgedById`／`acknowledgedAt` 是後寫的那一位，處理者指名也是後寫的蓋掉先寫的（`handler.repository.ts:55-69` 的 upsert）。病人安全上是安全的方向（兩個人都去），但回應時間與計分記到後按的人。
- 結案與取消同時：兩個都通過 `requireOpen` → 結案先提交、取消後寫 → 狀態是 CANCELLED，卻留著處理方式、追蹤事項與草稿；`resolvedById` 被換成取消的人。
- 非臨床組連按兩次結案（或兩人同時結案）：沒有草稿唯一鍵可擋，兩次交易都提交 → 追蹤事項各建一份（重複）、`resolvedAt` 被第二次蓋掉。
- 結案與綁定失效同時（`cancelOpenForBinding`）：同上，後寫的贏。
- 影響：兩台裝置同時操作同一則才會發生（護理站與床邊各一人是實際的操作方式），視窗是幾毫秒到結案組草稿的幾十毫秒。發生後那一則的統計與計分錯誤，臨床組那一則無法正常結案。
- 建議修法：`HelpRequestRepository` 加 `transitionIfOpen(id, fromStatuses, data)`：`updateMany({ where: { id, status: { in: fromStatuses } }, data })`，`count === 0` 時服務層回 409 並帶目前狀態；`acknowledge` 用 `from = [PENDING]`，`registerArrival`、`cancel` 用 `from = [PENDING, ACKNOWLEDGED]`，`resolveWithFollowUps` 把同樣的條件式更新放在交易的第一步、沒改到就整個交易作廢。要動 `help-request.repository.ts`、`help-requests.service.ts`。工作量：小。風險：前端要處理 409（重新載入那一則）；目前「已被接手」回的是 400，改狀態碼時兩個護理端畫面的錯誤處理要一起看。
- 驗證方式：`apps/api/scripts` 的求助驗收腳本加同時送出的案例：`Promise.all` 同時送兩個 acknowledge，斷言一個 200、一個 409；同時送 resolve 與 cancel，斷言最後狀態與回 200 的那一個一致、追蹤事項只有一份。
- **修正（1204，迭代 45）**：接手、到達、結案、取消與解除綁定時的取消都改成帶狀態條件的更新，結案交易第一步就是條件式更新，沒改到回 409（`HELP_REQUEST_STATE_CHANGED`，附目前狀態）；對已接手或已結案、已取消的求助再操作由 400 改成 409（重複登記到達的事前檢查照舊 400）；補改結果也只改已結案的。護理端求助頁遇到 409 先重新整理清單再顯示原因。順手修「此通報已已處理完成」的贅字。細節在實作規格書 4.45

### CARE-04 綁定逾時或下機時，沒人接手過的求助也被系統直接取消

- 類別：架構
- 嚴重度：中
- 信心：已確認（讀過完整路徑；刻意設計，依據 SRS 4.3 步驟 7 與 `closeOutBinding` 的註解）
- 位置：`apps/api/src/modules/binding/binding.service.ts:352-371`（`closeOutBinding`）、`:312-346`（逾時）、`apps/api/src/repositories/help-request.repository.ts:315-331`（`cancelOpenForBinding`）
- 現況：手動下機、院方同步自動下機、綁定逾時（預設 6 小時，`BINDING_MAX_HOURS`）三條路都呼叫 `closeOutBinding`，把這次綁定所有 PENDING 與 ACKNOWLEDGED 的求助改成 CANCELLED，各寫一筆系統稽核，然後重算那一列。護理端看到的只是紅框消失。
- 問題與觸發情境：病人晚上機或加長療程，綁定滿 6 小時那一刻仍在床上；05:59:30 按了求助、還沒有人按接手 → 掃描（或平板下一次輪詢，`binding.service.ts:383`）讓綁定逾時 → 那一則被改成 CANCELLED → 總覽上的紅框與橫幅被 `pruneAlerts` 清掉 → 平板回到等待配對畫面。沒有人處理過，也沒有任何畫面告訴護理師「有一則沒處理的求助被取消了」。院方同步自動下機（院方資料出現結束體重）同樣不看有沒有未接手的求助。
- 影響：需要求助與綁定結束落在同一小段時間，機率低；但取消的是「還沒有人看過」的求助，方向不安全。
- 建議修法：`closeOutBinding` 區分兩種：ACKNOWLEDGED（有人接手）的照舊取消；PENDING（沒人接手）的不要靜默取消——逾時與自動下機時保留在清單上並標示「平板已收回」，由護理師結案或取消；手動下機時在下機確認框列出未處理的求助。要動 `binding.service.ts`、`help-request.repository.ts`，`realtime-state.service.ts` 的 `composeState` 目前以療程為鍵收求助，不依賴綁定，不必改。工作量：中。風險：求助留在清單上之後，結案要能在沒有有效綁定時進行（`resolve` 本身不查綁定，可以）。
- 驗證方式：`verify-iteration` 綁定逾時那一支（迭代 1 的逾時案例）加一段：綁定到期前建立一則 PENDING 求助，觸發逾時後斷言 `GET /overview` 的 `pendingHelpRequests` 仍有這一則。
- **1209 使用者定**：照建議修法，沒人接手的求助留到有人處理、不由系統取消；使用者補充透析機 4 小時會自己結束，綁定 6 小時逾時實務上碰不到，主要是手動與院方同步下機兩條。排進 G2（母文件第 4 節），還沒做
- **1213**：排成迭代 53（實作規格書 4.53 第 1 列），同日做完
- **修正（1213，迭代 53）**：已修：手動下機、院方同步下機、綁定逾時三條路上沒人接手的求助不再取消，記平板收回的時間、寫稽核「求助沒人接手時平板已收回」，留在護理端清單上標「平板已收回」，由護理師結案或取消；已接手的照舊取消。手動下機的復原列多一句「還有 N 則沒人接手的求助，下機後仍留在清單上」。驗收：`verify-iteration53-H`（手動、逾時）、`verify-iteration53-S`（院方同步下機）。細節在實作規格書 4.53

### CARE-05 低收縮壓規則的門檻可以互相矛盾，規則存得進去、標得了生效，卻永遠不會符合

- 類別：BUG
- 嚴重度：中
- 信心：已確認（讀過完整路徑）
- 位置：`packages/shared/src/rules.ts:151-156`（四個門檻的範圍）、`:404-433`（`validateRuleParameters` 的交叉檢查只有三條）、`apps/api/src/modules/rules/evaluators.ts:201-214`（`firstLowSbp`）、`apps/api/src/modules/rules/rules.service.ts:721`（評估時不重驗參數）
- 現況：`invalidBelowMmhg`（低於這個值視為讀數不合理）可設 0～100，`nadirLowMmhg` 可設 60～140、`nadirHighMmhg` 60～160。交叉檢查只有「至少幾次 ≤ 往前看幾次」「下限 < 上限」這類，沒有檢查「不採計值必須小於兩個門檻」。`firstLowSbp` 先丟掉 `sbp < invalidBelowMmhg` 的讀數，再在剩下的裡面找 `sbp < 門檻`。
- 問題與觸發情境：系統管理者把「不採計」填成 100（想填 10 或把欄位看錯），門檻維持 90／100 → 版本通過驗證、附了出處就能標為生效 → 每一筆低於 100 的收縮壓都被當成不合理丟掉，剩下的沒有一筆會低於 90 或 100 → HISTORY_LOW_SBP、SAME_WINDOW_LOW_SBP 對每一位病人都寫下「未符合」，依據展開還寫著「最低收縮壓 N mmHg，沒有低於門檻」。真正掉到 80 的那幾次療程從紀錄上消失（整次療程只有低讀數時連療程數都不算）。另外，評估時 `parametersRecord(version.parameters)` 直接拿去算，版本裡少一個鍵（之後的版本替某一種規則加了參數、舊的生效版本沒有那一列）時 `sbp >= undefined` 恆為 false，結果是靜默的「資料不足」或「未符合」，沒有任何錯誤。
- 影響：書面確認閘門開了、規則對真實病人執行之後才有影響；護理師看到的是「沒有提示」，無從知道是門檻設壞了。
- 建議修法：(1) `validateRuleParameters` 加交叉檢查：`invalidBelowMmhg < nadirLowMmhg`、`invalidBelowMmhg < nadirHighMmhg`、`nadirLowMmhg <= nadirHighMmhg`；(2) `evaluatePatient` 在 `evaluateRule` 之前對這一版再跑一次 `validateRuleParameters`，不通過就把規則代號放進 `skippedNoActiveVersion`（或新增一類「門檻不完整」）並寫一筆稽核，不要算。要動 `packages/shared/src/rules.ts`、`rules.service.ts`，護理端系統管理的表單共用同一支驗證。工作量：小。風險：已經存在的草稿若違反新檢查，`upgradeDefaults` 與合成資料模式要能看到明確的訊息。
- 驗證方式：`apps/api/scripts/verify-iteration18.ts` 加兩段：建立 `invalidBelowMmhg = 100、nadirLowMmhg = 90` 的版本應回 400；直接在資料庫刪掉生效版本的一列參數後按「立即比對」，斷言沒有新增「未符合」紀錄且稽核有一筆略過。
- **修正（1205，迭代 47）**：規則參數驗證加「不採計值要低於兩個門檻」兩條；比對前再驗一次門檻，不通過的列入跳過清單並寫稽核（定時比對同一版同一天記一次），標生效前也再驗（400）。建議修法另一條「低門檻不高於高門檻」照樣算得出來、屬臨床門檻取捨，待決定、沒做。驗收：`verify-iteration47-S`。細節在實作規格書 4.47
- **1209 使用者定**：加「低門檻 ≤ 高門檻」的檢查（迭代 47 沒加的那一條），存檔、標生效、評估前一起驗。排進 G2，還沒做
- **1213**：排成迭代 53（實作規格書 4.53 第 4 列），同日做完
- **修正（1213，迭代 53）**：已修：加「低門檻不可高於高門檻」，存檔、標生效、比對前一起擋；系統管理「判斷規則」頁列出每一版照目前檢查的問題、那一版標不了生效；開機時沒有生效版而最新草稿違反的、合成資料模式比對略過的都印警告。驗收：`verify-iteration53-H`（舊的 `verify-iteration47-S` 那一條改成擋）。細節在實作規格書 4.53

### CARE-06 題庫版本不符一律拒收：伺服器手上有舊版題庫，卻不拿來驗離線暫存的問卷

- 類別：BUG
- 嚴重度：中
- 信心：已確認（伺服器這一半；平板那一半見 PAT-03）
- 位置：`apps/api/src/modules/symptoms/symptoms.service.ts:50`（先驗題庫、後查重）、`:189-197`、`apps/api/src/modules/content/content.service.ts:168-171`（`questionnaireByVersion` 已存在）
- 現況：`validateAnswers` 只拿「目前生效的那一版」比對，`dto.questionnaireVersion` 不同就回 400。問卷本身有存 `questionnaireVersion`，舊版題庫的列也都留著。
- 問題與觸發情境：病人 08:05 離線填完透析前問卷（題庫 v3，存在平板）→ 08:20 護理長發布 v4 → 08:30 平板連上線補送 → 400 → 平板把它移出佇列（PAT-03），護理端永遠看不到這位病人填的「有胸悶」。同一個順序也會發生在「已送出、回應在路上掉了」的重送：因為驗題庫排在查重（`createIfAbsent`）之前，其實已經存好的那一份也回 400，而不是 `duplicate: true`。註解說拒收是刻意的（同一題在兩版之間可能換過選項），但那個理由只成立在「拿新版解讀舊版」；用問卷自己宣告的那一版去驗就沒有這個問題。
- 影響：題庫改版當天正在療程中的病人；離線補傳（`OFFLINE_SYNC`）本來就是為了這種延遲送達設計的。
- 建議修法：`validateAnswers` 改成：版本與生效版相同 → 照舊；不同 → `questionnaireByVersion(dto.questionnaireVersion)` 找得到就用那一版驗並照存，找不到才回 400；另外先用 `clientReportId` 查重再驗題庫。要動 `symptoms.service.ts`，趨勢摘要（`trendFor`）以題目代號對答案，舊版多出來的題目本來就會被略過。工作量：小。風險：要確認 `ContentLabels` 對舊版題目與選項代號取得到字（沒有查證）。
- 驗證方式：`apps/api/scripts/verify-iteration9.ts` 加一段：以 v3 的作答在發布 v4 之後送出，斷言 201 且護理端 `latestSymptomReport.questionnaireVersion === 'v3'`；同一個 `clientReportId` 再送一次得到 `duplicate: true`。

### CARE-07 補改求助結果時 AI 初稿被清掉但不重排，草稿該不該存在也不重新判斷

- 類別：BUG
- 嚴重度：低
- 信心：已確認（讀過完整路徑；與 AI-02 相關）
- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:557-562`、`apps/api/src/modules/help-requests/help-response-draft.service.ts:76-78、127-143`、`apps/api/src/repositories/nursing-record.repository.ts:102-131`
- 現況：`amendOutcome` → `drafts.regenerate` → `records.recompose` 把整筆與各段的 `aiDraftText` 清成 null；`notifyAutoCreated`（排 AI 初稿）只在結案那一次呼叫。`regenerate` 只在「已經有草稿」時重組，不看 `shouldAutoCreate`。
- 問題與觸發情境：簡易版結案預設「已解決」（同時排了 AI 初稿）→ 5 分鐘後護理師補改成「持續觀察」→ 已經產生的 AI 初稿被清掉，沒有新的一件排進去，護理師開啟記錄只看到預填。若 AI 那一件還在跑，跑完會把照舊結果寫的初稿寫回去（AI-02）。另外：原本選「病人自行取消」（不建草稿）補改成「已解決」→ 這一則臨床求助從此沒有求助處置草稿；反過來補改成「病人自行取消」→ 草稿留著。
- 影響：迭代 39「建立就排」之後，簡易版補改結果是常見操作；護理師要自己再按一次產生初稿。
- 建議修法：`amendOutcome` 在 `regenerate` 回傳非 null 時呼叫 `drafts.notifyAutoCreated`（與 AI-02 的「初稿綁預填版本」一起做，舊的一件回來時才會被丟棄）；結果跨過「病人自行取消」時補建或作廢草稿。要動 `help-requests.service.ts`、`help-response-draft.service.ts`。工作量：小。
- 驗證方式：`verify-iteration39` 加一段：結案後補改結果，斷言 AI 工作佇列多一件、舊的一件完成後 `aiDraftText` 是新結果的內容。
- **1213 使用者定**：補改成需要草稿的結果就補建並排 AI 初稿；改成「病人自行取消」時草稿作廢、內容不刪，護理師改過或複製過的不作廢只提示。排成迭代 53（實作規格書 4.53 第 6 列），同日做完
- **修正（1213，迭代 53）**：已修：補改成需要草稿的結果時沒有草稿就補建並排 AI 初稿、作廢過的恢復並重組；改成「病人自行取消」時還沒簽核、護理師沒動過的草稿作廢（內容不刪、查得到、簽核回 409、不再排 AI、成效不算），動過的不作廢、記錄頁提示「這一則已改成病人自行取消」。驗收：`verify-iteration53-H`。細節在實作規格書 4.53

### CARE-08 求助類別可以從臨床組改到非臨床組，稽核不記這項變更，分派、草稿、規則跟著靜默改變

- 類別：架構
- 嚴重度：低
- 信心：已確認（AI 包交接線索，已順著路徑查證）
- 位置：`apps/api/src/modules/content/content.service.ts:134-154`、`packages/shared/src/content.ts:255-264`（`routeHelpRequest`）、`apps/api/src/modules/help-requests/help-response-draft.service.ts:76-78`、`apps/api/src/repositories/rule.repository.ts:402-408`
- 現況：`upsertHelpCategory` 對既有類別照單全收 `group` 與 `defaultSeverity`；稽核內文只寫文字與啟用狀態的前後值。
- 問題與觸發情境：內容管理把「胸悶」的組別誤存成非臨床、預設急迫度例行 → 之後病人按「胸悶」：分派標成「護佐」（`HelpRequestsPage.tsx:158` 顯示「分派：護佐」）、結案不再自動建求助處置草稿、SAME_WINDOW_SYMPTOM 規則不再把它算進「身體不舒服」。護理端的示警與聲音不看分派，所有人照樣收到（已確認 `routedTo` 只用於顯示），所以不是漏接；但事後從稽核看不出組別被改過。
- 影響：需要內容管理權限的人改錯；後果是紀錄與提示不完整，不是求助漏接。
- 建議修法：既有類別的 `groupCode` 不可改（要換組就停用舊的、新增一個代號），或至少把組別與預設急迫度的前後值寫進稽核並在畫面二次確認。要動 `content.service.ts`。工作量：小。
- 驗證方式：內容管理的驗收腳本加一段：對既有臨床類別送 `group: NON_CLINICAL` 應回 409（或稽核內文含「組別：臨床 → 非臨床」）。
- **修正（1205，迭代 47）**：既有類別從臨床組改到非臨床組要帶確認旗標，沒帶回 409 說明後果；稽核內文加組別與預設急迫度的前後值（有改才寫），新增時也寫；反方向不擋。剩下：護理端內容管理頁還沒加確認框，畫面上改這個方向會看到 409 的說明；要不要完全禁止改組屬護理部決定。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-09 在系統管理改任何一個結案選項，它的小字提示就被清空

- 類別：BUG
- 嚴重度：低
- 信心：已確認（讀過完整路徑）
- 位置：`apps/api/src/modules/operations/dto/operations.dto.ts:52-71`（DTO 沒有 `hint`）、`apps/api/src/modules/operations/help-resolution-options.service.ts:62-69`（`hint: input.hint ?? null`）、`apps/api/src/repositories/help-resolution-option.repository.ts:49-56`（`update: rest`）、`apps/api/src/app.module.ts:128-131`（`forbidNonWhitelisted`）
- 現況：全域驗證管線拒收 DTO 沒宣告的欄位，所以前端帶不了 `hint`；服務卻把 `input.hint ?? null` 寫進 upsert 的 update。
- 問題與觸發情境：護理長在系統管理把「調整姿勢」改個字或調排序（`SystemPage.tsx:919、943`）→ 那一列的 `hint`（「平躺、抬腿、翻身」）變成 null。預設 20 個選項有提示，改一個少一個，而且重新部署不會補回（`createMissing` 不動既有列）。
- 影響：結案畫面的小字說明逐漸消失；資料與統計不受影響。
- 建議修法：`update` 分支不要帶 `hint`（只在 `create` 時寫），或在 DTO 加上選填的 `hint` 並讓前端原樣帶回。要動 `help-resolution-options.service.ts`、`help-resolution-option.repository.ts`。工作量：小。
- 驗證方式：`verify-iteration9` 加斷言：改 `M_POSITION` 的 label 之後 `GET /help-resolution-options` 的 `hint` 仍在。
- **修正（1205，迭代 47）**：同 NADMIN-01 剩下：改字、停用沒帶小字時沿用原本的（明確送 null 才清）；新增選項時代號已存在就按不下去並提示改用該列的按鈕。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### CARE-10 沒有任何護理端在線、或一直沒人接手時，伺服器不偵測、不升級，平板照樣顯示「已經通知護理站」

- 類別：架構
- 嚴重度：重大
- 信心：已確認（伺服器端讀過完整路徑；平板端只查了顯示呼叫鈴提示的條件）
- 查證（1201）：部分成立；維持重大。後端確實沒有未接手的計時，也不知道有沒有護理端在線；護理端登入滿 8 小時到期後串流重連會被擋下，每天都有一段收不到的空窗。但「逾時升級」本身是清冊 Q-19 第 5 題（0909 提出、尚未答覆），不算新發現；總覽螢幕前端每 60 秒會再響一次，原報告「不會再提醒第二次」「快照不會響」說過頭。較小的第一步是只改病人端：未接手超過門檻（例如 60～120 秒，做成營運參數）就改顯示請按床邊呼叫鈴
- 位置：`apps/api/src/modules/realtime/realtime-state.service.ts:68、97-99、219-221`（`Subject` 沒有訂閱者時事件直接消失）、`apps/api/src/modules/help-requests/help-requests.service.ts:129-151`（回應不帶「有沒有人收到」）、整個 `apps/api/src` 找不到任何針對 PENDING 求助的計時或排程（以 `@Cron`、`setInterval`、`SchedulerRegistry` 與升級、未接手等字樣搜尋；找到的定時工作是綁定逾時、規則比對、績效快照、備份、匯出紀錄、床邊錄音，沒有一支讀求助）、`packages/shared/src/help-countdown.ts:22`（`HELP_SENT_NOTE`）
- 現況：求助寫進資料庫、對記憶體裡的 `Subject` 送一次事件就算完成。伺服器不知道當下有幾條護理端串流、不記錄事件有沒有送到任何人、也沒有「PENDING 超過 N 秒」的再次示警或升級。平板只在自己連不上伺服器時顯示「請按床邊呼叫鈴」（`HelpTask.tsx:272`、`App.tsx:693`），送成功之後不看那一則有沒有被接手。
- 問題與觸發情境：護理站電腦的瀏覽器被關掉、電腦睡眠、或登入滿 8 小時逾時（總覽螢幕蓋上「登入已逾時」，NCORE-03）→ 沒有任何護理端連線 → 病人按求助 → 201、平板顯示「已經通知護理站」→ 沒有任何地方響。病人以為有人會來，不會去按呼叫鈴。即使有人在線，漏看的一則也只是一直留在清單上，伺服器不會再提醒第二次。API 重新啟動後也沒有「重新啟動前還沒人接手的求助」的補發，靠的是前端重連後的 `HELLO` 快照（而快照不會響，NCORE-04）。
- 影響：護理站沒人盯著畫面的每一段時間（交班、晚班人少、電腦重開機後還沒登入）。這是這套系統「取代呼叫鈴」這個用途的單點。
- 建議修法：(1) `RealtimeController.stream` 訂閱與退訂時在 `RealtimeStateService` 記連線數（`finalize` 運算子退訂時減一）；(2) `raise` 的回應加一欄「護理端目前有沒有人在線」，為 0 時平板改顯示「護理站目前沒有人在看系統，請按床邊呼叫鈴」；(3) 加一支每 15～30 秒的掃描，以資料庫的 `raisedAt`／`receivedAt` 找出 PENDING 超過門檻（做成營運參數）的求助，重新發一次 `HELP_REQUEST`（帶 `reminder: true`），並讓 `/device/help-requests/mine` 帶出「還沒有人接手」讓平板提示呼叫鈴。計時以資料庫時間為準，API 重新啟動後第一輪掃描自然補上。要動 `realtime-state.service.ts`、`realtime.controller.ts`、`help-requests.service.ts`、共用型別與兩個前端。工作量：中～大。風險：再次示警的頻率要與護理部確認，免得變成噪音；要升級給誰（護理長、另一個護理站）屬流程決定，建議列入待確認事項。
- 驗證方式：新增一支驗收腳本：不開任何串流時送求助，斷言回應標示沒有人在線；開一條串流、建立求助後不接手，等超過門檻，斷言收到第二則帶提醒旗標的事件；重新啟動 API 後同樣收得到。
- **1209 使用者定門檻**：使用者要求以掉針推算（靜脈端掉針時血照血流速外流，以每分鐘 300 mL 算，90 秒約 450 mL；靜脈壓警報常偵測不到），改成依求助類別的預設嚴重度分兩段——緊急類一送出就提示同時按床邊呼叫鈴，其他類維持營運參數（預設 90 秒）。排進 G2，還沒做；伺服器端的計時與升級照舊等清冊 Q-19
- **1213 使用者定伺服器那一半**：記錄護理端有沒有人在線，沒人在線時平板直接請病人按呼叫鈴；沒人接手超過營運參數（預設 90 秒）重送一次提醒，每則一次；不升級、不通知特定的人（等 Q-19）。連同 1209 的平板那一半排成迭代 53（實作規格書 4.53 第 2、3 列），同日做完
- **修正（1213，迭代 53）**：已修（伺服器與平板兩半）：伺服器記護理端串流條數（總覽螢幕的顯示用帳號也算），求助回應與「我的求助」帶 `nurseOnline`；沒人接手超過營運參數 `HELP_UNACKNOWLEDGED_REMIND_SECONDS`（預設 90 秒）重送一次提醒，每則一次、重新啟動後補上、寫稽核；平板依序判「護理站目前沒有人在看系統」、緊急類一送出就請同時按呼叫鈴、其他類 90 秒。剩下：升級給特定的人等清冊 Q-19 第 5 題。驗收：`verify-iteration53-H`、`verify:iteration53`。細節在實作規格書 4.53

### CARE-11 護理端串流的身分重新驗證

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小～中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/CARE.md`「CARE-11」
- **修正（1205，迭代 47）**：護理端串流在登出、改密碼、作廢、登入階段到期時結束，另每 3 次心跳重查一次（作廢、到期、帳號不在職、失去病人監看權限）。驗收（`verify-iteration47-S`）：登出 16 毫秒內串流結束、舊權杖重連 401、別人照收；停用帳號 3 秒內結束；到期準時結束。細節在實作規格書 4.47

### CARE-12 倒數自動送出只試一次，失敗就永久停掉，不重試

- 類別：架構
- 嚴重度：中
- 信心：已確認（刻意設計，依據 `help-countdown.ts:54、166-169` 的註解與 FR-P06 1123）
- 位置：`packages/shared/src/help-countdown.ts:94-105、166-169`、`apps/patient-pwa/src/tasks/HelpTask.tsx:167、182`、`apps/patient-pwa/src/device.ts:85`（單次請求 8 秒逾時）
- 現況：倒數跑完 → `helpFlowOnTick` 回 `RAISE` → 請求失敗 → `helpFlowFailed` 把 `autoStopped` 設為 true → `helpCountdownVisible` 從此是 false，`helpFlowOnTick` 不再送。畫面顯示「沒辦法通知護理站，請按床邊呼叫鈴或出聲叫護理人員」。
- 問題與觸發情境：倒數自動送出要接住的正是「開了求助畫面卻沒辦法再點」的病人。Wi-Fi 換基地台的那一兩秒、或伺服器這一次回應超過 8 秒 → 唯一的一次自動送出失敗 → 之後網路恢復也不會再送，畫面要求一位可能已經沒辦法操作的病人自己去按呼叫鈴。同一次開啟畫面的 `clientRequestId` 固定，伺服器以它查重，重送是安全的（不會變成兩則）。
- 影響：需要自動送出的那一下剛好失敗；後果是沒有人被通知。
- 建議修法：自動送出失敗時不要直接 `autoStopped`，改成有上限的重試（例如每 3 秒一次、最多 5 次，期間畫面同時顯示呼叫鈴提示），全部失敗才停；`HelpFlow` 加 `autoAttempts`。搭配 CARE-02 的修法（重送時伺服器會補推播），重試才真的有用。要動 `help-countdown.ts`、`HelpTask.tsx`、對應的驗收腳本（迭代 33 那一支逐條走這些純函式）。工作量：小。風險：SRS 4.4「求助不做離線暫存重送」指的是離線佇列，這裡是畫面還開著時的即時重試，建議在規格補一句分清楚。
- 驗證方式：迭代 33 的驗收腳本加案例：`helpFlowFailed` 之後下一個 tick 仍回 `RAISE`，第 6 次才回 `NONE`。

### CARE-13 營運參數只逐項驗範圍，幾組互相矛盾的值存得進去，功能靜默失效

- 類別：BUG
- 嚴重度：中
- 信心：已確認（心理社會趨勢、麻將趨勢、連點成畫基準三組讀過算式；GAME 包交接線索）
- 位置：`apps/api/src/modules/operations/operational-settings.service.ts:82-89`、`apps/api/src/modules/feedback/psychosocial-rule.ts:25-37`、`packages/shared/src/patient-detail.ts:173-174`、`apps/api/src/modules/patient-detail/patient-detail.service.ts:186-197`
- 現況：`update` 只檢查「這一項在自己的 min～max 之間」。
- 問題與觸發情境：
- 心理社會趨勢偏離：中位數取「近 windowCount 次」，其中包含最近的 consecutiveCount 次。`consecutiveCount > windowCount / 2` 時，最近那幾次自己就是中位數（或以下），「每一次都比中位數低 dropPoints 分」在數學上不可能成立。例：護理長想嚴一點，把連續次數從 2 改成 4（視窗維持 6）→ 之後沒有任何病人會被列出，畫面寫的是「未連續 4 次低於自己的中位數」。允許範圍是連續 1～10、視窗 3～30，預設 2 與 6。
- 麻將趨勢：`GAME_TREND_MIN_BASELINE_TABLES`（3～100）大於 `GAME_TREND_BASELINE_TABLES`（5～200）時，基準最多取 baselineTables 桌，永遠少於下限 → 永遠是「資料不夠」。
- 連點成畫：`CONNECT_DOTS_MIN_BASELINE_STANDARDS`（2～36）大於 `CONNECT_DOTS_BASELINE_STANDARDS`（1～36）同理（GAME 包線索）；`CONNECT_DOTS_STANDARD_FROM_MINUTE` 大於等於 `TO_MINUTE` 的行為待查證。
- 影響：有營運參數權限的人改錯一格；後果是提示不再出現，而且畫面上看起來像「沒有符合的病人」。
- 建議修法：在 `packages/shared/src/operations.ts` 加一張跨參數規則表（成對的鍵與關係，例如 `consecutive * 2 <= window`、`minBaseline <= baseline`、`from < to`），`OperationalSettingsService.update` 以「改完之後的整組值」檢查，前端設定頁共用同一張表顯示原因。工作量：小。風險：現場資料庫裡已經存在的矛盾值要在啟動時列警告，不要擋啟動。
- 驗證方式：營運參數的驗收腳本加：視窗 6 時把連續次數設 4 應回 400；`psychosocial-rule` 以 `[1,1,1,1,5,5]`、連續 4、視窗 6 斷言目前恆為未符合（修法前的行為）作為回歸案例。
- **修正（1205，迭代 47）**：shared 加營運參數交叉規則四條（連續次數 ×2 不超過中位數次數、麻將與連點成畫的基準下限不超過基準、標準版起不晚於止）；改一項時以改完之後的整組值、只看牽涉這一項的規則檢查，矛盾回 400 帶說明；啟動時列警告不擋。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-14 還有未接手的求助時再開一次求助畫面，會再建一則；沒有合併、沒有頻率限制

- 類別：架構
- 嚴重度：中
- 信心：已確認（SEC 包交接線索，已查證）
- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:89-152`、`apps/api/src/repositories/help-request.repository.ts:77-93、106-113`、`apps/patient-pwa/src/App.tsx:827`
- 現況：查重只看 `clientRequestId`；平板每開一次求助畫面換一個新的（`App.tsx:827`）。`raise` 不看這次綁定是不是已經有同類別、還沒人接手的求助。
- 問題與觸發情境：病人等不到人，回首頁再按一次「我需要協助」，重複 6 次 → 6 則 PENDING、護理端響 6 次；每一則都要各自結案，結案必填處理方式與處理結果（`ResolveHelpRequestDto`），護理師要點 6 輪，或逐一取消。這 6 則都進求助件數、回應時間與再發統計。清單查詢 `listByStatuses` 以 `raisedAt` 由新到舊取前 100 筆，洗到超過 100 則時最舊（等最久）的那幾則會掉出清單。持有平板金鑰與 Session Token 的程式也可以無限制地送。
- 影響：焦慮或等很久的病人是常態；後果是護理端被同一位病人的重複求助占滿、統計失真。
- 建議修法：`raise` 在建立前查這次綁定是否有同類別的 PENDING 求助：有就不新增，在那一則上記「病人又按了一次」（次數與最後時間兩欄），並重發一次 `HELP_REQUEST` 讓護理端再響（這本身就是合理的升級訊號，與 CARE-10 的提醒共用）；不同類別照舊新增。另外對同一個綁定加每分鐘上限。清單查詢改成 PENDING 一律全取、以 `raisedAt` 由舊到新。要動 `help-requests.service.ts`、`help-request.repository.ts`、schema（兩個欄位）。工作量：中。風險：倒數模式「還沒選」與之後點類別本來就是同一則，不受影響；合併規則要讓護理部確認。
- 驗證方式：求助驗收腳本加：同一綁定以不同 `clientRequestId` 連送三次同類別，斷言資料庫只有一則、串流收到三次事件、`pendingHelpRequestCount` 為 1。
- **修正（1204，迭代 45）**：同一次綁定還沒人接手、類別與急迫度相同、這次沒帶附註或附註相同的求助，併進原本那一則：記次數與最後時間（`repeat_count`、`last_repeated_at`）、寫稽核、推播讓護理端再響一次，回應帶 `merged`；其餘照舊另建一則。未接手清單一律全取，不受 100 筆上限。合併規則待護理部確認；同一綁定每分鐘上限沒做（會擋掉求助，屬臨床決定）；被併入那次的識別碼沒存，平板重送同一個識別碼時會多算一次「又按了一次」（多響一次，不會多一則）。細節在實作規格書 4.45
- **1213 使用者定**：同一次綁定、同類別、還沒人接手的一律併入；急迫度較高就把原本那一則往上調（只升不降、再響一次），附註不同就接在後面；每分鐘上限不做。排成迭代 53（實作規格書 4.53 第 5 列），同日做完
- **修正（1213，迭代 53）**：已修：同一次綁定、同類別、還沒人接手的一律併進同一則，急迫度只升不降（稽核寫前後、護理端再響），附註不同接在後面，接起來超過 300 字另建一則；每分鐘上限照使用者決定不做。驗收：`verify-iteration53-H`（舊的 `verify-iteration45-H` 第 4 步跟著改）。細節在實作規格書 4.53

### CARE-15 幾個端點對壞輸入回 500 而不是 400 或 404

- 類別：BUG
- 嚴重度：低
- 信心：已確認（讀程式推得，沒有實際送請求）
- 位置：`apps/api/src/modules/symptoms/dto/symptoms.dto.ts:76-80`＋`symptoms.service.ts:129-133`、`apps/api/src/modules/rules/rules.controller.ts:184`、`apps/api/src/modules/operations/operational-settings.service.ts:82-97`、`apps/api/src/modules/handlers/handlers.service.ts:114-117`
- 現況與觸發情境：
- `GET /symptom-reports/trend/:patientId?windowDays=abc`：DTO 只有 `@Type(() => Number)`，NaN 一路進到 `new Date(NaN)`，Prisma 丟驗證錯誤 → 500。
- `GET /rules/outputs?patientId=a&patientId=b`：參數變陣列進 Prisma → 500（SEC 包線索，屬實）。
- `PUT /operational-settings/constructor`（或 `toString`）：`OPERATIONAL_SETTING_BY_KEY` 是一般物件，取到原型上的函式，範圍檢查的兩個比較對 undefined 都是 false 而通過，接著 `update` 找不到那一列 → 500（NADMIN 包線索；因為儲存庫用的是 `update` 不是 upsert，不會多出一列）。
- `POST /handlers/declarations` 帶不存在的 `subjectId`：`declare` 不查那一筆存不存在，upsert 撞外鍵 → 500；存在但還沒到那一步的（例如還沒簽核的護理紀錄）也照樣記得進去。
- 影響：都要登入後才打得到，結果只是錯誤碼不對與多一筆 5xx 紀錄。
- 建議修法：`windowDays` 加 `@IsInt() @Min(1) @Max(365)`；`patientId` 用 DTO 加 `@IsString()`；定義表查找改 `Object.hasOwn(OPERATIONAL_SETTING_BY_KEY, key)`（文字版同）；`declare` 先以 `subjectType` 查那一筆存在。工作量：小。
- 驗證方式：各自的驗收腳本加一個壞輸入案例，斷言 400 或 404。
- **修正（1205，迭代 47）**：症狀趨勢天數加整數與 1～365 範圍、規則產出查詢的參數給成陣列回 400、營運參數與文字營運參數的定義查找改 `Object.hasOwn`（`constructor`、`__proto__` 回 404）、宣告處理者與「我不在名單上」先查被指名的那一筆存在（不存在回 404、不建名冊身分）；接手、結案等內部指名路徑不加查詢。「存在但還沒到那一步也記得進去」屬 FR-M13 流程決定，沒擋。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-16 病人把同一則求助改成緊急（或從非臨床改成臨床）時，護理端不重新示警

- 類別：架構
- 嚴重度：中
- 信心：已確認（刻意設計，依據 `help-requests.service.ts:161` 的註解與 FR-P06 1123；前端 `realtime-context.tsx` 的 `pruneAlerts` 註解同樣寫「不重新示警」）
- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:164-231`（`updateByPatient` 只呼叫 `refreshTreatmentSession`）、`apps/api/src/modules/realtime/realtime-state.service.ts:145`（只發 `PATIENT_STATE`）
- 現況：迭代 33 起「點一個類別就送出，之後改類別、改急迫度都是更新同一則」。更新時重算分派、寫稽核、推一則 `PATIENT_STATE`；`HELP_REQUEST`（會響、會跳橫幅的那一種）只在建立時發一次。
- 問題與觸發情境：病人先點了「想喝水」（非臨床、例行，分派標成護佐）→ 護理端響一次，護理師看一眼判斷不急 → 30 秒後病人在同一個畫面改點「胸悶」並把急迫度改成緊急 → 伺服器把同一則改成臨床、緊急、分派給緊急處理小組，護理端只有那一列的字與顏色換掉，沒有聲音、沒有新的橫幅。倒數模式下第一次點什麼完全看病人手指落在哪裡，「先送出一個不對的、再改」正是這個流程預期的用法。
- 影響：已經被看過一眼並判定不急的求助，升級成緊急時沒有任何主動提示；要等護理師再看一次畫面。
- 建議修法：`updateByPatient` 在「急迫度變成緊急」或「分派由護佐變成護理師／緊急處理小組」時改呼叫 `publishHelpRequest`，事件帶 `escalated: true`，前端以較明顯的方式再示警一次；其餘更新（補說明、同級換類別）照舊不響。要動 `help-requests.service.ts`、`RealtimeEvent` 型別、護理端 `realtime-context.tsx`。工作量：小。風險：要與「護理端已經示警過了，不重響」的原意對齊，只對升級方向重響。
- 驗證方式：迭代 33 的 API 驗收腳本加：建立例行求助後以 PATCH 改成緊急，斷言串流多收到一則 `HELP_REQUEST` 且帶升級旗標；改說明時沒有。

### 他包線索的查證結果

- NCORE-05（`realtime-state.service.ts:102-110、142-145` 快照只收「今天」排班日的療程）：屬實。`overview()` 只回 `states`，`refreshTreatmentSession` 對排班日不是 `cachedDate` 的療程只發事件、不進快取；跨過午夜仍在透析的療程，前端 15 秒輪詢的快照會把它蓋掉。同一個日界線也用在 `rules.service.ts:650`（`openSessionsOn(todayScheduledDate())`，定時比對跨日後不再看這些療程）與 `help-bedside.service.ts:67`（`peek` 取不到時床號退回院方資料的床）。修法建議：快取的成員條件改成「今天排班日，或仍有有效綁定／仍是進行中」。不另列編號。
- NCORE-04（重連後不跳橫幅）：伺服器端確認沒有事件序號與補送，重連只有 `HELLO` 快照；快照裡每一則求助都帶狀態與 `raisedAt`，前端有足夠資料自己比對出「斷線期間新增的 PENDING」。若要在伺服器補，做法併入 CARE-10 的定時再示警。
- NCORE 交接（`acknowledge` 先讀後寫）：屬實，併入 CARE-03。
- PAT-12（`resolveRaisedAt` 只擋未來）：屬實（`help-requests.service.ts:756-763`）。伺服器端的後果：`registerArrival` 的分鐘數與績效的回應時間＝伺服器時間減平板時間；`recurrenceFor` 的回看視窗、清單排序、規則的「開始後第幾分鐘」（`evaluators.ts:349`）都用這個值。求助不做離線暫存，送達時間就是按下時間，建議伺服器把 `raisedAt` 夾在「收到時間的前 2 分鐘內」，超出就用收到時間並在稽核註記。同類：`patient-home.service.ts:309-320` 的問卷到期用平板的 `reportedAt` 對伺服器的現在，平板時鐘慢超過間隔（預設 120 分鐘）時剛填完又判定到期，應改用 `receivedAt`。
- PAT 交接（`raise` 推播失敗後重送不再推）：屬實，見 CARE-02。
- PAT-03／PAT 交接（題庫版本不符拒收、哪些情況回 5xx）：見 CARE-06；會回 5xx 的是 `submit` 寫入後 `refreshTreatmentSession` 的讀取失敗（`symptoms.service.ts:84-99`，問卷已經存好），與資料庫連線等待逾時。
- AI 交接（`content.service.ts:134` 臨床類別改成非臨床）：屬實，見 CARE-08；護理端示警不看分派，不會漏接。
- AI 交接（補改結果清掉 AI 初稿不重排）：屬實，見 CARE-07。
- GAME-04（兩人認領同一筆未指名事件）：計分在 GAME 包。本包的 `HandlersService.declare`（`handlers.service.ts:114-117`）是先讀後 upsert，同時指名時後寫的贏、資料只有一列，稽核的「原本是」可能寫錯人；不另列。
- SEC 交接（`handlers.controller.ts:83-88` 任何人可改指名）：屬實而且是刻意的（FR-M13「之後還可以補選、更正」，只留稽核）；沒有時間限制，已結算期間之後仍可改，請與 GAME-05 一起看。
- SEC 交接（`rules.controller.ts:28-52` 巢狀內容）：服務有擋。`validateRuleParameters` 逐鍵檢查安全整數、範圍與多餘的鍵，`validateNormStrata` 限 40 組並逐格檢查。
- SEC 交接（`patient-home.service.ts:143` 沒經過檢驗值開關）：不成立。面板只取 `DRY_WEIGHT` 與 `UF_TARGET` 兩種代號（`:194、215`），院方檢驗檔的值（血紅素、白蛋白等）不會被讀出來顯示。
- GAME 交接（連點成畫兩個門檻沒有跨參數檢查）：屬實，見 CARE-13。

## 最佳化機會

### CARE-O1 總覽快取加一支定時核對，取代「每個寫入點都記得重算」

- 位置：`apps/api/src/modules/realtime/realtime-state.service.ts:224-268`
- 依據：CARE-01、CARE-02、NCORE-05 是同一個結構問題的三個症狀：快取只靠寫入方呼叫 `refreshTreatmentSession`，漏呼叫（平板輪詢）、呼叫失敗（讀取逾時）、成員條件不對（跨日）都沒有第二道。`buildStatesForDate` 一次是 6 個批次查詢，40 床時很輕。
- 做法：每 30～60 秒在背景跑一次 `buildStatesForDate`（加上仍有有效綁定的非今日療程），與 `states` 逐列比對，不同的才 `set` 並發 `PATIENT_STATE`；`ensureToday` 的整批重建與 `refreshTreatmentSession` 的單列寫入用同一個序號避免舊結果蓋新結果。
- 工作量：中。預期效益：平板斷線、推播失敗、跨日三類問題最遲一個週期內自己修正。

### CARE-O2 營運參數與功能開關的讀取集中成一次

- 位置：`apps/api/src/modules/operations/operational-settings.service.ts:54-57`、`apps/api/src/modules/patient-home/patient-home.service.ts:239-243、260-273、296-312`、`apps/api/src/modules/realtime/realtime-state.service.ts:194-198`
- 依據：`valueOf` 每呼叫一次就是一個 `findUnique`（還帶 `updatedBy` 的關聯）。`GET /device/home` 一次請求讀 11 個營運參數、5 個功能開關，再加面板、跑馬燈、問卷、遊戲化，合計二十幾個查詢；每台平板每 60 秒一次。`refreshTreatmentSession` 每次也讀一個。全系統只有一條資料庫連線，這些小查詢與求助的寫入排同一條隊。
- 做法：`OperationalSettingsService` 在記憶體放一份全表（後端是唯一寫入者，`update`／`updateText` 之後更新；比照 `NavigationService` 的做法），`valueOf` 改成同步查表；或至少提供 `valuesOf(keys[])` 以一個查詢取齊。
- 工作量：小。預期效益：首頁端點的查詢數少一半以上，求助路徑少一個查詢。
- **修正（1205，迭代 47）**：營運參數數值在記憶體放一份全表，改值後作廢重讀（讀到一半被作廢的不存），勞動條件也用它；平板首頁讀營運參數的查詢 9 次 → 0 次、回應改前改後相同。文字營運參數不快取（迭代 36 驗收直接改資料庫要立刻生效）。功能開關那一半不成立：早就放在記憶體。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-O3 `GET /help-requests` 每一則各查一次趨勢與題庫

- 位置：`apps/api/src/modules/help-requests/help-requests.service.ts:634-661`、`apps/api/src/modules/symptoms/symptoms.service.ts:125-178`
- 依據：`withBackgroundAll` 對每一列平行做 `trendFor`（病人、近期問卷含作答、標籤、生效題庫含全部題目與選項，4 個查詢）、本次療程問卷、再發查詢（帶完整關聯）。10 則未結案就是約 60 個查詢，其中生效題庫每一則都重讀一次、同一位病人的趨勢也重算。接手、結案等每一個動作的回應也走這一支（單列）。
- 做法：題庫在迴圈外讀一次傳進去；以病人為鍵去重趨勢；`listPriorSameCategory` 改成只取需要的欄位。
- 工作量：小。預期效益：求助清單頁在求助多的時候（正是最忙的時候）回應時間按比例下降。
- **修正（1205，迭代 47）**：求助清單的趨勢以病人去重、題庫與標籤只讀一次，本次療程問卷以療程去重，同類前次求助只取用得到的 6 欄。五則求助的清單回應改前改後逐字相同，生效題庫查詢 5 → 1 次。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-O4 規則定時比對：先查「比過了沒有」再讀歷史，單一病人失敗不要中斷整輪

- 位置：`apps/api/src/modules/rules/rules.service.ts:643-686、715-719`、`apps/api/src/modules/rules/rules-sweep.task.ts:27-38`
- 依據：每 180 秒，對今天每一個療程與近 180 天有血紅素的每一位病人，都先 `loadContext`（6 個查詢，含 90 天內最多 30 次療程的全部生命徵象與求助）才算出 `subjectKey`、才發現已經比過。穩定狀態下每一輪都把全中心的歷史讀一遍卻不產生任何新紀錄。另外整輪只有最外層一個 try/catch，任何一位病人丟例外，排在後面的病人這一輪都不比對；例外若是資料造成的，每一輪都卡在同一位。`blockedNoted`（`:113`）每天每位真實病人加一個鍵，只在改閘門時清空。
- 做法：先用便宜的查詢取得各規則的 `subjectKey`（療程 id、最新血紅素 id、最新適足性計算 id、最新標準版 id），`evaluationExists` 為真就跳過，全部都比過就不讀歷史；`sweep` 迴圈內逐位病人 try/catch 並記下病人與規則代號；`blockedNoted` 換日時清空。
- 工作量：小～中。預期效益：定時比對的讀取量降到只剩有新資料的病人；一位病人的壞資料不影響其他人。
- **修正（1205，迭代 47）**：一輪共用閘門、規則定義與不採計來源；每位病人先用只取識別碼的查詢算比對主體鍵並一次查齊「比過沒有」，全部比過就不讀歷史；單一病人失敗記下病人與規則、不中斷整輪；「一天只記一次」的鍵換日清空；歷史查詢排序加 id（同時間兩筆時順序固定）。第一輪 12 筆比對結果逐筆相同，第二輪讀歷史 8 → 0 次。驗收：`verify-iteration47-S`。細節在實作規格書 4.47

### CARE-O5 串流的每一條連線設寫入上限

- 位置：`apps/api/src/modules/realtime/realtime.controller.ts:42-57`、`node_modules/@nestjs/core/router/router-response-controller.js`（`concatMap` 逐則等寫入完成）
- 依據：Nest 對每一條 SSE 連線用 `concatMap` 排隊寫出，沒有上限；對端不收（電腦睡眠、網路半開）時事件與心跳一直在記憶體裡排，直到 TCP 層發現斷線。廣播本身是同步的，一條慢連線不會拖住其他連線。與 SEC-08（轉送層不關上游連線）疊在一起時，死連線會越積越多。
- 做法：串流管線加 `bufferCount`／自訂運算子，排隊超過 N 則就結束這一條連線（前端有 45 秒看門狗會重連並取得 `HELLO`）。
- 工作量：小。預期效益：死連線占用的記憶體有上限。
- **修正（1205，迭代 47）**：每條串流連線的回應緩衝滿了之後再排 500 則就斷線並結束串流，收到 drain 歸零。驗收（`verify-iteration47-S`）以假的回應物件驗（一直滿：第 501 則切斷；定時 drain：不切斷）；Windows 開發機的送出緩衝很大，驗不出真的 socket 塞住，院內 Linux 主機才會輪到這個上限。細節在實作規格書 4.47

## 版本歷程

| 定版                                                                                          | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/notes/project-audit-care-realtime-detail/) | 2026-12-23 | CARE-04、05、07、10、14 補 1213 定案與排成迭代 53；CARE-04、05、07、10、14 補修正（1213，迭代 53）                                                                                                                                                                                                                                                                                                                                                                                                 |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/project-audit-care-realtime-detail/) | 2026-12-09 | CARE 各則補上修正紀錄：迭代 45 做完求助狀態改條件式更新、搶接回 409（CARE-03）與同一綁定重複求助合併（CARE-14，合併規則待護理部確認）；迭代 47 做完 CARE-05、08、09、11、13、15 與 CARE-O2～O5，含規則門檻驗證、類別改組要確認並留稽核、護理端串流登出即斷、營運參數交叉檢查與記憶體快取、串流緩衝上限，CARE-O2 功能開關那一半不成立；新增「1209 使用者定」：CARE-04 沒人接手的求助不由系統取消、CARE-05 加低門檻不高於高門檻、CARE-10 依掉針推算改成緊急類一送出就提示按呼叫鈴，都排進 G2、還沒做 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-care-realtime-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之一之一（臨床即時流程）完整版，共 16 則（重大 2、高 1）與最佳化 5 則；重大是求助推播失敗不補送（CARE-02）與沒人接手或沒有護理端在線時平板仍說已通知（CARE-10），高是總覽的平板連線狀態不更新（CARE-01）；3 則獨立查證成立或部分成立，一則牽涉安全細節只列主題                                                                                                                                                                                                            |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
