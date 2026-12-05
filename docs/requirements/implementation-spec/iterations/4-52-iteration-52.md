# 實作規格書 4.52 迭代 52：護理端改加密傳輸、伺服器憑證到期警示、外殼來源核對（全專案稽核 G1 傳輸加密那一半）

上層文件：《[實作規格書](../../implementation-spec.md)》第 4 章

## 摘要

- 來源：1205 使用者答稽核母文件第 6 節第 2 題（護理端與後端改加密傳輸，憑證沿用平板端 shell-builder 的院內 CA，到期警示一起做），把 G1 的傳輸加密那一半編成迭代 52，在獨立 clone 做；帳號那一半是迭代 51
- 4.52（1205 規劃、完成）：SEC-01（＝DEPLOY-01）、DEPLOY-10、PAT-13（＝DEPLOY-13）、SEC-15（＝PAT-20）、NCORE-16 共八則
- 護理端比照病人端：nurse-web 以同一張伺服器憑證走 HTTPS、把 `/api/` 轉給 api，護理端前端改同源呼叫；api 的埠只綁主機本機
- 憑證：可多簽護理站用的名稱（`HD_TLS_EXTRA_NAMES`）；靜態服務每小時看憑證檔、換了就換上；後端連上兩個靜態服務讀到期日，護理端「資料庫與備份」60 天黃、30 天紅
- 外殼：`shell.pin` 加 `SHELL_COMMIT`，tag 被移動就建置失敗；佈建時以護理端「新增裝置」頁（HTTPS）的 SHA-256 核對下載的 APK
- 2 條新路由（259 條）；沒有遷移、沒有新稽核動作；`packages/shared` 只有加法
- **院內換版**：護理站電腦先匯入院內 CA、護理端網址改 `https://`、`.env` 清 `CORS_ORIGINS` 與 `HD_PUBLIC_API_URL`、重建映像與 shell-builder
- **待決定**：HSTS 維持不送、完整 CSP 何時改強制、外殼 repo 要不要啟用 Gradle 相依驗證

## 4.52 迭代 52：護理端改加密傳輸、伺服器憑證到期警示、外殼來源核對（1205 新增，1205 完成）

