# 改部署到 Linux 主機之二：抓取腳本怎麼搬

上層文件：《[改部署到 Linux 主機：遷移規劃](linux-host-migration.md)》

## 摘要

- 核對基準：`hd-hospital-fetch` v0.3.0 的程式，與學長給的 Hb、藥品抓取腳本參考包
- 腳本本身不綁 Windows：只用 Python 標準函式庫（3.8 以上）、鎖檔與寫檔的做法兩邊通用、時間固定用 +08:00 不看主機時區。**程式不必改**
- 綁 Windows 的只有三樣：排程的安裝腳本（工作排程器）、設定範本裡的 Windows 路徑、手冊的 PowerShell 指令
- 新主機的排法：有 `sudo` 用 systemd timer，沒有就用帳號自己的 crontab；兩種都不必有人登入（舊主機要）
- **不取代學長的 IDH 抓取**：學長的 Hb、藥品腳本從 IDH 的 `temp.csv` 找新病人，`hd-hospital-fetch` 只寫月份檔、不寫 `temp.csv`；取代了不會顯示任何錯誤，只是從此找不到新病人
- 兩支並存、各寫各的資料夾（**1227 已定**，`LQ-03`）：開發端只負責 `hd-hospital-fetch`，其他腳本不管；院方 API 被問的總次數與現在一樣
- 歷史月份檔與去重狀態都不必搬：本系統只讀當月檔裡當天的段落
- 設定範本的 Windows 路徑照抄到 Linux 不會顯示錯誤，會在設定檔旁建出一個名字很怪的資料夾——**1214 v0.4.0 起當設定錯誤（結束碼 2）**
- **1214 迭代 54A 做完**（第 7 節）：v0.4.0 加 systemd 的兩個單元檔範本與安裝、移除腳本、Linux 設定範本；開發機的 Linux 環境以 systemd timer 跑過三輪；本系統的容器以附加群組讀留底（第 2 節）

## 1. 舊主機與新主機對照

| 哪一項 | 舊主機 | 新主機 |
|---|---|---|
| Python | 主機帳號自己裝的 3.13 | 主機的 `python3`，3.8 以上就夠（`LH-31`）；不必裝任何套件 |
| 排程 | 工作排程器，每 3 分鐘，`pythonw.exe` 不跳視窗 | systemd timer 或 crontab（第 2 節） |
| 沒人登入時 | 不跑（只在使用者登入時執行） | 照跑 |
| 不重疊 | 排程設定＋腳本自己的鎖檔 | 腳本自己的鎖檔（15 分鐘沒動就當成當掉、接手）；systemd 的單次服務本來就不會重疊 |
| 執行上限 | 排程設 10 分鐘 | 單輪最長是逾時 30 秒重試 3 次，不會卡住；systemd 可再設上限 |
| 時段 | `fetch_hours` `07:00-23:00` | 一樣；腳本固定以 +08:00 判斷，主機時區設錯也不影響 |
| 路徑 | `C:\API_Fetch\hd-hospital-fetch`、留底在 `C:\API_Fetch\IDH_interface` | 第 2 節 |
| 設定檔 | `config.json`，路徑是 Windows 寫法 | 重新填；路徑一律寫 Linux 的絕對路徑 |
| 寫檔 | UTF-8、換行固定 `\n`、狀態檔先寫暫存檔再改名 | 一樣 |
| Proxy | 不讀系統 Proxy | 一樣，也不讀 `http_proxy` 之類的環境變數 |
| 看狀態 | 工作排程器的 `LastTaskResult`＋狀態檔 | `systemctl status` 或 crontab＋狀態檔；本系統的同步卡照舊讀狀態檔 |

結束碼的意思不變：`0` 成功、跳過、時段外；`1` 這一輪失敗；`2` 設定或參數錯。

## 2. 新主機上怎麼放、怎麼排

**1228 看過新主機，照這張表定案**：`/srv` 存在、剩 671 GB；帳號只有一個、編號 1000；有 `sudo`，排程用 systemd timer；院方 API 從這台問得到。兩個資料夾的位置 1227 學長答可以（`LQ-04`）。

