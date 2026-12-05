# 全專案稽核與修正規劃之五之一：AI 生成內容、護理紀錄與語音（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之五：AI、績效與遊戲化](project-audit-features.md)》　系列入口：《[全專案稽核與修正規劃](project-audit.md)》

> 編號前綴 `AI`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/AI.md`。

---

## 摘要

- 共 16 則：重大 0、高 2、中 7、低 7；另有最佳化機會 4 則
- 類別：BUG 9、漏洞 3、效能／架構 2、漏洞／BUG 1、效能 1
- 高：AI-01 AI 路徑的院內位址檢查（與 SEC-12、DEPLOY-06 同一件事）
- 高：AI-02 生成期間改過預填，舊的 AI 初稿照樣寫入並可被簽核
- 查證：2 則經另一個子代理獨立查證（成立 2），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 4 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過：`apps/api/src/modules/` 底下的 `ai`（4 檔）、`llm`（4 檔）、`ai-jobs`（3 檔）、`education`（5 檔）、`nursing-records`（5 檔）、`speech`（9 檔）、`content`（8 檔）、`carousel`（7 檔）、`sop`（4 檔）。
- 完整讀過：`services/ai-gateway/gateway/` 的 `app.py`、`config.py`、`llm_factory.py`、`reasoning.py`、`__main__.py`，`requirements.txt`、`Dockerfile`、兩份 `config.*.example.yaml`；`services/speech-gateway/gateway/` 的 `app.py`、`asr.py`、`config.py`、`__main__.py`，`requirements.txt`、`config.hospital.example.yaml`。
- 完整讀過：`packages/shared/src/` 的 `speech.ts`、`nursing.ts`、`carousel.ts`、`education.ts`；`content.ts` 讀了前 330 行（唯一的函式 `routeHelpRequest` 在這段），其餘是預設內容資料與型別，只略讀。
- 追呼叫路徑時讀過：`repositories/` 的 `ai-job`、`nursing-record`、`education`（相關方法）、`carousel-item`（相關方法）、`bedside`、`speech`（相關方法）；`help-requests/help-response-draft.service.ts`；`config/configuration.ts`（LLM 與語音閘道設定）；`scripts/check-zero-egress.mjs`（第 5～11 節）。
- 只略讀：兩個閘道的 `selftest.py`（測試程式）、`README.md`、`.dockerignore`、`.gitignore`；`speech-gateway/config.example.yaml` 沒讀（院內範本已讀）。
- 沒有啟動任何服務、沒有跑驗收腳本；效能數字是依程式與設定推算。

## 發現總表

| 編號 | 類別 | 嚴重度 | 信心 | 查證 | 工作量 | 一句話 |
|---|---|---|---|---|---|---|
| AI-01 | 漏洞 | 高 | 已確認 | 成立 | 小 | AI 路徑的院內位址檢查（與 SEC-12、DEPLOY-06 同一件事） |
| AI-02 | BUG | 高 | 已確認 | 成立 | 中 | 生成期間改過預填，舊的 AI 初稿照樣寫入並可被簽核 |
| AI-03 | 效能／架構 | 中 | 已確認 | — | 中 | 單一序列佇列、沒有優先順序，一件工作最多佔用 16～50 分鐘 |
| AI-04 | BUG | 中 | 已確認 | — | 小 | 處理迴圈出錯就停、工作可能卡在執行中 |
| AI-05 | 漏洞／BUG | 中 | 已確認 | — | 中 | AI 產出的數值比對與提示詞輸入處理 |
| AI-06 | 漏洞 | 中 | 已確認 | — | 小 | 撤回錄音同意後的即時生效 |
| AI-07 | BUG | 中 | 已確認 | — | 小 | 已核可的個人化衛教撤不下來 |
| AI-08 | 效能 | 中 | 很可能 | — | 小 | SOP 查詢同步等模型，院內設定下最久約 11 分鐘 |
| AI-09 | 效能／架構 | 中 | 待查證 | — | 中 | 床邊原音以每秒一列 BLOB 存在 SQLite，沒有刪除時程 |
| AI-10 | 漏洞 | 低 | 已確認 | — | 小 | 閘道的呼叫端驗證與請求上限 |
| AI-11 | BUG | 低 | 已確認 | — | 小 | 適性出題的「今天發生的事」順位會被前一順位吃掉名額 |
| AI-12 | BUG | 低 | 已確認 | — | 小 | 兩人同時核准跑馬燈，輸的那位的播放範圍仍會蓋掉 |
| AI-13 | BUG | 低 | 很可能 | — | 小 | 隨版本帶入的衛教草稿在全新環境可能匯入兩次 |
| AI-14 | BUG | 低 | 已確認 | — | 小 | 「建立就排」不先看會不會被擋 |
| AI-15 | BUG | 低 | 待查證 | — | 中 | 床邊錄音中斷後時間軸被壓縮 |
| AI-16 | BUG | 低 | 很可能 | — | 小 | 兩人同時改問卷或題庫會撞版本號；改完內容期間的快照可能是舊的 |

## 發現明細

### AI-01 AI 路徑的院內位址檢查（與 SEC-12、DEPLOY-06 同一件事）

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：小
- 查證（1201）：成立；與 SEC-12、DEPLOY-06 是同一個根因，三則合成一件事、以高處理
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/AI.md`「AI-01」
- **修正（1204，迭代 44）**：後端（正式環境 onprem）與 AI 閘道（`AI_GATEWAY_REQUIRE_INTERNAL`，compose 寫死 1）都只准院內位址，院外專屬端點走 `allowed_external_hosts`；呼叫模型的 HTTP 客戶端不讀代理伺服器環境變數。compose 的網路隔離沒做。細節在實作規格書 4.44

