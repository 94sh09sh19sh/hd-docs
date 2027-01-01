# Linux 新主機的日常維運

> - 適用：第七次進院部署上去之後的 Linux 新主機。舊主機（Windows）照其他幾份常備參考
> - 第一次部署照《[部署到 Linux 新主機](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-7-linux/index.md)》；這一份是部署之後的日常、換版、退回、備份與出錯
> - 🧪 2027-01-01 在與新主機同版本的環境演練過

## 摘要

- 這台同時跑著透析室正式的 IDH 系統：**不重新開機、不重新啟動 Docker、不清理整台、不動別人的程式**（《[部署規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/deployment-spec/index.md)》DEP-49）
- 平常只要一行：`bash deploy/linux/status.sh`，最後一行 `✓ 沒有看到問題` 就好
- 換版一行、退回一行，備份與驗證還原都包在裡面
- 手打 `docker compose` 一律改成 `bash deploy/linux/dc.sh`；直接打會把讀檔的資料夾弄不見
- 其他常備參考寫的是 PowerShell，照第 6 節的對照換成這台的寫法
- 每次動手前記一次同機的程式，離開前核對一次

## 1. 進場與離場

每次開終端機都先打：

```
unset HISTFILE
cd /srv/hd-tablet-care/repo
bash deploy/linux/neighbors.sh save
```

離開前：

```
bash deploy/linux/neighbors.sh check
```

印 ✗ 就停手、當場找學長，不要自己開回來。Chrome 裡的 IDH 網頁腳本看不到，自己看一眼。

## 2. 看狀態

```
bash deploy/linux/status.sh
```

| 看到                      | 怎麼辦                                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------- |
| `✓ 沒有看到問題`          | 不用做                                                                                 |
| 憑證剩不到 30 天          | 打 `bash deploy/linux/deploy.sh`，它會重簽；平板不必重裝。剩 30～60 天只提醒，還不用做 |
| 最新備份超過一天          | 護理端「系統管理」按「立即備份」，隔天再看有沒有自動的那一份                           |
| 抓取腳本最近一輪不是 `ok` | 第 5 節                                                                                |
| 有服務沒在跑              | 先打第 7 節的診斷，再打 `bash deploy/linux/deploy.sh` 起回來                           |

## 3. 停、開、改設定

| 要做什麼           | 打什麼                                                                                                                                                                                              |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 停本系統           | `bash deploy/linux/dc.sh stop`                                                                                                                                                                      |
| 開回來             | `bash deploy/linux/deploy.sh`（做過的會略過）                                                                                                                                                       |
| 改 `.env` 之後套用 | `nano ../config/.env`，存檔後打 `bash deploy/linux/deploy.sh`                                                                                                                                       |
| 換主機位址         | 改 `.env` 裡的位址，打 `bash deploy/linux/deploy.sh`；憑證會重簽，**平板要重新佈建**（《[護理站登不進去與主機位址](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-login/index.md)》） |
| 看日誌             | `bash deploy/linux/dc.sh logs --tail 50 api`                                                                                                                                                        |

主機重新開機之後服務與抓取排程會自己回來，不必登入。同機的 IDH 系統不會，所以什麼時候重開由學長決定。

## 4. 換版、退回、備份

### 換版

出發前看《[下一個 tag 帶進來的變動](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-upgrade-next/index.md)》。學長在場才做。

```
bash deploy/linux/upgrade.sh v0.7.0
```

- 它會：取新程式、建置、停後端、備份並驗證還原得回來、套遷移、起新版。服務會停約一分鐘
- 中途問「要換嗎」，輸入 `yes` 才會動手
- 外殼 App 也有新版時，接著打 `bash deploy/linux/deploy.sh`

### 退回

```
bash deploy/linux/upgrade.sh --rollback
```

**換版之後寫進去的資料會消失**，所以先打電話給開發端。只能退一版。舊的資料庫會留在資料卷的 `before-rollback-<時間>`，沒有刪。

| 換版時看到          | 怎麼辦                                 |
| ------------------- | -------------------------------------- |
| 第 1～3 步失敗      | 服務還是舊版，沒有影響。照它印的處置做 |
| 第 4 步失敗（遷移） | 後端停著，打退回那一行                 |
| `tag 被移動過`      | 停手，打電話給開發端                   |

### 備份

- 每天 `03:00` 自動一份，在 `/srv/hd-tablet-care/backups/`；檔名的時間是 UTC
- 這個資料夾權限 700，看內容要 `sudo ls -lt /srv/hd-tablet-care/backups | head`
- 一起送到院內另一台機器的有三個（DEP-06）：`backups/`（含 `keys/`）、`export-keys/`、`config/.env`。裡面有病人資料與私鑰，不得出院

