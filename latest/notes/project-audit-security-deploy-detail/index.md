# 全專案稽核與修正規劃之二之二：部署、容器、設定與供應鏈（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之二：安全、權限與部署](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `DEPLOY`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/DEPLOY.md`。

______________________________________________________________________

## 摘要

- 共 16 則：重大 0、高 2、中 9、低 5；另有最佳化機會 3 則
- 類別：漏洞 7、BUG 5、測試缺口 2、架構 1、可維護性 1
- 高：DEPLOY-01 護理端與後端之間的傳輸加密（與 SEC-01 同一件事）
- 高：DEPLOY-04 正式相依套件的已知弱點更新
- 查證：4 則經另一個子代理獨立查證（成立 3、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 7 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 讀完：根目錄 `Dockerfile`、`docker-compose.yml`、三份疊加 compose 檔、`.dockerignore`、`.gitignore`、`.gitattributes`、`.env.example`、`package.json`；`deploy/hospital.env.example`；`services/ai-gateway` 的 `Dockerfile`、`.dockerignore`、`requirements.txt`、兩份 `config.*.example.yaml`；`services/speech-gateway` 的 `Dockerfile`、`.dockerignore`、`requirements.txt`；`services/shell-builder` 的 `Dockerfile`、`build-shell.sh`、`prepare-source.sh`、`shell.pin`；四份 workspace `package.json`；六支檢查腳本（`check-all`、`check-container`、`check-zero-egress`、`check-offline-ready`、`check-ui-leaks`、`check-ui-design`）。
- 為了確認呼叫路徑另外讀完：`apps/api/src/config/configuration.ts`、`apps/api/src/static-server.ts`、`apps/api/scripts/db-update.mjs`、`apps/api/scripts/prisma-cli.mjs`；局部讀 `apps/api/prisma/seed.ts`（前 60 行與破壞性操作）、`apps/api/src/modules/ops/database-status.service.ts`、`services/ai-gateway/gateway/config.py`（以 grep 定位驗證邏輯）。
- `package-lock.json`：以程式檢查來源主機、integrity、安裝腳本與 Prisma 版本，未逐行讀。
- `npm audit --omit=dev` 與含 dev 的 `npm audit` 都跑過；git 歷史以 `git log -S／-G` 掃祕密樣式。
- 沒讀：`docs/requirements/deployment-spec.md` 第 0、1、5 章（AI 閘道細節）；`services/speech-gateway/config.*.example.yaml`；`services/*/README.md`；`deploy/records/`（依規定不讀）；`.env`（依規定不讀）。

## 發現總表

| 編號      | 類別     | 嚴重度 | 信心   | 查證     | 工作量 | 一句話                                                             |
| --------- | -------- | ------ | ------ | -------- | ------ | ------------------------------------------------------------------ |
| DEPLOY-01 | 漏洞     | 高     | 已確認 | 成立     | 中     | 護理端與後端之間的傳輸加密（與 SEC-01 同一件事）                   |
| DEPLOY-04 | 漏洞     | 高     | 很可能 | 成立     | 小     | 正式相依套件的已知弱點更新                                         |
| DEPLOY-02 | BUG      | 中     | 已確認 | 部分成立 | 小     | Prisma 外套在正式環境不擋破壞性指令，reset 會自動跑 seed           |
| DEPLOY-03 | BUG      | 中     | 很可能 | 成立     | 小     | 遷移中途失敗仍說「資料庫沒有被改動」                               |
| DEPLOY-05 | 漏洞     | 中     | 已確認 | —        | 中     | 執行環境版本與基底映像的釘選                                       |
| DEPLOY-06 | 漏洞     | 中     | 已確認 | —        | 小     | AI 推論端點的院內位址檢查（與 AI-01、SEC-12 同一件事）             |
| DEPLOY-07 | BUG      | 中     | 已確認 | —        | 小     | 版本標記永遠是 0.1.0                                               |
| DEPLOY-08 | 架構     | 中     | 很可能 | —        | 小     | 磁碟下限在容器裡量不到實體磁碟                                     |
| DEPLOY-09 | 漏洞     | 中     | 已確認 | —        | 中     | 容器硬化、資源上限、健康檢查與日誌輪替                             |
| DEPLOY-10 | BUG      | 中     | 已確認 | —        | 小     | 伺服器憑證到期沒有系統內警示                                       |
| DEPLOY-11 | 測試缺口 | 中     | 已確認 | —        | 中     | `check:egress` 覆蓋比宣稱的小                                      |
| DEPLOY-12 | 測試缺口 | 低     | 已確認 | —        | 小     | `check:container` 只讀主 compose 檔，`.dockerignore` 只排除根目錄  |
| DEPLOY-13 | 漏洞     | 低     | 已確認 | —        | 小     | 外殼來源釘選與安裝檔下載保護（與 PAT-13、PAT-20、SEC-15 同一件事） |
| DEPLOY-14 | 可維護性 | 低     | 已確認 | —        | 小     | 設定範本與實際讀取的變數對不上；JWT_SECRET 不檢查強度              |
| DEPLOY-15 | BUG      | 低     | 待查證 | —        | 小     | 沒有時鐘漂移偵測                                                   |
| DEPLOY-16 | 漏洞     | 低     | 已確認 | —        | 小     | 伺服器連線建立階段的逾時                                           |

