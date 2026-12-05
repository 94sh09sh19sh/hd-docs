# 實作規格書 4.43 迭代 43：之後每一批都有回歸可靠（全專案稽核批次 C）

上層文件：《[實作規格書](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/index.md)》第 4 章

## 摘要

- 來源：1204 使用者指示「排迭代並修正全專案稽核修正 C」，把《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》第 4 節的批次 C 編成迭代 43
- 4.43（1204 規劃、完成）：照《[之六](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)》建議修正順序第 1、2、4、5 批做 ARCH-O4、ARCH-10、TEST-04、TEST-05、TEST-O2、TEST-06、TEST-17、TEST-01、TEST-O1、TEST-16、ARCH-02、ARCH-O2、ARCH-03、ARCH-O3，順手修 NADMIN-01 的 DTO 部分
- 動手前照完整版的「驗證方式」重現：全部成立；ARCH-02 的「改完 build 就會報缺 hint」不成立（選填欄位 `implements` 不檢查），改由鍵集合比對抓
- 一鍵入口：`npm run gate`＝建 shared → 型別檢查（含後端驗收腳本與兩個前端）→ `check:all` → 全部靜態驗收；`npm run verify:all` 照清單分靜態、API、Docker 三層，API 層自己起臨時後端與臨時資料庫，每支只跑一次
- 驗收防呆：打外部後端的 30 支 API 驗收在送帳密前擋非本機、登入後擋正式環境；還原失敗不再吞掉；共用函式庫 `harness.ts` 會記下暫改的設定，中途被殺下次自動復原
- 契約：135 個 DTO 全部綁 shared 型別或註明沒有契約，`check:all` 多一支鍵集合比對；查出 1 個會 400 的不一致（NADMIN-01）並修好
- 錯誤與日誌：Prisma 唯一鍵衝突回 409、找不到回 404、未知錯誤回 500，訊息一律中文、帶識別碼；每個回應有 `X-Request-Id`，伺服器一行一個請求的結構化日誌（只記路由樣板，不記病歷號與查詢參數）；`/api/health` 多回版本與資料庫延遲
- 驗收：`verify:iteration43`（DTO 比對）、`verify:iteration43:api`（防呆與錯誤處理，兩支腳本）通過；`gate` 全綠，API 層 49 支全過（第一輪抓到過濾器丟欄位與臨時環境傳錯變數兩件，修好重跑），細節在「驗收現況」

## 4.43 迭代 43：之後每一批都有回歸可靠（1204 新增，1204 完成）

> 來源：1204 使用者指示「排迭代並修正全專案稽核修正 C，請善用多對話與子代理」。批次 C 的目標是「之後每一批都有回歸可靠」（稽核第 4 節），範圍照之六「建議修正順序」第 1、2、4、5 批；第 3 批（平板改推送）屬批次 F，第 6～9 批不在這一批。各則的現況與觸發情境在《[之六之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-structure-detail/index.md)》《[之六之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-testing-detail/index.md)》。這批不動相依套件與 Docker，四個子代理在同一個工作目錄分檔案做，主對話整合與回歸。

**重現（1204，動手前）**：

| 編號    | 怎麼重現                                                               | 結果                                                                                                                                                                     |
| ------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ARCH-10 | 讀 `tsconfig.build.json` 與根指令                                      | `nest build` 排除 `scripts`，沒有任何指令型別檢查腳本，成立；第一次跑 `tsc --noEmit` 含腳本是 0 錯                                                                       |
| TEST-05 | 改 shared 一個常數不重建，跑靜態驗收                                   | 照樣讀到舊值、沒有警告，成立；當時工作目錄的 dist 本來就是舊的                                                                                                           |
| TEST-04 | 數巢狀回歸                                                             | 41 個迴圈加 7 處單支呼叫（稽核寫 17 支），成立；`verify:iteration42` 單跑 7 分 25 秒，其中自己的部分 1.1 秒                                                              |
| TEST-06 | 起一個 `/ops/runtime` 回正式環境的假後端，拿 `verify-iteration39` 去跑 | 登入後照樣註冊護理師、讀功能旗標，成立；12 支在 `finally` 吞掉還原失敗                                                                                                   |
| TEST-16 | 讀程式                                                                 | acceptance、3、13 共 4 處用 UTC 日期，後端以主機時區算「今天」，成立                                                                                                     |
| TEST-17 | 讀程式                                                                 | `demo:patient` 沒有正式環境檢查、刪資料夾前不確認路徑，成立                                                                                                              |
| TEST-01 | 數重複                                                                 | 51 支 `verify-*.ts` 各自宣告 `step`／`assert`，9 支各自寫台北日期，成立                                                                                                  |
| ARCH-02 | 盤點 DTO 與 shared 介面                                                | 135 個 DTO（稽核寫 134，另有 63 個寫在 controller／module 檔）、綁型別的 0 個，成立；**NADMIN-01 還在**：`UpsertHelpResolutionOptionDto` 沒有 `hint`，停用／啟用一定 400 |
| ARCH-03 | 行程內起後端，同一病歷號建兩次                                         | 第二次 500、英文訊息、沒有識別碼與存取日誌，成立                                                                                                                         |

