# 全專案稽核與修正規劃

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

來源：1201 使用者指示「檢查整個專案有沒有 BUG 或漏洞，以及架構、效能可以最佳化的地方；先不要改程式，檢查完寫成規劃修正文件」。這一系列是檢查結果與建議的修正順序，**不是需求文件**；哪些要做、排進哪個迭代由使用者決定，決定之後才寫進實作規格書

子文件：六份主文件（簡要）各帶兩份完整版，清單在第 8 節

______________________________________________________________________

## 摘要

- 十二個子代理把全專案唯讀檢查一遍（後端 40 個模組、兩個前端、`packages/shared`、兩個閘道、部署與腳本），共 193 則（重大 3、高 18、中 98、低 74），另有最佳化機會 53 則；這一輪沒有改任何程式
- 重大 3 則：臨床數值草稿列不綁病人，換病人後送出會把理想體重寫進另一位病人（NADMIN-03）；求助寫進資料庫後推播失敗就不補送（CARE-02）；一直沒人接手或沒有護理端在線時伺服器不偵測，平板仍顯示已通知護理站（CARE-10，其中逾時升級是清冊 Q-19 尚未答覆的題目）
- 高集中在三類：病人端求助與問卷的失敗路徑（PAT-01、PAT-03、PAT-04）、護理端換病人與求助提示（NCORE-01、NCORE-02、NCORE-04、CARE-01）、帳號與傳輸安全（之二）；另有 AI 初稿沒有綁定預填（AI-02）與取出指令一則（HOSP-01）
- 所有重大與高都另派子代理獨立查證，預設它是錯的去找反證：28 則裡成立 22、部分成立 6、不成立 0；嚴重度上修 2 則（NADMIN-03、CARE-02 升為重大）、下修 6 則
- 結構面是健康的：248 條路由沒有漏掛守衛、沒有查到平板讀得到別床病人資料的一般路徑、SQLite 設定與 38 份遷移零漂移、四款遊戲與績效指標的核心計算正確、40 個模組沒有環狀相依
- 建議分六批做（第 4 節）：先修會把資料寫到錯的病人與求助送達的，再修升級腳本，接著是回歸的地基、安全、資料正確性、效能；1205 A～F 做成迭代 40～46 後，沒做完與沒排到的 141 則收成 G 批（八個子批，其中兩個要先決定）
- 類別含「漏洞」或內容牽涉安全細節的 44 則，在公開文件只列主題、嚴重度與工作量；現況、觸發情境與修法在私人 repo 的 `deploy/records/1201-project-audit/`（敏感資料雙軌）
- 限制：全部是讀程式的推論，沒有啟動伺服器、沒有跑驗收腳本、沒有實測負載；中與低沒有獨立查證；沒有比對院內現行版本與 master 的差異

## 1. 怎麼查的

| 項     | 內容                                                                                                                                                                                                                   |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 範圍   | `apps/api`、`apps/nurse-pwa`、`apps/patient-pwa`、`packages/shared`、`services/` 兩個 Python 閘道與外殼建置、`scripts/`、Docker 與部署設定、文件工具；以 2026-12-01 的 master 為準                                     |
| 分工   | 切成十二包，一包一個子代理：臨床即時流程、病人端、認證授權、部署、護理端核心、護理端管理頁、資料層、院方介接、AI 與語音、績效與遊戲化、架構、驗收腳本                                                                  |
| 規則   | 唯讀：不改程式、不啟動伺服器、不跑驗收腳本、不讀 `.env`；只報說得出具體失敗情境的問題；刻意的設計先查規格編號，已列在清冊的不算新發現                                                                                  |
| 嚴重度 | 重大：可能造成病人安全事件、真實病人資料外洩、未經授權取得權限、資料永久毀損。高：一般使用情境就會發生的錯誤，或條件特殊但後果嚴重的漏洞。中：邊界條件、看得見的效能問題、拖慢開發的架構問題。低：小瑕疵與順手的最佳化 |
| 工作量 | 小：半天內。中：1～2 天。大：3 天以上                                                                                                                                                                                  |
| 查證   | 重大與高全部交給另外四個子代理複核：自己順著呼叫路徑重讀程式、找上游有沒有擋掉、是不是刻意設計，再重新定級。查證欄寫「—」的是沒有複核過的                                                                              |

## 2. 數量

