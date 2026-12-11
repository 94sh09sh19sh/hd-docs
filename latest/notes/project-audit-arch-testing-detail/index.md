# 全專案稽核與修正規劃之六之二：驗收腳本、測試架構與工具腳本（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之六：架構、效能與測試](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `TEST`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/TEST.md`。

______________________________________________________________________

## 摘要

- 共 17 則：重大 0、高 0、中 11、低 6；另有最佳化機會 5 則
- 類別：可維護性 4、測試缺口 4、BUG 4、漏洞 3、架構 2
- 沒有重大或高的發現；中的各則見總表
- 這一包沒有送獨立查證的發現，全部是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 3 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 細讀：`scripts/docs-tool.mjs`、`docs-mirror.mjs`、`docs-freeze.mjs`、`docs-readership.mjs`、`hackmd-export.mjs`、`hackmd-freeze.mjs`、`hackmd-push.mjs`、`readership/collector.gs`、`zh-tw-data.mjs`、`generate-icons.mjs`、`sync-icons.mjs`、`mahjong-tiles.mjs`、`garden-art-sheet.mjs`、`subset-font.py`、`album-art/batches.mjs`、`build.mjs`、`lib.mjs`（`album-art/cards/` 底下的圖卡函式沒逐張讀）。
- 細讀：`apps/api/scripts/verify-acceptance.ts`、`demo-patient.ts`、`generate-marquee-bundle.ts`、`lib/questionnaire.ts`；`showcase.ts` 只讀前 120 行與正式環境防呆段（第 498 行附近），種子資料產生的主體沒讀。
- 驗收腳本抽樣細讀：`apps/api/scripts/verify-iteration39.ts`、`scripts/verify-iteration39.mjs`、`apps/api/scripts/verify-iteration37.ts` 前 140 行、`verify-iteration2.ts` 前 60 行、`scripts/verify-iteration24.mjs` 前 80 行；`verify-iteration3.ts`、`verify-iteration7.ts` 讀了輔助函式與等待段落。其餘用 `git grep` 與行數統計看共同模式，沒有逐行審查。
- 根目錄 `package.json`、`apps/api/package.json` 的 scripts 區塊全讀，並用腳本比對檔案是否存在。
- 讀了 `docs/requirements/implementation-spec-script-changes.md` 前 55 行與摘要。
- 沒讀：`scripts/snapshot-import.mjs`（不在指派清單）、`check-*.mjs`、資料庫腳本。所有腳本都只讀、沒有執行。
- 沒有執行時間實測（不准跑腳本），整套跑完要多久只能從結構推論。

## 發現總表

| 編號    | 類別     | 嚴重度 | 信心   | 查證 | 工作量 | 一句話                                                             |
| ------- | -------- | ------ | ------ | ---- | ------ | ------------------------------------------------------------------ |
| TEST-01 | 可維護性 | 中     | 已確認 | —    | 中     | 47 支 API 驗收腳本各自複製一整套輔助函式                           |
| TEST-02 | 測試缺口 | 中     | 已確認 | —    | 中     | 靜態驗收比對原始碼文字，不是行為                                   |
| TEST-03 | 測試缺口 | 中     | 已確認 | —    | 小～中 | 會讓驗收假通過的寫法                                               |
| TEST-04 | 架構     | 中     | 已確認 | —    | 中     | 沒有一鍵全跑、沒有 CI，回歸靠巢狀呼叫                              |
| TEST-05 | BUG      | 中     | 很可能 | —    | 小     | 靜態驗收讀已建好的 shared dist，沒檢查是否過期                     |
| TEST-06 | 架構     | 中     | 已確認 | —    | 中     | API 驗收腳本直接改動連到的資料庫，沒有環境防呆，且與管理者密碼耦合 |
| TEST-07 | 測試缺口 | 中     | 已確認 | —    | 大     | 涵蓋缺口：高風險模組多只有快樂路徑，前端無自動化測試               |
| TEST-08 | 測試缺口 | 中     | 已確認 | —    | 小     | 稽核軌跡斷言沒有綁定本次資料                                       |
| TEST-09 | 漏洞     | 中     | 已確認 | —    | 小～中 | 敏感資料掃描的涵蓋範圍                                             |
| TEST-10 | 漏洞     | 中     | 已確認 | —    | 小     | 舊站同步路徑的敏感資料檢查                                         |
| TEST-11 | 漏洞     | 中     | 很可能 | —    | 小～中 | 閱讀統計收集端的輸入限制                                           |
| TEST-12 | 可維護性 | 低     | 已確認 | —    | 小     | docs:sync 複製工作目錄並自動推送，沒有推前確認                     |
| TEST-13 | BUG      | 低     | 已確認 | —    | 小     | docs:freeze 的 tag 狀態判斷                                        |
| TEST-14 | BUG      | 低     | 已確認 | —    | 小     | 資產產生腳本的防呆不足                                             |
| TEST-15 | 可維護性 | 低     | 已確認 | —    | 小     | HackMD 腳本的提示字與實際指令不一致                                |
| TEST-16 | BUG      | 低     | 待查證 | —    | 小     | 最早的驗收腳本以 UTC 日期建排班                                    |
| TEST-17 | 可維護性 | 低     | 已確認 | —    | 小     | demo:patient 沒有正式環境防呆                                      |

## 發現明細

### TEST-01 47 支 API 驗收腳本各自複製一整套輔助函式

