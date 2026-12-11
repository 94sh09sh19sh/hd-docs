# 第二次進院（1001）· 從零部署本系統之七：`.env` 怎麼填（開始之前、逐項填）

上層文件：[《第二次進院（1001）· 從零部署本系統》](visit-2-system.md)

> - 狀態：**已照做 1001，凍結**。這是 1001 照著填的那一版（當時的 tag 是 `v0.3.0`）；之後範本又多了幾項（例如 `HD_EXPORT_DIR`、讀檔的資料夾），現行填法：🏥 照[《`.env` 怎麼填》](ref-env.md)、🧪 照[《`.env` 怎麼填之一：開發機演練》](ref-env-simulation.md)
> - 1117 由舊的第十四冊之一（實際部署）、之二（模擬部署）併成一份；🏥 院內正式主機、🧪 開發機演練每一項分開寫；拆成《之七》《之八》兩份
> - 沒有步驟編號，接在 N-11（＝W-11、Y-03）

## 摘要

- 只做一件事：N-11 那一份 `.env` 每一行要填什麼；🏥 院內主機與 🧪 開發機用同一份範本、同一批變數，只是值不同
- 變數的真本是 repo 裡的 `deploy\hospital.env.example`（每一項上面都有註解），規則的真本是《[部署規範](../requirements/deployment-spec.md)》v3.0；本冊與範本不一致時以範本為準
- 🏥 範例的 `hd-server` **不是院內主機的名字**；1001 實際的根目錄是 `C:\hd\hd-tablet-care`，不是範例的 `D:\hd-tablet-care`
- 🧪 這一版的護理端位址用 `localhost`；後來改成開發機的區網 IP，因為 1001 院內卡住的登入問題，用 `localhost` 模擬部署永遠練不到（紀錄 M-12 第 13 項）
- 第 0 節：三份很像的檔案、寫法的四條規矩、🏥 進院前要先拿到的答案、🧪 要先查好的兩件事
- 第 1 節逐項填：版本、主機目錄、連接埠、位址、外殼 App、身分驗證、備份與磁碟、AI、其他營運參數
- 填好的樣子、核對、日後修改、差異總表與保管在《之八》

## 0. 開始之前

### 0.1 有三份很像的檔案，只有一份是對的

| 檔案 | 給誰用 | 這次要不要碰 |
|---|---|---|
| `repo\deploy\hospital.env.example`（🧪 `C:\hd-sim\repo\deploy\hospital.env.example`） | 部署用的**範本** | 複製它，**不要直接改它** |
| `$root\config\.env`（🏥 例如 `D:\hd-tablet-care\config\.env`；🧪 `C:\hd-sim\config\.env`） | 部署用的**設定**，由上面那份複製來 | **要填的就是這一份** |
| `repo\.env.example`；🧪 也包括你平常開發的工作目錄裡的 `.env` | 日常開發（`npm run dev`）用 | **不要碰，也不要拿來抄**。變數名稱不同，抄過來會壞；🧪 工作目錄那份的 `LLM_PROVIDER=lab` 之類的值在這裡會讓後端拒絕啟動 |

開檔的指令（N-11；🧪 先打 N-08 的開工三行，`$root` 是 `C:\hd-sim`）：

```powershell
Copy-Item $root\repo\deploy\hospital.env.example $cfg
notepad $cfg
```

### 0.2 寫法的四條規矩

🏥 與 🧪 相同：

| 規矩 | 對 | 錯 |
|---|---|---|
| 一行一個，等號前後**不要空格** | `HD_API_PORT=13000` | `HD_API_PORT = 13000` |
| 值**不要加引號** | `HD_BACKUP_DIR=D:\hd-tablet-care\backups` | `HD_BACKUP_DIR="D:\hd-tablet-care\backups"`（雙引號裡的 `\` 會被當成跳脫字元） |
| 密碼類的值**不要含** `$`、`#`、空白、引號 | `Hd-Init-2026x` | `Hd$Init#2026`（`$` 會被當成變數、`#` 之後會被當成註解） |
| `#` 開頭的行是說明，**不要刪**，也不要把值寫在它後面 | | |