**要指定 Python**：那台終端機預設的 `python3` 是別人裝的 miniconda，`install-systemd.sh` 沒指定時用當下找到的那一支。安裝時加 `--python /usr/bin/python3`，miniconda 日後更新或刪掉才不會弄壞排程（《[第六次進院紀錄](../deployment/record-6-1228.md)》VR-04）。

| 東西 | 建議 | 為什麼 |
|---|---|---|
| 腳本資料夾 | `/srv/hd-hospital-fetch`（`config.json`、`state/` 在裡面） | 不放任何人的家目錄，換人不必搬 |
| 留底資料夾 | `/srv/hd-hospital-fetch/IDH_interface`（月份檔與 `fetch-status.json`） | 與學長桌面上同名的資料夾分開，不共寫 |
| 跑腳本的帳號 | 部署帳號，不用 root；就是那台現有的共用帳號（`LQ-02`，1228 確認只有這一個） | 腳本只需要連院方 API 與寫自己的資料夾 |
| 誰讀得到留底 | 部署帳號、本系統的容器（編號 1000，唯讀）、APP 組用的帳號 | 月份檔裡有病歷號等可識別的資料，不開給主機上所有人 |

本系統的容器要以編號 1000 讀留底資料夾，而檔案是部署帳號寫的。兩個帳號不同時有三種做法：對資料夾設存取控制清單讓 1000 唯讀；或讓部署帳號就是 1000（看 `LH-04` 那個編號是不是空著）；或在 compose 加一個附加群組（要改程式 repo）。**1214 迭代 54A 在開發機三種都試過、都讀得到，選附加群組**：本系統 `.env` 填 `HD_HOSPITAL_FILES_GID`（`id -g <部署帳號>` 印出的數字），兩個讀檔附加檔把它加給 `api`；systemd 單元檔設 `UMask=0027`，留底是 640、資料夾 750。存取控制清單是給編號 1000，上層目錄哪天被放寬，主機上編號 1000 的那個人也讀得到；附加群組不會。部署帳號本身就是 1000 時留空——**1228 確認新主機就是這種，留空**。

排程兩種，擇一：

| | systemd timer | crontab |
|---|---|---|
| 需要 | 一次 `sudo`（放兩個單元檔） | 不需要 `sudo` |
| 看上一輪 | `systemctl status`、日誌都有 | 只有狀態檔 |
| 不重疊、執行上限 | systemd 保證、可設上限 | 靠腳本的鎖檔 |
| 撤除 | 停用並刪兩個檔 | 刪一行 |
| 建議 | 有 `sudo` 就用這個 | 沒有 `sudo` 時用 |

systemd 的草稿（1213 寫的；**1214 已做成 v0.4.0 的 `systemd/` 範本與 `install-systemd.sh`，開發機實測過**，實際的單元檔多了 `UMask=0027`、`NoNewPrivileges` 等幾行，以 repo 為準）：

```ini
# /etc/systemd/system/hd-hospital-fetch.service
[Unit]
Description=hd-hospital-fetch one round
[Service]
Type=oneshot
User=<部署帳號>
WorkingDirectory=/srv/hd-hospital-fetch
ExecStart=/usr/bin/python3 fetch_dialysis.py --once --config config.json
TimeoutStartSec=600
```

```ini
# /etc/systemd/system/hd-hospital-fetch.timer
[Timer]
OnCalendar=*:0/3
AccuracySec=10s
[Install]
WantedBy=timers.target
```

crontab 的寫法是一行：`*/3 * * * * cd /srv/hd-hospital-fetch && /usr/bin/python3 fetch_dialysis.py --once --config config.json`。時段外的那幾輪腳本自己會跳過，不必在排程上排除。

## 3. 與學長的腳本並存