- 類別：可維護性
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/scripts/verify-acceptance.ts:33-76`、`verify-iteration39.ts:44-90`、`verify-iteration2.ts:44-60`；`git grep` 顯示 47 支全都自己宣告 `assert`／`check`，8 支自己宣告 `login`，只有 `lib/questionnaire.ts` 被 8 支共用
- 現況：每支都有同一份 `BASE`、`SUFFIX`、`failures`、`step()`、`assert()`、`call()`、`ok()／expectOk()`、`sleep()`、護理師註冊核准登入、建合成病人與平板。整份 `apps/api/scripts` 約 2.7 萬行，其中大部分是這種重複。`scripts/` 底下 55 支 `.mjs` 也各自複製 `step`／`assert`／`read`／`code`。
- 問題與觸發情境：改一個共通行為（例如登入回應格式、`/auth/register` 欄位、稽核分頁）要改幾十支。`implementation-spec-script-changes.md` 已累計 37 次「為了不讓舊腳本跑不下去而刻意改腳本」，迭代 39 這一次就動了 8 支（迭代 4、13、14、14.2、17、17.6、20 等）。BASE 的取得方式不一致：19 支支援 `VERIFY_API_BASE`，28 支寫死 `localhost:API_PORT`。
- 影響：每次迭代的驗收成本隨腳本數線性成長；各腳本的斷言寫法分歧，是 TEST-03 那類假通過的溫床。
- 建議修法：抽 `apps/api/scripts/lib/harness.ts`（`createHarness({ base })` 回傳 `step/assert/call/ok/waitFor/finish`，`finish()` 統一印總結與設結束碼）與 `lib/fixtures.ts`（`approvedNurse()`、`syntheticPatient()`、`boundTablet()`）；`scripts/lib/harness.mjs` 同理。新腳本一律用，舊腳本不必一次改，碰到時順手換。工作量：中（2 天抽出，之後逐步）；風險是舊腳本行為不能因換輔助函式而放寬，換完用原腳本對照通過項數。
- 驗證方式：抽出後，迭代 40 的新腳本以新函式庫寫，並確認 `verify:iteration39:api` 通過項數不變。
- **修正（1204，迭代 43）**：抽出 `apps/api/scripts/lib/harness.ts`、`fixtures.ts` 與 `scripts/lib/harness.mjs`，`verify-iteration39.ts` 改用後通過項數不變；其餘舊腳本碰到才換。細節在實作規格書 4.43
- **修正（1205，迭代 50）**：剩下的不另排一次全面改寫，「碰到才換」定為持續做法；這次改到的 API 驗收順手用了 harness 的 `note`、`skip`、`auditFor()`。細節在實作規格書 4.50

### TEST-02 靜態驗收比對原始碼文字，不是行為

- 類別：測試缺口
- 嚴重度：中
- 信心：已確認
- 位置：`scripts/verify-iteration39.mjs:56-125`（典型）、`scripts/verify-iteration24.mjs:41-46`、30 支讀 `packages/shared/dist` 的腳本
- 現況：`verify-iteration39.mjs` 讀 `carousel.service.ts` 等檔、拿掉註解後用正規表示式找字句，例如 `/await this\.autoDraft\(actor, row, ctx\);/.test(body(name))`、`/input\.itemKind \?\? CarouselItemKind\.ANNOUNCEMENT/.test(createManual)`，以 `async createManual\([\s\S]*?\n {2}\}` 截方法本體。前端畫面（`CarouselPage.tsx`、`Workbench.tsx`）完全以這種方式驗，是專案裡前端唯一的自動化檢查。
- 問題與觸發情境：（1）只要重構（改變數名、換行、抽函式、prettier 換引號）就有一批斷言壞掉，卻不代表行為壞；反過來，行為壞了但字句還在（例如 `if (false) await this.autoDraft(...)`）一樣通過。（2）截方法本體靠「兩格縮排的右大括號」，縮排規則改了就截不到。（3）`code()` 用 `//.*$` 拿掉註解，字串裡的 `//` 靠一個前置字元例外處理，邊界情形會誤刪。
- 影響：這些腳本證明的是「程式碼長得像規格」，不是「系統這樣做」；維護成本高（37 次刻意改動紀錄多數屬此類），保護力有限。
- 建議修法：行為性質的（端點回什麼、狀態怎麼變）改進 API 驗收；純函式（`packages/shared` 的規則、遊戲化、績效計算）改 `node:test` 單元測試，直接呼叫函式、不用正規表示式。保留少量「架構規則」型檢查（例如不得引入院外相依）但包成 `mustMatch(source, regex)`，截不到本體就直接失敗。工作量：中；先從 TEST-07 列的缺口補起。
- 驗證方式：挑一支靜態腳本，把被測行為改成故意壞掉但字句保留（例如條件改 `false`），確認新測試能抓到而舊腳本抓不到。
- **修正（1205，迭代 50）**：代表性改寫 `verify-iteration39.mjs`、`24.mjs`：API 驗收已實際驗過的字句比對刪掉、改印「由哪支驗」，架構規則與畫面照留；純函式改由 `npm run test:unit` 驗（TEST-O3）。照驗證方式實測：`if (false) await this.autoDraft(...)` 舊 39.mjs 照樣通過、`39:api` 抓到。其餘靜態腳本沒有逐支改。細節在實作規格書 4.50

### TEST-03 會讓驗收假通過的寫法

