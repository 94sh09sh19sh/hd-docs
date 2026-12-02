# 技術端進度報告之一：迭代 1～23 的完成範圍

上層文件：《[技術端進度報告](progress-technical.md)》第 6 節 已完成範圍

> **收入方式：一次性收入**（1015）。迭代 1～23 各小節原封不動從技術端進度報告第 6 節搬來，排列順序也照原樣。
>
> **怎麼維護**：本頁不再追加。迭代 24 起寫在技術端進度報告第 6 節；本頁只在更正已搬入的內容時才改。「規模」「共用常數的角色」兩張跨迭代的總表留在技術端進度報告。

## 摘要

- 技術端進度報告第 6 節的一次性收入（1015）：迭代 1～23 各小節原封不動搬來，順序照原樣
- 每個迭代一節，多半是「功能／位置」對照表：做了哪些功能、程式在哪個目錄或檔案
- 迭代 1～2 是基礎（資料存取層、護理端身分驗證、排班與裝置綁定、稽核軌跡）；迭代 3～13 是封閉網路、AI 內容、部署與外殼
- 迭代 14～19 是介面重設計、院方 API、跑馬燈、規則引擎、管理儀表板；迭代 20～23 是遊戲化之一～之四
- 「規模」「共用常數的角色」兩張跨迭代總表留在母文件
- 本頁不再追加，迭代 24 起寫在母文件第 6 節；只在更正已搬入的內容時才改

---

### 迭代 1

| 功能 | 位置 |
|---|---|
| Repository/DAO 抽象層 | `apps/api/src/repositories/` |
| 護理端身分驗證（bootstrap、註冊、審核、權限分享） | `modules/auth/`、`modules/nurses/` |
| FR-N01 排班與裝置指派 | `modules/schedule/`、`nurse-pwa/pages/ConsolePage.tsx` |
| 裝置綁定服務（SRS 4.3 九步驟＋4.4 例外） | `modules/binding/` |
| FR-P01 病人端中性等待畫面 | `patient-pwa/src/App.tsx` |
| FR-S02 稽核軌跡 | `modules/audit/`、`pages/AuditPage.tsx` |
| FR-S01 MDM 介面層 | `modules/mdm/` |

### 迭代 2

| 功能 | 位置 |
|---|---|
| FR-P02 症狀問卷 | `modules/symptoms/`、`patient-pwa/SymptomQuestionnaire.tsx` |
| FR-P06 求助按鈕 | `modules/help-requests/`、`patient-pwa/HelpRequestScreen.tsx` |
| FR-N02 即時總覽 | `nurse-pwa/pages/OverviewPage.tsx` |
| FR-N03 緊急通報與分級路由 | `nurse-pwa/pages/HelpRequestsPage.tsx`、`shared` 的 `routeHelpRequest()` |
| 即時狀態快取層 | `modules/realtime/realtime-state.service.ts` |
| 離線韌性 | `patient-pwa/offline-queue.ts`、`symptom-sync.ts` |

### 迭代 3：封閉網路化與資料層遷移

依《實作規格書》v2.0 4.1 節。不新增使用者可見的臨床功能，把後續每個迭代都要用的地基先立起來。

| 功能 | 位置 |
|---|---|
| SQLite 遷移、寫入／唯讀連線、位置檢查 | `apps/api/prisma/`、`PrismaService`（見 5.7） |
| 唯讀角色預設全擋 | `common/guards/read-only-role.guard.ts` |
| FR-S07 零院外連線盤點 | `scripts/check-zero-egress.mjs` |
| FR-N12 常駐總覽螢幕 | `nurse-pwa/pages/WallDisplayPage.tsx` |
| FR-S06 模型供應者介面層與 AI 閘道 | `modules/llm/`、`modules/ai/` |
| FR-S05 臨床資料來源介面層 | `modules/clinical-data/`、`nurse-pwa/pages/ClinicalValuesPage.tsx` |
| FR-S08 功能開關中心 | `modules/feature-flags/`、`shared/platform.ts` |
| FR-S09 備份與還原 | `modules/ops/`、`npm run db:restore` |
| 系統管理頁（開關、備份、AI 呼叫紀錄） | `nurse-pwa/pages/SystemPage.tsx` |

### 迭代 4：AI 輔助內容與護理記錄

依《實作規格書》v2.0 4.2 節。所有「生成／草擬輔助」性質、不涉及臨床判斷分級的 AI 功能，全部在 `MockLlmProvider` 下完成開發與驗收。

| 功能 | 位置 | 做法重點 |
|---|---|---|
| 背景佇列 | `modules/ai-jobs/`、`nurse-pwa/src/ai-job.tsx` | 見 5.13 |
| FR-P04 個人化衛教 | `modules/education/`、`EducationPage.tsx`、`patient-pwa/EducationScreen.tsx` | 依透析史、衛教完成紀錄、測驗結果、近期自述症狀組提示；**先審後給**，護理師核可前病人看不到 |
| FR-P07 離院衛教重點＋適性測驗 | 同上、`education/quiz.ts` | 離院重點依當次自述與求助整理；出題、對錯、知識點狀態都是固定規則，不經模型 |
| FR-P08／N08 回饋與心理社會趨勢 | `modules/feedback/`、`patient-pwa/FeedbackScreen.tsx`、`TrendsPage.tsx` | 每次療程一份；暫定規則 `PSY-DEV-v1` 只做事實陳述，不自動轉介 |
| FR-N04／N05 護理記錄 | `modules/nursing-records/`、`NursingRecordsPage.tsx` | 建立當下產生預填文字（`prefill.ts`，不經 AI）；AI 初稿是另一個起點；簽核後不可改，並記錄是否採納 AI 初稿 |
| FR-N07 透析適足性 | `modules/adequacy/`（`formula.ts`）、`TrendsPage.tsx` | Daugirdas 第二代公式，結果以整數存並指回五筆原始數值；只畫趨勢，不標目標、不預測 |
| FR-N09 SOP 查詢 | `modules/sop/`（`retrieval.ts`）、`SopPage.tsx`、`prisma/sop-fixtures.ts` | 字詞比對檢索；檢索不到就不呼叫模型；回應一律附原文段落；開發用 4 份虛構文件 |

### 迭代 5：求助處理完整紀錄、護理師班表與成效基準

依《實作規格書》v2.0 4.3 節。這個迭代的三件事都不難，但**時間點不能往後挪**——後面兩個迭代要吃它們產生的資料，而成效基準過了上線時點就永遠拿不到。

| 功能 | 位置 | 做法重點 |
|---|---|---|
| FR-N10 求助結案結構化登記 | `modules/help-requests/`、`HelpRequestsPage.tsx` | 見 5.15。結構化三欄缺一不可，只填自由文字會被擋下 |
| FR-N11 再發標示 | 同上（`recurrenceFor()`） | 同病人同類別、設定期間內的前一次求助與其處理方式，直接放在通報卡片上 |
| FR-P12 結果回饋給病人 | `patient-pwa/App.tsx` | 平板顯示「已處理」與處理方式／結果的**文字**；⛔ 不含自由文字補充、不含護理師工作 ID |
| 可設定的暫代值 | `modules/operations/` | 見 5.16。Q-13 的選項清單與 Q-13／Q-14 的各項參數都存資料表 |
| FR-M01／M02 班表與床位分配 | `modules/shifts/`、`ShiftsPage.tsx` | 手動建立＋CSV 匯入（全有或全無）；床位整組取代，擋下一床兩主 |
| FR-M04 勞動條件硬性檢查 | `shared/operations.ts` 的 `evaluateLabourRules()` | 見 5.17。**擋下儲存**，不是提示 |
| FR-M07 成效基準建檔 | `modules/baseline/`、`BaselinePage.tsx` | 見 5.18。只新增不覆寫；估算值一律標示 |

**唯一刻意改動的既有行為**：FR-N10 讓「只填自由文字就結案」不再成立，`verify:iteration2` 對應段落跟著改。迭代 2 原本要驗的行為一條都沒放寬——改的是怎麼結案，不是結案之後會發生什麼事。

### 迭代 6：閒置輪播與檔案匯入

依《實作規格書》v2.0 4.4 節。**這個迭代沒有改動任何既有行為**，既有五支驗收腳本一行都沒有改。

| 功能 | 位置 | 做法重點 |
|---|---|---|
| FR-P09／P10 閒置偵測、輪播與細節頁 | `patient-pwa/App.tsx`、`CarouselScreen.tsx` | 見 5.19。捕捉階段重設計時器；細節頁逾時自動退回 |
| FR-P11 三層內容 | `modules/carousel/carousel.service.ts` | 第一層取自既有資料、第二層讀 `carousel_items`、第三層讀 `clinical_values`（只播未被覆蓋的最新一筆） |
| FR-P13 主線保護 | 同上 ＋ `styles.css` | 求助按鈕留在原處只抬 `z-index`；問卷到期由後端判定並回傳 `questionnaireDue` |
| 夜間模式 | `carousel.service.ts` | 起訖時刻可設定，跨午夜自動處理；只調暗，不改版面與字級 |
| FR-S05 檔案匯入 | `modules/clinical-data/file-import.adapter.ts` | 見 5.20。全有或全無與重複偵測沿用迭代 3 的匯入服務 |
| 欄位對應設定 | `modules/clinical-data/import-field-mapping.service.ts` | 缺哪一筆補哪一筆；同一檔案欄位不得對應兩種數值 |
| 輪播瀏覽事件 | `modules/carousel/` ＋ `carousel_view_events` | 只記卡片種類、停留時間、點開次數。DTO 的 `forbidNonWhitelisted` 讓多送的識別欄位整包被擋下 |
| 三層的開啟條件 | `modules/feature-flags/feature-flags.service.ts` | 第一層永遠就緒；第二層要有在架上的內容；第三層要有有效的臨床數值 |

### 迭代 7：擋住上線的缺陷與資料安全（0919）

依《實作規格書》4.5 節。**這個迭代沒有新增任何使用者可見的功能**，它是後面三個迭代的安全網——後面每一個都會動 schema，沒有保護機制就是在沒有安全網的情況下改資料庫。既有六支驗收腳本一行都沒有改。

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| 不依日期的有效綁定清單 | `modules/binding/binding.controller.ts`（`GET /bindings?active=1`）、`nurse-pwa/pages/DevicesPage.tsx` | 原本的解除入口掛在依日期篩選的排班清單上，日期一對不上整列就消失。這份清單日期完全不參與條件 |
| 跨日提示與指派清單說明 | `nurse-pwa/pages/ConsolePage.tsx`、`common/mappers.ts` 的 `describeAssignability()` | 不可指派的平板照樣列出來、只是選不下去，並寫出原因。判斷與 `BindingService.create` 的擋下條件寫在同一個地方，避免畫面說的與後端做的走偏 |
| 解除改為冪等 | `modules/binding/binding.service.ts` | 目標狀態已達成就回報成功並說明它何時因什麼結束，同時寫一筆 `BINDING_RELEASE_NOOP` 稽核——冪等不等於什麼都沒發生 |
| Prisma 引擎隨包攜帶（後端啟動） | `infra/prisma/bundled-engines.ts`、`engine-bootstrap.ts` | `PRISMA_ENGINES_DIR` 指向包內引擎。**必須在 `@prisma/client` 載入前執行**，因此獨立成一個只有副作用的模組，由 import 順序保證 |
| Prisma 引擎隨包攜帶（指令端，0920 補） | `apps/api/scripts/prisma-cli.mjs`、`scripts/lib/prisma-engines.mjs` | 上一列只管後端啟動；`prisma migrate`、`prisma generate` 是另外開的行程，不經過它。所有 prisma 指令改從這層進去，執行前同樣依 `PRISMA_ENGINES_DIR` → `node_modules/@prisma/engines` 的順序把路徑指好 |
| 版本鎖成確定版本 | `apps/api/package.json` | `prisma` 與 `@prisma/client` 去掉 `^`。引擎與 CLI 版本必須一致，浮動範圍會在某次重裝時悄悄換掉其中一邊 |
| 更新流程 | `apps/api/scripts/db-update.mjs` | 規範 18.1 四道關卡的可執行版：備份 → **實際還原驗證** → 前滾 → 寫紀錄。純 Node.js、不依賴任何開發相依（正式主機上沒有開發環境） |
| 開發用遷移指令的防呆 | `apps/api/scripts/guard-dev-migrate.mjs` | 掛在 `prisma:migrate` 前面，偵測到正式環境設定就拒絕執行並寫稽核 |
| 更新紀錄 | `update_runs` 資料表、`modules/ops/runtime-status.service.ts` | 規範 18.4 的六項全記。後端**只讀不寫**——更新進行時服務是停著的 |
| 時區檢查改為主機時區 | `config/time-zone.ts` | 判斷寫成純函式，驗收腳本可直接餵各種情境；正式環境不符即拒絕啟動，並印出檢查時的執行帳號 |
| AI 端點不通時的行為 | `modules/llm/http-llm.provider.ts` | 健康檢查的逾時與單次生成分開（預設 5 秒）並短暫快取，端點掛掉時功能開關頁不會卡著等 |
| 共用主機上的隔離 | `config/configuration.ts`、`infra/prisma/sqlite.ts`、`scripts/db-update.mjs`、`modules/ops/*` | 0919 同日補做（見下）：埠不得沿用預設值、資料與備份不得落在共用目錄、磁碟可用空間要看得見且擋得住更新 |