存檔時用記事本預設的 UTF-8 即可。

### 0.3 🏥 進院前要先拿到的答案

`.env` 有幾項不是你能自己決定的。**下面這張表空著一格，就填不完 `.env`**——所以它們都要在進院前問到（N-02）：

| 要什麼 | 誰給 | 用在哪幾項 |
|---|---|---|
| 三個連接埠（後端、護理端、病人端） | 資訊室。**0930 已確認**：`13000`、`18080`、`18081` | `HD_API_PORT`、`HD_NURSE_PORT`、`HD_PATIENT_PORT`，以及所有位址 |
| 主機的名稱或 IP（**護理站電腦**用哪個連得到） | 資訊室 | `HD_PUBLIC_API_URL`、`CORS_ORIGINS` |
| 主機的名稱或 IP（**平板**用哪個連得到） | 資訊室 | `MDM_KIOSK_BASE_URL` |
| 放本系統的磁碟 | 資訊室 | `HD_BACKUP_DIR`、`HD_CONFIG_DIR`、`HD_SHELL_SRC_DIR` |
| 要交付的 tag | 你自己（N-03） | `HD_IMAGE_TAG` |
| 第一個管理員帳號的工號與名字 | 護理長 | `SUPER_ADMIN_WORK_ID`、`SUPER_ADMIN_DISPLAY_NAME` |

這一版寫「都在 N-02 的問題清單裡」，**實際上主機名稱或 IP 那一題不在**（W-03 那張表沒有），1001 只能在現場決定（紀錄 M-04）。

> ⚠️ **主機名稱還是 IP，擇一之後不要再換。** 平板的伺服器憑證就簽這個名字；換了要重簽憑證、每一台平板重新佈建。選的原則：平板與護理站在院內網路上**確定連得到、而且不會變**的那一個。IP 由 DHCP 發的話可能會變，要請資訊室固定下來。

下面 🏥 的範例一律假設：主機名稱 `hd-server`、三個埠 `13000`、`18080`、`18081`（0930 資訊室確認的實際值）、根目錄 `D:\hd-tablet-care`、tag `v0.2.0`。**這些只是範例，請換成你拿到的答案。**

### 0.4 🧪 要先查好的兩件事

模擬部署的值幾乎都是固定的，只有兩件要自己查：

**一、要測的 tag**：N-03 準備的那一個，也就是 N-10 `git describe --tags` 印出來的。

**二、開發機的區網 IP**（手機要用它連開發機）：

```powershell
ipconfig
```

找「無線區域網路介面卡 Wi-Fi」那一段的 **IPv4 位址**，例如 `192.168.1.23`。

| 注意 | 為什麼 |
|---|---|
| 要用 **Wi-Fi 那一張網卡**的 IP，不是 `vEthernet (WSL)` 或 `vEthernet (Default Switch)` 那幾段 | 那幾張是 Docker 與 WSL 的虛擬網卡，手機連不到 |
| 手機要連**同一個 Wi-Fi** | 不同網段互相看不到 |
| IP 每次連線可能會變 | 變了要照第 5 節處理。**同一輪模擬部署之內不要換 Wi-Fi** |

下面 🧪 用 `192.168.1.23` 當範例，**請換成你查到的**。

---

## 1. 逐項填

照範本由上往下的順序。每一項寫 🏥 與 🧪 各填什麼；「🧪 不同」那一欄打勾的，就是模擬部署要特別留意的地方。

### 1.1 版本

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `HD_IMAGE_TAG` | 與 N-10 `git describe --tags` 印出來的**完全相同**，例如 `v0.2.0` | 要測的 tag，例如 `v0.2.0` | |

- 映像檔的名字會帶這個值（`hd-tablet-care:v0.2.0`）。舊版映像檔不刪，回退時才找得到。
- **填錯**：與 checkout 的 tag 不同 → 建出來的映像檔名字和內容對不上，日後沒人說得清它是哪一版。
- 之後只在**更新或回退**時改它（[《本系統換版與退回》](ref-upgrade.md) W-19、W-20）。
- 🧪 要測更新演練時，會另打一個測試 tag（容器路線原冊第 7 節，[《從零部署本系統之一：容器路線的原冊》](ref-fresh-install-detail.md)），那時照 W-19 把 `HD_IMAGE_TAG` 改成測試 tag。