### AI-02 生成期間改過預填，舊的 AI 初稿照樣寫入並可被簽核

- 類別：BUG
- 嚴重度：高
- 信心：已確認
- 查證（1201）：成立；「帶入處置後數值」是常態流程、不是競態；修法可以直接拿預填內容做條件式更新的比對，不必改資料表；簽核前護理師看得到全文、可以修改，所以沒有升重大
- 位置：`apps/api/src/modules/nursing-records/nursing-records.service.ts:502`（`draft`）、`:541`；`apps/api/src/repositories/nursing-record.repository.ts:160`（`setAiDraft`）、`:102`（`recompose`）、`:185`（`setSectionPrefill`）；`apps/api/src/modules/help-requests/help-response-draft.service.ts:127`（`regenerate`）
- 現況：`draft()` 在工作開始時讀一次紀錄，組提示詞後呼叫模型（院內設定單次最多 330 秒、用語不合最多 3 次）。回來後 `setAiDraft` 的條件只有 `status: DRAFT`。`recompose`（改套範本、補改求助結果）會把 `aiDraftText` 清空，但不會讓正在跑的那件工作作廢；`setSectionPrefill`（帶入處置後數值）完全不碰 AI 初稿。
- 問題與觸發情境：(1) 求助結案 → 自動建立求助處置紀錄並排 AI 初稿（迭代 39）→ 工作開始跑 → 護理師馬上改套「透析中低血壓處置」或補改結果 → `recompose` 清掉初稿 → 模型回來，`setAiDraft` 寫入依舊內容潤飾的初稿。(2) 任何紀錄建立後按「帶入處置後數值」→ R 段多了一句量測，但 AI 初稿是之前寫的，沒有這一句。兩種情況護理師點「以 AI 初稿開始」並簽核（`basis=AI_DRAFT`），定稿就是舊的處置結果或少了量測；`aiDraftDisposition` 還可能記成「原樣採用」。
- 影響：護理紀錄內容與實際處置不符，而且是護理師簽核過、要貼進院內正式紀錄的版本。「建立就排」之後，每一筆紀錄建立的當下都有一件工作在跑，護理師在那幾分鐘內修改是正常操作。
- 建議修法：紀錄加一個「預填版本」欄位（或直接用 `prefillText` 的雜湊），`recompose` 與 `setSectionPrefill` 一律遞增；`draft()` 開始時記下版本，`setAiDraft` 的 where 條件加上版本相符，不符就丟 `AiJobFailure('預填在草擬期間改過，AI 初稿未寫入')`，並視情況自動重排一件。`setSectionPrefill` 也要像 `recompose` 一樣作廢既有初稿。動 `nursing-record.repository.ts`、`nursing-records.service.ts`、Prisma schema（只做加法）。工作量：中。風險：要同步改護理端的「AI 初稿已過期」顯示；驗收腳本裡預期初稿存在的段落要調整。
- 驗證方式：擴充 `verify-iteration35`（或 39 的腳本）：設 `LLM_MOCK_LATENCY_MS` 拉長，建立求助處置紀錄後立刻改套範本，等工作結束，斷言 `aiDraftText` 為 null 或工作狀態為失敗；帶入處置後數值後斷言初稿被作廢。

### AI-03 單一序列佇列、沒有優先順序，一件工作最多佔用 16～50 分鐘