## 發現明細

### DEPLOY-01 護理端與後端之間的傳輸加密（與 SEC-01 同一件事）

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：中
- 查證（1201）：成立；與 SEC-01 同一件事；現況是實作規格書 4.10 的既有決定，要改先改需求
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-01」
- **修正（1205，迭代 52）**：同 SEC-01，已修。驗收：`verify:iteration52`、`check:container` 新一項。細節在實作規格書 4.52，修法細節在私人紀錄

### DEPLOY-02 Prisma 外套在正式環境不擋破壞性指令，reset 會自動跑 seed

- 類別：BUG
- 嚴重度：中（稽核原定「高」，查證後調整）
- 信心：已確認（程式路徑完整讀過）
- 查證（1201）：部分成立；外套不擋屬實；但 `migrate reset` 要加 `--force` 或通過 Prisma 自己的確認提示，照 compose 註解的路徑不會自動跑 seed，手冊也明文禁止
- 位置：`apps/api/scripts/prisma-cli.mjs:35-49`、`docker-compose.yml:19-22`、`apps/api/package.json`（`prisma.seed` 指向 `ts-node prisma/seed.ts`；`prisma:migrate` 才掛 `guard-dev-migrate.mjs`）、`apps/api/prisma/seed.ts:20-25`、`scripts/check-offline-ready.mjs:109-120`、`Dockerfile:76-87`
- 現況：`prisma-cli.mjs` 在正式環境只檢查引擎在不在，其餘參數原樣轉給 Prisma CLI。開發遷移的防呆 `guard-dev-migrate.mjs` 只串在 npm script `prisma:migrate` 前面；compose 註解教的院內第一次部署指令是 `docker compose run --rm --no-deps api node apps/api/scripts/prisma-cli.mjs migrate deploy …`，直接呼叫外套。映像檔帶著完整 `node_modules`（含 faker、ts-node）、`prisma/seed.ts` 與 schema。`seed.ts` 沒有任何正式環境檢查。
- 問題與觸發情境：操作者照 compose 註解那一行，把 `migrate deploy` 換成 Prisma 官方文件或錯誤訊息建議的 `migrate dev`、`migrate reset --force` 或 `db push --force-reset`（例如遷移失敗後依 Prisma 提示「reset」）→ 正式資料庫被清空重建；`migrate reset` 結束後還會依 `package.json` 的 `prisma.seed` 自動跑 seed，寫入 8 位假病人（`HD-TEST-0001`…）、15 台裝置並把裝置金鑰明文寫成 `.device-keys.json`。`check:offline` 只看 npm script，因此回報「開發用的遷移指令已加上防呆」，給出錯誤的安心。
- 影響：真實病人資料整份被換掉（可由備份還原，但備份之後的資料遺失）；機率低但後果是資料永久毀損等級。
- 建議修法：在 `prisma-cli.mjs` 正式環境下只放行 `migrate deploy`、`migrate status`、`generate`、`validate`，其餘（`migrate dev／reset／resolve`、`db push／execute`、`studio`）一律拒絕並指向 `db:update`／`db:restore`；`seed.ts` 開頭照 `showcase.ts:498-499` 的寫法拒跑正式環境；`check-offline-ready.mjs` 第 4 節改成檢查外套本身的白名單。工作量：小。風險：`migrate resolve` 是半套用遷移的正規處置，若要放行就要求另加明示參數並寫進稽核。
- 驗證方式：在一支 `verify-iteration*` 加案例：設 `DEPLOYMENT_ENV=production` 後執行 `node apps/api/scripts/prisma-cli.mjs migrate reset --force` 與 `ts-node prisma/seed.ts`，兩者都要非 0 結束且資料庫檔案雜湊不變。

### DEPLOY-03 遷移中途失敗仍說「資料庫沒有被改動」

