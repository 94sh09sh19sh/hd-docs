# 全專案稽核與修正規劃之一之二：病人端平板與外殼（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之一：病人安全（臨床即時流程與病人端）](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `PAT`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/PAT.md`。

______________________________________________________________________

## 摘要

- 共 20 則：重大 0、高 3、中 10、低 7；另有最佳化機會 4 則
- 類別：BUG 14、架構 2、效能 2、漏洞 2
- 高：PAT-01 倒數開關在求助畫面開著時才生效，類別鈕點了沒反應
- 高：PAT-03 問卷遇到 400（題庫改版）或 5xx 被丟掉，畫面卻說「已送出」
- 高：PAT-04 沒有錯誤邊界，一個元件拋例外就整台白畫面、求助區消失
- 查證：4 則經另一個子代理獨立查證（成立 3、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 2 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過：`apps/patient-pwa/src/` 底下全部 `.ts`／`.tsx`（App、device、offline-queue、offline-shell、四支遊戲同步與 mahjong-sync、symptom-sync、voice-capture、bedside-capture、patient-tasks、client-id、clock、Home／Today／Marquee／LineChart／PagedText／PatientShell／ProvisioningScreen／PushToTalk／TaskFrame／GardenArt／GardenBoard／Icon／status-visuals、`tasks/` 15 支），`sw-template.js`、`public/voice-worklet.js`、`vite.config.ts`、`index.html`、`public/manifest.webmanifest`、`package.json`。
- 完整讀過：`packages/shared/src/kiosk-shell.ts`、`packages/shared/src/help-countdown.ts`、`services/shell-builder/` 全部 5 個檔、`docs/reference/kiosk-shell-contract.md`。
- 為了確認前端假設而讀的伺服器端片段：`binding.service.ts`（綁定、Session Token 簽發與驗證）、`device-auth.guard.ts`、`help-requests.service.ts` 的 raise 與 resolveRaisedAt、`symptoms.service.ts` 的版本檢查、`static-server.ts` 的轉送與單頁應用退回、`docker-compose.yml` 的 patient-web。
- 只略讀：`icon-data.ts`（產生的圖示資料，只看結構）、`styles.css`（只搜動畫、濾鏡、字型相關的規則）、`design-tokens.css`（沒有重的規則，沒逐行讀）。
- 沒讀：`src/assets/` 底下的 SVG 與字型檔（只量體積）、`tsconfig.json`。
- 體積數字取自 repo 裡現有的 `apps/patient-pwa/dist`（11/24 的建置，可能不是最新）。

## 發現總表

| 編號   | 類別 | 嚴重度 | 信心   | 查證     | 工作量 | 一句話                                                                        |
| ------ | ---- | ------ | ------ | -------- | ------ | ----------------------------------------------------------------------------- |
| PAT-01 | BUG  | 高     | 已確認 | 成立     | 小     | 倒數開關在求助畫面開著時才生效，類別鈕點了沒反應                              |
| PAT-03 | BUG  | 高     | 已確認 | 成立     | 中     | 問卷遇到 400（題庫改版）或 5xx 被丟掉，畫面卻說「已送出」                     |
| PAT-04 | 架構 | 高     | 已確認 | 成立     | 小～中 | 沒有錯誤邊界，一個元件拋例外就整台白畫面、求助區消失                          |
| PAT-02 | BUG  | 中     | 已確認 | 部分成立 | 小     | 求助遇到 HTTP 錯誤只顯示後端原文，不提呼叫鈴                                  |
| PAT-05 | BUG  | 中     | 已確認 | —        | 小     | 求助類別與問卷只在綁定成立時取一次，失敗就整個療程不能用                      |
| PAT-06 | BUG  | 中     | 已確認 | —        | 小～中 | 換病人沒經過「等待配對」時，上一位的記憶體狀態與本機佇列都留著                |
| PAT-07 | 效能 | 中     | 很可能 | —        | 小     | 床邊錄音重送沒有上限，塞滿同源 6 條連線，擠掉求助請求                         |
| PAT-08 | BUG  | 中     | 很可能 | —        | 小     | 輪詢等在遊戲補送鏈後面，伺服器斷線時「在線」狀態可維持數分鐘                  |
| PAT-09 | BUG  | 中     | 很可能 | —        | 小     | 本機資料庫開不起來一次就永久標成離線，非倒數模式的求助鈕全停                  |
| PAT-10 | BUG  | 中     | 已確認 | —        | 小     | 裝置驗證 401 就跳佈建畫面：病人面前出現輸入框、沒有呼叫鈴提示、上一位資料沒清 |
| PAT-11 | 架構 | 中     | 已確認 | —        | 中     | 平板不重新載入就一直跑舊版程式，沒有版本檢查與重新載入機制                    |
| PAT-12 | BUG  | 中     | 很可能 | —        | 小     | 求助時間、療程經過時間都用平板時鐘，伺服器只擋未來                            |
| PAT-13 | 漏洞 | 中     | 已確認 | —        | 小     | 外殼建置來源的釘選與完整性                                                    |
| PAT-14 | BUG  | 低     | 很可能 | —        | 小     | 花園與麻將快速連點時兩步拿到同一個序號                                        |
| PAT-15 | 效能 | 低     | 已確認 | —        | 小     | 小本子與病友小撇步開著時每 3 秒重取一次                                       |
| PAT-16 | BUG  | 低     | 已確認 | —        | 小     | Service Worker 版本號只看檔名，public/ 檔案單獨改了不會更新                   |
| PAT-17 | BUG  | 低     | 已確認 | —        | 小     | 推送串流沒有心跳逾時，靜默斷線後不會重連                                      |
| PAT-18 | BUG  | 低     | 已確認 | —        | 中     | 開機時斷網進不了療程畫面，與註解說的「開機就斷網也開得出問卷」不符            |
| PAT-19 | BUG  | 低     | 很可能 | —        | 小     | 推送觸發的輪詢與輪詢迴圈同時跑，換人瞬間求助按了無聲無效                      |
| PAT-20 | 漏洞 | 低     | 已確認 | —        | 小     | 外殼安裝檔首次下載的傳輸保護                                                  |

## 發現明細

### PAT-01 倒數開關在求助畫面開著時才生效，類別鈕點了沒反應

