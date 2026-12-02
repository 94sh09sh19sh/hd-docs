# 實作規格書 4.41 迭代 41：升級與還原不會壞在半路（全專案稽核批次 B）

上層文件：《[實作規格書](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/index.md)》第 4 章

## 摘要

- 來源：1202 使用者把《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》第 4 節的批次 B 編成迭代 41，與批次 A（迭代 40）同時做
- 4.41（1202 規劃、完成）：DATA-01、DATA-03、DATA-06、DEPLOY-02、DEPLOY-03、DEPLOY-04，併做 DATA-07、DATA-09，順手 DATA-08；DEPLOY-05 評估後不做（理由在「沒做的」）
- 動手前照稽核完整版的「驗證方式」先重現：DATA-01、DATA-03、DEPLOY-03 在開發機實測成立，DATA-06、DEPLOY-02、DATA-07、DATA-09 讀程式成立；沒有不成立的
- 更新與還原：雜湊改串流（超過 2 GiB 也算得了）；遷移前三張紀錄表只用原生 SQL 寫建表時的欄位；遷移中途失敗改指向還原備份、重跑一開始就擋；還原前檢查殘留的日誌檔與遷移版本
- 防呆：Prisma 外套在正式環境只放行白名單，seed 拒跑；遷移安全盤點多四條規則；排程備份錯過或失敗會補做
- 院內換版：W-19、W-20 停後端的指令改成連容器一起移除（`rm --stop --force api`），遷移中途失敗的處置改成照 W-20 退回
- 驗收：`verify:iteration41` 九步（第 1 步是準備）、`verify:iteration41:api` 兩步；三個 app 建置與既有驗收的回歸見「驗收現況」

## 4.41 迭代 41：升級與還原不會壞在半路（1202 新增，1202 完成）

> 來源：1202 使用者指示把稽核批次 B（「升級與還原不會壞在半路」）編成迭代 41：必做 DATA-01、DATA-03、DATA-06、DEPLOY-02、DEPLOY-03、DEPLOY-04，同批併做 DATA-07、DATA-09，DEPLOY-05 先評估、牽涉執行環境主版號或院內主機要另外動作就不做；動手前照完整版的「驗證方式」重現，不成立的記下理由不改。各則的現況與觸發情境在《[之四之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data-layer-detail/index.md)》《[之二之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security-deploy-detail/index.md)》；「漏洞」類只列主題，細節在私人 repo 的 `deploy/records/1201-project-audit/`。

**重現（1202，動手前）**：

| 編號                                 | 怎麼重現                                                                                           | 結果                                                                                 |
| ------------------------------------ | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| DATA-01                              | 開發機 Node 24 以 `readFileSync` 讀 2 GiB＋4 KB 的檔                                               | 丟 `ERR_FS_FILE_TOO_LARGE`，成立                                                     |
| DATA-03                              | 以修改前的 `db-update.mjs` 更新一顆「`audit_logs` 少一欄」的資料庫（模擬新版遷移替紀錄表加了欄位） | 停在第 2 段「開啟更新紀錄」，印「資料庫沒有被改動」，成立                            |
| DEPLOY-03                            | 讓最後一份遷移重套一次：第一句加欄位成功、第二句失敗                                               | 修改前印「資料庫沒有被改動」；重跑得到 P3009；第一句加的欄位留著，確實是半套用，成立 |
| DATA-06、DEPLOY-02、DATA-07、DATA-09 | 讀程式（還原腳本、Prisma 外套與 seed、盤點規則、排程判斷）                                         | 與稽核描述一致，成立                                                                 |
| DEPLOY-04                            | `npm audit --omit=dev`                                                                             | 與稽核描述一致，成立（細節在私人紀錄）                                               |

**範圍**：

