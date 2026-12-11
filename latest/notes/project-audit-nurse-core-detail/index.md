# 全專案稽核與修正規劃之三之一：護理端核心（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之三：護理端](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `NCORE`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/NCORE.md`。

______________________________________________________________________

## 摘要

- 共 18 則：重大 0、高 4、中 8、低 6；另有最佳化機會 6 則
- 類別：BUG 16、漏洞 2
- 高：NCORE-01 簡易版延後送出的結案／下機會遺失
- 高：NCORE-02 護理記錄頁換病人時記到錯的病人
- 高：NCORE-03 多個分頁之間的登入狀態同步
- 高：NCORE-04 斷線期間的新求助重連後不跳專業版橫幅
- 查證：4 則經另一個子代理獨立查證（成立 3、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 2 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過 `apps/nurse-pwa/src` 非 pages 的程式檔：App.tsx、main.tsx、api.ts、auth-context.tsx、realtime.ts、realtime-context.tsx、connection-status.tsx、wall-alarm.ts、feature-flags-context.tsx、navigation-context.tsx、ui-mode-context.tsx、components.tsx、bedside-brief.tsx、bedside-suggestions.tsx、dashboard-charts.tsx、handler-picker.tsx、status-visuals.ts、feedback-link.tsx、showcase-badge.tsx、ai-job.tsx、GardenArt.tsx、Icon.tsx、qr-code.tsx、rule-output.tsx、trend-chart.tsx。
- 完整讀過 `simple/` 全部 8 檔：Workbench、Trays、TabletCell、actions、interaction、model、overlay、undo。
- 完整讀過 pages：LoginPage、ChangePasswordPage、HelpRequestsPage、WallDisplayPage、ConsolePage、OverviewPage、PatientDetailPage、NursingRecordsPage、ShiftsPage、ShiftStaffingCards。
- 設定檔：vite.config.ts、index.html、public/manifest.webmanifest、tsconfig.json、package.json；現有 `dist/assets` 的檔案大小。
- 為確認前端假設讀過的後端片段：realtime.controller.ts、realtime-state.service.ts（60～244 行）、nurse-auth.guard.ts、auth.service.ts（logout／權杖期限）、help-requests.service.ts acknowledge、nursing-records.service.ts createPrefill／createHelpResponse／sign、nurses.controller.ts 權限、shared 的 feedbackFormUrlProblem 與班別定義。
- 只略讀：`icon-data.ts`（產生的向量資料）；styles.css、workbench.css、design-tokens.css 只看字型、動畫與選擇器（依指派只評估體積與效能），未逐行看樣式。
- 沒有跑 `vite build`（會寫入 dist），bundle 大小取自 11/25 既有的 dist，可能與目前程式略有出入。

## 發現總表

| 編號     | 類別 | 嚴重度 | 信心         | 查證     | 工作量 | 一句話                                      |
| -------- | ---- | ------ | ------------ | -------- | ------ | ------------------------------------------- |
| NCORE-01 | BUG  | 高     | 已確認       | 成立     | 小～中 | 簡易版延後送出的結案／下機會遺失            |
| NCORE-02 | BUG  | 高     | 表單沿用已確 | 部分成立 | 小     | 護理記錄頁換病人時記到錯的病人              |
| NCORE-03 | 漏洞 | 高     | 已確認       | 成立     | 小～中 | 多個分頁之間的登入狀態同步                  |
| NCORE-04 | BUG  | 高     | 已確認       | 成立     | 小     | 斷線期間的新求助重連後不跳專業版橫幅        |
| NCORE-05 | BUG  | 中     | 已確認       | —        | 中     | 療程跨過午夜後求助不進總覽螢幕與簡易版      |
| NCORE-06 | BUG  | 中     | 已確認       | —        | 小     | 緊急通報清單不隨別人接手更新                |
| NCORE-07 | BUG  | 中     | 已確認       | —        | 小     | 緊急通報頁「取消」一按即生效                |
| NCORE-08 | BUG  | 中     | 很可能       | —        | 小     | 草稿卡連點核准／退回作用到下一則            |
| NCORE-09 | BUG  | 中     | 已確認       | —        | 小～中 | 一般護理師申請不了換班                      |
| NCORE-10 | BUG  | 中     | 很可能       | —        | 小     | API 請求沒有逾時，簡易版動作佇列會卡死      |
| NCORE-11 | 漏洞 | 中     | 已確認       | —        | 中     | 共用電腦的身分切換                          |
| NCORE-12 | BUG  | 中     | 很可能       | —        | 中     | 沒有取消的請求，舊回應蓋掉新資料            |
| NCORE-13 | BUG  | 低     | 已確認       | —        | 小     | 預填草稿可重複建立                          |
| NCORE-14 | BUG  | 低     | 已確認       | —        | 小     | 功能開關讀取失敗一律當全關                  |
| NCORE-15 | BUG  | 低     | 待查證       | —        | 小     | 總覽螢幕音效狀態不監看                      |
| NCORE-16 | BUG  | 低     | 很可能       | —        | 中     | 沒有 service worker，停機時重新載入就回不來 |
| NCORE-17 | BUG  | 低     | 已確認       | —        | 小     | 護理記錄未簽核的修改離開即丟失              |
| NCORE-18 | BUG  | 低     | 已確認       | —        | 小     | 登出不清即時層狀態                          |

## 發現明細

### NCORE-01 簡易版延後送出的結案／下機會遺失

