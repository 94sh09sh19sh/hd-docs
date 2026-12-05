# 實作規格書 4.50 迭代 50：測試、工具與結構（全專案稽核 G8）

上層文件：《[實作規格書](../../implementation-spec.md)》第 4 章

## 摘要

- 來源：1205 使用者指示照《[全專案稽核與修正規劃](../../../notes/project-audit.md)》第 4 節「G 批明細」排迭代，G8（測試、工具與結構）編成迭代 50，在獨立 clone 做；三個子代理分包（文件工具把關、驗收假通過與單元測試、競態與越權），主對話做結構那幾則
- 4.50（1205 規劃、完成）：TEST-02、03、07、08、09～15、O3、O4、O5，ARCH-09，以及 TEST-04、ARCH-03、ARCH-05、ARCH-08、ARCH-10、TEST-01 剩下的；`verify:iteration4` 第 8 步重測不成立
- 回歸：GitHub Actions 跑 `npm run gate`（靜態那一半）；`npm run test:unit`（`packages/shared` 80 項 `node:test`）接進 gate；驗收的假通過寫法清掉、稽核斷言綁本次資料
- 新驗收找到五個產品問題（K1～K5：登入暫停、改密碼、綁定到期），同一個迭代修好
- 結構：壞掉的 JSON 本文回中文並帶識別碼、護理端輸入框與顯示照伺服器時區、遊戲補送收成一支、專案 repo 的說明縮成開發入口、根目錄 `.mjs` 有型別檢查入口（還沒接進 gate）
- 文件工具：敏感資料掃描擴大、截圖人工看過才准上站、`docs:sync`／`docs:freeze` 推前把關、閱讀統計收集端限量；細節只寫私人紀錄
- 沒有新路由、沒有遷移、`packages/shared` 原始碼沒動（只加測試）；**閱讀統計收集端要使用者在 Apps Script 重新部署**
- **沒做**：ARCH-07 剩下的 266 個後端專用值；TEST-01 剩下改成「碰到才換」的持續做法
- **待決定**：lint、HackMD 退役、收集端簽章欄位、既有 102 張截圖逐張重看、Playwright、`metric-calc` 單元測試、`39:api` 變異時中止、`GET /baselines` 一般護理師讀得到

## 4.50 迭代 50：測試、工具與結構（1205 新增，1205 完成）

> 來源：1205 使用者指示照稽核母文件第 4 節排迭代，G8 是「測試、工具與結構」。各則動手前照稽核完整版（`notes/project-audit-arch-*-detail.md` 同編號那一則）的「驗證方式」重現，全部成立，只有 `verify:iteration4` 第 8 步重測不成立。文件工具三則（TEST-09～11）牽涉公開鏡像，公開文件只寫主題與結論，細節在私人 repo 的 `deploy/records/1201-project-audit/TEST.md`。

**範圍與做法（驗收品質，稽核之六第 6 批）**：

| # | 編號 | 主題 | 做法 |
|---|---|---|---|
| 1 | TEST-03 | 會讓驗收假通過的寫法 | 12 處恆真斷言：準備成功的改記 note，其餘改成真的斷言；`verify-iteration39.ts` 三處「條件成立才斷言」改成前置條件不成立時那一項照樣記失敗；47 支靜態驗收約 140 處截取原始碼片段改走 `mustMatch`／`mustSlice`（截不到就失敗，不再截成空字串讓否定斷言恆成立）；`verify:iteration11` 沒加 `--live` 的兩項改記略過、總結另列「沒有驗，不算通過」。後端 harness 加 note 計數與 skip |
| 2 | TEST-08 | 稽核斷言綁本次資料 | harness 加 `auditFor()`：至少要一個綁本次資料的條件（targetId、病人、操作者、平板、說明字句、本次之後），否則丟例外；acceptance、2、3、7、9、15、48 改用它。破壞測試：拿掉「重複綁定遭阻擋」的稽核寫入，acceptance 失敗在那一項 |
| 3 | TEST-02 | 靜態比對改驗行為 | 代表性改寫 `verify:iteration39`、`24`：API 驗收已實際驗過的字句比對刪掉，改印「由哪支驗」；架構規則與畫面照留。變異 `if (false) await this.autoDraft(...)`：舊靜態腳本照樣通過、`39:api` 抓到。其餘靜態腳本不逐支改 |
| 4 | TEST-O3 | shared 純函式單元測試 | `packages/shared/test/` 6 支、80 項 `node:test`（求助分流與倒數、當地日期、規則與常模、績效與勞動條件、四款遊戲、假名化）；`npm run test:unit` 先查 shared dist 是否過期再跑，約 0.6 秒，**接進 `npm run gate`**。原腳本裡的同段落先不刪 |
| 5 | TEST-07、TEST-O4 | 競態與越權 | 新驗收 `verify-iteration50-hardening.ts`：同時重複登入、改密碼的各種退回與舊登入階段作廢、同時連錯；從模組容器讀出全部 259 條路由，以未登入、平板金鑰、一般護理師、醫院管理層、須先改密碼五種身分逐條呼叫，對照腳本裡明列的允許表（公開 5 條、一般護理師依權限、不掛權限的 28 條逐條列依據）。`verify-iteration50-races.ts`：同一識別碼同時送 8 次、5 人同時接手、離線補送順序與晚到重送、別台平板越權、同病人同時多台綁定、同平板同時兩位病人、到期掃描與解除同時；院方本文壞掉五種與清單夾雜壞列（行程內假院方伺服器）。破壞測試：拿掉求助冪等判斷，新驗收 5 項失敗 |

