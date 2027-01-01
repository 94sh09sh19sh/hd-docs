# 第六次進院（1228）· 確認新主機環境

> - 狀態：**已照做 1228，凍結**。六個閘門都過；`WH-08`、`WH-10` 沒做（這一份沒寫怎麼開那兩個畫面），`WH-02`、`WH-09` 的輸出缺一半，測試用的映像檔沒刪。結果見《[第六次進院紀錄（1228，新主機環境確認，六個閘門都過）](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/record-6-1228/index.md)》
> - 編號：`SV-xx`（這一趟的步驟）；`LH-xx`、`WH-xx`、`LQ-xx` 沿用《[改部署到 Linux 主機：遷移規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration/index.md)》，每一條看什麼、用在哪查它的《[之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration-survey/index.md)》

子文件：

- 《[第六次進院（1228）· 確認新主機環境之一：詳細版](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-6-survey-detail/index.md)》：第七次每一步靠這一趟的哪一條、同一套編號不對的話怎麼辦、停手條件、為什麼

> **公開範圍**：主機名稱、IP、帳號、照片、別的專案的名稱只進私人 repo 的 `deploy/records/1228-sixth-visit/`。

## 摘要

- 目標：看完這一趟，第七次進院能把抓取腳本與本系統一次裝上去；**這一趟不部署**，不裝東西、不改設定、不建帳號、不 clone
- 唯一會動到主機的是 SV-07、SV-08 的容器實測（1227 確認可以做）：下載一個映像檔、開一個用完即刪的容器，測完刪掉，主機上不留東西
- 學長全程陪同；這台由醫師授權學長管，跟舊主機一樣。**先當作只有一個共用帳號**（學長沒有另外的帳號），用它登入、第七次也用它部署，SV-03 現場確認
- 我們只管 `hd-hospital-fetch` 這一支抓取腳本；學長的腳本與資料夾不看、不動
- 指令分五塊貼，每塊貼完按一次 Enter、拍照；有 `sudo` 的單獨貼
- **SV-06 當場判六個閘門**：不過的當場問學長，網路的事他答不了再找資訊室，不要等回家看照片才發現
- 必做的是 SV-02～SV-10 與 SV-12，約 2 小時；SV-11、SV-13 往後排，時間不夠先放掉 SV-13
- 指令與容器實測 1226 在開發機的 Ubuntu 26.04 用部署帳號照貼跑過，1227 改過的三塊再跑一次（沒跑到的：`sudo` 那兩行、從別台電腦連進來、真的院方 API、舊主機的 PowerShell）；院內是別的版本，印的字可能略有不同
- 交接教學與平板到床這一趟不排（1226 定，等搬完再做）

## 0. 時間

| 時間         | 做什麼                                          | 步驟         |
| ------------ | ----------------------------------------------- | ------------ |
| 14:00～14:15 | 和學長登入新主機、開這一頁                      | SV-02        |
| 14:15～14:45 | 主機、權限、Docker、網路                        | SV-03～SV-05 |
| 14:45～14:55 | 判六個閘門                                      | SV-06        |
| 14:55～15:30 | 容器實測、護理站與 Wi-Fi、護理站電腦            | SV-07～SV-09 |
| 15:30～15:50 | 抓取腳本要用的（含院方 API 問一次）、休眠與更新 | SV-10、SV-11 |
| 15:50～16:00 | 跟學長確認的                                    | SV-12        |
| 16:00～16:30 | 舊主機要抄的                                    | SV-13        |
| 16:30～16:40 | 收尾                                            | SV-14        |

16:40～17:30 是緩衝。問題隨時可以問學長，不必等到 SV-12。13:30～17:30 是下午班透析時段：護理站的電腦只借幾分鐘，先問護理師方不方便。

## 1. 步驟

### SV-01 出發前

**做什麼**：

