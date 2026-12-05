# 本系統換版與退回之一：下一個 tag 帶進來的變動（第 1.4～1.7 節）

上層文件：《[本系統換版與退回](ref-upgrade.md)》

> - 狀態：**現行**（常備參考）。`v0.5.0` 之後各迭代帶進來、院內換版時要知道或要多做的事；換版本身的步驟照舊在上層 W-19
> - 1205 由上層第 1.4 節搬來（上層到了約 300 行的上限），同日補第 1.5 節（迭代 47、48）、第 1.6 節（迭代 49、51）與第 1.7 節（迭代 52）
> - 編號：沒有新步驟編號；要做的事掛在上層 W-19 的 ①～⑥

## 摘要

- 迭代 45 的三個遷移在既有表建唯一索引前先清重複，遷移自己處理；想先知道院內有幾組，照 1.4 的三句 SQL 查備份的複本
- 迭代 46 的兩個遷移只加索引與兩欄；護理端多的 `sw.js` 迭代 52 改 HTTPS 之後才生效
- 迭代 47、48 沒有遷移；**全部映像要重建**（Node 20 → 24、基底映像釘摘要、閘道的 Python 相依帶雜湊），建置要連得到 Docker Hub、Debian、npm、PyPI
- 換版前確認 `JWT_SECRET` 至少 32 位元組，太短新版 `api` 起不來
- `.env` 新的格全部選填、空白＝程式預設，換版不必補；`HD_GIT_COMMIT` 建議填
- 換版之後：`api` 顯示 `(healthy)`、兩個網頁服務等它健康才起；多一張網路 `hd-tablet-care-gateways`；平板第一次要重新載入一次
- 迭代 49、51 有三個遷移，其中一個**重建 5 張表**：④ 之前多做一次備份並證明還原得回來（1.6）
- AI 閘道起過的：`config.yaml` 的 `caller_token` 與 `.env` 的 `LLM_API_KEY` 填同一組，院內沒填閘道判定設定有誤（1.6）
- 帳號停用、恢復與重設密碼由護理長、護理站管理者、最高權限帳號按；臨時密碼只顯示一次、當面交；總覽螢幕可改用顯示用帳號（1.6）
- 迭代 52：護理端改開 `https://<IP>:18080`，**護理站每台電腦先匯入院內 CA**；`.env` 清空 `CORS_ORIGINS`；健康檢查改打 `127.0.0.1`，院內其他電腦連不到後端的埠；shell-builder 要重建；之後換伺服器憑證不必重新啟動網頁服務（1.7）

## 1.4 迭代 45 的遷移會先清重複（1204）；迭代 46 只做加法（1205）

新 tag 含迭代 45 時，`[5]` 會套用三個遷移：`20261205100000_iteration45_data_guard`、`20261205100100_iteration45_hospital_sync`、`20261205100200_iteration45_ai_game`。都只加欄、加表、加索引，但其中三個唯一索引建在既有的表上，**建之前先處理重複**：

| 索引 | 重複時遷移怎麼做 |
|---|---|
| 錄音同意：每位病人一列有效 | 留最新登記的那一列，較舊的標成撤回（不刪） |
| 臨床數值：同病人、同種數值、同資料時間一列現行 | 留最晚寫入的那一列，較舊的標成被它覆蓋（前一版保留，不刪） |
| 生命徵象：同療程、同紀錄時間一列 | 刪掉院方更正開始時間留下的副本，留最後寫入的那一份（是院方同一筆紀錄的重複，不是護理師輸入的資料） |

不查也可以換，遷移會自己處理；想先知道院內有幾組，換版前用 SQLite 檢視工具開**最新一份備份的複本**（不要開正本，《[取出資料](ref-data-export.md)》U-09 的做法）執行下面三句，筆數記進當趟進院冊（從 `v0.5.0` 換上來時第二句會說沒有 `speech_consents` 這張表：那張表迭代 34 才有，院內不會有重複，不算錯）：

