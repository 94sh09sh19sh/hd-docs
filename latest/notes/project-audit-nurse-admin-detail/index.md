# 全專案稽核與修正規劃之三之二：護理端管理與報表頁（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之三：護理端](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `NADMIN`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/NADMIN.md`。

______________________________________________________________________

## 摘要

- 共 17 則：重大 1、高 2、中 7、低 7；另有最佳化機會 3 則
- 類別：BUG 15、漏洞 2
- 重大：NADMIN-03 臨床數值草稿列不綁病人，切換後送出寫進另一位病人
- 高：NADMIN-01 求助處理選項停用／啟用一定 400，每次 upsert 都清掉小字
- 高：NADMIN-04 帳號停用與密碼重設流程（與 SEC-03 同一件事）
- 查證：4 則經另一個子代理獨立查證（成立 3、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 2 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過（27 檔）：`apps/nurse-pwa/src/pages/` 的 SystemPage、SystemContentPanel、SystemRulesPanel、SystemNavigationPanel、SystemBedsCard、SystemTabletsCard、SystemHospitalSyncCard、SystemFeedbackFormCard、PerformancePage、TrendsPage、RewardsPage、CarouselPage、ClinicalValuesPage、ExternalReportsPage、EducationPage、AuditPage、BaselinePage、DevicesPage、NursesPage、SopPage、SpeechConsentCard、StaffSpeechConsentCard；`apps/nurse-pwa/src/` 的 trend-chart.tsx、rule-output.tsx、qr-code.tsx、GardenArt.tsx、ai-job.tsx。
- 為確認前端假設讀過的後端與共用碼：`App.tsx`、`components.tsx`（today、formatDateTime）、`common/decorators.ts`、`common/guards/permissions.guard.ts`、`common/permissions.ts`、`app.module.ts`（ValidationPipe 與全域守衛）、`operations.controller.ts`、`operations.dto.ts`、`help-resolution-options.service.ts`、`operational-settings.service.ts`、`content.controller.ts`、`content.dto.ts`、`content.service.ts`（115～279 行）、`devices.controller.ts`、`devices.service.ts`（100～280 行）、`device-auth.guard.ts`、`nurses.controller.ts`、`nurses.service.ts`、`audit.controller.ts`、`performance.controller.ts`（對外報表段）、`carousel.service.ts`（時間窗）、`gamification.service.ts`（回覆來源檢查）、`adequacy.service.ts`（病人比對）、`speech-consents.service.ts`、`packages/shared/src/rules.ts`（驗證函式）、`operations.ts`（網址檢查、定義表）；另用腳本掃過 19 支 controller 每個路由的權限裝飾器。
- 沒讀：`dashboard-charts.tsx`（PerformancePage、ExternalReportsPage 的圖元件，屬 NCORE 範圍）、`handler-picker.tsx`、`api.ts` 只看了用到的幾個函式；所以圖表元件對空資料、極端值的處理只就 `trend-chart.tsx` 下結論，`dashboard-charts.tsx` 的部分沒查證。

## 發現總表

| 編號      | 類別 | 嚴重度 | 信心   | 查證     | 工作量 | 一句話                                                 |
| --------- | ---- | ------ | ------ | -------- | ------ | ------------------------------------------------------ |
| NADMIN-03 | BUG  | 重大   | 已確認 | 成立     | 小     | 臨床數值草稿列不綁病人，切換後送出寫進另一位病人       |
| NADMIN-01 | BUG  | 高     | 已確認 | 成立     | 小     | 求助處理選項停用／啟用一定 400，每次 upsert 都清掉小字 |
| NADMIN-04 | 漏洞 | 高     | 已確認 | 成立     | 中     | 帳號停用與密碼重設流程（與 SEC-03 同一件事）           |
| NADMIN-02 | BUG  | 中     | 已確認 | 部分成立 | 中     | 切換病人時不清舊資料、不擋舊請求                       |
| NADMIN-05 | 漏洞 | 中     | 已確認 | —        | 中     | 平板金鑰的重發與作廢（與 SEC-04 同一件事）             |
| NADMIN-06 | BUG  | 中     | 已確認 | —        | 小     | 規則版本表單沒有 key，換版本時沿用舊版的值             |
| NADMIN-07 | BUG  | 中     | 已確認 | —        | 中     | 內容與選項、營運參數後寫蓋前寫，列狀態只在掛載時初始化 |
| NADMIN-08 | BUG  | 中     | 已確認 | —        | 小     | 求助類別可以改成空白文字                               |
| NADMIN-09 | BUG  | 中     | 已確認 | —        | 小     | 行內表單按下儲存就先關閉並清空，失敗時輸入全丟         |
| NADMIN-10 | BUG  | 中     | 已確認 | —        | 小～中 | 稽核查詢每打一個字就查一次、寫一筆稽核                 |
| NADMIN-11 | BUG  | 低     | 已確認 | —        | 小     | 角色下拉一改就生效、沒有確認                           |
| NADMIN-12 | BUG  | 低     | 已確認 | —        | 小     | 營運參數「需求」欄顯示成「依據」，清空會送 0           |
| NADMIN-13 | BUG  | 低     | 已確認 | —        | 小     | 跑馬燈「修改後核准」清空上下架時間不生效               |
| NADMIN-14 | BUG  | 低     | 已確認 | —        | 小     | 幾個表單沒有送出中鎖定，雙擊重複建立                   |
| NADMIN-15 | BUG  | 低     | 已確認 | —        | 小     | 臨床數值輸入列以索引當 key，移除一列後錯誤標到別列     |
| NADMIN-16 | BUG  | 低     | 已確認 | —        | 小     | 個人層級查詢換了期間仍顯示上一期的表                   |
| NADMIN-17 | BUG  | 低     | 已確認 | —        | 小     | 趨勢圖橫軸只標月日、缺值期間直接連線                   |