| #   | 編號            | 改什麼                     | 41                                                                                                                                                                                                                                                                                                                                                                  |
| --- | --------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | DATA-01         | 更新與還原的雜湊           | `db-update.mjs` 用 `scripts/lib/hash-file.mjs`、`restore-backup.ts` 與線上備份共用 `src/infra/file-hash.ts`，一律 `createReadStream` 逐段算                                                                                                                                                                                                                         |
| 2   | DATA-03         | 遷移前碰的紀錄表           | `update_runs`、`backup_runs`、`audit_logs` 在 `db-update.mjs` 與 `guard-dev-migrate.mjs` 一律走 `scripts/lib/update-ledger.mjs` 的原生 SQL，只准寫建表時就有的欄位（寫到別的直接丟例外）；時間寫毫秒整數；驗證還原的筆數也改原生 SQL                                                                                                                                |
| 3   | DEPLOY-03       | 遷移中途失敗               | `[5]` 之前失敗照舊說「資料庫沒有被改動」；`[5]` 開始之後失敗改印「不要重跑、不要直接換回舊版，以 db:restore 還原 \<這次的更新前備份>」，稽核同樣記下備份檔名。資料庫有開始了沒做完的遷移時，下一次更新一開始就擋下、指向同一份備份，不再開新的更新紀錄                                                                                                              |
| 4   | DATA-06         | 還原前檢查                 | 目的地旁有 `-wal`／`-shm`／`-journal` 就中止；比對備份的 `_prisma_migrations` 與程式的遷移清單：備份較舊不再說「直接啟動」，改成先換回舊版映像檔或先跑 db:update；備份較新要換回對應版本；備份有沒做完的遷移就提示不能用。快照裡這份備份自己那一列（拍照當下是進行中）標成成功、停在進行中的更新紀錄標成「由更新前備份還原」                                        |
| 5   | DEPLOY-02       | 正式環境擋破壞性指令       | `prisma-cli.mjs` 在正式環境只放行 `migrate deploy`、`migrate status`、`generate`、`validate`、`version`，其餘（含 `migrate resolve`）擋下並寫稽核；外套自己讀 `.env`（院內直接呼叫外套也認得正式環境設定）；`seed.ts` 開頭拒跑；`check:offline` 改看外套的白名單與 seed 的防呆                                                                                      |
| 6   | DATA-07         | 遷移安全盤點               | 新增：`INSERT OR REPLACE`／`REPLACE INTO`（擋）、文字時間寫 DateTime 欄（擋）、對既有表加唯一索引（警告，同一份遷移剛加的可空欄位不算）、`DROP INDEX`（警告）、改動三張紀錄表（警告）；沒有條件的 UPDATE／DELETE 改成以分號切敘述判斷；`--dir` 跑 `scripts/fixtures/migration-safety` 的八個固定案例；已套用的兩份文字時間登記在 `KNOWN`                            |
| 7   | DATA-09         | 排程備份                   | 每分鐘看：今天已過排程時間、而排程時間之後沒有成功的排程備份就做；以 `backup_runs` 判斷，不記在記憶體；進行中的不重疊；失敗的隔 30 分鐘重試                                                                                                                                                                                                                         |
| 8   | DEPLOY-04       | 正式相依套件的已知弱點更新 | 只動 `package-lock.json`，不改任何 `package.json` 的範圍；細節在私人紀錄                                                                                                                                                                                                                                                                                            |
| 9   | DATA-08（順手） | 備份目錄的共用目錄檢查     | 正規表示式補上反斜線，Windows 路徑也切得開                                                                                                                                                                                                                                                                                                                          |
| 10  | —               | 部署手冊                   | 《[本系統換版與退回](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-upgrade/index.md)》W-19 ④、第 2 份 W-20、《[備份、還原與關服務](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-backup-shutdown/index.md)》第 2 份、《[現場疑難排解](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-troubleshooting/index.md)》第 2 份 |

**做法（1202）**：

- 新檔：`apps/api/scripts/lib/update-ledger.mjs`（三張紀錄表的欄位表、原生 SQL 寫入、讀上一次成功的版本與沒做完的遷移）、`apps/api/scripts/lib/hash-file.mjs`、`apps/api/src/infra/file-hash.ts`
- `db-update.mjs`：一個 `progress` 記錄走到哪一步與備份檔名，`fail()` 依此分流；更新紀錄、備份紀錄、稽核全部改呼叫 `update-ledger.mjs`
- 停後端改成連容器移除：`restart: always` 的容器只是停著，Docker Desktop 中途重新啟動會把舊版 `api` 帶回來接手資料庫。稽核建議 `docker compose down`；改用 `rm --stop --force api`，只動 `api`，護理端與病人端的網頁照舊在（顯示斷線），⑤ 的 `up -d` 照新版重建
- 排程判斷抽成 `runScheduledIfDue(now)`，`@Cron` 的方法只呼叫它，驗收腳本才能指定「現在」