- 類別：BUG
- 嚴重度：中（稽核原定「高」，查證後調整）
- 信心：很可能（錯誤訊息已確認；半套用依 Prisma SQLite 遷移不包交易推論，未實測）
- 查證（1201）：成立；提示不分步驟屬實（半套用是讀腳本推論、沒有實測）；只在遷移中途失敗時發生，此時備份已驗證；升級手冊同一列叫人不還原就讓舊版回來，要一起改
- 位置：`apps/api/scripts/db-update.mjs:70-74`（`fail()` 固定印「資料庫沒有被改動」）、`:159-177`（第 5 步 `migrate deploy`）、`:208-220`（catch 只標 FAILED 再丟出）；`apps/api/prisma/migrations/20260911113607_iteration5_help_resolution_shifts_baseline/migration.sql:112-158`（重建資料表、`PRAGMA foreign_keys=OFF`，沒有 BEGIN／COMMIT）；`docker-compose.yml:36-39`（`restart: always`）
- 現況：任何一步失敗都走同一個 `fail()`，訊息是「資料庫沒有被改動。排除原因後重新執行 npm run db:update。」腳本最後的成功訊息才提到「先還原備份再換回舊版」。
- 問題與觸發情境：第 5 步遷移跑到一半失敗（真實資料違反新加的唯一或非空條件、磁碟滿、重建資料表時被中斷）→ 部分 DDL 已生效、`_prisma_migrations` 留下 failed 紀錄 → 操作者照訊息重跑 → `migrate deploy` 因 failed 紀錄拒絕（P3009），重跑永遠卡住；或操作者照 DEP-19「回到上一版」只換回舊映像而不還原，舊版程式接到半遷移的 schema。另外更新期間 api 只是 `stop`，Docker Desktop 若此時重新啟動（市集自動更新未關，DEP-21 第 5 項），`restart: always` 會把舊版 api 自己帶回來接手。
- 影響：每一次帶 schema 變更的換版；失敗時正是最需要正確指引的時刻。
- 建議修法：`fail()` 依失敗的步驟分流：第 5 步之前照舊；第 5 步失敗時印「資料庫可能已被部分改動，請以 db:restore 還原 \<備份檔名>，不要重跑、不要直接換回舊版」，並把備份檔名寫進稽核；換版步驟改成 `docker compose down` 而不是 `stop`（手冊同步改）。工作量：小。風險：訊息裡不能印路徑（規範第 9 條），只印備份檔名。
- 驗證方式：擴充 `verify-iteration7.ts`（更新流程）加一個故意失敗的遷移，確認輸出指向還原、`update_runs.status=FAILED` 且 `backupFileName` 有值。

### DEPLOY-04 正式相依套件的已知弱點更新

- 類別：漏洞
- 嚴重度：高
- 信心：很可能
- 工作量：小
- 查證（1201）：成立；只更新鎖定檔即可修正，不必升主要框架
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-04」
- **修正（1205，迭代 48）**：剩下的評估後不做：修法全要升主版號，而且都不在請求路徑上；要不要另開一個迭代升級待決定。細節在實作規格書 4.48

### DEPLOY-05 執行環境版本與基底映像的釘選

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-05」
- **修正（1205，迭代 48）**：已修：執行環境換成維護期較長的主版號，基底映像與 Python 相依都釘死；院內要重建全部映像（部署手冊換版那一節）。驗收：`verify-iteration48`、`check:container`。細節在實作規格書 4.48

### DEPLOY-06 AI 推論端點的院內位址檢查（與 AI-01、SEC-12 同一件事）

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-06」
- **修正（1204，迭代 44）**：與 SEC-12、AI-01 一起修：後端與 AI 閘道都檢查院內位址，compose 的 AI 閘道寫死開啟。細節在實作規格書 4.44

### DEPLOY-07 版本標記永遠是 0.1.0