- 類別：效能／架構
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/ai-jobs/ai-job-queue.service.ts:131`；`apps/api/src/modules/ai/ai-gateway.service.ts:88`、`:217`；`apps/api/src/modules/carousel/marquee-draft.ts:110`；`deploy/hospital.env.example:91`（`LLM_TIMEOUT_SECONDS=330`）
- 現況：`drain()` 依 `queuedAt` 一次處理一件，所有工作類型（護理紀錄初稿、個人化衛教、離院衛教、你知道嗎）同一條佇列。每件工作經 `attempt()` 時，用語不合最多送 3 次；「你知道嗎」另外在 `generateWithinLimits` 外層因字數重試最多 3 次，合計最多 9 次模型呼叫。每次呼叫的逾時是 330 秒。沒有整件工作的總逾時。
- 問題與觸發情境：思考開到最高的院內模型一次要 1～5 分鐘。護理長按一次「你知道嗎」草稿，模型連續寫超過字數，這件工作最多佔 9 × 330 ≈ 50 分鐘；其間每一筆新增的護理紀錄（迭代 39 起每筆都自動排）都排在後面。一件護理紀錄初稿遇到用語退回最多也要 3 × 330 ≈ 16.5 分鐘。一個班 20～30 筆紀錄時，後面的初稿要等到護理師早就自己寫完了才出來，「建立就排、點開就有」的目標落空。
- 影響：所有護理師；忙碌時段一定會發生。迭代 39 已把公告與衛教移出 AI 就是同一個原因，但剩下的「你知道嗎」與個人化衛教仍可塞住佇列。
- 建議修法：(1) 佇列依類型分優先順序（護理紀錄初稿優先於跑馬燈與衛教），`nextQueued` 先排 `priority` 再排 `queuedAt`；(2) 每件工作設總時限（例如護理紀錄初稿 2 次、10 分鐘），超過就標失敗；(3) 「你知道嗎」把外層重試與內層用語重試合併計數，總次數上限 3。動 `ai-job.repository.ts`、`ai-job-queue.service.ts`、`ai-gateway.service.ts`、`marquee-draft.ts`。工作量：中。風險：`countAhead` 的排隊位置計算方式要跟著改，前端顯示的「第幾位」才不會錯。
- 驗證方式：驗收腳本以模擬供應者、`LLM_MOCK_LATENCY_MS` 拉長，先排一件你知道嗎、再建一筆護理紀錄，斷言護理紀錄的工作先完成。
- **修正（1204，迭代 45）**：工作加優先順序（護理紀錄草擬 10、其餘 100），先排順位再排時間；每件工作設總時限（`AI_JOB_TIME_LIMIT`，預設 10 分鐘）與送模型次數上限（`AI_JOB_MAX_MODEL_CALLS`，預設 3，用語重寫與「你知道嗎」字數重寫合併計算），每次呼叫的逾時取設定值與剩餘時間較短者，另有總時限加 60 秒的保險。細節在實作規格書 4.45

### AI-04 處理迴圈出錯就停、工作可能卡在執行中

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/ai-jobs/ai-job-queue.service.ts:113`（`kick`）、`:131`（`drain`）、`:150`（`process` 的 catch）、`:159`（`fail`）
- 現況：`drain()` 內任何一個 await 丟例外（`nextQueued`、`markRunning`、`markSucceeded` 之後的 `fail` 裡的 `markFailed` 或 `audit.recordBySystem`），整個 `drain` 就結束；`kick` 的 finally 只在 `kickPending` 為真時再叫一次。沒有定時器。
- 問題與觸發情境：(1) SQLite 正忙（院方 API 每 3 分鐘寫入、資料取出、備份）讓 `nextQueued` 或 `markFailed` 回 `SQLITE_BUSY` → 處理迴圈停止，已排隊的工作停在「排隊中」，直到下一次有人排入新工作或重新啟動。(2) 例外發生在 `process` 的 catch 裡（`fail()` 本身丟錯）→ 那一件停在 `RUNNING`；`hasOpenForTarget` 一直回 true，護理師按「AI 草擬」永遠拿到 409「已有草擬工作在排隊或進行中」，自動排也會略過，畫面一直顯示「產生中」，要等後端重新啟動才被標成失敗。
- 影響：邊界條件，但一發生就沒有自動恢復；護理師看不出原因。
- 建議修法：`drain` 迴圈內每件工作各自 try/catch，`fail()` 失敗時記錄並保留重試；加一個低頻定時器（例如每 30 秒）在沒在處理時 `kick()`；`hasOpenForTarget` 對 `RUNNING` 超過總時限的視為已失效（或用巡檢把超時的 `RUNNING` 標失敗）。動 `ai-job-queue.service.ts`、`ai-job.repository.ts`。工作量：小。風險：定時器要在 `onModuleDestroy` 清掉，避免驗收腳本關不掉行程。
- 驗證方式：驗收腳本暫時把 `AuditService.recordBySystem` 換成會丟錯的版本，讓一件工作失敗，斷言下一件仍會被處理、該紀錄之後能再按「AI 草擬」。
- **修正（1204，迭代 45）**：每件工作的處理不再往外丟例外；稽核寫不進去只記日誌，標失敗出錯交給巡檢重試（上限 5 次）；加巡檢（`AI_JOB_SWEEP_INTERVAL`，預設 30 秒），把資料庫裡處理中、卻不是迴圈手上那件的工作標失敗並喚醒迴圈；開始超過總時限加 60 秒加兩輪巡檢的處理中工作不再擋同一筆重排；標成功、標失敗改成條件式更新。細節在實作規格書 4.45