```sql
SELECT treatment_session_id, recorded_at, COUNT(*) FROM dialysis_vital_records GROUP BY 1, 2 HAVING COUNT(*) > 1;
SELECT patient_id, COUNT(*) FROM speech_consents WHERE withdrawn_at IS NULL GROUP BY 1 HAVING COUNT(*) > 1;
SELECT patient_id, value_code, measured_at, COUNT(*) FROM clinical_values WHERE superseded_by_id IS NULL AND superseded_at IS NULL GROUP BY 1, 2, 3 HAVING COUNT(*) > 1;
```

新 tag 含迭代 46 時，`[5]` 另套兩個遷移（1205），都不清重複、不改既有的值：`20261206100000_iteration46_query_indexes` 只在九張既有表建 11 個查詢用索引（稽核、綁定、成效儀表板依期間查的那幾張），資料多時這一段會多花幾秒；`20261206100100_iteration46_reward_period_counts` 在 `reward_periods` 用 `ADD COLUMN` 加兩個可空的整數欄、不回填（舊的已結算期間留空，總覽照舊即時算）。`npm run check:migration` 掃這兩份沒有發現，沒有列例外。護理端多的 `sw.js` 與拆成兩檔的字型都是建置產物，③ 照常建就有，不必另做；`sw.js` 在院內 `http://` 下不生效，迭代 52 護理端改走 HTTPS 之後才生效（1.7）。

迭代 45、46 新的設定值（AI 工作的時限與次數、SOP 逾時、取出的對照目錄；唯讀連線條數與交易的兩個上限）都有預設，**換版不必改 `.env`**（《[`.env` 怎麼填](ref-env.md)》1.2、1.7、1.8）。迭代 48 起 compose 才把它們傳進容器，要調才寫（1.5）。

## 1.5 迭代 47、48：重建全部映像、金鑰長度、健康檢查（1205）

兩個迭代都**沒有資料庫遷移**，`[5]` 不會因為它們多套任何東西。院內要多做或會看到不一樣的：

| W-19 哪一步 | 要做的、會看到的 |
|---|---|
| ① 之前 | 確認 `JWT_SECRET` 至少 32 位元組（下面第一段）。照範本那一行產生的是 64 個字元，沒問題 |
| ① | 想先下載基底映像：照上層 ① 那兩行（從 `Dockerfile` 讀出釘住的那一版再 `docker pull`），不再寫死 `node:20-bookworm-slim` |
| ② | `HD_GIT_COMMIT` 填 `git rev-parse --short HEAD` 印的 7 碼（選填，建議填）；`git describe --exact-match --tags` 要與 `HD_IMAGE_TAG` 一字不差。其他新格都可以不寫（第二段） |
| ③ | **全部映像要重建**：Node 從 20 換 24、基底映像改用摘要釘死、兩個閘道改 `pip install --require-hashes`；舊的快取用不到，沒有快取的那一次約十分鐘以上。建置要連得到 Docker Hub、Debian 套件庫、npm、PyPI（與以前相同）。閘道起過的話照上層 ③ 加 `--profile ai` 一起建（迭代 48 兩個閘道的 `Dockerfile` 都改了） |
| ⑤ `up -d` | 第一次會多建一張網路 `hd-tablet-care-gateways`（AI 與語音閘道改只在這張網路上，`api` 兩邊都接）；`up -d` 會等 `api` 健康檢查通過才起 `nurse-web`、`patient-web`，第一次最多約 60 秒 |
| ⑤ 確認 | `docker ps` 的 `api` 狀態是 `Up … (healthy)`；日誌與 `/api/health` 的版本是 `<新 tag>`（以前是 `0.1.0`），有填 `HD_GIT_COMMIT` 時日誌寫 `版本標記：<新 tag>（commit <7 碼>）（正式環境設定）` |
| ⑤ 護理端 | 系統管理的資料庫狀態「可用空間」可能比以前小很多：改量資料庫與備份目錄兩處取小（以前量到的是 WSL2 虛擬磁碟的上限），現在才是實際剩多少；低於 `DB_DISK_MIN_FREE_MB` 會亮紅。稽核軌跡多了「存取被拒（權限不足或唯讀角色）」「平板身分驗證失敗」兩種紀錄，有節流，正常 |
| ⑤ 平板 | 第一次換到含迭代 47 的 tag：平板上跑的還是換版前載入的舊程式（舊版沒有換版檢查），要重新載入一次才換上——沒有病人在用時逐台重新開機最保險（1205 還沒實機驗過，開發機演練時確認）。平板本機資料庫自動升第 3 版，第 2 版的資料留著。之後的換版不必：平板每 30 秒查一次，停在首頁、沒在送出、20 秒沒碰就自己重新載入 |