- 類別：BUG
- 嚴重度：中
- 信心：已確認（`git show v0.3.0／v0.4.0／v0.5.0:apps/api/package.json` 都是 0.1.0）
- 位置：`apps/api/scripts/lib/update-env.mjs:46-52`、`apps/api/src/config/configuration.ts:520-530`、`apps/api/scripts/db-update.mjs:96`、`:121-128`、`docker-compose.yml:31-33`、`:52-56`（api 的 environment 沒有 `HD_IMAGE_TAG`；只有 `data-export` 有，見 `data-export.mjs:819`）
- 現況：後端啟動日誌、護理端顯示的版本、`update_runs.fromVersion／toVersion` 都取 `apps/api/package.json` 的 version；換版從來沒改過它。映像標籤 `HD_IMAGE_TAG` 由人手填，沒有核對與 checkout 的 tag 相同。
- 問題與觸發情境：每一次換版的更新紀錄都是「0.1.0 → 0.1.0」，規範 18.4 與 DEP-19 第 7 步要的「新舊兩個 tag」從資料庫裡查不出來；操作者 checkout 錯（例如還在 master）但 `HD_IMAGE_TAG` 填新 tag，映像就頂著錯的標籤，退回上一版時退到的不是以為的那一版（DEP-44 的 F-04 同一類）。
- 影響：每一次換版的稽核與退版判斷。
- 建議修法：compose 把 `HD_IMAGE_TAG` 傳進 api 環境，`appVersion()`／`readAppVersion()` 優先用它；Dockerfile 加 `ARG GIT_COMMIT` 與 `LABEL org.opencontainers.image.revision`，`db-update.mjs` 一併記 commit；部署手冊在 build 前加一步 `git describe --exact-match` 與 `HD_IMAGE_TAG` 比對。工作量：小。風險：開發機沒有 `HD_IMAGE_TAG` 時要退回 package.json。
- 驗證方式：開發機演練換版後查 `update_runs` 兩欄是兩個不同 tag。
- **修正（1205，迭代 48）**：compose 把 `HD_IMAGE_TAG` 傳進 api，後端版本與更新指令的目標版本優先用它、沒有才退回 package.json；啟動日誌與更新指令印 commit。容器實測 `/api/health` 的版本就是映像標籤。驗收：`verify-iteration48`。細節在實作規格書 4.48

### DEPLOY-08 磁碟下限在容器裡量不到實體磁碟

- 類別：架構
- 嚴重度：中
- 信心：很可能（程式已讀；虛擬磁碟的行為依部署手冊 `visit-1-system-docker-4.md:75` 的現場觀察）
- 位置：`apps/api/src/modules/ops/database-status.service.ts:24-31`、`:54`、`docs/requirements/deployment-spec.md:116`（DEP-37 第 5 項寫「量的是 Docker 資料所在的那顆磁碟」）、`apps/api/src/modules/ops/backup.service.ts:48`（只增不刪）
- 現況：`statfs(/data)` 在容器裡回的是 WSL2 `ext4.vhdx` 的上限（上千 GB），不是 Windows 實體磁碟；手冊已提醒「實體磁碟另請資訊室監看」，但護理端的資料庫狀態仍照這個數字判綠。
- 問題與觸發情境：共用主機上其他專案的映像檔或本系統每日備份（只增不刪，Q-05 未定）把實體磁碟寫滿 → 虛擬磁碟長不大 → SQLite 寫入直接失敗（症狀回報、求助送出錯誤）→ 護理端資料庫狀態仍顯示空間充足。
- 影響：DEP-37 第 5 項設計的唯一自動警示實際上不會亮；保留世代數本身是 Q-05，不另計。
- 建議修法：同時量 `/backups`（主機目錄的繫結掛載，待查證它在 Docker Desktop 下是否回報主機磁碟的可用空間）並以兩者較小值判斷；量不到實體磁碟時在護理端顯示「此數字不代表主機磁碟」而不是判綠。DEP-37 第 5 項文字改成實際量到的東西。工作量：小。風險：`/backups` 與 Docker 資料不在同一顆磁碟時仍不完整，要在交接文件寫明。
- 驗證方式：開發機演練時以 `docker compose exec api df /data /backups` 對照 Windows 檔案總管的可用空間。
- **修正（1205，迭代 48）**：資料庫狀態改量資料庫目錄與備份目錄兩處、取可用空間較小者；容器實測 `/data` 回報 926 GB（虛擬磁碟上限），`/backups` 45 GB 與實際磁碟一致，修後回 48.2 GB。更新指令本來就量備份目錄，不必改。限制：備份目錄與 Docker 資料不在同一顆磁碟時仍不完整；DEP-37 第 5 項文字跟著改。驗收：`verify-iteration48`。細節在實作規格書 4.48

### DEPLOY-09 容器硬化、資源上限、健康檢查與日誌輪替

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-09」
- **修正（1205，迭代 48）**：已修：容器唯讀、拿掉多餘權限、日誌輪替、記憶體上限（三格可調）、api 健康檢查（兩個前端等它健康才起）、AI 與語音閘道改走獨立網路；容器實測遷移、備份、更新、還原都照常。CPU 上限等主機規格、閘道呼叫端驗證另排。院內動作在部署手冊換版那一節。細節在實作規格書 4.48