- 類別：BUG
- 嚴重度：高
- 信心：已確認（讀過完整路徑）
- 查證（1201）：成立；修法不建議用 key 重掛（會清掉已送出的狀態），改看狀態機自己的秒數，或在開啟求助畫面時凍結秒數
- 位置：`apps/patient-pwa/src/tasks/HelpTask.tsx:155-156`、`:186-197`；`packages/shared/src/help-countdown.ts:108-117`；`apps/patient-pwa/src/App.tsx:856`
- 現況：`countdownMode` 每次繪製都依 `countdownSeconds` 重算，但狀態機 `flow` 只在掛上時以 `useState` 初始化一次：`startHelpFlow(Date.now(), countdownMode ? countdownSeconds : null)`。`pick()` 在 `countdownMode` 為真時一律走 `helpFlowOnPick(flow, …)`，而它在 `flow.seconds === null` 時回 `NONE`，接著 `flow.sent?.category === entry.code` 也不成立，什麼都不做。
- 問題與觸發情境：病人開啟求助畫面時 `home` 還是 null（剛配對、首頁資料還沒回來或第一次取失敗，下一次要等 60 秒）或倒數開關還關著；畫面開著的時候首頁資料到了、`helpCountdownSeconds` 從 null 變成數字 → `countdownMode` 變真、`flow.seconds` 仍是 null → 每一顆類別鈕點了都沒反應，沒有倒數圈、沒有錯誤訊息，求助區顯示「正在填寫求助」。護理長在護理端開啟「求助倒數自動送出」後的那一分鐘內，正在求助畫面上的平板都會中。
- 影響：病人以為按了，其實什麼都沒送。要按回首頁再進來才恢復，年長病人多半想不到。
- 建議修法：`HelpTask` 以倒數秒數當 key 重新掛上（`App.tsx:851` 加 `key={String(home?.behaviour.helpCountdownSeconds ?? 'off')}`），或在 `countdownMode` 與 `flow.seconds` 不一致時用 effect 重設 `flow`。更穩的做法是開啟求助畫面當下就把模式凍結在 App（存進 ref），畫面存在期間不換。工作量：小。風險：重新掛上會清掉已選的類別，只能在 `flow.sent === null` 時重設。
- 驗證方式：擴充迭代 33 的驗收腳本加一條「seconds 由 null 變數字」的元件層情境；手動：先開求助畫面、再在護理端開啟開關，60 秒內點類別要能送出。

### PAT-02 求助遇到 HTTP 錯誤只顯示後端原文，不提呼叫鈴

- 類別：BUG
- 嚴重度：中（稽核原定「高」，查證後調整）
- 信心：已確認
- 查證（1201）：部分成立；畫面看得到求助失敗，少的是「請按床邊呼叫鈴」那一句；三種觸發條件都不常見；SRS 4.4 只規定離線時要提示。與 PAT-03 的 5xx 是同一個根因（把 5xx 也當成後端拒收），兩則要一起修
- 位置：`apps/patient-pwa/src/App.tsx:688-695`、`:780-786`；`apps/patient-pwa/src/device.ts:222-250`；`apps/api/src/modules/help-requests/help-requests.service.ts:98-101`
- 現況：`parse()` 對所有非 2xx（包括 5xx）都丟 `DeviceRequestError`；求助的 catch 對 `DeviceRequestError` 直接顯示 `caught.message`，只有網路層錯誤才顯示「沒辦法通知護理站，請按床邊呼叫鈴或出聲叫護理人員」。
- 問題與觸發情境：
- 後端拋未處理例外 → NestJS 回 `{"statusCode":500,"message":"Internal server error"}` → 病人看到英文「Internal server error」。
- 求助類別在療程中被護理長停用 → 平板仍顯示綁定時取到（或更早快取）的類別 → 點了得到 400「這個求助類別目前沒有提供」。
- 綁定剛到期、Session Token 失效 → 401「綁定已失效，請洽護理人員重新指派」或「Session Token 無效或已過期」。
- 以上三種都沒有「請按床邊呼叫鈴」，畫面上方的離線提示也不會出現（`online` 仍為真）。
- 影響：病人知道沒送到，但不知道要改按呼叫鈴；這正是 SRS 4.4 要求的那一句。另外非倒數模式每按一次就用新的 `clientRequestId`（`App.tsx:771`），逾時但其實已送到的那一則再按一次會變兩則（方向是安全的，只是護理站多一筆）。
- 建議修法：求助的兩支 catch 一律顯示固定的呼叫鈴句，後端原文只當附加說明（或只記 console）；`parse()` 把 5xx 改丟一般錯誤，讓呼叫端把它當成網路問題。類別 400 時順便重取一次求助類別。非倒數模式同一次開啟畫面也改用 `helpClientId.current`。工作量：小。風險：FeedbackTask 也靠 `DeviceRequestError.message` 顯示版本不符，改 `parse()` 時要一起看。
- 驗證方式：在迭代 14.3 的離線求助驗收腳本加三條：後端回 500、類別 400、Token 401，都要看到呼叫鈴那一句。

### PAT-03 問卷遇到 400（題庫改版）或 5xx 被丟掉，畫面卻說「已送出」

- 類別：BUG
- 嚴重度：高
- 信心：已確認
- 查證（1201）：成立；5xx 的部分與 PAT-02 是同一個根因
- 位置：`apps/patient-pwa/src/symptom-sync.ts:63-69`、`:100-116`；`apps/patient-pwa/src/App.tsx:228-230`、`:618-640`；`apps/patient-pwa/src/device.ts:240-250`、`:739-749`；`apps/api/src/modules/symptoms/symptoms.service.ts:189-196`
- 現況：`flushPendingSymptomReports` 對 `DeviceRequestError` 中 401／403 以外的一律「自佇列移除、rejected += 1」，只 `console.warn`。`parse()` 對 5xx 也丟 `DeviceRequestError`，所以 500、502（JSON 格式時）、503 都走這條。`FlushResult.rejected` 的註解寫「需在介面上讓病人知道」，但 `submitOrQueue` 不回傳它、App 的輪詢也不看它。`submitOrQueue` 只用「還在不在佇列」判斷 `queuedOffline`，被丟掉的那一份算成「已送出」。四款遊戲的補送都有把 5xx 當成「留著再送」，只有症狀回報沒有。
- 問題與觸發情境：
- 平板的題目只在綁定成立時取一次（`App.tsx:404-418`），開機斷網時用 localStorage 裡可能是幾週前的那一份。護理長在療程中改了題目 → 病人填完按送出 → 後端題庫版本不符回 400 → 平板顯示「已送出」或遊戲化的完成畫面。
- 後端暫時出錯（例如 SQLite 被鎖住、程式例外）回 500 → 同樣被丟掉。
- 離線時填的（畫面說「會自動送出」）連上線後遇到上面兩種情況也一樣被丟掉。
- 之後首頁資料重取，`questionnaireDue` 又是真，問卷可能再自動跳一次，病人會困惑「剛剛不是填了」。
- 影響：透析前症狀這筆臨床資料遺失，病人與護理師都以為有送到。
- 建議修法：(1) 5xx 改成留在佇列再送（與遊戲補送一致）；(2) 版本不符時先重取題目、把這一筆標成「需要重填」並告訴病人「題目改過了，請再填一次」；(3) `submitOrQueue` 回傳 `rejected`，畫面依此顯示；(4) 長期可讓後端接受最近一版的答案（交接給後端）。工作量：中。風險：重新出題要避免病人在同一次到期被問兩次以上（autoOpenKey 已以回報筆數區分）。
- 驗證方式：擴充迭代 9 的驗收腳本：送一份舊版本的回報、讓後端回一次 500，確認平板端分別看到「需要重填」與「會自動送出」，而不是「已送出」。