1. 手機登入 GitHub，開私人 repo 的 `deploy/records/1108-hospital-api/values.md`，停在第 1 節「成大（本院區）」那一列：SV-10 要照著打院方 API 的位址，這一頁不寫
1. 手機開好這一頁與《[之五：要問的事](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration-questions/index.md)》，充飽電、清出照片空間
1. 帶護理端的管理者帳號密碼（SV-13 要登入舊主機的護理端）

**成功**：三樣都備好。資料夾與位址兩題學長 1227 已回：放哪都可以、位址是固定的。

### SV-02 登入新主機，把這一頁開在主機上

**做什麼**：中間那台，用它現有的帳號登入（密碼請學長打）。瀏覽器開這一頁，指令從頁面複製；開終端機（`Ctrl+Alt+T`，貼上是 `Ctrl+Shift+V`），先貼這一塊：

```
unset HISTFILE
h(){ printf '\n== %s ==\n' "$1"; }
m(){ sed -E 's/((KEY|SALT|TOKEN|SECRET|PASS[A-Z]*)[= ]+)[^ ]+/\1***/Ig'; }
echo "好了：$USER"
```

**成功**：印出 `好了：` 加現在的帳號名稱。終端機關掉重開，這一塊要再貼一次。

沒有瀏覽器或貼不上：照《[詳細版](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-6-survey-detail/index.md)》SV-02 的「手打的最小組」。

### SV-03 第一塊：這是什麼機器、有沒有權限

**做什麼**：

```
clear
h LH-01; hostnamectl | grep -E 'Operating|Kernel|Architecture|Virtual|Model'
h LH-02; id
h LH-04; getent passwd | awk -F: '$3>=1000 && $3<60000 {print $3, $1}'; getent group docker sudo wheel
h LH-05; who; uptime -s; last reboot 2>/dev/null | head -3; journalctl --list-boots --no-pager 2>/dev/null | tail -3
h LH-06; nproc; free -h
h LH-07; df -hT -x tmpfs -x devtmpfs -x squashfs -x overlay
h LH-08; lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT | grep -v loop
h LH-09; if command -v nvidia-smi >/dev/null; then nvidia-smi --query-gpu=name,memory.total,memory.used --format=csv | head -5; else echo "沒有 nvidia-smi"; fi; ss -tln | grep -c ':11434 '
h LH-48; df -hT /srv | tail -1; ls -ld /srv; findmnt -no OPTIONS -T /srv; for c in openssl curl ssh ssh-keygen git python3 systemctl; do command -v $c >/dev/null && echo "有   $c" || echo "沒有 $c"; done
```

拍照；印超過一個畫面就往上捲，分張拍，每一塊都一樣。再**單獨**貼這一行，學長輸入密碼（密碼不要拍）：

```
sudo -v && echo "LH-03 sudo: 可以" || echo "LH-03 sudo: 不行"
```

**成功**：`Architecture: x86-64`；`id` 裡有 `docker`；`LH-04` 第一段只有一個人的帳號（跟舊主機一樣）；`LH-48` 七個都是「有」；sudo 印「可以」。

`LH-04` 不只一個帳號時：當場問學長各是誰在用、我們用哪一個，記下編號 `1000` 是誰。

### SV-04 第二塊：Docker

**做什麼**：

```
clear
h LH-13; docker version --format '{{.Client.Version}} / {{.Server.Version}}'; docker compose version
h LH-14; docker info --format '{{.DockerRootDir}} | {{.Driver}} | {{.CgroupDriver}} | live-restore={{.LiveRestoreEnabled}} | {{.SecurityOptions}}'; df -h "$(docker info --format '{{.DockerRootDir}}')" | tail -1
h LH-15; command -v docker; docker context ls; snap list 2>/dev/null | grep -i docker; dpkg -l 2>/dev/null | grep -Ei 'docker|containerd' | awk '{print $2, $3}'
h LH-16; systemctl is-enabled docker; systemctl is-active docker
h LH-17; docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
h LH-18; docker volume ls; docker network ls; docker network inspect bridge --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
h LH-19; docker system df
h LH-20; docker buildx version
h LH-21; cat /etc/docker/daemon.json 2>/dev/null || echo "沒有 daemon.json"
h LH-53; docker info --format 'cgroup v{{.CgroupVersion}} | {{.NCPU}} 核 | {{.MemTotal}} | {{.Architecture}}'; docker info 2>&1 | grep -i ^WARNING
```