## 發現明細

### NADMIN-01 求助處理選項停用／啟用一定 400，每次 upsert 都清掉小字

- 類別：BUG
- 嚴重度：高
- 信心：已確認（讀過完整路徑）
- 查證（1201）：成立；後端驗證看的是鍵不是值，送空值也一樣回 400
- 位置：`apps/nurse-pwa/src/pages/SystemPage.tsx:919-926`、`apps/api/src/modules/operations/dto/operations.dto.ts:52-71`、`apps/api/src/modules/operations/help-resolution-options.service.ts:62-69`、`apps/api/src/app.module.ts:128-131`、`apps/nurse-pwa/src/pages/SystemPage.tsx:1094-1099`
- 現況：停用按鈕送 `{ kind, code, label, hint: option.hint, sortOrder, active }`；`UpsertHelpResolutionOptionDto` 沒有宣告 `hint`；全域 ValidationPipe 是 `whitelist: true, forbidNonWhitelisted: true`。服務寫入時用 `hint: input.hint ?? null`。
- 問題與觸發情境：
- 護理長在「營運參數與選項清單」按任何一列的「停用」或「啟用」→ 請求帶了 `hint` 這個鍵（就算值是 null，class-validator 也是看鍵）→ 400「property hint should not exist」，選項清單停用不了。`verify-iteration5.ts:291-299` 送的 body 沒有 hint，所以驗收腳本測不出來。
- 就算前端拿掉 hint，DTO 沒有這個欄位、服務又寫 `input.hint ?? null`，任何一次 upsert（停用、改字）都會把資料表裡原本的小字（給護理端的提示）清成 null。
- 「新增選項」表單輸入一個已存在的代號 → upsert 直接改掉那一筆的顯示文字、排序，並把它設成啟用、清掉小字，畫面只說「已新增選項」。
- 影響：Q-13 答覆回來時要調整的就是這張清單；現在停用路徑整條不通，改字也會默默丟資料。
- 建議修法：DTO 加 `@IsOptional() @IsString() @MaxLength(80) hint?: string | null`；服務在 `input.hint === undefined` 時沿用 `before?.hint`；新增表單在代號已存在時改成提示「此代號已存在，請用該列的按鈕」，或後端加 `mode: 'create'` 遇重複回 409。工作量：小。風險：DTO 改了之後確認結案畫面讀取的 hint 不受影響。
- 驗證方式：擴充 `verify-iteration5.ts`：用和前端相同的 body（含 `hint: null`）停用一筆、確認 200；對有小字的選項停用後再讀，小字仍在。
- **修正（1204，迭代 43，只修 DTO 部分）**：DTO 補 `hint`（選填、200 字以內），停用／啟用不再 400；「upsert 新增時清掉既有小字、代號重複不提示」的 service 部分還沒修。細節在實作規格書 4.43
- **修正（1205，迭代 47）**：剩下的 service 部分做完：upsert 沒帶小字時沿用原本的（明確送 null 才清）；「新增選項」輸入已存在的代號時按不下去，寫「這個代號已經有了；要改它請用上面那一列的按鈕」。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-02 切換病人時不清舊資料、不擋舊請求