### PAT-04 沒有錯誤邊界，一個元件拋例外就整台白畫面、求助區消失

- 類別：架構
- 嚴重度：高
- 信心：已確認（沒有任何 ErrorBoundary、`window.onerror`、自動重新載入）
- 查證（1201）：成立；白畫面後護理端約 90 秒會看到平板離線，床邊另有呼叫鈴，所以沒有升重大
- 位置：`apps/patient-pwa/src/main.tsx:10-14`；可能的觸發點 `apps/patient-pwa/src/tasks/GardenGame.tsx:227`、`:318`、`:362`、`:409`（`FLOWER_BY_CODE[...]`、`VISITOR_BY_CODE[...]` 直接取 `.name`）、`mahjong-sync.ts:37-43`、`album-sync.ts:42-48`、`connect-dots-sync.ts:47-53`（本機快照不檢查格式版本，只有花園檢查）
- 現況：`createRoot(...).render(<StrictMode><App /></StrictMode>)`，整棵樹沒有錯誤邊界。React 19 在繪製例外時會卸下整棵樹。求助區（`PatientShell`）也在同一棵樹裡。
- 問題與觸發情境：平板連續好幾天不重新載入（見 PAT-11），伺服器換版加了一種新的花或訪客 → 舊版程式收到不認得的代號 → `FLOWER_BY_CODE[code]` 是 undefined → `.name` 丟 TypeError → 整台白畫面。另一種：遊戲快照的格式改版後，localStorage 裡的舊快照（麻將、相簿、連點成畫沒有版本檢查）被拿來畫。
- 影響：白畫面上沒有求助區、沒有「請按床邊呼叫鈴」，要有人去重開 App 才恢復；外殼契約裡沒有任何看門狗。
- 建議修法：在 `App` 外層與每個任務／遊戲畫面外層各包一層錯誤邊界：任務層出錯回首頁並記錄，最外層出錯顯示只有「請按床邊呼叫鈴」的靜態畫面並在 10～30 秒後 `location.reload()`。另把 `PatientShell` 的求助區移到內容的錯誤邊界外面。遊戲快照讀取時一律檢查版本。工作量：小～中。風險：自動重新載入要防無限迴圈（記次數，連續失敗就停在靜態畫面）。
- 驗證方式：在開發版用測試開關讓某個遊戲元件故意丟例外，確認求助區仍在、任務層回首頁、最外層會自動重新載入。

