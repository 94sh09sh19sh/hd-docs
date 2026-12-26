# 改部署到 Linux 主機之四：下一次進院的主機狀態蒐集

上層文件：《[改部署到 Linux 主機：遷移規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration/index.md)》

狀態：現行，第六次進院（日期未定）照這一份做。這一趟**不部署**：不裝東西、不改設定、不建帳號、不 clone。

## 摘要

- 新主機 47 條（`LH-01`～`LH-47`，bash）、舊主機 9 項（`WH-01`～`WH-09`，PowerShell；`WH-07` 1213 定資料不搬後不必做）；全部只看不改
- 要先徵得同意的只有兩條，標 🔶：`LH-27`（對院方 API 問一次，學長同意才做）、`LH-28`（暫時開一個埠讓護理站與平板連連看，主機管理者同意才做）
- 帶回方式：手機拍螢幕（外接儲存媒體不准）。每一條先印編號，一個畫面拍一張
- 不印病人資料：留底檔只看檔名、大小、時間與每行字數；排程與行程清單裡像金鑰的值先遮掉
- 要 `sudo` 的由帳號主人輸入密碼；不行就跳過並記「沒權限」——那本身就是答案
- 回來之後：照片上的值只進私人紀錄，公開文件只寫結論；逐項判主文件第 4 節的六個閘門
- 要問人的事在《[之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration-questions/index.md)》，同一趟問

## 0. 現場規則

| 規則           | 說明                                                                                               |
| -------------- | -------------------------------------------------------------------------------------------------- |
| 誰在場         | 學長（或新主機現在的使用者）陪同、登入；醫師與資訊室不必                                           |
| 只看不改       | 這一份沒有任何一條會寫檔、裝東西或改設定；`LH-28` 開的埠按 Ctrl+C 就關                             |
| 看不懂或印很多 | 照拍，不要當場修；印超過一個畫面的拍最前面與最後面                                                 |
| 權限不夠       | 印 `permission denied` 就是答案，記下來往下做；`docker` 那幾條可以前面加 `sudo` 再跑一次，兩次都拍 |
| 不要拍到的     | 輸入密碼的畫面；`LH-27` 輸入院方位址之後先打 `clear` 再往下                                        |
| 沒有瀏覽器     | 用手機開這一頁照著打；每條開頭的 `h LH-xx;` 可以不打，照順序拍即可                                 |

開始前貼這兩行（只在這個終端機有效，關掉就沒了）：

```
h(){ printf '\n== %s ==\n' "$1"; }
m(){ sed -E 's/((KEY|SALT|TOKEN|SECRET|PASS[A-Z]*)=)[^ ]+/\1***/Ig'; }
```

`h` 印編號；`m` 把 `…KEY=`、`…SALT=`、`…TOKEN=` 這類後面的值換成 `***`，免得別人的金鑰被拍下來。

## 1. 這是哪一台、誰在用（LH-01～LH-05）

```
h LH-01; hostnamectl
h LH-02; id
h LH-03; sudo -v && echo "sudo: 可以" || echo "sudo: 不行"
h LH-04; getent passwd | awk -F: '$3>=1000 && $3<60000 {print $3, $1}'; getent group docker sudo wheel
h LH-05; who; uptime -s; last reboot | head -3
```

| #     | 看什麼                                                                        | 用在哪                                  |
| ----- | ----------------------------------------------------------------------------- | --------------------------------------- |
| LH-01 | 作業系統與版本、核心、**架構（x86-64 或 arm64）**、是不是跑在虛擬化環境、機型 | G1；開發機照同一個發行版演練            |
| LH-02 | 現在登入的帳號、編號、在哪些群組                                              | G2                                      |
| LH-03 | 這個帳號能不能 `sudo`                                                         | G2；建目錄設擁有者、裝 systemd 單元要用 |
| LH-04 | 有幾個人的帳號、**編號 1000 是誰**、誰在 `docker` 與管理員群組                | 之一第 2 節；之三第 3.1 節              |
| LH-05 | 現在誰登入、上次開機是哪一天、多久重開一次                                    | 這台會不會常關機；重新開機測試怎麼排    |

## 2. 硬體與磁碟（LH-06～LH-09）

```
h LH-06; nproc; free -h
h LH-07; df -hT -x tmpfs -x devtmpfs -x squashfs -x overlay
h LH-08; lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT | grep -v loop
h LH-09; nvidia-smi --query-gpu=name,memory.total,memory.used --format=csv 2>&1 | head -5; ss -tln | grep -c ':11434 '
```