### 1.2 主機目錄

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `HD_BACKUP_DIR` | 備份資料夾的**完整路徑**，例如 `D:\hd-tablet-care\backups` | `C:\hd-sim\backups` | ✓ 根目錄不同 |
| `HD_CONFIG_DIR` | 這份 `.env` 所在的資料夾，例如 `D:\hd-tablet-care\config` | `C:\hd-sim\config` | ✓ 根目錄不同 |

- 兩個資料夾都要先存在（N-08 建的）。**填錯**：`bind source path does not exist`。
- 不准放在雲端同步資料夾、網路磁碟機、RAM 磁碟、`C:\Users\<帳號>\` 底下的桌面／文件／下載（DEP-21、DEP-37）。🧪 一樣不要放在 OneDrive 或這些地方，模擬部署要練的就是院內那套規矩。
- `HD_CONFIG_DIR` **不能是 `repo` 底下**：某一次「整個刪掉重新 clone」會把設定一起刪掉（DEP-08）。
- 🏥 1001 實際填的是 `C:\hd\hd-tablet-care` 底下的資料夾（紀錄 M-03）。

### 1.3 連接埠

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `HD_API_PORT` | 資訊室給的**後端**埠，例如 `13000` | `13000` | ✓ 自己挑，不必登記 |
| `HD_NURSE_PORT` | 資訊室給的**護理端**埠，例如 `18080` | `18080` | ✓ |
| `HD_PATIENT_PORT` | 資訊室給的**病人端**埠，例如 `18081` | `18081` | ✓ |

- 三個都必填、沒有預設值。**填之前照 N-07 確認沒人在用**。
- 🏥 **填錯**：與別的專案撞到 → `address already in use`；更糟的是現在沒撞、某次重新開機兩邊啟動順序對調才撞。所以一定要**登記**，不是「看起來沒人用」就好。
- 🧪 故意**不用** `3000`、`5173`、`5174`：那是平常 `npm run dev` 用的，兩者同時開會撞。N-07 查到被佔用時，自己換一個，後面所有用到那個埠的地方跟著改。

### 1.4 位址

這三項最容易填錯，填錯的症狀都是「頁面開得了，但資料打不回來」。

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `HD_PUBLIC_API_URL` | **護理站電腦**連得到的後端位址：`http://<主機>:<後端埠>`，例如 `http://hd-server:13000` | `http://localhost:13000` | ✓ 實際部署是院內主機名稱 |
| `CORS_ORIGINS` | **護理端**的位址：`http://<主機>:<護理端埠>`，例如 `http://hd-server:18080` | `http://localhost:18080` | ✓ |
| `MDM_KIOSK_BASE_URL` | **平板**要連的病人端位址，**一律 `https://`**：`https://<主機>:<病人端埠>`，例如 `https://hd-server:18081` | `https://192.168.1.23:18081`（**換成你的 IP**） | ✓ 用開發機的區網 IP |

- `HD_PUBLIC_API_URL` **會在建置時寫進護理端的網頁檔案裡**。事後改它，要重新 `build` 再 `up -d`，只重新啟動沒有用。
- `CORS_ORIGINS` 的主機與埠要與護理站瀏覽器網址列上看到的**一字不差**（`hd-server` 與 `hd-server.hospital.local` 算兩個不同的來源）。病人端與後端同一個來源，**不必列**。
- `MDM_KIOSK_BASE_URL`：
  - 開頭**一定是 `https://`**（🧪 也一樣）。寫成 `http://`，`shell-builder` 會拒絕、平板的外殼也會拒收 QR code。
  - **不能是 `localhost`**：平板（🧪 手機）上的 `localhost` 是平板自己。
  - 埠與 `HD_PATIENT_PORT` 相同。
  - 結尾不要加 `/`。