**0919 同日補做：正式主機是共用的（DEP-37）。** 主機由「本專案專用」更正為「與其他專案共用」之後， v1.0 為共用主機訂的隔離要求整條回來，只是落實方式由容器層級改為安裝包層級。這件事對本迭代的實作有三處影響，共同點是它們原本都預設「這台機器只有本系統在用」：

| 原本 | 為什麼在共用主機上不成立 | 改成 |
|---|---|---|
| `API_PORT` 沒填就套 3000 | 與別的專案搶同一個埠，服務起不來；而且多半在某次重新開機、兩個服務的啟動順序對調時才發作，測試階段一次都不會出現 | 正式環境設定下**不套預設值**，沒填就拒絕啟動並說明要先向資訊室登記（Q-27）。開發機不受影響 |
| 資料庫與備份路徑只擋網路磁碟、專案目錄、雲端同步資料夾 | 暫存、公用、桌面、文件、下載這些位置別的專案的清理腳本掃得到，一般登入者也讀得到 | 多一條共用目錄的判定，後端啟動與 `db:update` **共用同一條規則**，兩邊不會判得不一樣 |
| 沒有人在看磁碟 | 磁碟不是本系統一個人在寫，而 SQLite 在磁碟寫滿時是**寫入失敗**，不是逐步變慢——症狀回報按下去會直接錯誤 | 可用空間與下限顯示在資料庫狀態上；更新流程在備份**之前**先量，不夠就停下，不會讓備份做到一半壞掉 |

**第 4 項（目錄權限只給服務帳號與系統管理員）程式驗不到**，它是部署當天以實際帳號確認的事，列在部署前置檢查清單 9.1 第 9 條。磁碟下限的實際數字同樣待資訊室答覆（Q-27；埠號 0930 已定為 `13000`、`18080`、`18081`）——數字下來之後改的是 `.env`，不是程式。

### 迭代 8：介面重新設計（0919）

依《實作規格書》4.6 節與《[介面設計基準](../notes/uiux-design-baseline.md)》。 **這個迭代沒有動任何後端行為**：沒有新端點、沒有 schema 變更、既有七支驗收腳本一行都沒有改。它改的是「長什麼樣」；「有哪些、放在哪」是迭代 9 的事，兩件事刻意分開做——混在一起出問題時分不清是版面壞了還是開關壞了。

**最重要的一件事是結構性的，不是視覺上的。** 0919 之前求助按鈕會蓋住輪播的字，真正的原因不是按鈕太大：

| | 0919 之前 | 現在 |
|---|---|---|
| 求助按鈕在哪 | 首頁版面裡的第二顆按鈕，位置由首頁內容多寡決定 | **外框的一列**，位置只由 `--dock-h` 決定 |
| 輪播蓋住什麼 | 整個畫面（`position: fixed`），只能「猜」按鈕在下半部然後把卡片往上推 | **內容區**（`position: absolute` 相對 `.app-content`），下緣就是求助區的上緣 |
| 靠什麼保證不遮擋 | 輪播開始時把按鈕的 `z-index` 抬高 | 內容區的高度＝畫面高度**扣掉**求助區，結構上畫不到那裡 |

「位置固定」被實作成「層級固定」，這是兩件事。新做法讓 FR-P13 從一條要小心維護的規則，變成一件**做不到違反**的事。瀏覽器實測：輪播中與非輪播時求助區量到的矩形完全一致（x 0、y 532、寬 638、高 132），輪播內所有文字的最低點 464，求助區上緣 532。

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| 設計語彙 | `apps/*/src/design-tokens.css` | 兩端**共用同一組語意名稱**（一般／注意／警示／完成），數值不同。色碼與字級只能出現在這兩個檔裡 |
| 求助區版面契約 | `patient-pwa/src/PatientShell.tsx` | 已綁定的每一個畫面都包在同一個外框裡；已經在求助畫面上時它留在原位改為狀態說明，不是消失也不是多一顆按鈕 |
| 未指派時沒有求助區 | `patient-pwa/src/App.tsx` | 平板還沒指派給任何人，求助送出去護理站不知道是誰按的。改成直接寫「請按床邊呼叫鈴」——**一顆按了會失敗的按鈕比沒有按鈕更糟** |
| 病人端全面重做 | 全部畫面 | 內文 20px 起、觸控 64px 起、選中的選項多一個「✓」（顏色不是唯一線索）、離線訊息改寫成人話 |
| 護理端 N-1 | `nurse-pwa/pages/OverviewPage.tsx` | 總覽最上面一條橫幅直接寫出結論。四個數字方塊回答得了「現在需要我嗎」，但要先讀完四個數字才知道哪一個重要 |
| 護理端 N-5 | `nurse-pwa/components.tsx` 的 `ConfirmButton` | 兩段式確認，第二段寫的是**後果**不是動作名稱；8 秒沒下一步自己收回（護理師常常按到一半被叫走）。解除鎖定不加阻力——那是把限制拿掉 |
| 常駐總覽螢幕 | `--wall-scale` | 整面牆的字級相對這一個倍率。觀看距離待 Q-10，確定後改一個數字，不必回頭調每一條規則 |
| 介面檢查腳本 | `scripts/check-ui-design.mjs` | 對比度、觸控目標尺寸、裸色碼 |
| `check:all` 改寫 | `scripts/check-all.mjs` | 見下 |

**為什麼不用瀏覽器的 `confirm`。** 它會凍住整個分頁——即時總覽的串流也跟著停；而且它說的話是瀏覽器的措辭：「確定要執行此操作嗎」對護理師沒有意義，「解除後病人的平板會立刻回到等待畫面」才有。

**順手修掉一個沉默的問題：`check:all` 從來沒有跑完過。** 它原本是五支用 `&&` 串起來的指令，而 `check:ui` 只要還有任何一筆技術識別殘留就回結束狀態 1——那一批的清除排在迭代 9，所以它現在必然是 1，**後面三支因此從來沒有被 `check:all` 跑到過**。畫面上看起來只是「check:ui 有 22 筆」，不像「另外三支根本沒跑」。改成每一支都跑完、最後給一張總表。**一支會擋住後面全部的檢查，比沒有那支檢查更糟——它讓人以為全部都跑過了。**

### 迭代 9：導覽版位、功能開關與內容資料化（0919）

依《實作規格書》4.7 節與 SRS 附錄 C。**這個迭代的一句話是：「哪些功能出現、出現在哪裡、選項有哪些」全部變成資料。** 迭代 8 改的是「長什麼樣」，這一個改的是「有哪些、放在哪」——兩件事刻意分開做，混在一起出問題時分不清是版面壞了還是開關壞了。

**最重要的一件事：「關閉」不是把連結藏起來。**

| | 一般的做法 | 這裡的做法 |
|---|---|---|
| 前端 | 連結不顯示 | **路由不註冊**。網址列直接輸入會落回首頁，不是一個「功能未啟用」的空白頁 |
| 後端 | 通常沒管 | `NavItemGuard` 掛在全域，標了 `@RequireNavItem()` 的控制器一律回 404 |
| 軌跡 | 沒有 | 被擋下時留一筆。**「已實作但關閉」與「根本沒有這個功能」在稽核上是兩件事** |

只藏前端等於沒關——知道網址的人直接打得進去。這一條在 DEP-34 寫得很清楚，但它寫的是「不要出現停用的入口」，實作時真正的難點是後端那一半。

**版本號是這個迭代的另一半。** 問卷、題庫、回饋題目三組內容各有一張版本表，改一題不是就地改那一列，而是**整份複製成新版本再套上改動，在同一個交易裡完成**。

| 為什麼要這樣 | 不這樣會怎樣 |
|---|---|
| 舊作答仍指向舊版本 | 改過題目之後的趨勢圖就是把兩種不同的問題畫在同一條線上 |
| 版本要嘛整份成立、要嘛完全不存在 | 半成品的版本比沒有版本更難查 |
| 平板拿著舊版題目送出時擋下 | **默默拿新題目去解讀舊答案，比拒收更危險**——同一個識別碼在兩版之間可能換過選項 |

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| 導覽版位 | `nav_placement_settings`、`modules/navigation/` | 17 項功能各一列，三種版位。預設值寫在共用常數，**第一次啟動時才寫進資料表**，之後一律以資料表為準——否則每次重新部署都會把護理長的調整洗掉 |
| 主列上限 | `NAV_PRIMARY_MAX = 7` | 滿了之後第 8 項移不進去，會說「請先把其中一項改到更多選單」。**上限若只寫在文件裡，半年後主列就會有 9 項** |
| 需手持裝置的功能 | 開關 `HANDHELD_FEATURES` | 一個群組一次開關（DEP-29）。它的開啟條件系統驗不到——護理師手上有沒有裝置是護理長知道、系統不知道的事實。因此條件視為成立，把關落在「切換必須登記核准依據」。**把它寫成一個永遠不成立的條件只會逼人繞過檢查** |
| 求助類別 | `help_categories` | 依附錄 C.2 重新設計，臨床 11 項、非臨床 4 項，含分派表預設急迫度。**「對應的常見併發症」那一欄不送給任何畫面**——顯示了就變成系統在給診斷提示 |
| 求助類別的文字快照 | `help_requests.category_label` | 改了類別的文字之後，既有紀錄仍顯示**按下當時**的措辭。事後回頭看要知道病人按的是哪幾個字 |
| 處理方式可複選並記順序 | `help_request_methods` | 「先平躺再回填食鹽水」和「先回填再平躺」是不同的處置路徑 |
| 三組帶版本號的內容 | `questionnaire_*`、`quiz_bank_*`、`feedback_form_*` | 見上表 |
| 代號 → 文字 | `common/content-labels.ts` | mapper 是純函式、注入不進服務，改成由呼叫端把一份快照傳進來。快取 30 秒，發布內容時直接失效——**護理長改完要立刻看到結果，TTL 只是兜底** |
| 抽題規則 | `education/quiz.ts` | 附錄 C.6 的四個順位，前三個各有一個可設定的上限。**「個人化」不是把五題全部塞給同一個知識點**，那樣病人只會看到一直重複的題目 |
| 趨勢偏離改寫 | `feedback/psychosocial-rule.ts` | 從「近三次平均比先前平均低」改成附錄 C.7：**這位病人自己**近六次的移動中位數，連續兩次低於它達 2 分才標示。三個門檻全部可設定 |
| 平板端的離線 | `patient-pwa/src/device.ts` | 題目與類別存在 `hd.content.*`，**刻意不掛在 Session 前綴底下**——它們不是病人資料；跟著清掉的話，下一位病人接手時剛好斷網就連問卷都開不出來 |
| 介面技術識別清零 | 前端各頁 | 22 筆清完，基準線降到 0 |

**四條護欄是後端擋一次、前端擋一次**，而前端那一次的做法是「按鈕不出現」，不是「按了才說不行」：識別碼在編輯時是純文字而非輸入框、整頁沒有刪除按鈕、「其他」那一列沒有停用按鈕、版本提示寫在按下去之前。