學長的參考包裡，Hb 與藥品兩套腳本找新病人的方式相同：讀 IDH 資料夾底下的 `interface/data/temp.csv`（表頭要有 `ID` 欄），沒設定路徑時預設到家目錄桌面的 `IDH` 與 `IDH_interface` 兩個資料夾裡找。`hd-hospital-fetch` 的檔頭寫明不寫 `temp.csv`。所以：

| 做法 | 結果 | 判斷 |
|---|---|---|
| A 兩支並存：學長的 IDH 抓取照跑、寫它原本的資料夾；`hd-hospital-fetch` 寫自己的資料夾 | 都不受影響；同一台有兩份透析清單留底 | **採用（1227 定）** |
| B 本系統改讀學長那一份留底，`hd-hospital-fetch` 不裝 | 要改本系統的讀檔程式：學長那一份的去重是「見過就跳過」，本系統靠的是「內容變了再寫、同一個鍵以後面為準」，量測值更新會讀不到 | 不建議 |
| C 停掉學長的 IDH 抓取，只留 `hd-hospital-fetch` | `temp.csv` 沒人更新；學長的 Hb、藥品腳本不會顯示錯誤，只是找不到新病人 | 不可行 |

A 的代價是院方那支 API 在同一台被兩支腳本各問一次。現在是舊主機問一次、學長那台問一次，總次數相同，只是從兩台變成一台。

1213 使用者確認新主機就是學長跑 IDH、Hb、藥品腳本的那一台（`LQ-01` 已答），這一節成立。**1228 補**：那套 IDH 是透析室目前正式在用的系統，它與所有抓院方 API 的腳本都不可以停掉（《[部署規範](../requirements/deployment-spec.md)》DEP-49）。1227 使用者定：開發端只負責自己這一支，學長的腳本怎麼排、`temp.csv` 在哪都不看。

`hd-hospital-fetch` 的 repo 裡另有一個 `hb/` 資料夾，收的是學長較早的版本，與參考包的新版不相容（新版一啟動就要兩個去識別化的環境變數、輸出資料夾也改了名）。1111 已定檢驗資料不由這邊處理，這次不動它。

## 4. 月份檔、去重狀態、APP 組

| 東西 | 搬不搬 | 理由 |
|---|---|---|
| 歷史月份檔（舊主機 24 個以上，最大的約 1.28 GB） | 本系統不需要 | 讀檔只讀當月檔、從檔尾往回讀出當天的段落 |
| 當月檔 | 不必 | 新主機第一輪就會建當月檔、寫進當天全部的列 |
| 去重狀態 `state/` | 不搬 | 整個不在時，下一輪把當天的列重寫一次，這是腳本已知的行為 |
| `config.json` | 重新填 | 路徑不同；院方位址現場看著舊主機的設定檔輸入，不外傳 |
| 狀態檔 | 不搬 | 每一輪覆寫 |

APP 組讀的是舊主機的留底資料夾。抓取腳本搬走後那個資料夾不再更新，APP 組要改讀新主機的（`LQ-06`）；要不要歷史月份檔由 APP 組決定（`LQ-05`）——新主機就是學長那一台，學長自己那一份留底本來就是完整的。

切換那天是月中的話，新主機的當月檔只有切換之後的資料。本系統不受影響；APP 組若要整個月，那個月要兩台的檔合起來看，通知時寫明。

## 5. 切換順序與退回

細節在《[之六](linux-host-migration-cutover.md)》第 2 節，抓取腳本這一段的順序：

1. 新主機放好腳本、填 `config.json`，`--dry-run` 一次：印成功與列數、沒有寫任何檔
2. 檢查設定檔旁邊沒有多出奇怪的資料夾（路徑寫成 Windows 樣式會這樣）
3. `--once` 一次，看留底資料夾出現當月檔與狀態檔、`result` 是 `ok`
4. 裝排程，看三輪，**看完先停**；兩台同時抓只有這三輪，約 10 分鐘
5. 切換時先停舊主機的排程（照《[院方 API 抓取腳本的維運](../deployment/ref-fetch-script.md)》FS-06），與停本系統同一步
6. 舊主機停好之後，恢復新主機的排程，本系統啟用讀檔，看同步卡往前跳（新主機是空資料庫，1213 定資料不搬）
7. 通知學長與 APP 組新位置

