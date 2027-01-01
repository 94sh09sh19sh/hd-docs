# 實作規格書 4.54 迭代 54：改部署到 Linux 主機——程式、抓取腳本與現場腳本跟上

上層文件：《[實作規格書](../../implementation-spec.md)》第 4 章

## 摘要

- 來源：1213 醫師希望本系統改部署到院內一台 Linux 主機（Q-44，《部署規範》0.1.3）；遷移規劃之一第 6 節、之二第 7 節、之三第 4 節列的程式工作，1213 排成這個迭代
- **1214 54A 做完**：範本與註解兩種主機都寫、抓取腳本 `v0.4.0`（systemd timer、Linux 上擋 Windows 路徑）、開發機 WSL2 的 Ubuntu＋Docker Engine 演練環境驗過四個假設；容器讀留底選「compose 加附加群組」（新一格 `HD_HOSPITAL_FILES_GID`）
- **2027-01-01 54B 做完**：現場腳本九支（`deploy/linux/`）、抓取腳本 `v0.4.1`、與新主機同版本的環境從零演練兩次、第七次進院冊；演練抓到兩個會讓部署失敗的問題，都修了。**DEP-22 要實機的那幾項同一天用平板 `TB-00` 做完，外殼改出 `v0.4.1`；正式 tag 還沒打**
- 分兩段：**54A 現在就能做**（註解與範本兩種主機都寫、抓取腳本加 Linux 排程、開發機的 Linux 演練環境與四個假設）；**54B 在第六次進院之後**（現場步驟腳本、診斷包、依主機狀態調整、從零演練、打下一個 tag）
- 程式邏輯與設定值不改：執行期本來就在 Linux 容器裡；沒有 schema、遷移、新路由
- 動到兩個 repo：本 repo（註解、範本、兩支驗收腳本、現場腳本）、`hd-hospital-fetch`（systemd 範本與安裝腳本、設定範本、路徑防呆）
- 舊主機停在 `v0.5.0`、不再換版（DEP-48），新 tag 不必再顧 Windows 主機的部署；開發機仍是 Windows，模擬部署照舊要能在 Docker Desktop 跑
- 部署用那台現有的共用帳號（`LQ-02`，1228 確認只有這一個、編號 1000），資料夾照 `/srv`（`LQ-04`），位址固定、護理站與平板都連得到（`LQ-10`）

## 4.54 迭代 54：改部署到 Linux 主機——程式、抓取腳本與現場腳本跟上（1213 新增；54A 1214 完成，54B 2027-01-01 完成）

> 來源：1213 使用者轉達醫師要求、同日定四件（下一個 tag 直接上新主機、資料不搬、院內主機不裝 Claude Code、抓取腳本跟著搬）。規劃、閘門與切換順序在《[改部署到 Linux 主機：遷移規劃](../../../notes/linux-host-migration.md)》，規則在《[部署規範](../../deployment-spec.md)》DEP-21 新表、DEP-37 第 6 項、DEP-38 暫行做法、DEP-48。

### 54A 現在就能做（不等主機狀態）