**範圍**：

| #   | 編號                      | 改什麼                 | 43                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --- | ------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | ARCH-10、ARCH-O4          | 型別檢查入口           | `npm run typecheck`：建 shared → `tsc --noEmit -p apps/api/tsconfig.json`（含 `apps/api/scripts`）→ 兩個前端；`--incremental false` 不在 dist 留檔                                                                                                                                                                                                                                                                                                                            |
| 2   | TEST-04、TEST-O2、ARCH-O4 | 一鍵回歸               | `scripts/verify-all.mjs`＋清單 `scripts/verify-manifest.mjs`：每個 `verify:*` 指令登記層別與前提（Docker、模擬院方、Python、模型、時段），清單與 `package.json` 對不上就一開頭停；缺前提列「略過」不算失敗；結束印總表與結束碼。`npm run gate`＝`typecheck`＋`verify:all --static`（第一支是 `check:all`）                                                                                                                                                                    |
| 3   | TEST-04                   | 巢狀回歸               | 子腳本帶 `VERIFY_NO_REGRESSION=1` 時略過自己重跑前面腳本的那段（`scripts/lib/nested-regression.mjs`）；單獨執行時照舊                                                                                                                                                                                                                                                                                                                                                         |
| 4   | TEST-06、TEST-O2          | API 層的臨時環境       | `scripts/lib/temp-api.mjs`：repo 旁的暫存資料夾、全新遷移的資料庫、固定的管理者帳密（`VERIFY_ADMIN_*`，與 `.env` 的管理者密碼脫鉤）、3310 埠；需要院方資料的那批另起模擬院方 API（8190 埠）；結束關行程、刪資料夾；灌測試資料會覆寫的平板金鑰檔先備份、跑完放回                                                                                                                                                                                                               |
| 5   | TEST-05                   | shared 過期            | `scripts/lib/shared-dist.mjs` 的 `loadShared()`：`packages/shared/src` 比 dist 新就中止並說明；37 支直接讀 dist 的靜態腳本與資產腳本改用它                                                                                                                                                                                                                                                                                                                                    |
| 6   | TEST-01、TEST-O1          | 共用函式庫             | `apps/api/scripts/lib/harness.ts`（`step`、`assert`、`call`、`ok`、`expectStatus`、`waitFor`、`finish`、管理者登入、`taipeiDate`）與 `fixtures.ts`（核准護理師、合成病人、綁好的平板）；`scripts/lib/harness.mjs` 給根目錄靜態腳本。`verify-iteration39.ts` 改用它（通過項數不變）；其餘舊腳本碰到才換                                                                                                                                                                        |
| 7   | TEST-06                   | 環境防呆               | 送帳密前：主機不是 localhost／127.0.0.1／::1 就中止（`VERIFY_ALLOW_REMOTE=1` 才放行）；登入後：`/ops/runtime` 是正式環境、或讀不到就中止，沒有繞過的開關。打外部後端的 30 支 API 驗收全部加上；自己起後端的不必                                                                                                                                                                                                                                                               |
| 8   | TEST-06                   | 殘留設定               | `harness.temporarily()` 暫改設定前把復原請求記在 `apps/api/scripts/.verify-journal/`，復原成功才刪；下次同名腳本登入後照紀錄復原。舊腳本 11 支 18 處吞掉的還原失敗改成印警告                                                                                                                                                                                                                                                                                                  |
| 9   | TEST-16                   | 台北日期               | acceptance、3、13 的 4 處改 `taipeiDate()`                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 10  | TEST-17                   | `demo:patient`         | 正式環境設定拒跑；刪資料夾前確認是 `DATABASE_URL` 資料夾底下、最後一段是 `demo`                                                                                                                                                                                                                                                                                                                                                                                               |
| 11  | ARCH-02、ARCH-O2          | DTO 綁契約             | 135 個 DTO：123 個 `implements` shared 型別（shared 新增 42 個請求與查詢型別、既有 2 個各補 1 欄）、9 個遊戲動作 DTO 對應聯集型別改用註解指定、3 個註明沒有契約（只給腳本用或基底類別）；兩個前端請求本文加 `satisfies`                                                                                                                                                                                                                                                       |
| 12  | ARCH-O2                   | 鍵集合比對             | `scripts/check-dto-contract.mjs`（TypeScript 編譯器 API，讀 shared 原始碼）：兩邊欄位名稱、必填與否要一致，沒綁也沒註解的也報；掛進 `check:all`                                                                                                                                                                                                                                                                                                                               |
| 13  | NADMIN-01（DTO 部分）     | 求助處理選項停用／啟用 | DTO 補 `hint`（選填、200 字以內，與內容模組的小字相同），按鈕不再 400                                                                                                                                                                                                                                                                                                                                                                                                         |
| 14  | ARCH-03、ARCH-O3          | 全域例外過濾器         | `common/filters/all-exceptions.filter.ts`：Nest 的例外照原樣回（物件形式的本文其餘欄位也照回，例如語音補段 409 的 `missing`、AI 被擋 403 的 `blockReason`；全量回歸時 `verify:iteration34:api` 抓到第一版漏了這點）；`P2002`→409「這筆資料已經有人建立了，請重新整理後再試」、`P2025`→404、其餘→500「伺服器發生錯誤，請稍後再試；回報時請附上識別碼 …」，不帶內部訊息；回應形狀照舊 `{statusCode, message, error}` 另加 `requestId`。既有 13 個自己接唯一鍵衝突的地方行為不變 |
| 15  | ARCH-03、ARCH-O3          | 請求識別碼與存取日誌   | `common/middleware/request-context.middleware.ts`（中介層，守衛擋下的 401／403 與找不到的路由也涵蓋）：帶入的 `X-Request-Id` 格式合理就沿用，否則產生；回應標頭帶回、CORS 開放讀取；一個請求一行 JSON（時間、識別碼、方法、路由樣板、狀態碼、耗時、護理師 ID 或平板序號），不記查詢參數、本文、實際路徑；健康檢查不記，串流只記建立                                                                                                                                           |
| 16  | ARCH-O3                   | 健康檢查               | `/api/health` 回 `status`、`serverTime`、`version`、`dbLatencyMs`；在唯讀連線跑一次 `SELECT 1`，失敗或超過 3 秒回 503、`status: degraded`；不回其他設定、不回是否正式環境。手冊看的 `{"status":"ok",…}` 照舊相容                                                                                                                                                                                                                                                              |