- 類別：BUG
- 嚴重度：高
- 信心：已確認（讀過完整路徑）
- 查證（1201）：成立；登出時先作廢權杖才送延後的動作，必定 401 且錯誤被吞掉
- 位置：`apps/nurse-pwa/src/simple/undo.tsx:66-92`、`apps/nurse-pwa/src/auth-context.tsx:76-84`、`apps/nurse-pwa/src/simple/Workbench.tsx:365-367`、`apps/nurse-pwa/src/simple/actions.tsx:194-225、369-419`
- 現況：結案、下機、確認下機用 `undo.defer` 延後 8 秒才送。UndoProvider 從畫面移除時的 cleanup 想「立刻送出」：`for (const entry of entriesRef.current) void entry.commit?.().catch(() => undefined);`。`schedule` 用 `[...current.slice(-2), entry]` 只留最後 3 筆在 `entries`，計時器卻照留。
- 問題與觸發情境：(1) 護理師在簡易版點了處理方式結案，8 秒內按右上角「登出」→ `logout()` 先 `await api.logout()`（伺服器把這張權杖作廢），再 `tokenStore.clear()`、`setNurse(null)` → Workbench 從畫面移除、cleanup 才呼叫 commit → `request()` 已經拿不到權杖、送出得到 401 → 被 `.catch(() => undefined)` 吞掉。求助仍是「已接手」、療程仍在進行，畫面沒有任何提示。(2) 8 秒內關掉分頁、重新整理、瀏覽器當掉：沒有 `pagehide`／`beforeunload` 處理，計時器直接消失。(3) 8 秒內連做 4 件延後動作再切到專業版：最舊那一筆已被擠出 `entries`，cleanup 先 `clearTimeout` 全部計時器、只 commit `entriesRef` 裡的 3 筆，第 1 筆永遠不送。(4) 切到專業版時 commit 失敗（例如別人已結案）錯誤也被吞掉。
- 影響：每班交班登出前「順手結案、下機」是常見動作；遺失的結案會讓總覽螢幕繼續響提醒、績效與護理紀錄候選少一筆，遺失的下機讓平板綁定留著。
- 建議修法：auth-context 的 `logout` 改成先發一個「即將登出」事件（或由 UndoProvider 註冊 flush 函式），等待延後動作送完再呼叫 `api.logout()`；cleanup 改成從 `timers` 對應的 entry 全集送出（另存一份 `pendingCommits` Map，不靠被 slice 的 `entries`）；加 `pagehide` 時用 `fetch(..., { keepalive: true })` 送出；cleanup 送出失敗改成留在畫面上的錯誤（或寫進 sessionStorage 下次顯示）。工作量：小～中。風險：keepalive 請求有 64 KB 上限，結案內容很小沒問題；登出等待要設上限（例如 3 秒）免得卡住登出。
- 驗證方式：擴充簡易版驗收腳本（`verify-iteration14*`／`verify-iteration25*` 一類）：結案後 2 秒內登出，再查該求助應為 RESOLVED；連做 4 件延後動作後切專業版，4 件都要送到。

### NCORE-02 護理記錄頁換病人時記到錯的病人

- 類別：BUG
- 嚴重度：高
- 信心：表單沿用已確認；換療程的請求競爭為很可能
- 查證（1201）：部分成立；最常見的觸發是先選錯療程再更正，上一位的血壓殘留在補充說明；建出的是要簽核的草稿，所以沒有升重大
- 位置：`apps/nurse-pwa/src/pages/NursingRecordsPage.tsx:64-98`（兩段載入）、`154-161`（EventRecordForm 沒有 key）、`254-264`（血壓自動帶入）
- 現況：`<EventRecordForm sessionId={session.id} patientId={session.patient.id} …/>` 沒有以療程為 key，`selected`、`supplement`、`occurredAt` 換病人後保留。低血壓範本的 `prefillBloodPressure` 以按下當時的 `patientId` 取院方血壓，回來時 `setSupplement((current) => current || ...)`。`load()` 與取療程清單都沒有取消或比對「回應是不是目前選的那一位」。
- 問題與觸發情境：(1) 護理師替甲床病人勾好「透析中低血壓處置」，補充說明已自動帶入「當下血壓 88/50 mmHg（院方紀錄 10:32）」，臨時改選乙病人 → 表單內容與甲的血壓原樣留著 → 按「建立事件記錄」就成了乙的記錄。(2) 選了低血壓範本後立刻換病人，甲的血壓回應晚到，仍寫進乙的表單。(3) 用鍵盤上下鍵在療程下拉選單移動時，每一下都觸發 `load()`；先發的甲療程回應若晚於乙到達，下方顯示的是甲的記錄卡，下拉選單卻寫乙；記錄卡標題沒有病人姓名，護理師在這張卡上改字、簽核，簽到的是甲的記錄。
- 影響：臨床紀錄寫錯病人；血壓是臨床數值。院內護理師會把簽核內容複製貼進正式紀錄，錯誤會擴散。
- 建議修法：`<EventRecordForm key={session.id} …>`；`prefillBloodPressure` 回來時比對 patientId 仍相同才填；兩個載入 effect 加 `let cancelled` 或 AbortController（PatientDetailPage 已有範本）；記錄卡標題加上病人姓名與病歷號。工作量：小。風險：加 key 後換病人會清掉表單，這正是要的行為，需在提示文字說明。
- 驗證方式：在護理記錄的驗收腳本加：填表 → 換療程 → 表單應清空；模擬延遲回應（攔截 fetch）確認顯示的記錄屬於選中的療程。