### PAT-05 求助類別與問卷只在綁定成立時取一次，失敗就整個療程不能用

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/patient-pwa/src/App.tsx:173-178`、`:404-418`、`:822-832`；`apps/patient-pwa/src/PatientShell.tsx:55-67`
- 現況：兩份內容以 `[credentials, bindingId]` 為相依只取一次，失敗就沿用 localStorage 的快取；沒有快取時 `helpCategories` 一直是 null，求助區一直是「正在準備」；`questionnaire` 是 null 時透析前問卷不會到期（`questionnaireReady` 為假）。
- 問題與觸發情境：外殼重裝 APK（開發版與院內版簽章不同必須先解除安裝，WebView 儲存一起被清）或清過 App 資料之後的第一次配對，剛好那一刻 `/device/content/help-categories` 逾時或回 5xx → 這次 4 小時療程平板都不能求助，也不會出現透析前問卷。
- 影響：畫面有誠實說「請先按床邊呼叫鈴」，但整個療程失去平板求助與問卷。
- 建議修法：兩份內容是 null 時在輪詢裡重試（例如每次 BOUND 輪詢檢查一次），取到就停。工作量：小。
- 驗證方式：清空 localStorage 後，讓第一次 `help-categories` 回 500、第二次正常，確認 3 秒內求助區變成可按。

### PAT-06 換病人沒經過「等待配對」時，上一位的記憶體狀態與本機佇列都留著

- 類別：BUG
- 嚴重度：中
- 信心：已確認（前端路徑）；觸發頻率待查證
- 位置：`apps/patient-pwa/src/App.tsx:217-240`、`:475-480`；`apps/patient-pwa/src/symptom-sync.ts:86-111`；`apps/patient-pwa/src/offline-queue.ts:116-119`
- 現況：清除流程只在「伺服器回的不是 BOUND」時跑。輪詢直接從 BOUND（病人甲）看到 BOUND（病人乙）時，只把 `previousBindingId`、`activeSession` 換掉，不清 `feedback`、`education`、`resumeGame`、`view`、`bedsideRef`，也不清 IndexedDB 與 `hd.session.*`。
- 問題與觸發情境：甲下機、乙配上這台平板的那段時間，平板剛好斷網或關機（院內 Wi-Fi 會斷；後端不准同一台平板同時兩筆綁定，所以只有平板沒看到中間那一段時才會發生）。連線回來：
- `feedback` 還是甲的（已送出）→ 乙這次療程心情問卷永遠不會出現；`education` 還是甲的那份 → 乙看到的是甲剩下沒看的衛教。
- 甲離線填的問卷留在 IndexedDB，每 3 秒用甲已失效的 Token 重送一次（401 留在佇列），整個乙的療程甲的作答都留在平板上，直到乙下機才清。
- 甲的床邊錄音若還在錄（求助後 10 分鐘內），麥克風繼續開著、錄到乙床邊的聲音，畫面上「正在記錄對話」那一條也還在（每段都 401，最長 10 分鐘才停）。
- 若是頁面重新載入後直接看到乙，記憶體狀態是新的，但甲的本機佇列與快取仍留著。
- 影響：違反 SRS 4.3 步驟 8（上一位病人的資料不得留給下一位）；乙少一次心情問卷。
- 建議修法：輪詢時比對 `next.binding.id` 與上一次的綁定 id（記憶體或 localStorage 的 `hd.session.bindingId`），不同就先跑一次跟 WAITING 一樣的清除流程（補送、清佇列、清狀態、`bedsideRef.abort()`、`reportCleared`）再套用新綁定。把清除流程抽成一支函式兩處共用。工作量：小～中。風險：清除流程有 await，期間要擋住新綁定的寫入（見 PAT-19）。
- 驗證方式：驗收腳本模擬「甲綁定 → 平板斷線 → 甲解除、乙綁定 → 平板恢復」，確認 IndexedDB 清空、`/device/session/cleared` 收到甲的 bindingId、乙的心情問卷會出現。
- **修正（1205，迭代 47）**：輪詢看到綁定從甲直接換成乙時，先跑與「等待配對」相同的清除（補送問卷與四款遊戲、清佇列與本機狀態、回報已清除）再套用乙，清除期間畫等待畫面；清本機另清完成畫面、護理師回覆與求助識別碼，回報清除送不出去不當斷線。驗收：`verify-iteration47-P`（換人步驟）。細節在實作規格書 4.47

### PAT-07 床邊錄音重送沒有上限，塞滿同源 6 條連線，擠掉求助請求

- 類別：效能
- 嚴重度：中
- 信心：很可能（Chrome 對 HTTP/1.1 同一主機最多 6 條連線；`static-server.ts:27-28` 用 `node:http`／`node:https`，沒有 HTTP/2）
- 位置：`apps/patient-pwa/src/bedside-capture.ts:104-130`
- 現況：送失敗的段落留在 `pending`，只有成功才刪；每收到新的一段（每秒一次）就把 `pending` 裡全部再送一次，**包括還在路上的那幾段**。每個請求最長等 8 秒。
- 問題與觸發情境：求助送出後開始錄床邊對話；這時 Wi-Fi 變差或伺服器變慢（請求不是馬上失敗而是等到逾時）→ 第 1 秒送 1 段、第 2 秒送 2 段、……`pending` 最多 120 段，每秒都把全部再排一次 → 瀏覽器的連線佇列裡堆上百個約 43 KB 的請求。推送串流已占一條，剩下 5 條全被錄音占住 → 綁定輪詢、求助的改急迫度（倒數模式送出後還能改）、新的求助都排在後面直到逾時 → 平板顯示離線、求助顯示「沒辦法通知護理站」。
- 影響：床邊錄音正好發生在剛求助完、病人最可能再按一次的時候；網路一不穩，平板求助就被自己的錄音擠掉。
- 建議修法：同一時間最多 1～2 個錄音請求在路上；在路上的段落不重送（另用 `sending` 集合）；連續失敗時退避，並在求助請求進行中暫停錄音上傳。工作量：小。
- 驗證方式：開發機用瀏覽器節流（高延遲＋掉封包）錄床邊對話 2 分鐘，同時按求助，確認求助請求在 8 秒內送出。
- **修正（1205，迭代 47）**：床邊錄音上傳改成排程：同時只 1 段在路上、在路上的不重送、失敗退避 1～15 秒、求助請求進行中不開始新的、還沒送到的最多 120 段（丟最舊的）；結束記錄時照序號補送，送不出就停。模擬慢且一直失敗、30 段錄音：請求 465 個 → 5 個，同時最多 1 個。驗收：`verify-iteration47-P`（床邊上傳排程模擬）。細節在實作規格書 4.47

### PAT-08 輪詢等在遊戲補送鏈後面，伺服器斷線時「在線」狀態可維持數分鐘

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`apps/patient-pwa/src/App.tsx:228-239`；`apps/patient-pwa/src/garden-sync.ts:85-92`；`mahjong-sync.ts:66-70`；`album-sync.ts:74-78`；`connect-dots-sync.ts:77-81`、`:150-153`
- 現況：每一步遊戲都 `void flush…()`，各款以 `inFlight.then(...)` 串成一條鏈；輪詢在 `fetchSession` 成功、`setError(null)` 之後依序 `await` 四款的補送，會等到整條鏈跑完才排下一次輪詢。
- 問題與觸發情境：主機斷電或 api 容器重新啟動中（請求不會馬上失敗，要等 8 秒逾時，正是 `device.ts:76-85` 註解描述的情況），病人正在玩連點成畫，一分鐘點了 25 下 → 鏈上有 25 個補送、每個 8 秒 → 輪詢卡住約 200 秒。這段時間 `error` 一直是 null：求助區顯示「我需要協助」、沒有離線提示；解除配對也要等輪詢恢復才看得到。
- 影響：病人按求助要等 8 秒才知道送不出去；平板對網路狀態說謊數分鐘。
- 建議修法：輪詢不要 `await` 遊戲補送（改成 `void`，或加總時限）；補送鏈遇到網路錯誤就讓後面排著的補送直接放棄（同一款只保留一個待跑的補送）。工作量：小。
- 驗證方式：開發機玩連點成畫時停掉 api 容器，確認 11 秒內出現離線提示。
- **修正（1205，迭代 46）**：前半（輪詢等在遊戲補送後面）：輪詢裡四款遊戲補送改背景跑（同時只一輪，問卷補送仍先等），輪詢不再被它拖住。後半（網路錯誤時後面排著的補送直接放棄）：`game-sync.ts` 補送改「同一時間一批、後面最多排一個」，送出途中再呼叫併進同一個待跑的補送，該批回離線則排著的那次直接回離線不跑。驗收：`verify-iteration46-F` 步驟 3，25 次補送只送 1 批、61 毫秒內結束（以前約 1,500 毫秒）；伺服器正常時第一批之後只再送一批。細節在實作規格書 4.46

### PAT-09 本機資料庫開不起來一次就永久標成離線，非倒數模式的求助鈕全停

- 類別：BUG
- 嚴重度：中
- 信心：很可能（IndexedDB 失敗本身需要特定條件）
- 位置：`apps/patient-pwa/src/offline-queue.ts:36-55`；`apps/patient-pwa/src/App.tsx:228`、`:274-283`、`:610-641`；`apps/patient-pwa/src/tasks/HelpTask.tsx:344`
- 現況：`openDb()` 把 Promise 存進 `dbPromise`，失敗的那一個也存著，之後每一次操作都拿到同一個失敗；輪詢裡 `flushPendingSymptomReports` 一丟例外，整個 catch 就 `setError(...)`，把平板當成離線。非倒數模式的急迫度按鈕（真正送出的那一顆）在 `!online` 時是 disabled。
- 問題與觸發情境：WebView 儲存空間不足、資料庫損毀或升級被擋（沒有處理 `onblocked`）→ 開啟失敗一次 → 每次輪詢都在補送那一步丟例外 → 平板永遠顯示「沒有網路」「請按床邊呼叫鈴」，非倒數模式下求助按不出去；直到重新載入。症狀問卷送出也會丟出未處理的例外，畫面沒有任何訊息。
- 影響：網路明明正常，平板求助整個停掉（畫面有叫病人按呼叫鈴，方向安全，但功能全失）。
- 建議修法：`openDb()` 失敗時清掉 `dbPromise` 讓下次重試；輪詢把「本機暫存失敗」與「連不上伺服器」分開，前者不改 `error`、只記錄；`submitSymptoms` 加 catch 告訴病人。工作量：小。
- 驗證方式：開發機手動讓 `indexedDB.open` 失敗，確認求助仍可送出、狀態不顯示離線。

### PAT-10 裝置驗證 401 就跳佈建畫面：病人面前出現輸入框、沒有呼叫鈴提示、上一位資料沒清

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/patient-pwa/src/App.tsx:275-279`、`:792-803`；`apps/patient-pwa/src/ProvisioningScreen.tsx:11-53`；`apps/api/src/modules/binding/device-auth.guard.ts:30-33`
- 現況：`fetchSession` 回 401 → `clearCredentials()`、`setCredentials(null)`、輪詢停掉 → 畫面換成「裝置尚未佈建」與序號、金鑰兩個輸入框。`clearSessionData()` 與 IndexedDB 清除都沒有做。
- 問題與觸發情境：資料庫從備份還原（DEP-35）後缺了最近註冊的平板、或護理端誤刪重建該平板 → 所有受影響平板在療程中一律跳到佈建畫面。病人面前出現兩個輸入框，畫面上沒有「請按床邊呼叫鈴」，求助區沒了。上一位病人的首頁快取（血壓、體重）、遊戲快照、離線佇列都留在平板上；平板若就此停用，資料一直留著。外殼下次啟動會重新帶入網址上的金鑰，但頁面自己不會重新載入。
- 影響：病人求助管道消失且沒有替代說明；違反 SRS 4.3 步驟 8。
- 建議修法：401 時先跑清除流程（`clearSessionData`＋清 IndexedDB），佈建畫面加上「需要護理人員時，請按床邊呼叫鈴」並放在最上面；在外殼裡（有 `HdKioskShell`）不要清掉金鑰，改成定時重試（外殼本來就會在下次啟動時帶入）。工作量：小。
- 驗證方式：開發機把該平板的金鑰改掉，確認畫面先顯示呼叫鈴提示、localStorage 的 `hd.session.*` 與 IndexedDB 都被清。