**成功**：`LH-13` 斜線兩邊都有版本號、Compose 是 `2.17` 以上；`LH-16` 是 `enabled`、`active`；`LH-20` 有版本號。拍照前看一眼 `LH-21`：有像密碼的值就遮住。

### SV-05 第三塊：網路

**做什麼**（約 20～90 秒，有網站不通時每個等 5 秒）：

```
clear
h LH-22; ip -br addr; ip -4 addr | grep inet
h LH-23; ip route | head -5; for d in github.com registry-1.docker.io; do getent ahostsv4 $d | awk -v d=$d 'NR==1{print d, $1; f=1} END{if(!f) print d, "查不到"}'; done
h LH-24; ss -tln | grep -E ':(13000|18080|18081) ' || echo "三個埠都沒人用"; ss -tln | wc -l
h LH-25; grep -s ^ENABLED /etc/ufw/ufw.conf; systemctl is-active ufw firewalld nftables
h LH-26; for hp in github.com:443 github.com:22 registry-1.docker.io:443 auth.docker.io:443 production.cloudflare.docker.com:443 production.cloudfront.docker.com:443 deb.debian.org:80 archive.ubuntu.com:80 registry.npmjs.org:443 binaries.prisma.sh:443 pypi.org:443 files.pythonhosted.org:443 dl.google.com:443 maven.google.com:443 services.gradle.org:443 repo.maven.apache.org:443; do timeout 5 bash -c "</dev/tcp/${hp%:*}/${hp#*:}" 2>/dev/null && echo "通   $hp" || echo "不通 $hp"; done; env | grep -ci _proxy
h LH-49; timeout 10 ssh-keyscan -t ed25519 -p 22 github.com 2>/dev/null | ssh-keygen -lf - | cut -c1-80; timeout 10 ssh-keyscan -t ed25519 -p 443 ssh.github.com 2>/dev/null | ssh-keygen -lf - | cut -c1-80
h LH-50; for u in https://registry-1.docker.io/v2/ https://github.com/ https://registry.npmjs.org/ https://pypi.org/; do curl -s -o /dev/null -m 10 -w '%{http_code} 憑證=%{ssl_verify_result} ' "$u"; echo "$u"; done
h LH-29; systemctl is-active ssh sshd 2>/dev/null; ss -tln | grep -c ':22 '
```

**成功**：`LH-24` 三個埠都沒人用；`LH-26` 16 行都是「通」、最後是 `0`；`LH-49` 至少一行是 `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`；`LH-50` 四行 `憑證=0`、狀態碼不是 `000`（Docker 那一行 `401` 正常）。

### SV-06 當場判六個閘門

**做什麼**：對著剛才的畫面逐列看。不過的**現在就問**，問到「誰、什麼時候、怎麼解決」為止。

| 閘門                  | 看                                        | 過                                                             | 不過，當場問誰、問什麼                                                                                                     |
| --------------------- | ----------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| G1 架構               | `LH-01`                                   | `x86-64`                                                       | 不必問；拍清楚機型，回來先驗外殼建置                                                                                       |
| G2 權限               | `LH-02`～`LH-04`、`LH-13`                 | 帳號在 `docker` 群組、`sudo` 可以                              | 學長：能不能把這個帳號加進 `docker` 群組、`sudo` 密碼誰有；第七次之前要弄好                                                |
| G3 對外連線           | `LH-26`、`LH-49`、`LH-50`，加 SV-07       | 全通；22 不通但 `LH-49` 有 `ssh.github.com` 那行也算過         | 學長，再找資訊室：把不通的那幾個拿給他看，問這台要怎麼開通、要多久                                                         |
| G4 護理站與平板連得到 | `LH-22`，加 SV-08                         | SV-08 兩個埠從護理站與手機都開得到（位址 1227 學長答是固定的） | 學長，再找資訊室：要開哪個網段到這台的 `18080`、`18081`。位址那行有 `dynamic` 不算不過，多問一句是不是資訊室保留的固定位址 |
| G5 磁碟與記憶體       | `LH-14` 最後一行、`LH-48` 第一行、`LH-06` | 兩處都剩 50 GB 以上；`available` 有 8 GB 以上                  | 學長：哪顆磁碟可以給我們用、什麼可以清                                                                                     |
| G6 院方 API           | SV-10 的 `LH-27`                          | `200` 加一個很大的數字                                         | 學長：這台怎麼連院方 API、要不要另外開通                                                                                   |