**驗收找到並修好的產品問題（K1～K5，commit `4708dde`）**：

| # | 主題 | 修法 |
|---|---|---|
| K1 | 同時送出的錯誤密碼沒有全部算進登入暫停 | 暫停中的失敗不重新計數，比對密碼之後再確認一次暫停狀態；細節在私人紀錄 |
| K2 | 護理端改密碼打錯「目前密碼」被整頁踢回登入 | 護理端把 `change-password` 的 401 當成帳密錯誤，留在原頁顯示訊息（首次強制改密碼也一樣） |
| K3 | 兩處同時改密碼都回成功 | 寫入改成條件式（`updatePasswordIfUnchanged`），後到的那一次失敗 |
| K4 | 資料級別守衛擋下時不寫「存取被拒」稽核 | 補寫，與權限守衛同一套節流 |
| K5 | 綁定到期、掃描還沒跑到時同療程配新平板，掃描舊綁定會把療程結束 | 釋放綁定時療程還有其他有效綁定就不結束 |

hardening、races 裡對應的「已知問題」改成一般斷言。

**範圍與做法（文件工具，稽核之六第 7、9 批）**：

| # | 編號 | 主題 | 做法 |
|---|---|---|---|
| 6 | TEST-09 | 敏感資料掃描的涵蓋範圍 | 公開文件的敏感資料掃描擴大到所有文字檔與更多樣式，二進位檔不准上站；截圖改成人工看過登記才准上站（`scripts/docs-images-reviewed.txt`，既有 102 張一次登記為基準、沒有逐張重看）；`docs:sync` 推送前對即將推出去的差異再掃一次；誤判逐條寫進放行檔 `scripts/docs-sensitive-allow.txt`。現有文件在新規則下真的命中 0 筆、誤判 3 筆已放行 |
| 7 | TEST-10、TEST-15 | 舊 HackMD 路徑 | 保留期間也走同一套敏感資料掃描，產物過期不送，更新筆記不再改動權限；腳本說明與提示改成實際的指令名稱（`docs:hackmd`、`docs:hackmd:push`、`docs:hackmd:freeze`）。是否退役待決定 |
| 8 | TEST-11、TEST-O5 | 閱讀統計收集端 | 收集端排隊寫入、每個裝置每日上限、資料表滿了自動封存；產生端只取最近九週並改掉大量資料會崩潰的寫法。**收集端要使用者在 Apps Script 重新部署才生效**（網址不變；之前產生端照常算得出來） |
| 9 | TEST-12 | `docs:sync` | 推送前確認鏡像的來源網址、清掉鏡像 clone 裡的殘留檔、只加入同步範圍內的檔；`docs/` 有未 commit 的變更時提示（不擋，docs 改完自動推是使用者定的） |
| 10 | TEST-13 | `docs:freeze` | 以遠端的 tag 判斷凍結版是否已建立，上次推失敗的自動重推；一次多週、比最新凍結版還早的週次、文件還沒 sync 就凍結，都中止並說明；打 tag 前印出 HEAD |
| 11 | TEST-14 | 資產產生腳本 | 圖示、相簿圖卡、詞庫資料、跑馬燈草稿的產生腳本先全部產生、驗證完才寫檔（臨時檔換名），中途失敗不留半套；跑馬燈草稿多 `--merge`（只合併不覆寫），不帶也保留這次沒生成成功的主題。可重現性兩項（png 壓縮位元組、字型子集套件版本）評估後不做 |