**`JWT_SECRET` 夠不夠長**（只印長度，不印金鑰）：

```powershell
$j = ((Select-String -Path $cfg -Pattern '^JWT_SECRET=(.*)$').Matches[0].Groups[1].Value).Trim(); [Text.Encoding]::UTF8.GetByteCount($j); Remove-Variable j
```

印出的數字**至少 32**（照範本產生的是 64）。不到 32：照《[`.env` 怎麼填](ref-env.md)》1.6 重新產生一串換上去，換版後所有人要重新登入。不先換的話新版 `api` 一直 `Restarting`，日誌寫「正式環境的 JWT_SECRET 至少要 32 位元組，目前只有 N…」。

**`.env` 新的格**：記憶體上限三格（`HD_API_MEM_LIMIT` 預設 `2g`、`HD_WEB_MEM_LIMIT` `512m`、`HD_GATEWAY_MEM_LIMIT` `1g`）、語音閘道四格、登入與閒置五格、資料層三格、AI 上限四格、`LLM_MOCK_LATENCY_MS`，**全部空白＝程式預設，換版不必補**；逐項的意思與預設值在《[`.env` 怎麼填](ref-env.md)》1.7～1.9、1.13。記憶體上限的實際值要依主機記憶體與資訊室議定，議定前用預設。

**容器變唯讀**：`api`、兩個網頁服務、閘道的容器檔案系統改成唯讀（只有 `/data`、`/backups`、`/tmp` 寫得進去），日誌輪替 10 MB×5。手冊裡的指令（`db-update`、立即備份、W-20 的還原）都照舊能跑，1205 在開發機以唯讀容器與 1g 記憶體上限實測過；不要自己 `docker exec` 進容器改檔。

**退回**：退到 `v0.5.0` 時，上面這些新格留在 `.env` 沒關係（舊版 compose 不讀），`hd-tablet-care-gateways` 網路留著也不影響；照第 2 份 W-20 做。

## 1.6 迭代 49、51：三個遷移（一個重建 5 張表）、AI 閘道呼叫端金鑰、帳號停用與顯示用帳號（1205）

| W-19 哪一步 | 要做的、會看到的 |
|---|---|
| ④ 之前 | 舊版還在跑時多做一次「備份並證明還原得回來」（下面第一段）：外鍵那支遷移會重建 5 張表 |
| ② | 閘道起過的（🏥 院內 1116 起有）：`.env` 的 `LLM_API_KEY` 與閘道 `config.yaml` 的 `caller_token` 填同一組（下面第二段）。閘道沒起過就跳過 |
| ③ | 閘道起過的加 `--profile ai` 一起建（迭代 49 改了閘道程式） |
| ④ | `[5]` 多套三個遷移（下表）；`[4]` 一定要印「完整性檢查 ok」才往下 |
| ⑤ | `up -d` 也加 `--profile ai`。護理端：帳號審核頁多一欄「停用與密碼」、衛教卡片多「撤下」；登入過期或帳號被停用的分頁會自己回登入頁並寫原因（總覽螢幕例外，照舊顯示紅色示警）；稽核軌跡多幾種動作（停用、恢復、重設密碼、撤下衛教、病歷號與既有病人相近） |
| ⑥ 之後 | 總覽螢幕改用顯示用帳號開著（下面第四段），不急，可以之後找時間做 |

| 遷移 | 做什麼 |
|---|---|
| `20261208100000_iteration49_ai_content` | 衛教加撤下的時間與原因兩欄、AI 呼叫紀錄加一欄；只加欄 |
| `20261208100200_iteration49_clinical_restrict` | 七處臨床紀錄的外鍵由「上層刪掉就連帶刪掉」改成「上層刪不掉」；**重建 5 張表**（療程、平板配對、症狀回報、求助、求助原音的紀錄；原音的段落表不動），資料一列不少 |
| `20261208100300_iteration51_nurse_password_reset` | 護理端帳號加「被重設密碼的時間」一欄；只加欄 |