### PAT-11 平板不重新載入就一直跑舊版程式，沒有版本檢查與重新載入機制

- 類別：架構
- 嚴重度：中
- 信心：已確認（刻意設計，依據 DEP-20「下次開啟就是新版」；但風險仍在）
- 位置：`apps/patient-pwa/sw-template.js:17-18`、`:27-46`；`apps/patient-pwa/src/offline-shell.ts:54-62`
- 現況：Service Worker 只在導覽時檢查更新；新版裝好會 `skipWaiting`＋`clients.claim`，但頁面不監聽 `controllerchange`、不重新載入；後端也沒有提供前端版本讓頁面比對。
- 問題與觸發情境：平板連續好幾天不重新載入，院內換版之後：舊頁面繼續跑舊 JS 對新後端。後端只要改了任何一支 DTO（例如求助多一個必填欄位）或回應裡多了新代號，舊平板就 400 或白畫面（PAT-04）。求助是最常改的路徑之一（迭代 33、34、35 都動過）。
- 影響：換版後一段時間內，部分平板的求助可能失敗，而且看不出是哪幾台。
- 建議修法：`/api/device/session` 回應帶前端建置識別碼（或另一支輕量端點），頁面發現不同時，在首頁、沒有進行中的求助與錄音時 `location.reload()`；或監聽 `controllerchange` 後在閒置時重新載入。工作量：中。風險：重新載入前要確認佇列已寫進 IndexedDB、沒有正在錄音。
- 驗證方式：部署演練加一步：換版後不碰平板，確認 1 分鐘內平板自己換成新版。
- **修正（1205，迭代 47）**：平板每 30 秒檢查一次有沒有新版（有 Service Worker 時看換手，沒有時比主程式檔名），知道有新版後，在首頁、沒在送出、沒在錄床邊對話、病人 20 秒沒碰平板時自動重新載入，不碰平板的話一分鐘內換好。驗收：`verify-iteration47-P`（換版判斷）。細節在實作規格書 4.47

### PAT-12 求助時間、療程經過時間都用平板時鐘，伺服器只擋未來