**範圍與做法（結構與回歸地基，迭代 43、46 剩下）**：

| # | 編號 | 主題 | 做法 |
|---|---|---|---|
| 12 | TEST-04 剩下 | CI | `.github/workflows/gate.yml`：push 到 master、PR 與手動觸發；只改文件、私人紀錄、文件站的不跑；同分支新的一次取消舊的；Linux 容器（Node 24、台北時區）跑 `npm run gate`，失敗時留 verify-all 記錄檔 3 天。API 層與 Docker 層照舊在開發機跑。第一次在容器跑紅 3 支（兩支缺 fontTools、一支要舊 commit）：verify-all 加「fonttools」「git-history」兩種前提、`verify:iteration42` 改叫 `python3` 且沒輸出不崩潰、CI 取完整歷史；之後通過 67、略過 2、失敗 0，GitHub 上第一次執行成功（約 4 分半） |
| 13 | ARCH-03 剩下 | 壞掉的 JSON 本文回中文 | 三個本文解析器包一層，解析失敗回中文 400「送出的內容格式不正確，請檢查後再試」（太大是 413「送出的內容太大，無法處理」）並帶識別碼；請求識別碼中介層改在最前面掛，本文解析失敗的請求也有 `X-Request-Id` 與一行存取日誌（AppModule 那層看到已有識別碼就不重記）；路徑參數解碼失敗（如 `%FF`）也回同一句中文 |
| 14 | ARCH-08 剩下 | 護理端輸入框與顯示的時區 | 重現：13 處 `datetime-local` 的預設值與送出用瀏覽器時區、13 處 `toLocale*String` 沒帶時區，護理站電腦設成 UTC 時台北 01:30 送出變 UTC 01:30（差 8 小時）。`server-time-zone.ts` 加 `localInputValue`、`instantOfLocalInput`、`formatServerDateTime／Time／Date`，元件、輪播、臨床數值、護理紀錄、兩張語音同意卡、績效、班表、總覽螢幕、成效基準、趨勢圖改用；排班異動送出可帶「輸入框的當地時間」 |
| 15 | ARCH-05 剩下 | 換人時遊戲補送 | 新檔 `apps/patient-pwa/src/game-flush.ts`：一張表列四款遊戲，`flushAllGameEvents`（輪詢）與 `flushThenClearAllGames`（換人：先補送、最後清佇列，一款丟例外不擋其他款）；`App.tsx` 兩處各剩一行，第五款只改那張表 |
| 16 | ARCH-09 | 開發入口說明 | 專案 repo 首頁的說明檔 74 KB → 約 100 行的開發入口（見專案 repo）；後端模組表 42 列由 `verify:iteration50` 對照 `modules` 資料夾與 `app.module.ts` 的匯入；迭代 3 腳本的人工驗收改指向測試手冊。lint 沒做（待決定） |
| 17 | ARCH-10 剩下 | 根目錄 `.mjs` 型別檢查 | `tsconfig.scripts.json`（allowJs＋checkJs、strict 關，涵蓋 `scripts/`、`apps/api/scripts/` 的 `.mjs` 與 shared 單元測試），入口 `npm run typecheck:scripts`；開始時 121 個錯，正式環境用的（資料取出、資料庫更新、Hb 去識別）、文件工具、相簿圖卡、閱讀統計補 JSDoc 型別後剩 23 個，都在沒改到的舊 `verify-*.mjs`。**還沒接進 `npm run typecheck`**（清完才接，`verify:iteration50` 第 2 步記 note） |
| 18 | `verify:iteration4` 第 8 步 | 全新環境單跑紅 | 全新臨時環境單跑 3 次全部通過，「預填文字照病人自述原樣組出」沒再紅；推測迭代 46 代號對照快取改寫（AI-O1）時順手修掉，不再列為已知問題 |

**沒做**：

| 題 | 理由 |
|---|---|
| ARCH-07 剩下的 26 檔 266 個後端專用值搬 `@hd/shared/server` | 量大、低嚴重度；其中 114 個被 shared 內部函式用到，要連同函式逐一判斷。另排 |
| TEST-01 剩下（舊腳本全面改用共用函式庫） | 改成持續做法：碰到哪一支舊腳本才換成 harness，不另排一次全面改寫 |
| 其餘靜態驗收逐支改驗行為（TEST-02） | 不可能全改；新迭代照 39、24 的做法，API 驗收已驗的行為不再在靜態腳本比字句 |

**待決定**：