### NCORE-03 多個分頁之間的登入狀態同步

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：小～中
- 查證（1201）：成立；要同一個瀏覽器開多個分頁才會發生
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/NCORE.md`「NCORE-03」
- **修正（1204，迭代 44）**：本分頁記下自己的權杖：別的分頁登出就回登入畫面，換人就確認身分後重新載入，換人之後本分頁的動作不送出；即時串流只用本分頁那一張。細節在實作規格書 4.44

### NCORE-04 斷線期間的新求助重連後不跳專業版橫幅

- 類別：BUG
- 嚴重度：高
- 信心：已確認
- 查證（1201）：成立；總覽螢幕、簡易版與導覽列徽章仍會顯示新求助，不算漏接；原報告提的反向代理緩衝情境在 repo 裡沒有對應設定，屬假設
- 位置：`apps/nurse-pwa/src/realtime-context.tsx:157-170`（輪詢）、`193-213`（HELLO／HELP_REQUEST）、`apps/nurse-pwa/src/App.tsx:318-391`
- 現況：`alerts` 只在 `HELP_REQUEST` 事件時加入一筆；HELLO 快照與 15 秒輪詢只做 `pruneAlerts`（刪），不會新增。
- 問題與觸發情境：主機重新啟動或網路中斷 30 秒，期間病人按了「非常緊急」→ 串流重連、HELLO 帶來的快照裡有這一則 → 導覽列數字與總覽表格更新了，但頂端紅色橫幅不出現。護理師正在別的頁面（排班、護理記錄）時只看得到導覽列徽章的數字加一。反向代理把 SSE 緩衝住、串流長期連不上時（只靠輪詢），所有新求助都不會跳橫幅。總覽螢幕用快照差異判斷（WallDisplayPage.tsx:157-171），不受影響。
- 影響：專業版使用者；每次斷線重連都可能發生，正好是最需要示警的時候。
- 建議修法：RealtimeProvider 記一份「已見過的求助 id」；HELLO 與輪詢回來時，把快照裡狀態為 PENDING、且不在已見清單的求助補進 `alerts`（第一次載入那一份只記不補，與總覽螢幕同一個規則）。工作量：小。風險：重連時一次補很多則，橫幅已有「還有 N 則」收合，可以承受。
- 驗證方式：驗收腳本中斷串流（停 API 容器或攔截 /realtime/stream）→ 期間建一則求助 → 恢復後檢查頂端出現該則橫幅。

### NCORE-05 療程跨過午夜後求助不進總覽螢幕與簡易版

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/realtime-context.tsx:61-67`、`apps/nurse-pwa/src/pages/WallDisplayPage.tsx:148-171`、`apps/nurse-pwa/src/simple/model.ts:98-130`；後端 `apps/api/src/modules/realtime/realtime-state.service.ts:102-110、142-145、224-241`
- 現況：快照只含「今天」排班日的療程；前端 `withState` 遇到排班日不是快照日期的狀態直接忽略（「串流只推送當日異動」）。
- 問題與觸發情境：晚班 18:00 開始、因故延後上機或延長，00:00 之後還在床上；午夜後後端重建快取只剩新的一天，前端下一次輪詢換成新日期快照 → 這位病人從總覽螢幕與簡易版平板格消失。他 00:10 按下求助 → HELP_REQUEST 事件的 `state.scheduledDate` 是前一天 → `withState` 不更新快照 → 總覽螢幕沒有卡片、沒有警報音，簡易版平板格沒有紅框；只有專業版橫幅會出現。
- 影響：清冊 Q-34 已答「每一班四小時、不跨午夜」，所以是邊界情況；但一旦發生就是求助漏接。ConsolePage 的提示文字顯示團隊知道「大夜班跨過午夜」的綁定存在。
- 建議修法：後端快照納入「仍有有效綁定或仍在進行中」的前一日療程（以有效綁定為準，不只以排班日篩選，與 3.15 修法 1 的 `/bindings?active=1` 同一個思路）；前端 `withState` 改成「快照裡已有這個療程就更新」，不只比日期。工作量：中。風險：總覽的「當日排班」數字定義要跟著說清楚。
- 驗證方式：驗收腳本把系統時間設在 23:59 建療程與綁定，跨過午夜後送求助，檢查總覽快照與總覽螢幕都看得到。

### NCORE-06 緊急通報清單不隨別人接手更新

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/HelpRequestsPage.tsx:95-101`
- 現況：重新拉清單的觸發條件是待處理數與 `pendingSignature`（id、類別、急迫度、訊息），不含狀態與處理者。
- 問題與觸發情境：甲在緊急通報頁開著；乙在簡易版或另一台電腦按「我接手」→ 待處理數不變（已接手仍算待處理）、簽章不變 → 甲的卡片仍寫「待處理」、仍有「我接手」按鈕。甲按下去才收到「此通報已由 乙 接手」的錯誤；若甲看到「待處理」就直接起身走向床邊，則兩個人同時出動。
- 影響：多台護理站電腦同時開著緊急通報頁時每天都會發生。
- 建議修法：簽章加入 `item.status`（以及 `handlerName`），或直接以快照的 `pendingHelpRequests` 狀態覆蓋卡片上的狀態欄。工作量：小。
- 驗證方式：兩個帳號，一個開緊急通報頁，另一個呼叫 acknowledge，2 秒內前者卡片應變成「已接手」。

### NCORE-07 緊急通報頁「取消」一按即生效

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/HelpRequestsPage.tsx:261-271`
- 現況：「取消」按鈕與「我接手」「結案登記」並排，直接呼叫 `api.cancelHelpRequest`；同檔沒有用 components.tsx 的 `ConfirmButton`。
- 問題與觸發情境：護理師要按「結案登記」或「我接手」時誤觸隔壁的「取消」→ 這則求助從總覽螢幕、簡易版、導覽列數字同時消失，總覽螢幕的定時提醒也停了；沒有復原。
- 影響：《介面設計基準》N-5 規定「會讓東西消失的動作要有阻力」，ConsolePage 的「手動解除」已照做，這裡漏了。
- 建議修法：改用 `ConfirmButton`，consequence 寫「取消後這則求助會從所有畫面消失，總覽螢幕不再提醒」。工作量：小。
- 驗證方式：介面盤點腳本（check:ui 一類）加一條：呼叫 `cancelHelpRequest` 的按鈕必須是 ConfirmButton。
- **修正（1205，迭代 47）**：緊急通報頁「取消」改成要確認：寫明「取消後這則求助會從所有畫面消失，總覽螢幕不再提醒」，按「確定取消」才送、「不取消」收回。驗收：`verify-iteration47-N`。細節在實作規格書 4.47