| #     | 看什麼                                                    | 用在哪                                             |
| ----- | --------------------------------------------------------- | -------------------------------------------------- |
| LH-06 | 核心數、記憶體總量與可用                                  | 容器記憶體上限（預設合計約 3 GB，開 AI 再加 2 GB） |
| LH-07 | 每個掛載點的檔案系統與剩餘空間                            | G5；本系統放哪顆磁碟（`LQ-04`）                    |
| LH-08 | 磁碟怎麼分、有沒有加密（`crypto_LUKS`）或磁碟陣列         | 備份只放同一顆磁碟的風險                           |
| LH-09 | 有沒有顯示卡；最後一行印 `1` 表示 Ollama 預設的埠有人在聽 | 地端 LLM 是不是就在這台（`LQ-09`）                 |

## 3. 時間、休眠、更新（LH-10～LH-12）

```
h LH-10; timedatectl | head -6
h LH-11; systemctl is-enabled sleep.target suspend.target hibernate.target; gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 2>/dev/null
h LH-12; systemctl is-enabled unattended-upgrades apt-daily-upgrade.timer dnf-automatic.timer 2>&1; cat /etc/apt/apt.conf.d/20auto-upgrades 2>/dev/null; ls /var/run/reboot-required 2>/dev/null
```

| #     | 看什麼                                                                     | 用在哪                                       |
| ----- | -------------------------------------------------------------------------- | -------------------------------------------- |
| LH-10 | 時區是不是 `Asia/Taipei`、有沒有對時                                       | 本系統與抓取腳本都不靠主機時區；學長的腳本靠 |
| LH-11 | 會不會自己休眠（`masked` 是不會；最後一行 `'nothing'` 是桌面沒設自動休眠） | 原 ST-12                                     |
| LH-12 | 自動更新開了沒、有沒有等著重新開機                                         | 之一第 1 節第 6 列                           |

## 4. Docker（LH-13～LH-21）

```
h LH-13; docker version --format '{{.Client.Version}} / {{.Server.Version}}'; docker compose version
h LH-14; docker info --format '{{.DockerRootDir}} | {{.Driver}} | {{.CgroupDriver}} | live-restore={{.LiveRestoreEnabled}} | {{.SecurityOptions}}'
h LH-15; command -v docker; docker context ls; snap list 2>/dev/null | grep -i docker; dpkg -l 2>/dev/null | grep -Ei 'docker|containerd' | awk '{print $2, $3}'
h LH-16; systemctl is-enabled docker; systemctl is-active docker
h LH-17; docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
h LH-18; docker volume ls; docker network ls; docker network inspect bridge --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
h LH-19; docker system df
h LH-20; docker buildx version
h LH-21; cat /etc/docker/daemon.json 2>/dev/null || echo "沒有 daemon.json"
```

| #     | 看什麼                                                                           | 用在哪                                        |
| ----- | -------------------------------------------------------------------------------- | --------------------------------------------- |
| LH-13 | Docker 與 Compose 的版本；印 `permission denied` 表示這個帳號不在 `docker` 群組  | G2；之一第 1 節第 12 列                       |
| LH-14 | Docker 的資料放哪個目錄（對 `LH-07` 看是哪顆磁碟）、儲存驅動、是不是 rootless    | G5                                            |
| LH-15 | Docker 怎麼裝的：發行版套件、官方套件、snap，還是 Linux 版的 Docker Desktop      | snap 與 Docker Desktop 版的行為不同，要另外驗 |
| LH-16 | 兩行都要是 `enabled`、`active`                                                   | 開機自己起來，不必有人登入                    |
| LH-17 | 同機有哪些別的專案的容器、占了哪些埠                                             | 連接埠會不會撞；重新開機會影響誰              |
| LH-18 | 既有的資料卷與網路、預設網段                                                     | 預設網段與院內網段重疊的話容器連不到院內位址  |
| LH-19 | 映像檔、資料卷、建置快取各占多少                                                 | G5                                            |
| LH-20 | 有沒有 buildx                                                                    | 外殼建置要用                                  |
| LH-21 | Docker 的自訂設定（資料目錄、日誌、位址池、Proxy）；裡面有帳號密碼樣子的值不要拍 | 建置要不要經 Proxy                            |

## 5. 網路（LH-22～LH-29）