| 題 | 現在的做法 |
|---|---|
| lint（ARCH-09 後半） | 沒裝 ESLint；要新增 eslint、typescript-eslint、eslint-plugin-react-hooks 等開發相依，`no-floating-promises` 還要型別資訊、跑得慢 |
| HackMD 是否退役 | 腳本保留並補上把關；退役就刪三支腳本、三條指令與 `docs/hackmd-map.json` |
| 閱讀統計收集端要不要加簽章欄位 | 沒加（網站看得到，只擋得住掃描機器人）；現在靠上限與封存 |
| 既有 102 張截圖要不要逐張重看 | 一次登記為基準，之後新增的每張要人看過才登記 |
| Playwright 前端冒煙測試（TEST-07 第 5 點） | 沒加：要新增相依與數百 MB 的瀏覽器下載，CI 與院內離線環境都要處理；替代做法是畫面邏輯抽成共用純函式後用 `node:test` 測 |
| `metric-calc.ts` 的單元測試 | 是純函式但不在 `packages/shared`，`node:test` 讀不到 TS；要測得先搬到 shared，或讀 `apps/api/dist` 並另加過期檢查 |
| `verify:iteration39:api` 遇到變異時中止 | 變異下因 `latestJob` 是 null 而中止（結束碼照樣 1），沒改成逐項失敗 |
| `GET /baselines`、`/baselines/overview` 一般護理師讀得到 | 不掛權限，一般護理師讀得到成效基準量測值；`permissions.ts` 註解說績效屬護理長以上，待使用者確認是不是刻意 |

**驗收**：

| 指令 | 層 | 內容 |
|---|---|---|
| `npm run test:unit` | 靜態（gate） | shared 純函式 80 項 |
| `npm run verify:iteration50` | 靜態 | CI 設定與 verify-all 前提、`.mjs` 型別檢查入口、開發入口的模組表、護理端時區（台北／UTC／美西三個子行程結果相同、288 點來回、舊寫法對照差 8 小時、護理端沒有瀏覽器時區寫法）、`game-flush.ts` 直接跑 |
| `npm run verify:iteration50-docs` | 靜態 | 文件工具把關 115 項：掃描樣式與不誤判、放行、圖檔登記、HackMD 防線、收集端（vm 裡跑假的試算表服務）、`docs:sync`／`docs:freeze`（本機假遠端）、資產腳本；約 22 秒 |
| `npm run verify:iteration50:api` | API（self） | 三支依序：A（本文解析失敗 6 種：中文、識別碼一致、日誌一行，21 項）、hardening（登入與越權表）、races（求助與綁定競態、院方壞資料）；都在行程內自己起後端 |
| `npm run typecheck:scripts` | 手動 | `.mjs` 型別檢查；目前 23 個錯，不在 gate |

**驗收現況（1205）**：在 `4708dde` 跑完整 `npm run verify:all -- --api`：通過 55、失敗 3。`47:api` 是迭代 52 讓護理端 `api.ts` 多讀 `VITE_API_SAME_ORIGIN`、47-N 載入時中止，`3c09b4d` 修好、重跑通過；`32:api`（乾淨 clone 沒有 `.env`、缺 `DATABASE_URL`）與 `verify:iteration10`（要先建病人端產物）是環境前提，與本迭代無關。`npm run gate`（`e6c0567`，含 `test:unit` 6 支 80 項）：通過 69、略過 2（37 缺 AI 閘道相依、40 是組合）、失敗 0，Windows 218 秒。最終完整 `verify:all -- --api`（`e6c0567`，23:05 起跑）：通過 52、略過 1（25:api 時段）、失敗 5，全是環境或時段——15、16、24:api 在台北 23～24 點腳本自己拒跑（同日下午那輪都過），另兩支同上是環境前提。`verify:iteration50:api` 單跑三支通過；GitHub 上 gate 第一次執行成功。沒跑：分冊 bj 系列的人工項。

**腳本改動**：TEST-03、TEST-08、TEST-02 改寫的既有驗收、遊戲補送的七支逐字比對、護理端時區的 47-A、迭代 52 造成的 47-N 與 51-U、`verify:iteration42`、verify-all，見《[既有驗收腳本的刻意改動紀錄](../../implementation-spec-script-changes.md)》第四十九次。

**排在哪裡**：在獨立 clone 做，與迭代 51、52 不相依，跟迭代 47～52 同一個 tag 進院；院內看得到的只有護理端時間顯示照伺服器時區（院內電腦本來就是台北時區，畫面不變）與壞請求的錯誤訊息變中文。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