### NCORE-08 草稿卡連點核准／退回作用到下一則

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/nurse-pwa/src/simple/Trays.tsx:304-312、395-408`、`apps/nurse-pwa/src/simple/actions.tsx:81-89、293-317`
- 現況：草稿卡只顯示一則，處理完「同一個位置就是下一則」；核准、退回按鈕沒有忙碌狀態，`onClick={() => onApprove(draft)}` 用的是當下畫出來的那一則。
- 問題與觸發情境：護理師雙擊「核准」→ 第一下排進佇列、送出、`reload()`；本機 SQLite 下這一輪通常在一兩百毫秒內完成並重繪，第二下就落在換上來的下一則草稿（可能是 AI 寫的「你知道嗎」或病友小撇步）→ 未經閱讀就在全部病人平板上播出。雙擊「退回」則會退掉下一則。
- 影響：病人端跑馬燈出現未審閱內容（FR-N17 要求護理師核准）。
- 建議修法：按下後到 `reload()` 完成前停用兩顆按鈕（在 ContentTray 加 `busy`），或核准時帶上「看到的那一則 id」並在 run 開始時比對它仍是待核准；草稿換上來時短暫（約 500 ms）不接受點選。工作量：小。
- 驗證方式：Playwright 對核准鈕做 `dblclick`，檢查只有一則變成 APPROVED。
- **修正（1205，迭代 47）**：草稿卡核准、退回、不要從送出到重取回來之前停用；新的一則換上來 500 毫秒內不接受點選；動作開始時再用最新資料確認那一則仍待核准（或產生中），不是就不送。驗收：`verify-iteration47-N`。細節在實作規格書 4.47

### NCORE-09 一般護理師申請不了換班

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/ShiftsPage.tsx:69-72、223-239、593-616`；後端 `apps/api/src/modules/nurses/nurses.controller.ts:19-20`
- 現況：護理師清單只在 `manage`（SHIFT_MANAGE）時才取；「申請調班」只給 `!manage` 的帳號；換班（SWAP）要選「接手的人」才送得出。`GET /nurses` 需要 NURSE_APPROVE。
- 問題與觸發情境：一般護理師選「換班」→ 接手的人下拉只有「接手的人」一項 → 「送出」永遠停用。有 SHIFT_MANAGE 的人又看不到這顆按鈕。換班這個類型在介面上永遠用不到。
- 影響：FR-M02／M04 的換班流程；請假、其他類型不受影響。
- 建議修法：後端提供一支只回「可排班護理師的 id 與姓名」的端點（L2 以下、不含權限資訊），ShiftsPage 在 `!manage` 時改用它。工作量：小～中。風險：資料級別要對照《資料庫使用規範》11.1，只給姓名、不給班表。
- 驗證方式：以一般護理師帳號跑一次換班申請，檢查建立出 SWAP 的調班申請。
- **修正（1205，迭代 47）**：新增同事清單端點（不要求排班管理權限；只回啟用中的護理師、組長、護理長的識別碼與姓名，不含自己），一般護理師的「接手的人」改用它；換班申請的接手人照同一條件擋（停用或唯讀角色回 404）。待決定：要不要排除護理長、要不要限同單位或同班別，請護理長決定。驗收：`verify-iteration47-N`。細節在實作規格書 4.47
- **1209 使用者定**：接手人範圍維持迭代 47 的做法（啟用中的護理師、組長、護理長，不含自己），結案；目前院內不開排班功能（病人與護理師都少，原本的交接方式也還不清楚）

