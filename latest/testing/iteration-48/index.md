# 迭代 48 手動測試 — 伺服器、容器與設定

> 《[完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)》的分冊之一，對應《實作規格書》4.48（全專案稽核 G7）。共用的環境準備、啟動與疑難排解都在主手冊，這一冊只寫迭代 48 的部分。這一批改的是容器、設定與伺服器的防護，畫面幾乎沒變；人工這一冊在開發機的 Docker 部署上演練院內換版，並看自動驗收碰不到的瀏覽器主控台。安全相關各則的修法細節不寫在這裡（4.48 開頭）。

## 摘要

這一冊驗七件事（項次 `bf1`～`bf17`，自動化另跑 `npm run verify:iteration48` 與 `npm run verify:iteration48:api`）：

- 自動化：靜態一支（容器設定、設定範本、Dockerfile、`.dockerignore`、Node 24），API 一支（本文上限、helmet、床邊對話開關、拒絕稽核、JWT 強度、轉送收尾、逾時與網頁標頭）
- 重建映像：Node 24、閘道相依帶雜湊，三個映像建得起來
- 啟動：多一張閘道網路、api 顯示健康、兩個網頁服務等 api 健康才起；版本標記取映像標籤
- 設定：`JWT_SECRET` 太短正式環境起不來；以前漏列的設定值寫在 `.env` 會生效；容器根目錄唯讀；磁碟可用空間量得對
- 網頁標頭：強制的幾項安全標頭與只回報的完整 CSP，兩端走一遍記下主控台的違規
- 床邊對話開關關著時逐字稿端點 404；被拒絕的存取寫稽核、10 分鐘一筆
- 臨床數值匯入超過上限時中文說明

| 標記                 | 意思                                                                                                                                                                                                              |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🛠 **開發機**         | 主手冊 §01 走完；PowerShell，在 repo 根目錄                                                                                                                                                                       |
| 🐳 **開發機 Docker** | 照部署手冊的模擬環境（[ref-env-simulation.md](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-env-simulation/index.md)）以 Docker 跑整套；指令裡的 `<env>` 是那份環境檔、`<API 埠>` 是 `HD_API_PORT` |
| 🏥 **院內**          | 院內換版時照同一項再做一次（部署手冊那一冊收步驟）                                                                                                                                                                |
| 🖥 **護理端**         | 用 `.env` 的最高權限帳號或測試用護理師帳號登入，視窗 1366×768                                                                                                                                                     |
| 📱 **平板**          | 平板實機或病人端瀏覽器 1280×800，連 Docker 部署的病人端                                                                                                                                                           |

## 這一冊有什麼

| 節    | 內容                       | 在哪裡做   | 對應                                        |
| ----- | -------------------------- | ---------- | ------------------------------------------- |
| §48.1 | 自動化驗收                 | 🛠          | 4.48 全部                                   |
| §48.2 | 重建映像與啟動             | 🐳 🏥      | DEPLOY-05、DEPLOY-09、DEPLOY-07、DEPLOY-O3  |
| §48.3 | 設定值與容器限制           | 🐳 🖥       | 七個設定值、DEPLOY-14、DEPLOY-09、DEPLOY-08 |
| §48.4 | 網頁標頭與 CSP 主控台      | 🐳 🖥 📱 🏥 | SEC-17、DEPLOY-16                           |
| §48.5 | 床邊對話開關與拒絕存取稽核 | 🖥          | SEC-07、SEC-16                              |
| §48.6 | 匯入的本文上限             | 🖥          | SEC-10                                      |

**前置**：主手冊 §01 走完；這一版沒有遷移。§48.2 起要 Docker Desktop，建置時連得到 Docker Hub、Debian、npm、PyPI；`.env` 的 `HD_IMAGE_TAG` 填這次的 tag（例如測試用 `r48test`）。這一冊除了 §48.1 與 Docker 實測過的啟動、還原之外，都還沒有照手冊實際走過，第一次走的人照實記結果。

______________________________________________________________________