### AI-05 AI 產出的數值比對與提示詞輸入處理

- 類別：漏洞／BUG
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/AI.md`「AI-05」
- **修正（1205，迭代 49）**：已修：護理紀錄初稿與 SOP 回答裡的數字、時間改由程式與來源比對；初稿對不上的段落丟掉（護理師從預填改起），SOP 回答對不上就不顯示、只列原文段落；丟了幾段記在 AI 呼叫紀錄的新欄。提示詞裡的病人與護理師補充改成不能冒充段落的寫法。待決定：比對寧可誤丟（「14:05」寫成「下午 2 點 05 分」也算對不上），試用期看丟段的量再決定要不要放寬。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-06 撤回錄音同意後的即時生效

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/AI.md`「AI-06」
- **修正（1205，迭代 49）**：已修：病人或護理人員撤回同意的當下、定時巡檢、平板重開接著錄時都檢查同意，沒有就停錄（停止原因「錄音同意已撤回或當班護理師沒有同意」），平板端看到首頁資料不再允許錄音也立刻關麥克風。已收的原音照留、不轉寫、不送 AI。待決定：撤回前已收的原音要不要刪（同意書，Q-41）。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-07 已核可的個人化衛教撤不下來

- 類別：BUG
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/modules/education/education.service.ts:199`（`review`）、`:243`（`deviceView`）；`apps/api/src/repositories/education.repository.ts:113`；`apps/api/src/modules/education/education.controller.ts:113`
- 現況：審閱只有核可與退回兩支，條件都是 `status: PENDING_REVIEW`。核可之後沒有任何端點能改狀態。病人端 `deviceView` 對個人化衛教不看療程，同主題同語言只給最新核可的一份。對照跑馬燈有「撤回成待核准」與下架。
- 問題與觸發情境：護理師核可了一份 AI 衛教，事後發現內容有誤（例如寫了具體的水分數值）→ 沒有按鈕可以撤，病人每次透析開啟衛教都會看到；唯一的辦法是再產生一份同主題、同語言的內容並核可來蓋掉，或關掉整個 AI 總開關（全中心的 AI 內容一起消失）。
- 影響：錯誤衛教持續顯示給病人；發生頻率取決於審閱品質。
- 建議修法：加「撤回核可」端點（`APPROVED → REJECTED` 或新狀態 `WITHDRAWN`，必填原因、寫稽核），repository 條件帶 `status: APPROVED`；護理端衛教清單加按鈕。動 `education.controller.ts`、`education.service.ts`、`education.repository.ts`、`packages/shared/src/education.ts`。工作量：小。風險：要確認規格是否另有規定（先查 FR-P04 與 Q-06 第 5 題）。
- 驗證方式：驗收腳本核可一份 → 撤回 → 斷言 `GET /device/education` 不再包含它。
- **修正（1205，迭代 49）**：新狀態「已撤下（病人看不到）」：有衛教管理權限的人可撤下已核可的衛教，原因必填（300 字內）、寫稽核，核可的人與時間照留；不看 AI 總開關，只撤得下已核可的，其餘回 409。病人端撤下後不顯示、按看完回 404；同主題同語言較舊的核可版本會重新顯示（照「只給最新核可的一份」）。護理端衛教卡片加「撤下」（要確認、填原因）。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-08 SOP 查詢同步等模型，院內設定下最久約 11 分鐘

- 類別：效能
- 嚴重度：中
- 信心：很可能
- 位置：`apps/api/src/modules/sop/sop.service.ts:138`；`apps/api/src/modules/ai/ai-gateway.service.ts:89`（SOP 最多 2 次）；`services/ai-gateway/config.hospital.example.yaml:32`（300 秒）；`deploy/hospital.env.example:91`（330 秒）
- 現況：SOP 查詢是同步端點，`attempt()` 等模型回來才回應。院內範本的逾時是 330 秒，用語不合再送一次，最久約 660 秒。規格寫 SOP 要 10 秒內（程式註解引 SRS 第 6 章）。
- 問題與觸發情境：思考型模型回答一題 SOP 要 1～3 分鐘；中間若有反向代理（nginx 預設 `proxy_read_timeout` 60 秒）會先回 504，但後端與閘道仍在生成，護理師以為失敗再按一次，GPU 上又多一件同時進行的生成，背景佇列的初稿也跟著變慢。
- 影響：使用 SOP 查詢的護理師；院內換成思考型模型就會發生。反向代理逾時設定不在本範圍，待查證。
- 建議修法：SOP 呼叫帶自己的短逾時（例如 `AiInvokeInput` 加 `timeoutSeconds`，SOP 用 30 秒）並把 `reasoningEffort` 設 `low`；用語不合時不重送，直接交出（SOP 是給護理師看的，不是給病人看的）。動 `ai-gateway.service.ts`、`llm-provider.port.ts`、`http-llm.provider.ts`、`sop.service.ts`。工作量：小。風險：閘道那一頭的生成不會因後端放棄而停，要同時調低閘道對應的設定或接受浪費。
- 驗證方式：`LLM_MOCK_LATENCY_MS` 設 40 秒，SOP 查詢在 30 秒左右回「回答失敗，以下列出原文」。
- **修正（1204，迭代 45）**：SOP 查詢改非同步：不需模型的照舊當下回結果；要問模型的先回原文段落，背景產生回答（不進佇列），護理端每 2 秒輪詢；同一位護理師同時只能一題在等（409）；逾時 `SOP_ANSWER_TIMEOUT` 預設 60 秒、思考設低、用語不合不重送；啟動與巡檢時把沒有結果的查詢標失敗。待決定：規格的「SOP 10 秒內」要改寫成「先回原文、回答非同步」；院內 AI 閘道的逾時要不要一起調低由部署端決定。細節在實作規格書 4.45

### AI-09 床邊原音以每秒一列 BLOB 存在 SQLite，沒有刪除時程

- 類別：效能／架構
- 嚴重度：中
- 信心：待查證（量是推算）
- 位置：`apps/api/src/repositories/bedside.repository.ts:115`、`:165`；`apps/api/src/repositories/speech.repository.ts:133`；`packages/shared/src/speech.ts:15`
- 現況：每秒一段 32,000 位元組的 PCM 存一列 BLOB；床邊對話最長 600 段（約 19 MB），按住說話每則最多 3 × 31 段（約 3 MB）。只有「不要記錄」與裁尾會刪；留存期限待 Q-05，目前不刪。
- 問題與觸發情境：假設一天 20 則臨床求助、每則錄 4 分鐘（結案前通常會一直錄），一天約 150 MB、一年約 55 GB，全部在同一個 SQLite 主檔裡。主檔變大會拖慢備份、資料取出與 `VACUUM`，WAL 檢查點寫入也變重；`assembleAudio` 每次把整段載進記憶體再傳給閘道。
- 影響：部署主機的磁碟與備份時間；影響隨使用時間累積。留存期限本身是已知待答事項（Q-05），這裡要指出的是「存放位置」的成本。
- 建議修法：短期在系統管理畫面顯示原音總量並列入每週檢查；中期在留存期限定案前，至少把處理完成（`DONE`／`NO_SPEECH`）的原音合併壓縮成一列（例如 FLAC，約為原本的一半；若允許有損可用 Opus），或改存設定目錄底下的檔案並在資料庫只留路徑（要先確認《資料庫使用規範》1.3 是否允許）。工作量：中。風險：要跟醫師確認「原音照留」是否要求無損。
- 驗證方式：試用期每週記錄 `bedside_chunks` 與 `help_voice_chunks` 的總位元組數，與推算比對。

### AI-10 閘道的呼叫端驗證與請求上限

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/AI.md`「AI-10」
- **修正（1205，迭代 49）**：AI 閘道已修：加呼叫端驗證與請求大小、輸出長度上限，被拒的呼叫記進閘道紀錄；院內沒設好時閘道判定設定有誤、AI 總開關開不起來。院內換版要補閘道設定（部署手冊換版那一節）。語音閘道同一套驗證不在這次範圍，另排。驗收：`verify-iteration49-I`、閘道自我測試。細節在實作規格書 4.49