**代價與沒做的**：

- 根目錄 `.mjs`（含正式環境用的 `data-export.mjs`、`db-update.mjs`）沒有型別檢查：要開 `checkJs`，第一次會冒出大批錯，ARCH-10 這部分仍是缺口
- CI（GitHub Actions）沒做：`gate` 先在開發機跑，之後要開 CI 直接搬
- 舊驗收腳本沒有全部改用共用函式庫（TEST-01 建議碰到才換），新腳本一律用
- 壞掉的 JSON 本文仍回英文 400、沒有識別碼：那是 Express 解析本文時在全域過濾器之前回的，要動 `main.ts` 的本文解析；驗收腳本不走 `main.ts`，留待之後
- 健康檢查的 503 降級路徑沒有實測（行程內沒有安全的方式弄壞資料庫）
- 存取日誌沒有開關或取樣，量約等於請求數；容器日誌輪替照《部署規範》
- NADMIN-01 的 service 部分：新增選項時代號撞到既有選項，那一筆的小字會被清掉且不提示，屬之三第 1 批，另排
- 前端組查詢字串的呼叫多半是樣板字串，只有 `rangeQuery` 綁上查詢型別；後端查詢 DTO 已綁
- 驗收清單要跟著 `package.json`：之後每新增一個 `verify:*` 指令，要在 `scripts/verify-manifest.mjs` 加一列，否則 `verify:all` 一開頭就停

**排在哪裡**：沒有相依。院內看得到的只有錯誤訊息變中文、多一行存取日誌、健康檢查多兩個欄位，與 40、41、42 同一個 tag 進院即可；其餘是開發機的工具。之後每一個迭代收尾先跑 `npm run gate`（hd-docs 收尾流程已加）。

**驗收現況（1204）**：`npm run gate` 型別檢查（後端含驗收腳本、兩個前端、shared）0 錯，`check:all` 與靜態驗收 62 支通過，略過 2 支（`verify:iteration37` 這台 Python 沒裝 AI 閘道相依；`verify:iteration40` 是 40-patient＋40-nurse 的組合、各自已跑）；`verify:iteration43` 一開始紅在 hint 上限（80 改 200 後腳本跟著改），重跑通過。`npm run verify:all -- --api` 49 支：第一輪 44 過、5 紅，全是這次的問題、不是舊功能退步——`verify:iteration34:api`、`3`、`5`、`6` 紅在全域過濾器第一版把例外本文的自訂欄位（`missing`、`errors`、`blockReason`）丟掉，修好並在 `verify:iteration43:api` 補一案；`verify:iteration7` 紅在臨時環境把只給臨時後端用的 `SQLITE_SYNCHRONOUS=NORMAL` 傳給了腳本（腳本在行程內模擬正式設定被 DEP 規範擋下），`temp-api.mjs` 改成不傳。重建後重跑五支全過（`5` 要與 `4` 同一輪，靠 `4` 灌的測試資料）。`verify:iteration13:api`（Docker）這次沒跑。

**已知、不是這次造成的**：`verify:iteration4` 第 8 步「預填文字照病人自述原樣組出」在全新臨時環境單跑時紅、全量時過：預填文字是代號（`Q_DIZZY（SEVERE）`）而不是題目文字。題目文字來自 `content-label.service.ts` 快取 30 秒的代號對照；這次對症狀 DTO 只加型別綁定，不影響執行。屬順序相依的既有問題，另排（歸稽核批次 G）。**1205 迭代 50 重測不成立**：全新臨時環境單跑 3 次都過，推測迭代 46 代號對照快取改寫時順手修掉，見《[4.50](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-50-iteration-50/index.md)》。

______________________________________________________________________

[← 回實作規格書](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