> 來源：1205 使用者答稽核母文件第 6 節第 2 題。這一題推翻實作規格書 4.10 第 1 點的「護理端不動」：護理端改成與病人端同一種做法，SRS 第 6 章「所有 API 呼叫需 TLS 加密」從此兩端都做到。牽涉安全細節的各則（SEC-01、DEPLOY-01、SEC-15、DEPLOY-13、DEPLOY-10），公開文件只寫主題與結論，細節在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`、`DEPLOY.md`。

**範圍與做法**：

| # | 編號 | 主題 | 做法 |
|---|---|---|---|
| 1 | SEC-01（＝DEPLOY-01） | 護理端與後端改加密傳輸 | compose：nurse-web 以伺服器憑證提供 HTTPS 並轉送 `/api/` 給 api（唯讀掛金鑰資料卷；HTTP 那一側全部 308 轉 HTTPS），拿掉迭代 48 的 `STATIC_CSP_CONNECT_SRC`（同源後 `'self'` 就涵蓋）；api 的埠改只綁主機本機 `127.0.0.1`，院內網路連不到明文的後端，主機上的健康檢查、演練與換版腳本照用；護理端改以 `VITE_API_SAME_ORIGIN=true` 建置（主機名稱、埠換了不必重建映像），`CORS_ORIGINS` 改選填、空白＝不接受任何跨來源。外殼建置把 `HD_TLS_EXTRA_NAMES` 的名稱一併簽進伺服器憑證，名稱有變就重簽、名稱不合格停下來。`check:container` 多一項「護理端、病人端以 HTTPS 提供並轉送 `/api/`；後端的埠只綁主機本機」 |
| 2 | DEPLOY-10 | 伺服器憑證到期警示 | 靜態服務啟動時印到期日（60 天內警告），每 `STATIC_TLS_RELOAD_SECONDS`（預設 3600）看憑證與私鑰檔，換過就換上、不必重新啟動；只換了一半沿用舊的、下一輪再試；啟動時沒有憑證、之後出現了就結束行程讓容器以 HTTPS 重新啟動。新模組 `transport-security`：後端以 TLS 連上兩個靜態服務讀它們**正在送**的憑證（不送資料），`GET /api/ops/transport-security`（`backup:manage`，`refresh=1` 立刻重測，否則沿用一小時）；每小時自己重測，黃以上每天記一筆日誌警告。等級：正常／快到期（≤60 天）／即將到期，要續簽（≤30 天）／已過期／檢查不到（連不到或沒走 HTTPS）。api 不掛金鑰資料卷（DEP-35 不變），也看得出「換了檔卻沒生效」。護理端系統管理 →「資料庫與備份」多一張「伺服器憑證」卡，顯示兩個服務的到期日、等級與涵蓋的名稱，可按「重新檢查」 |
| 3 | PAT-13（＝DEPLOY-13） | 外殼只釘 tag | `shell.pin` 加 `SHELL_COMMIT`（40 碼，`v0.4.0` 指到的 commit，與外殼契約記的 `4adaea3` 相同）；建置時核對格式、tag 指到的 commit 等於它、checkout 那個 commit，tag 被移動或只寫短碼都失敗；shell-builder Dockerfile 檔頭改寫成實際核對的範圍；建置時印外殼有沒有 Gradle 相依驗證檔 |
| 4 | SEC-15（＝PAT-20） | 外殼下載頁走明文 | 新路由 `GET /api/devices/shell-package`（`device:manage`）：後端從容器內網路讀病人端下載頁旁的 `shell.json`，逐欄核對（三個雜湊要是 64 碼十六進位，不對整份不收，不給人照抄錯的值）；護理端「新增裝置」頁顯示 APK、簽章憑證、院內 CA 的 SHA-256 與外殼版本、commit。下載頁與 shell-builder 主控台加提醒：下載頁沒有加密，安裝前以護理端「新增裝置」的「外殼安裝檔核對值」對照 |
| 5 | NCORE-16 | 護理端離線殼層 | 改 HTTPS 後瀏覽器才提供 Service Worker，迭代 46 的離線殼層在院內才生效；`sw.js` 以 HTTPS、no-cache 送出（後端驗收實測）。同源之後 `/api/` 也在同一個來源，`sw-template.js` 本來就以路徑排除 `/api/`、不快取任何病人資料，只改註解 |

**新設定值**：

| 設定值 | 在哪裡 | 說明 |
|---|---|---|
| `HD_TLS_EXTRA_NAMES` | `.env`（選填） | 護理站連主機用的名稱與平板不同時才填，逗號分隔；compose 帶給 shell-builder，簽進伺服器憑證 |
| `STATIC_TLS_RELOAD_SECONDS` | 程式預設 3600 | 靜態服務多久看一次憑證檔；不必填 |
| `TLS_CERT_PROBE_TARGETS`、`SHELL_INFO_URL` | compose 固定值，不進 `.env` | 後端要連的兩個靜態服務、下載頁的 `shell.json`；只准院內位址，不合格拒絕啟動 |
| `VITE_API_SAME_ORIGIN` | 映像自帶 | 護理端同源建置；不必填 |
| ~~`HD_PUBLIC_API_URL`~~ | `.env` | 不再使用，可刪；護理端建置不再寫入後端位址 |
| `CORS_ORIGINS` | `.env` | 改選填，**留空**＝不接受任何跨來源 |
| `HD_API_PORT` | `.env` | 照舊，但只綁主機本機 |

**schema 與遷移**：沒有。預留的遷移時間戳 `20261209200000` 沒用到。`packages/shared/src/platform.ts` 加憑證等級的門檻與判斷、兩個新路由的型別（只有加法）。

**行為改變**：

| 地方 | 以前 | 現在 |
|---|---|---|
| 護理端網址 | `http://<主機>:<HD_NURSE_PORT>` | `https://<主機>:<HD_NURSE_PORT>`；舊網址 308 轉過去 |
| 護理端呼叫後端 | 建置時寫死 `http://<主機>:<API 埠>`，跨來源 | 同源 `/api/`，由 nurse-web 轉送 |
| 院內其他電腦連 API 埠 | 連得到（明文） | 連不到；只有主機本機 `127.0.0.1` |
| 護理站電腦 | 不必信任院內 CA | **要先匯入院內 CA**，沒匯入的看到憑證警告 |
| 換伺服器憑證後 | 要 `restart patient-web` | 一小時內自己換上，不必重新啟動 |
| 護理端「資料庫與備份」 | 看不到憑證到期日 | 「伺服器憑證」卡：兩個服務的到期日與等級 |
| 護理端「新增裝置」 | 只有註冊與平板清單 | 多一張「外殼安裝檔核對值」卡 |
| 護理端離線殼層（迭代 46） | 院內 http 下不生效 | 生效：伺服器停機時殼層照樣開、每 5 秒重試 |
| 防休眠、剪貼簿 | 院內 http 下不支援 | 安全來源下才有，總覽螢幕「不支援防休眠」不會再出現（院內實機確認） |

**沒做**：

