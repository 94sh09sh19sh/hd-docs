# 第七次進院（日期未定）· 部署到 Linux 新主機

> - 狀態：**現行，還沒出發**。出發的條件在 LX-01，日期約好再把標題改成 `MMDD`
> - 編號：`LX-xx`（這一趟的步驟）；平板照《[平板與外殼 App（第 2 份）](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-tablet-2/index.md)》的 `Y-xx`

子文件：

- 《[第七次進院（日期未定）· 部署到 Linux 新主機之一：詳細版](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-7-linux-detail/index.md)》：同一套編號的為什麼、不對的話怎麼辦、停手條件、退回

> **公開範圍**：主機名稱、IP、帳號、照片只進私人 repo。這一頁的 `<新 IP>`、`<舊 IP>` 現場換成真的。

## 摘要

- 目標：本系統與抓取腳本在新主機跑起來，舊主機停下來當退路
- **透析室正式的 IDH 系統也在這台，絕對不可以停**（《[部署規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/deployment-spec/index.md)》DEP-49）：不重新開機、不重新啟動 Docker、不更新套件、不關 VS Code、別人的視窗與 Chrome 裡的 IDH 網頁。LX-04 記下、LX-17 核對，少了任何一個就停手找學長
- 指令都是跑 `deploy/linux/` 的腳本：每一列印 ✓ 或 ✗，✗ 下面的 `→` 就是下一步
- 斷線、按錯、終端機關掉都不怕：重跑同一行，做完的會略過
- 分兩段：**A 段**（LX-02～LX-12）新主機裝好，舊主機照常跑；**B 段**（LX-13～LX-16）才切換。A 段做完可以停，B 段下次再做
- 從空資料庫開始，舊主機的資料不搬（1213 定）

## 0. 時間

| 段  | 做什麼                       | 步驟         | 約多久              |
| --- | ---------------------------- | ------------ | ------------------- |
| A   | 登入、金鑰、取程式           | LX-02～LX-04 | 30 分               |
| A   | 前置檢查、設定、部署         | LX-05～LX-07 | 40 分，大半在等建置 |
| A   | 護理站電腦、換密碼、照抄設定 | LX-08～LX-10 | 40 分               |
| A   | 抓取腳本，看三輪             | LX-11～LX-12 | 25 分               |
| B   | 停舊主機、開讀檔、看資料     | LX-13～LX-15 | 30 分               |
| B   | 平板                         | LX-16        | 30 分               |
| —   | 核對、收尾                   | LX-17        | 15 分               |

合計約 3.5 小時。離要走的時間剩不到 1.5 小時就不開始 B 段。

## 1. 出發前

### LX-01 五件事都好了才出發

**做什麼**：