| # | 主題 | 做法 | 依據 |
|---|---|---|---|
| A1 | 設定範本兩種主機都寫 | `deploy/hospital.env.example`：路徑例補 Linux 寫法（`/srv/hd-tablet-care/...`）；`JWT_SECRET` 的產生方式補 `openssl rand -base64 48`（去掉 `+`、`/`、`=`，至少 32 位元組）；`COMPOSE_FILE` 補「Linux 用冒號、Windows 用分號」 | 之一第 1 節第 1、9 項 |
| A2 | compose 與服務的註解 | `docker-compose.yml`、兩個附加 compose 檔開頭與各服務註解的 `<設定目錄>\.env`、`D:\…` 補 Linux 寫法；「沒人登入 Windows 時 Docker Desktop 不會起來」補 Linux 是系統服務、開機啟用即可；附加 compose 檔補「Linux 上資料夾不存在 `api` 起不來」 | 之一第 1 節第 4、5 項、第 6 節 |
| A3 | 印給操作者看的字 | `services/shell-builder/build-shell.sh` 的 `<設定目錄>\\.env`；`apps/api/scripts/data-export.mjs` 的說明與輸出包讀我檔的 `Get-FileHash` 補 `sha256sum`；`services/` 三份 README 與閘道設定範本的 PowerShell 區塊補 bash；`Dockerfile` 開頭「正式主機是 x86-64 的 Windows 工作站」改寫 | 之一第 6 節 |
| A4 | 兩支比對範本的驗收腳本 | `scripts/verify-iteration32.mjs`、`verify-iteration32-3.mjs` 各寫死比對範本的一行（分號那一行、PowerShell 那一行），跟著 A1 改成比對新寫法 | 之一第 6 節 |
| A5 | 抓取腳本的 Linux 排程（`hd-hospital-fetch` repo） | 加 systemd 的 `.service`、`.timer` 範本（每 3 分鐘、`Type=oneshot`、`TimeoutStartSec=600`、以部署帳號跑）與安裝、移除腳本，對應現在的 `install-task.ps1`、`uninstall-task.ps1`；沒有 `sudo` 時的 crontab 一行寫進 README | 之二第 2、7 節 |
| A6 | 抓取腳本的設定範本與防呆 | `config.example.json` 補 Linux 路徑（或另附一份 Linux 範本）；**路徑防呆**：在 Linux 上讀到磁碟機代號開頭的路徑就當設定錯誤、結束碼 `2`，不默默在設定檔旁建出怪名字的資料夾 | 之二第 7 節（防呆原標選做，這裡排進來，理由：切換當天照抄 Windows 路徑不會顯示任何錯誤） |
| A7 | 抓取腳本的文件與測試 | README 與部署決策紀錄補 Linux 排程與換主機後的情形；在 Linux 環境跑一次全部測試（需要 `pythonw.exe` 的那一項自動略過）；版號照該 repo 的慣例往上加 | 之二第 7 節 |
| A8 | 開發機的 Linux 演練環境 | 開發機另備一套 Linux＋Docker Engine（不是 Docker Desktop），發行版先選常見的 LTS，`LH-01`、`LH-13` 回來後改成與新主機相同；不進 repo、不寫進手冊（開發端自己的事） | 之三第 4 節；DEP-22 的 1213 段 |
| A9 | 在 A8 驗四個假設 | ① 主機目錄照 DEP-37 第 6 項設擁有者，備份寫得進去、另建的編號 1000 帳號讀不到；② `COMPOSE_FILE` 用冒號生效、院方資料夾不存在時 `api` 起不來；③ 抓取腳本以 systemd timer 對模擬院方 API 跑三輪，時段外跳過、鎖檔正常；④ 容器讀留底資料夾的權限三選一（存取控制清單、部署帳號就是 1000、compose 加附加群組）實測後選定 | 之六第 6 節；之二第 2 節 |

A9 ④ 若選「compose 加附加群組」要改 compose，屬本迭代範圍，選定後補進 A2。（1214 選了，見下面 A9 那一列）

### 54A 實際做法（1214 完成）

v0 `e4613eb`（A1～A4）與 `9b2808a`（A2 補附加群組）；`hd-hospital-fetch` `48b208d`（tag `v0.4.0`，A5～A7）。演練輸出在私人 repo 的 `deploy/records/1214-linux-drill/`。