- 類別：BUG
- 嚴重度：中（稽核原定「高」，查證後調整）
- 信心：已確認（失敗後殘留的路徑）／很可能（回應順序顛倒的路徑）
- 查證（1201）：部分成立；會顯示錯病人數值的三張卡都在預設關閉的開關後面；預設看得到的數字只在請求失敗（畫面同時有錯誤橫幅）或回應順序顛倒時會錯；寫入端後端都有比對病人。那些開關開啟後應回到高
- 位置：`apps/nurse-pwa/src/pages/TrendsPage.tsx:128-149`（RulePatientCard：outputs、hemoglobin）、`TrendsPage.tsx:324-338`（AdequacyCard：trend、values）、`TrendsPage.tsx:531-537`（PsychosocialCard：trend）、`TrendsPage.tsx:718-732`（FlowerGiftsCard）、`ClinicalValuesPage.tsx:90-106`（values）、`EducationPage.tsx:91-102`（overview）
- 現況：每張卡都是 `useEffect(() => { void load() }, [load])`，load 依 `patientId` 重建；成功才 `setXxx`，切換時不清空、沒有 AbortController 或請求序號。卡片元件沒有以 patientId 當 key，狀態跨病人保留。卡片標題（「判斷輔助」「透析適足性」「心理社會趨勢」）與 Hb 圖都不顯示病人名字，病人只寫在最上面的下拉選單。
- 問題與觸發情境：
- 失敗殘留：在病人趨勢選 A，再切到 B，B 的請求逾時或 5xx → 畫面上方是 B，底下仍是 A 的血紅素趨勢、Kt/V 趨勢、比對結果，只多一條錯誤橫幅。
- 順序顛倒：用鍵盤上下鍵在下拉選單移動（每移一格就觸發一次 onChange），A→B→C 三組請求同時在跑；B 的回應若比 C 晚到，最後顯示的是 B 的資料、選單寫 C，沒有任何錯誤訊息。
- 載入中：切到 B 到 B 回來之前，畫面是 A 的資料（院內主機加上院方資料量大時可能數秒）。
- 影響：護理師在病人趨勢看 Hb、Kt/V 與判斷輔助、在臨床數值看理想體重與目標脫水量，看到的可能是另一位病人的數字。寫入動作後端都有比對病人（`adequacy.service.ts:57`、`gamification.service.ts:354,360`），所以不會寫錯人，只是看錯人。
- 建議修法：做一個共用的 `usePatientScoped(patientId, fetcher)`：切換時先把資料設成 null 顯示「載入中」，請求帶序號或 AbortController，回來時序號不是最新就丟掉；或者每張卡用 `key={patientId}` 重新掛載再配合丟棄過期回應。卡片標題加病人名字與病歷號。要動 TrendsPage、ClinicalValuesPage、EducationPage（PatientDetailPage 若有同樣寫法也一起，屬 NCORE）。工作量：中。風險：TrendsPage 的 PsychosocialCard 在 patientId 為空字串時也會繪製，要保留那個情況。
- 驗證方式：在瀏覽器開發者工具把網路調成慢速，快速切換三位病人，確認最後顯示的資料與選單一致；讓第二位的請求失敗，確認卡片清空而不是留著上一位的。

### NADMIN-03 臨床數值草稿列不綁病人，切換後送出寫進另一位病人

- 類別：BUG
- 嚴重度：重大（稽核原定「高」，查證後調整）
- 信心：已確認
- 查證（1201）：成立；一般操作就會觸發（打幾列草稿、換病人看舊值、回頭送出整批）；寫入立刻生效、沒有審閱關卡；理想體重會出現在病人端「本次透析」面板、護理師的床邊速覽與規則評估
- 位置：`apps/nurse-pwa/src/pages/ClinicalValuesPage.tsx:69`（rows 狀態）、`:182-189`（送出時取 `patientId`）、`:216`（病人下拉選單）、`:85`（預設選第一位）、`:305-307`（送出鈕）
- 現況：`rows` 與 `patientId` 是兩個獨立狀態；切換病人不清 rows；`submitClinicalEntries` 送出時每一列都填當下的 `patientId`；送出鈕只寫「送出整批」，沒有病人名字也沒有確認。頁面載入時自動選清單第一位。
- 問題與觸發情境：護理長選了病人 A 打了三列（理想體重、目標脫水量、結束體重），想對照 B 的舊值而切到 B，回頭直接按「送出整批」→ 三筆寫進 B。或者一進頁面沒注意預設選的是清單第一位，直接輸入送出。理想體重與目標脫水量會顯示在 B 的平板「本次透析」面板（頁面說明第 226 行）。
- 影響：病人端顯示錯誤的目標脫水量；要等有人發現再用「覆蓋並保留前一版」改正。
- 建議修法：草稿與病人綁在一起（切換病人時若有未送出的列，跳確認「要清掉嗎」）；送出鈕改成「送出 N 筆到 王○○（病歷號）」；預設不選病人，或第一次輸入前要求明確選擇。工作量：小。風險：檔案匯入是一列一位病人，不受影響。
- 驗證方式：手動測：打兩列、切換病人，確認會跳確認或清空；送出鈕顯示目前病人。