### DEPLOY-10 伺服器憑證到期沒有系統內警示

- 類別：BUG
- 嚴重度：中
- 信心：已確認（`apps/`、`packages/` 內找不到任何讀憑證到期日的程式）
- 位置：`services/shell-builder/build-shell.sh:108-138`（825 天、只有重跑 shell-builder 才續簽）、`apps/api/src/static-server.ts:321-326`（啟動時讀一次憑證）、`docs/notes/mdm-offline-plan.md:224`（靠人每年確認）
- 現況：續簽要人記得重跑 shell-builder，再手動 `restart patient-web`。
- 問題與觸發情境：首次部署約 27 個月後的某一天，沒人記得年度檢查 → 伺服器憑證過期 → 外殼只信院內 CA 且要求 HTTPS，所有平板的 WebView TLS 驗證失敗 → 病人端整片斷線，求助送不出。換了憑證但忘了重新啟動 patient-web 也是同樣結果。
- 影響：全部平板同時失效；時間很遠但必然發生。
- 建議修法：patient-web 啟動時把憑證的 `validTo` 寫到 `/keys/public/shell.json` 旁或交給 api，護理端系統狀態在到期前 60 天亮黃、30 天亮紅；static-server 定期（例如每小時）檢查憑證檔 mtime，變了就 `setSecureContext` 重新載入，不必手動重新啟動。工作量：小。風險：api 沒有掛 hd-keys，要經 patient-web 回報或讓 api 以唯讀掛 `tls/`（check-container 的金鑰規則要一起改）。
- 驗證方式：開發機以 `-days 31` 簽一張測試憑證，確認護理端出現提醒、替換後不重新啟動即生效。
- **修正（1205，迭代 52）**：已修：兩個網頁服務啟動時印到期日、每小時看憑證檔換了就換上；後端讀兩個服務正在送的憑證，護理端「資料庫與備份」到期前 60 天黃、30 天紅，並每天記日誌警告。驗收：`verify:iteration52:api`。細節在實作規格書 4.52，修法細節在私人紀錄

### DEPLOY-11 `check:egress` 覆蓋比宣稱的小

- 類別：測試缺口
- 嚴重度：中
- 信心：已確認
- 位置：`scripts/check-zero-egress.mjs:160-177`（只比對 manifest 的直接相依名稱）、`:224-228`（容器設定只掃 `Dockerfile`、`docker-compose.yml`、`deploy/*`）、`:250-283`（映像內容核對的正規式）、`:82-92`（`isInternalHost`）、`:144-146`（未建置時只加一則備註）、`:189`（只讀 repo 根目錄的 `.env.example`、`.env`）
- 現況：檔頭與部署規範 DEP-14 都說這支是「執行期零院外連線的最後一道防線」，掃描範圍是「映像檔會帶進去的全部內容」。
- 問題與觸發情境：(a) 映像帶整個 `node_modules`（611 個套件，含 dev），但只比對 package.json 直接列出的名稱，傳遞相依帶進遙測或回報套件不會被發現；(b) `docker-compose.dialysis-files.yml` 等三份疊加檔不掃，在疊加檔裡加 environment 網址不會紅；(c) 第 274 行只認 `COPY <單一來源> <目的>`，`ADD`、多來源 `COPY a b ./`、JSON 形式的 COPY 都抓不到，抓不到就不會被列為「未掃描」，等於靜默放行；(d) 只抓字面上的 `協定://主機`，`` `https://${host}` ``、字串相加、`new URL(path, base)` 都抓不到；沒有點的單一標籤一律當院內，十進位寫法的公網 IP（例如 `http://134744072`）也會過；(e) 沒建置時跳過第 2 節仍回 0；(f) 主機設定目錄的 `.env` 與兩份 `config.yaml` 才是真正決定連線去向的地方，不在掃描範圍（DEPLOY-06）。
- 影響：部署前置檢查清單第 15 條以「`check:egress` 全綠」當通過條件，綠燈的意義比讀者以為的小。
- 建議修法：第 3 節改讀 `package-lock.json` 的全部套件名稱比對黑名單；第 7 節改用 `glob('docker-compose*.yml')`；第 8 節改成解析 Dockerfile 指令（含 ADD、多來源、JSON），任何無法解析的 COPY／ADD 一律列為發現；第 2 節未建置時回 1 或至少在 `check:all` 前先建置；另寫一支在主機上跑的 `check:egress -- --config-dir <設定目錄>`，掃 `.env` 與 `config.yaml`（不印值，只印主機名稱）。工作量：中。風險：全相依比對可能出現誤報，需要允許清單。
- 驗證方式：在暫存分支故意加一行 `ADD https://example.com/x /app/x`、在疊加檔加院外網址、加一個傳遞相依，確認各自變紅。
- **修正（1204，迭代 44）**：`check:egress` 改讀 `package-lock.json` 全部套件、掃全部 `docker-compose*.yml`、Dockerfile 逐條指令解析（解析不了的列為發現）、十進位與十六進位 IP 先換算；沒建置時只警告（`--require-build` 才算發現）；新增 `--config-dir` 掃主機設定目錄，不印值。細節在實作規格書 4.44