- 🧪 護理端只在開發機自己的瀏覽器開，所以用 `localhost`。想從**另一台電腦**開護理端時，`HD_PUBLIC_API_URL` 與 `CORS_ORIGINS` 也要改成區網 IP，而且 `HD_PUBLIC_API_URL` 改了要重新 `build`（它寫在網頁檔案裡）。一般模擬部署不需要。
- 🏥 1001 填的是**主機名稱**（`hostname` 印出的那一個，紀錄 M-04 的 1005 補記）；1029 改成 IP。

### 1.5 外殼 App

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `HD_SHELL_SRC_DIR` | 外殼 repo 的 clone 位置（N-19 會 clone 到這裡），例如 `D:\hd-tablet-care\hd-kiosk-shell` | `C:\hd-sim\hd-kiosk-shell` | ✓ 根目錄不同 |
| `HD_SHELL_SIGNING` | **`hospital`**（範本預設就是，不要改） | **`dev`** | ✓ 範本預設是 `hospital`，**🧪 這一項一定要改** |
| `KIOSK_SHELL_MIN_VERSION` | **留空** | 留空 | |

- `HD_SHELL_SRC_DIR` 還沒 clone 也要**先填好路徑**：每一條 `docker compose` 指令都會檢查它有沒有填。
- 🏥 `HD_SHELL_SIGNING`：院內主機一律 `hospital`。金鑰第一次產生時會記下它，**之後填別的值 `shell-builder` 會拒絕執行**。看到「這個金鑰資料卷是『dev』用的」就是有人把模擬部署的設定搬過來了——**停手**。
- 🧪 `HD_SHELL_SIGNING=dev` 讓 `shell-builder` 產生「開發用」的簽章金鑰，N-21 會印出「APK 簽章金鑰（開發用）」。這把金鑰簽出來的 APK 與院內版**不能互相覆蓋安裝**，這正是要的效果：開發用的東西不會混進院內。忘了改、留著 `hospital` 跑下去的話，資料卷會記成院內用。撤除重來即可（N-31），**不要事後才改成 `dev`**——`shell-builder` 會拒絕。
- `KIOSK_SHELL_MIN_VERSION`：留空就用程式內建的預設值。等所有平板都換上新版外殼才調高（[《平板與外殼 App》](ref-tablet-2.md) Y-15）。

### 1.6 身分驗證

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `JWT_SECRET` | 用下面的指令產生的一串亂碼，例如 `k3Jd…`（64 個字元） | 用下面的指令產生 | |
| `JWT_EXPIRES_IN` | 維持 `8h` | `8h` | |
| `SUPER_ADMIN_WORK_ID` | 第一個最高權限帳號的工號（護理長給的） | `sim-admin` | ✓ 虛構即可 |
| `SUPER_ADMIN_INITIAL_PASSWORD` | 第一次登入用的臨時密碼，自己訂，遵守 0.2 節第三條 | `<自己產生的初始密碼>` | ✓ 虛構即可 |
| `SUPER_ADMIN_DISPLAY_NAME` | 這個帳號顯示的名字（護理長給的） | `模擬部署管理員` | ✓ 虛構即可 |

產生 `JWT_SECRET`（Windows 內建的 PowerShell 就做得到，不必裝 Node.js，也不必下載任何映像檔；🧪 **跟院內用同一行 PowerShell，不要用開發機上的 Node.js**，這一輪要驗的就是「只靠 Git 與 Docker」）：

```powershell
$b = New-Object byte[] 48; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b).TrimEnd('=').Replace('+','-').Replace('/','_')
```

印出一行 64 個字元、只有英數字與 `-`、`_` 的字串。把那一整串貼在 `JWT_SECRET=` 後面。

舊版手冊用 `docker run --rm node:20-bookworm-slim …` 產生。那條指令要先從 Docker Hub 下載映像檔，第一次跑會先印出 `Unable to find image 'node:20-bookworm-slim' locally`，網路不通就停在那裡（1001 現場兩次都下載失敗，紀錄 M-07，當天改成上面這一行）。改用上面這一行就沒有這個問題。