**外鍵那一支要先確定退得回去**：重建表中途失敗可能留下半成品，只能靠備份回到換版前。

1. ④ 之前、舊版還在跑：照《[備份、還原與關服務](ref-backup-shutdown.md)》1.2 做一次立即備份並還原驗證，`[4] 完整性檢查：ok` 才往下；檔名與雜湊記進當趟進院冊（雜湊只寫私人紀錄）
2. ④ 的 `db-update`：`[3]` 的檔名與 SHA-256 照舊抄；`[4]` 沒印「完整性檢查 ok」就停手（④ 那張表）
3. `[5]` 印 `套用了 N 個遷移：…`，從 `v0.5.0` 換上來時 1.4 那幾個與更早的也一起套，N 比 3 大；重建 5 張表照資料量要幾秒到數十秒，中途停下照 ④ 表「套用遷移失敗」那一列做 W-20，**不要重跑**
4. 換版之後才發現要退：W-20 用 `[3]` 那份備份，換版後才寫進的資料會跟著不見；第一個班次確認沒問題前，先別讓大家開始用新功能

**AI 閘道呼叫端金鑰**（迭代 49，稽核 AI-10）：`config.yaml` 新的 `caller_token` 是後端呼叫閘道時要帶的金鑰，`.env` 的 `LLM_API_KEY` 要是同一組。院內的閘道設成只准院內推論端點，沒填 `caller_token` 就判定設定有誤，AI 總開關開不起來。院內現在 `base_url` 還空著（Q-07），健康檢查照舊回 `base_url 尚未填寫`，看不出差別；照樣在這次換版設好，接上正式 GPU API（Z-23）那天才不會卡在這裡。在 ② 做：

```powershell
$b = New-Object byte[] 16; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); (($b | ForEach-Object { $_.ToString('x2') }) -join '') | Set-Clipboard; Remove-Variable b
notepad $root\config\ai-gateway\config.yaml
```

1. 第一行產生一組 32 個字元的金鑰放進剪貼簿，不印在畫面上
2. 記事本裡找 `caller_token:` 那一行（院內那份是舊範本複製的，多半沒有：加在 `api_key` 那一段下面），寫成 `caller_token: "<貼上>"`（前後的雙引號要留），存檔；閘道看到檔案變了就重新讀，不必重新啟動
3. `notepad $cfg`，`LLM_API_KEY=` 後面貼上同一組（不加引號），存檔
4. 核對兩邊一樣（只印長度與比對結果，不印金鑰）：

```powershell
$a = ((Select-String -Path $cfg -Pattern '^LLM_API_KEY=(.*)$').Matches[0].Groups[1].Value).Trim(); $y = (Select-String -Path "$root\config\ai-gateway\config.yaml" -Pattern '^caller_token:\s*"?([^"\s]*)"?').Matches[0].Groups[1].Value; "$($a.Length) $($y.Length) $($a -ceq $y)"; Remove-Variable a, y; Set-Clipboard -Value ' '
```

**成功**：印 `32 32 True`（最後一段順便把剪貼簿清掉）。`False` 或長度不是 32：回第 2、3 步看是不是貼到別行、多了空白。之後要換金鑰，兩個檔一起改，再 `docker compose --env-file $cfg up -d api`。兩邊不同時，接上 GPU API 後護理端健康檢查寫「推論伺服器回應 HTTP 401（LLM_API_KEY 與 AI 閘道的 caller_token 不符）」。

另外兩個新設定 `max_request_bytes`（一次請求最大幾位元組，預設 `1048576`＝1 MiB）、`max_tokens_limit`（後端一次最多要多少輸出，預設 `8192`，思考額度另計）一般不寫，用預設；超過分別回 413、400。新範本裡是註解掉的兩行。

**帳號停用、恢復與重設密碼**（迭代 51，母文件第 6 節第 3 題的決定）：