### NCORE-10 API 請求沒有逾時，簡易版動作佇列會卡死

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/nurse-pwa/src/api.ts:186-207`、`apps/nurse-pwa/src/simple/actions.tsx:81-89、360-363`、`apps/nurse-pwa/src/pages/HelpRequestsPage.tsx:103-115`
- 現況：`request()` 直接 `fetch`，沒有 signal、沒有逾時（只有 health 探測帶 8 秒逾時）。簡易版所有動作串在同一個 Promise 佇列。
- 問題與觸發情境：主機斷電或網路設備掛掉、TCP 沒有回 RST 時，fetch 會等到作業系統放棄（Windows 連線逾時約 21 秒，已建立的連線重送可達數分鐘）。這段時間簡易版任何一個動作卡住，之後按的「我接手」「配平板」全部排在後面不送，畫面沒有忙碌提示；連線恢復後這些動作才一次送出，接手時間被記成恢復那一刻。專業版緊急通報頁的 `busy` 也會讓所有按鈕停用到請求放棄為止。斷線紅框會出現（串流看門狗 45 秒），但護理師看不出自己的操作還沒送。
- 影響：伺服器或網路故障時。
- 建議修法：`request()` 預設帶 `AbortSignal.timeout(10_000)`（可由呼叫端覆寫，院方同步等長請求另給較長值）；簡易版佇列有待送動作時在復原列顯示「送出中…」。工作量：小。風險：逾時後伺服器可能其實已處理（例如結案），重送前要能處理「已結案」的回應。
- 驗證方式：驗收腳本用一個只接受連線不回應的假伺服器，確認 10 秒內出現錯誤、佇列後面的動作照常執行。
- **修正（1205，迭代 47）**：請求逾時迭代 40 已做（15 秒）；剩下的做完：簡易版佇列改成記住沒送完的件數，重取失敗不再讓下一個動作被跳過，復原列最上面顯示「送出中…（N 件）」，8 秒到期正在送的延後動作也算。驗收（`verify-iteration47-N`）：打只接連線不回應的假伺服器，15.1 秒出錯、後面的動作照送、送出中件數 1→2→1→0。細節在實作規格書 4.47

### NCORE-11 共用電腦的身分切換

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/NCORE.md`「NCORE-11」
- **修正（1204，迭代 44）**：非總覽螢幕的頁面閒置 15 分鐘倒數後登出，後端閒置 30 分鐘作廢；權杖仍存 localStorage，顯示用帳號與「以 ○○ 身分簽核」沒做。細節在實作規格書 4.44
- **修正（1205，迭代 51）**：剩下的做一部分：新角色「總覽螢幕（顯示用）」，只能看總覽螢幕，不能處理求助、排班、錄音同意；常駐的總覽螢幕改用這種帳號開著，不必掛某位護理師的身分（建法在部署手冊換版那一節）。「以 ○○ 身分簽核」這次沒做。待決定：顯示用帳號的登入時效要不要比一般帳號長。驗收：`verify-iteration51-U`（顯示用帳號那一段的後端驗收還沒補齊，見實作規格書 4.51）。細節在實作規格書 4.51

### NCORE-12 沒有取消的請求，舊回應蓋掉新資料

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/nurse-pwa/src/pages/ConsolePage.tsx:58-78`（日期切換）、`apps/nurse-pwa/src/pages/ShiftsPage.tsx:51-67`（區間每打一個字就重查）、`apps/nurse-pwa/src/pages/HelpRequestsPage.tsx:70-101`（串流觸發與動作後各自 load）、`apps/nurse-pwa/src/simple/Workbench.tsx:120-160`（15 秒定時重取、草稿 3 秒重取、動作後重取並行）、`apps/nurse-pwa/src/realtime-context.tsx:157-170`（輪詢回應覆蓋串流已套用的狀態）
- 現況：這些載入函式都直接 `setX(await …)`，沒有 AbortController、沒有序號比對；PatientDetailPage 與 BedsideBrief 已經有 `cancelled／alive` 的寫法，其他頁沒有跟上。
- 問題與觸發情境：(1) 排班主控台快速換日期，先發的日期晚回 → 表頭寫 12/02、表格是 12/01 的排班，「手動解除」「下機結束」按在另一天的療程。(2) 簡易版定時重取剛發出，護理師配好平板、動作後的重取先回來，接著定時那一份（配對之前的資料）晚到 → 平板格倒回空的，15 秒後才又出現；護理師以為沒配上再拖一次，得到錯誤。(3) 15 秒輪詢的回應在伺服器端算好之後、到達前剛好有新求助事件 → 快照被舊的蓋回，總覽螢幕卡片消失再出現，警報音重響一次。
- 影響：每一項單看機率不高，但頁面多、輪詢頻繁。
- 建議修法：抽一個 `useLatest()`／請求序號小工具（每次載入遞增序號，回來時不是最新就丟掉），套到上列位置；即時層的輪詢以 `serverTime` 比對，比最後一則事件舊的快照不覆蓋（只用來修剪與補缺）。工作量：中。
- 驗證方式：Playwright 攔截 `/treatment-sessions` 讓第一次回應延遲 500 ms，連換兩次日期，檢查表格屬於最後選的日期。

### NCORE-13 預填草稿可重複建立

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/NursingRecordsPage.tsx:100-110、173`；後端 `apps/api/src/modules/nursing-records/nursing-records.service.ts:352-377`
- 現況：「以這份自報建立預填草稿」沒有 busy；後端 createPrefill 沒有「這份自報已有草稿」的檢查（求助處置那一支有）。「建立求助處置記錄」同樣沒有 busy，但後端有 409。
- 問題與觸發情境：雙擊或回應慢時再按一次 → 同一份自報兩筆草稿，之後可能兩筆都被簽核、貼進院內紀錄。
- 建議修法：兩顆按鈕加 busy；後端比照 createHelpResponse 擋重複（或回傳既有那一筆）。工作量：小。
- 驗證方式：連送兩次 `/nursing-records/prefills`，第二次應回 409 或同一筆。
- **修正（1205，迭代 47）**：後端同一份病人自報第二次建預填草稿回 409，同時到的在行程內排隊只建一筆；不加唯一索引（既有環境可能已有連點留下的兩筆，遷移會失敗）。前端兩顆建立鈕送出中停用，已建過的自報改寫「已建立預填草稿」。驗收（`verify-iteration47-N`）：三個同時到 201／409／409、每份自報一筆。細節在實作規格書 4.47

### NCORE-14 功能開關讀取失敗一律當全關