### NADMIN-04 帳號停用與密碼重設流程（與 SEC-03 同一件事）

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：中
- 查證（1201）：成立；與 SEC-03 同一件事
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/NADMIN.md`「NADMIN-04」
- **修正（1205，迭代 51）**：與 SEC-03 一起修：帳號審核頁加「停用與密碼」一欄（停用、恢復、重設密碼，都要確認），護理長看得到帳號與權限；臨時密碼只在畫面上顯示一次，收起來或離頁就消失。驗收：`verify-iteration51-U`。細節在實作規格書 4.51
- **修正（1213，迭代 53.1）**：與 SEC-03 一起：重設產生的臨時密碼 7 天內有效，「停用與密碼」欄寫「臨時密碼到期：日期時間」或「臨時密碼已過期，要再重設」，重設成功那一句加「7 天內有效，過期要再重設」。細節在實作規格書 4.53.1

### NADMIN-05 平板金鑰的重發與作廢（與 SEC-04 同一件事）

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/NADMIN.md`「NADMIN-05」
- **修正（1204，迭代 44）**：新增裝置頁每列加「重發金鑰」（要確認），佈建 QR 五分鐘自動隱藏、可手動隱藏、離頁消失，拿掉把金鑰留進瀏覽紀錄的提示。細節在實作規格書 4.44

