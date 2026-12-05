# 實作規格書 4.48 迭代 48：伺服器、容器與設定（全專案稽核 G7）

上層文件：《[實作規格書](../../implementation-spec.md)》第 4 章

## 摘要

- 來源：1205 使用者指示把《[全專案稽核與修正規劃](../../../notes/project-audit.md)》第 4 節「G 批明細」排成迭代，G7（伺服器、容器與設定）編成迭代 48，在獨立 clone 與迭代 47 同時做
- 4.48（1205 規劃、完成）：17 則做完；DEPLOY-04 剩下、DEPLOY-O1 評估後不做；DEPLOY-15 只有後端（本來就有）；完整 CSP 先只回報
- 設定：compose 補列 14 個漏列的設定值（含稽核點名的七個），`check:container` 加三方對齊檢查（程式讀的、compose 帶的、部署範本有格子）
- 伺服器：本文上限只對兩條匯入放寬、helmet 逐項明寫、病人端轉送收尾、雙協定入口第一位元組逾時、網頁安全標頭、床邊對話開關擋端點、被拒絕的存取寫稽核（節流）、正式環境 `JWT_SECRET` 至少 32 位元組
- 容器：唯讀根目錄與資源上限、api 健康檢查、閘道獨立網路、版本標記取映像標籤、磁碟量取資料庫與備份目錄較小者、Node 20 → 24 與基底映像釘摘要、Python 相依帶雜湊、`.dockerignore` 涵蓋子目錄
- 沒有 schema 變更；新增兩個稽核動作（179 種）；一批新環境變數都有預設
- **院內換版要重建全部映像**，換版前確認 `JWT_SECRET` 至少 32 位元組
- **待決定**：完整 CSP 何時改強制、要不要另開迭代升 Prisma 7、記憶體上限的實際值

## 4.48 迭代 48：伺服器、容器與設定（1205 新增，1205 完成）

> 來源：1205 使用者指示照稽核母文件第 4 節「G 批明細」排迭代。G7 是「伺服器、容器與設定」（之二第 2、7、8 批剩下），另含迭代 45、46 的七個設定值沒進 `docker-compose.yml`（院內改 `.env` 不生效）。牽涉安全細節的各則，公開文件只寫主題與結論，修法細節在私人 repo 的 `deploy/records/1201-project-audit/`。

**範圍與做法**：