```
h LH-22; ip -br addr; ip -4 addr | grep inet
h LH-23; ip route | head -5; getent hosts github.com registry-1.docker.io
h LH-24; ss -tln | grep -E ':(13000|18080|18081) ' || echo "三個埠都沒人用"; ss -tln | wc -l
h LH-25; sudo ufw status 2>/dev/null | head -20; sudo firewall-cmd --state 2>/dev/null; sudo iptables -S 2>/dev/null | wc -l
h LH-26; for hp in github.com:443 github.com:22 registry-1.docker.io:443 auth.docker.io:443 production.cloudflare.docker.com:443 production.cloudfront.docker.com:443 deb.debian.org:80 archive.ubuntu.com:80 registry.npmjs.org:443 binaries.prisma.sh:443 pypi.org:443 files.pythonhosted.org:443 dl.google.com:443 maven.google.com:443 services.gradle.org:443 repo.maven.apache.org:443; do timeout 5 bash -c "</dev/tcp/${hp%:*}/${hp#*:}" 2>/dev/null && echo "通   $hp" || echo "不通 $hp"; done; env | grep -ci _proxy
h LH-27; read -rp '院方位址: ' U; curl -s -o /dev/null -m 15 -w '%{http_code} %{size_download}\n' "$U?date=$(date +%F)"; unset U
h LH-28; python3 -m http.server 18080 --directory "$(mktemp -d)"
h LH-29; systemctl is-active ssh sshd 2>/dev/null; ss -tln | grep -c ':22 '
```

| #        | 看什麼                                                                                                                                                                           | 用在哪                                              |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| LH-22    | 每張網卡的位址；第二段有 `dynamic` 的是自動取得的位址                                                                                                                            | G4；位址固不固定（`LQ-10`）                         |
| LH-23    | 預設閘道；兩個網域查不查得到（1001 舊主機查 Docker Hub 三次失敗）                                                                                                                | G3                                                  |
| LH-24    | 三個連接埠有沒有人用；最後一行是這台總共在聽幾個埠                                                                                                                               | 沿用 `13000`、`18080`、`18081` 或另挑               |
| LH-25    | 防火牆開著沒、有幾條規則                                                                                                                                                         | 之一第 1 節第 7 列                                  |
| LH-26    | 16 組站台與埠逐一印「通」或「不通」；最後一行不是 `0` 表示有設 Proxy。手打的話至少測 `github.com:443`、`registry-1.docker.io:443`、`registry.npmjs.org:443`、`dl.google.com:443` | G3                                                  |
| LH-27 🔶 | **學長同意才做**；`LH-40` 看到學長的腳本在這台有在寫檔就不必做。位址看著舊主機抓取腳本的設定檔輸入（到 `.php` 為止），只印狀態碼與回應大小、不印內容；做完打 `clear`             | G6                                                  |
| LH-28 🔶 | **主機管理者同意才做**。會在一個空的暫存資料夾開 `18080`；到護理站電腦與平板的瀏覽器各開一次 `http://<這台的位址>:18080`，看到空的目錄清單就是通；回來按 Ctrl+C 關掉             | G4                                                  |
| LH-29    | 這台有沒有開 SSH                                                                                                                                                                 | 留底；1213 定資料不搬，兩台之間不傳檔，不再當閘門看 |

## 6. Git、Python、排程（LH-30～LH-36）

```
h LH-30; git --version; ls ~/.ssh/*.pub 2>/dev/null; grep -i '^Host ' ~/.ssh/config 2>/dev/null
h LH-31; python3 --version; which -a python3
h LH-32; crontab -l 2>&1 | m | cut -c1-160; ls /etc/cron.d
h LH-33; systemctl list-timers --all --no-pager | head -15; systemctl --user list-timers --all --no-pager 2>/dev/null | head -8
h LH-34; loginctl show-user "$USER" -p Linger
h LH-35; pgrep -af 'python|node|java' | m | cut -c1-140
h LH-36; tmux ls 2>&1 | head -5; screen -ls 2>&1 | head -5
```