### NADMIN-06 規則版本表單沒有 key，換版本時沿用舊版的值

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/SystemRulesPanel.tsx:210-220`（`{form && <VersionForm ... />}` 沒有 key）、`:257-260`（兩顆開表單的按鈕）、`:303-317`（所有欄位用 useState 初始值取自 `mode.base`）、`:349-354`（依 `mode.kind` 決定 create 或 update）
- 現況：同一張規則卡片裡，表單元件永遠在同一個位置；按另一版的「以此版為底建立新版本」或「修改這個草稿」只改 `form` 這個 prop，React 沿用原本的元件與狀態。
- 問題與觸發情境：系統管理者在第 3 版按「以此版為底建立新版本」，表單帶出第 3 版的門檻；沒有取消，直接往下捲按第 4 版（草稿）的「修改這個草稿」→ 標題改成「修改第 4 版」，欄位卻還是第 3 版的門檻、範本、出處；按「儲存修改」就 `updateRuleVersion(第4版.id, 第3版的值)`，第 4 版草稿被第 3 版內容覆蓋。後端只檢查值合不合法，不知道使用者以為自己在改哪一版。
- 影響：草稿被默默改回舊門檻；標成生效之後就對真實病人比對（需要書面確認閘門開著）。
- 建議修法：`<VersionForm key={`${form.kind}-${form.base.id}`} ... />`；表單開著時其他版本的這兩顆按鈕停用或先問「放棄目前的修改？」。工作量：小。
- 驗證方式：手動：開第 3 版表單、改一個數字、再按第 4 版的修改，確認欄位換成第 4 版的值。

### NADMIN-07 內容與選項、營運參數後寫蓋前寫，列狀態只在掛載時初始化

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/SystemContentPanel.tsx:169-183`（求助類別以整列快照合併）、`:233-236,287`（HelpCategoryRow 的 label、severity 只初始化一次，取消不重設）、`:440-488,676-718`（問卷、回饋題整題送出）、`:1079-1081`（RelabelButton）、`apps/nurse-pwa/src/pages/SystemPage.tsx:963`（SettingRow 的 value）、`:919-926`（求助處理選項）、`apps/api/src/modules/content/content.service.ts:134-143,202-223`
- 現況：每次修改都把畫面載入時的整列（文字、急迫度、排序、選項、條件追問）送回去，後端直接以輸入覆蓋，沒有 `updatedAt` 或版本號比對。列元件的輸入狀態用 `useState(row.label)` 這類初始值，之後 row 換了也不更新；按「取消」不把輸入改回去。
- 問題與觸發情境：
- 兩位護理長各開一個分頁：甲 9:00 載入；乙 9:05 把「胸悶」的預設急迫度改成緊急；甲 9:10 在同一列按「停用」→ 送出的是 9:00 的 defaultSeverity，乙的修改被改回去，稽核只記「啟用 → 停用」，看不出急迫度也被改了（`content.service.ts:150-153` 的稽核只寫文字與啟用狀態）。
- 問卷：乙改了某題的選項文字並發布新版；甲用舊畫面改同一題的題目文字 → 甲送的 options 是舊的，新版問卷把乙的選項改回去。
- 單人也會發生：在某列按「改文字」打了「X」再按「取消」，之後再按「改文字」只改急迫度就儲存 → 剛剛取消的「X」被一起存進去。
- 影響：病人端看到的求助類別、問卷題目可能被默默改回舊值；急迫度決定求助先跳到誰的畫面上。
- 建議修法：後端 upsert 收 `expectedUpdatedAt`（或版本號），不符回 409「這一列在你開啟之後被改過，請重新整理」；前端只送有改的欄位（PATCH 語意），列元件在開啟編輯時從最新的 row 重設輸入（或 `key={row.code + row.updatedAt}`）。稽核把急迫度、排序也寫進前後對照。工作量：中。
- 驗證方式：驗收腳本：用舊的 `expectedUpdatedAt` 送出要 409；手動：取消後再開，輸入框是目前的值。
- **修正（1205，迭代 47）**：只做前端：送出前重抓最新清單，開啟之後那一列被別人改過就不送、換上目前內容並提示（求助類別、問卷、題庫主題與題目、回饋題、小撇步、圖卡、求助處理選項）；列每次開啟從目前的值開始。剩下：後端版本比對回 409 沒做（前端比對仍有毫秒級空窗）、稽核前後對照加急迫度與排序沒做。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-08 求助類別可以改成空白文字

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/SystemContentPanel.tsx:244,276-280`（只檢查理由長度）、`apps/api/src/modules/content/dto/content.dto.ts:40-42`（`label` 只有 IsString、MaxLength）、`apps/api/src/modules/content/content.service.ts:134-136`
- 現況：「改文字」的輸入框清空或只打空白，儲存鈕照樣可按（條件只有理由 ≥ 2 字）；DTO 沒有 MinLength、服務沒有 trim 檢查；新增表單有擋空白，修改沒有。問卷與回饋題的 RelabelButton 有 `!label.trim()`，求助類別這一列沒有用它。
- 問題與觸發情境：護理長改字時誤刪成空白並填理由儲存 → 病人平板的求助畫面出現一顆沒有字的按鈕；或文字前後多了空白也原樣存。
- 影響：病人按求助時看不懂那一格；護理端求助橫幅的 `categoryLabel` 也是空白。
- 建議修法：前端儲存條件加 `label.trim()`，送出 trim 過的值；DTO 加 `@MinLength(1)` 並在服務 trim 後再檢查一次（題目、主題、回饋題、小撇步的 DTO 一併）。工作量：小。
- 驗證方式：驗收腳本送 `label: ' '` 要 400。
- **修正（1205，迭代 47）**：前端求助類別改字去空白後不能空；後端 DTO 先去空白再要求至少 1 字，套在求助類別、問卷題目與選項、題庫主題、題目與選項、回饋題。剩下：小撇步的 DTO 沒加（前端新增與改字已擋空白）。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-09 行內表單按下儲存就先關閉並清空，失敗時輸入全丟

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/SystemContentPanel.tsx:279-282`（HelpCategoryRow）、`:368-373`（NewCategoryForm）、`:1049-1057`（AlbumEditForm）、`:1102-1106`（RelabelButton）、`:1157-1161`（ToggleButton）；`apps/nurse-pwa/src/pages/SystemPage.tsx:1019-1023`（SettingRow）；`apps/nurse-pwa/src/pages/SystemNavigationPanel.tsx:172-186`（PlacementButton）
- 現況：`onClick={() => { onSave(...); setEditing(false); setReason('') }}`：`onSave` 是 `void run(...)`，不等結果就關閉表單、清空理由與輸入。
- 問題與觸發情境：
- 新增求助類別時代號格式不對（例如含中文或以數字開頭，後端 `assertCodeFormat` 擋）或用了保留代號 → 錯誤橫幅出現，但代號、文字、理由三格都已清空，要重打。
- 記憶相簿圖卡改了名稱、說明、三個選項後，後端以字數或版本衝突擋下 → 整個編輯列已收起，五格內容全丟。
- 營運參數輸入超出範圍的值 → 編輯列收起、理由清空，錯誤訊息說範圍，但要重新按「修改」並重打理由。
- 影響：系統管理頁常見的驗證失敗都會讓使用者重打；最容易被擋的正是新增代號這種一次要填很多格的表單。
- 建議修法：`onSave` 改成回傳 Promise，成功才關閉並清空；失敗時保留輸入並把錯誤顯示在那一列旁邊。工作量：小（7 處同一種改法）。
- 驗證方式：手動：用不合法代號新增，確認輸入還在。
- **修正（1205，迭代 47）**：七處行內表單（求助類別列與新增、圖卡改字、改文字、停用、營運參數列、導覽版位）改成儲存成功才收起清空，失敗時輸入留著。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-10 稽核查詢每打一個字就查一次、寫一筆稽核

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/AuditPage.tsx:42-60`（load 的相依包含 `purposeNote`、`serial`）、`:88-90`、`:105-112`；`apps/api/src/modules/audit/audit.controller.ts:40-49`（每次查詢都寫一筆 AUDIT_LOG_QUERIED）
- 現況：用途選「其他」後，「用途說明」每輸入一個字就重建 load 並查詢；平板序號篩選也一樣。沒有防抖、沒有取消、沒有請求序號。
- 問題與觸發情境：
- 稽核人員在用途說明打「配合衛生局查核」八個字 → 送出 8 次查詢，稽核軌跡多 8 筆「用途：其他（配）」「其他（配合）」……；用途本來是給事後追查誰為什麼看稽核的，被切成碎片。
- 平板序號打「TB-1」再補「2」→「TB-1」的回應若較晚到，畫面顯示的是 TB-1 的結果、篩選框寫 TB-12。
- 每次查詢在最前面新增一筆稽核紀錄，看完第 1 頁再按下一頁時偏移了 1 筆，第 1 頁最後一筆會在第 2 頁最上面再出現一次。
- 後端支援 `from`／`to`／`actorNurseId` 篩選，畫面沒有，查某段時間只能一頁一頁翻。
- 影響：稽核角色每天在用的頁面；稽核軌跡本身被灌水，「誰查過、為什麼查」變難讀。
- 建議修法：用途說明與序號改成按「查詢」才送（表單 submit），或至少防抖 600 ms 並丟棄過期回應；分頁用「查詢當下的最大 occurredAt」當上界（keyset 分頁）避免偏移；補上日期區間與操作者篩選。工作量：小～中。
- 驗證方式：手動打字確認只送一次；驗收腳本查第 1、2 頁確認沒有重複列。
- **修正（1205，迭代 47）**：打字的欄位（用途說明、序號、日期）按「查詢」或 Enter 才送，下拉選了就查；晚到的舊回應丟掉；翻頁以第一頁最新一筆的時間當上界；補日期區間（伺服器時區）。剩下：操作者篩選沒做（稽核角色沒有讀護理師名單的權限，要另開端點）。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-11 角色下拉一改就生效、沒有確認

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/NursesPage.tsx:180-196`、`apps/api/src/modules/nurses/nurses.service.ts:111-117`
- 現況：`<select onChange>` 直接呼叫 `updateNursePermissions`；權限縮減時後端作廢該帳號所有登入階段。
- 問題與觸發情境：最高權限帳號在清單上用滑鼠滾輪捲頁面，游標剛好停在某列的角色選單上，或用鍵盤 Tab 經過時按到方向鍵 → 角色立刻被改（例如護理長變成稽核角色），該帳號在護理站總覽螢幕或平板上的登入當場被踢掉。
- 影響：誤操作會讓某台護理站螢幕掉線（求助橫幅也跟著不見），要等有人發現再改回來。依《介面設計基準》N-5，加上限制的方向要有阻力。
- 建議修法：選單改成「選好再按套用」，降權時用 ConfirmButton 寫出後果（「這個帳號會立刻被登出」）。工作量：小。
- 驗證方式：手動。
- **修正（1205，迭代 47）**：角色下拉選好後按「套用」再確認，確認框寫明「少了任何一項權限時，它所有的登入會立刻被登出」，也可以按「不改了」；前端算不出哪個方向是縮減，所以每次改角色都確認。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-12 營運參數「需求」欄顯示成「依據」，清空會送 0

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/SystemPage.tsx:969`、`:995`、`:1020`
- 現況：表頭是「參數／需求／目前值／依據」，第 969 行與第 995 行都是 `{setting.basis}`；定義表另有 `requirement`（服務稽核用的就是它）。數字欄清空後按儲存，`Number('')` 是 0。
- 問題與觸發情境：每一列的依據印兩次、看不到需求編號。把值刪掉想重打時誤按儲存 → 送出 0；最小值是 0 的參數（夜間時段起點、跑馬燈開頭靜止秒數、床號正規化）會被接受。
- 影響：小；0 值的參數會讓夜間時段或跑馬燈行為改變。
- 建議修法：第 969 行改 `setting.requirement`；儲存條件加 `value.trim() !== '' && Number.isInteger(Number(value))`。工作量：小。
- 驗證方式：手動。
- **修正（1205，迭代 47）**：拿掉「需求」欄（那是需求編號，照介面基準不上畫面，原本印成依據兩次）；清空、非整數、超出上下限時按不下儲存並提示範圍。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-13 跑馬燈「修改後核准」清空上下架時間不生效

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/CarouselPage.tsx:218-219`、`apps/api/src/modules/carousel/carousel.service.ts:239-240`
- 現況：`startsAt: fromLocalInput(draft.startsAt) ?? undefined`；後端 `input.endsAt !== undefined ? parseTime(...) : item.endsAt`。欄位標示「可留白」。
- 問題與觸發情境：護理師寫公告時設了下架時間 12/5，核准的人在「修改後核准」把下架時間清空、想讓它不限期 → 送出 undefined，後端保留 12/5，公告照原時間下架，核准訊息卻沒說。「上下架時間」那個獨立的編輯（第 256 行）送 null，行為正確，兩處不一致。
- 影響：小；公告比預期早下架。
- 建議修法：核准修改時空白送 `null`（與 saveSchedule 相同）。工作量：小。
- 驗證方式：手動或驗收腳本：核准時送 `endsAt: null`，讀回為 null。
- **修正（1205，迭代 47）**：「修改後核准」的上下架時間：沒改不帶、清空送 null、改了送新時間，後端接受 null（清空生效）。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-14 幾個表單沒有送出中鎖定，雙擊重複建立

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/ExternalReportsPage.tsx:84-94,116-121,163-167,243-282`、`apps/nurse-pwa/src/pages/RewardsPage.tsx:141-160,399-407,537-545,649-657`
- 現況：這兩頁的 `run`／`submit` 沒有 busy 狀態，按鈕只依欄位是否填好決定可不可按。
- 問題與觸發情境：在對外報表按兩下「產生」→ 兩份待核准的報表；按兩下「開始」→ 兩個重疊的計分期間（後端有沒有擋重疊待查證）；按兩下「送出更正申請」→ 兩筆申請；按兩下「取出（CSV）」→ 下載兩次、取出次數記兩次。
- 影響：小；多出來的紀錄要人工退回。
- 建議修法：比照其他頁加 `busy` 鎖定按鈕。工作量：小。
- 驗證方式：手動。
- **修正（1205，迭代 47）**：對外報表（產生、核准、退回、取出、可列印版）與獎勵制度（更正申請、規則存草稿／公告／停用、期間開始／結算、更正處理）全部改走共用的送出鎖，送出中按鈕停用，同一輪雙擊也只送一次。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

### NADMIN-15 臨床數值輸入列以索引當 key，移除一列後錯誤標到別列

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/ClinicalValuesPage.tsx:209`（`errorsFor` 用列號對應）、`:250`（`key={index}`）、`:285`（移除不清 rowErrors）
- 現況：送出失敗後 `rowErrors` 依後端回的列號（1 起算）標在對應列；移除某一列時 rowErrors 不重算。
- 問題與觸發情境：三列送出，第 2 列被擋；使用者把第 1 列移除 → 原本第 2 列變成第 1 列，錯誤訊息卻跑到原本第 3 列（現在的第 2 列）旁邊，使用者去改錯的那一列。
- 影響：小；臨床數值輸入時誤導修改位置。
- 建議修法：草稿列給穩定 id 當 key，錯誤以 id 對應；增減列時清掉 rowErrors。工作量：小。
- 驗證方式：手動。