- 類別：測試缺口
- 嚴重度：中
- 信心：已確認
- 位置：
- 恆真斷言：`git grep "assert(true"` 共 10 處，例 `verify-acceptance.ts:148`、`verify-iteration39.ts:184`、`verify-iteration17-8.ts:217`、`verify-iteration18.ts:385`、`verify-iteration35.ts:551`
- 有條件才斷言：`verify-iteration39.ts:221-225`（409 與否兩條路，另一條只 `note`）、`:253-257`、`:282-286`（`if (x) { assert… }`，x 為 null 時整段不驗；前一行雖有一條斷言擋著，但後續內容不驗）
- 空字串讓否定斷言恆成立：`verify-iteration39.mjs:57,69,75,101,105`（`match(...)?.[0] ?? ''`），例如 `:76` 的 `!/drafts\.request/.test(reject)`，截不到 `reject` 本體時 `reject` 是空字串，否定那一半恆為真
- 略過仍回 0：`scripts/verify-iteration11.mjs:129-130`（未加 `--live` 時 Docker 兩項只印「略過」，結束碼 0）
- 結束碼寫法不一：10 支 `.mjs` 與 10 支 `.ts` 用 `process.exit(failures.length === 0 ? 0 : 1)` 而不是 `process.exitCode`，確認過 `verify-iteration24.mjs:295`、`verify-iteration29.ts:404` 的結束碼是正確的，這一項只是寫法不統一，沒有找到漏設結束碼的腳本
- 問題與觸發情境：恆真斷言把「準備成功」算成一個通過項，增加通過數卻不驗任何事；有條件斷言在前置資料不如預期時安靜略過；空字串讓「不得出現某字句」類檢查在截取失敗時一律通過。
- 影響：通過數字高估保護力；規格改動讓截取失敗時，沒人會察覺。
- 建議修法：harness 提供 `note()`（不計數）與 `expect(value, matcher)`；恆真斷言改 `note`；有條件的改成先斷言前置條件再斷言內容；`?? ''` 改成 `?? fail('找不到 xxx 本體')`；略過項在總結裡列出，必要時讓 `--strict` 把略過算失敗。工作量：小到中。
- 驗證方式：故意把 `verify-iteration39.mjs` 要截的 `async createManual` 改名，確認腳本失敗而不是通過。
- **修正（1205，迭代 50）**：12 處恆真斷言改記 note 或改成真的斷言；`verify-iteration39.ts` 三處有條件斷言改成前置條件不成立也記失敗；47 支靜態驗收約 140 處截取改走 `mustMatch`／`mustSlice`，截不到就失敗；`verify:iteration11` 沒驗的兩項改記略過、總結另列。照驗證方式實測：改名後新腳本直接失敗；另找到一個真的假通過例（樣式選擇器改名後舊版印 ✓），新版失敗。細節在實作規格書 4.50

### TEST-04 沒有一鍵全跑、沒有 CI，回歸靠巢狀呼叫

- 類別：架構
- 嚴重度：中
- 信心：已確認
- 位置：`package.json:13-155`（無 `verify:all`、無 `test`）、`scripts/check-all.mjs:36-47`（只列 check-\*）、`scripts/verify-iteration30-5.mjs:333`、`verify-iteration30-4.mjs:359`、`verify-iteration33.mjs:244` 等 17 支用 `for (const script of [...]) spawnSync(...)` 重跑前面的腳本；專案沒有 `.github/workflows`（只有鏡像 repo 用的 `docs-site/workflows/docs.yml`）
- 現況：要做全面回歸只能手動依序打約 100 個指令；各腳本用巢狀 spawn 自行重跑前幾個迭代的靜態腳本（例如 30-5 跑 29、30、30-4、31，30-4 又跑 29、31，29 又跑 8、14、21、22…），同一支腳本在一次回歸裡被跑多次。需要外部環境的：Docker（`verify-iteration11/12/13/15/18-1/28/32/32-3/34/36/37/38.mjs` 與 `13.ts`）、模擬院方 API（15 支 API 腳本，如 15、16、25、29～36）、跑著的後端（約 40 支）、Python（13、34、35、37、38 與多支靜態腳本）、`LLM_PROVIDER=mock` 或 `lab`（13、17、20、35、39、4、7）。腳本之間的相依：幾乎全部要先 `build:shared`；API 腳本共用同一個資料庫與管理者帳號（見 TEST-06）。
- 問題與觸發情境：沒人能說「現在整體是綠的」；回歸有多深取決於最新那支腳本的作者挑了哪幾支；跑過的順序、環境前提（Docker 有沒有開、模擬院方有沒有起）只寫在各腳本檔頭與記憶檔裡。整套跑完時間無法實測（未執行），但巢狀呼叫的重複量可以估：靜態腳本平均幾百行、每支開一個子行程，重複跑相當可觀。
- 影響：重構或升級相依（NestJS、Prisma、React）時沒有安全網，迭代收尾時的完整回歸要靠人力。
- 建議修法：新增 `scripts/verify-all.mjs`，分三層：靜態層（不需外部，約 55 支加 `check:all`）、API 層（需後端與模擬院方，腳本自己起臨時 API 與臨時資料庫，做法參考 `demo-patient.ts` 與 `verify-iteration3.ts` 已有的起後端邏輯）、Docker 層（`--docker` 才跑）。每支只跑一次、最後印總表與結束碼；移除腳本內的巢狀回歸（或讓它們讀 `--no-regression` 旗標）。再加最小的 GitHub Actions：`build:shared`、`check:all`、靜態層、`docs:check`。工作量：中（1～2 天）；風險是舊腳本互相依賴的暗含順序，先以現行的人工順序為準。
- 驗證方式：`npm run verify:all` 在乾淨 clone 上完整跑完，總表列出每支腳本的通過／略過／失敗。
- **修正（1204，迭代 43）**：`npm run verify:all`（清單分三層、每支只跑一次、API 層自己起臨時後端）與 `npm run gate`；巢狀回歸在 `VERIFY_NO_REGRESSION=1` 時略過；CI 沒做。細節在實作規格書 4.43
- **修正（1205，迭代 50）**：CI 做完：GitHub Actions 在 push 到 master、PR 與手動時跑 `npm run gate`（靜態那一半，只改文件的不跑），Linux 容器約 4 分鐘；`npm run test:unit` 也進了 gate。API 與 Docker 層照舊在開發機跑。細節在實作規格書 4.50