**代價與沒做的**：

- DEPLOY-05（執行環境版本與基底映像的釘選，「漏洞」類）沒做：修法牽涉執行環境主版號升級與院內主機重建映像，屬於另外要排的院內動作，照 1202 使用者的指示不在這一批做；細節與建議在私人紀錄
- DEPLOY-04 還剩幾則沒更新：修法要升主版號（Prisma 或試算表套件），且都不在請求路徑上；評估留在私人紀錄
- DATA-09 稽核另建議的「超過 26 小時沒有成功備份」提示沒做：要改 `@hd/shared` 的型別與護理端畫面，與批次 A 同時改同一批檔案，另排
- `migrate resolve` 在正式環境一律不放行（稽核說可另加明示參數）：遷移中途失敗的正規處置改成還原備份，不在半套用的資料庫上手動標記
- 遷移安全盤點照舊沒有掛在 commit 或 CI（稽核批次 C 的一鍵檢查入口）
- 院內換到這一版之前的舊 tag，遷移失敗仍印舊的「資料庫沒有被改動」；手冊 W-19 ④ 寫明看到「套用遷移失敗」一律照 W-20 退回

**排在哪裡**：沒有相依；與迭代 40 一起進下一個 tag。院內第一次用這一版換版之前，開發機照 W-19、W-20 的 🧪 演練走一次（新的停後端指令）。

**驗收現況（1202）**：`npm run verify:iteration41`（不需後端）九步 59 項全部通過：在 repo 旁的暫存資料夾以全新遷移的資料庫實跑，含 2 GiB＋4 KB 的稀疏檔算雜湊與還原比對、`audit_logs` 少兩欄的舊庫照樣更新成功（時間寫成毫秒整數）、讓最後一份遷移重套而第二句失敗（實測第一句加的欄位留著，確實是半套用）後訊息指向還原且重跑被擋、殘留 `-wal` 中止、備份較舊時不說「直接啟動」、外套擋下五種指令且五次都寫進稽核、seed 拒跑、盤點八個固定案例、鎖定檔版本與 `npm audit --omit=dev`。`npm run verify:iteration41:api` 兩步全部通過：排程判斷八案；起一個後端、排程時間設成兩分鐘前，66 秒內補做、再過一分鐘不重複。三個 app 建置通過。DEPLOY-04 更新後的回歸：`verify:acceptance`、`verify:iteration2`～`10`（後端在 3300 埠）全部通過；12～39 的 `:api` 共 34 支通過 33 支，`verify:iteration29:api` 與其他驗收同時跑時失敗、單獨重跑通過（13:api 要 Docker、15、16、25:api 要模擬院方 API，這次沒跑）；靜態驗收見下。`verify:iteration32-3` 第 2 步的四條預期照原生 SQL 的寫法改（意思不變：能登入的與系統帳號分開數、更新紀錄照舊存一行文字）。手動測試在《[迭代 41](https://94sh09sh19sh.github.io/hd-docs/latest/testing/iteration-41/index.md)》（`ay1`～`ay9`）。

靜態驗收（根目錄 `verify:iteration*` 與 `check:all` 共 65 支，DEPLOY-04 更新後逐支跑）：`check:all` 與 8、11～17.8、19、20、22、23、23.1、23.2、24.2、24.3、25～28、32～32.2、33～36、38、39 通過；2～10 是轉呼叫後端驗收、當時沒指到 3300 埠，補跑全部通過；18、18.1 紅在「新的遷移只做加法」，是跑到它們時盤點規則正改到一半，改完重跑 18.1（連帶 18、17.8）通過；`verify:iteration21` 以及會連帶呼叫它的 24、24.1、29、30、30.4、31 紅在同一項（30.5 再往上包這幾支，跑超過 15 分鐘被回歸程式中止）「病人端沒有播放聲音、沒有震動」：迭代 34、35 的錄音（`voice-capture.ts`、`bedside-capture.ts`）用了 `AudioContext`，master 上原本就紅，與這次無關，另排；32.3 一路巢狀呼叫 32.2、32.1、32，超過回歸程式的 15 分鐘上限，單獨重跑時它自己的各項通過，巢狀的 32.1 再單獨跑一次通過；37 紅在開發機的 Python 沒裝 AI 閘道的相依（`starlette`），屬環境。

______________________________________________________________________

[← 回實作規格書](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