### DEPLOY-12 `check:container` 只讀主 compose 檔，`.dockerignore` 只排除根目錄

- 類別：測試缺口
- 嚴重度：低
- 信心：已確認（.dockerignore 規則依 Docker 的比對語意：沒有 `**/` 的樣式只對建置來源根目錄）
- 位置：`.dockerignore:3-12`、`scripts/check-container.mjs:40-47`、`:319-328`
- 現況：`.dockerignore` 對 `node_modules`、`dist` 都另寫了 `**/` 版本，但 `.env`、`.env.*`、`*.db*`、`*.sqlite*`、`.device-keys.json` 沒有；`dist-package/` 也沒排除。`check-container` 只比對這幾行字串在不在，不檢查語意；也只讀 `docker-compose.yml`，疊加檔的繫結是否唯讀、`create_host_path` 都不驗。
- 問題與觸發情境：開發機以工作目錄建置（不是全新 clone）時，`apps/api/.device-keys.json`（seed 產生的明文裝置金鑰）、`dist-package/` 底下三份舊安裝包（各含一份 `.device-keys.json`）會進建置階段的圖層與建置快取；若日後有人把 `.env` 或 `file:./dev.db` 放在 `apps/api/` 或 `apps/api/prisma/` 底下，後者會被 `Dockerfile:81` 帶進最終映像。院內全新 clone 沒有這些檔，目前不影響正式映像。有人把疊加檔的 `read_only: true` 拿掉，檢查照樣綠。
- 影響：低；主要是檢查給的保證比實際強。
- 建議修法：`.dockerignore` 補 `**/.env`、`**/.env.*`、`**/*.db`、`**/*.db-*`、`**/*.sqlite*`、`**/.device-keys.json`、`dist-package`、`graphify-out`、`.docs-*`；`check-container` 對這些樣式要求 `**/` 版本，並把疊加檔一起載入檢查唯讀。工作量：小。風險：無。
- 驗證方式：`docker build` 後以 `docker run --rm <映像> find / -name ".device-keys.json"` 應為空；跑 `check:container`。
- **修正（1205，迭代 48）**：`.dockerignore` 照建議修法補齊子目錄樣式與幾個產物目錄，`check:container` 要求這些樣式都在。驗收：`verify-iteration48`。細節在實作規格書 4.48

### DEPLOY-13 外殼來源釘選與安裝檔下載保護（與 PAT-13、PAT-20、SEC-15 同一件事）

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-13」
- **修正（1205，迭代 52）**：已修：外殼釘選加 commit，tag 被移動或只寫短碼就不建；安裝檔下載那一半同 SEC-15。沒做：外殼 repo 的 Gradle 相依驗證（待決定，要外殼發新版）。驗收：`verify:iteration52`（暫存 git repo 實跑）。細節在實作規格書 4.52，修法細節在私人紀錄

### DEPLOY-14 設定範本與實際讀取的變數對不上；JWT_SECRET 不檢查強度