| # | 編號 | 主題 | 做法 |
|---|---|---|---|
| 1 | 七個設定值（＋同類漏列） | compose 漏列 | 實際漏列 14 個：迭代 46 的三個 SQLite 設定、迭代 45 的 AI 工作三個與 SOP 逾時、迭代 44 的登入與閒置五個、`LLM_MOCK_LATENCY_MS`、`SPEECH_GATEWAY_HEALTH_TIMEOUT_SECONDS`。api 環境逐一加 `VAR: ${VAR:-}`（空白＝程式內建預設，預設值只留程式一處）；部署範本加留空的格子與預設值說明 |
| 2 | DEPLOY-14 | 範本對齊與 JWT 強度 | 部署範本補語音閘道一節；`.env.example` 補齊語音閘道、院方資料、外殼最低版本、模擬部署；正式環境 `JWT_SECRET` 少於 32 位元組拒絕啟動（訊息不印金鑰，開發機不擋） |
| 3 | SEC-07 | 床邊對話逐字稿端點 | 整個控制器掛「床邊對話記錄」開關，關著時兩支端點 404「此功能未啟用」；護理端畫面不受影響 |
| 4 | SEC-08 | 病人端 `/api/` 轉送 | 平板中斷請求時關掉上游連線；上游閒置逾時涵蓋推送心跳與床邊錄音最長時間 |
| 5 | SEC-10 | 本文上限 | 新檔 `app-setup.ts`（`main.ts` 與驗收共用）：只對臨床數值檔案匯入、班表匯入放寬，其餘照舊；超過回 413 中文；臨床數值匯入超量訊息改中文「檔案超過 2 MB 上限，請分批匯入」 |
| 6 | SEC-16（剩下） | 被拒絕的存取寫稽核 | 權限與唯讀角色守衛寫 `ACCESS_DENIED`、平板金鑰守衛寫 `DEVICE_AUTH_FAILED`；同一人同一路由同一理由 10 分鐘一筆、期間次數併進下一筆；只記方法與路由樣式；寫不進去照樣回 403／401 |
| 7 | SEC-17、DEPLOY-16 | 靜態伺服器 | 雙協定入口加第一位元組逾時；網頁強制幾項不影響載入的安全標頭（不准被框起來、不載入外掛物件、不送來源網址），**完整 CSP 先以 Report-Only 送出**；護理端的後端來源由 `STATIC_CSP_CONNECT_SRC`（compose 自動帶）進允許清單 |
| 8 | SEC-O3（剩下） | helmet 明寫 | API 的 helmet 選項逐項寫明；HSTS 不送，與稽核第 6 節第 2 題（傳輸加密）一起決定 |
| 9 | DEPLOY-07、DEPLOY-O3 | 版本標記 | compose 把 `HD_IMAGE_TAG` 傳進 api 環境與建置參數，另收選填的 `HD_GIT_COMMIT`；映像寫 OCI 版本與 revision 標籤；健康檢查、啟動日誌、`db:update` 的版本優先取映像標籤，沒有退回 package.json |
| 10 | DEPLOY-08 | 磁碟下限 | 資料庫狀態量資料庫目錄與備份目錄、取可用空間較小者（實測：以前回報虛擬磁碟上限 926 GB，現在 48.2 GB）；兩者不在同一顆磁碟時仍不完整 |
| 11 | DEPLOY-09 | 容器硬化 | 各服務唯讀根目錄＋`/tmp` 記憶體檔案系統、去掉全部權能、不准提權、日誌輪替；記憶體上限 `HD_API_MEM_LIMIT`（2g）、`HD_WEB_MEM_LIMIT`（512m）、`HD_GATEWAY_MEM_LIMIT`（1g）；api 健康檢查，兩個網頁服務等 api 健康才啟動；兩個閘道改在獨立網路 `hd-tablet-care-gateways`（不是 internal，閘道要連院內推論端點）。資料取出只加後兩項、外殼建置不動 |
| 12 | DEPLOY-12 | `.dockerignore` | 補子目錄的 `.env`、資料庫檔、裝置金鑰檔與幾個產物資料夾；`check:container` 要求這些樣式 |
| 13 | DEPLOY-O2 | 守門腳本讀合併設定 | `check:container` 依 compose 合併規則合出四種疊加組合再檢查繫結、資料卷、金鑰與權限；院方資料夾要求只掛 api 且唯讀；有疊加檔沒列進組合就擋。不用 `docker compose config`（`check:all` 要能在沒有 Docker 的機器上跑） |
| 14 | DEPLOY-05 | Node 主版號與釘選 | 映像改 Node 24 LTS（維護到 2028-04）並釘摘要；兩個閘道與外殼建置的基底也釘摘要；兩份 Python `requirements.txt` 改帶雜湊（版本與原本逐一相同）；根 `package.json` engines 改 `>=24.0.0`；`check:container` 要求每個 FROM 帶摘要、Python 相依帶雜湊 |
| 15 | DEPLOY-15 | 時鐘漂移 | 只做後端那一半：`/api/health` 迭代 43 起已回 `serverTime`；護理端、病人端比對裝置時間差並提示要改畫面，另排 |

**新設定值**（空白＝程式預設，換版不必填）：

| 設定值 | 預設 | 說明 |
|---|---|---|
| `HD_GIT_COMMIT` | 空白 | 選填；建置時寫進映像，日誌與 `db:update` 會印 |
| `HD_API_MEM_LIMIT`、`HD_WEB_MEM_LIMIT`、`HD_GATEWAY_MEM_LIMIT` | 2g、512m、1g | 容器記憶體上限；實際值待與資訊室議定 |
| compose 補列的 14 個 | 唯讀連線 3、交易等候 10000 ms、交易本體 15000 ms、AI 工作總時限 10m、最多 3 次模型、巡檢 30s、SOP 60s、連錯 5 次暫停 5m、每來源每分鐘 30、登入階段閒置 30m、畫面閒置 15 分鐘、mock 延遲 1200 ms、語音健康檢查 5 秒 | 以前院內寫在 `.env` 不生效，現在生效 |
| `STATIC_CSP_CONNECT_SRC` | compose 自動帶 `HD_PUBLIC_API_URL` | 護理端網頁服務；不必手填 |
| `HD_BUILD_COMMIT`、`TS_NODE_TRANSPILE_ONLY` | 映像自帶 | 不必手填；後者讓容器裡的還原指令在記憶體上限下跑得動 |

**評估後不做**：

| 編號 | 理由 |
|---|---|
| DEPLOY-04 剩下 | `npm audit --omit=dev` 剩 11 則，修法全要升主版號：Prisma 一系要升 Prisma 7（等於資料層一次大改），exceljs 一系 `npm audit` 給的修法是降到 3.4.0、不採用；都不在請求路徑上 |
| DEPLOY-O1 執行映像瘦身 | 部署手冊 6 處容器裡的還原指令會變，是退版的關鍵路徑，要手冊同步改並另做一次演練；這次先加 `TS_NODE_TRANSPILE_ONLY` 讓現行指令在記憶體上限下可用 |
| DEPLOY-09 的 CPU 上限、閘道呼叫端驗證 | 主機核心數未知；閘道驗證要改閘道程式與設定，另排 |

**待決定**：