- 類別：BUG
- 嚴重度：低
- 信心：已確認（「讀不到時寧可少顯示」是刻意設計，依據實作規格書 3.7）
- 位置：`apps/nurse-pwa/src/feature-flags-context.tsx:22-47`、`apps/nurse-pwa/src/pages/PatientDetailPage.tsx:52-78`
- 現況：每 60 秒與每次視窗取得焦點都重讀；失敗就 `setEnabled(new Set())`。
- 問題與觸發情境：Docker 更新、主機重新啟動的那幾十秒，護理師切回瀏覽器 → 開關全關 → 「我到床邊了」、處理者名單、床邊對話建議等整塊消失，恢復後再出現；病人詳細資訊頁的 effect 相依 `trendsOn／albumOn`，關→開會再調閱一次，多寫兩筆「調閱」稽核。
- 建議修法：失敗時保留上一次成功讀到的值（只有「從來沒讀到過」才當全關）；PatientDetailPage 的調閱只相依 patientId，開關改變只影響顯示。工作量：小。
- 驗證方式：讀開關的端點回 503 一次，確認畫面不變、稽核筆數不增加。
- **修正（1205，迭代 47）**：功能開關從沒讀到過才當全關，讀到過之後讀取失敗沿用上一份、內容沒變沿用同一份，登出歸零；病人詳情頁的病人資料只隨病人重取，趨勢與相簿各自沒取過才取，開關關了再開不重調閱。驗收：`verify-iteration47-N`。細節在實作規格書 4.47

### NCORE-15 總覽螢幕音效狀態不監看

- 類別：BUG
- 嚴重度：低
- 信心：待查證（AudioContext 何時會從 running 變成 suspended／interrupted 依瀏覽器與音訊裝置而定）
- 位置：`apps/nurse-pwa/src/wall-alarm.ts:22-52`、`apps/nurse-pwa/src/pages/WallDisplayPage.tsx:91、95、207-211、318`
- 現況：`audioReady` 只在按「開始」或點畫面解鎖時設定一次；`play()` 在狀態不是 running 時默默不播；沒有 `statechange` 監聽。`useRef(new WallAlarm())` 每次離開頁面都留下一個沒關閉的 AudioContext。
- 問題與觸發情境：螢幕或喇叭接在 HDMI／USB 上，裝置休眠或拔插造成 AudioContext 被暫停（Safari 一定會、Chrome 視裝置而定）→ 頁尾仍寫「音效：開啟」、黃色提示不出現，新求助不響。
- 建議修法：WallAlarm 開放 `onStateChange`，狀態不是 running 就讓 `audioReady` 變 false（顯示既有的「請點一下畫面」提示）；離開頁面時 `context.close()`。工作量：小。
- 驗證方式：開發者工具呼叫 `context.suspend()`，檢查提示出現。
- **修正（1205，迭代 47）**：總覽螢幕監看音效狀態：被瀏覽器暫停時頁尾顯示「待啟用」並出現「請點一下畫面」提示，點了恢復（已關閉的重開）；離開頁面關閉。驗收：`verify-iteration47-N`（假的音效環境暫停、恢復、關閉）。細節在實作規格書 4.47

### NCORE-16 沒有 service worker，停機時重新載入就回不來

- 類別：BUG
- 嚴重度：低
- 信心：很可能
- 位置：`apps/nurse-pwa/index.html`、`apps/nurse-pwa/public/manifest.webmanifest`（`icons: []`，也沒有註冊 service worker）
- 現況：頁面已經開著時，伺服器重新啟動由 auth-context 的 5 秒重試接手；但頁面本身要從伺服器載入。
- 問題與觸發情境：伺服器更新或停機的那幾分鐘，總覽螢幕那台電腦重開機（開機自動開啟瀏覽器）、或有人按了重新整理 → 停在瀏覽器的「無法連上這個網站」→ 伺服器恢復後不會自己重試，總覽螢幕一直黑著，直到有人過去按重新整理。
- 建議修法：加一個只快取殼層（index.html、JS、CSS、字型）的 service worker，離線時顯示既有的「無法連線至伺服器，每 5 秒重試」畫面；或在部署手冊寫明總覽螢幕用帶自動重試的啟動方式。工作量：中。風險：service worker 會讓換版需要處理「舊殼層」，要用 network-first 載 index.html。
- 驗證方式：停掉 API 與前端容器後重新整理，恢復容器後頁面應自己回到總覽螢幕。
- **修正（1205，迭代 46）**：新增護理端 Service Worker（`sw-template.js`，只在正式建置註冊）：頁面殼層網路優先、3 秒逾時或連不上退回快取，帶雜湊的產物預先快取，`/api/` 與跨來源一律不經過。無頭瀏覽器實測 6 項全過，含停掉靜態伺服器後重新整理仍開得出殼層並顯示「無法連線至伺服器」、每 5 秒自動重試。**待決定**：院內護理端走 http，瀏覽器在非安全來源不提供 Service Worker，離線殼層在院內不會生效（localhost 與 HTTPS 下可用）；要生效須改 HTTPS、或總覽螢幕的瀏覽器啟動參數放行該來源、或照稽核原文的替代做法在部署手冊寫自動重試的啟動方式，與稽核第 6 節第 2 題（傳輸加密）同批，理由在實作規格書 4.46。驗收：`verify-iteration46-F`（假的 `self`／`caches`／`fetch` 裡跑 13 項）。細節在實作規格書 4.46
- **修正（1205，迭代 52）**：迭代 46 已加離線殼層，迭代 52 護理端改走 HTTPS 後在院內才生效；同源之後 `/api/` 照樣以路徑排除、不快取病人資料。院內實機確認待換版後做（測試分冊 `bi11`、`bi12`）。細節在實作規格書 4.52