### NADMIN-16 個人層級查詢換了期間仍顯示上一期的表

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/pages/RewardsPage.tsx:686-760`
- 現況：換期間或用途只改選單，`view` 留著；表格上方只寫「依工作 ID 排」，不寫是哪一期。
- 問題與觸發情境：護理長查完十月，把選單換成十一月但還沒按「查看」→ 畫面是十月的表、選單寫十一月；拿去討論就把十月的件數當成十一月。
- 影響：小；L3 個人層級資料被誤讀。
- 建議修法：選單一改就清掉 `view`；表格上方寫 `view.period` 的名稱與起訖。工作量：小。
- 驗證方式：手動。

### NADMIN-17 趨勢圖橫軸只標月日、缺值期間直接連線

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/nurse-pwa/src/trend-chart.tsx:20-21,58-63,68`
- 現況：橫軸只畫最早與最晚兩個日期，格式 `月/日`；每條線用一條 polyline 依時間串起所有點。空資料與單點有處理（空資料顯示 Empty、單點把時間軸前後各撐一天、值相同時用 10% 邊界），不會壞。
- 問題與觸發情境：病人有超過一年的 Hb 紀錄 → 兩端都顯示「01/05」「01/03」，看不出跨了一年；中間停透析三個月沒有資料 → 線從三個月前直接連到現在，看起來像平滑變化。圓點的 key 是 `at + text`，同一時間同值的兩筆（院方重送）會重複 key。
- 影響：小；趨勢判讀誤導，Hb 與 Kt/V 都用這個元件。
- 建議修法：跨年時日期加年份；相鄰兩點相隔超過指定天數時斷線；key 改用資料 id。工作量：小。
- 驗證方式：用合成資料手動看。
- **修正（1205，迭代 47）**：兩端不同年或不是今年時橫軸加年份；相鄰兩點間隔超過該線間隔中位數 3 倍且至少 14 天就斷線；圓點以資料識別碼當 key。斷線門檻是畫面規則，不是臨床門檻。驗收：`verify-iteration47-A`。細節在實作規格書 4.47