| 題 | 理由 |
|---|---|
| HSTS | 病人端 HTTP 的 `/shell/` 下載頁要留給還不信任院內 CA 的新平板；HSTS 以主機為單位、不分埠，開過護理端的瀏覽器就連不到下載頁 |
| `sdkmanager` 的平台與 build-tools 寫死雜湊 | 它自己依官方清單核對 |
| 平板上直接核對 APK 的 SHA-256 | 平板要另外的工具；改成在護理站電腦對照（部署手冊 Y-11） |

**待決定**：

| 題 | 現在的做法 |
|---|---|
| HSTS 要不要送 | 維持不送；要送得先讓下載頁換到另一個主機名稱，或改由 MDM 推送 APK |
| 完整 CSP 何時改強制 | 同迭代 48，仍 Report-Only；院內演練時一併看主控台 |
| 外殼 repo 要不要啟用 Gradle 相依驗證 | 沒做；要外殼 repo 加 `gradle/verification-metadata.xml` 發新版，再改 `shell.pin` 兩行。是否排進外殼下一版待決定 |

**換版注意事項**（院內，步驟在部署手冊《[本系統換版與退回之一](../../../deployment/ref-upgrade-next.md)》1.7、佈建核對在《[平板與外殼 App（第 2 份）](../../../deployment/ref-tablet-2.md)》Y-11）：

- **護理站電腦先匯入院內 CA**（院方資訊室協作），CA 指紋以 shell-builder 的 `keys-info` 核對；沒匯入的電腦開護理端會看到憑證警告
- 護理站連主機的名稱與平板不同時，`.env` 填 `HD_TLS_EXTRA_NAMES` 後重跑 shell-builder（院內 CA 沒變，平板不受影響）
- `.env`：`HD_PUBLIC_API_URL` 可刪、`CORS_ORIGINS` 清空
- 重建映像（護理端改同源建置）與 shell-builder（`shell.pin` 改了）
- 護理端網址改 `https://`：總覽螢幕開機自動開的網址、書籤一併改
- 健康檢查改在主機本機打 `http://127.0.0.1:<HD_API_PORT>/api/health`；從別台電腦連 API 埠要連不到

**排在哪裡**：在獨立 clone 做，與迭代 51 不相依；跟迭代 47～51 同一個 tag 進院。前端在迭代 47 之後做（`api.ts` 認 `VITE_API_SAME_ORIGIN`、新檔 `SystemTransportSecurityCard.tsx`、`DeviceShellPackageCard.tsx`，後者拆檔守 17-6「新增裝置頁只呼叫註冊與讀清單」）。

**驗收現況（1205）**：在 b581454（＝e51f270 加迭代 52）上跑，pull 後先 `npm run prisma:generate`。`npm run typecheck` 0 錯；`npm run gate` 通過 67、略過 2、失敗 0。`npm run verify:all -- --api` 通過 35、失敗 22（基準 d698828 失敗 23）；`verify:iteration48:api`、`52:api`、`15:api` 都過。比基準多紅三支，都與迭代 52 無關：`verify:iteration49:api`、`verify:iteration51:api` 在乾淨 clone 沒有 `.env` 時缺 `JWT_SECRET` 起不來（同迭代 48 那支，修法見 8a1f4ba，已轉告主對話）；`verify:iteration19:api` 是驗收腳本偶發紅燈（報表標題的隨機後綴六碼剛好全是數字、約 6%，被對外報表「連續 6 位以上數字」那一道擋下），已修（bde3567：後綴第一碼改字母，單跑通過）。基準紅、這次綠：`verify:iteration25:api`、`26:api`、`5`、`9`。新的驗收：`verify:iteration52`（靜態：compose、靜態服務、外殼釘選、check:container、護理端前端）、`verify:iteration52:api`（行程內起後端與兩個雙協定入口，埠 6340～6379；34 項全過：轉送、308、憑證換上、到期等級、兩條新路由、`sw.js` 經 HTTPS 送出）；外殼釘選在暫存 git repo 實跑：tag 對時通過、`git tag -f` 移到別的 commit 時失敗、只寫短碼時失敗。沒跑：分冊 bi 系列的院內項（匯入 CA、從別台電腦連 API 埠、總覽螢幕防休眠）。

**腳本改動**：`verify:iteration48`（connect-src 接受同源）、`verify:iteration40-nurse`、`verify:iteration44-nurse`（載入 `api.ts` 時多替換一個建置變數）跟著改，另有 `verify:iteration19:api` 的報表標題後綴，見《[既有驗收腳本的刻意改動紀錄](../../implementation-spec-script-changes.md)》第四十八次。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