- 在護理端「帳號審核」→「帳號與權限」那張表的「停用與密碼」欄，三顆按鈕都要再按一次確認。**護理長／單位主管、護理站管理者、最高權限帳號**都可以按；某個帳號旁邊沒有按鈕，就是不歸你處理（例如自己的帳號、最高權限帳號），請最高權限帳號處理
- **停用**：立刻生效，那個人登入中的畫面下一個動作就回登入頁，寫「此帳號已停用，請洽護理長或護理站管理者」；資料不刪，按「恢復」後用原本的密碼登入。最後一個最高權限帳號停用不了
- **重設密碼**：畫面跳出一組臨時密碼（`XXXXX-XXXXX`），**只顯示這一次**，按「已交給本人，收起來」或離開頁面就再也看不到。**當面交給本人**，不傳訊息、不寫在便條紙貼在電腦上；忘了抄就再重設一次（前一組作廢）。本人用臨時密碼登入後只能先改密碼；連續輸錯被暫時鎖住的，重設後可以馬上登入
- 三種操作都記在稽核軌跡（誰對誰做了什麼，不記密碼）
- 最高權限帳號忘了密碼：有另一個最高權限帳號就由它重設；只有一個的話照舊找開發端，不在現場改資料庫（《[護理站登不進去與主機位址](ref-login.md)》第 2 節）

**總覽螢幕改用顯示用帳號**（迭代 51，稽核 NCORE-11）：常駐的總覽螢幕不必再掛某位護理師的帳號開著。新角色「總覽螢幕（顯示用）」只看得到總覽螢幕，不能接手求助、簽核或改任何東西。

1. 在總覽螢幕那台電腦開護理端，登入頁按「註冊申請」：工作 ID 用一個不是任何人工號的代號、名字寫「總覽螢幕」、密碼照規則訂；代號與密碼由誰保管寫進私人紀錄（密碼本身不寫）
2. 護理站管理者或最高權限帳號在「帳號審核」核准
3. 最高權限帳號在「帳號與權限」把它的角色改成「總覽螢幕（顯示用）」（要確認）
4. 總覽螢幕那台電腦登出原本的帳號，用這個帳號登入

**成功**：一登入就是總覽螢幕，網址改成別頁也一樣；不會閒置登出。系統管理的導覽版位沒開總覽螢幕時，只顯示說明與「登出」。登入 8 小時到期（`JWT_EXPIRES_IN`）時畫面出現紅色示警，請保管密碼的人重新登入；要不要讓這種帳號放長待決定。

## 1.7 迭代 52：護理端改走 HTTPS、後端的埠只綁主機本機、外殼釘 commit（1205）

沒有遷移。換版之後護理站開 `https://<IP>:18080`（舊的 `http://` 網址會自己轉過去），護理端與平板用同一張伺服器憑證；**護理站每一台電腦（含總覽螢幕）都要先信任院內 CA**，沒做的那台會看到「你的連線不是私人連線」。後端的埠（`13000`）只綁主機本機，院內其他電腦連不到。

| W-19 哪一步 | 要做的、會看到的 |
|---|---|
| 進院前 | 跟資訊室約好：護理站電腦匯入院內 CA 要系統管理員權限（下面第一段）；問清楚護理站連主機用的是不是跟平板同一個 `<IP>`（🏥 1029 起都是 `<IP>`，是的話不必填 `HD_TLS_EXTRA_NAMES`） |
| ① 之前 | 舊版還在跑時就可以先把院內 CA 匯入護理站電腦（下面第一段），匯入了對舊版沒有影響 |
| ② | `CORS_ORIGINS=` 等號後面清空，上一行加一行註解記下原本的值（`# 退回 v0.5.0 時換回：CORS_ORIGINS=http://<IP>:18080`）；`HD_PUBLIC_API_URL` 那一行**留著**（新版不讀，退回 `v0.5.0` 時舊的 compose 還要它）；護理站用別的名稱或 IP 連主機時才加 `HD_TLS_EXTRA_NAMES=<名稱>`（逗號分隔） |
| ③ | 照常 `build`（護理端改成同源建置，之後主機位址換了不必為護理端重建）；另外重建外殼建置：`docker compose --env-file $cfg --profile shell build shell-builder`（`shell.pin` 多了 `SHELL_COMMIT`，tag 被人移動過就停在這裡，**停手**找開發端） |
| ③ 之後 | 有填 `HD_TLS_EXTRA_NAMES`，或照《[平板與外殼 App](ref-tablet-2.md)》Y-14 要重建 APK 時（`v0.5.0` 釘的是外殼 `v0.3.0`，新 tag 是 `v0.4.0`）：`docker compose --env-file $cfg --profile shell run --rm shell-builder`。院內 CA 不變，平板不必重新佈建 |
| ⑤ 確認 | 上層 ⑤ 的第四行（帶 `Origin` 的放行檢查）不打，換成下面第二段的三行（第一行與上層第三行同一件事） |
| ⑤ 護理站 | 開 `https://<IP>:18080`，網址列有鎖頭、沒有憑證警告；系統管理 →「資料庫與備份」的「伺服器憑證」兩格（病人端、護理端）都是 ✓ 正常、寫著到期日 |
| ⑥ 之後 | 總覽螢幕開機自動開的網址、各台電腦的書籤改成 `https://`；平板覆蓋安裝新 APK 前，照 Y-11 以「新增裝置」的核對值核對 |