**成功**：六列各有「過」或「不過，誰、何時解決」。G3、G4、G6 做完 SV-07、SV-08、SV-10 再回來填完。

### SV-07 容器實測：Docker 自己連不連得出去

**做什麼**：貼這一塊：

```
clear
IMG=node:24-bookworm-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f
h LH-51; HAD=$(docker images -q "$IMG"); echo "本來就有：${HAD:-沒有}"; time docker pull "$IMG"
docker run --rm --init --read-only --cap-drop ALL --security-opt no-new-privileges --memory 512m "$IMG" node -e '
const u=["https://registry.npmjs.org/","https://binaries.prisma.sh/","https://dl.google.com/","https://maven.google.com/","https://services.gradle.org/","https://repo.maven.apache.org/maven2/","https://pypi.org/simple/pip/","http://deb.debian.org/debian/","http://archive.ubuntu.com/ubuntu/","https://github.com/"];
(async()=>{for(const x of u){try{const r=await fetch(x,{signal:AbortSignal.timeout(15000)});console.log("通  ",r.status,x)}catch(e){console.log("不通",(e.cause&&e.cause.code)||e.name,x)}}
const t=Date.now(),r=await fetch("https://registry.npmjs.org/typescript/-/typescript-5.4.5.tgz"),b=await r.arrayBuffer(),s=(Date.now()-t)/1000;
console.log("速度",(b.byteLength/1e6/s).toFixed(1),"MB/s");console.log("時鐘差",Math.abs(Math.round((Date.now()-Date.parse(r.headers.get("date")))/1000)),"秒")})()'
```

**成功**：`Status: Downloaded newer image …`（本來就有的話是 `Image is up to date`）；10 行都是「通」（後面的 `404`、`403` 正常，連到了就算）；時鐘差 60 秒以內。

### SV-08 護理站與平板的 Wi-Fi 連不連得到

**做什麼**：同一個終端機接著貼：

```
clear
h LH-28; hostname -I
docker run --rm --init --name hd-probe --read-only --cap-drop ALL --security-opt no-new-privileges --memory 512m -p 18080:8080 -p 18081:8080 "$IMG" node -e '
require("http").createServer((q,r)=>{if(q.url==="/")console.log(new Date().toLocaleTimeString("zh-TW",{timeZone:"Asia/Taipei",hour12:false}),q.headers.host,"來自",q.socket.remoteAddress);r.setHeader("Content-Type","text/html; charset=utf-8");r.end("<h1>HD-PROBE OK</h1><p>"+q.headers.host)}).listen(8080,()=>console.log("開好了，去別台開網頁；回來按 Ctrl+C"))'
```

看到「開好了」之後，`<位址>` 用 `LH-22` 看到的院內位址，網址要自己打 `http://`：

1. 護理站電腦的瀏覽器：`http://<位址>:18080`、`http://<位址>:18081`；人在這裡順便做 SV-09
1. 手機連上**平板用的那個 Wi-Fi**（關掉行動網路）：同樣兩個網址

回到主機，拍下終端機，按 `Ctrl+C` 停掉，再清掉（SV-07 印「本來就有：沒有」才貼第一行）：

```
docker rmi "$IMG"
```

