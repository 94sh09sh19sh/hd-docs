# 迭代 50 手動測試 — 測試、工具與結構

> 《[完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)》的分冊之一，對應《實作規格書》4.50（全專案稽核 G8）。共用的環境準備、啟動與疑難排解都在主手冊，這一冊只寫迭代 50 的部分。這個迭代大多是驗收與工具本身，主要靠自動化；人工這一冊看 CI、單元測試與型別檢查入口、壞請求回中文、護理端時間照伺服器時區、換人時遊戲補送、文件工具的把關。

## 摘要

這一冊驗六件事（項次 `bj1`～`bj15`，自動化另跑 `npm run test:unit`、`npm run verify:iteration50`、`npm run verify:iteration50-docs` 與 `npm run verify:iteration50:api`）：

- 自動化：單元測試一支、靜態兩支、API 一支（三支依序，行程內起後端）
- CI 與型別檢查入口：GitHub 上跑 gate、`typecheck:scripts`
- 壞掉的 JSON 本文回中文並帶識別碼
- 護理端輸入框與顯示照伺服器時區，與護理站電腦的時區無關
- 換人時四款遊戲先補送再清
- 文件工具：截圖登記、未 commit 提示、閱讀統計收集端重新部署

| 標記          | 意思                                        |
| ------------- | ------------------------------------------- |
| 🛠 **開發機**  | 主手冊 §01 走完；PowerShell，在 repo 根目錄 |
| 🐙 **GitHub** | 能看私人 repo 的 Actions 分頁               |
| 🖥 **護理端**  | 視窗 1366×768                               |
| 📱 **病人端** | 平板或開發機瀏覽器 1280×800                 |

## 這一冊有什麼

| 節    | 內容                   | 在哪裡做 | 對應                                |
| ----- | ---------------------- | -------- | ----------------------------------- |
| §50.1 | 自動化驗收             | 🛠        | 4.50 全部                           |
| §50.2 | CI 與型別檢查入口      | 🐙 🛠     | TEST-04 剩下、ARCH-10 剩下、TEST-O3 |
| §50.3 | 壞掉的 JSON 本文       | 🛠        | ARCH-03 剩下                        |
| §50.4 | 護理端時間照伺服器時區 | 🖥        | ARCH-08 剩下                        |
| §50.5 | 換人時遊戲補送         | 📱 🖥     | ARCH-05 剩下                        |
| §50.6 | 文件工具               | 🛠        | TEST-09、TEST-11、TEST-12           |

**前置**：主手冊 §01 走完；這一版沒有遷移、沒有新路由。這一冊還沒有人工實測，第一次走的人照實記結果。

______________________________________________________________________

## §50.1 自動化驗收

- `bj1` **［開發機］** 🛠 `npm run gate`。 → 型別檢查、`test:unit`、全部靜態驗收跑完，總表失敗 0（略過的只有缺環境前提的那幾支，總表另列）。
- `bj2` **［開發機］** 🛠 `npm run test:unit`。 → 約 1 秒，印「通過 80 項」，結束碼 0；shared 原始碼比 dist 新時先停下來，要先 `npm run build -w @hd/shared`。
- `bj3` **［開發機］** 🛠 `npm run verify:iteration50`。 → CI 設定、`.mjs` 型別檢查入口、開發入口的模組表、護理端時區（三種電腦時區子行程結果相同）、遊戲補送各項全過；「還沒接進 npm run typecheck」那一行是 note，不算失敗。
- `bj4` **［開發機］** 🛠 `npm run verify:iteration50-docs`（要 git 與 `apps/api` 的 ts-node，不連網、不碰公開鏡像）。 → 115 項全過，約 20 秒；臨時目錄跑完自己刪掉。
- `bj5` **［開發機］** 🛠 `npm run verify:all -- --api --only verify:iteration50:api`（自己起臨時後端，不碰 `hd-dev.db`）。 → 三支依序全部通過：本文解析失敗回中文與識別碼、登入與越權表（259 條路由、五種身分）、求助與綁定競態與院方壞資料；沒有「已知問題」行。

## §50.2 CI 與型別檢查入口

- `bj6` **［GitHub］** 🐙 私人 repo 的 Actions →「gate（靜態）」。 → 最近一次 push 到 master 的程式變更有一筆執行、結果成功、約 4～5 分鐘；只改 `docs/` 的 push 沒有觸發。手動「Run workflow」也跑得起來。
- `bj7` **［開發機］** 🛠 `npm run typecheck:scripts`。 → 跑得完並列出剩下的型別錯（目前 23 個，都在舊的 `verify-*.mjs`）；`apps/api/scripts/data-export.mjs`、`db-update.mjs` 沒有出現在錯誤清單。這一支還沒接進 gate，紅不擋收工。

## §50.3 壞掉的 JSON 本文

- `bj8` **［開發機］** 🛠 起後端後 `curl.exe -si -X POST http://localhost:3000/api/auth/login -H "Content-Type: application/json" --data-raw "{bad"`。 → HTTP 400，本文訊息「送出的內容格式不正確，請檢查後再試」，本文的 `requestId` 與回應標頭 `X-Request-Id` 相同；後端視窗為這個請求只印一行存取日誌。
- `bj9` **［開發機］** 🛠 `curl.exe -si http://localhost:3000/api/patients/%FF`。 → 同一句中文、帶識別碼，不再是英文的「Failed to decode param」。

## §50.4 護理端時間照伺服器時區

前置：後端照常用台北時區。

- `bj10` **［護理端］** 🖥 Windows 的「日期和時間」把時區暫改成 UTC（或 F12 → Sensors 選 London），重新整理護理端。 → 有日期時間輸入框的頁面（例如護理紀錄、臨床數值、輪播排程）預設值是台北的現在時間，不是 UTC；列表與詳細頁顯示的時間也是台北時間。
- `bj11` **［護理端］** 🖥 同上，在輸入框填台北的某個時間送出，再把電腦時區改回台北重新整理。 → 那一筆顯示的就是剛才填的時間，沒有差 8 小時。做完把時區改回來。

## §50.5 換人時遊戲補送

- `bj12` **［病人端］** 📱 🖥 綁定一位病人，拔網路（或開發人員工具設 Offline）後在兩款遊戲各走幾步；接上網路之前，護理端把這台平板換成另一位病人；接上網路等一輪輪詢。 → 前一位病人的遊戲進度補送到前一位病人名下（護理端看得到），新病人那邊是乾淨的，平板上沒有留下前一位的佇列。

## §50.6 文件工具

- `bj13` **［開發機］** 🛠 在 `docs/` 底下暫放一張新截圖，`npm run docs:check`。 → 敏感資料那一項擋下，說這張圖還沒登記；`node scripts/docs-tool.mjs images` 列出它。刪掉那張圖（或真要上站時人看過再 `node scripts/docs-tool.mjs images --approve <路徑>`）後通過。
- `bj14` **［開發機］** 🛠 隨便改一份 `docs/` 的檔先不 commit，`npm run docs:sync -- --dry-run`。 → 提示 `docs/` 有未 commit 的變更並列出檔名；乾跑不推任何東西。做完把改動還原。
- `bj15` **［開發機］** 🛠 使用者在 Apps Script 重新部署收集端（部署 → 管理部署作業 → 編輯 → 新版本，網址不變）之後跑 `npm run docs:readership`。 → 照常產生閱讀統計頁；重新部署之前跑也算得出來（收集端舊版會回全部資料）。

## 版本歷程

| 定版 | 日期 | 異動 |
| ---- | ---- | ---- |
|      |      |      |

[← 回完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)