| 題 | 現在的做法 |
|---|---|
| 完整 CSP 何時改強制 | 先 Report-Only；要在開發機兩個 PWA 與平板外殼實機看主控台沒有違規（院內演練時一併看） |
| 要不要另開一個迭代升 Prisma 7 | 不升；剩下的 11 則不在請求路徑上 |
| 記憶體上限的實際值 | 預設 2g／512m／1g，依院內主機記憶體與資訊室議定 |
| 時鐘漂移的畫面提示（DEPLOY-15 前端） | 沒做；病人端送出的時間迭代 47 已改用伺服器時鐘 |

**換版注意事項**（院內）：

- **重建全部映像**：Node 20 → 24、基底釘摘要、兩個閘道改帶雜湊安裝（建置時要連得到 Docker Hub、Debian、npm、PyPI，與以前相同）；`build` 之後 `up -d`
- 換版前確認 `.env` 的 `JWT_SECRET` 至少 32 位元組（照範本產生的 48 位元組沒問題）；太短新版 api 起不來，要重新產生、所有人重新登入
- 第一次 `up` 會多建一張網路 `hd-tablet-care-gateways`；`docker ps` 的 api 顯示 `(healthy)`，護理端、病人端的網頁服務等 api 健康才啟動（第一次最多約 60 秒）
- 選填：`.env` 加 `HD_GIT_COMMIT`（`git rev-parse --short HEAD`）與記憶體上限三格
- 被拒絕的存取多寫兩種稽核（每人每路由 10 分鐘最多一筆），稽核軌跡會看得到
- 部署手冊要跟著改的（演練範例的初始密碼字面值、build 前核對 tag 與填 commit、磁碟下限的量法）由部署手冊那一冊收

**代價與注意**：

- 容器根目錄唯讀：要在容器裡寫檔只能寫 `/tmp` 或掛載的資料卷；資料取出的快照放 `/tmp`，那一個服務不唯讀
- `@types/node` 仍是 22（升了要另看型別），不影響執行；openssl 仍由 apt 安裝、不釘版本，讓 Debian 安全更新進得來
- 新增 `express` 為 api 的直接相依（與 platform-express 鎖定的同版），用來做路由專用的本文解析

**排在哪裡**：沒有相依，與迭代 47 同一個 tag 進院；但這一版要重建映像、確認 `JWT_SECRET` 長度，換版步驟比 40～47 多。

**驗收現況（1205）**：47～51 一起回歸（1205，工作目錄＝迭代 47、48、49、51 全部，還沒接迭代 52）：`npm run gate` 通過 65、略過 1、失敗 2——`verify:iteration19`（「病人端不碰」的比對字元寫壞）、`verify:iteration32`（院方檢驗「取最後一筆」搬到 hospital-files.ts 後靜態比對沒跟上），兩支修好後單獨重跑全過；在這之前迭代 47 原樣（d698828）的 gate 紅的 7 支（DTO 契約、`verify:iteration11`、`18`、`18-1`、`19`、`31`、`43`）也已修好。`npm run verify:all -- --api` 通過 53、失敗 3——`verify:iteration45:api`（45-export 讀登記檔沒先把 CRLF 換成 LF）與 `verify:iteration15:api`（後端啟動 5 秒後自己抓的那一輪撞上換情境）是驗收寫法，修好後單獨重跑全過；`verify:iteration51:api` 1 項紅照下面迭代 51 的說明。接上迭代 52 之後的 gate 重跑因開發機記憶體不足被停下，沒有結果（1205 晚更新：之後接上迭代 50、52 的 `npm run gate`（`e6c0567`）通過 69、略過 2、失敗 0；最終完整 `verify:all -- --api` 的紅燈只剩環境前提與夜間時段，見 4.50「驗收現況」）。迭代 48 自己的 clone 上：`npm run gate` 通過 64、略過 2、失敗 0；`verify:all -- --api` 多紅的 `verify:iteration48:api`（乾淨 clone 沒有 `.env` 時缺 `JWT_SECRET`）已修、`verify:iteration15:api`（打模擬院方 API 一次 `fetch failed`）重跑通過，其餘紅的與基準相同。新的驗收：`verify:iteration48`（靜態 49 項：`check:container` 新八項、十種「把設定改壞」都被擋、版本標記、程式面修正、Node 24）、`verify:iteration48:api`（行程內起後端 53 項：本文上限、helmet、床邊對話開關、拒絕稽核與節流、JWT 強度、轉送收尾、第一位元組逾時與網頁標頭；沒有 openssl 時雙協定那項略過）全過。Docker 實測：Node 24 唯讀容器的遷移、啟動、健康檢查、立即備份、`db:update`、還原都成功。沒跑：分冊 bf 系列的院內項（重建映像、CSP 主控台）

**腳本改動**：`verify:iteration13` 的 Python 鎖版本判斷配合帶雜湊的寫法改，見《[既有驗收腳本的刻意改動紀錄](../../implementation-spec-script-changes.md)》第四十六次。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