## §48.1 自動化驗收

- `bf1` **［開發機］** 🛠 `npm run verify:iteration48`（不需要後端、不需要 Docker）。 → 49 項「全部通過」：`check:container` 迭代 48 的新八項都在；十種「把設定改壞」（例如 compose 少帶一個程式讀的變數、FROM 沒帶摘要、Python 相依沒帶雜湊、疊加檔沒列進組合）都被擋下；版本標記規則；程式面修正都在；執行環境是 Node 24。
- `bf2` **［開發機］** 🛠 `npm run verify:iteration48:api`（行程內起後端與暫存資料庫，不碰 `hd-dev.db`；沒有 `.env` 也跑得起來）。 → 53 項「全部通過」：本文上限只對兩條匯入放寬、helmet 逐項、床邊對話開關關著時 404、拒絕稽核與節流、正式環境 `JWT_SECRET` 至少 32 位元組、病人端轉送在請求端斷線時關掉上游、雙協定入口第一位元組逾時與網頁標頭（這台沒有 openssl 時雙協定那一項寫「略過」，不算失敗）。
- `bf3` **［開發機］** 🛠 `npm run check:container`。 → 全部通過；多了三方對齊（程式讀的變數都在 compose、compose 代換的變數在部署範本都有格子）與四種疊加組合的檢查。

## §48.2 重建映像與啟動

- `bf4` **［開發機 Docker］** 🐳 🏥 `docker compose --env-file <env> build`。 → 全部建得起來，閘道建置時的自我測試通過、Python 套件照雜湊安裝；`docker image inspect hd-tablet-care:<HD_IMAGE_TAG> --format "{{json .Config.Labels}}"` 看得到 `org.opencontainers.image.version` 是這次的 tag（`.env` 填了 `HD_GIT_COMMIT` 時 `revision` 是那個 commit）。
- `bf5` **［開發機 Docker］** 🐳 🏥 `docker compose --env-file <env> up -d`，接著每幾秒 `docker ps`。 → 第一次會多建一張網路 `hd-tablet-care-gateways`；api 先顯示 `(health: starting)`，最多約 60 秒變 `(healthy)`；護理端、病人端的網頁服務在 api 健康之後才起來。`docker compose --env-file <env> exec api node -v` 印 `v24.`開頭。
- `bf6` **［開發機 Docker］** 🐳 🏥 `docker compose --env-file <env> logs api` 找「版本標記」；再 `curl.exe -s http://localhost:<API 埠>/api/health`。 → 日誌寫「版本標記：\<這次的 tag>（commit …）」（沒填 `HD_GIT_COMMIT` 時沒有括號那段）；健康檢查回 `status`、`serverTime`、`version`（就是這次的 tag，不是 package.json 的版本）、`dbLatencyMs`。護理端系統管理顯示的版本標記也是它。

## §48.3 設定值與容器限制

- `bf7` **［開發機 Docker］** 🐳 把環境檔的 `JWT_SECRET` 暫時改成 16 個字，`up -d api`，看 `logs api`。 → api 起不來，日誌寫「正式環境的 JWT_SECRET 至少要 32 位元組，目前只有 16」與重新產生的方法，**不印金鑰本身**；改回原本的值再 `up -d api`，恢復健康（金鑰沒變，原本的登入照用）。
- `bf8` **［開發機 Docker］** 🐳 🖥 環境檔加 `SQLITE_READER_CONNECTIONS=2`、`LOGIN_MAX_FAILURES=7`，`up -d api`；`docker compose --env-file <env> exec api printenv SQLITE_READER_CONNECTIONS LOGIN_MAX_FAILURES`。 → 印 `2` 與 `7`（以前這兩個沒列進 compose，寫在 `.env` 也進不了容器）；護理端用錯的密碼登入同一帳號，第 7 次才暫停。做完刪掉兩行、`up -d api`。
- `bf9` **［開發機 Docker］** 🐳 `docker compose --env-file <env> exec api sh -c "touch /app/x; touch /tmp/x && echo tmp-ok"`。 → `/app/x` 寫「Read-only file system」；`/tmp` 印 `tmp-ok`。照部署手冊的立即備份與還原在演練環境各做一次 → 都成功（還原腳本在記憶體上限下不再因型別檢查崩潰）。
- `bf10` **［開發機 Docker→護理端］** 🐳 🖥 系統管理 → 資料庫，看可用空間。 → 與主機放備份的那顆磁碟可用空間相近（例如 C 槽剩 40 多 GB 就寫 40 多 GB），不是好幾百 GB 的虛擬磁碟上限。