驗證某一份還原得回來（換版與部署時腳本已經各做過一次）：

```
F=$(sudo ls -1t ../backups | grep '\.db$' | head -1); echo "$F"
H=$(sudo cat "../backups/$F.sha256" | cut -c1-64)
bash deploy/linux/dc.sh run --rm --no-deps api node_modules/.bin/ts-node --project apps/api/tsconfig.json apps/api/scripts/restore-backup.ts --from "/backups/$F" --to /data/restore-check.db --sha256 "$H"
bash deploy/linux/dc.sh run --rm --no-deps --entrypoint rm api /data/restore-check.db
```

**成功**：`✓ 與備份歷程上的紀錄相符`、`完整性檢查：ok`。最後一行叫你改 `DATABASE_URL` 的是寫給開發機的，不理它。

## 5. 抓取腳本與讀檔

| 要做什麼   | 打什麼                                                                        |
| ---------- | ----------------------------------------------------------------------------- |
| 看排程     | `systemctl list-timers hd-hospital-fetch.timer`                               |
| 看最近一輪 | `cat /srv/hd-hospital-fetch/IDH_interface/fetch-status.json`                  |
| 暫停排程   | `sudo systemctl disable --now hd-hospital-fetch.timer`                        |
| 開回來     | `sudo systemctl enable --now hd-hospital-fetch.timer`                         |
| 手動跑一輪 | `cd /srv/hd-hospital-fetch && /usr/bin/python3 fetch_dialysis.py --once`      |
| 看讀檔     | `bash deploy/linux/hospital-files.sh check`                                   |
| 關讀檔     | `bash deploy/linux/hospital-files.sh off`                                     |
| 開讀檔     | `bash deploy/linux/hospital-files.sh on /srv/hd-hospital-fetch/IDH_interface` |

- 只在 07:00～23:00 抓；時段外那幾輪不寫狀態檔，是正常的
- 一律用 `/usr/bin/python3`，預設的 `python3` 是學長的 miniconda
- 更新抓取腳本：

```
cd /srv/hd-hospital-fetch
git fetch --tags && git checkout -q <新 tag>
./install-systemd.sh
```

- 出錯訊息照《[出錯訊息總表](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-fetch-script-errors/index.md)》，兩種主機都一樣

## 6. 其他手冊的 PowerShell 換成這台的寫法

| 手冊寫                                | 這台打                                        |
| ------------------------------------- | --------------------------------------------- |
| `cd $root\repo`                       | `cd /srv/hd-tablet-care/repo`                 |
| `docker compose --env-file $cfg …`    | `bash deploy/linux/dc.sh …`，後面照抄         |
| `docker compose … down`               | 不用。停服務打 `bash deploy/linux/dc.sh stop` |
| `$root\config\.env`                   | `/srv/hd-tablet-care/config/.env`             |
| `$root\backups`                       | `/srv/hd-tablet-care/backups`（要 `sudo`）    |
| `notepad`                             | `nano`                                        |
| `Get-FileHash <檔>`                   | `sha256sum <檔>`                              |
| `Select-String <字> <檔>`             | `grep <字> <檔>`                              |
| 換行接續的 `` ` ``                    | `\`                                           |
| 重新啟動 Docker Desktop、主機重新開機 | **不做**，找學長                              |

PIN、平板註冊、解除安裝、護理端畫面上的步驟都一樣，照《[平板與外殼 App](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-tablet/index.md)》。取出研究資料照《[取出資料](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-data-export/index.md)》，指令用上表換。

## 7. 出錯時

```
bash deploy/linux/status.sh --bundle
```

它把狀態與最近的錯誤存成一個檔、印出檔名。姓名、病歷號與主機位址已經濾掉，**還是先看一遍再拍或傳**。

| 症狀                 | 先做什麼                                                                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 護理端打不開         | `status.sh` 看哪一個服務沒在跑 → `deploy.sh`                                                                                              |
| 護理端沒有今天的病人 | 第 5 節：看最近一輪、看讀檔                                                                                                               |
| 憑證警告             | 網址要用 IP；那台電腦有沒有匯入過院內憑證（LX-08）                                                                                        |
| 磁碟不夠             | 不要整台清理。`docker images hd-tablet-care` 看本系統的舊映像檔，留現在這一版與上一版，其餘逐一 `docker image rm hd-tablet-care:<舊 tag>` |
| IDH 變慢             | 正在建置就按 `Ctrl+C`；不是的話找學長                                                                                                     |

## 版本歷程

| 定版 | 日期 | 異動 |
| ---- | ---- | ---- |
|      |      |      |

[← 回部署手冊目錄](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/index.md)