| 包                                  | 完整版                                                                                                        | 重大  | 高     | 中     | 低     | 小計    | 最佳化機會 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----- | ------ | ------ | ------ | ------- | ---------- |
| `CARE` 臨床即時流程                 | [之一之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care-realtime-detail/index.md)   | 2     | 1      | 9      | 4      | 16      | 5          |
| `PAT` 病人端平板與外殼              | [之一之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care-tablet-detail/index.md)     | 0     | 3      | 10     | 7      | 20      | 4          |
| `SEC` 認證、授權與安全面            | [之二之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security-auth-detail/index.md)   | 0     | 3      | 8      | 6      | 17      | 3          |
| `DEPLOY` 部署、容器、設定與供應鏈   | [之二之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security-deploy-detail/index.md) | 0     | 2      | 9      | 5      | 16      | 3          |
| `NCORE` 護理端核心                  | [之三之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse-core-detail/index.md)      | 0     | 4      | 8      | 6      | 18      | 6          |
| `NADMIN` 護理端管理與報表頁         | [之三之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse-admin-detail/index.md)     | 1     | 2      | 7      | 7      | 17      | 3          |
| `DATA` 資料層與遷移                 | [之四之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data-layer-detail/index.md)      | 0     | 0      | 6      | 6      | 12      | 6          |
| `HOSP` 院方資料介接與研究資料取出   | [之四之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data-hospital-detail/index.md)   | 0     | 1      | 11     | 8      | 20      | 5          |
| `AI` AI 生成內容、護理紀錄與語音    | [之五之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features-ai-detail/index.md)     | 0     | 2      | 7      | 7      | 16      | 4          |
| `GAME` 績效指標與遊戲化             | [之五之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features-game-detail/index.md)   | 0     | 0      | 7      | 7      | 14      | 3          |
| `ARCH` 架構與跨切面效能             | [之六之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-structure-detail/index.md)  | 0     | 0      | 5      | 5      | 10      | 6          |
| `TEST` 驗收腳本、測試架構與工具腳本 | [之六之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-testing-detail/index.md)    | 0     | 0      | 11     | 6      | 17      | 5          |
| **合計**                            |                                                                                                               | **3** | **18** | **98** | **74** | **193** | **53**     |

查證後撤回的不計入；同一件事被兩包各報一次的各算一則，對照在第 5 節。

## 3. 重大與高

| 編號      | 嚴重度 | 類別 | 工作量 | 查證     | 一句話                                                                                     | 主文件                                                                                      |
| --------- | ------ | ---- | ------ | -------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| CARE-02   | 重大   | BUG  | 小     | 成立     | 求助建立後推播失敗不補送，重送也不再推                                                     | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| CARE-10   | 重大   | 架構 | 中～大 | 部分成立 | 沒有任何護理端在線、或一直沒人接手時，伺服器不偵測、不升級，平板照樣顯示「已經通知護理站」 | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| NADMIN-03 | 重大   | BUG  | 小     | 成立     | 臨床數值草稿列不綁病人，切換後送出寫進另一位病人                                           | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| CARE-01   | 高     | BUG  | 小～中 | 成立     | 總覽快取的平板連線狀態只在療程有寫入時重算                                                 | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| PAT-01    | 高     | BUG  | 小     | 成立     | 倒數開關在求助畫面開著時才生效，類別鈕點了沒反應                                           | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| PAT-03    | 高     | BUG  | 中     | 成立     | 問卷遇到 400（題庫改版）或 5xx 被丟掉，畫面卻說「已送出」                                  | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| PAT-04    | 高     | 架構 | 小～中 | 成立     | 沒有錯誤邊界，一個元件拋例外就整台白畫面、求助區消失                                       | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)     |
| SEC-01    | 高     | 漏洞 | 中     | 成立     | 護理端與後端之間的傳輸加密                                                                 | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md) |
| SEC-02    | 高     | 漏洞 | 中     | 成立     | 登入嘗試的次數限制與鎖定                                                                   | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md) |
| SEC-03    | 高     | 漏洞 | 中     | 成立     | 帳號停用、密碼重設與強制登出                                                               | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md) |
| DEPLOY-01 | 高     | 漏洞 | 中     | 成立     | 護理端與後端之間的傳輸加密（與 SEC-01 同一件事）                                           | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md) |
| DEPLOY-04 | 高     | 漏洞 | 小     | 成立     | 正式相依套件的已知弱點更新                                                                 | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md) |
| NCORE-01  | 高     | BUG  | 小～中 | 成立     | 簡易版延後送出的結案／下機會遺失                                                           | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| NCORE-02  | 高     | BUG  | 小     | 部分成立 | 護理記錄頁換病人時記到錯的病人                                                             | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| NCORE-03  | 高     | 漏洞 | 小～中 | 成立     | 多個分頁之間的登入狀態同步                                                                 | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| NCORE-04  | 高     | BUG  | 小     | 成立     | 斷線期間的新求助重連後不跳專業版橫幅                                                       | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| NADMIN-01 | 高     | BUG  | 小     | 成立     | 求助處理選項停用／啟用一定 400，每次 upsert 都清掉小字                                     | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| NADMIN-04 | 高     | 漏洞 | 中     | 成立     | 帳號停用與密碼重設流程（與 SEC-03 同一件事）                                               | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)    |
| HOSP-01   | 高     | 漏洞 | 中     | 成立     | 假名化級取出保留自由文字時的識別欄位處理                                                   | [之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)     |
| AI-01     | 高     | 漏洞 | 小     | 成立     | AI 路徑的院內位址檢查（與 SEC-12、DEPLOY-06 同一件事）                                     | [之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md) |
| AI-02     | 高     | BUG  | 中     | 成立     | 生成期間改過預填，舊的 AI 初稿照樣寫入並可被簽核                                           | [之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md) |