## §48.4 網頁標頭與 CSP 主控台

前置：護理端與病人端都開 Docker 部署的網址（不是 `npm run dev`，開發模式的 Vite 不送這些標頭）。

- `bf11` **［護理端］** 🐳 🖥 F12 → Network，重新整理，點第一筆（網頁本身）看 Response Headers。 → 有 `Content-Security-Policy`（只有 `frame-ancestors 'none'; object-src 'none'; base-uri 'self'` 三項）、`Content-Security-Policy-Report-Only`（完整的一串，`connect-src` 裡有 `'self'` 與後端的網址）、`X-Frame-Options: DENY`、`Referrer-Policy: no-referrer`、`X-Content-Type-Options: nosniff`。以前只有最後一個。
- `bf12` **［護理端］** 🐳 🖥 🏥 F12 → Console 清空，依序走登入、即時總覽、緊急通報、簡易版、總覽螢幕、護理紀錄、病人趨勢、系統管理。 → 畫面全部照常（Report-Only 不擋任何東西）。記下 Console 裡 `[Report Only]` 開頭的違規（哪一頁、哪一種資源）；**沒有就寫「無」**。這是決定完整 CSP 何時改強制的依據，有違規不算這一項失敗。
- `bf13` **［平板］** 🐳 📱 🏥 病人端（平板實機用 Chrome 的遠端偵錯，或病人端瀏覽器）Console 清空，依序走首頁、求助、透析前問卷、四款遊戲、按住說話。 → 同 `bf12`：畫面照常，記下 `[Report Only]` 違規或寫「無」。

## §48.5 床邊對話開關與拒絕存取稽核

- `bf14` **［護理端］** 🖥 系統管理 → 功能開關把「床邊對話記錄」關掉；以管理者的權杖打 `GET /api/help-requests/<任一則求助的 id>/bedside-transcript`（帶憑證的方法見主手冊 §09）。 → 404「此功能未啟用」（以前進到服務裡回「查無此通報」）；緊急通報與護理紀錄畫面照常，沒有建議欄。開關改回原狀。
- `bf15` **［護理端］** 🖥 以一般護理師的權杖連打三次 `GET /api/nurses`（要帳號審核權限）。 → 三次都 403；管理者在「稽核軌跡」篩「存取被拒（權限不足或唯讀角色）」只有**一筆**，目標寫方法與路由樣式（不是實際網址）。過 10 分鐘再打一次 → 多一筆，說明併進前一段期間被拒的次數。

## §48.6 匯入的本文上限

- `bf16` **［護理端］** 🖥 「臨床數值」→ 檔案匯入，先選一份 1 MB 左右的 CSV，再選一份約 2.2 MB 的，最後選一份 4 MB 以上的。 → 1 MB 那份照常匯入或逐列寫出不合格的原因（以前超過約 75 KB 就被 100 KB 的本文上限擋掉）；2.2 MB 那份寫「檔案超過 2 MB 上限，請分批匯入」（以前是英文）；4 MB 那份寫「送出的內容太大，無法處理」。
- `bf17` **［護理端］** 🖥 「班表」→ 匯入，貼一份 300 列以上、每列都有中文備註的班表。 → 照常匯入或逐列寫出不合格的原因，不會因為內容太長回「請求太大」。

## 版本歷程

| 定版 | 日期 | 異動 |
| ---- | ---- | ---- |
|      |      |      |

[← 回完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)