**介面技術識別盤點留了一份逐行列出的已知例外。** 「內容與選項」那一頁看得到識別碼，這是刻意的：依附錄 C.0 第 1 條，**護理長看不到識別碼，就不知道自己改的是文字（安全）還是新增了一個選項（會讓歷史資料斷開）**。例外逐行列出並寫明理由——不開放整個檔案，也不接受「加個註解就跳過」那種寫法。

**順手修掉一件事：`check:all` 的遷移安全那一支永遠是紅的。** 它掃的是全部的遷移，而已經套用出去的遷移改不動（規範 18.1 第 2 關），所以掃出來只會得到一份改不動的清單。改成只掃「上一次部署之後新增的那幾份」，基準線寫在 `check-all.mjs` 裡，每次部署後往前移。 **一支永遠是紅的檢查，跟沒有那支檢查一樣：沒有人會再看它一眼。**

### 迭代 10：打包、平板佈建與部署演練（0920）

> **0926 起這一節是歷史紀錄。** 院方要求以容器部署、不准用隨身碟，離線安裝包在迭代 11 整條撤除（`build-offline-package.mjs`、`verify-package.mjs`、`package-templates/`、`package:*` 指令、`PRISMA_ENGINES_DIR`、`make-hospital-ca.mjs`）。仍然有效的是：病人端離線快取、逸出偵測（前景回報）、`db:update` 的「先備份並驗證還原」與演練抓到的三個缺陷的修正。

依《實作規格書》4.8 節與《部署規範》第 3、6、8 章。**這個迭代的一句話是：把系統變成一份帶得進院內的東西，並且實際試一次。**

與前九個迭代有一個根本差別：**它的驗收有一半不在開發機上**。前面驗的是「功能對不對」，這一個驗的是「把它搬到一台什麼都沒有的機器上，還能不能動」——而開發機正好是那個條件的反面。因此 `verify:iteration10` 刻意不湊成十條綠燈，把結果分成「驗過了／只驗得到交付物在不在／這裡驗不到」三種印出來。

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| 離線安裝包 | `scripts/build-offline-package.mjs` | 自帶 Node.js 執行期、建置產物、Prisma 引擎、遷移檔、服務腳本、版本標記。**包裡沒有 `.env`、沒有資料庫、沒有備份**（DEP-13）；資料與備份一律在包外，**因為某一次「刪掉舊資料夾再解壓新版」不會發生在第一次更新，會發生在第五次、由另一個人執行的那一次** |
| 雜湊值 | `CHECKSUMS.txt` | 逐檔 SHA-256，清單本身再取一次。防毒只回答「有沒有惡意內容」，不回答「是不是我給的那一份」 |
| 安裝包驗收 | `scripts/verify-package.mjs` | 五項，**全部用包內的東西跑**：包內的執行期、包內的套件、包內的引擎 |
| 執行期的零院外連線 | `scripts/package-templates/egress-sentinel.cjs` | 掛在 `NODE_OPTIONS` 上攔 DNS 查詢與 TCP 連線。`check:egress` 讀的是原始碼，回答「有沒有人寫了對外的網址」；**這一支回答「這個行程實際上有沒有去連過院外」**，抓得到套件在安裝後腳本裡偷跑的那種 |
| 常駐與啟停 | `scripts/package-templates/service-*.ps1` | Windows 內建的排程工作。**不是 sc.exe 的服務**——node.exe 不會回應服務控制管理員，要成為服務得外加一個包裝器，而那是另一個要送進院內、另外過資安審查的執行檔（Q-27） |
| 病人端離線快取 | `apps/patient-pwa/sw-template.js` | 畫面走網路優先、逾時退回快取；**`/api/` 一律不快取**——快取裡出現病人資料，等於把資料留在平板上，與「Session 失效即清除本地暫存」直接衝突 |
| 圖示 | `scripts/generate-icons.mjs` | 用 Node 內建的 zlib 自己組 PNG，不引入影像相依。**做成腳本而不是把圖檔丟進 repo**，是為了讓「它是怎麼來的、顏色跟誰對齊」留得住 |
| 逸出偵測 | `POST /api/device/foreground`、`DevicesPage` | 平板每 30 秒回報一次、離開前景立刻回報；護理端那一頁每 15 秒重取。**四種狀態**：固定中／已跳出／失去回報／尚未回報 |
| 自簽 CA | `scripts/make-hospital-ca.mjs` | 根憑證 10 年、伺服器憑證 825 天，主體別名要涵蓋平板實際連的位址。**不會覆蓋既有的 CA**——換 CA 等於 15 台都要重發 APK |
| 外殼 App | `apps/kiosk-shell/` | 獨立的 Android 專案，不進本 repo 的建置流程。README 寫的是兩邊的契約：載入哪個網址、序號與金鑰怎麼帶、信任哪張憑證 |

**「已跳出」與「失去回報」是兩種狀態，不是一種。** 前者是平板說的，後者是它不說話。護理師要做的事不同：前者去床邊把螢幕固定重新釘回來，後者去看看那台平板還在不在。「尚未回報」則是外殼 App 還沒裝，不是故障——**把三者混成一格紅字，護理師就會開始忽略它**。

**稽核只記轉折點。** 15 台每 30 秒一筆，一天四萬多筆；要回答的問題是「哪一台什麼時候跳出去的」，答案只在轉折點上。第一次回報而且回報「我在前景」時也不記——那是 App 裝好之後的第一句話，不是跳出去又回來。

**演練抓到三個缺陷，三個都是靜態檢查看不到的。**

| 缺陷 | 為什麼看不到 | 處置 |
|---|---|---|
| 後端在安裝包裡拒絕啟動（「找不到專案根目錄」） | 資料庫路徑檢查往上找帶 workspaces 的 `package.json`，**安裝包裡沒有那個東西**；開發機永遠找得到 | 改成兩段：先找專案根目錄，找不到就找安裝包根目錄。兩者要擋的是同一件事——資料庫不得放在「每次更新會整個換掉的那個目錄」裡 |
| `prisma migrate deploy` 在包內找不到 CLI | 指令外套只認開發機的兩個落點，安裝包少一層目錄 | 補上第三個落點 |
| `npm run db:update` 倒在套用遷移（`database is locked`） | 更新腳本為了寫更新紀錄一直開著一條連線，遷移引擎要獨占。**只有在這次更新真的帶著待套用的遷移時才發作** | 套用遷移前先放掉自己的連線 |

第三個特別值得記下來：它**會在第一次真正需要它的時候失敗**。沒有 schema 變更的更新一路綠燈，而有 schema 變更的那一次，正是最需要備份與前滾都成功的那一次。

**已完成與未完成講清楚**：開發端的建置、驗收、離線快取、逸出偵測、更新與回退演練都做完了； **乾淨 Windows 機器上的全程離線安裝、路線 A 與路線 B 的現場紀錄、服務以專用帳號註冊、平板實機佈建，四項都還沒做，也不可能在開發機上做**。欄位已備在《[部署演練紀錄](../notes/deployment-drills.md)》。

### 迭代 11：部署改為 Docker ＋ `git clone`（0926）