## 4. 建議的修正批次

| 批次 | 目標                                 | 做什麼                                                                                                                                                    | 主要編號                                                                                                     | 工作量                     | 細節                                                                                                                                                                                                                                                                           |
| ---- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A    | 資料不寫到錯的病人、求助一定有人看到 | 臨床數值草稿綁病人、換病人整頁重掛；未接手的計時與提醒、推播失敗補送、總覽快取定時核對；平板的錯誤邊界與求助失敗路徑；AI 初稿綁定預填                     | NADMIN-03、NCORE-02、NADMIN-02、CARE-10、CARE-02、CARE-01、PAT-01、PAT-03、PAT-04、NCORE-04、NCORE-01、AI-02 | 大                         | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)、[之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)、[之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md) |
| B    | 升級與還原不會壞在半路               | 雜湊改串流、遷移前不碰舊表、還原前檢查、正式環境擋破壞性指令、失敗時導向還原備份；相依套件更新                                                            | DATA-01、DATA-03、DATA-06、DEPLOY-02、DEPLOY-03、DEPLOY-04                                                   | 中                         | [之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)、[之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)                                                                                           |
| C    | 之後每一批都有回歸可靠               | 一鍵檢查入口、驗收腳本拒絕連正式環境、DTO 綁 shared 型別、全域例外過濾器與請求日誌                                                                        | ARCH-O4、TEST-04、TEST-06、ARCH-02、ARCH-03                                                                  | 中～大                     | [之六](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)                                                                                                                                                                                        |
| D    | 帳號與傳輸                           | 登入嘗試限制、帳號停用與密碼重設、閒置逾時、分頁之間的登入狀態；傳輸加密；平板金鑰輪替；AI 端點檢查                                                       | SEC-02、SEC-03、SEC-01、NCORE-03、SEC-04、AI-01                                                              | 大                         | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)、[之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)                                                                                          |
| E    | 資料正確性                           | 求助狀態轉換改條件式更新；院方同步的零寫入示警、重複寫入、更正值覆蓋；計分不重複；AI 佇列可靠性；取出指令                                                 | CARE-03、DATA-04、HOSP-02、HOSP-03、HOSP-09、GAME-04、GAME-05、AI-04、HOSP-01                                | 大                         | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md)、[之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)、[之五](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md)  |
| F    | 效能與可維護性                       | 平板改推送為主並節流固定寫入、重查詢搬到唯讀連線、成效儀表板改在資料庫彙總、前端路由分割、離線同步收成一份                                                | ARCH-04、ARCH-01、DATA-02、GAME-01、NCORE-O2、ARCH-05                                                        | 大                         | [之六](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)、[之四](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)                                                                                               |
| G    | 收尾：A～F 沒做完與沒排到的          | 要先決定的傳輸加密、帳號、臨床與制度規則；平板與護理端其餘中低；AI 內容與指標定義；院方資料與資料層；伺服器與容器強化；測試與工具。分八個子批，明細在下面 | 141 則（稽核編號 138、迭代裡記下的 3），其中最佳化 25                                                        | 大（排迭代時拆成 3～5 個） | 各主文件                                                                                                                                                                                                                                                                       |