- 類別：可維護性
- 嚴重度：低
- 信心：已確認（以腳本比對 compose 的 `${VAR}`、範本鍵與 `configuration.ts` 讀的變數）
- 位置：`deploy/hospital.env.example`（缺 `SPEECH_GATEWAY_URL`、`SPEECH_GATEWAY_TIMEOUT_SECONDS`、`SPEECH_GATEWAY_BEDSIDE_TIMEOUT_SECONDS`，compose `docker-compose.yml:99-102` 會讀）、`.env.example`（缺 `SPEECH_GATEWAY_*`、`HOSPITAL_API_BASE_URL`、`HOSPITAL_DIALYSIS_LIST_DIR`、`HOSPITAL_LAB_DIR`、`HOSPITAL_LAB_FIELD_MAP`、`KIOSK_SHELL_MIN_VERSION`、`SIMULATION_DEPLOYMENT`）、`docker-compose.yml:52-123`（沒有傳 `LLM_MOCK_LATENCY_MS`，正式環境 mock 套 1200 ms 預設）、`apps/api/src/config/configuration.ts:403`（`requiredEnv('JWT_SECRET')` 只檢查非空）
- 現況：範本與預設值本身沒有可直接使用的密碼或金鑰（兩份範本祕密欄位都留空，compose 以 `:?` 強制 `JWT_SECRET`）。
- 問題與觸發情境：院內要開「按住說話」時照範本找不到要填的格子，只能從 compose 註解反推；有人把 `JWT_SECRET` 填成短字串（例如臨時測試值）照樣啟動，配合 DEPLOY-01 明文權杖可離線暴力猜出金鑰並偽造管理者權杖。另外部署手冊三份開發機演練範例（`docs/deployment/ref-env-simulation-2.md:42`、`visit-2-system-env-2.md:90`、`visit-3-system-rehearsal-2.md:95`）寫著固定的初始管理者密碼字面值，文件站公開；僅限模擬部署，首次登入強制改密碼。
- 影響：低。
- 建議修法：`hospital.env.example` 補語音閘道三格；`.env.example` 補齊；`JWT_SECRET` 在正式環境要求至少 32 位元組；手冊範例的初始密碼改成 `<自己產生>`。工作量：小。風險：無。
- 驗證方式：在 `check-container.mjs` 加一節比對 compose 用到的變數都出現在範本。
- **修正（1205，迭代 48）**：部署範本補語音閘道一節、`.env.example` 補齊；正式環境 `JWT_SECRET` 少於 32 位元組拒絕啟動（訊息不印金鑰，開發機不擋）；部署手冊三份演練範例的初始密碼字面值改 `<自己產生>`。順手查到 compose 漏列 14 個設定值，一起補（見 G7 的七個設定值）。驗收：`verify-iteration48`、`verify-iteration48:api`。細節在實作規格書 4.48

### DEPLOY-15 沒有時鐘漂移偵測

- 類別：BUG
- 嚴重度：低
- 信心：待查證（WSL2 睡眠後時鐘落後是 Docker Desktop＋WSL2 的已知現象，本系統主機未實測；平板端倒數是否用裝置時鐘未查）
- 位置：`apps/api/src/config/configuration.ts:232-244`（只檢查時區）、`docker-compose.yml:53-54`、`docs/requirements/deployment-spec.md:138`（DEP-21 第 3 項關休眠）
- 現況：時區設定與檢查完整；容器時間來自 WSL2 底下的 Linux 核心時鐘，沒有任何地方比對伺服器時間與外部或前端裝置的時間。
- 問題與觸發情境：主機睡眠或休眠後恢復（DEP-21 第 3 項沒做到、或 Windows 更新重新開機流程）、或院內沒有可用的時間來源 → 容器時鐘落後數分鐘到數小時 → 綁定 6 小時到期、JWT 到期、每日 03:00 備份、班別與連續工時檢查全部跟著偏，平板與護理端看到的時間不一致。
- 影響：低；有休眠設定可緩解。
- 建議修法：`/api/health` 回傳伺服器時間，護理端與病人端比對裝置時間差超過 2 分鐘時在系統狀態提示；交接文件寫明主機時間同步來源。工作量：小。風險：平板時間本身也可能不準，提示用語要寫成「時間不一致」而不是指責哪一邊。
- 驗證方式：開發機手動把 WSL 時間調慢，確認護理端出現提示。
- **修正（1205，迭代 48）**：只有後端那一半：`/api/health` 迭代 43 起已回伺服器時間；剩下：護理端、病人端比對裝置時間差超過 2 分鐘時提示，要改前端畫面，另排。病人端送出的時間迭代 47 已改用伺服器時鐘（PAT-12）。細節在實作規格書 4.48