### TEST-05 靜態驗收讀已建好的 shared dist，沒檢查是否過期

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 位置：`scripts/verify-iteration39.mjs:29`（`createRequire(...)(join(root, 'packages/shared/dist/cjs/index.js'))`）；`git grep` 顯示 30 支 `.mjs` 這樣讀；`album-art/build.mjs:38`、`garden-art-sheet.mjs:23` 同理；`.gitignore` 把 `packages/*/dist/` 排除，`packages/shared/dist` 目前存在於工作目錄
- 現況：腳本檔頭只寫「要先 npm run build:shared」，沒有任何檢查。
- 問題與觸發情境：改了 `packages/shared/src/` 的常數或純函式、忘了 `build:shared`，靜態驗收拿舊的 dist 驗：新程式有錯可能因舊 dist 而通過，新程式正確也可能因舊 dist 而失敗，且錯誤訊息看起來像規格不符。
- 影響：開發者每次要靠記憶；回報的通過結果可能是舊程式的。
- 建議修法：在共用 harness 或 `verify-all` 開頭比對 `packages/shared/src` 最新修改時間與 `dist/cjs/index.js`，過期就自動 `build:shared` 或直接中止並說明。工作量：小。
- 驗證方式：改 shared 一個常數不重建，執行腳本應被擋下。
- **修正（1204，迭代 43）**：`scripts/lib/shared-dist.mjs` 的 `loadShared()`，shared 原始碼比 dist 新就中止；37 支腳本改用。細節在實作規格書 4.43

### TEST-06 API 驗收腳本直接改動連到的資料庫，沒有環境防呆，且與管理者密碼耦合

- 類別：架構
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/scripts/verify-iteration39.ts:44,94-103,125-178,211-212,323-325`、`verify-acceptance.ts:33,81-96`；28 支寫死 `http://localhost:${API_PORT}`，19 支接受 `VERIFY_API_BASE`；全部用 `.env` 的 `SUPER_ADMIN_WORK_ID／SUPER_ADMIN_INITIAL_PASSWORD` 登入
- 現況：腳本對 BASE 後面那個後端直接建護理師（註冊、核准）、病人（`HD-TEST-`、`HD-VERIFY-` 病歷號）、平板、療程、綁定，並切換全域功能旗標（例如 39 先開啟 `AI_FEATURES` 再關回）、改營運設定、鎖定平板（`verify-iteration14-1.ts:166`）。還原動作放在 `finally`，並以 `.catch(() => undefined)` 吞掉還原失敗（`:324`）。沒有檢查 BASE 是不是本機、後端是不是正式環境（`NODE_ENV=production` 的後端），也沒有檢查 `VERIFY_API_BASE` 是否指向院內。
- 問題與觸發情境：（1）有人把 `VERIFY_API_BASE` 或 `API_PORT` 指到有真實病人資料的實例（或本機 tunnel 轉到院內），腳本會建合成帳號、切旗標。（2）腳本被 Ctrl+C、當機或 `finally` 內還原請求失敗，旗標留在被改的狀態（例如 `AI_FEATURES` 一直開著），而吞掉的 `catch` 讓人不知道。（3）每次執行都留下新的護理師帳號、病人、平板，沒有清理，開發資料庫持續膨脹，也會污染稽核軌跡與成效統計。（4）所有腳本要求 `.env` 的管理者密碼與資料庫裡一致；管理者一改密碼，約 40 支腳本全部在登入步驟中止，訊息只是「登入失敗」，這也是 `auth/change-password` 完全沒有驗收腳本的實務原因（見 TEST-07，專案記憶也有「管理者帳號別改密碼」）。
- 影響：誤指環境時是資料污染風險，不會洩漏資料；日常是開發資料庫雜訊與旗標殘留。
- 建議修法：harness 開頭呼叫 `GET /health` 或 `/ops/runtime`，若回報 production 或 BASE 非 localhost／127.0.0.1 就中止（要跑得加 `--i-know`）；`finally` 內的還原失敗要印出而非吞掉；改為每次自己起臨時資料庫與臨時後端（`demo-patient.ts:150-197` 已有可複製的做法），管理者帳號用腳本自己 seed 的固定帳密，與 `.env` 脫鉤。工作量：中；風險是臨時後端啟動慢，可與 TEST-04 的分層一起做。
- 驗證方式：把 BASE 指到假的 production 後端應被擋；在一次執行中途殺掉行程，下次啟動時應偵測並復原殘留旗標。
- **修正（1204，迭代 43）**：打外部後端的 30 支 API 驗收送帳密前擋非本機、登入後擋正式環境；暫改設定記在 `.verify-journal`、下次自動復原；吞掉的還原失敗改成印出；`verify:all` 的臨時後端用固定帳密，與 `.env` 脫鉤。細節在實作規格書 4.43

### TEST-07 涵蓋缺口：高風險模組多只有快樂路徑，前端無自動化測試