- A 與 B 建議在下一次院內換版之前做完；C 的一鍵檢查入口可以和 A 同時動工，A 的每一則修完都要補驗收
- D 有兩件事要先和院方確認（第 6 節），確認之前可以先做不必問的：登入嘗試限制、相依套件更新、AI 端點檢查
- 各批裡的中與低，照各主文件「建議修正順序」表併進同一批做，不另外排
- **進度（1202）**：A 做成迭代 40、B 做成迭代 41，同日完成，等院內換版。A 照之一第 1、2 批、之三第 1、2 批、之五第 1 批做了 31 則（CARE-10 只做平板提示，門檻 90 秒待護理長確認；CARE-07 後半待決定），沒做的與理由在實作規格書 4.40；B 做了 DATA-01、03、06、07、08、09、DEPLOY-02、03、04，DEPLOY-05（換 Node 主版號）與 DEPLOY-04 剩下要升主版號的兩則另排，理由在實作規格書 4.41。動手前逐則重現，沒有不成立的。另外 HOSP-07 的「結束體重明顯填錯不下機」併進迭代 42（1202 同日完成，第 6 節第 5 題）。**1204**：C 做成迭代 43，同日完成，照之六第 1、2、4、5 批做了 14 則（含最佳化 5 則），順手修 NADMIN-01 的 DTO 部分；之後每批收尾先跑 `npm run gate`，API 驗收用 `npm run verify:all -- --api`。沒做的（根目錄 `.mjs` 型別檢查、CI、壞掉的 JSON 本文）與理由在實作規格書 4.43。D 做成迭代 44，同日實作：照之二第 3、5、6 批與之三的 NCORE-03、NCORE-11、NADMIN-05 做了 16 則（SEC-16、SEC-O3 只做一部分），動手前逐則重現全部成立；第 6 節第 2 題（傳輸加密）、第 3 題（帳號停用與重設由誰操作）待使用者決定，SEC-01、DEPLOY-01、SEC-15、DEPLOY-13、DEPLOY-10、SEC-03、NADMIN-04 這次不做，理由在實作規格書 4.44。E 做成迭代 45，同日實作：照之一第 3 批的 CARE-03、CARE-14、之四第 2、4、5 批、之五第 2、6 批做了 29 則（含最佳化 2 則；DATA-12 只做一部分），動手前逐則重現全部成立；CARE-04（第 4 題）、CARE-07 後半與 CARE-14、GAME-05、GAME-07 的規則細節待決定，這次不做的與理由在實作規格書 4.45。F 做成迭代 46，1205 實作：照各主文件效能與可維護性的批次（之六第 3、8 批、之三第 7 批、之一第 6 批、之四第 1 批等）做了 34 則（含最佳化 22 則，其中 ARCH-07、GAME-O1、GAME-O3 只做一部分）；動手前逐則重現，沒有不成立的。病人端主包 668.70 → 595.21 kB、護理端 875.18 → 549.31 kB，40 床情境每分鐘請求約 2,670 → 約 420，唯讀連線改 3 條後壓測求助寫入 p95 3087 → 51 毫秒。待決定：NCORE-16 護理端 Service Worker 在院內 http 下不生效（與第 6 節第 2 題傳輸加密同批）、GAME-O1 改讀每日快照數字會不同、GAME-O3 遊戲逐步紀錄留存年限與麻將每桌彙總表、GAME-O2 已結算期間件數凍結；ARCH-07 其餘 26 檔 266 個後端專用值、換人時遊戲補送清單沒收成一支這次不做。理由在實作規格書 4.46

### G 批明細（1205 補列）

來源：迭代 40～46 規格的「沒做的」「待決定」、各主文件「建議修正順序」沒排到的批次、完整版沒有「修正」的各則（A、B 兩批做掉的在完整版沒有標「修正」，以實作規格書 4.40、4.41 為準）。「剩下」是只做了一部分的那一則還沒做的部分，做了什麼看完整版那一則的「修正」。G1、G2 要等決定，其餘不必問就能做。