```
docker ps -a --filter name=hd-probe; docker images --digests node
```

**成功**：四次都看到大字 `HD-PROBE OK`，主機的終端機有對應的行；清完兩張表都沒有我們的東西。

### SV-09 護理站電腦：憑證匯得進去嗎

**做什麼**：第七次起護理端改開 `https://`，護理站每台電腦都要匯入院內憑證。**只看不按**（`LH-52`）：

1. 有幾台電腦（含總覽螢幕）要開護理端、用哪個瀏覽器、登入的是共用帳號還是個人帳號
1. `Win+R` 打 `certmgr.msc` → 左邊「受信任的根憑證授權單位」按右鍵 →「所有工作」→ 看「匯入」是不是灰的；看完關掉視窗，不要按

**成功**：台數、瀏覽器記下；知道匯入要不要資訊室來。

### SV-10 第四塊：抓取腳本要用的

**做什麼**：只看我們那支會用到的；排程與正在跑的程式是看重新開機會影響誰，不動。

```
clear
h LH-30; git --version; ls ~/.ssh/*.pub 2>/dev/null; grep -i '^Host ' ~/.ssh/config 2>/dev/null
h LH-31; python3 --version; which -a python3
h LH-32; crontab -l 2>&1 | m | cut -c1-160; ls /etc/cron.d
h LH-33; systemctl list-timers --all --no-pager | head -15; systemctl --user list-timers --all --no-pager 2>/dev/null | head -8
h LH-34; loginctl show-user "$USER" -p Linger
h LH-35; pgrep -af 'python|node|java' | m | cut -c1-140
h LH-36; tmux ls 2>&1 | head -5; screen -ls 2>&1 | head -5
```

再**單獨**貼這一行（1227 確認可以做）：從這台對院方 API 問一次，只印狀態碼與大小、不印內容也不存檔。位址看手機照打，到 `.php` 為止：在私人 repo 的 `deploy/records/1108-hospital-api/values.md` 第 1 節「成大（本院區）」那一列（用手機看，不要在這台登入 GitHub）。手機開不了，就看舊主機 `C:\API_Fetch\hd-hospital-fetch\config.json` 的 `endpoint`：

```
read -rp '院方位址: ' U; curl -s -o /dev/null -m 30 -w 'LH-27 %{http_code} %{size_download}\n' "$U?date=$(date +%F)"; unset U; read -rp '看完按 Enter 清畫面'; clear
```

先記下數字再按 Enter；要拍照就遮住位址那一行。

**成功**：Python `3.8` 以上；`LH-27` 印 `200` 加一個很大的數字（G6 過）。

### SV-11 第五塊：休眠、更新、安全

**做什麼**：

```
clear
h LH-10; timedatectl | head -6
h LH-11; systemctl is-enabled sleep.target suspend.target hibernate.target; gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 2>/dev/null
h LH-12; systemctl is-enabled unattended-upgrades apt-daily-upgrade.timer dnf-automatic.timer 2>&1; cat /etc/apt/apt.conf.d/20auto-upgrades 2>/dev/null; ls /var/run/reboot-required 2>/dev/null
h LH-42; cat /sys/module/apparmor/parameters/enabled 2>/dev/null; getenforce 2>/dev/null
h LH-43; systemctl list-units --type=service --state=running --no-pager | grep -Ei 'clam|falcon|sentinel|mdatp|eset|trend|sophos|wazuh' || echo "沒看到防毒或端點防護"
h LH-44; pgrep -af 'anydesk|teamviewer|rustdesk|vnc|xrdp|chrome-remote|tailscale|zerotier|ngrok|frpc' | cut -c1-100
h LH-45; echo "$XDG_CURRENT_DESKTOP / $XDG_SESSION_TYPE"; command -v firefox google-chrome chromium chromium-browser
h LH-46; command -v claude node npm; ls -d ~/.claude 2>/dev/null
```

防火牆規則單獨貼（學長輸入密碼；`LH-03` 不行就跳過）：