- 類別：測試缺口
- 嚴重度：中
- 信心：已確認（端點次數以 `git grep` 字串比對統計，動態拼路徑的呼叫可能漏算，數字當作下限）
- 位置：`apps/api/src/modules/auth/auth.controller.ts:14-49`、`binding/`、`help-requests/`、`hospital-sync/hospital-sync.controller.ts:29-67`、`ops/ops.controller.ts:63`
- 現況：以 `apps/api/scripts/verify-*.ts` 為準，端點被引用的腳本數：`/auth/login` 42、`/auth/register` 16、`/auth/logout` 1、`/auth/me` 2、`/auth/change-password` 0；`hospital-sync/run` 10、`status` 4、`lab-run` 1、`latest-vital` 1、`runs` 0、`lab-runs` 0；`/ops/exports` 0（可能由 `data:export` CLI 經迭代 28 驗，待查證）；`/ops/runtime` 1、`/ops/database` 2。只有 1 支腳本碰到的模組：`adequacy`、`handlers`、`nurse-replies`、`psychosocial`、`staffing`、`symptom-reports`、`staff-speech-consents`、`content/album-cards`、`content/peer-tip-presets`、`device/games/mahjong`、`help-resolution-options`。回 403 的斷言只出現在 14 支腳本；沒有任何腳本驗登入失敗次數鎖定或節流（也因為 `auth.service.ts` 目前只在失敗時寫稽核，沒有鎖定邏輯，見交接線索）。
- 問題與觸發情境：（1）`auth` 的改密碼（含首次強制改密碼）、登出後的權杖失效只有 `verify-acceptance.ts:352-355` 一處；重構登入流程時，改密碼壞掉不會被任何腳本發現。（2）`help-requests` 的 12 支腳本以建立、接手、結案為主，求助漏接最危險的情境（重複送出、離線補送、同時多人接手、嚴重度升級、逾時未接）沒有對應的並行或競態測試；`verify-iteration3.ts` 有同時送 N 個請求的並行檢查，但只針對症狀回報與備份，不是求助。（3）`hospital-sync` 靠模擬院方 API 的固定情境，`verify-iteration15.ts` 之後各腳本多為正常資料；院方回應格式有誤的單元層測試只有 `verify-iteration15.ts:63` 引入的格式函式。（4）前端：`apps/nurse-pwa`、`apps/patient-pwa` 沒有測試框架（`package.json` 只有 dev、build、preview），唯一的自動化檢查是 TEST-02 的原始碼字句比對與 `check-ui-*`；沒有元件測試、沒有端對端測試。
- 影響：最高風險的功能（求助、綁定、登入）的退化最不容易被發現；前端畫面改動沒有行為保護。
- 建議修法：依序補（1）`auth`：改密碼、強制改密碼、登出後權杖、角色越權（每個管理端點一支表格驅動的「無權限回 403」測試）、重複登入；（2）`help-requests`：同一 `clientRequestId` 重送冪等、兩位護理師同時接手只有一人成功、離線補送順序；（3）`binding`：過期任務、同病人雙綁定的競態；（4）`hospital-sync`：用模擬院方 API 補壞資料情境；（5）前端：先為 `packages/shared` 純函式補單元測試，再挑護理端求助清單與病人端求助按鈕用 Playwright 做 2～3 條冒煙流程。工作量：大，但可拆成每迭代一小塊。
- 驗證方式：補完後以 TEST-04 的 `verify:all` 納入，並用「把 `help-requests.service.ts` 的冪等判斷註解掉」確認新測試會失敗。
- **修正（1205，迭代 50）**：新驗收 `verify-iteration50-hardening`（登入、改密碼、全部 259 條路由以五種身分逐條呼叫的越權表）與 `verify-iteration50-races`（求助同時送與同時接手、離線補送順序、綁定競態與到期掃描、院方本文壞掉），併入 `verify:iteration50:api`；照驗證方式實測，拿掉求助冪等判斷新驗收 5 項失敗。找到五個產品問題（登入暫停、改密碼、稽核、綁定到期），同一個迭代修好。前端自動化（Playwright）待決定。細節在實作規格書 4.50

### TEST-08 稽核軌跡斷言沒有綁定本次資料

- 類別：測試缺口
- 嚴重度：中
- 信心：已確認（`verify-acceptance.ts`）；其他腳本同類寫法待查證
- 位置：`apps/api/scripts/verify-acceptance.ts:314-336`
- 現況：讀 `/audit-logs?pageSize=200` 的最近 200 筆，建成動作集合 `actions`，再逐一斷言集合包含 `NURSE_LOGIN_SUCCEEDED`、`BINDING_REJECTED_DUPLICATE_PATIENT`、`DEVICE_LOCAL_DATA_CLEARED` 等 12 種動作，沒有用本次建立的 `binding.id`、`patient.id`、`nurseWorkId` 篩選。只有 `BINDING_CREATED` 那一筆（`:338-347`）有綁 `targetId`。
- 問題與觸發情境：開發資料庫累積多次執行後，最近 200 筆裡本來就有上一輪留下的這些動作，所以這一輪即使沒寫出稽核（例如 `BINDING_REJECTED_DUPLICATE_PATIENT` 因重構不再寫入）斷言仍通過；稽核軌跡是 FR-S02 的核心要求。
- 影響：稽核不完整的退化被掩蓋。
- 建議修法：每個預期動作都用本次的 `targetId`／`patientId`／`actorLabel` 篩選後再斷言；harness 提供 `auditFor({ targetId })`。工作量：小。
- 驗證方式：把某個稽核寫入點註解掉後，腳本應失敗。
- **修正（1205，迭代 50）**：harness 加 `auditFor()`（至少一個綁本次資料的條件，否則丟例外）；acceptance、2、3、7、9、15、48 的稽核斷言改綁本次的 targetId、病人、操作者或說明字句加本次之後。照驗證方式實測：拿掉重複綁定的稽核寫入，acceptance 失敗在那一項。細節在實作規格書 4.50

### TEST-09 敏感資料掃描的涵蓋範圍

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小～中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/TEST.md`「TEST-09」
- **修正（1205，迭代 50）**：已修：敏感資料掃描擴大到所有文字檔與更多樣式，截圖改成人工看過登記才准上站，同步前對即將推出去的差異再掃一次；誤判有逐條放行的登記檔。驗收：`verify-iteration50-docs`。細節在實作規格書 4.50，修法細節在私人紀錄

### TEST-10 舊站同步路徑的敏感資料檢查

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/TEST.md`「TEST-10」
- **修正（1205，迭代 50）**：已修：舊的 HackMD 同步路徑保留期間也走同一套敏感資料掃描，產物過期不送，更新筆記不再改動權限；是否退役待決定。驗收：`verify-iteration50-docs`。細節在實作規格書 4.50，修法細節在私人紀錄