## 最佳化機會

### NADMIN-O1 病人趨勢同一位病人的臨床數值抓兩次、全部抓回來只用一種

- 位置：`apps/nurse-pwa/src/pages/TrendsPage.tsx:130-139`（RulePatientCard 只要 HEMOGLOBIN）、`:326`（AdequacyCard 又抓一次全部）；`apps/api/src/modules/clinical-data/clinical-values.controller.ts:90-94`（只能以 patientId 查）
- 依據：劑量調整參考與需要抽血數值的功能都開著時，每次切換病人就送兩次 `GET /clinical-values?patientId=`，回應是這位病人所有種類、所有版本的數值（院方資料同步每次療程都會寫入，一年約 156 次療程 × 數種數值）；ClinicalValuesPage 也是整包不分頁地畫成一張表。
- 做法：後端 DTO 加選填的 `codes` 與 `since`；TrendsPage 用一次請求分給兩張卡，或各自只要需要的種類；ClinicalValuesPage 預設只列最近 90 天並可展開。
- 工作量：小～中。
- 預期效益：病人趨勢切換病人的請求數與回應大小減半以上，也縮短 NADMIN-02 的空窗。
- **修正（1205，迭代 46）**：`GET /clinical-values` 加選填 `codes`（逗號分隔大寫代號）與 `since`（台北日期，當天 00:00 起）；病人趨勢頁判斷輔助只抓血紅素、適足性卡只抓適足性輸入的代號；臨床數值頁預設最近 90 天、「看全部」展開，換病人回到最近 90 天。驗收（`verify-iteration46-G`）：不帶參數的舊呼叫 66 筆照舊；篩出的列與舊呼叫同一列完全相同；小寫代號、錯的日期格式回 400。細節在實作規格書 4.46