```
sudo ufw status | head -20; sudo iptables -S | wc -l
```

**成功**：時區 `Asia/Taipei`、`synchronized: yes`；`LH-42` 沒有印 `Enforcing`。

### SV-12 跟學長確認的

**做什麼**：學長 1227 已回兩題，不必再問：資料夾放哪都可以（`LQ-04`）、位址是固定的（`LQ-10`）。剩下這幾件當場講、當場問：

| 題      | 一句話                                                                                                                                               | 要拿到的                                 |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `LQ-04` | 他問過「是系統的位置還是 API 抓下資料的位置」，跟他講兩個都有：系統放 `/srv/hd-tablet-care`，抓下來的資料放 `/srv/hd-hospital-fetch/IDH_interface`   | 他知道是哪兩個，沒有意見                 |
| —       | 他說「主要還是 API 抓資料的設計比較複雜」，指的是哪一段？先跟他講：搬過去的就是舊主機現在跑的那一支，每 3 分鐘問一次、只寫自己的資料夾，不碰他的程式 | 他在意的是哪一點。只記下來，不當場改設計 |
| —       | SV-06 沒過的閘門，誰、什麼時候弄好？                                                                                                                 | 第七次之前                               |
| —       | 自動更新開著的話（`LH-12`），能不能避開透析時段？                                                                                                    | 誰能改、何時改                           |

帳號（`LQ-02`）、抓取腳本並存（`LQ-03`）1227 已定，不必問；傳輸線、地端 LLM（`LQ-08`、`LQ-09`）不影響第七次部署，這一趟不問。第七次哪一天之後再約（1227），等閘門判完、新 tag 演練過才約得準。

**成功**：學長在意 API 抓取的哪一點有記下來；沒過的閘門都有「誰、何時」。

### SV-13 舊主機要抄的

**做什麼**：最右邊那台，開一般的 PowerShell（不要用系統管理員）。先貼第一行，其餘一行一行貼、各拍一張：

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

第 2 行起依序是 `WH-01`～`WH-06`、`WH-09`。再看兩個畫面：

- `WH-08`：Docker Desktop 的四個設定與 D 槽剩多少
- `WH-10`：護理端以管理者登入，把**營運參數**與**功能開關**整頁拍下來（第七次照抄用；別拍到病人清單）

**成功**：`WH-04` 只印變數名稱與「有填」，沒有值；`WH-10` 每一列都看得清楚。

### SV-14 收尾

**做什麼**：

1. 新主機：`docker ps -a` 沒有 `hd-probe`、實測的映像檔已刪；終端機與瀏覽器關掉
1. 照片從 `LH-01` 翻到最後一條，缺號的補拍
1. SV-06 的表六列都有結論，沒過的有「誰、何時」

**成功**：三項都打勾再走。回來之後照《[詳細版](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-6-survey-detail/index.md)》第 4 節。

## 版本歷程

| 定版                                                                           | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1230](https://94sh09sh19sh.github.io/hd-docs/1230/deployment/visit-6-survey/) | 2026-12-30 | 首次定版。1226 新增：第六次進院只蒐集新主機狀態的進院冊（SV-01～SV-14），指令分五塊貼、當場判六個閘門、學長同意才做的容器實測、護理站憑證、問學長與舊主機要抄的；1227 改：學長全程陪同、先當作只有一個共用帳號並現場確認；容器實測確認可以做；不看學長的資料夾，院方 API 改成自己問一次（LH-27 移進主文件）；問學長改成先傳訊息、現場只補沒答的，時間往前收；LH-27 確認可以做；資料夾與位址兩題已傳訊息問學長；第七次日期改成之後再約；1227 學長答資料夾與位址兩題，SV-12 改成跟學長確認的；SV-01、SV-10 寫明院方 API 位址在私人 repo 的哪一份；G4 看到 dynamic 不算不過；1228 照做完、凍結，開頭寫結果與沒做的 |

[← 回部署手冊目錄](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/index.md)