依《實作規格書》4.9 與《部署規範》v3.0。**起因是 0922 第一次進院失敗**：院方當天要求以容器部署，而容器路線的修正只在另一個分支上，院方照預設 clone 拿到的是修正前的那一版（部署手冊第一次進院紀錄）。

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| compose 改寫 | `docker-compose.yml` | 專案名稱固定 `hd-tablet-care`（DEP-37，同機別的專案 `down` 不到我們）；**繫結掛載只剩備份與設定兩個目錄**；資料與金鑰兩個資料卷標為 `external`，compose 不會建立也不會在 `down -v` 時刪掉；映像檔標籤必帶版本號、`pull_policy: never`；`ai-gateway` 與 `shell-builder` 放在 profile 裡 |
| 院內設定範本 | `deploy/hospital.env.example` | 只列容器需要的變數，連接埠與版本標籤**沒有預設值**。根目錄的 `.env.example` 留給日常開發，兩份各填各的 |
| 正式環境拒絕 `lab` | 後端啟動檢查 | `DEPLOYMENT_ENV=production` 時 `LLM_PROVIDER=lab` 直接拒絕啟動（DEP-40） |
| 盤點腳本 | `check:egress`、`check:container`、`check:offline` | `check:egress` 範圍改為映像檔內容、compose 與 AI 閘道；**新增 `check:container`**，把部署規範「compose 不准怎麼寫」逐條變成檢查（0922 那個掛整顆 `C:\` 的 `-v` 就是它要擋的）；`check:offline` 沒刪，改成只留容器裡照樣成立的盤點項 |
| 驗收 | `verify:iteration11` | 靜態檢查；`--live` 對 Docker 實測 `down -v` 之後資料還在、繫結掛載只有兩個、正式環境拒絕 `lab` |

**實測抓到兩個只有在容器裡才會現形的缺陷**：`db:update` 以一次性容器執行時問的是自己的 `127.0.0.1`， **服務開著也照樣更新**——改以 `UPDATE_PROBE_URL` 問 `api` 那個容器；還原腳本讀 `src/`，映像檔原本沒帶。開發機上從 GitHub 全新 clone、全新資料卷、只用 Git 與 Docker 從零部署，更新與回退各走一次，紀錄在《[部署演練紀錄](../notes/deployment-drills.md)》第 8 節，步驟在部署手冊《[從零部署本系統之一：容器路線的原冊](../deployment/ref-fresh-install-detail.md)》。

**Schema 變更**：無。

### 迭代 12：外殼 App 獨立 repo 與整合（0927）

依《實作規格書》4.10。外殼以 `git subtree split` 搬到私人 repo `hd-kiosk-shell`（保留歷史），本 repo 刪除 `apps/kiosk-shell/`， **不留兩份**。兩邊只靠《[病人端外殼 App 契約](../reference/kiosk-shell-contract.md)》對齊，契約定為第 1 版。

| 工作項 | 位置 | 做法重點 |
|---|---|---|
| 契約 | `packages/shared/src/kiosk-shell.ts` | 契約版本、最低可用外殼版本、JS 介面（`window.HdKioskShell`）、狀態推算 |
| 後端 | `GET /api/device/shell-contract`（不需驗證）、前景回報 | 前景回報多收外殼版本與契約版本，**只帶一半回 400**；版本變了才寫稽核「平板程式版本變更」；`KIOSK_SHELL_MIN_VERSION` 設定 |
| 護理端 | 裝置管理 | 「外殼版本」欄：版本正常／外殼過舊／版本不相容／未回報版本 |
| 病人端與靜態服務 | `patient-web` | **改走 HTTPS 並與後端同一個來源**：同一個埠接 HTTPS 與 HTTP（HTTP 只留 `/shell/` 下載頁），`/api/` 轉送給 `api`。外殼只信任院內 CA、只准 HTTPS，而 HTTPS 頁面不准呼叫 HTTP 的後端 |
| 建置 | `services/shell-builder/` | 映像檔建置時從主機上的 clone 取外殼原始碼（`additional_contexts`）並預先下載相依；**執行時 `network_mode: none`**——掛著私鑰的時候沒有網路。首次產生 CA、伺服器憑證、簽章金鑰並存入金鑰資料卷；`keys-backup`／`keys-verify`／`keys-restore` 落實 DEP-35 |
| 版本釘選 | `services/shell-builder/shell.pin` | 本系統的哪一版配哪一版外殼，跟著本系統的 tag 走 |

**外殼回報「是否釘選」，網頁把它併進前景判定。** 解開螢幕固定之後 App 常常還停在前景，只看畫面可不可見會誤報成「固定中」。 **迭代 10 的外殼其實建不起來**（少了根目錄的 Gradle 設定與啟動圖示、`res/raw/` 有不合法的資源名稱）——迭代 10 沒有編譯環境，這次讓 `shell-builder` 建置時逐一核對才發現，已在外殼 `v0.2.0` 修正。

**Schema 變更**：`devices` 加 `shell_version`、`shell_contract_version`（只做加法）。開發手機上的實機驗收（安裝、釘住、版本不合的提示列）待做。

### 迭代 13：AI 閘道（0927）

依《實作規格書》4.11。`services/ai-gateway`：FastAPI ＋ LangChain，`config.yaml` ＋ `llm_factory`（實驗室規範的寫法）， `provider` 可選 `ollama`（ChatOllama）或 `openai`（ChatOpenAI）。

- **對後端只有 `/v1/chat/completions`、`/v1/models`、`/health` 三個端點**，沒有任何管理模型的端點，也關掉自動產生的說明頁
- **`config.yaml` 改檔即生效，改壞了不沿用舊設定**：每個請求比對檔案修改時間；改壞時回「設定有誤」、`/health` 不通過，後端健康檢查跟著不通過，AI 總開關開不起來。院內範本因此可以把位址與模型留空（等 Q-07），閘道照樣起得來，只是明確說出還缺什麼
- **`/v1/models` 會去探推論端點**（只讀清單）。只照抄設定檔的話，SSH 轉送斷了或模型被移走時健康檢查照樣通過
- 映像檔：套件連間接相依全部鎖版本、**明寫關閉 LangSmith 追蹤**（它一開就把呼叫內容送往院外）、裝 `curl`（規範要求容器內以 `curl` 確認連線）、一般使用者執行、建置最後一步跑自我測試（內建假推論端點，不需要網路）
- 後端只改一處：`HttpLlmProvider` 的 `LLM_MODEL_ID` 改為可留空，模型只由閘道決定——否則「只改 `config.yaml` 就換得了模型」做不到

驗收 `verify:iteration13`（靜態、`--secrets` 逐字比對實驗室連線資訊、`--live` compose 實測）與 `verify:iteration13:api`（暫存資料庫＋閘道容器＋假推論端點）本機全部通過； **實驗室上的真模型實測待連線**（部署手冊《AI 閘道》，實驗室的位址、帳號一律不進 repo，DEP-42）。**Schema 變更**：無。

### 迭代 14：介面極簡重設計（0927）

依《實作規格書》4.12 與改版後的《[介面設計基準](../notes/uiux-design-baseline.md)》（極簡四條）。**先改基準、再動畫面。**

**病人端**：首頁只剩基本資訊、輪播、緊急回報三區，**不再顯示姓名與病歷號**；透析前問卷、心情問卷、衛教依療程時點**自動全螢幕出現一次**，一題一頁、不捲動（衛教內文以欄分頁）。舊的四個畫面元件刪除，換成 `tasks/` 底下四個一題一頁的版本。心情與衛教的時點是新的營運參數（預設綁定後 120、180 分鐘）。

**護理端簡易版**（`apps/nurse-pwa/src/simple/`），每次登入的預設：床位圖加病人、護理師、平板、輪播內容四個框。九項任務每項一個動作，拖曳與點選兩種做法都有、也能用鍵盤；可逆的動作做完出現 8 秒復原列，**不可逆的下機與結案改成延後 8 秒才送**，期間可改處理結果或取消。「接緊急通報」不提供復原——確認時間是事實。**專業版不動**，只多一顆切回簡易版的按鈕。

**最重要的一條結構性決定：簡易版只呼叫專業版原有的端點。** 兩邊寫出的稽核軌跡與結構化欄位因此不可能不同； `verify:iteration14` 會擋下簡易版呼叫清單外的端點。專業版本來就沒有的動作才加端點，而且只做加法： `PUT /beds`、`POST /devices/:id/bed`（目的床有平板就對調）、`PUT /carousel/items/:id/targets`、`POST /help-requests/:id/outcome`（結案後 60 分鐘內補改處理結果）。

**Schema 做了加法**，原本寫「原則上無」：系統裡根本沒有「床」——病人綁的是平板，班表的床號只是一串字。新增 `beds`、`carousel_item_targets`、`devices.bed_no`；遷移 `iteration14_beds`。

資源一律自帶：Lucide 圖示由 `scripts/sync-icons.mjs` 依登記表產生兩端的 `icon-data.ts`（**一個圖示一件事**，登記在基準 4.6）； Noto Sans TC 以 `scripts/subset-font.py` 做成約 1.6MB 的子集。新增相依 dnd-kit。

**規格沒寫、實作時才看得出來的限制**：「班表」導覽版位關閉時（首波預設）簡易版沒有護理師框——關閉的功能就是不存在，不因換了畫面就繞過去；有病人正在治療的床，床位清單拿不掉；拖病人上床時若當天沒有排班，自動建立的那一筆用「12 點前早班、17 點前午班、之後晚班」判斷時段（暫代值，Q-34）。

開發機在 1280×800、800×1280 截圖通過「不出現捲軸」；0930 平板確定 10 吋，這兩個尺寸即 10 吋平板的 CSS 尺寸（14.5）；**型號未定（Q-33）**，實機待做。第三者操作錄影與部署一輪待做。

### 迭代 14.1～14.5：實際操作後的修正（0928～0930）

五次都不是新的範圍，逐項紀錄在 `docs/notes/` 的五份修正紀錄。

| 迭代 | 事項 | 改了什麼 |
|---|---|---|
| 14.1 | **後端的「今天」是 UTC 日期** | 台北 00:00～08:00 即時總覽與簡易版床位圖停在前一天。`todayScheduledDate()` 改以主機時區的日界線為準（DEP-15 已保證主機是 Asia/Taipei） |
| 14.1 | 模擬 MDM 的狀態只在記憶體 | 見 5.6：啟動時交回納管狀態；開發環境自動納管 seed 的平板 |
| 14.1 | 每台平板要手打主機位址、序號、金鑰 | 裝置管理註冊成功時畫出**佈建 QR code**（`qrcode-generator`，瀏覽器裡自己畫）；外殼 `v0.3.0` 可掃描。**契約不加版號**：QR code 是既有載入網址，新舊外殼兩個方向都相容，加版號只會讓所有 0.2.0 被標成「版本不相容」 |
| 14.1 | 尚未佈建的平板看不出來 | 登記圖示 `wrench`，床位格與平板框都畫出來 |
| 14.2 | 簡易版的表單與清單被切掉 | 表單超出畫面就往上或往左長（`useStayOnScreen`）；右側框每頁幾格依框的實際大小算 |
| 14.2 | 誤下機之後排不回床上 | 加法端點 `POST /treatment-sessions/:id/reopen`：只限今天、寫稽核，沿用同一筆療程 |
| 14.2 | 簡易版不知道怎麼新增衛教；停用平板蓋住平板框 | 輪播內容框多一格「＋」；停用的平板回平板清單（排在後面、帶鎖頭） |
| 14.2 | 求助類別被切掉 | 依畫面大小分頁、每格同高；新開關 `HELP_NON_CLINICAL_GROUP`（見 5.8） |
| 14.3 | **斷線只有常駐總覽螢幕看得到** | `connection-status.tsx`：整個畫面閃爍紅框（不吃點擊）＋紅底白字橫幅，分「連線中斷／這台電腦沒有網路／登入已失效」。看得到病人的帳號沿用即時串流，**失敗過一次才算**（剛開頁面不誤報）；沒有串流的帳號每 15 秒探 `GET /api/health`、逾時 8 秒。專業版掛在主框架，與求助橫幅一起黏在上緣；簡易版獨占一列，整頁仍不捲動 |
| 14.3 | **病人端請求沒有逾時上限** | 主機斷電時請求不會出錯，只會一直等。`device.ts` 的 `deviceFetch`：16 個請求一律 8 秒逾時，最慢約 11 秒改成「請按床邊呼叫鈴」。不用 `AbortSignal.timeout()`——外殼支援到 Android 5，舊版 WebView 沒有它 |
| 14.4 | **大量求助湧入時，專業版求助橫幅蓋掉整個畫面** | 橫幅從迭代 2 起黏在上緣、一則一條、沒有上限，別處接起來的也不消失。`App.tsx` 的 `HelpRequestAlerts`：最多 `MAX_ALERT_TOASTS`（3）條，其餘收成一列「還有 N 則求助」＋「全部查看」；緊急的排前面，收掉的有緊急時那一列用警示色。快照裡狀態已不是待處理的不畫，**快照裡找不到的留著**（快照可能比求助事件舊）。不用「限制高度加捲軸」：藏在捲軸後面等於看不到 |
| 14.5 | **醫師說透析室很暗，病人端改白底** | 只動 `design-tokens.css`：底層改白色與淺灰，四種語意色換成深色系，白底上 22 組搭配全數過 7:1（最低 7.21:1）。連帶兩處：輪播自己加底色（沒有底色時夜間 `brightness` 只調暗了字）；`:active` 由調亮改成變暗。`check:ui:design` 搭配清單補 line on surface-2 |
| 14.5 | **平板確定 10 吋** | 外殼全螢幕後，10 吋 Android 平板不論面板解析度 CSS 短邊都是 800。字級、選項圖示、邊距由 `vw` 改為 `vmin`（係數 × 8 ＝ 上限）：直放時不再每一級掉到下限；橫式數值與下限不變。`--dock-h` 仍依 `vh` |

14.3 的起因值得記下：院內主機的 Docker Desktop 從 Microsoft Store 安裝，可能自己更新、自己重新啟動；主機電源也不穩。 **那一刻護理端畫面停在最後一刻的資料，看起來一切正常**——而系統依 FR-S07 不准院外推播，主動通知誰都做不到，只能讓每一個畫面都看得出來。斷線示警是「專業版不動」（FR-N14）的第一個例外，出自使用者 0929 的指示；14.4 的求助橫幅上限是第二個，同日使用者回報後指示，同樣只改一個元件。

**同日另補一處後端**：備份另寫同名 `.sha256`（見 5.11）。

每一次都有自己的驗收腳本（`verify:iteration14-1`、`14-2`、`14-3`、`14-4`、`14-5`，前兩個另有 `:api`），並確認既有腳本全綠。 **14.5 在開發機實際看過**：合成平板綁定後，以無頭瀏覽器精確開 1280×800 與 800×1280（開發機螢幕只有 752 高，縮視窗做不出 800 高）；暗室裡看白底與 10 吋實機待做。 **14.3、14.4 還沒有在瀏覽器實際看過**（做變更的那個 clone 沒有資料庫），停掉後端、暫停後端模擬斷電、拔網路線、讓登入失效，以及一次送出九則求助，要在手動測試環境走一次。

### 迭代 15：院方 API 介接與自動化（1005）

機制見 5.21。驗收 `verify:iteration15`（7 步，不需後端）、`verify:iteration15:api`（12 步，要模擬院方 API）全綠；既有腳本兩處自身缺陷更正（迭代 4 的檔案路徑、迭代 2 的 UTC 日期），迭代 14 的端點白名單加兩支。 **模擬部署一輪與院方 API 的探測待做**（實作規格書 4.13 驗收現況、4.19）。


| 要知道的 | 在哪裡 |
|---|---|
| 抓取、解析、同步 | `apps/api/src/modules/hospital-sync/`：`hospital-api.format.ts`（純解析，探測工具共用）、`hospital-api.client.ts`（30 秒逾時、重試 3 次）、`hospital-api.adapter.ts`（`ClinicalDataSourcePort` 第三個實作）、`hospital-sync.service.ts`（排程與同步） |
| 與護理師拖曳同一條路徑 | 同步呼叫 `ScheduleService.create`、`BindingService.create`、`DevicesService.setBed`、`ClinicalDataImportService.import`，操作者是登入不了的系統帳號 `SYSTEM-HOSPITAL-SYNC`；`AuditService.recordByNurse` 認得它，稽核記成 `HOSPITAL_SYNC`／「院方資料同步」 |
| 護理師的更正優先 | `treatment_sessions.nurse_modified_at`（改狀態）與 `bed_nurse_modified_at`（換床）。兩支服務在操作者不是同步帳號時寫入 |
| 模擬院方 API、探測工具 | `apps/api/src/hospital-api-sim.ts`（`npm run dev:hospital-sim`；compose 的 `simulation` 設定檔）、`apps/api/src/hospital-api-probe.ts`（`npm run probe:hospital-api`） |
| 正式環境的兩道防線 | 啟動時：位址主機是 `hospital-api-sim` 就拒絕（`assertHospitalApiAllowed`）；抓取時：回應帶 `x-hd-simulated` 就整次作廢。模擬部署以 `HD_SIMULATION_DEPLOYMENT=yes` 明示 |
| 推送 | 護理端串流多一種事件 `HOSPITAL_SYNC`；平板 `GET /device/stream`（`DeviceEventsService`，事件不帶數值） |
| 開發機怎麼開 | `.env` 加 `HOSPITAL_API_BASE_URL=http://localhost:8090/dialysislist.php`，先 `npm run dev:hospital-sim` 再 `npm run dev:api`。不加就跟以前一樣，簡易版照人工流程 |