### NCORE-17 護理記錄未簽核的修改離開即丟失

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/NursingRecordsPage.tsx:592-617、767-775`
- 現況：編輯框內容只在元件狀態；換療程、換日期、點導覽列、重新整理、登出都直接丟掉；「回到預填文字」一按就覆蓋已改的字。
- 問題與觸發情境：護理師寫了半段 DART，被叫去處理求助、從導覽列切到緊急通報頁 → 回來時是預填文字。
- 建議修法：草稿內容依記錄 id 暫存在 sessionStorage（簽核成功即清除），或有未存的修改時離開前提示；「回到預填文字」在內容與預填不同時要確認。工作量：小。
- 驗證方式：改字 → 切頁 → 回來，內容仍在。
- **修正（1205，迭代 47）**：未簽核的修改依「護理師＋記錄」暫存在本分頁（12 小時以上不帶回、換人看不到、跟預填一樣就刪），回到頁面時帶回並提示「上次沒簽核的修改已帶回。」；預填變了照原本的規則併進來；簽核成功或別人簽核了就清；「回到預填文字」「以 AI 初稿開始」會蓋掉改過的字時要確認。驗收：`verify-iteration47-N`。細節在實作規格書 4.47

### NCORE-18 登出不清即時層狀態

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/realtime-context.tsx:157-178`
- 現況：`enabled` 變 false 時只清 `snapshot` 與 `connected`；`alerts`、`hospitalSync`、`lastEventAt`、`flowerGiftAt` 留著。`refresh()` 回來時不檢查是否仍 enabled。
- 問題與觸發情境：登出前剛發出的輪詢在登出後回來 → `apply(() => next)` 把整份病人快照（姓名、病歷號、症狀）寫回記憶體，只是登入頁不顯示；下一位登入時舊的橫幅清單沿用。屬資料殘留，目前沒有找到會把它畫出來的路徑。
- 建議修法：`enabled` 為 false 時一併清空所有狀態；`refresh` 用世代序號，effect 結束後回來的回應丟掉。工作量：小。
- 驗證方式：登出後 1 秒檢查 React DevTools 的 RealtimeProvider 狀態為空。
- **修正（1205，迭代 51）**：照建議修法：登出時即時層的橫幅、同步現況、送花時間、錯誤、重連次數、最後訊息時間等全部清空；輪詢與同步現況加世代閘門，登出（或換代）之後才回來的回應丟掉。驗收：`verify-iteration51-U` 步驟 10。細節在實作規格書 4.51

## 最佳化機會

### NCORE-O1 簡易版每 15 秒重取 7 支端點

- 位置：`apps/nurse-pwa/src/simple/Workbench.tsx:120-148`
- 依據：每一台開著簡易版的電腦每 15 秒打 beds、devices、patients（全部病人主檔）、treatment-sessions、help-resolution-options、help-categories、carousel/items，外加即時層的 overview 輪詢；其中選項清單與求助類別幾乎不變，病人主檔接了院方 API 後可能是全院透析病人。另有每次動作後與草稿產生中每 3 秒的重取。
- 做法：選項清單、求助類別、床位改成登入時取一次＋開關或系統管理改動時重取；病人與療程改為串流推送或拉長間隔；動作後只重取受影響的那一支。工作量：中。預期效益：每台電腦的請求數減少一半以上，SQLite 單檔資料庫的讀取壓力下降，也縮小 NCORE-12 的競爭空檔。
- **修正（1205，迭代 46）**：簡易版重取改依資料分級：平板 15 秒（實作規格書 4.8 驗收要求，照舊）、病人／療程／公告 60 秒保底、床位／選項清單／求助類別 5 分鐘保底；即時層帶來的療程指紋變了才重取療程，院方同步成功時間變了才重取病人與療程；動作後只重取受影響的那幾份（配平板、解除、下機只重取療程與平板，求助不重取）；即時總覽只在串流斷線時補拉。每 15 秒 7 支（約 28 次／分）→ 約 7.6 次／分，動作後由 7 支加總覽降到 0～3 支。驗收：`verify-iteration46-R`、`verify-iteration40`（簡易版重取比對）。細節在實作規格書 4.46

### NCORE-O2 路由層級的程式碼分割

- 位置：`apps/nurse-pwa/src/App.tsx:19-41`
- 依據：所有頁面靜態 import，11/25 的建置產物是單一 857 KB（壓縮前）的 JS；總覽螢幕與簡易版也要下載、解析績效儀表板、系統管理（各一千多行）等頁面。`@hd/shared` 的搖樹有效（詞庫等資料沒有進包）。
- 做法：PerformancePage、SystemPage、RewardsPage、ExternalReportsPage、TrendsPage、CarouselPage 等管理頁改 `React.lazy`；WallDisplayPage 與 Workbench 留在主包。工作量：小。預期效益：首屏 JS 減少約一半，總覽螢幕重開機後更快出現。
- **修正（1205，迭代 46）**：護理端 15 頁改 `lazyPage`（稽核、成效基準、公告、臨床數值、新增裝置、衛教、對外報表、帳號審核、病人詳細資訊、成效、獎勵、班表、SOP、系統管理、病人趨勢），主包 875.18 → 549.31 kB（gzip 281.24 → 179.07），另有 17 個分割塊；下載失敗（換版後舊分割檔不在）重新載入一次，仍失敗畫「這一頁還沒載入」並每 5 秒自動重試。驗收：`verify-iteration46-F`（護理端主包 < 650 kB、分割塊存在）。細節在實作規格書 4.46

### NCORE-O3 即時層 context 每則事件都重繪整棵樹