### AI-11 適性出題的「今天發生的事」順位會被前一順位吃掉名額

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/education/quiz.ts:109`、`:113`
- 現況：

```ts
take(sessionCandidates.filter((question) => !latest.has(question.code)), weights.sessionEvent);
take(sessionCandidates, Math.max(0, weights.sessionEvent - picked.length));
```

- 問題與觸發情境：`picked.length` 包含順位 1（答錯）已挑的題數。例：答錯上限 2、今天上限 2；病人上次答錯 2 題，今天按了「頭暈」求助，但頭暈主題的題目都問過了 → 第一個 `take` 挑 0 題，第二個 `take` 的上限是 `2 - 2 = 0`，今天發生的事一題都不會問。附錄 C.6 的第二順位對規律透析一段時間的病人幾乎失效。另外 `topics` 參數沒有用到，停用主題底下仍啟用的題目照樣會被抽到（是否刻意待查證）。
- 影響：測驗出題偏離規格；不影響安全。
- 建議修法：記下進入順位 2 之前的 `picked.length`，第二個 `take` 的上限改為 `weights.sessionEvent - (picked.length - before)`；順位 1 的第二個 `take` 已是這個寫法，對齊即可。工作量：小。
- 驗證方式：驗收腳本造「答錯 2 題、今天有求助、該主題題目都問過」的情境，斷言抽到至少一題該主題。
- **修正（1205，迭代 49）**：照建議修法：第二順位的上限改成扣掉這一順位自己已挑的題數。附錄 C.6 的抽題規則（Q-23 已授權）沒變，這是修 bug；上線後答錯過、當次又有求助或問卷答「有」的病人，「今天的事」題目會變多、第三四順位相對變少（研究端看知識點答錯分布要知道這個時間點）。待決定：`topics` 參數沒用到，停用主題底下的題目照樣會抽到，要不要排除影響研究資料。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-12 兩人同時核准跑馬燈，輸的那位的播放範圍仍會蓋掉

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/carousel/carousel.service.ts:249`、`:250`
- 現況：先 `replaceTargets`（無條件），再以 `status: PENDING` 為條件核准。
- 問題與觸發情境：護理師甲把草稿拖到 A1 床核准；乙幾乎同時在簡易版把同一張拖到「全部」→ 乙的 `replaceTargets` 把範圍換成全部，乙的核准因狀態已變而回 409。結果這一則以乙的範圍播放，稽核紀錄卻寫甲的範圍。
- 影響：播放範圍與稽核不一致；少見。
- 建議修法：`replaceTargets` 與 `approve` 放進同一個交易，且先做有條件的狀態更新、成功才換範圍。動 `carousel-item.repository.ts`、`carousel.service.ts`。工作量：小。
- 驗證方式：同時送兩個核准請求，斷言最終範圍等於成功那一位送的。
- **修正（1205，迭代 49）**：核准改成一個交易：先有條件地把待核准改成已核准，成功才換播放範圍，沒核准到就不動範圍；單獨調範圍時也在交易裡確認仍是已核准，被撤回成待核准就回 409，不會把範圍寫到草稿上。驗收（`verify-iteration49-I`）：同時兩個核准，範圍等於成功那一位送的。細節在實作規格書 4.49