| # | 實際做法 |
|---|---|
| A1 | `hospital.env.example`：路徑例 `/srv/hd-tablet-care/…` 與 `D:\…` 並列；`JWT_SECRET` 加 `openssl rand -base64 48 \| tr -d '\n=' \| tr '+/' '-_'`（64 字、與 PowerShell 那一行同一套字元）；`COMPOSE_FILE` 分 Linux（冒號）、Windows（分號）兩行註解；補「Linux 上 `.env` 設 600」「Linux 上院方資料夾不存在 `api` 起不來，先讓抓取腳本跑過一輪」；加一格 `HD_HOSPITAL_FILES_GID`（A9 ④） |
| A2 | `docker-compose.yml` 與三個附加檔：例子一律寫 `<設定目錄>/.env`（PowerShell 也認得斜線，不必寫兩套）；`restart: always` 那段補 Linux 是系統服務；DEP-23、日誌輪替、備份目錄擁有者 1000 的註解；兩個讀檔附加檔補 `create_host_path: false` 在 Linux 有效、**加 `group_add: ["${HD_HOSPITAL_FILES_GID:-1000}"]`**（空白＝容器本來的群組，等於沒加） |
| A3 | `Dockerfile` 開頭改寫（舊主機停在 `v0.5.0`、下一個 tag 起是 Linux 主機、架構待 G1）；`build-shell.sh` 印的字、兩個服務的 `Dockerfile` 註解改斜線；`data-export.mjs` 的說明與輸出包讀我檔補 `sha256sum -c SHA256SUMS.txt`；`services/` 兩份有 PowerShell 區塊的 README 改成 bash 區塊並註明兩種主機都照打（語音閘道那份本來就沒有）；AI 閘道範本的呼叫端金鑰補 `openssl rand -hex 16` |
| A4 | `verify:iteration32`、`32-3` 改成兩行都要在（原本那一行一字不改照比對），只會更嚴；記在《既有驗收腳本改動紀錄》第五十三次 |
| A5 | `systemd/hd-hospital-fetch.service.in`（`Type=oneshot`、部署帳號、`TimeoutStartSec=600`、`UMask=0027`、`NoNewPrivileges`、`ProtectSystem=full`）與 `.timer.in`（`OnCalendar=*:0/N`、不補跑）；`install-systemd.sh`（`--print` 只印不改、拒絕 root、頻率要整除 60、放單元檔前以部署帳號讀一次設定）、`uninstall-systemd.sh`（不停正在跑的那一輪）；crontab 一行寫進 README |
| A6 | 另附 `config.example.linux.json`；路徑防呆擋磁碟機代號開頭（`C:\`、`C:/`、`C:`）與網路芳鄰（`\\主機\分享`），四個路徑欄位都擋，印「設定錯誤 … Windows 的路徑寫法」、結束碼 2、不建資料夾、不連院方 |
| A7 | README 加「換到 Linux 主機」、部署決策紀錄加 4.1（結論照舊：主機上的獨立腳本、不進容器）；版號 0.3.0 → 0.4.0，照慣例打 tag 與 Release（只有原始碼）；測試 83 項（加 `LinuxPathGuard` 4 項、`test_systemd.py` 7 項）：Linux 通過、略過 9（沒有 node、沒設 `HD_SIM_URL`、沒有 `pythonw.exe`），Windows 通過、略過 15 |
| A8 | 開發機 WSL2 裡的 Ubuntu 26.04 LTS（x86-64、systemd 開著），Ubuntu 套件庫的 Docker Engine 29.1.3、Compose 2.40.3、buildx 0.30.1；另開部署帳號（編號 1001），開發機原本的個人帳號（編號 1000）當成「新主機上編號 1000 的人」。不進 repo、不寫進手冊 |
| A9 | ① 過：遷移、換版腳本寫更新前備份、`api` 健康，編號 1000 讀不到備份；上層放寬成 755 時讀得到（上層 750 是關鍵）。② 過：冒號兩個檔都讀到；分號被當成一個檔名、結束碼 1；資料夾不存在時 `bind source path does not exist`、結束碼 1。③ 過：三輪成功、時段外跳過且不寫狀態檔、鎖檔在時跳過、拿掉後恢復。④ 三種都讀得到，**選 compose 加附加群組**：主機上編號 1000 的人在任何情況都讀不到；存取控制清單在上層目錄被放寬時會讓那個人讀到，部署帳號就是 1000 要看 `LH-04`。選定後用改好的 compose 再驗一次 |

### 與規劃不同

| 規劃 | 實際 | 為什麼 |
|---|---|---|
| A2 補 Linux 寫法（兩套並列） | `<設定目錄>/.env` 一律寫斜線 | PowerShell 與 bash 都認得斜線，一套就夠；`D:\…`、`/srv/…` 這類主機路徑才兩種並列 |
| A3「三份 README 補 bash」 | 兩份（AI 閘道、外殼建置）；語音閘道的 README 沒有 PowerShell 區塊 | 照實際內容 |
| A7「在 Linux 環境跑一次全部測試」 | 另加 `test_systemd.py`（只在 Linux 跑） | 安裝腳本的參數檢查與填出的單元檔要有測試，不只靠演練 |
| A9 ④ 三選一 | 附加群組為主；部署帳號就是 1000 時不必填 | 見上表 A9 |
| 部署帳號讀備份 | 讀不到（`backups` 擁有者 1000、權限 700） | 實測才發現；送往另一台機器（DEP-06）要用 root 或 `sudo`，與金鑰備份相同，寫進 DEP-38 |

### 驗收現況（1214）

- 驗收 1：`verify:iteration32`、`verify:iteration32-3` 通過；`check:container`、`check:egress` 全綠；`npm run gate` 兩次都通過（A1～A4 之後、加附加群組之後，各 70 項、略過 2、失敗 0）
- 驗收 2：`hd-hospital-fetch` 在 Linux 全部測試通過；路徑防呆對 `C:\…` 回結束碼 2、資料夾裡只剩 `config.json`
- 驗收 3：四份輸出存在私人紀錄；結論寫回之六第 6 節、之一第 2 節、之二第 2 節與《部署規範》DEP-37 第 6 項、DEP-38（「待驗」拿掉）
- Windows 開發機上的模擬部署：附加群組在 Windows 主機與模擬部署不必填（空白是 1000）；`docker-compose.hospital-files-sim.yml` 沒動。Docker Desktop 上沒有另外起一次
- 驗收 4、5（54B）：見下面「54B 驗收現況」

### 之後補

- 部署手冊（PowerShell 寫的）還沒出 Linux 版：照「不在這個迭代」第一列另寫；寫的時候 `HD_HOSPITAL_FILES_GID`、`.env` 600、抓取腳本的 systemd 安裝要寫進去
- 外殼建置沒在 A8 跑：留給 B6
- 檢驗資料夾（`HD_LAB_DIR`）是學長的程式寫的，第六次進院不看它的資料夾（1227 定）；真的要讀檢驗資料時再問學長寫檔的帳號與群組

### 54B 等第六次進院回來（主機狀態與閘門判過）

**1228 主機狀態回來了**（《[第六次進院紀錄](../../../deployment/record-6-1228.md)》），六個閘門都過。對下表的影響：

- **A8 的演練環境換成** Ubuntu 22.04、Docker Engine 26.1.4、Compose 2.27.1、buildx 0.14.1（官方套件，不用發行版的），部署帳號改成編號 1000、在 `docker` 與 `sudo` 群組
- **B1 沒有要調整的**：x86-64、Compose 與 buildx 都夠、AppArmor 不是 SELinux
- **B2 每站試三次**，三次都不通才算不通，並分開印「主機側」與「容器裡」：1228 主機側有 5 組不通、6 分鐘後全通（VR-02）。另加一項：有沒有等著重新開機
- **B3** 部署帳號就是 1000，`HD_HOSPITAL_FILES_GID` 留空；建置中途斷線要能直接重跑
- **B2～B5 都要守 DEP-49**（1228 新增）：同機有透析室正式的 IDH 系統與別人的抓取腳本。現場腳本只對本系統的 compose 專案下指令，不重新啟動 Docker、不重新開機、不清理整台、不整機更新套件；B2、B3、B4 開始與結束各記一次在跑的程式、容器、`8000` 與 `8501` 兩個埠，少了任何一個就印 ✗ 並停下
- **抓取腳本**：`install-systemd.sh` 沒指定 `--python` 時可能抓到 miniconda 的那一支（VR-04）。手冊寫明要加 `--python /usr/bin/python3`；要不要改成預設優先用系統的 Python，做 54B 時一起定

| # | 主題 | 做法 | 等什麼 |
|---|---|---|---|
| B1 | 依主機狀態調整 | 新主機是 arm64：先在 A8 用同架構驗外殼建置，不行就改在別處建（閘門 G1）；Docker 或 Compose 版本、buildx 不夠：照 DEP-04 先問，不自行升級；Red Hat 系開著 SELinux：compose 掛載要不要加標記另行評估 | `LH-01`、`LH-13`、`LH-20`、`LH-42` |
| B2 | 前置檢查腳本 | bash，只讀不改：印架構、Docker 與 Compose 版本、buildx、目前帳號能不能下 `docker`、磁碟剩餘、對外連線（`LH-26` 那幾站）、三個埠有沒有被佔；逐項印 ✓／✗ 與下一步，**不印任何病人資料** | 閘門與 `LH-xx` 的結果，決定哪幾項能自動判 |
| B3 | 從零部署腳本 | 把《從零部署本系統》的主機步驟收成一支：建目錄與擁有者（DEP-37 第 6 項）、檢查 `.env`（冒號、`JWT_SECRET` 長度、權限 600）、建兩個資料卷、建置、套遷移、起服務、建外殼、金鑰備份與驗證、立即備份並驗證還原；每一步印結果，失敗就停在那一步並印處置 | `LH-02`～`LH-04`（現有帳號的權限與編號）、`LQ-04`（目錄位置，1227 已答 `/srv`） |
| B4 | 換版腳本 | 之後在新主機換版用：備份並驗證還原 → 套遷移 → 起新版，失敗照 W-20 退回（DEP-19、《資料庫使用規範》第 18 條）；這次切換是從零部署，用不到 | B3 |
| B5 | 看狀態與診斷包 | 一支印版本、容器健康、磁碟、抓取狀態檔、最近的錯誤；診斷包把同樣內容打成一份，**先濾掉可能含病人資料的行**（病歷號樣式、姓名欄、院方回應），出錯時拍這一份或傳這一份即可 | B3 |
| B6 | 從零演練 | 在 A8（已改成新主機的發行版與 Docker 版本）用 B2～B5 從零走一次，連 DEP-22 的一輪，輸出存下來；通過才打下一個 tag | B1～B5 |

### 54B 實際做法（2027-01-01 完成）

演練輸出在私人 repo 的 `deploy/records/0101-linux-deploy-drill/`。

| # | 實際做法 |
|---|---|
| B1 | 沒有要調整的。演練環境換成 Ubuntu 22.04、Docker 26.1.4、Compose 2.27.1、buildx 0.14.1，部署帳號編號 1000、有 `docker` 與 `sudo` |
| B2 | `preflight.sh`：主機、Docker、磁碟、連接埠、對外連線（主機側與容器裡分開，每站最多三次）、本系統現況、等著重新開機。只看不改 |
| B3 | `env-init.sh` 只問三件（位址、管理者帳號、初始密碼），其餘照範本與目錄填，`JWT_SECRET` 自動產生；`deploy.sh` 十步，每步先看做過沒有，斷線或 `Ctrl+C` 之後打同一行接著做 |
| B4 | `upgrade.sh`：先建置、再停服務、備份並驗證還原、套遷移、起新版；`--rollback` 用舊映像檔加換版前那份備份，新版的資料庫移到旁邊不刪 |
| B5 | `status.sh`、`--bundle`：診斷檔濾掉病歷號、姓名欄、院方回應與主機位址 |
| B6 | 從零走兩次。第二次在另一個全新的環境，把進院冊的指令逐塊照抄跑 |
| 規劃外 | `hospital-files.sh`（讀檔開、查、關）、`neighbors.sh`（DEP-49 的前後核對）、`dc.sh`（手打 compose 的入口） |
| 抓取腳本 | `v0.4.1`：排程預設優先用 `/usr/bin/python3`，沒有才照 PATH（VR-04） |
| 護理站憑證 | 院內憑證改放在 App 下載頁，護理站電腦自己下載、核對、匯入；院內不准用隨身碟 |

**演練抓到、修好的**

| 問題 | 不修會怎樣 | 修法 |
|---|---|---|
| 外殼 `v0.4.0` 一行註解的 `https://h` 被零院外連線檢查當成院外網址 | App 建不出來，部署停在第 6 步 | `prepare-source.sh` 放行沒有點、字母開頭的單一名稱；有點的與純數字照擋 |
| Compose 2.27.1 不讀 `--env-file` 裡的 `COMPOSE_FILE`（54A 用 2.40.3 驗，會讀） | 讀檔的附加檔沒帶到，院方資料夾沒掛上、沒有明顯的錯誤 | 腳本自己把它拆成 `-f`；手打一律用 `dc.sh` |
| 建置失敗的訊息裡有 `--connect-timeout`，被當成斷線 | 白重試兩輪才停 | 只看最後一段、排除指令本身的字 |
| 研究用的假名化金鑰目錄預設是資料卷 | 備份軟體拿不到，遺失時退出研究的名單失效 | 放主機目錄 `export-keys`，跟資料庫一起備份 |
| `status.sh` 說憑證快到期，`deploy.sh` 卻略過 | 照提示做也不會續簽 | 剩不到 30 天就不略過，門檻與 `build-shell.sh` 相同 |