**護理站電腦匯入院內 CA**（每一台一次；院內 CA 10 年，不會跟著伺服器憑證換）。先在主機上把 CA 憑證取出來（它是公開的憑證，不是私鑰），並印出指紋：

```powershell
docker compose --env-file $cfg --profile shell run --rm --entrypoint cat shell-builder /keys/ca/ca.crt | Set-Content -Encoding ascii "$root\hospital-ca.crt"
$x = New-Object Security.Cryptography.X509Certificates.X509Certificate2 "$root\hospital-ca.crt"; $x.Subject; $x.NotAfter; $x.GetCertHashString([Security.Cryptography.HashAlgorithmName]::SHA256); Remove-Variable x
docker compose --env-file $cfg --profile shell run --rm shell-builder keys-info
```

**成功**：第三行印的 64 碼，與 `keys-info` 的「院內 CA：」那一串去掉冒號後一樣（大小寫不計），也與交接紙「外殼」那一列的院內 CA SHA-256 一樣。把 `hospital-ca.crt` 用隨身碟帶到護理站電腦，由資訊室以系統管理員開 PowerShell：先在檔案總管對那個檔按右鍵「複製路徑」，再打

```powershell
$p = (Get-Clipboard).Trim().Trim('"', "'"); $p; Test-Path $p
Import-Certificate -FilePath $p -CertStoreLocation Cert:\LocalMachine\Root
```

**成功**：第一行印出路徑與 `True`，第二行印出一列 `Thumbprint`、`Subject`。瀏覽器全部關掉重開，開 `https://<IP>:18080` 沒有憑證警告。Edge、Chrome 讀 Windows 的憑證存放區；Firefox 另有自己的，護理站用 Firefox 的話告訴開發端。

**⑤ 的檢查換成這三行**：

```powershell
curl.exe -s http://127.0.0.1:13000/api/health
curl.exe -s -k https://<IP>:18080/api/health
Test-NetConnection <IP> -Port 13000 -InformationLevel Quiet
```

| 哪一行 | 應該是 |
|---|---|
| 第一行 | `{"status":"ok",…}`：健康檢查改在主機本機打，`localhost` 也可以 |
| 第二行 | 同樣的 `{"status":"ok",…}`：護理端的服務以 HTTPS 收下、轉給後端（`-k` 是主機自己的 curl 不必信任院內 CA） |
| 第三行 | 在**護理站的電腦**上打（主機上打不準）：`False`＝院內其他電腦連不到後端的明文埠，這是對的；`True` 就是 compose 不是新版的，回 ① 看 tag |

**以後只換伺服器憑證**（加了 `HD_TLS_EXTRA_NAMES`、快到期重簽）：重跑 shell-builder 之後**不必** `restart patient-web`，病人端、護理端的服務一小時內自己換上；要立刻生效才 `docker compose --env-file $cfg restart patient-web nurse-web`。到期前 60 天「伺服器憑證」亮黃、30 天亮紅。

**退回**：退到 `v0.5.0` 時，`.env` 的 `CORS_ORIGINS` 換回 ② 註解記下的值，再照第 2 份 W-20 做；舊版護理端是 `http://<IP>:18080`，匯入的院內 CA 留著沒關係。

---

上層：《[本系統換版與退回](ref-upgrade.md)》｜[部署手冊目錄](index.md)

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|

[← 回部署手冊目錄](index.md)