| 子批 | 主題                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 編號                                                                                                                                                                                                                                                         | 先決條件                                                              | 工作量 |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------ |
| G1   | 傳輸加密與帳號：護理端改加密傳輸、外殼來源與安裝檔、憑證到期警示、護理端離線殼層；帳號停用與重設、登出清即時層、401 統一回登入、共用電腦顯示用帳號。**1205 帳號那一半做成迭代 51**（實作規格書 4.51）：SEC-03（即 NADMIN-04）、NCORE-18、NCORE-O5 剩下做完，NCORE-11 剩下只做顯示用帳號（「以 ○○ 身分簽核」沒做）；待使用者確認：非最高權限只能處理權限不超過自己的帳號。**傳輸加密那一半做成迭代 52**（實作規格書 4.52）：SEC-01（即 DEPLOY-01）、DEPLOY-10、PAT-13（即 DEPLOY-13）、SEC-15（即 PAT-20）、NCORE-16 做完；待決定：HSTS 維持不送、完整 CSP 改強制、外殼 repo 啟用 Gradle 相依驗證；院內換版前護理站電腦要匯入院內 CA                                                                                                                                                  | SEC-01、DEPLOY-01、SEC-15、DEPLOY-13、PAT-13、PAT-20、DEPLOY-10、NCORE-16；SEC-03、NADMIN-04、NCORE-18、NCORE-O5 剩下、NCORE-11 剩下                                                                                                                         | 第 6 節第 2、3 題                                                     | 中～大 |
| G2   | 臨床與制度規則：伺服器端的未接手計時與升級、下機時沒人接手的求助、補改結果後的草稿、重複求助合併與上限、結束體重其餘兩項、適足性時間、換床被擋的標示；計分觀察期與關閉期間、成效改讀快照、已結算件數凍結、遊戲紀錄與床邊原音的留存                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | CARE-10 剩下、CARE-04、CARE-07 剩下、CARE-14 剩下、HOSP-07 剩下、HOSP-10、HOSP-11；GAME-05 剩下、GAME-07 剩下、GAME-O1 剩下、GAME-O2 剩下、GAME-O3 剩下、AI-09、DATA-O5                                                                                      | 清冊 Q-19、Q-05、第 6 節第 1、4～6 題；護理部、醫師、研究端各自的規則 | 中～大 |
| G3   | 平板與求助（之一第 4～7 批）：換病人與換版清乾淨、Service Worker 版本、求助時間用伺服器時鐘；規則門檻與營運參數交叉檢查、類別改組留稽核、壞輸入回 400；錄音重送上限、串流身分重新驗證與寫入上限、開機離線；遊戲序號、小本子重取、主程式分包、佇列讀取、求助清單逐則查詢。**1205 做成迭代 47**（實作規格書 4.47）；不成立：PAT-19 前半、CARE-O2 功能開關那一半；剩下：CARE-05 低高門檻先後（臨床取捨）、CARE-08 護理端確認框與要不要禁止改組、PAT-O3 佇列滿的畫面提示；PAT-O2 字型不做                                                                                                                                                                                                                                                                                                | PAT-06、PAT-11、PAT-16、PAT-19、PAT-12；CARE-05、CARE-13、CARE-08、CARE-15；PAT-07、CARE-11、CARE-O5、PAT-18；PAT-14、PAT-15、PAT-O2、PAT-O3、CARE-O2、CARE-O3、CARE-O4                                                                                      | 無                                                                    | 中～大 |
| G4   | 護理端（之三第 4～6 批）：處理選項新增時清掉小字、行內表單失敗不清空、後寫蓋前寫、空白類別、跑馬燈上下架時間、雙擊重複建立；取消求助、草稿連點、角色下拉加確認；換班申請、稽核查詢防抖、預填重複建立、開關讀取失敗、總覽音效、未簽核修改、參數欄位、趨勢圖橫軸；拆超過千行的管理頁；簡易版佇列顯示送出中。**1205 做成迭代 47**（實作規格書 4.47）；剩下：NADMIN-07 後端版本比對與稽核前後對照、NADMIN-08 小撇步的後端驗證、NADMIN-10 操作者篩選；待決定：NCORE-09 換班接手人的範圍（護理長）                                                                                                                                                                                                                                                                                         | NADMIN-01 剩下（即 CARE-09）、NADMIN-09、NADMIN-07、NADMIN-08、NADMIN-13、NADMIN-14；NCORE-07、NCORE-08、NADMIN-11；NCORE-09、NADMIN-10、NCORE-13、NCORE-14、NCORE-15、NCORE-17、NADMIN-12、NADMIN-17；NADMIN-O2；NCORE-10 剩下                              | 無                                                                    | 中～大 |
| G5   | AI 內容與指標定義（之五第 3～5、7、9 批）：閘道呼叫端驗證、撤回錄音同意立刻停錄、中斷後的時間軸、已核可衛教可撤下、同時核准與同時改版、帶入草稿重複匯入、產出與來源數值比對、適性出題順位；使用率分母、連點成畫時鐘、第一週結案、相簿答案版本；對外報表與其餘低；結算、回覆、小撇步三處先讀後寫；內容文字快取比求助類別早建時臨床組結案不建草稿。**1205 做成迭代 49**（實作規格書 4.49）；不成立：AI-16 快照那一半、4.45 記下的快取問題（迭代 46 已修）；指標數字會變：GAME-02、GAME-12（已核准報表與每日快照不變）；待決定：連點成畫算不算任一款、圖 4 分週依據、數值比對誤丟的放寬、撤回同意前的原音（Q-41）、停用主題的題目；院內換版要補 AI 閘道設定                                                                                                                             | AI-10、AI-06、AI-15、AI-07、AI-12、AI-16、AI-13、AI-05、AI-11；GAME-02、GAME-06、GAME-12、GAME-13；GAME-10、GAME-11、GAME-08、GAME-09、GAME-14；DATA-12 剩下；4.45 記下的快取問題                                                                            | 無（GAME-02、GAME-12 要對照規畫文件的指標定義）                       | 中～大 |
| G6   | 院方資料與資料層（之四第 7、8 批）：匯入時間解析、班表、病歷號正規化、檢驗資料補讀；include 整列護理師、外鍵刪除行為；檢驗月份檔整檔讀入、同步整體逾時、系統帳號雜湊、狀態查詢快取；取出指令假名化的根本做法；超過 26 小時沒有成功備份的提示。**1205 做成迭代 49**（實作規格書 4.49）；只做一部分：DATA-O4（求助、護理紀錄等迭代 47 的檔與 AI 工作還沒換）、HOSP-18 只做程式內能做的、DATA-09 護理端面板改讀伺服器旗標另排；待決定：病歷號前導零（院方）；外鍵遷移重建 5 張表，院內換版前先備份並確認還原得起來                                                                                                                                                                                                                                                                      | HOSP-13、HOSP-14、HOSP-15、HOSP-16；DATA-O4、DATA-O6；HOSP-O1、HOSP-O2、HOSP-O4、HOSP-O5；HOSP-18 剩下、DATA-09 剩下                                                                                                                                         | HOSP-18 要實驗室改做法；改完用院方測試檔重跑同步驗收                  | 中     |
| G7   | 伺服器、容器與設定（之二第 2、7、8 批剩下）：轉送收尾、本文上限、靜態伺服器逾時與安全標頭、連線建立逾時、容器硬化與資源上限、磁碟下限、逐字稿端點開關、被拒絕的存取寫稽核、helmet 設定；版本標記、設定範本對齊與 JWT 強度、時鐘漂移、守門腳本讀合併設定、執行映像瘦身與版本標籤；執行環境主版號與剩下的相依套件；迭代 45、46 的七個新設定值（SQLite 三個、AI 佇列三個、SOP 逾時）沒列進 `docker-compose.yml`，院內改 `.env` 不生效。**1205 做成迭代 48**（實作規格書 4.48；設定值實際漏列 14 個，一起補）；評估後不做：DEPLOY-04 剩下、DEPLOY-O1；剩下：DEPLOY-15 前端提示、SEC-17 完整內容安全政策改強制、容器 CPU 上限與閘道呼叫端驗證；院內要重建映像（部署手冊換版）                                                                                                             | SEC-08、SEC-10、SEC-17、DEPLOY-16、DEPLOY-09、DEPLOY-08、SEC-07、SEC-16 剩下、SEC-O3 剩下；DEPLOY-07、DEPLOY-14、DEPLOY-15、DEPLOY-12、DEPLOY-O1、DEPLOY-O2、DEPLOY-O3；DEPLOY-05、DEPLOY-04 剩下；七個設定值                                                | DEPLOY-05 牽涉院內主機重建映像，要排院內動作                          | 中～大 |
| G8   | 測試、工具與結構（之六第 6、7、9 批與迭代 43、46 剩下）：靜態比對改驗行為、假通過寫法、涵蓋缺口、稽核斷言綁本次資料、單元測試、競態與越權測試；文件工具的把關；README 與 lint、freeze、資產與 HackMD 腳本；CI、根目錄 `.mjs` 型別檢查、舊腳本改用共用函式庫、壞掉的 JSON 本文回中文、shared 其餘 266 個後端專用值、換人時遊戲補送收成一支、護理端輸入框與顯示的時區；`verify:iteration4` 第 8 步全新環境單跑紅（順序相依）。**1205 做成迭代 50**（實作規格書 4.50）：TEST-02、03、07、08、09～15、O3、O4、O5、ARCH-09 與 TEST-04、ARCH-03、ARCH-05、ARCH-08 剩下做完；ARCH-10 剩下有入口、還沒接進 gate；新驗收找到的五個產品問題同時修好；`verify:iteration4` 第 8 步重測不成立。沒做：ARCH-07 剩下（量大、低）；TEST-01 剩下改成碰到才換。待決定：lint、HackMD 退役、Playwright 等 | TEST-02、TEST-03、TEST-07、TEST-08、TEST-O3、TEST-O4；TEST-09、TEST-10、TEST-11、TEST-12、TEST-O5；ARCH-09、TEST-13、TEST-14、TEST-15；TEST-04 剩下、ARCH-10 剩下、TEST-01 剩下、ARCH-03 剩下、ARCH-07 剩下、ARCH-05 剩下、ARCH-08 剩下；`verify:iteration4` | 無                                                                    | 大     |