### 54B 驗收現況（2027-01-01）

- 驗收 4：過。什麼都沒裝、分號、擁有者錯、磁碟不夠都停在第 1 步，處置都對；另驗目錄沒建、遷移失敗、tag 打錯、同機程式少一個
- 驗收 5（DEP-22 一輪）：

| # | 結果 |
|---|---|
| 1 | 過，兩次 |
| 2 | 過：平板 `TB-00` 從下載頁安裝、佈建、固定，護理端約 1 秒後「固定中」、外殼版本正常 |
| 3、4 | 用程式走過護理站與平板的兩個 HTTPS 埠（配平板、問卷、求助 20 毫秒推到護理端）；再用平板 `TB-00` 走一次，也過 |
| 5 | 過：解除固定後約 1 秒護理端「已跳出」 |
| 6 | 過：換版（含一支測試遷移）、退回後病人與療程筆數一致 |
| 7 | 後半過：正式設定下 `LLM_PROVIDER=lab` 拒絕啟動。前半（接實驗室閘道草擬）沒有重跑 |
| 8 | 過：病人與床位自動出現；正式設定指向模擬時拒絕啟動 |

- `verify:iteration54`（新增，靜態）全部通過；`npm run gate` 失敗 0
- 沒演練到的：GitHub 部署金鑰的登記、Windows 匯入憑證的畫面、真的院方 API
- **實機抓到一件**：重新開機後 App 不會自己出來，Android 10 起擋背景程式開畫面。外殼 `v0.4.1` 加「顯示於上方」權限（`SYSTEM_ALERT_WINDOW`，系統對有這個權限的 App 放行），佈建時帶使用者去開；契約不變，`shell.pin` 改釘 `v0.4.1`。重新開機三次都有出來
- 平板開機會跳出系統的「軟體更新」：在 `TB-00` 停用三星的更新程式，做法在《[平板與外殼 App（第 2 份）](../../../deployment/ref-tablet-2.md)》Y-10