- 類別：BUG
- 嚴重度：中
- 信心：很可能（平板時鐘偏差的程度待查證）
- 位置：`apps/patient-pwa/src/App.tsx:447`、`:660-663`、`:774`；`apps/patient-pwa/src/symptom-sync.ts:55`；`apps/api/src/modules/help-requests/help-requests.service.ts:757-762`；`apps/api/src/modules/nursing-records/help-response.ts:48`、`:65`
- 現況：`raisedAt`、`openedAt`、`reportedAt` 一律取平板的 `new Date()`；伺服器回應裡每次都有 `serverTime`，但病人端完全沒用。伺服器只把「比現在晚 60 秒以上」夾回現在，過去的時間照收。
- 問題與觸發情境：院內網段多半連不到公用 NTP，平板沒電關機後時鐘可能停在數小時或數天前 → 求助的 `raisedAt` 寫成過去 → 護理紀錄初稿寫「08:12 按下求助」但實際是 10:40、到床時間的績效算成數小時；`elapsedMinutes` 跟著偏，進度條與任務出現時點也錯。
- 影響：臨床紀錄的時間錯誤；排序與績效統計失真。
- 建議修法：用輪詢回應的 `serverTime` 算出偏移量，所有送出的時間與畫面的「現在」都加上偏移；伺服器端對「早於收到時間 N 分鐘以上」的 `raisedAt` 也夾回（交接後端）。工作量：小。
- 驗證方式：開發機把系統時間調慢 2 小時，送一則求助，確認護理端看到的時間是正確的。
- **修正（1205，迭代 47）**：平板用回應帶的伺服器時間算時鐘偏移（來回超過 3 秒不採用、差不到 1 秒不換），送出的時間（求助、問卷、心情、四款遊戲每一步、送花、按住說話、床邊錄音）與跟後端時間比的「現在」（療程經過、進度條、時鐘、綁定過期）都換成伺服器時鐘，畫面內的倒數照舊用平板時鐘；後端對早於收到時間 2 分鐘以上的按下時間改用收到的時間（開啟畫面、點類別的時間平移同樣的差）並在稽核加註，晚於現在的照舊夾回。驗收：`verify-iteration47-P`（伺服器時鐘）、`verify-iteration47-S`（時鐘慢 3 小時改用收到時間、間隔不變）。2 分鐘是技術推得的界線，不是臨床門檻。細節在實作規格書 4.47

### PAT-13 外殼建置來源的釘選與完整性

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/PAT.md`「PAT-13」
- **修正（1205，迭代 52）**：已修：`shell.pin` 加 `SHELL_COMMIT`（40 碼），建置時核對 tag 指到的 commit 等於它並 checkout 那個 commit；tag 被 `git tag -f` 移動或只寫短碼時建置失敗。Gradle 相依驗證沒做（外殼 repo 的事，待決定）。驗收：`verify:iteration52`。細節在實作規格書 4.52

### PAT-14 花園與麻將快速連點時兩步拿到同一個序號

- 類別：BUG
- 嚴重度：低
- 信心：很可能（伺服器對同序號的處理待查證）
- 位置：`apps/patient-pwa/src/tasks/GardenGame.tsx:174-181`；`apps/patient-pwa/src/tasks/MahjongGame.tsx:137-146`；`apps/patient-pwa/src/garden-sync.ts:148-167`；`apps/patient-pwa/src/mahjong-sync.ts:117-132`
- 現況：`act()` 從 `latest.current` 算下一步，但 `latest.current` 要等 `await enqueueGameEvent` 之後才更新（連點成畫已改成同步回傳，相簿有 busy 擋）。
- 問題與觸發情境：年長病人連點兩下「澆水」與「養分」（或麻將第二對緊接著消）→ 兩步都以同一份狀態算、序號相同 → 畫面只留第二步的結果，伺服器只收第一步並回衝突 → 本機佇列全清、改用伺服器那一份，但遊戲畫面元件還拿著自己那份，直到重開遊戲才對齊。
- 影響：遊戲進度偶爾跳回，不涉及臨床資料。
- 建議修法：比照 `connect-dots-sync.ts` 改成同步更新 `latest.current`、入列照順序串起來；或在 `act` 期間設 busy。工作量：小。
- 驗證方式：在花園連點兩個不同動作，確認兩步都被伺服器接受。
- **修正（1205，迭代 47）**：花園與麻將的下一步改同步取得序號並立刻更新畫面狀態，寫進本機在之後完成，快速連點兩步不再拿到同一個號；寫不進本機時畫面照樣往下（與連點成畫相同）。驗收：`verify-iteration47-P`（連點序號）。細節在實作規格書 4.47

### PAT-15 小本子與病友小撇步開著時每 3 秒重取一次

- 類別：效能
- 嚴重度：低
- 信心：已確認
- 位置：`apps/patient-pwa/src/tasks/NotebookTask.tsx:26-30`；`apps/patient-pwa/src/tasks/PeerTipTask.tsx:28-32`；`apps/patient-pwa/src/App.tsx:948`、`:953`
- 現況：兩支畫面的 effect 以 `sessionToken` 為相依；後端每次輪詢都重新簽一個 JWT（`binding.service.ts:431-446`），字串每 3 秒就不同。App 自己的註解（`App.tsx:348-352`）就寫了不要拿 token 當相依。
- 問題與觸發情境：病人停在小本子或小撇步畫面 → 每 3 秒重打一次 `GET /device/education/notebook` 或 `/device/peer-tips`；網路差時「沒有網路」那一句會跟著閃。
- 影響：多出的請求與後端負載；小撇步畫面每 3 秒重設選項。
- 建議修法：相依改成 bindingId，token 從 ref 取。工作量：小。
- 驗證方式：開著小本子 30 秒，網路面板只看到一次請求。
- **修正（1205，迭代 47）**：小本子與病友小撇步的權杖改從 ref 取，重取只看憑證有沒有換，開著時不再每 3 秒重取（換人時先回首頁、頁面卸下）。驗收：`verify-iteration47-P`。細節在實作規格書 4.47

### PAT-16 Service Worker 版本號只看檔名，public/ 檔案單獨改了不會更新

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/patient-pwa/vite.config.ts:21-36`；`apps/patient-pwa/sw-template.js:86-99`
- 現況：建置識別碼是「產物檔名清單」的雜湊；`public/` 的 `voice-worklet.js`、`manifest.webmanifest`、圖示檔名固定，前兩者走 cache-first（manifest 在預先快取清單裡、worklet 第一次用到時存進快取）。
- 問題與觸發情境：某次只修了 `voice-worklet.js`（例如降取樣的錯）而 JS 主檔沒變 → `sw.js` 內容一模一樣 → 平板永遠用快取裡的舊 worklet，直到下一次有別的檔名變動。
- 影響：按住說話與床邊錄音的修正不會生效。
- 建議修法：建置識別碼改成產物內容加上 `public/` 檔案內容的雜湊；或 worklet 也改成帶雜湊的檔名。工作量：小。
- 驗證方式：只改 worklet 的一行重建，確認 `sw.js` 的快取名稱改變。
- **修正（1205，迭代 47）**：建置識別碼改成雜湊 Service Worker 範本、每個產物與 `public/` 每個檔案的內容，只改 `public/` 一個檔也會換版。驗收：`verify-iteration47-P`（只改 `voice-worklet.js` 一行快取名稱就換）。細節在實作規格書 4.47