### 迭代 16：病人端「本次透析」面板與跑馬燈（1005）

三層輪播拿掉，病人端首頁中間改成面板、底部一條跑馬燈（機制見 5.19 末段）。驗收 `verify:iteration16`（7 步）與 `verify:iteration16:api`（8 步）全綠，五支既有腳本依實作規格書 1.1 第二次刻意改動（`verify:iteration6`、`8`、`14`、`14:api`、`14-5`），斷言沒有放寬。開發機 1280×800 與 800×1280 截圖不捲動；**跑馬燈的速度要請長者看過**（驗收第 10 條），開關因此預設關閉。


| 要知道的 | 在哪裡 |
|---|---|
| 病人端首頁的資料 | `apps/api/src/modules/patient-home/`：`patient-home.service.ts`（面板、跑馬燈、行為參數、問卷到期；夜間判定也搬到這裡）、`device-home.controller.ts`（`GET /device/home`、`POST /device/marquee/plays`） |
| 護理端的內容管理 | `modules/carousel/` 只剩上下架、播放範圍、播放統計；路徑仍是 `/carousel`，稽核動作名稱不變 |
| 畫面 | `patient-pwa/src/TodayPanel.tsx`、`LineChart.tsx`、`Marquee.tsx`；`CarouselScreen.tsx` 已刪。樣式在 `styles.css` 第 5 節，語彙 `--c-chart-line`、`--t-marquee`、`--t-display`（原 `--t-carousel`） |
| 驗收 | `verify:iteration16`（不需後端）、`verify:iteration16:api`（要模擬院方 API，與迭代 15 相同的前提）；`check:ui:design` 多一組「面板不做判讀」 |
| 開發機看畫面 | 照迭代 15 開模擬院方 API 與後端，配一台開著的病人端給進行中的模擬病人；跑馬燈要另外開開關、上架內容 |
| 順手更正 | 營運參數的修改端點原本寫死 1～1000，0 存不進去（夜間 0 時、床號格式 0、開頭靜止 0 秒），上限 1800 的閒置門檻也到不了；改成只擋非負整數，範圍由服務依定義表檢查 |

### 迭代 22：遊戲化之三——麻將連連看、狀態評估彙整、社工與醫師（1011）

細節在實作規格書 4.22（含開發端的判斷），牌面的來源在病人端 `assets/mahjong-tiles/SOURCE.md`。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 同一支計算 | `@hd/shared` 的 `mahjong.ts`：`findMahjongPath`（最多轉兩個彎、可走外圍一圈）、`dealMahjongBoard`（以這一桌的編號為種子的 mulberry32；有連線規則時「倒著排」保證有解，排不出來就每一對左右相鄰）、`reshuffleMahjongBoard`、`applyMahjongAction`（開桌、消一對、點錯、提示；完成時悄悄調級數）。**平板與後端都跑它**，與花園同一個存檔做法（`game_saves` 第二款、`lastSeq + 1`、衝突用伺服器那一份） |
| 今日牌局 | 種子只看日期與班別（`mahjongDailyKey`），由後端依當下這一次療程決定、平板不傳；人數句 `MahjongService.dailyPeers` 用迭代 21 的 `peerCountSentenceAllowed`，湊不到改這星期，取消的療程不算 |
| 操作紀錄 | `game_events` 加十二欄（第幾桌、今日牌局、兩張牌、牌碼、找到一對的毫秒、兩次點的位置、是不是提示的那一對、完成、重排、級數）。時間與點的位置由平板量（`MahjongGame` 的 `mark`、`tapOffset`），後端只夾範圍。**「狀態評估彙整」開關不管寫入** |
| 狀態評估彙整 | `@hd/shared` 的 `patient-detail.ts`：`mahjongTableRecords`（依桌整理）、`evaluateMahjongTrends`（固定算式，版本 `GAME-TREND-v1`）、`GAME_TREND_FORBIDDEN_WORDS`（驗收逐句比對）。**讀的時候才算，不建表**；七個門檻是營運參數 `GAME_TREND_*` |
| 角色與權限 | `SOCIAL_WORKER`、`PHYSICIAN` 進 `READ_ONLY_ROLES`（全域守衛預設全擋）；新權限 `PATIENT_DETAIL_READ`（護理師以上也有）。`modules/patient-detail/` 三支 GET，整支 `@AllowReadOnlyRoles()`＋`@RequireNavItem(PATIENT_DETAIL)`，每一次調閱寫 `PATIENT_DETAIL_VIEWED`／`GAME_TREND_VIEWED` |
| 要開關的頁 | 導覽定義多一欄 `anyFeatureFlags`：`NavigationService.flagsAllow` 在導覽、版位清單、`isAvailable`（端點守衛）都看它——相關開關都關著時這一頁跟版位「關閉」一樣。NavigationModule 因此匯入 FeatureFlagsModule |
| 病人端 | `gamification` 多 `mahjong`、`mahjongPeers`；`mahjong-sync.ts`（與 `garden-sync.ts` 同一套，兩款共用 IndexedDB 的 `pendingGameEvents`，依 `gameCode` 分開送）；`MahjongGame`（牌以 `<img>` 畫、容器查詢單位算牌的大小、0.3 秒淡出與連線只在沒開減少動態效果時畫）；`ResumeGameTask` 記得被打斷的是哪一款 |
| 牌面 | `scripts/mahjong-tiles.mjs`：從釘住 commit 的來源目錄取 34 張，只留六種元素與白名單屬性、展開 `<use>`、偏紅的顏色改 `#5a3c14`、白板另畫；輸出到 `apps/patient-pwa/src/assets/mahjong-tiles/`（Vite 打包進離線快取） |
| 小花園 | `NutrientKind` 多 `GAME`：這一次療程完成過至少一桌（`GardenRepository.nutrientsDone`）；舊快照照樣驗得過 |
| 檢查腳本 | `check:egress` 的 W3C 命名空間例外原本結尾多一條斜線、從來沒對上；牌面的 SVG 檔第一次帶 `xmlns` 才發現，已修 |
| Schema | 遷移 `20261013090000_iteration22_mahjong_trends`：只加可為空的欄位與一個索引；`check:migration` 無發現 |
| 改了的驗收 | `verify:iteration9:api`（選單不含要開關的頁）、`verify:iteration20`、`20:api`、`21`（遊戲化的開關從 6 個變 8 個），見實作規格書 1.1 第十五次 |
| 驗收 | `verify:iteration22`（12 步，不需後端；每一級一千次發牌加窮舉、一千桌亂玩、兩百次刻意卡住的重排）、`verify:iteration22:api`（8 步；社工與醫師打寫入端點與其他頁全 403；30 桌合成紀錄驗彙整的用字） |

### 迭代 23：遊戲化之四——老台灣記憶相簿（1011，三次子迭代）

細節在實作規格書 4.23（含開發端的判斷）與《[迭代 23 的三次子迭代](../notes/iteration-23-split.md)》；內容在子文件《[透析中的遊戲化之三](../notes/dialysis-gamification-album.md)》。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 圖卡的圖 | `scripts/album-art/`：一張一支函式、白名單元素與屬性、色票避開紅色，`npm run album:art` 寫進 `apps/patient-pwa/src/assets/album/<代號>.svg`（23.1、23.2） |
| 圖卡是資料 | `AlbumService.onApplicationBootstrap` 把 `ALBUM_SEED_CARDS` 裡資料表還沒有的代號寫進去（第 1 版），已經有的不碰；之後一律讀資料表。改字＝`addVersion`（整份複製成新的一版，同一個交易），下架是 `active = false`，沒有刪除 |
| 同一支計算 | `@hd/shared` 的 `album.ts` 下半段：`pickAlbumRound`（出卡順序四條、沒有亂數）、`applyAlbumStep`（看完一張；第一張那一步開這一次）、`validateAlbumSnapshot`（白名單、上限 16 KB）、`albumCardLookup`（上架中的＋這一次的幾張） |
| 存檔與作答 | 存檔沿用 `game_saves`（`ALBUM`）；序號與 clientId 在 `album_responses`（不寫 `game_events`）。平板 `album-sync.ts` 與麻將同一套（共用 IndexedDB 的 `pendingGameEvents`）；`DeviceAlbumState` 帶上架中的圖卡、這一次的幾張（`roundCards`，下架了也給）與伺服器排好的下一次（`nextRound`） |
| 共同記憶 | `AlbumRepository.peerCounts`：同一班（依療程的日期與班別、取消的不算）看過這一張的其他病人與其中說有的；`peerCountSentenceAllowed` 照迭代 21 的門檻，湊不到改這星期。**不讀 `sticker_someone`**（驗收腳本搜一次） |
| 開關 | `FeatureFlagsService` 多 `albumFacts`（`AlbumRepository.activeCounts`）：上架中不到 60 張或有主題沒有時開啟條件不成立；`anyFeatureFlags`（病人詳細資訊）多 `ALBUM` |
| 護理端 | `patient-detail` 多一支 `GET patients/:id/album`（`ALBUM_TOPICS_VIEWED`）；`content/album-cards` 兩支（`CONTENT_MANAGE`＋開關）；`SystemContentPanel` 的 `AlbumCardBlock`／`AlbumEditForm` |
| 小花園 | 「遊戲的養分」多一個來源：`album_responses.round_completed`（`GardenRepository.nutrientsDone` 的 `games + album`） |
| 字型 | `scripts/subset-font.py` 重跑（「粿」「尪」進子集），並加 `SKIP_FILES` 略過 `zh-tw-data.ts`（約 5,900 個簡體字，掃進來會多五百多 KB）；子集仍是 1.6 MB |
| Schema | 遷移 `20261014090000_iteration23_memory_album`：四張新表；`check:migration` 無發現 |
| 改了的驗收 | `verify:iteration20`、`20:api`、`21`、`22`（第 9 個開關、遊戲圖示、養分），見實作規格書 1.1 第十六次 |
| 驗收 | `verify:iteration23-1`、`23-2`（內容與圖）、`verify:iteration23`（12 步，不需後端；出卡順序實際跑）、`verify:iteration23:api`（8 步；共同記憶的門檻以七位合成病人實際湊） |

### 迭代 21：遊戲化之二——透析小花園、送花、匿名彙總（1010）