### NADMIN-O2 共用「病人範圍的載入」與拆分超過千行的管理頁

- 位置：`SystemPage.tsx`（1054 行，含功能開關、資料庫、取出紀錄、AI、營運參數五個面板）、`SystemContentPanel.tsx`（1105 行，六個區塊各自複製 load／run）、`PerformancePage.tsx`（1090 行）
- 依據：NADMIN-02、09、10 都是同一類非同步寫法在不同檔案裡各寫一次（成功才 set、不取消、先關表單再等結果）；修一處其他處不會跟著修好。
- 做法：抽出 `useLoad(key, fetcher)`（帶序號或 AbortController、切 key 時清空）與 `useFormAction()`（成功才回傳 true）；SystemPage 的五個面板各拆成獨立檔案，與已拆出的 SystemRulesPanel 等一致。
- 工作量：中。
- 預期效益：後續修 BUG 只改一處；新面板不會再複製同樣的問題。
- **修正（1205，迭代 47）**：「病人範圍的載入」迭代 40 已共用，這一半不成立；抽出共用的表單送出 hook；系統管理頁 1054 → 約 180 行、內容管理面板 1168 → 約 105 行、成效頁 1131 → 707 行（各拆成分頁檔，資料取出紀錄留在系統管理頁）。驗收：`verify-iteration47-A` 與既有腳本照搬讀的檔。細節在實作規格書 4.47

### NADMIN-O3 跑馬燈頁產生中每 3 秒重抓三支端點

- 位置：`apps/nurse-pwa/src/pages/CarouselPage.tsx:140-165`
- 依據：只要有一則「你知道嗎」在產生中，就每 3 秒同時呼叫 `listCarouselItems`、`carouselViewStats(7)`（七天的播放統計彙總）、`marqueeDraftTopics`；後兩支在產生期間不會變。AI 佇列排隊時可能持續數分鐘。
- 做法：輪詢時只重抓 items；統計與主題只在掛載與動作完成後抓。
- 工作量：小。
- 預期效益：產生期間的請求數減為三分之一，主要省下統計彙總查詢。
- **修正（1205，迭代 46）**：跑馬燈頁產生中的 3 秒輪詢只抓清單，統計與主題只在掛載與動作完成後才抓。驗收：`verify-iteration46-G` 與 `verify-iteration39` 靜態檢查照過。細節在實作規格書 4.46

## 版本歷程

| 定版                                                                                        | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/notes/project-audit-nurse-admin-detail/) | 2026-12-23 | NADMIN-04 補修正（1213，迭代 53.1）：臨時密碼 7 天與帳號審核頁到期時間                                                                                                                                                                                                                                                                                          |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/project-audit-nurse-admin-detail/) | 2026-12-09 | NADMIN 各則補上修正紀錄：迭代 43 修好 NADMIN-01 的 DTO 部分、迭代 47 補完清掉小字；迭代 44 做完 NADMIN-05；迭代 46 做完 NADMIN-O1、O3；迭代 47 做完 NADMIN-07～14、17 與 NADMIN-O2，含行內表單失敗不清空、送出前對最新那一列、空白文字擋下、三個超過千行的管理頁拆檔，NADMIN-07、08、10 只做一部分；迭代 51 做完 NADMIN-04（同 SEC-03）帳號停用、恢復與重設密碼 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-nurse-admin-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之三之二（護理端管理與報表頁）完整版，共 17 則（重大 1、高 2）與最佳化 3 則；重大是臨床數值草稿列不綁病人、換病人後送出寫進另一位（NADMIN-03），高是求助處理選項停用與啟用一定失敗（NADMIN-01）與帳號停用、密碼重設（NADMIN-04）；兩則牽涉安全細節只列主題                                                                             |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