- 建議順序：G7 的七個設定值最小、影響院內調參，可隨下一個迭代順手做；接著 G3、G4（病人與護理端看得到的錯），再 G5、G6；G8 的 CI 與單元測試可以和任何一批同時動工；G1、G2 等答覆，答了就照第 6 節的建議做
- 牽涉安全細節的（G1、G7 多數與 G8 的文件工具三則）照舊只列主題，修法在私人 repo 的 `deploy/records/1201-project-audit/`
- G 批是清單；**1205** G3、G4 做成迭代 47、G7 做成迭代 48、G5、G6 做成迭代 49、G1 帳號那一半做成迭代 51、傳輸加密那一半做成迭代 52、G8 做成迭代 50，G2 還沒排；排的時候照本節順序拆，動手前一樣照完整版的「驗證方式」逐則重現

## 5. 同一件事被不同包報到的

| 一件事                                 | 編號                                      |
| -------------------------------------- | ----------------------------------------- |
| 護理端與後端的傳輸加密                 | SEC-01、DEPLOY-01                         |
| 帳號停用與密碼重設                     | SEC-03、NADMIN-04                         |
| 平板金鑰的輪替與作廢                   | SEC-04、NADMIN-05                         |
| AI 端點的院內位址檢查                  | AI-01、SEC-12、DEPLOY-06                  |
| 外殼來源釘選與安裝檔下載               | PAT-13、PAT-20、SEC-15、DEPLOY-13         |
| 求助狀態轉換沒有條件式更新             | CARE-03、DATA-04                          |
| 總覽快取只靠寫入點重算                 | CARE-01、CARE-02、NCORE-05                |
| 補送把伺服器錯誤當成拒收、題庫改版拒收 | PAT-02、PAT-03、CARE-06、ARCH-05          |
| 結案選項的 DTO 少一個欄位              | NADMIN-01、CARE-09、ARCH-02               |
| 平板輪詢的請求數與固定寫入             | PAT-O1、SEC-O2、ARCH-04                   |
| 寫入連線上的讀取                       | ARCH-01、DATA-02、DATA-O1、SEC-09、SEC-O1 |
| 沒有一鍵回歸與 CI                      | TEST-04、ARCH-10                          |
| 床邊原音的儲存與留存                   | AI-09、DATA-01、DATA-O5                   |