| #     | 看什麼                                                 | 用在哪                                                                   |
| ----- | ------------------------------------------------------ | ------------------------------------------------------------------------ |
| LH-30 | Git 的版本、已有的金鑰檔名與 GitHub 的別名（只印名稱） | DEP-04；部署金鑰會不會跟既有的撞名                                       |
| LH-31 | Python 的版本與位置                                    | 抓取腳本要 3.8 以上                                                      |
| LH-32 | 這個帳號的定時工作：學長的腳本怎麼排、多久一次         | 之二第 2、3 節；`cron` 有沒有在用                                        |
| LH-33 | 系統與個人的 systemd 計時器                            | 同上                                                                     |
| LH-34 | `Linger=yes` 表示登出後個人的服務還會跑                | 排程方式怎麼選                                                           |
| LH-35 | 正在跑的腳本（學長的抓取、IDH 的網頁服務）             | 這台上有什麼會跟我們搶資源或搶檔案                                       |
| LH-36 | 有沒有掛在 tmux 或 screen 裡的工作                     | 學長的腳本若是這樣掛著，重新開機後不會自己回來——排重新開機測試前要先講好 |

## 7. 學長那邊的資料夾（LH-37～LH-41）

只看資料夾名稱、大小、時間，不開任何檔的內容。

```
h LH-37; ls -ld ~/Desktop/*/ 2>/dev/null | cut -c1-120
h LH-38; du -sh ~/Desktop/*/ 2>/dev/null
h LH-39; find ~ -maxdepth 6 -name temp.csv -printf '%TY-%Tm-%Td %TH:%TM  %s bytes  %p\n' 2>/dev/null
h LH-40; find ~ -maxdepth 6 -name "$(date +%Y-%m).txt" -printf '%TY-%Tm-%Td %TH:%TM  %s bytes  %u  %p\n' 2>/dev/null
h LH-41; f='把 LH-40 印出的透析清單那個路徑貼在這裡'; file -b "$f" | cut -c1-60; tail -n 6 "$f" | awk '/^Date:/ {print; next} {print "（" length($0) " 字）"}'
```

| #     | 看什麼                                                     | 用在哪                                                            |
| ----- | ---------------------------------------------------------- | ----------------------------------------------------------------- |
| LH-37 | 桌面上有哪些專案資料夾、擁有者與權限                       | 對一下確實是學長那一台（`LQ-01` 1213 已答）；我們的資料夾不放這裡 |
| LH-38 | 各占多少                                                   | G5                                                                |
| LH-39 | IDH 的 `temp.csv` 在哪、多新                               | 之二第 3 節：學長的 Hb、藥品腳本靠它                              |
| LH-40 | 當月檔有幾個、各多新、誰寫的（透析清單、Hb、藥品各有一個） | G6：幾分鐘內更新過＝這台連得到院方 API、抓取在跑                  |
| LH-41 | 編碼；最後幾段只印 `Date:` 行與每行字數                    | 學長那一份留底的格式（之二第 3 節的做法 B 為什麼不建議）          |

## 8. 安全與遠端（LH-42～LH-45）

```
h LH-42; cat /sys/module/apparmor/parameters/enabled 2>/dev/null; getenforce 2>/dev/null
h LH-43; systemctl list-units --type=service --state=running --no-pager | grep -Ei 'clam|falcon|sentinel|mdatp|eset|trend|sophos|wazuh' || echo "沒看到防毒或端點防護"
h LH-44; pgrep -af 'anydesk|teamviewer|rustdesk|vnc|xrdp|chrome-remote|tailscale|zerotier|ngrok|frpc' | cut -c1-100
h LH-45; echo "$XDG_CURRENT_DESKTOP / $XDG_SESSION_TYPE"; command -v firefox google-chrome chromium chromium-browser
```

| #     | 看什麼                                             | 用在哪                             |
| ----- | -------------------------------------------------- | ---------------------------------- |
| LH-42 | `Y` 是 AppArmor 開著；`Enforcing` 是 SELinux 開著  | 之一第 1 節（SELinux 會擋掛載）    |
| LH-43 | 有沒有防毒或端點防護在跑                           | 原 DEP-21 第 1 項                  |
| LH-44 | 有沒有遠端桌面或穿透類的軟體在跑；沒印東西就是沒有 | 之三第 3.4 節                      |
| LH-45 | 有沒有桌面環境與瀏覽器                             | 下一次能不能在這台開文件站複製指令 |

## 9. Claude Code 評估用（LH-46～LH-47）

```
h LH-46; command -v claude node npm; ls -d ~/.claude 2>/dev/null
h LH-47; curl -s -o /dev/null -m 10 -w '%{http_code}\n' https://api.anthropic.com
```

| #     | 看什麼                                               | 用在哪                                                 |
| ----- | ---------------------------------------------------- | ------------------------------------------------------ |
| LH-46 | 這台是不是已經有人裝了；沒印東西就是沒有             | 之三第 5 節；1213 已定現階段不裝，留作日後重新評估的底 |
| LH-47 | **不必做**（1213 已定現階段不裝）。印 `000` 是連不到 | 之三第 5 節                                            |