### TEST-11 閱讀統計收集端的輸入限制

- 類別：漏洞
- 嚴重度：中
- 信心：很可能
- 工作量：小～中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/TEST.md`「TEST-11」
- **修正（1205，迭代 50）**：已修：收集端加上排隊寫入、每個裝置每日上限與自動封存，產生端只取最近九週並改掉大量資料會崩潰的寫法；**收集端要使用者在 Apps Script 重新部署才生效**。要不要加簽章欄位待決定。驗收：`verify-iteration50-docs`。細節在實作規格書 4.50，修法細節在私人紀錄

### TEST-12 docs:sync 複製工作目錄並自動推送，沒有推前確認

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 位置：`scripts/docs-mirror.mjs:97-126`（`stage` 讀工作目錄）、`:163-181`
- 現況：同步來源是 `docs/` 的工作目錄內容，不是 git HEAD；因此尚未 commit、寫到一半的文件也會被推到公開鏡像。流程是 stage、`git add -A`、印出異動清單、`commit`、`push`，中間沒有互動確認，要先看只能事先加 `--dry-run`。鏡像 clone 的 `origin` 不驗證是否仍是 `REMOTE`；只刪 `docs`、`overrides`、`hooks` 目錄，clone 根目錄的其他未追蹤檔案（例如有人在 `.docs-mirror` 跑過 `mkdocs build` 留下的 `site/`）會被 `git add -A` 一起推上去。
- 問題與觸發情境：流程中斷（例如 stage 後、commit 前失敗）不會留下錯誤狀態，下一輪會 `reset --hard origin/main` 與重新 stage，這一點是安全的；但未追蹤的殘留檔案不在 reset 範圍。使用者規定 docs 改完會自動 push，這份風險是被接受的設計，列為低。
- 影響：未審稿內容可能提前公開；殘留檔案可能被推上去。
- 建議修法：`git add -A` 前先 `git clean -fd`（限鏡像 clone）或改成只 `git add docs mkdocs.yml requirements.txt README.md overrides hooks .github`；同步前檢查 `git status --porcelain -- docs` 有未 commit 變更時提示。工作量：小。
- 驗證方式：在 `.docs-mirror` 根目錄放一個測試檔，同步後確認沒有被推出去。
- **修正（1205，迭代 50）**：`docs:sync` 推送前確認鏡像的來源網址、清掉鏡像 clone 裡的殘留檔、只加入同步範圍內的檔，`docs/` 有未 commit 的變更時提示（不擋）。照驗證方式在本機假遠端實測，殘留檔沒有推出去。細節在實作規格書 4.50

### TEST-13 docs:freeze 的 tag 狀態判斷

- 類別：BUG
- 嚴重度：低
- 信心：已確認（程式碼）；歷史週次實際影響待查證
- 位置：`scripts/docs-freeze.mjs:62-63,83-84,115-121`
- 現況：`existing` 取自本機 `git tag --list`（含尚未推上遠端的本機 tag）；`todo` 是版本歷程裡出現過、但 tag 不存在的所有週次；每個 tag 都打在鏡像的目前 HEAD。
- 問題與觸發情境：（1）`git tag` 成功但 `git push origin <tag>` 失敗（網路、權限）時，本機 tag 留著，下次執行把它當成「凍結版已存在，不動」，遠端永遠沒有該 tag，站台不會建凍結版，也沒有警告（只在失敗當下印了補救指令）。（2）版本歷程裡若有鏡像還沒打過 tag 的更早週次（例如 HackMD 時期的週次），會被打在目前的 HEAD，凍結版內容是現在的而不是當時的。（3）只檢查鏡像是否落後遠端，不檢查私有 repo 的 `docs/` 是否與鏡像一致，docs 改了還沒 `docs:sync` 就跑 freeze，會凍結舊內容，靠人記得「先 sync 再 freeze」。
- 影響：凍結版缺漏或內容不對，凍結版「建立後不再更新」的性質讓錯誤無法修補。
- 建議修法：`existing` 改用 `git ls-remote --tags origin`；打 tag 前列出將建立的週次與目前 HEAD 日期並要求確認；把「`docs-mirror` stage 後與鏡像無差異」當成前置條件（可呼叫 `docs-mirror.mjs --dry-run` 判斷）。工作量：小。
- 驗證方式：手動製造本機 tag 但遠端沒有，執行應重推或中止並說明。
- **修正（1205，迭代 50）**：`docs:freeze` 改以遠端的 tag 判斷凍結版是否已建立，上次推失敗的自動重推；一次多週、比最新凍結版還早的週次、文件還沒同步就凍結都中止並說明；週次先後改看版本歷程的日期。照驗證方式在本機假遠端實測。細節在實作規格書 4.50

### TEST-14 資產產生腳本的防呆不足

- 類別：BUG
- 嚴重度：低
- 信心：已確認
- 位置：
- `scripts/sync-icons.mjs:207-232`：依序寫 patient、nurse 兩個 `icon-data.ts`，若登記表裡某個護理端專用圖示的 svg 檔不存在，`readFileSync` 丟出例外時病人端檔案已被覆蓋、護理端沒有，兩端不同步。`parseSvg`（`:177-191`）只認自我結束的標籤，自畫的 svg 若寫成 `<path ...></path>` 會解析出空陣列，產生一個空白圖示且沒有錯誤。
- `scripts/album-art/build.mjs:23-30`：先刪掉輸出資料夾裡不在清單內的 svg，再渲染；渲染途中（例如 `lib.mjs:98` 的「屬性不在白名單」例外）失敗，舊檔已刪、新檔沒寫完，工作目錄只能靠 git 還原。
- `scripts/zh-tw-data.mjs:103-117`：詞庫文字直接嵌進 TS 樣板字串，詞庫若含反引號、`${` 或反斜線，產生的 `zh-tw-data.ts` 會語法錯誤或被改義；詞庫是人工維護的，目前沒有這類字元。
- `apps/api/scripts/generate-marquee-bundle.ts:101,116`：只要有一則成功就整份覆寫資料檔，其他主題若全部失敗，原本已審過的草稿會被丟掉，只剩今天成功的幾則。
- 可重現性：`generate-icons.mjs` 用 `deflateSync(level 9)`，不同 Node 或 zlib 版本輸出位元組可能不同，造成 png 無謂的 diff；`subset-font.py` 需要 12 MB 的來源字檔（不在版控）與未固定版本的 `fonttools`、`brotli`，結果隨版本可能不同。寫入路徑都在預期的 `apps/*/public` 與 `src/assets` 底下，沒有發現寫到非預期位置；相依工具沒裝時：`subset-font.py` 在 `import fontTools` 就丟出 ModuleNotFoundError（有檔頭說明）、`garden-art-sheet.mjs`、`album-art/build.mjs --sheet` 沒有 shared 的建置就丟出 require 錯誤。
- 影響：只發生在重新產生資產時，後果是工作目錄的資產被弄壞，用 git 可還原。
- 建議修法：先在記憶體中全部產生、驗證完再一次寫檔（或寫臨時檔再 rename）；`parseSvg` 解析不到任何元素時丟出錯誤；樣板字串用 `JSON.stringify` 或跳脫反引號與 `${`；marquee 補一個「只合併不覆寫」模式。工作量：小。
- 驗證方式：在登記表加一個不存在的護理端圖示，執行後兩個 `icon-data.ts` 都不應被改動。
- **修正（1205，迭代 50）**：圖示、相簿圖卡、詞庫資料與跑馬燈草稿的產生腳本改成先全部產生、驗證完才寫檔，中途失敗不留半套；跑馬燈草稿多了只合併不覆寫的模式。照驗證方式實測，兩個 `icon-data.ts` 內容與修改時間都不變。可重現性兩項評估後不做。細節在實作規格書 4.50

### TEST-15 HackMD 腳本的提示字與實際指令不一致

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 位置：`scripts/hackmd-push.mjs:5-8`（寫 `npm run docs:push`，`package.json:155` 實際是 `docs:hackmd:push`）、`scripts/hackmd-freeze.mjs:68`（「接著跑 npm run docs:sync 把內容推上 HackMD」）
- 問題與觸發情境：`docs:sync` 自 1108 起是推公開鏡像 repo，照 hackmd-freeze 的提示操作的人會誤以為在推 HackMD，實際是把內容推到公開鏡像（有敏感掃描擋，風險有限，但意圖不一致）。
- 建議修法：隨 TEST-10 處理（退役則一併刪除），否則改正文字。工作量：小。
- 驗證方式：人工核對。
- **修正（1205，迭代 50）**：HackMD 腳本的說明與提示改成實際的指令名稱（`docs:hackmd`、`docs:hackmd:push`、`docs:hackmd:freeze`），並註明 `docs:sync`／`docs:freeze` 是公開鏡像。驗收：`verify-iteration50-docs` 第 5 步。細節在實作規格書 4.50

### TEST-16 最早的驗收腳本以 UTC 日期建排班

- 類別：BUG
- 嚴重度：低
- 信心：待查證（需看後端對排班日期的規則）
- 位置：`apps/api/scripts/verify-acceptance.ts:181`（`new Date().toISOString().slice(0, 10)`）；對照 `verify-iteration39.ts:158` 用的是 `Intl.DateTimeFormat('sv-SE', { timeZone: 'Asia/Taipei' })`
- 問題與觸發情境：台北時間 00:00～08:00 之間 UTC 日期是前一天，排班日期落在前一天；若後端驗證排班日期（過去日期拒絕、或平板綁定以台北日期判斷「今日療程」），腳本在凌晨執行會失敗或驗到錯的目標。
- 建議修法：統一用台北日期的共用函式（併入 TEST-01 的 harness）。工作量：小。
- 驗證方式：把系統時間假設為台北凌晨 02:00 執行（或單元測試該函式）。
- **修正（1204，迭代 43）**：acceptance、3、13 共 4 處改用台北日期。細節在實作規格書 4.43

### TEST-17 demo:patient 沒有正式環境防呆

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 位置：`apps/api/scripts/demo-patient.ts:70-75,151-165`；對照 `showcase.ts:498-499` 有「NODE_ENV／DEPLOYMENT_ENV=production 拒跑」
- 現況：`demo:patient` 啟動時 `rmSync(dataDir, { recursive: true, force: true })`，`dataDir` 是 `.env` 的 `DATABASE_URL` 所在資料夾底下的 `demo`；子行程環境硬寫 `NODE_ENV: 'development'` 並關閉檢查點（`CHECKPOINT_DISABLE: '1'`）。沒有任何正式環境檢查。
- 問題與觸發情境：`DATABASE_URL` 若是相對路徑或指到非預期位置，刪除的資料夾位置不如預期；在正式主機上誤執行會在資料資料夾旁開出一個帶展示密碼流程的後端。範圍受限於 `demo` 子資料夾與埠 3100／8091／5183／5184，影響低。
- 建議修法：照 `showcase.ts` 加正式環境拒跑；刪除前確認 `dataDir` 的最後一段是 `demo` 且位於 `DATABASE_URL` 的資料夾之下。工作量：小。
- 驗證方式：設 `DEPLOYMENT_ENV=production` 執行應被拒絕。
- **修正（1204，迭代 43）**：正式環境設定拒跑，刪資料夾前確認路徑。細節在實作規格書 4.43

## 最佳化機會

### TEST-O1 抽出共用驗收函式庫（harness）

- 位置：`apps/api/scripts/lib/`（已有 `questionnaire.ts`）、`scripts/lib/`（新）
- 依據：47 支 TS 與 55 支 mjs 各自複製輔助函式（TEST-01）；37 次刻意改動紀錄。
- 做法：`harness.ts` 提供 `step`／`assert`／`note`／`expect`／`call`／`ok`／`waitFor`／`finish()`；`fixtures.ts` 提供合成資料；`BASE` 取得與環境防呆（TEST-06）一次寫好。新腳本一律用，舊腳本碰到才換。
- 工作量：中。預期效益：往後每次迭代的驗收腳本約減少一半行數，假通過寫法有統一出口。

### TEST-O2 `verify:all` 分層入口與臨時環境

- 位置：`scripts/verify-all.mjs`（新）、`package.json`
- 依據：TEST-04；`demo-patient.ts`、`verify-iteration3.ts` 已有起臨時後端的做法；`check-all.mjs` 已是「每支都跑完再一起算帳」的好範本。
- 做法：靜態層、API 層、Docker 層三個旗標；每支只跑一次，移除巢狀回歸；API 層自己起臨時資料庫與臨時後端（固定帳密）；結束印通過／略過／失敗總表。再加最小 GitHub Actions 跑靜態層與 `docs:check`。
- 工作量：中。預期效益：有一個指令回答「現在整體是不是綠的」，也不再需要 `.env` 管理者密碼（TEST-06）。

### TEST-O3 為純函式補 `node:test` 單元測試

- 位置：`packages/shared/src`（規則、績效、遊戲化 `applyGardenAction`、`routeHelpRequest`、`marqueeLengthProblem`、Hb 假名化等）、`apps/api/src` 內 `hospital-api.format.ts` 這類純函式
- 依據：目前這些邏輯是被 TEST-02 的正規表示式或 API 腳本間接碰到；`verify-iteration24.mjs` 已經在直接呼叫 `shared.applyGardenAction`，證明可直接測。
- 做法：用 Node 內建 `node:test`（不新增相依，符合 DEP 對相依的限制），放 `packages/shared/test/*.test.mjs`，讀 `dist`（搭配 TEST-05 的過期檢查）；先把現有 `verify-iteration*.mjs` 裡直接呼叫 shared 的段落搬過去。
- 工作量：中。預期效益：臨床規則與績效計算有細粒度、毫秒級的回歸保護，失敗時直接指出函式。
- **修正（1205，迭代 50）**：`packages/shared/test/` 6 支 80 項 `node:test`（求助分流與倒數、當地日期、規則與常模、績效與勞動條件、四款遊戲、假名化），`npm run test:unit` 約 0.6 秒、接進 gate。後端的指標算式（`metric-calc.ts`）不在 shared，讀不到，路線待決定。細節在實作規格書 4.50

### TEST-O4 求助、登入、綁定的競態與越權測試

- 位置：新增 `apps/api/scripts/verify-hardening.ts`（或併入 O1 之後的新腳本）
- 依據：TEST-07。
- 做法：表格驅動的越權測試（讀 Nest 路由清單，對每個端點以最低角色呼叫並預期 403／401）、求助重送冪等、同時接手、離線補送順序、改密碼與登出後權杖。
- 工作量：中。預期效益：最高風險路徑的退化第一時間被抓到。
- **修正（1205，迭代 50）**：同 TEST-07：`verify-iteration50-hardening`、`-races` 兩支。細節在實作規格書 4.50

### TEST-O5 閱讀統計收集端的限額與增量讀取

- 位置：`scripts/readership/collector.gs`、`scripts/docs-readership.mjs:88-99`
- 依據：TEST-11：每次產生都取回全部歷史、再只用最近八週。
- 做法：`doGet` 加 `since` 參數、`LockService`、每 `v` 每日上限、列數上限與自動封存。
- 工作量：小。預期效益：產生時間不隨歷史成長，毒化成本提高。
- **修正（1205，迭代 50）**：同 TEST-11：增量讀取、排隊寫入、每日上限、自動封存都做了；20 萬筆產生約 1 秒（以前堆疊溢位）。收集端要重新部署才生效。細節在實作規格書 4.50

## 版本歷程

| 定版                                                                                         | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1209                                                                                         | 2026-12-09 | TEST-01～17 與 TEST-O3～O5 補上修正紀錄：迭代 43 做完共用 harness、`verify:all` 分層與 `npm run gate`、`loadShared()` 擋過期 dist、API 驗收擋非本機與正式環境、台北日期與刪資料夾防呆；迭代 50 做完 CI（GitHub Actions 跑 gate）、恆真斷言與截取改 `mustMatch`、`auditFor()` 綁本次資料、越權表與競態兩支新驗收（找到五個產品問題同迭代修好）、`npm run test:unit` 80 項、文件工具敏感資料掃描與 `docs:sync`／`docs:freeze` 防呆、產生腳本先驗證再寫檔；TEST-01 剩下定為碰到才換，Playwright 與 `metric-calc` 路線待決定 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-arch-testing-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之六之二（驗收腳本、測試架構與工具腳本）完整版，共 17 則（中 11、低 6）與最佳化 5 則，沒有重大或高；沒有單元測試、CI 與一鍵全跑，靜態驗收比對原始碼文字而非行為，API 驗收沒有擋誤連正式環境；文件工具三則牽涉安全細節，只列主題                                                                                                                                                                                                                                                                 |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