## 6. 要先決定的事

| 題  | 要決定什麼                                                                                                       | 牽涉編號          | 建議                                                                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 未接手的求助要不要由伺服器計時：多久算沒人接手、提醒誰、平板上顯示什麼（清冊 Q-19 第 5 題，0909 提出、尚未答覆） | CARE-10           | 先做只改病人端的最小一步：未接手超過門檻（例如 60～120 秒，做成營運參數）就改顯示請按床邊呼叫鈴；伺服器端的計時與升級等 Q-19 答覆，門檻問護理長                         |
| 2   | 護理端與後端要不要改成加密傳輸；實作規格書 4.10 的既有決定是護理端不動                                           | SEC-01、DEPLOY-01 | 改；憑證做法沿用平板端現有的，到期警示一起做。**1205 已做成迭代 52**（實作規格書 4.52；HSTS 維持不送等三題待決定）                                                      |
| 3   | 帳號停用與密碼重設由誰操作                                                                                       | SEC-03、NADMIN-04 | 護理長與管理者都可以；重設後強制第一次登入改密碼。**1205 已做成迭代 51**（實作規格書 4.51）                                                                             |
| 4   | 下機或綁定逾時的時候，沒人接手過的求助要不要留著                                                                 | CARE-04           | 留到有人處理，不由系統取消                                                                                                                                              |
| 5   | 結束體重一出現就解除平板，要不要加合理性檢查與復原                                                               | HOSP-07           | 加；合理範圍問醫師。**1202**：結束體重超出可能範圍不算下機，併進迭代 42（實作規格書 4.42，界線清冊 Q-43），同日做完；開始後未滿幾分鐘、與透析前體重差太多這兩項照舊待決 |
| 6   | 適足性的 12 小時限制與院方檢驗值的資料時間衝突，午班晚班算不了                                                   | HOSP-10           | 問醫師限制的原意，再決定放寬或改用採檢日                                                                                                                                |
| 7   | 這一系列哪些排進迭代、照什麼順序                                                                                 | 全部              | 照第 4 節 A～F；A、B 先做。**1205**：A～F 已做成迭代 40～46，剩下的收在 G 批，順序見 G 批明細                                                                           |