細節在實作規格書 4.21（含開發端的判斷），花的清單在《透析中的遊戲化之二：小花園的植物》。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 三個開關 | `GARDEN`、`FLOWER_GIFTS`、`PEER_INTERACTION`（同一分組，共六個）。**送花跟著小花園**：`FeatureFlagsService.cascade` 在切小花園之後跟著切送花，連動那一次照樣寫稽核；送花的 `judge` 要小花園開著。開關守衛 `@RequireFeatureFlag` 改成可以列好幾個、全部開著才放行（共同花園兩支要兩個都開） |
| 同一支計算 | `@hd/shared` 的 `garden.ts`：`applyGardenAction`（種、澆水、養分、送、種到大家的花園）、`advanceGarden`（依第幾次療程長大，不倒退）、`pickFlower`（植物編號決定種出什麼花）、快照驗證與升級、共同花園的格數（`nextSharedGardenTotal`、`splitSharedGarden`）、最低人數門檻（`peerCountSentenceAllowed`，迭代 22、23 用）。**平板與後端都跑它**，結果一樣 |
| 存檔與序號 | `game_saves` 每位病人每款一列 JSON（格式版本欄、16 KB，讀寫都驗，不對就 422）；每一步寫 `game_events`（`clientId` 去重、`seq` 連續）。後端只收 `lastSeq + 1`，接不上回 `conflict` 與伺服器那一份。第幾次療程由 `GardenRepository.sessionOrdinal` 依療程算、養分由 `nutrientsDone` 看這次療程有沒有那幾筆紀錄 |
| 病人端 | `GET /device/home` 的 `gamification` 多 `garden`、`flowerGifts`、`sharedGarden`，`behaviour` 多 `gameIdleThresholdSeconds`；`garden-sync.ts` 先寫本機（IndexedDB 升到第 2 版，多 `pendingGameEvents`）再送、送的時候序列化、5xx 留著再送、4xx 丟掉重取；綁定一成立就先取一次花園（之後斷線照樣能玩）；綁定失效時補送再清掉。新畫面 `GamesMenu`、`GardenGame`、`ResumeGameTask`、`GardenBoard`；`TaskFrame` 多 `tools`、`prevLabel`、`nextLabel`（都是選填） |
| 插畫 | `@hd/shared` 的 `garden-art.ts` 由參數算出向量圖（12 種花五個階段、只有花、種子包、空地、24 張背景），只有 path、circle、ellipse、rect；兩端的 `GardenArt` 逐一建 React 元素，不經 innerHTML。`allGardenPictures()` 給驗收腳本與總覽圖用 |
| 後端 | `modules/garden/`：平板六支（點開、送幾步、送花、共同花園的讀與種、圖鑑）、護理端兩支（今天的花瓶、病人送過的花），**八支都掛開關**；送花後 `RealtimeStateService.publishFlowerGift` 推 `FLOWER_GIFT`，總覽螢幕收到就重取。共同花園的列第一朵種下時才建；跨月歸檔在下一次讀寫時補做；同一格同時種靠唯一鍵（P2002 → `PLOT_TAKEN`） |
| 「謝謝你的花」 | 走迭代 20 的回覆：`NurseReplySource.FLOWER_GIFT`、回覆代號 `TEXT_THANKS_FLOWER`；`NURSE_REPLY_CODES_BY_SOURCE` 決定每種來源能回哪幾種（心情問卷照舊七種） |
| 圖示產生器 | `scripts/sync-icons.mjs` 的屬性正規式原本漏掉帶數字的名稱（`x1`、`y2`），`<line>` 畫不出來；改了之後護理端 `badge-alert`、`user-plus`、`unlink` 補回原本少掉的線 |
| Schema | 六張表（遷移 `20261012120000_iteration21_garden_gifts_shared`），規格書列的 `garden_plants` 沒建（植物只在快照裡）；`check:migration` 無發現 |
| 改了的驗收 | `verify:iteration14`（首頁可點的多一個遊戲圖示）、`verify:iteration20`、`verify:iteration20:api`（遊戲化的開關從 3 個變 6 個），見實作規格書 1.1 第十四次 |
| 驗收 | `verify:iteration21`（12 步，不需後端；成長、快照、格數、插畫顏色實際跑一次）、`verify:iteration21:api`（10 步，十三條驗收標準逐條；上個月的共同花園以資料庫直接寫入模擬，結束時拿掉） |

### 迭代 20：遊戲化之一——平板現有功能的遊戲化（1010）

細節在實作規格書 4.20（含開發端的判斷）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 三個開關 | `GAMIFY_EXISTING`（**預設開**，現有功能的小幅遊戲化）、`PEER_TIPS`、`NURSE_REPLIES`，新分組 `GAMIFICATION`；遊戲化其餘六個隨迭代 21～23 才加（DEP-34）。`judge` 三個都是「隨時可以開」 |
| 共用定義 | `@hd/shared` 的 `gamification.ts`：那一句（`GAMIFY_TASK_THANKS`，只依任務種類）、小本子的算式（`notebookLitTopics`，連對兩題亮起、亮了不熄）、預設小撇步、貼圖與預設回覆、署名與字數上限 |
| 病人端怎麼知道開關 | `GET /device/home` 多一塊 `gamification`（`existing`、`peerTips`、這次透析開始之前寫的還沒看過的回覆）；快取的舊資料沒有這一塊就當全關。新畫面 `TaskComplete`、`NotebookTask`、`PeerTipTask`、`NurseReplyTask` 都包在 `TaskFrame`；測驗結果在開關開著時改成「一起看答案」（`EducationTask` 的 `gamify`） |
| 後端 | `modules/gamification/`：平板四支（小本子、小撇步選單與送出、回覆看過了）、護理端四支（回覆的讀與寫、預設小撇步的讀與寫），**八支都掛 `@RequireFeatureFlag`**；`GamificationRepository`。首次啟動寫 12 則預設小撇步（表裡有任何一列就不寫） |
| 跑馬燈的兩種新來源 | `item_kind` 加 `DID_YOU_KNOW`、`PEER_TIP`，`source` 加 `PATIENT_SELECTED`。「你知道嗎」走同一條背景工作（`didYouKnowPrompt` 只帶月份，經 AI 閘道）；病友小撇步由病人的選擇開一份待核准草稿，建立者是登入不了的系統帳號 `SYSTEM-PEER-TIP`（帳號清單看不到，與另外兩個系統帳號同列在 `PEOPLE_ONLY`）；同一則同時只有一份（`findOpenPeerTip`）。開關關著時那一類的草稿不出現、核准 404；首頁關掉「你知道嗎」就不送，病友小撇步不看開關 |
| 回覆 | 只回得了寫了字的那一份心情問卷、一份只回一次、沒有自由文字；平板只收**這次透析開始之前**寫的；護理端**沒有未讀數或待回覆清單的端點**，畫面在病人趨勢（`ReplyCell`） |
| 用字 | 新文字限在自帶字型的子集裡（Big5 常用字），「廔管」寫成「血管通路」；不想重跑 `subset-font.py` 就照這一條 |
| Schema | 三張表＋`carousel_items.peer_tip_preset_id`（遷移 `20261012090000_iteration20_gamification_existing`，`ADD COLUMN`、不重建表） |
| 改了的驗收 | 沒有改任何既有腳本（病人端 `App.tsx` 保留 `verify:iteration17-5` 認的那一行匯入） |
| 驗收 | `verify:iteration20`（10 步，不需後端；小本子的算式實際跑一次）、`verify:iteration20:api`（8 步，七條驗收標準逐條） |

### 迭代 19：管理儀表板、獎勵制度與對外揭露（1010）

細節在實作規格書 3.10 末段、4.17。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 資料分級 | 端點掛 `@DataLevel(L1／L2／L3／L3_SELF／L4)`（`common/decorators.ts`，同時開放給唯讀角色）；全域 `DataLevelGuard`（`common/guards/data-level.guard.ts`）排在 `NavItemGuard` 之後、`FeatureFlagGuard` 之前：依角色比對該級的權限碼（`performance:l1-read`、`l2-read`、`l3-read`、`reward:self`、`audit:read`），L3 另看 `PERF_INDIVIDUAL_L3` 與 `purpose`（關著 403 並寫 `PERFORMANCE_L3_QUERY_BLOCKED`）。「誰查了誰」由服務寫 `PERFORMANCE_L3_QUERIED` |
| 角色 | 醫院管理層只有 `performance:l1-read`；稽核角色多 L1～L3；護理師以上有 L1 與 `reward:self`；護理長多 `reward:manage` 與對外報表的產生、核准；最高權限帳號另有對外報表核准（暫代 Q-21）。導覽上不要求權限的項（班表）不再給唯讀角色 |
| 指標 | `@hd/shared` 的 `performance.ts`（`METRIC_DEFINITIONS` 九條、比對基準的狀態、對外報表的禁止欄位檢查）；計算是 `modules/performance/metric-calc.ts` 的純函式，儀表板、快照、對外報表共用；`compareWithBaseline` 只用全單位、沒被取代的基準，量的不是同一件事、樣本不到 5 都不相減 |
| 讀臨床資料 | `PerformanceRepository` 全部走唯讀連線、只 `select` 算數字要的欄位；**沒有任何一個方法寫臨床資料表**（`verify:iteration19` 掃） |
| 每日快照 | `MetricSnapshotTask`：啟動時與每小時補還沒記的日子（往回 60 天、今天不記），記了不改；`POST /performance/snapshots` 手動補 |
| 獎勵 | `rewards.service.ts`：事件來源四種（流程面），歸給做那件事的人；觀察期不寫 `reward_scores`；計分期結算時「獎勵計分」開著才寫；接受「這一筆不該算」後已結算的那位重算；**沒有總分、沒有排名**，個人層級的表依工作 ID 排 |
| 開關 | `FeatureFlagsService` 的 `NOT_YET_BUILT` 清空；`judgePerformance`：已結算的觀察期（兩項都要）、已公告的規則（個人層級另要）；書面同意寫在核准依據 |
| 候補 | `staffing.service.ts`：`evaluateLabourRules` 擋掉的另列；依相同技能標記、近 7 天時數、連續時數排 |
| 稽核原始列 | `GET /audit-logs` 宣告 L4，查完寫 `AUDIT_LOG_QUERIED`（用途選填、沒宣告記「未宣告用途」）；畫面先選用途才查 |
| 對外報表 | `external-reports.service.ts`：訖日最晚昨天、樣本少於 5 不存、`findForbiddenExternalText` 命中整份不產生、產生者不能核准、未核准取出 409 並寫稽核；CSV 不寫任何人的名字或工作 ID |
| 展示環境 | `apps/api/scripts/showcase.ts`（`npm run showcase`）：資料目錄底下另一個資料庫檔案、faker 產生 30 天、建立寫展示資料庫自己的稽核（`SHOWCASE_CREATED`），建立與銷毀另記 `showcase-ledger.log`；`SHOWCASE_MODE` 擋正式環境、院方 API、非模擬的模型，`ShowcaseGuard` 只開有那一筆稽核的資料庫；`GET /showcase`（公開）給護理端畫左下角的標記 |
| 畫面 | 只在專業版：`PerformancePage`、`RewardsPage`、`ExternalReportsPage`、`ShiftStaffingCards`（候補與技能標記）、`AuditPage` 的用途、`showcase-badge.tsx`。新的三頁不上主列：成效在選單，獎勵制度與對外報表預設關閉 |
| Schema | 十張表（遷移 `20261011150000_iteration19_performance_rewards_external`，只做加法）；規格書列的七張之外，對外報表的指標與每一格、技能標記各一張 |
| 改了的驗收 | 實作規格書 1.1 **第十三次**：`verify:iteration9:api` 的「首波關閉 3 項」改成比對共用定義的預設關閉 |
| 驗收 | `verify:iteration19`（7 步，不需後端；比對基準與中位數實際跑一次）、`verify:iteration19:api`（10 步，十條驗收標準逐條） |

### 迭代 18.1：書面確認閘門改放進系統管理、四條規則的建議門檻（1010）