### 不在這個迭代

| 東西 | 為什麼、在哪 |
|---|---|
| 部署手冊出 Linux 版、新主機的進院冊 | 文件工作；2027-01-01 寫好：《[第七次進院](../../../deployment/visit-7-linux.md)》、《[Linux 新主機的日常維運](../../../deployment/ref-linux.md)》 |
| 在院內主機裝 Claude Code | 1213 定現階段不裝（DEP-04 的 1213 段） |
| 把資料從舊主機搬到新主機的工具 | 1213 定資料不搬（DEP-48） |
| 舊主機撤除 | 操作，不是程式；照之六第 5 節，醫師確認 |
| `compose` 沒列的七個設定值（3.11「還沒做」） | 與換主機無關，另排 |

### 驗收

1. A1～A4：`verify:iteration32`、`verify:iteration32-3` 改完照舊通過；`check:container`、`check:egress` 全綠；範本與註解裡 Windows、Linux 兩種寫法都在，Windows 開發機上的模擬部署照舊跑得起來
2. A5～A7：`hd-hospital-fetch` 在 Linux 環境全部測試通過；路徑防呆對 `C:\...` 樣式的路徑回結束碼 `2`、沒有建出任何資料夾
3. A9：四個假設各有一份輸出存下來，結論寫回之六第 6 節與 DEP-37 第 6 項、DEP-38（「待驗」拿掉或改寫）
4. B2～B5：在 A8 對「什麼都沒裝」「`.env` 寫成分號」「目錄擁有者錯」「磁碟不夠」四種情形各跑一次，都停在對的地方、印對的處置
5. B6：DEP-22 的一輪全部通過，輸出存下來

### 外部依賴

| 段 | 擋在哪 |
|---|---|
| 54A | **不擋**。A8 的發行版可以先用常見的，主機狀態回來再換 |
| 54B | 程式與演練做完。**打 tag** 等使用者決定時間（DEP-22 第 2～5 項 2027-01-01 用平板走完）；部署日期另等 `LQ-14`、`LQ-15`（`LQ-12` 不擋部署，`LQ-13` 1228 已答） |

### 待決定

| 題 | 現在的傾向 |
|---|---|
| DEP-22 之後每個 tag 是不是都改在 Linux 環境實測 | 新主機那一個 tag 一定在 Linux 做；之後的還沒定 |
| 抓取腳本排程用 systemd timer 還是 crontab | 有 `sudo` 用 systemd timer（之二第 2 節）；1228 有 `sudo`，**定 systemd timer** |
| 現場腳本放哪 | **定 `deploy/linux/`**，跟著 tag 走 |

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