床邊原音的留存期限已經是清冊 Q-05，不另列；DATA-01 讓它多了時程壓力（資料庫檔超過 2 GiB 之後更新與還原指令都跑不動，院內開床邊錄音之前要先修）。

## 7. 沒有查的與限制

- 結論都是讀程式推得的：沒有啟動伺服器、沒有跑任何驗收腳本、沒有實測負載；效能的數字是照輪詢間隔與查詢寫法推估的
- 中與低沒有獨立查證，可能有誤報；動手修之前先照完整版的「驗證方式」重現一次
- 沒有比對院內現行版本與 master 的差異；某一則在院內那一版有沒有，要對 tag 另外查
- 沒讀的：`.env`、`deploy/records/` 既有的私人紀錄、外殼 App 的 repo 本身、`schema.prisma` 的說明註解與 38 份遷移的全文（遷移用漂移比對與破壞性語句搜尋代替）；各包沒讀到的檔列在完整版的「涵蓋範圍」
- 行號以 2026-12-01 的 master 為準，程式一改就會位移；找不到時以編號與標題搜尋

## 8. 文件清單

| 主文件（簡要）                                                                                                            | 子文件（完整版）                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [之一：病人安全（臨床即時流程與病人端）](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care/index.md) | [之一之一：臨床即時流程](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care-realtime-detail/index.md)、[之一之二：病人端平板與外殼](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-care-tablet-detail/index.md)                   |
| [之二：安全、權限與部署](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)             | [之二之一：認證、授權與安全面](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security-auth-detail/index.md)、[之二之二：部署、容器、設定與供應鏈](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security-deploy-detail/index.md) |
| [之三：護理端](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse/index.md)                          | [之三之一：護理端核心](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse-core-detail/index.md)、[之三之二：護理端管理與報表頁](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-nurse-admin-detail/index.md)                      |
| [之四：資料層與院方介接](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data/index.md)                 | [之四之一：資料層與遷移](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data-layer-detail/index.md)、[之四之二：院方資料介接與研究資料取出](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-data-hospital-detail/index.md)          |
| [之五：AI、績效與遊戲化](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features/index.md)             | [之五之一：AI 生成內容、護理紀錄與語音](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features-ai-detail/index.md)、[之五之二：績效指標與遊戲化](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-features-game-detail/index.md)    |
| [之六：架構、效能與測試](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch/index.md)                 | [之六之一：架構與跨切面效能](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-structure-detail/index.md)、[之六之二：驗收腳本、測試架構與工具腳本](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-arch-testing-detail/index.md) |

私人紀錄（不上站）：`deploy/records/1201-project-audit/` 放十二包的原始稽核結果、路由與守衛的逐條對照、四份查證結果；漏洞類的完整內容與各包的跨包線索只在那裡。

## 版本歷程

| 定版                                                                     | 日期       | 異動                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit/) | 2026-12-02 | 首次定版。1201 建立：十二個子代理唯讀稽核全專案共 193 則（重大 3、高 18）與最佳化 53 則，重大與高 28 則獨立查證全部成立或部分成立，結構面健康，建議分六批修；牽涉安全細節的 44 則只列主題。1202 批次 A、B 做成迭代 40、41，HOSP-07 結束體重明顯填錯不下機併進迭代 42，C～F 還沒排 |

[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