- `JWT_SECRET` 是**登入憑證的簽章金鑰**。🏥 每次部署產生新的，**不要沿用模擬部署那一串，也不要寫在任何別的地方**。事後換掉它，所有人會被登出，要重新登入。🧪 每一輪模擬部署都重新產生，**不要把這一串帶到院內**。
- `SUPER_ADMIN_*` **只在資料庫裡一個使用者都沒有時**才用得到：第一次啟動時建立這個帳號，第一次登入強制改密碼。改完密碼之後，這兩行可以清空（清空後 `docker compose --env-file $cfg up -d`）。
- **填錯**：沒填 `SUPER_ADMIN_WORK_ID` 或密碼 → 沒有任何帳號能登入。補上再 `up -d`，資料庫不必重建。
- 🧪 N-16 用 `sim-admin` ／ `<自己產生的初始密碼>` 登入，會被要求改密碼，改成什麼都可以，撤除時一起消失。

### 1.7 備份與磁碟

| 變數 | 🏥 填什麼 | 🧪 填什麼 | 🧪 不同 |
|---|---|---|---|
| `BACKUP_DAILY_AT` | 每日自動備份的時間（24 小時制 `HH:MM`），挑沒有透析的時段，例如 `03:00` | `03:00` | |
| `DB_DISK_MIN_FREE_MB` | 磁碟保留空間的下限（MB），資訊室議定前維持 `1024` | `1024` | |

- 低於保留空間時，護理端的資料庫狀態會亮紅、更新指令會直接停下。主機是共用的，磁碟不是本系統一個人在寫。
- **填錯**：時間寫成 `3:00` 或 `3點` → 後端拒絕啟動，日誌會說「格式須為 HH:MM」。
- 🧪 開發機半夜多半關機，排程備份不會跑到，沒關係：N-17 是手動按「立即備份」驗的。

### 1.8 AI

**首波 AI 關閉**，這一段 🏥 與 🧪 都照下表填，不必多想：

| 變數 | 填什麼 |
|---|---|
| `LLM_PROVIDER` | `mock` |
| `LLM_ENDPOINT` | （空白） |
| `LLM_API_KEY` | （空白） |
| `LLM_MODEL_ID` | （空白） |
| `LLM_TIMEOUT_SECONDS` | `150` |
| `LLM_HEALTH_TIMEOUT_SECONDS` | `5` |

- **絕對不要填 `lab`**。實驗室在院外，後端看到 `lab` 會直接拒絕啟動（DEP-40）——那是刻意擋的，不是壞掉。
- 🧪 **模擬部署也不准填 `lab`**。compose 把後端固定成正式環境設定，填 `lab` 會拒絕啟動——與院內一模一樣，這正是 N-30 驗收要驗的一條。想用實驗室的真模型試 AI，那不是模擬部署，是[《AI 閘道》](ref-ai-gateway.md)的開發端做法（走 `npm run dev` 與 SSH 通道，另一套設定）。
- 🏥 日後接上院內正式 GPU API 時才改成 `onprem`，做法在《AI 閘道》Z-23。

### 1.9 其他營運參數

`BINDING_MAX_HOURS`、`BINDING_EXPIRY_SWEEP_SECONDS`、`SYMPTOM_TREND_WINDOW_DAYS`、`SYMPTOM_TREND_REPORT_LIMIT`、`DEVICE_ONLINE_THRESHOLD_SECONDS`、`REALTIME_HEARTBEAT_SECONDS`：🏥 與 🧪 **全部維持範本的值**。沒有護理長或需求文件的明確理由，不要改。

---

下一份：[《第二次進院（1001）· 從零部署本系統之八：`.env` 怎麼填（填好的樣子、核對、日後修改、保管）》](visit-2-system-env-2.md)

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/deployment/visit-2-system-env/) | 2026-12-09 | 模擬環境的最高權限帳號初始密碼不再寫固定範例值，改成自己產生 |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/deployment/visit-2-system-env/) | 2026-11-18 | 首次定版。1117 部署手冊整套重寫時由舊冊改寫而成（舊冊號見目錄最後的對照），步驟編號不變；1118 照每份約 300 行的上限拆檔，後段移到同一套的下一份 |

[← 回部署手冊目錄](index.md)