1. 學長答了 `LQ-15`（同機還有哪些抓取腳本、怎麼開），醫師答了 `LQ-14`（磁碟沒有加密怎麼辦）；題目在《[要問的事](https://94sh09sh19sh.github.io/hd-docs/latest/notes/linux-host-migration-questions/index.md)》
1. GitHub 上看得到要裝的 tag（下面都寫 `v0.6.0`），而且就是演練通過的那一個
1. 學長全程在場；護理站電腦可以借 15 分鐘
1. 手機登入 GitHub，開好私人 repo 的 `deploy/records/1108-hospital-api/values.md` 第 1 節「成大（本院區）」那一列
1. 帶：平板 `TB-00` 與它的 PIN、舊主機的管理者帳號密碼、想好新主機的管理者帳號與初始密碼（10 字以上）

**成功**：五件都打勾。少一件就改期。

## 2. A 段：新主機裝好

### LX-02 登入，看一眼 IDH

**做什麼**：中間那台，用現有的帳號（密碼請學長打）。先看 Chrome 的 IDH 網頁開著，**不要動它**；自己開 **Firefox** 看這一頁。終端機按 `Ctrl+Alt+T` 開一個新的，貼上是 `Ctrl+Shift+V`：

```
unset HISTFILE; cd; id -u; id -nG | tr ' ' '\n' | grep -x docker; docker ps --format '{{.Names}}  {{.Status}}'; ss -tln | grep -E ':(8000|8501) '
```

**成功**：第一行 `1000`、第二行 `docker`；容器與兩個埠拍照。問學長：「現在在跑的就是這些嗎？」

### LX-03 建資料夾、產生三把部署金鑰

**做什麼**：第一塊會問密碼，請學長打：

```
sudo install -d -o $(id -u) -g $(id -g) -m 750 /srv/hd-tablet-care /srv/hd-hospital-fetch && ls -ld /srv/hd-*
```

第二塊：

```
mkdir -p -m 700 ~/.ssh
for r in hd-tablet-care hd-kiosk-shell hd-hospital-fetch; do
  [ -f ~/.ssh/$r ] || ssh-keygen -q -t ed25519 -N '' -C "$r" -f ~/.ssh/$r
  grep -qs "^Host github-$r$" ~/.ssh/config || printf '\nHost github-%s\n  HostName github.com\n  User git\n  IdentityFile ~/.ssh/%s\n  IdentitiesOnly yes\n' $r $r >> ~/.ssh/config
done
chmod 600 ~/.ssh/config
for r in hd-tablet-care hd-kiosk-shell hd-hospital-fetch; do echo; echo "$r："; cat ~/.ssh/$r.pub; done
```

Firefox 按 `Ctrl+Shift+P` 開隱私視窗，登入 GitHub（不存密碼）。三個 repo 各做一次：`Settings` → `Deploy keys` → `Add deploy key`，Title 填 `linux`，Key 貼**同名**的那一整行，**不要勾** `Allow write access`。做完關掉整個隱私視窗。第三塊：

```
for r in hd-tablet-care hd-kiosk-shell hd-hospital-fetch; do ssh -T github-$r; done
```

第一次問 `Are you sure you want to continue connecting`：指紋是 `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU` 才打 `yes`。

**成功**：三行 `Hi 94sh09sh19sh/<repo>! You've successfully authenticated…`，repo 名稱各對各的。

### LX-04 取程式，記下同機的程式

**做什麼**：

```
cd /srv/hd-tablet-care
git clone -q github-hd-tablet-care:94sh09sh19sh/hd-tablet-care.git repo
git clone -q github-hd-kiosk-shell:94sh09sh19sh/hd-kiosk-shell.git hd-kiosk-shell
git clone -q github-hd-hospital-fetch:94sh09sh19sh/hd-hospital-fetch.git /srv/hd-hospital-fetch
cd repo && git -c advice.detachedHead=false checkout -q v0.6.0 && git describe --tags
bash deploy/linux/neighbors.sh save
```

**成功**：印出 `v0.6.0`；最後一行 `✓ 記下了`，上面列的跟 LX-02 看到的一樣，拍照。之後的 `bash deploy/linux/…` 都在 `/srv/hd-tablet-care/repo` 裡打；終端機重開就先 `cd /srv/hd-tablet-care/repo`。

### LX-05 前置檢查

**做什麼**：

```
bash deploy/linux/preflight.sh
```

**成功**：最後一行 `✓ 前置檢查通過`。有 △ 可以往下；「主機等著重新開機」是預期的，**不要重開**。

對外連線有 ✗：等 5 分鐘再跑一次；還是 ✗ 就拿給學長看，全通才往下（1228 也是過幾分鐘才通）。

### LX-06 產生設定檔

**做什麼**：

```
bash deploy/linux/env-init.sh
```

會問三件事：這台的位址（從它列出來的挑 `<新 IP>`，整串照打）、管理者帳號、初始密碼（打字時畫面不顯示，打兩次）。

**成功**：`✓ 已產生 /srv/hd-tablet-care/config/.env`，下一行的兩個網址是 `<新 IP>`。

### LX-07 部署

**做什麼**：先跟學長說「接下來約 15～30 分鐘會很吃處理器」，請學長看著 IDH 網頁：

```
bash deploy/linux/deploy.sh
```

IDH 變慢就按 `Ctrl+C`，等它恢復再打同一行。

**成功**：10 步做完，印 `✓ 部署完成：v0.6.0`。最後那一段（網址、兩個 SHA-256）拍照，後面要對。

停在 ✗：照 `→` 做，再打同一行。

### LX-08 護理站電腦：匯入憑證、登入、換密碼

**做什麼**：在**護理站的電腦**：

1. 瀏覽器開 `http://<新 IP>:18081/shell/`，在「護理站電腦」那一段下載 `hospital-ca.crt`。瀏覽器問要不要保留就選保留
1. 在「下載」資料夾對那個檔按右鍵「複製路徑」，開 PowerShell（不必系統管理員）：

```
$p = (Get-Clipboard).Trim().Trim('"', "'"); $p; Test-Path $p
(New-Object Security.Cryptography.X509Certificates.X509Certificate2 $p).GetCertHashString([Security.Cryptography.HashAlgorithmName]::SHA256)
```

1. 印出的 64 碼跟 LX-07 的「院內 CA SHA-256」一樣，才打下面這行；跳出安全性警告按「是」：

```
Import-Certificate -FilePath $p -CertStoreLocation Cert:\CurrentUser\Root
```

1. 瀏覽器全部關掉重開，開 `https://<新 IP>:18080`，用 LX-06 的管理者帳號登入，照畫面換掉初始密碼

**成功**：網址列沒有憑證警告；換完密碼進得去。

### LX-09 清掉設定檔裡的初始密碼

**做什麼**：回新主機：

```
bash deploy/linux/env-init.sh --clear-password
bash deploy/linux/status.sh
```

**成功**：最後一行 `✓ 沒有看到問題`。

### LX-10 照抄舊主機的設定

**做什麼**：在護理站電腦開兩個分頁，都用管理者登入：舊的 `http://<舊 IP>:18080`、新的 `https://<新 IP>:18080`。兩邊都進「系統管理」：

1. 「功能開關」分頁：由上往下一列一列對，舊的開就開、舊的關就關。新裝好的預設不一定跟舊的一樣（遊戲化預設開著）
1. 「營運參數與選項清單」分頁 →「營運參數（暫代值，可設定）」那張表：數字不一樣的改成舊的

新版多出來、舊的沒有的那幾列不動。

**成功**：兩張表逐列對過；改了哪幾列寫下來。

### LX-11 抓取腳本：跑一輪

**做什麼**：

```
cd /srv/hd-hospital-fetch && git -c advice.detachedHead=false checkout -q v0.4.1
cp config.example.linux.json config.json && chmod 600 config.json && nano config.json
```

只改 `endpoint` 那一行：照手機上的位址打，`http://` 開頭、`.php` 結尾，引號留著。`Ctrl+O`、Enter 存檔，`Ctrl+X` 離開。再打：

```
/usr/bin/python3 fetch_dialysis.py --dry-run
/usr/bin/python3 fetch_dialysis.py --once
```

**成功**：兩行都是 `成功 回應 N 列…`，第一行有「預演」。07:00 到 23:00 以外會印「時段外」。

### LX-12 抓取排程：看三輪

**做什麼**：

```
sudo bash install-systemd.sh
```

約 10 分鐘後：

```
journalctl -u hd-hospital-fetch.service -o cat --no-pager | grep 成功
cd /srv/hd-tablet-care/repo
```

**成功**：安裝時「執行：」那一行是 `/usr/bin/python3` 開頭；三輪都是 `成功`。

**在這裡決定要不要做 B 段**：A 段都過、還有 1.5 小時以上、學長說可以，三個都成立就往下。有一個不成立就停掉排程，跳到 LX-17：

```
sudo systemctl disable --now hd-hospital-fetch.timer
```

## 3. B 段：切換

### LX-13 停舊主機（只停，不刪）

**做什麼**：在**舊主機**開 PowerShell：

```
$root = "C:\hd\hd-tablet-care"; cd "$root\repo"
docker compose --env-file "$root\config\.env" stop
cd C:\API_Fetch\hd-hospital-fetch
powershell -ExecutionPolicy Bypass -File .\uninstall-task.ps1
```

**成功**：每個容器印 `Stopped`；`已移除工作 hd-hospital-fetch（腳本、設定、留底檔、狀態檔都沒動）`；護理站連不到 `http://<舊 IP>:18080`。

### LX-14 新主機開讀檔

**做什麼**：

```
bash deploy/linux/hospital-files.sh on /srv/hd-hospital-fetch/IDH_interface
```

**成功**：`模擬標記檔：沒有`、`唯讀：是`，最後 `✓ 讀檔開了`。

### LX-15 護理端看資料

**做什麼**：護理站電腦，「系統管理」→「院方資料同步」卡，等 6 分鐘。

**成功**：

1. 每 3 分鐘多一列、都是「成功」；沒有「目前接的是模擬院方 API」那一行
1. 隨便對三位正在洗的病人：床號、開始時間跟 IDH 網頁上一樣

對不上就先關掉讀檔：`bash deploy/linux/hospital-files.sh off`，記下是哪裡不一樣。

### LX-16 平板 `TB-00`

**做什麼**：

1. 平板：解除螢幕固定，把舊的「透析照護平板」解除安裝（不要原廠重設）
1. 照《[平板與外殼 App（第 2 份）](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-tablet-2/index.md)》Y-09～Y-13：註冊、從 `http://<新 IP>:18081/shell/` 下載、核對 SHA-256、安裝、掃 QR code、開啟「顯示於上方」、釘選
1. **平板**重新開機一次（不是主機），解鎖後等約一分鐘，App 自己出來，按「確定」釘選

**成功**：護理端「新增裝置」那台是「固定中」、外殼版本 `0.4.1` 正常。

## 4. 收尾

### LX-17 核對同機程式，離開

**做什麼**：新主機：

```
bash deploy/linux/neighbors.sh check
bash deploy/linux/status.sh
```

1. 看 Chrome 的 IDH 網頁還開著，請學長看一眼是不是正常
1. 主機上**只關自己開的**那一個終端機視窗與 Firefox。不登出、不關 Chrome 與 VS Code
1. 護理站電腦：登出護理端，刪掉下載的憑證檔
1. 做了 B 段：告訴學長與 APP 組，留底換到新主機的 `/srv/hd-hospital-fetch/IDH_interface`

**成功**：`一個都沒少、都沒有重新啟動過`、`✓ 沒有看到問題`，學長說 IDH 正常。回來照《[詳細版](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/visit-7-linux-detail/index.md)》第 5 節。

## 版本歷程

| 定版 | 日期 | 異動 |
| ---- | ---- | ---- |
|      |      |      |

[← 回部署手冊目錄](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/index.md)