- 位置：`apps/nurse-pwa/src/realtime-context.tsx:194、246-261`
- 依據：每則事件（含每 20 秒的心跳）都 `setLastEventAt(Date.now())`，context value 重建，App、導覽列、橫幅、整個 Workbench（TabletCell 沒有 memo）跟著重繪；用到 `lastEventAt` 的只有總覽螢幕頁尾。
- 做法：`lastEventAt`、`reconnectAttempt` 拆到另一個 context，或心跳不更新 state、改用 ref＋總覽螢幕自己的時鐘讀取；TabletCell 以 `React.memo` 包起來。工作量：小。預期效益：簡易版 40 格平板時每 20 秒少一次整頁重繪。
- **修正（1205，迭代 46）**：即時層的最後事件時間改存 ref、重連次數移到獨立的 context，心跳不再觸發任何狀態更新；工作台平板格包 `React.memo`（自訂比較）、動作處理函式經 ref 取最新、重取回來內容沒變的物件沿用原物件。驗收：`verify-iteration46-R`、`verify-iteration17-2`。細節在實作規格書 4.46

### NCORE-O4 總覽螢幕每秒重繪整頁

- 位置：`apps/nurse-pwa/src/pages/WallDisplayPage.tsx:49-56、90`
- 依據：`useClock()` 在頁面根元件，每秒 `setNow` 讓所有求助卡與療程磚重繪；這台螢幕是 24 小時開著的。
- 做法：時鐘抽成獨立元件；「N 分鐘前」改用每 30 秒更新一次的分鐘級時鐘。工作量：小。預期效益：長時間運作的 CPU 與耗電下降。
- **修正（1205，迭代 46）**：總覽螢幕的時鐘抽成獨立元件每秒更新，頁尾「最後更新」每秒讀 ref，頁面根元件改用 30 秒的分鐘級時鐘（「N 分鐘前」），求助卡與病人格包 memo，整頁不再每秒重繪。驗收：`verify-iteration46-R`。細節在實作規格書 4.46

### NCORE-O5 請求預設逾時與統一 401 處理

- 位置：`apps/nurse-pwa/src/api.ts:186-207`
- 依據：NCORE-10；另外非 JSON 的錯誤回應（反向代理的 502 HTML）會讓 `JSON.parse` 丟出 SyntaxError，畫面顯示「Unexpected token \<」；非看病人的帳號（稽核）權杖過期時各頁只顯示錯誤字串，沒有統一的「重新登入」。
- 做法：`request()` 預設逾時、JSON 解析失敗時轉成 `ApiError(HTTP 狀態)`、401 時通知 auth-context 顯示統一的重新登入橫幅。工作量：小。預期效益：錯誤訊息可讀，所有角色的過期處理一致。
- **修正（1205，迭代 51）**：逾時與非 JSON 回應迭代 40 已做；剩下的統一 401 做完：閒置、登入失效、帳號停用三種 401 都回登入頁並說明原因（「登入已失效…」「此帳號已停用…」），別的分頁跟著回登入；登入與註冊本身的 401 不算；總覽螢幕例外，保留它自己的紅色示警。驗收：`verify-iteration51-U` 步驟 11。細節在實作規格書 4.51

### NCORE-O6 字型檔 1.68 MB

- 位置：`apps/nurse-pwa/src/styles.css:12-17`、`src/assets/fonts/NotoSansTC-subset.woff2`
- 依據：可變字重 100～900 的子集，單檔 1.68 MB，`font-display: swap`；沒有 service worker，瀏覽器快取被清掉後每台電腦重新下載。
- 做法：只留實際用到的字重範圍（例如 400～700），或依 unicode-range 切兩檔（常用字先載）。工作量：小。預期效益：首次載入少 0.5～1 MB，總覽螢幕開機後換字型的閃動縮短。
- **修正（1205，迭代 46）**：依 `unicode-range` 把護理端字型切成介面用的 `NotoSansTC-ui`（608.93 kB，含護理端、共用與後端程式碼裡的字，2,071 字）與其餘字 `NotoSansTC-rest`（1,150.41 kB，出現才下載），首屏字型 1,684.52 → 608.93 kB。裁剪字重軸只省 5%（1,684 → 1,604 kB）且要改內插，不做。代價：兩檔合計 1,759 kB 比原本多 75 kB，病人姓名多半落在其餘字，總覽螢幕通常兩檔都會下載；好處在首屏與字型替換的閃動縮短，加上離線殼層後第二次起都從快取。驗收：`verify-iteration46-F` 字型覆蓋（範圍內 ui 都有、範圍外 rest 都有、合起來等於原檔）。細節在實作規格書 4.46

## 版本歷程

| 定版                                                                                       | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1209                                                                                       | 2026-12-09 | NCORE 各則補上修正紀錄：迭代 44 做完 NCORE-03、11；迭代 46 做完 NCORE-16 與 NCORE-O1～O4、O6（護理端路由分割與字型瘦身等）；迭代 47 做完 NCORE-07～10、13～15、17，含取消求助要確認、換班接手人可選、總覽音效暫停提示、趨勢圖加年份；迭代 51 做完 NCORE-18 登出清空即時層、NCORE-O5 統一 401 回登入、NCORE-11 剩下的總覽螢幕顯示用帳號；迭代 52 改走 HTTPS 後 NCORE-16 離線殼層在院內生效、待換版實機確認；新增「1209 使用者定」：NCORE-09 換班接手人維持現行範圍，結案 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-nurse-core-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之三之一（護理端核心）完整版，共 18 則（高 4）與最佳化 6 則；高是簡易版延後送出的結案與下機會遺失（NCORE-01）、護理紀錄換病人記到錯的病人（NCORE-02）、多分頁登入狀態同步（NCORE-03）、斷線期間的新求助重連後不跳橫幅（NCORE-04）；兩則牽涉安全細節只列主題                                                                                                                                                                                    |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