### AI-13 隨版本帶入的衛教草稿在全新環境可能匯入兩次

- 類別：BUG
- 嚴重度：低
- 信心：很可能
- 位置：`apps/api/src/modules/carousel/marquee-draft.service.ts:217`、`:225`；`apps/api/src/modules/carousel/carousel.service.ts:120`
- 現況：`ensureBundleImported` 用記憶體旗標加稽核標記判斷；主題還沒寫好就先不匯入，等護理端第一次讀清單再試。整段沒有鎖，也不在交易裡，最後才寫標記。
- 問題與觸發情境：全新環境第一次啟動時主題尚未寫入（兩個 `onApplicationBootstrap` 的先後未保證）→ 兩位護理師同時開啟跑馬燈頁 → 兩個請求都通過檢查 → 13 則草稿各匯入兩次。匯入到一半行程被停，下次啟動也會整批重匯。
- 影響：待核准清單出現重複草稿；只在全新環境或匯入中斷時。
- 建議修法：用一個 Promise 變數讓同時進來的呼叫共用同一次匯入（`ContentLabelService.snapshot` 已有同一種寫法），並把整批建立與標記放進同一個交易。工作量：小。
- 驗證方式：在空資料庫上同時發兩次 `GET /carousel/items`，斷言草稿數為 13。
- **修正（1205，迭代 49）**：照建議修法：同時進來的呼叫共用同一次匯入；整批草稿、每則稽核與整批標記在同一個交易，交易裡先看標記，中途出錯整批不留、下次照常匯一次，別的行程先匯過也不重寫。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-14 「建立就排」不先看會不會被擋

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/src/modules/nursing-records/nursing-records.service.ts:402`；`apps/api/src/modules/ai/ai-gateway.service.ts:311`
- 現況：`autoDraft` 只看 AI 總開關與有沒有在排的工作。病人是真實資料（病歷號不是合成格式）而「允許真實病人資料送 AI」關著，或供應者在院外時，這件工作一定被擋。
- 問題與觸發情境：院內 AI 總開關開著、真實資料開關尚未開（或開發機接實驗室時操作到真實格式的病人）→ 每一筆護理紀錄建立時各多一件必失敗的工作，各寫一筆 `BLOCKED` 呼叫紀錄、一筆「已擋下」稽核、一筆「背景工作失敗」稽核，護理端每張卡片都顯示 AI 初稿失敗。
- 影響：稽核軌跡雜訊、護理師困惑；不影響紀錄本身。
- 建議修法：`AiGatewayService` 開一支 `wouldBlock(patientId)`（與 `blockReasonFor` 共用判斷），`autoDraft` 先問，會被擋就不排；手動按鈕維持原樣（要讓護理師看到被擋的原因）。工作量：小。
- 驗證方式：真實資料開關關閉、建一筆非合成病歷號的紀錄，斷言沒有排入工作。

### AI-15 床邊錄音中斷後時間軸被壓縮

- 類別：BUG
- 嚴重度：低
- 信心：待查證（平板端補送行為未讀）
- 位置：`apps/api/src/repositories/bedside.repository.ts:102`（`nextSeq`）、`:165`（`assembleAudio`）、`:228`（裁尾刪段）；`apps/api/src/modules/speech/bedside.service.ts:478`
- 現況：平板重開時拿 `nextSeq = 最後一段 + 1` 接著錄；整段音訊是依序號串接，句子時間是「錄音開始時間 + 串接後的偏移」。裁尾以 `seq >= ceil(裁切毫秒 / 1000)` 刪段，假設序號等於第幾秒。
- 問題與觸發情境：平板斷線 40 秒後重開接著錄 → 之後每一句的 `spokenAt` 都比實際早 40 秒，護理端建議欄顯示的時間錯；若平板沒重開但中間有幾段沒送到（序號跳號），串接後的秒數與序號對不上，裁尾會刪到應保留的段落或留下應刪的段落。
- 影響：建議句旁的時間與留存範圍；推估到床邊的時間（只存不顯示）一併偏移。
- 建議修法：每段存平板的錄製時間或伺服器收到時間，組逐字稿時用實際時間；或串接時對缺號補靜音，讓秒數與序號一致。工作量：中。
- 驗證方式：驗收腳本跳過幾個序號再送，斷言句子時間與裁尾段落正確。
- **修正（1205，迭代 49）**：照建議修法的第二種：組音訊時第 N 段放在第 N 秒，缺號與不滿一秒補靜音；平板重開接著錄時，下一個序號取「最後一段加 1」與「從開始到現在的秒數」較大者；平板端擷取時序號落後實際經過 2 秒以上（畫面關掉、音訊暫停）就跳到現在。句子時間、裁尾、3 分鐘沒人說話都對得上實際時間。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

### AI-16 兩人同時改問卷或題庫會撞版本號；改完內容期間的快照可能是舊的

- 類別：BUG
- 嚴重度：低
- 信心：很可能
- 位置：`apps/api/src/modules/content/content.service.ts:187`、`:225`、`:314`、`:358`、`:416`、`:446`；`apps/api/src/modules/content/content-label.service.ts:30`、`:36`
- 現況：發布新版本時讀目前版本的 `sequence`，以 `sequence + 1` 建新版本，不在交易裡。快照服務的 `invalidate()` 只清 `cached`，不處理正在進行的 `loading`。
- 問題與觸發情境：(1) 兩位管理者同時改透析前問卷的兩題 → 兩邊都算出同一個版本號，一邊成功、另一邊撞唯一鍵回 500（若版本號沒有唯一鍵則兩版同號，後一版蓋掉前一題的修改，待查證 schema）。(2) 快照正在載入時發布新版 → `invalidate()` 之後，進行中的載入完成仍把舊資料寫回快取，最多 30 秒顯示舊文字。
- 影響：內容管理少見的操作衝突。
- 建議修法：發布放進交易並在撞號時回 409「內容剛被其他人改過，請重新整理」；`invalidate()` 同時遞增一個世代號，載入完成時世代號不同就不寫回。工作量：小。
- 驗證方式：同時送兩個 `PUT /content/questionnaire/items`，斷言一個成功、一個 409。
- **修正（1205，迭代 49）**：(1) 撞號：版本號本來就有唯一鍵，撞號的那一筆整個不生效、不會蓋掉前一位，迭代 47 起已回 409，只是訊息是通用的；這次問卷、題庫、回饋題目三處發布撞號改回「內容剛被其他人改過，請重新整理後再改」。(2) 快照：迭代 46（AI-O1）已用世代號修掉，不成立。驗收：`verify-iteration49-I`。細節在實作規格書 4.49

## 最佳化機會

### AI-O1 內容快照每 30 秒把所有版本整份重讀

- 位置：`apps/api/src/modules/content/content-label.service.ts:41`
- 依據：每改一題就複製整份問卷或題庫成新版本（`content.service.ts:202`、`:327`），版本只增不減。快照過期後要先列出三種版本，再對每一個版本各發一次帶巢狀關聯的查詢；改過 100 次之後，每 30 秒就是 100 多次查詢與上千列題目、選項。
- 做法：舊版本內容不會再變，改成「已載入的版本留在記憶體、只補新版本」，或用一次查詢帶出所有版本的題目。
- 工作量：小。預期效益：快照重建從數百次查詢降到幾次。
- **修正（1205，迭代 46）**：內容標籤服務把已讀過的問卷、題庫、回饋版本留在記憶體（版本只增不改，沒有就地改題目或刪版本的方法），重建只列版本清單加補新版本。驗收（`verify-iteration46-G`）：發布 30 版題庫後重建 35 次（清單 5 次加新版 30 次）、再重建 5 次，快照內容與整份重讀完全相同。細節在實作規格書 4.46

### AI-O2 跑馬燈清單沒有分頁，每次都帶出所有退回與失敗的歷史

- 位置：`apps/api/src/modules/carousel/carousel.service.ts:118`、`:128`
- 依據：`listAll()` 回傳全部，`toEntries` 再對所有有 `aiJobId` 的列查背景工作、對排隊中的各查一次 `countAhead`。你知道嗎草稿、隨版本帶入、病友小撇步會持續累積，一年可達上千列。
- 做法：預設只列待核准、已核准與最近 30 天的退回或失敗；歷史另一支分頁端點。
- 工作量：小。預期效益：跑馬燈頁回應時間與傳輸量不隨使用時間成長。
- **修正（1205，迭代 46）**：`GET /carousel/items` 只列非退回、非失敗，加最近 30 天的退回與產生失敗；新增 `GET /carousel/items/history`（`offset`、`limit` 1～100、預設 20，由新到舊）；護理端跑馬燈頁「退回」卡片一律出現，下方「看更早的紀錄」分頁載入。驗收（`verify-iteration46-G`）：172 則清單不含 30 天以前的退回失敗、待核准與已核准全在；歷史 86 則分頁走完不重不漏；`limit` 101、`offset` -1 回 400。細節在實作規格書 4.46

### AI-O3 `mapLatest` 對每一件排隊中的工作各查一次排隊位置

- 位置：`apps/api/src/modules/ai-jobs/ai-job-queue.service.ts:96`、`:107`
- 依據：護理紀錄清單、衛教總覽、跑馬燈清單都會呼叫；「建立就排」之後一次療程清單常有多件排隊中，每件一次 `count`。
- 做法：一次查出所有排隊中工作的順序，記憶體內算位置。
- 工作量：小。預期效益：清單查詢次數從 N+1 降到 2。
- **修正（1204，迭代 45）**：一次查出處理中件數與全部排隊序位，在記憶體算位置。細節在實作規格書 4.45

### AI-O4 床邊巡檢每 5 秒掃一次所有未加入的建議

- 位置：`apps/api/src/modules/speech/bedside.service.ts:344`；`apps/api/src/repositories/bedside.repository.ts:286`
- 依據：`pruneSignedSuggestions` 每 5 秒做一次 `distinct` 查詢加一次護理紀錄查詢；紀錄一直沒簽核的建議會永遠留在掃描範圍裡。
- 做法：改在簽核當下（`NursingRecordsService.sign`）刪該則求助未加入的建議，巡檢只做停止條件。
- 工作量：小。預期效益：每天約 1.7 萬次不必要的查詢。
- **修正（1205，迭代 46）**：床邊巡檢不再每 5 秒掃所有未加入的建議：簽核當下在同一個交易裡刪該則求助未加入的建議；整理得比簽核慢的不寫未加入建議；後端啟動時跑一次收拾升級前的殘留。驗收（`verify-iteration46-D`）：簽核當下只留加入的、別則不受影響、簽核後才整理完不寫、巡檢不刪、啟動收拾刪 1 條。細節在實作規格書 4.46

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-features-ai-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之五之一（AI 生成內容、護理紀錄與語音）完整版，共 16 則（高 2）與最佳化 4 則；高是 AI 路徑的院內位址檢查（AI-01，與 SEC-12、DEPLOY-06 同一件事）與改過預填後舊初稿照樣寫入（AI-02），兩則查證成立；四則牽涉安全細節只列主題 |

[← 回上層文件](project-audit-features.md)　[← 回系列入口](project-audit.md)　[← 回其他文件總表](index.md)