### PAT-17 推送串流沒有心跳逾時，靜默斷線後不會重連

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/patient-pwa/src/device.ts:859-905`
- 現況：逾時只管到回應標頭；之後 `reader.read()` 沒有逾時。後端每隔一段時間送 PING（`device-stream.controller.ts:36`），前端沒拿它當看門狗。
- 問題與觸發情境：Wi-Fi 換 AP 或連線被中間設備默默丟掉（沒有 RST）→ `read()` 一直不回 → 串流永遠不重連，而且一直占著一條連線。
- 影響：「有新紀錄」推送收不到，面板要等 60 秒保底；綁定變更仍靠 3 秒輪詢，所以只是變慢。
- 建議修法：收到任何資料就重設計時器，超過 PING 間隔的 2～3 倍沒收到就 `controller.abort()` 重連。工作量：小。
- 驗證方式：開發機用防火牆丟掉串流的封包，確認 1 分鐘內重連。
- **修正（1205，迭代 46）**：推送串流加看門狗：收到任何位元組就重設計時，逾時（預設心跳 ×2.5，約 50 秒，伺服器的 HELLO 帶 `heartbeatSeconds` 時照它）就中止並照原本退避重連。驗收：`verify-iteration46-R`。細節在實作規格書 4.46

### PAT-18 開機時斷網進不了療程畫面，與註解說的「開機就斷網也開得出問卷」不符

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/patient-pwa/src/App.tsx:169-178`、`:805`、`:1078-1094`
- 現況：問卷與求助類別有本機快取，但只要 `session` 不是 BOUND 就畫等待畫面；`session` 只來自 `fetchSession` 成功。
- 問題與觸發情境：療程中外殼被系統重新啟動、剛好 Wi-Fi 斷 → 畫面是「請由護理人員為您開始使用」，病人以為平板被解除了；離線填問卷的能力在這種情況下用不到。等待畫面有寫呼叫鈴，方向安全。
- 影響：離線韌性比設計說的弱；病人困惑。
- 建議修法：開機斷網時若 localStorage 有綁定 id 與 token，先以「離線、上一次的療程」顯示首頁與求助區（離線狀態），等連上再確認；或把註解改成實際行為。工作量：中。風險：要確保伺服器一說 WAITING 就立刻清除。
- 驗證方式：療程中斷網後重新載入頁面，確認畫面與行為符合修正後的設計。
- **修正（1205，迭代 47）**：綁定成立時存一份療程快照（不含權杖），開機後還沒問到綁定狀態就斷網時，綁定識別碼對得上、有權杖、有效期限沒過（伺服器時鐘）就用它畫首頁與求助區（離線樣子）；連上後照常確認，換人照換人步驟清。透析前問卷仍要連上取回首頁資料才自動出現（迭代 27.1 的過時旗標顧慮），註解改成實際行為。驗收：`verify-iteration47-P`（上一次療程記錄）。細節在實作規格書 4.47

### PAT-19 推送觸發的輪詢與輪詢迴圈同時跑，換人瞬間求助按了無聲無效

- 類別：BUG
- 嚴重度：低
- 信心：很可能
- 位置：`apps/patient-pwa/src/App.tsx:395-401`、`:240-273`、`:649`、`:766`
- 現況：收到 `SESSION_CHANGED` 就直接 `poll()`，與輪詢迴圈的那一次可以同時在跑；兩邊共用 `activeSession`、`previousBindingId`。
- 問題與觸發情境：舊的清除流程還在 await 補送時，另一份輪詢已拿到新綁定、設好 `activeSession` → 清除流程接著執行 `activeSession.current = null` 與 `clearSessionData()`（也清掉新綁定剛寫的 token）→ 畫面是新病人，但 `submitHelp`／`runHelpFlow` 開頭 `if (!activeSession.current)` 就直接結束，沒有任何訊息，直到下一次輪詢（約 3 秒）。另外兩份清除流程會各送一次 `/device/session/cleared`。
- 影響：視窗很短，但落在求助路徑上且是無聲的。
- 建議修法：輪詢加單一執行鎖（進行中就只記「要再跑一次」）；`submitHelp` 在 `activeSession` 為 null 時顯示呼叫鈴提示，不要什麼都不做。工作量：小。
- 驗證方式：驗收腳本連續送兩次 SESSION_CHANGED，確認 `/device/session/cleared` 只收到一次。
- **修正（1205，迭代 47）**：前半（推送觸發的輪詢與輪詢迴圈同時跑、清除回報送兩次）迭代 46 已改成單一執行，這次重現不成立；後半做了：沒有綁定可用時按求助改顯示請按床邊呼叫鈴、送問卷顯示送不出去（以前按了沒反應）。驗收：`verify-iteration47-P`。細節在實作規格書 4.47