### DEPLOY-16 伺服器連線建立階段的逾時

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/DEPLOY.md`「DEPLOY-16」
- **修正（1205，迭代 48）**：已修（與 SEC-17 一起）：雙協定入口加第一位元組逾時。驗收：`verify-iteration48:api`。細節在實作規格書 4.48

## 最佳化機會

### DEPLOY-O1 執行映像拿掉開發相依與原始碼

- 位置：`Dockerfile:35`（`npm ci` 不帶 `--omit=dev`）、`:76`（整份 `node_modules` 帶進執行階段）、`:82-87`（為了 `db:restore` 用 ts-node 而帶 `src`、`tsconfig.json`）
- 依據：執行映像因此帶著 vite、@nestjs/cli、typescript、faker（有程式碼執行通報）、ts-node 與全部 TypeScript 原始碼與種子腳本；DEPLOY-02 的 seed 誤跑、DEPLOY-04 的 dev 弱點都因此進了正式主機。
- 做法：把 `restore-backup.ts` 改由 `nest build` 一併編譯成 JS（或改寫成 `.mjs`，與 `db-update.mjs` 一致），新增一個 `npm ci --omit=dev` 的階段只為執行期產生 `node_modules`，Prisma CLI 留在 dependencies（遷移要用）；執行階段不再複製 `src`、`tsconfig.json`、`prisma/seed.ts`。
- 工作量：中。
- 預期效益：映像體積明顯下降、攻擊面縮小、`check:egress` 第 8 節要核對的路徑變少。
- **修正（1205，迭代 48）**：評估後不做：容器裡的還原指令（部署手冊 6 處）會跟著變，是退版的關鍵路徑，要手冊同步改並另做一次演練；這次改在映像裡設定只轉譯不做型別檢查，讓現行還原指令在記憶體上限下可用。細節在實作規格書 4.48

### DEPLOY-O2 守門腳本改讀合併後的 compose 設定

- 位置：`scripts/check-container.mjs:40-47`、`scripts/check-zero-egress.mjs:224-228`
- 依據：兩支都只讀 `docker-compose.yml`，疊加檔的內容（院方資料夾繫結、模擬部署的資料卷）一律不在檢查內（DEPLOY-11、DEPLOY-12）。
- 做法：用 js-yaml 依 `COMPOSE_FILE` 的組合（主檔＋三份疊加檔的每一種組合）合併後再檢查；開發機有 Docker 時可改用 `docker compose -f … config --format json` 的輸出。
- 工作量：小。
- 預期效益：疊加檔不再是檢查的盲區。
- **修正（1205，迭代 48）**：`check:container` 依 compose 合併規則（environment 逐鍵、volumes 依容器路徑、其餘取後者）合出四種組合（透析清單、檢驗、兩者、模擬讀檔）再檢查一次；院方資料夾另要求只掛 api、唯讀、不自動建主機路徑；有疊加檔沒列進組合就擋。沒用 `docker compose config`：`check:all` 要能在沒有 Docker 的機器上跑。驗收：`verify-iteration48`。細節在實作規格書 4.48

### DEPLOY-O3 映像加上可追溯的版本標籤

- 位置：`Dockerfile`、`docker-compose.yml:31-33`
- 依據：DEPLOY-07；目前映像裡沒有任何資訊說得出它是哪個 commit 建的。
- 做法：compose 的 `build.args` 傳 `GIT_COMMIT`（手冊在 build 前以 `git rev-parse HEAD` 填入 `.env`）與 `HD_IMAGE_TAG`，Dockerfile 寫成 `LABEL org.opencontainers.image.revision`／`version`，api 啟動日誌與護理端系統狀態一起顯示。
- 工作量：小。
- 預期效益：退版與事故調查時，`docker image inspect` 就答得出版本。
- **修正（1205，迭代 48）**：Dockerfile 執行階段寫 OCI 的版本與 revision 標籤並設 `HD_BUILD_COMMIT`，commit 取 `.env` 新的選填格 `HD_GIT_COMMIT`；部署手冊 build 前加一步核對 tag 與 `HD_IMAGE_TAG` 相同。驗收：`verify-iteration48`。細節在實作規格書 4.48

## 版本歷程

| 定版                                                                                            | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/project-audit-security-deploy-detail/) | 2026-12-09 | DEPLOY 各則補上修正紀錄：迭代 44 做完 DEPLOY-06、11（AI 閘道只准院內位址、`check:egress` 掃全部套件與 compose）；迭代 48 做完 DEPLOY-05、07～09、12、14、16 與 DEPLOY-O2、O3，含容器唯讀與資源上限、執行環境換長期維護版並釘死基底映像與 Python 相依、`HD_IMAGE_TAG` 傳進後端、磁碟下限取兩處較小者、`.dockerignore` 補齊、`JWT_SECRET` 強度檢查，DEPLOY-15 只做後端，DEPLOY-04 剩下與 DEPLOY-O1 評估後不做；迭代 52 做完 DEPLOY-01、10、13：護理端走 HTTPS、憑證到期警示與換檔即換、外殼釘選加 commit |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-security-deploy-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之二之二（部署、容器、設定與供應鏈）完整版，共 16 則（高 2）與最佳化 3 則；高是傳輸加密（DEPLOY-01，與 SEC-01 同一件事）與正式相依套件的已知弱點更新（DEPLOY-04），4 則獨立查證成立或部分成立；牽涉安全細節的 7 則只列主題                                                                                                                                                                                                                                                    |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