使用者看過迭代 18 之後交代（《[迭代 18.1 修正紀錄](../notes/iteration-18-1-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 閘門的現況 | `rule_gate_changes` **最新一列**（只增不改；一列都沒有＝沒登記）。`RuleRepository.latestGateChange()`；`RulesService.gateState()` 改成 `async`，比對時 `if (!synthetic && !(await this.gateState()).open)` |
| 登記端點 | `PUT /api/rules/gate`（`system:configure`）；`updateGate` 擋沒文號、沒理由、文號超過 200 字（400）與狀態沒變（409），寫 `RULE_GATE_CHANGED`，清掉定時比對「一天記一筆」的記憶 |
| 畫面 | `SystemRulesPanel.tsx` 的 `GateForm`：只有 `SYSTEM_CONFIGURE` 看得到；`RuleGateState` 多 `changedByLabel`、`changedAt`、`changeReason`（叫 `reason` 會被 `check:ui` 當成列舉欄位） |
| 設定檔 | `configuration.ts` 不再讀 `HIGH_RISK_WRITTEN_CONFIRMATION`，`AppConfig` 少一欄；三份範本與 compose 拿掉；`RulesService.warnLegacyGateEnv` 只在還有值時提醒。`FeatureFlagsService` 不再注入 `APP_CONFIG`，開啟說明改由 `ruleFacts()` 讀 `latestGateChange` |
| 預設規則 | `DEFAULT_RULE_DEFINITIONS` 四條改門檻與備註（`LITERATURE_NOTE`）；`RulesService.upgradeDefaults()` 在 `seedDefaults()` 之後跑：沒有一版的門檻與備註跟種子一樣、也沒有 `ACTIVE` 版本，就 `createVersion(..., createdById: null)` 補一版，稽核沿用 `RULE_DEFAULTS_SEEDED` |
| 改了的驗收 | 實作規格書 1.1 **第十二次**：`verify:iteration18` 第 5 步只留「閘門沒開不比對」；`verify:iteration18:api` 改提示訊息 |
| 驗收 | `verify:iteration18-1`（5 步，不需後端）、`verify:iteration18-1:api`（6 步：一開始沒登記、權限、擋下的輸入、既有資料庫看得到新門檻、登記之後真實病人只缺生效中的版本、取消之後又擋下） |
| 沒有動的 | 權限、角色、功能開關、評估器、輸出的文字範本 |

### 迭代 18：規則引擎與三項高風險功能（1010）

細節在第 7 節與實作規格書 3.6 末段、4.16。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 評估器 | `modules/rules/evaluators.ts`：六種比對形態（`RuleKind`）的純函式，只引用 `@hd/shared` 與日期格式；**不碰資料庫、不碰模型**（`verify:iteration18` 逐檔檢查） |
| 服務 | `rules.service.ts`：挑版本（真實病人只用 `ACTIVE`，合成資料病人沒有就用最新草稿）、讀歷史（`RuleRepository` 走唯讀連線）、寫 `rule_evaluations` 與明細、檢視；`rules-sweep.task.ts` 每 3 分鐘一輪；同一版對同一筆資料（`subject_key`）只比一次 |
| 版本不可修改 | `updateUnusedDraft` 的條件 `evaluations: { none: {} }` 寫在同一個更新裡；生效時同一條規則的舊 `ACTIVE` 在同一個交易改 `RETIRED` |
| 範本把關 | `@hd/shared` 的 `validateRuleTemplate`、`RULE_CONCLUSION_WORDS`；劑量調整參考條文必填（`requiresProtocolExcerpt`） |
| 開關 | `ADEQUACY_PREDICTION` 新增（另要 `LAB_VALUE_FEATURES`）；`judgeRuleFeature` 只要求有規則版本 |
| 畫面 | 只在專業版：`rule-output.tsx`（`RulePendingCard`、`RulePatientCard`、`useRuleFeaturesOn`）、`OverviewPage`、`TrendsPage`、`SystemRulesPanel` |
| Schema | 六張表（遷移 `20261011090000_iteration18_rule_engine`，只做加法） |
| 改了的驗收 | 實作規格書 1.1 **第十一次**：`verify:iteration3`、`6` 的「條件不符擋下」改用 `REAL_PATIENT_DATA_TO_AI` |
| 驗收 | `verify:iteration18`（6 步）、`verify:iteration18:api`（9 步，十條驗收標準逐條；`-- --keep` 留下可看的資料） |

### 迭代 17.8：護理紀錄補上線前的缺口、緊急回報的圖示（1010）

院方的三項意見（《[迭代 17.8 修正紀錄](../notes/iteration-17-8-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 主列 | `NURSING_RECORDS` 預設改主列（7 項＝上限）；既有環境由遷移一次性改「從沒被改過」的那一列 |
| 格式 | 營運參數「護理紀錄格式」（`choices`：DART／SOAP）；`packages/shared/src/nursing.ts` 的 `NursingFieldKind` 決定每個欄位排進哪一段 |
| 預填與帶入 | `nursing-records/prefill.ts` 的 `composeEventSections`、`composeSelfReportSections`、`describeVital`（讀到 0 不帶）；`POST /nursing-records/:id/post-vitals` |
| 複製 | `NursingRecordsPage.tsx` 的 `copyToClipboard`：先 `navigator.clipboard`，院內 `http://<IP>` 不是安全來源，退回 `document.execCommand('copy')`；`POST /nursing-records/:id/copied` 只記範圍 |
| 圖示 | `scripts/icons-custom/` 十三個自畫的圖示，`sync-icons.mjs` 登記表第四欄 `'custom'` |
| Schema | `nursing_records.record_format`、新表 `nursing_record_sections`（遷移 `20261010090000_iteration17_8_nursing_record_format`） |
| 改了的驗收 | 實作規格書 1.1 **第十次**：`verify:iteration14`、`17-6` |
| 驗收 | `verify:iteration17-8`（6 步）、`verify:iteration17-8:api`（6 步） |

### 迭代 17.7：新增病人回到開關後面、平板管理、醫院格式的床號、衛教拖到平板（1007）

使用者一次交代四件事（《[迭代 17.7 修正紀錄](../notes/iteration-17-7-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 新增病人的開關 | `packages/shared/src/platform.ts` 的 `MANUAL_PATIENT_CREATE`（群組 `MANUAL_FALLBACK`，預設關閉）；開啟條件在 `feature-flags.service.ts` 的 `judge`。`POST /patients` **不加** `@RequireFeatureFlag`（驗收腳本與 seed 要用；3.7 的例外） |
| 專業版新增病人 | `pages/ConsolePage.tsx` 建立排班的下一列（`form[aria-label="新增病人"]`），`createPatient` 之後 `setPatientId`；**病人頁與 `PATIENTS` 識別碼沒有加回來** |
| 簡易版的「＋」 | `World.manualPatient`（開關且有 `PATIENT_MANAGE`）；`accepts` 的 `NEW_PATIENT` 與 `PatientTray` 的 `canCreate` 都只看它，不再看 `hospitalApi` |
| 平板管理 | `SystemPage.tsx` 分頁標籤與 `SystemTabletsCard.tsx` 卡片標題；分頁識別碼仍是 `tablets` |
| 開發床號 | `packages/shared/src/beds.ts` 的 `DEFAULT_BED_NOS`：A1～A9、B1～B8 去掉 4 號。只有 `prisma/seed.ts` 用；已建好的資料庫不會自己換 |
| 內容指定平板 | 新表 `carousel_item_device_targets`（遷移 `20261007180000_iteration17_7_device_targets`，只做加法）；`CarouselItemRepository.replaceTargets(id, bedNos, deviceIds, actor)`、`listPlayable(now, bedNo, deviceId)`（兩張表都沒列＝全部床位，床號或平板對得上就播）；`approve` 與 `setTargets` 多收 `deviceIds`，回應多 `targetDevices` |
| 簡易版放得上哪裡 | `simple/model.ts` 的 `tabletTakesContent`：有病人配著（`activeBinding`）或有床號（`tabletBed`）；`actions.tsx` 的 `pushContent`／`approveDraft` 收 `DeviceSummary`，送 `deviceIds` |
| 播放範圍的寫法 | `@hd/shared` 的 `describeCarouselScope(bedNos, serials)`：簡易版內容卡、專業版公告與院內衛教頁、`CarouselService` 的稽核紀錄共用 |
| 改了的驗收 | 實作規格書 1.1 **第九次**：`14` 的兩端同一支清單把 `createPatient` 加回去；`14-2`、`17` 的草稿放置條件改成 `tabletTakesContent`、核准帶 `deviceIds`；`15` 的新增病人看開關；`17-1`、`17-6` 的分頁名稱與專業版新增病人 |
| 驗收 | `verify:iteration17-7`（5 步，不需後端）；`3:api`、`4:api`、`9:api`、`14:api`、`17:api` 對著開發機的後端通過；`demo:patient` 上以端點與無頭 Chrome 看過沒有床號的平板收得到指定給它的內容 |
| 沒有動的 | 權限、圖示登記、稽核動作種類、路由數 |

### 迭代 17.6：公告草稿換則、新增裝置、拿掉病人頁、排班頁的病人順序（1007）

使用者一次交代五件護理端畫面的調整（《[迭代 17.6 修正紀錄](../notes/iteration-17-6-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 草稿換則 | `simple/Trays.tsx` 的 `ContentTray`：`drafts = [...pending, ...generating]`、`draftIndex`，不只一則時 `.draft-pager`（`workbench.css`）；「＋」改用 `Tray` 的 `tool`（框左欄），不再是 `usePaged` 的 `lead` |
| 新增裝置 | 導覽名稱在 `packages/shared/src/navigation.ts`（識別碼仍是 `DEVICES`、路徑 `/devices`）；`pages/DevicesPage.tsx` 只呼叫 `registerDevice`、`listDevices`，「目前有效綁定」與平板清單的操作欄拿掉 |
| 解除佈建 | `pages/SystemTabletsCard.tsx` 列出全部平板（不只佈建好的）：`unenroll` 要確認、`enroll` 給解除佈建的；端點與權限（`DEVICE_MANAGE`）不變 |
| 病人頁拿掉 | `NavItemKey.PATIENTS`、`App.tsx` 的對應、`pages/PatientsPage.tsx` 都拿掉；資料表 `nav_placement_settings` 舊環境留下的那一列不刪（`NavigationService.reload` 略過認不得的識別碼）。`GET /patients`、`POST /patients` 照留 |
| 排班頁的病人順序 | `pages/ConsolePage.tsx` 呼叫 `simple/model.ts` 的 `trayOrder({ sessions }, patients)`（參數改成 `Pick<World, 'sessions'>`）；「重新整理」呼叫 `api.runHospitalSync()` 再 `load()`，只在 `hospitalSync.configured` 時畫 |
| 改了的驗收 | 實作規格書 1.1 **第八次**：`verify:iteration9:api` 主列不再寫死 7 項；`14` 的兩端同一支清單拿掉 `createPatient`；`14-2` 說明文字；`15` 的檔案清單；`17` 的「一次只放一張」；`17-1` 病人頁已刪除 |
| 驗收 | `verify:iteration17-6`（6 步，不需後端）；`9:api`、`14:api` 對著開發機的後端通過 |
| 沒有動的 | 資料表、端點、權限、圖示登記 |

### 迭代 17.5：透析一律開始後四小時結束（1007）

使用者決定 17.4 截圖時發現的既有問題統一用開始後四小時——本透析中心透析一律四小時，是院方硬性規定；同日追加**不管院方資料有沒有預計結束時間都是四小時**，專業版也全面套用（《[迭代 17.5 修正紀錄](../notes/iteration-17-5-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 四小時寫在哪 | `@hd/shared` 的 `DIALYSIS_SESSION_MINUTES = 240`、`plannedDialysisEndMs(startedAtMs)`（**只收開始時間**）、`dialysisProgress(startedAtMs, nowMs)`（`hospital-api.ts`） |
| 用到的地方 | 病人端 `App.tsx` 的 `endsAt`、`TodayPanel.tsx` 的 `plannedEnd`（原本的 `DEFAULT_SESSION_MS` 拿掉）、簡易版 `TabletCell.tsx` 的 `progressOf`（起點 `state.startedAt ?? state.binding?.boundAt`）；後端 `RealtimeStateService` 的 `composeBindingProgress`（專業版 `OverviewPage`、常駐總覽 `WallDisplayPage` 畫的 `progressPercent`、`elapsedMinutes`，起點 `session.startedAt ?? binding.boundAt`）與 `awaitingDischargeConfirm`（開始後四小時加門檻） |
| 沒有動的 | 資料表、端點。`expected_end_at`／`expectedEndAt` 照樣記錄與回傳，只是不再拿來算；綁定有效期限 `expiresAt`（到期自動解除）不改 |
| 改了的驗收 | `verify:iteration15` 第 4 步改成「一律 `plannedDialysisEndMs(開始)`」；`verify:iteration15:api` 的待確認下機改成「院方預計結束已過、開始才 30 分鐘 → 不標」＋「開始 310 分鐘前、沒有預計結束 → 標」（實作規格書 1.1 第七次） |
| 驗收 | `verify:iteration17-5`（6 步，不需後端；transpile `hospital-api.ts` 實際跑一次）；`15:api`、`16:api`、`14:api`、`17:api` 對著模擬院方 API 通過 |

### 迭代 17.4：病人平板加回姓名與現在時間（1007）

使用者指示病人平板還是要有病人姓名與現在時間（《[迭代 17.4 修正紀錄](../notes/iteration-17-4-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 姓名的來源 | `DeviceSessionState` 的 `patient.displayName`（`GET /device/session`，迭代 1 起就有）；`App.tsx` 傳給 `HomeScreen` 的 `patientName`。**`DeviceHomeView` 不加欄位**——面板的資料仍然拿不到姓名 |
| 畫面 | `HomeScreen.tsx` 的 `.home-name`（床號右邊）、`<time className="home-now">`（最右邊，`margin-left: auto`）；直放時 `styles.css` 把 `.home-progress`、`.home-tasks`、`.home-status` 排到第二列（`order: 1`） |
| 時分 | `patient-pwa/src/clock.ts` 的 `TIME`、`useMinuteClock`（每 30 秒），`TodayPanel.tsx` 也改用它 |
| 改了的驗收 | `verify:iteration14` 第 1 步：「首頁沒有姓名與病歷號」改成「首頁沒有病歷號、姓名只畫在 `.home-name` 一處」（實作規格書 1.1 第六次）。`verify:iteration6:api`、`16:api` 驗首頁資料沒有姓名，仍成立、沒改 |
| 驗收 | `verify:iteration17-4`（5 步，不需後端） |
| 沒有動的 | 後端、資料表、端點、圖示登記 |
| 截圖時發現的既有問題 | 院方資料沒有 `expectedEndAt` 時，護理端 `TabletCell` 的 `progressOf` 退回綁定進度、病人端 `App.tsx` 用 `binding.expiresAt`、`TodayPanel` 用開始後 4 小時，三處終點不同；這次沒改。**1007 使用者決定統一用開始後 4 小時**（本透析中心一律四小時，是院方硬性規定）：要改 `progressOf` 與 `App.tsx`，~~實作另排~~ **迭代 17.5 已改**（見上一節） |

### 迭代 17.3：所有 AI 生成內容禁用簡體字與中國大陸用語（1007）

使用者指示系統中所有 AI 生成的內容禁用支語與簡體字（《[迭代 17.3 修正紀錄](../notes/iteration-17-3-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 把關在閘道 | `AiGatewayService.attempt()` 的生成迴圈（見 5.9）。全系統只有這裡呼叫 `provider.generate`，`verify:iteration17-3` 步驟 7 會掃一次 |
| 字表 | `packages/shared/zh-tw/` 三個 txt：`words.txt`（人工維護，160 組，37 個詞以註解放行）、`simplified.txt`（3795 字）、`variants.txt`（41 字），後兩份由 `scripts/zh-tw-data.mjs --opencc <目錄>` 從 OpenCC 字表產生。`npm run zh-tw:data` 產生 `packages/shared/src/zh-tw-data.ts`，**改 txt 一定要重新產生**，`-- --check` 只比對 |
| 檢查函式 | `packages/shared/src/zh-tw.ts`：`findZhTwIssues`（較長的詞命中時不另報被它包住的短詞，與 hook 相同）、`describeZhTwIssues`、`zhTwRetryNote`；字表延到第一次用到才解析 |
| 最後一次仍不合格 | 照樣交出、記成 `SUCCESS`，不會失敗；`AiAttemptFailureKind` 沒有多任何一種，也沒有 422 |
| 前端不留痕跡 | `apps/api/src/common/zh-tw-retry.ts`：`HIDE_ZH_TW_REJECTED_INVOCATIONS`、`HIDE_ZH_TW_REJECTED_AUDITS` 套在兩個 repository 的 `query`（只認錯誤訊息或稽核說明裡的「輸出含簡體字或中國大陸用語」，其他失敗照常列出）；`withoutZhTwRetryNote` 在 `toAiInvocationEntry` 截掉重寫附註。資料庫照記每一次 |
| 隨版本帶入的草稿 | 匯入時不另查用語（最初的版本有查，會讓稽核出現「因用語未匯入」，1007 追加調整時拿掉） |
| 沒有動的 | 資料表、端點、稽核動作的種類、兩端畫面都沒動 |
| 驗收 | `verify:iteration17-3`（7 步，不需後端、不需資料庫；閘道用替身組起來）；`verify:iteration3`、`4`、`17:api` 回歸未改 |

### 迭代 17.2：簡易版中間改成平板、病人框重新整理與排序（1007）

使用者看了 1006 的簡易版截圖提出兩件事（《[迭代 17.2 修正紀錄](../notes/iteration-17-2-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| 中間是平板 | `simple/TabletCell.tsx`（取代 `BedCell.tsx`）；`model.ts` 的 `shownTablets`（沒停用的、依序號）、`tabletView`、`tabletBed`（接了院方資料只有服務中的平板有床號）。平板格是 `DropZone`，`Pickable` 不再兼放置區；`DragItem` 只剩 `PATIENT`、`NEW_PATIENT`、`CONTENT`、`DRAFT`，`DropTarget` 沒有 `BED` |
| 右邊兩框 | `Trays.tsx` 拿掉 `NurseTray`、`TabletTray`、`TabletChip`；`--c-zone-nurse`、`--c-zone-tablet` 與 `check:ui:design` 的四列搭配一起拿掉；簡易版不再呼叫 `listShifts`、`assignShiftBeds` |
| 病人框順序 | `model.ts` 的 `trayOrder`：療程 `IN_PROGRESS` 的依 `startedAt` 由晚到早，其餘 `Intl.Collator('zh-TW-u-co-stroke')`；`verify:iteration17-2` 用 TypeScript 編譯器把 `model.ts` 轉成 JavaScript 載入、實際跑一次 |
| 重新整理 | `Workbench.tsx` 的 `refreshFromHospital` → `api.runHospitalSync()` → `reload()`；`POST /hospital-sync/run` 權限改 `PATIENT_MONITOR`（`HospitalSyncService.run` 本來就共用進行中的那一次）；圖示 `refresh-cw` 登記 |
| 沒接院方資料時的床 | `actions.tsx` 的 `setTabletBed`（取代 `moveTablet`，同一支 `setDeviceBed`）；`TabletCell` 的床號按鈕要 `DEVICE_MANAGE` |
| 驗收 | `verify:iteration17-2`（6 步，不需後端）；依實作規格書 1.1 第五次改寫 `verify:iteration14`、`14-1`、`14-2`、`15`、`17`、`17-1`。接了院方資料的畫面還沒在瀏覽器看過（午夜 `demo:patient` 拒跑） |

### 迭代 17.1：停用統一、把病人拖到平板、一鍵展示病人端（1006）

使用者一次提出七件事（《[迭代 17.1 修正紀錄](../notes/iteration-17-1-fixes.md)》）。工程上要知道的：

| 要知道的 | 在哪裡 |
|---|---|
| **不再自動接上平板** | `HospitalSyncService` 拿掉 `tryAutoBind`、`setPreferredDevice`；`PUT /patients/:id/preferred-device` 拿掉；`patients.preferred_device_id` 留著不讀不寫 |
| 配平板時平板跟著療程的床 | `BindingService.followSessionBed`：直接用 `DeviceRepository.moveToBed`，**不經 `DevicesService.setBed`**（那一支會標「護理師手動換床」，之後同步就不跟院方換床）；目的床的平板正在服務別人就不搬 |
| 手動解除不算更正 | `releaseByNurse` 只有 `NORMAL_DISCHARGE` 才 `markNurseModified`；手動解除後療程退回已排班，下一次同步照院方接回進行中 |
| 開始時間 | 綁定交易裡，進行中且已有開始時間的療程不覆寫；同步在院方判定開始時把先配好的療程改成院方的開始時間；跨班別時進行中的那一筆也跟著換班別 |
| 停用 | `DevicesService.setLocked`：有進行中綁定就 409；停用時清 `bed_no`。入口只剩專業版 `pages/SystemTabletsCard.tsx` |
| 簡易版 | 放置區 `TABLET_SLOT`；`Pickable` 帶 `target` 時同時是放置區（`useDraggable` 與 `useDroppable` 掛同一個節點）；`TabletChip` 兩處共用；接了院方資料時 `tabletOnBed` 只把有綁定的平板畫在床上 |
| 導覽的「一頁裡的一段」 | `NavItemDefinition.partOf`：`viewFor` 不給連結、放進 `NavigationView.sections`；`isAvailable` 連所屬頁一起看；`PRIMARY` 擋下。`DISCHARGE_EDUCATION` 是第一個 |
| 一鍵展示 | `npm run demo:patient`（`apps/api/scripts/demo-patient.ts`）：資料庫放在 `DATABASE_URL` 旁的 `demo/`（DEP-37 擋暫存目錄）、`nest build` 後以 `dist/main.js` 起後端、模擬院方 API 用新的 `HOSPITAL_API_SIM_IN_PROGRESS_MINUTES`；截圖在 Windows 經 PowerShell `Start-Process -Wait` 叫 Chrome |
| 驗收 | `verify:iteration17-1`（6 步，不需後端）；依實作規格書 1.1 第四次改寫 `verify:iteration14-1`、`14-2`、`15`、`15:api`、`16:api`。**`15:api`、`16:api` 1006 沒有跑**（午夜前後拒絕執行） |

### 迭代 17：跑馬燈內容由 AI 生成、護理師核准（1005）

護理師只核准或退回 AI 的「標題：內容」草稿；病人端只收已核准的。送進 AI 的只有衛教主題（SRS 附錄 C.6）或公告事由，**沒有任何病人資料**；格式不對或超過標題 12 字、內容 60 字就重新生成，最多三次。「一句話」與「內容留白時播一句話」的退路一起拿掉。驗收 `verify:iteration17`（8 步）與 `verify:iteration17:api`（9 步）全綠，五支既有腳本依實作規格書 1.1 第三次跟著改（`verify:iteration6`、`14`、`14-2`、`14:api`、`16:api`）。 **隨版本帶入的草稿這一版不是實驗室模型寫的**，連上實驗室後用 `marquee:bundle` 重寫。


| 要知道的 | 在哪裡 |
|---|---|
| 草稿怎麼生出來 | `modules/carousel/marquee-draft.service.ts`（排入背景佇列、經 `AiGatewayService.attempt` 呼叫、寫回、隨版本帶入的匯入）；提示與解析在 `marquee-draft.ts`，**不碰資料庫、不呼叫模型**，驗收腳本直接拿來測「超過字數就重新生成」 |
| 核准、退回、撤回、上下架 | `modules/carousel/carousel.service.ts`；核准與退回在 `CarouselItemRepository` 是條件式更新（只動 `PENDING` 的那一列） |
| 病人端怎麼擋 | `CarouselItemRepository.listPlayable` 的條件多 `approval_status = APPROVED`——端點層擋，不是畫面藏 |
| 隨版本帶入的草稿 | `modules/carousel/marquee-bundle.ts`（資料檔）；重新生成 `npm run marquee:bundle -- --per-topic 2`（對著開發機跑著的後端要草稿，模型是模擬時拒跑；不寫入端點位址）；人工刪過幾則後用 `-- --rewrite` 照原寫法重寫。1201 改由實驗室 `qwen2.5:72b-instruct` 重寫成 13 則；思考型模型會把輸出上限用光（實作規格書 4.15「1201 實驗室模型重寫」） |
| 系統帳號多一個 | `SYSTEM-RELEASE-CONTENT`「隨版本帶入」，與 `SYSTEM-HOSPITAL-SYNC` 同規則：`nurseLabel()` 顯示中文、`NurseRepository` 的 `PEOPLE_ONLY` 排除 |
| 畫面 | 簡易版 `simple/Trays.tsx` 的 `ContentTray`（草稿卡）、`actions.tsx` 的 `approveDraft`／`rejectDraft`／`requestDraft`、`Workbench.tsx` 的 `NewDraftForm`；專業版 `pages/CarouselPage.tsx` 改寫。圖示多 `check`、`ban` |
| 驗收 | `verify:iteration17`（不需後端）、`verify:iteration17:api`（後端開著、模型用模擬即可，不需模擬院方 API） |

---

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/reports/progress-technical-iterations-1-23/) | 2026-12-02 | 跑馬燈隨版本帶入的草稿補 `--rewrite` 重寫方式；1201 改由實驗室非思考型模型重寫成 13 則，思考型模型會把輸出上限用光 |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/reports/progress-technical-iterations-1-23/) | 2026-11-18 | 部署手冊 1117 重寫、1118 拆檔，舊冊號的稱呼與連結改指到內容現在所在的那一份 |
| [1021](https://94sh09sh19sh.github.io/hd-docs/1021/reports/progress-technical-iterations-1-23/) | 2026-10-21 | 首次定版。1015 從技術端進度報告第 6 節一次性收入迭代 1～23 的完成範圍 |

[← 回上層文件](progress-technical.md)　[← 回進度首頁](../index.md)