## 10. 舊主機要抄的（WH-01～WH-09）

在舊主機開一般的 PowerShell（不要用系統管理員）。先貼第一行，其餘一條一條貼。

```
$root = 'C:\hd\hd-tablet-care'; $cfg = "$root\config\.env"; cd "$root\repo"
docker compose --env-file $cfg ps; docker images --format '{{.Repository}}:{{.Tag}}  {{.Size}}'
Get-ChildItem $root\backups -File | Measure-Object Length -Sum | Select-Object Count, Sum; Get-ChildItem $root\backups\*.db | Sort-Object LastWriteTime | Select-Object -Last 2 Name, Length, LastWriteTime; Get-ChildItem $root\backups\keys | Select-Object Name, Length
docker system df -v | Select-String 'hd-tablet-care'
Get-Content $cfg | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object { $k, $v = $_ -split '=', 2; if ($v) { "$k=（有填）" } else { "$k=" } }
Get-ChildItem C:\API_Fetch\IDH_interface -Filter *.txt | Measure-Object Length -Sum | Select-Object Count, Sum
Get-ScheduledTaskInfo -TaskName hd-hospital-fetch | Select-Object LastRunTime, LastTaskResult, NextRunTime
Get-ChildItem C:\hd, C:\API_Fetch | Select-Object FullName; Get-ChildItem $env:USERPROFILE\.ssh | Select-Object Name; docker ps -a --format '{{.Names}}  {{.Image}}  {{.Status}}'; docker volume ls
```

第 2 行起依序是 `WH-01`～`WH-06`、`WH-09`；`WH-07` 1213 起不必做（資料不搬），`WH-08` 是看設定畫面，沒有指令。

| #     | 看什麼                                                                                                       | 用在哪                                                           |
| ----- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| WH-01 | 服務狀態、留著哪些版本的映像檔                                                                               | 切換前的基準                                                     |
| WH-02 | 備份幾份、共多大；最新兩份的檔名與時間；金鑰備份幾份                                                         | 撤除清單（之六第 5 節）；資料不搬，不必傳                        |
| WH-03 | 兩個資料卷各多大                                                                                             | 資料庫從 1116 讀檔到現在長了多少，估新主機一年要留多少空間（G5） |
| WH-04 | `.env` 哪些變數有填（**只印名稱，不印值**）                                                                  | 新主機重填時不漏項                                               |
| WH-05 | 月份檔幾個、共多大                                                                                           | `LQ-05` 的估算                                                   |
| WH-06 | 抓取排程還在跑                                                                                               | 切換前的基準                                                     |
| WH-07 | **不必做**（1213 定資料不搬，兩台之間不傳檔；原本看舊主機有沒有 `scp`、到新主機的 SSH 埠通不通）             | —                                                                |
| WH-08 | Docker Desktop 的四個設定與 D 槽剩多少（原 ST-28）                                                           | 撤除前留底                                                       |
| WH-09 | 我們留在這台的東西：`C:\hd` 與 `C:\API_Fetch` 底下、金鑰檔名、所有容器與資料卷；0922 留下的照原 ST-31 一起看 | 之六第 5 節的撤除清單                                            |

## 11. 回來之後

1. 照片依編號整理，值寫進私人 repo 的 deploy/records/ 底下新開的進院紀錄資料夾；主機名稱、位址、帳號、別的專案的名稱都只留在那裡
1. 主文件第 1 節的「待蒐集」逐列改成結論；第 4 節六個閘門逐項寫過或不過
1. 之一第 1 節第 3、11、12 列與之二第 2 節的建議值定案
1. 閘門全過，才進階段 2

## 版本歷程

| 定版                                                                                   | 日期       | 異動                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1223](https://94sh09sh19sh.github.io/hd-docs/1223/notes/linux-host-migration-survey/) | 2026-12-23 | 首次定版。1213 新增：第六次進院的主機狀態蒐集清單——新主機 47 條只看不改的指令（LH-01～LH-47）、舊主機搬遷前要抄的 9 項（WH-01～WH-09），不印病人資料、拍照帶回、兩條要先徵得同意；LH-37 改成對一下確實是學長那一台；LH-47 標不必做（已定不裝 Claude Code）；資料不搬：WH-07 不必做、LH-29 不當閘門，WH-02、WH-03 改用途 |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