退回：重新啟用舊主機的排程即可，舊主機的腳本、設定、留底都沒動。舊主機停抓的那段時間，它的月份檔會有空白；本系統不必補（上一次 11/06～11/15 的空白也是這樣處理）。

## 6. 手冊要改的

《院方 API 抓取腳本的維運》FS-01～FS-19 全部是 PowerShell 與工作排程器，新主機版要換的：

| 步驟 | Linux 版 |
|---|---|
| FS-01 設變數 | `cd` 到腳本資料夾 |
| FS-02 排程跑了沒 | `systemctl status hd-hospital-fetch.timer` 與 `.service`；用 crontab 時只看狀態檔 |
| FS-03 最近一輪 | `cat` 狀態檔（不含病人資料） |
| FS-04 當月檔最後幾段 | 用 `tail` 與 `awk` 只印 `Date:` 行與字數，寫法同之四 `LH-41` |
| FS-05 手動跑一輪 | `python3 fetch_dialysis.py --dry-run`、`--once` |
| FS-06～FS-09 停、恢復、改頻率、改時段 | `systemctl stop`／`start` 計時器；改頻率是改 `OnCalendar` |
| FS-10～FS-19 換版、退回 | 下載方式與資料夾改名的指令換成 bash；流程不變 |

出錯訊息總表的訊息原文來自腳本本身，不必改；只有「排程上看 `LastTaskResult`」那幾處換成 systemd 的說法。

## 7. 抓取腳本的 repo 要改的

**1214 迭代 54A 做完**（《[實作規格書 4.54](../requirements/implementation-spec/iterations/4-54-iteration-54.md)》A5～A7）：`v0.4.0`，路徑防呆也做了；測試 83 項在 Linux 通過。

| 要加或改的 | 說明 |
|---|---|
| systemd 的兩個單元檔範本與安裝、移除腳本 | 對應現在的 `install-task.ps1`、`uninstall-task.ps1` |
| `config.example.json` | 路徑的例子補 Linux 寫法；或另附一份 Linux 範本 |
| 路徑防呆（選做） | 在 Linux 上讀到磁碟機代號開頭的路徑就當成設定錯誤、結束碼 `2`，不要默默建資料夾 |
| README 與部署決策紀錄 | 補 Linux 的排程方式；「為什麼放 Windows 不放 Docker」那一段補上換主機之後的情形 |
| 測試 | 在 Linux 環境跑一次全部測試；需要 `pythonw.exe` 的那一項會自動略過 |

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1230](https://94sh09sh19sh.github.io/hd-docs/1230/notes/linux-host-migration-fetch-script/) | 2026-12-30 | 兩支並存 1227 定案，學長的腳本怎麼排不再看；跑腳本的帳號先當作現有的共用帳號；兩個資料夾的位置 1227 學長答可以；新主機的放法與 systemd timer 定案，安裝時要指定系統的 Python；第 3 節補同機的 IDH 與抓取腳本不可以停 |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/notes/linux-host-migration-fetch-script/) | 2026-12-23 | 首次定版。1213 新增：抓取腳本怎麼搬——程式不必改，改的是排程（systemd timer 或 crontab）、設定範本的路徑與手冊；不取代學長的 IDH 抓取（學長的 Hb、藥品腳本靠 temp.csv 找新病人），建議兩支並存；月份檔與去重狀態不必搬；切換順序與退回；新主機確認是學長跑 IDH、Hb、藥品腳本的那一台，與學長的腳本並存那一節成立；第 5 節第 6 步改成舊主機停好就恢復新主機排程（不再等資料庫還原）；第 7 節改成已排進迭代 54 的 A5～A7；第 2 節選定附加群組、systemd 草稿已做成 v0.4.0；第 7 節標做完；摘要跟著改 |

[← 回上層文件](linux-host-migration.md)　[← 回其他文件總表](index.md)　[← 回進度首頁](../index.md)