### PAT-20 外殼安裝檔首次下載的傳輸保護

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/PAT.md`「PAT-20」
- **修正（1205，迭代 52）**：同 SEC-15：下載頁照舊走 HTTP（新平板還不信任院內 CA），安裝前以護理端「新增裝置」的核對值核對（部署手冊 Y-11）。細節在實作規格書 4.52

## 最佳化機會

### PAT-O1 輪詢請求數：每台已綁定平板約每秒 1 個

- 位置：`apps/patient-pwa/src/App.tsx:94`、`:194-208`、`:239`、`:293-313`、`:420-425`；`apps/patient-pwa/src/offline-shell.ts:22`、`:82-87`；`apps/patient-pwa/src/device.ts:850-913`
- 依據（每台平板）：
- `GET /api/device/session`：前一次結束後 3 秒，綁定與未綁定都打；後端每次查綁定、`touchLastSeen`、重新簽 JWT
- `GET /api/device/symptom-reports/mine`＋`GET /api/device/help-requests/mine`：每次 BOUND 輪詢都打（`refreshSubmitted`），即 3 秒各一次
- 四款遊戲與問卷的補送：只在本機佇列有東西時才送，但每 3 秒做 4～5 次 IndexedDB `getAll`
- `POST /api/device/foreground`：30 秒一次，另加可見性與釘選變化（釘選每 5 秒問外殼，不經網路）
- `GET /api/device/home`：60 秒一次＋每次「有新紀錄」推送；順帶送跑馬燈播放紀錄
- `GET /api/device/stream`：常駐一條，斷了 5～30 秒重連
- 小本子、小撇步開著時每 3 秒一次（PAT-15）
- 螢幕關閉或分頁在背景時沒有任何暫停邏輯，只靠 WebView 自己節流
- 負載估計：已綁定每台約 1.03 個請求／秒；40 床全綁定約每秒 41 個請求、每分鐘約 2,500 個，其中三分之二是兩份清單。SQLite 單一寫入者，`touchLastSeen` 若每次都寫就是每秒十幾筆寫入（待查證它有沒有節流）。
- 做法：兩份清單改成只在「綁定剛成立、送出之後、收到相關推送、或每 30 秒保底」時取；或把求助狀態併進 session 回應。`document.visibilityState === 'hidden'` 時把輪詢拉長到 30 秒。
- 工作量：小～中。預期效益：病人端請求量減少約六成。
- **修正（1205，迭代 46）**：見 ARCH-O1：平板輪詢節奏改由 shared 的 `devicePollDelayMs` 決定（驗證失敗 30 秒；串流連著或畫面不可見 30 秒；其餘 3 秒），推送事件觸發重取。已綁定平板每分鐘請求約 63 → 9、寫入約 22 → 約 4。驗收：`verify-iteration46-R`。細節在實作規格書 4.46

### PAT-O2 病人端主程式單一 656 KB、字型 1.68 MB，全部預先快取

- 位置：`apps/patient-pwa/vite.config.ts:21-41`；`apps/patient-pwa/dist/assets/`
- 依據：現有建置裡 `index-*.js` 656,683 位元組（未壓縮，四款遊戲與花園插畫資料都在主程式裡）、`NotoSansTC-subset` 1,684,524 位元組、116 個 SVG 共 1,143,544 位元組，全部在 Service Worker 的預先快取清單；`@hd/shared` 的 `zh-tw-data.ts` 經抽樣確認沒有被帶進來，`performance.ts`、`data-export.ts` 抽樣也沒有，`rules.ts`、`operations.ts` 有部分字串被帶進來。
- 做法：四款遊戲改成 `React.lazy` 分包（低階平板冷啟動少解析一半以上的 JS）；字型子集檢查是否收了用不到的字。注意：分包之後 `static-server.ts` 對不存在的 `/assets/*` 要回 404 而不是 index.html（見交接線索），否則換版後舊頁面載入舊分包會拿到 HTML。
- 工作量：中。預期效益：冷啟動時間縮短，換版時每台平板下載量下降。
- **修正（1205，迭代 47）**：四款遊戲改分包延遲載入（載入失敗重新載入一次，10 秒內再失敗就在遊戲框寫「沒有網路，連上之後就能玩」並每 5 秒重試，回首頁照樣按得到），分包都在預先快取清單；Service Worker 不再把 `/assets` 底下拿到的 HTML 存進快取。主包 595.21 → 357.75 kB（gzip 121.96）。字型不做：子集收 Big5 常用字 5,401 字是刻意的（病人姓名、衛教、護理師回覆可能用到任何字），切兩檔首頁一定兩檔都載。驗收：`verify-iteration47-P`（建置：分包、主包 < 400 kB）。細節在實作規格書 4.47

### PAT-O3 遊戲佇列每一下都把整個 store 讀出來再過濾

- 位置：`apps/patient-pwa/src/offline-queue.ts:116-119`
- 依據：`listPendingGameEvents` 用 `getAll()` 後在 JS 依 bindingId 與 gameCode 過濾；每點一下連點成畫就呼叫一次，每次輪詢四款各一次。長時間斷線時佇列成長到上千筆，每一下都是 O(n) 的讀取與複製；佇列也沒有上限。
- 做法：建 `[bindingId, gameCode, seq]` 的索引，用 `IDBKeyRange` 只取需要的；佇列設上限並在超過時提示。
- 工作量：小（要升資料庫版本 3）。預期效益：低階平板長時間離線時點擊不頓。
- **修正（1205，迭代 47）**：平板本機資料庫（IndexedDB）升第 3 版：遊戲佇列補「綁定＋款式＋序號」索引，讀待送改走索引範圍；加入前先數，每位每款最多 2,000 步，滿了不存、畫面照樣往下。第 2 版的資料留著。超過上限時的病人畫面提示沒做（待介面決定，實際上到不了 2,000 步）。驗收：`verify-iteration47-P`（第 2→3 版升級、索引與上限）。細節在實作規格書 4.47

### PAT-O4 補送的錯誤分類集中成一處

- 位置：`apps/patient-pwa/src/garden-sync.ts:108-121`、`mahjong-sync.ts:86-99`、`album-sync.ts:94-107`、`connect-dots-sync.ts:100-113`、`symptom-sync.ts:100-129`
- 依據：五支各自寫一遍「401／403 留著、其他 4xx 丟掉、5xx 與網路留著」，症狀那一支漏了 5xx 的判斷（PAT-03 的成因之一）。
- 做法：抽一支 `classifyDeviceError(error)` 回「重試／丟棄／等清除」，五支共用。
- 工作量：小。預期效益：之後新增遊戲或新的離線資料不再複製錯誤處理，不會再漏一種狀態碼。
- **修正（1205，迭代 46）**：同 ARCH-05：四款遊戲的錯誤分類集中走 `classifyDeviceError`（RETRY、HOLD 留佇列回斷線，DROP 丟掉改用伺服器那一份）。問卷的 5xx 漏洞迭代 40 已修。驗收：`verify-iteration46-F` 錯誤分類表 11 種、四款各 9 種失敗加成功與衝突。細節在實作規格書 4.46

## 版本歷程

| 定版                                                                                        | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1209                                                                                        | 2026-12-09 | PAT 各則補上修正紀錄：迭代 46 做完 PAT-08、17 與 PAT-O1、O4（遊戲補送改背景跑、串流加看門狗、輪詢改 30 秒保底、錯誤分類集中）；迭代 47 做完 PAT-06、07、11、12、14～16、18、19 與 PAT-O3，含換人直接清乾淨、平板自動換新版、送出時間改用伺服器時鐘、床邊錄音上傳排程、開機斷網用療程快照、遊戲分包與本機佇列上限，PAT-19 前半重現不成立、PAT-O2 字型不做；迭代 52 做完 PAT-13、20：外殼釘選加 commit、安裝前以護理端核對值核對，Gradle 相依驗證待決定 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-care-tablet-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之一之二（病人端平板與外殼）完整版，共 20 則（高 3）與最佳化 4 則；高是倒數開關要求助畫面開著才生效（PAT-01）、問卷被退回卻說已送出（PAT-03）、沒有錯誤邊界整台白畫面（PAT-04）；4 則獨立查證成立或部分成立，兩則牽涉安全細節只列主題                                                                                                                                                                                        |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
