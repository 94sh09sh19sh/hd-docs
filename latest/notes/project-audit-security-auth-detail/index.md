# 全專案稽核與修正規劃之二之一：認證、授權與安全面（完整版）

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：開發團隊

上層文件：《[之二：安全、權限與部署](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)》　系列入口：《[全專案稽核與修正規劃](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)》

> 編號前綴 `SEC`。每一則的欄位：類別、嚴重度、信心、位置、現況、問題與觸發情境、影響、建議修法（含工作量：小是半天內、中是 1～2 天、大是 3 天以上）、驗證方式。跨包的交接線索沒有逐條查證，只留在私人紀錄 `deploy/records/1201-project-audit/SEC.md`。

______________________________________________________________________

## 摘要

- 共 17 則：重大 0、高 3、中 8、低 6；另有最佳化機會 3 則
- 類別：漏洞 13、BUG 2、效能 1、可維護性 1
- 高：SEC-01 護理端與後端之間的傳輸加密
- 高：SEC-02 登入嘗試的次數限制與鎖定
- 高：SEC-03 帳號停用、密碼重設與強制登出
- 查證：5 則經另一個子代理獨立查證（成立 4、部分成立 1），其餘是稽核子代理自己的判斷
- 類別含「漏洞」或內容牽涉安全細節的 15 則只列主題、嚴重度與工作量，內容在私人紀錄
- 稽核只讀程式、不執行也不改程式；行號以 2026-12-01 的 master 為準

## 涵蓋範圍

- 完整讀過：`apps/api/src/main.ts`、`app.module.ts`、`static-server.ts`；`common/` 14 檔；`config/` 3 檔；`infra/prisma/` 4 檔。
- 完整讀過的模組：`auth`（5 檔）、`binding`（8 檔）、`devices`（5 檔）、`mdm`（3 檔）、`nurses`（4 檔）、`audit`（4 檔）、`feature-flags`（4 檔）、`ops`（7 檔）、`beds`（4 檔）、`patients`（1 檔）。
- 完整讀過：`packages/shared/src/platform.ts`、`packages/shared/src/constants.ts`。
- 全部 46 個含控制器的檔案（含 `patients.module.ts`、`schedule.module.ts`）與 `navigation/nav-item.guard.ts` 都讀過，只看守衛、權限與參數驗證。
- 為了確認呼叫路徑另外讀了片段：`nurse`、`nurse-session`、`audit-log`、`device`、`symptom-report`、`help-request`、`database-maintenance` 七個儲存庫；`handlers.service.ts`、`realtime/device-events.service.ts`、`speech/bedside.service.ts`、`patient-home.service.ts`、`apps/patient-pwa/src/device.ts` 的串流段落；`docker-compose.yml`、`.env.example`、`deploy/hospital.env.example`、`prisma/schema.prisma` 三個模型。
- 沒讀：`.env`、`deploy/records/`；其他模組的服務本體（只在確認歸屬檢查時用搜尋定位）；`services/` 底下的 Python 閘道與 `shell-builder`；兩個 PWA 的其餘原始碼。
- 沒做：實際啟動、側錄、壓力測試；`npm audit`。

## 發現總表

| 編號   | 類別     | 嚴重度 | 信心   | 查證     | 工作量 | 一句話                                                      |
| ------ | -------- | ------ | ------ | -------- | ------ | ----------------------------------------------------------- |
| SEC-01 | 漏洞     | 高     | 已確認 | 成立     | 中     | 護理端與後端之間的傳輸加密                                  |
| SEC-02 | 漏洞     | 高     | 已確認 | 成立     | 中     | 登入嘗試的次數限制與鎖定                                    |
| SEC-03 | 漏洞     | 高     | 已確認 | 成立     | 中     | 帳號停用、密碼重設與強制登出                                |
| SEC-04 | 漏洞     | 中     | 已確認 | —        | 小     | 平板金鑰的輪替與作廢                                        |
| SEC-05 | 漏洞     | 中     | 已確認 | 成立     | 小     | 帳號註冊對名冊身分的保護                                    |
| SEC-07 | 漏洞     | 中     | 已確認 | —        | 小     | 床邊對話逐字稿端點的功能開關                                |
| SEC-08 | BUG      | 中     | 很可能 | —        | 小     | 轉送連線在請求端斷線時的收尾                                |
| SEC-09 | 效能     | 中     | 已確認 | —        | 小     | 稽核查詢實際走唯一的寫入連線                                |
| SEC-10 | BUG      | 中     | 很可能 | —        | 小     | 本文上限沿用預設 100 KB，檔案匯入宣告的 2 MB 到不了         |
| SEC-11 | 漏洞     | 中     | 已確認 | —        | 中     | 護理端閒置逾時與權杖的有效期間                              |
| SEC-12 | 漏洞     | 中     | 已確認 | —        | 小     | AI 端點的院內位址檢查（與 AI-01、DEPLOY-06 同一件事）       |
| SEC-06 | 漏洞     | 低     | 已確認 | 部分成立 | 小     | 系統帳號工作 ID 的保留                                      |
| SEC-13 | 漏洞     | 低     | 已確認 | —        | 小     | 首次登入改密碼的後端強制與密碼規則                          |
| SEC-14 | 漏洞     | 低     | 已確認 | —        | 小     | 重送識別碼的歸屬檢查                                        |
| SEC-15 | 漏洞     | 低     | 待查證 | —        | 小     | 外殼安裝檔下載頁的傳輸保護（與 PAT-20、DEPLOY-13 同一件事） |
| SEC-16 | 可維護性 | 低     | 已確認 | —        | 小     | 被拒絕的存取與登入失敗的稽核內容                            |
| SEC-17 | 漏洞     | 低     | 已確認 | —        | 小     | 靜態伺服器的連線逾時與安全標頭                              |

## 發現明細

### SEC-01 護理端與後端之間的傳輸加密

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：中
- 查證（1201）：成立；與 DEPLOY-01 同一件事
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-01」

### SEC-02 登入嘗試的次數限制與鎖定

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：中
- 查證（1201）：成立
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-02」

### SEC-03 帳號停用、密碼重設與強制登出

- 類別：漏洞
- 嚴重度：高
- 信心：已確認
- 工作量：中
- 查證（1201）：成立；與 NADMIN-04 同一件事
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-03」

### SEC-04 平板金鑰的輪替與作廢

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-04」

### SEC-05 帳號註冊對名冊身分的保護

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 查證（1201）：成立；嚴重度維持中；現行行為有一部分是 SRS FR-M13 的刻意設計，調整前先確認需求
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-05」

### SEC-06 系統帳號工作 ID 的保留

- 類別：漏洞
- 嚴重度：低（稽核原定「中」，查證後調整）
- 信心：已確認
- 工作量：小
- 查證（1201）：部分成立；原報告最嚴重的那條路徑走不到
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-06」

### SEC-07 床邊對話逐字稿端點的功能開關

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-07」

### SEC-08 轉送連線在請求端斷線時的收尾

- 類別：BUG
- 嚴重度：中
- 信心：很可能
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-08」

### SEC-09 稽核查詢實際走唯一的寫入連線

- 類別：效能
- 嚴重度：中
- 信心：已確認
- 位置：`apps/api/src/repositories/audit-log.repository.ts:61-87`
- 現況：註解寫「走唯讀連線，不佔用臨床寫入」，建構子也注入了 `readOnly`，但 `findMany` 與 `count` 都用 `this.prisma`（連線數固定為 1 的寫入連線）。其他 17 個儲存庫的統計查詢都用了唯讀連線。
- 問題與觸發情境：稽核表只增不減。`count` 的條件含 `NOT detail contains`，沒有索引可用，等於掃全表；`pageSize` 上限 200 且帶三個關聯。稽核人員翻頁或拉長區間時，這兩道查詢排在寫入連線上，求助、問卷等寫入要等它們做完。表到數十萬列時每次查詢估數百毫秒，待量測。
- 影響：稽核頁使用期間全系統的寫入延遲；與《資料庫使用規範》7.1 不符。
- 建議修法：兩道查詢改用 `this.readOnly`。工作量：小。風險：唯讀連線可能看不到剛寫入的那一筆，稽核頁可以接受。
- 驗證方式：`verify-iteration19` 的稽核查詢步驟照跑；以 50 萬列合成稽核資料量測查詢期間 `POST /device/help-requests` 的延遲。

### SEC-10 本文上限沿用預設 100 KB，檔案匯入宣告的 2 MB 到不了

- 類別：BUG
- 嚴重度：中
- 信心：很可能（看過 `@nestjs/platform-express` 11.2.3 以預設值註冊 `express.json()`；沒有實際送大檔）
- 位置：`apps/api/src/main.ts:10`、`apps/api/src/modules/clinical-data/clinical-values.controller.ts:67-79`、`apps/api/src/modules/clinical-data/file-import.adapter.ts:289`
- 現況：`NestFactory.create` 沒有設本文解析器的上限。檔案匯入把檔案以 base64 放在 JSON 裡，DTO 與轉接器都以 2 MB 為上限。
- 問題與觸發情境：匯入約 75 KB 以上的 `.xlsx` 或 `.csv`（base64 之後超過 100 KB），請求在進到驗證之前就被回 413 與英文訊息，護理端看到的是一般性的失敗，而畫面與文件說的上限是 2 MB。驗收腳本只用幾列的小檔，測不到。
- 影響：具臨床數值管理權限的人匯入稍大的檔案時。
- 建議修法：`main.ts` 以 `app.useBodyParser('json', { limit: ... })` 明寫上限，最好只對匯入路由放寬，其餘維持 100 KB，免得公開端點也收大本文。工作量：小。風險：全域放寬會擴大未登入端點的攻擊面。
- 驗證方式：`verify-iteration6` 加一個約 500 KB 的合成檔案，預期成功；另送 3 MB，預期 400 與中文訊息。

### SEC-11 護理端閒置逾時與權杖的有效期間

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：中
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-11」

### SEC-12 AI 端點的院內位址檢查（與 AI-01、DEPLOY-06 同一件事）

- 類別：漏洞
- 嚴重度：中
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-12」

### SEC-13 首次登入改密碼的後端強制與密碼規則

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-13」

### SEC-14 重送識別碼的歸屬檢查

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-14」

### SEC-15 外殼安裝檔下載頁的傳輸保護（與 PAT-20、DEPLOY-13 同一件事）

- 類別：漏洞
- 嚴重度：低
- 信心：待查證
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-15」

### SEC-16 被拒絕的存取與登入失敗的稽核內容

- 類別：可維護性
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-16」

### SEC-17 靜態伺服器的連線逾時與安全標頭

- 類別：漏洞
- 嚴重度：低
- 信心：已確認
- 工作量：小
- 內容：不公開。現況、觸發情境、建議修法與驗證方式在私人 repo 的 `deploy/records/1201-project-audit/SEC.md`「SEC-17」

## 最佳化機會

### SEC-O1 護理端每個請求的身分查詢走寫入連線、分兩次查

- 位置：`apps/api/src/common/guards/nurse-auth.guard.ts:54-68`
- 依據：每個護理端請求（總覽輪詢、串流建立、所有操作）先查 `nurse_sessions` 再查 `nurses`，兩次都排在連線數為 1 的寫入連線上。
- 做法：合成一次查詢（`include: { nurse: true }`），改走唯讀連線。工作量：小。
- 預期效益：每個請求少一次往返，寫入連線不被讀取佔用。要驗登出後立即失效的行為不變。

### SEC-O2 平板每 3 秒一次的輪詢每次都寫資料庫

- 位置：`apps/api/src/modules/binding/binding.service.ts:377-378`、`apps/api/src/repositories/device.repository.ts:74-137`、`apps/patient-pwa/src/App.tsx:94`
- 依據：`GET /device/session` 每次呼叫 `touchLastSeen`（兩次讀、一次寫，`synchronous=FULL` 下每次寫入都要同步寫入磁碟），加上守衛與綁定查詢共約五次查詢。15 到 30 台平板全天輪詢，等於每秒 5 到 10 筆寫入交易，與求助寫入排同一條連線。線上門檻是 90 秒，用不到 3 秒的精度。
- 做法：記憶體記上一次寫入時間，距上次不到 15 到 30 秒就不寫；斷線補記的判斷照舊在寫入時做。工作量：小。
- 預期效益：寫入量降到五分之一以下，WAL 成長同步下降。節流間隔要遠小於線上門檻。

### SEC-O3 登入階段表不清理，helmet 用預設值

- 位置：`apps/api/src/repositories/nurse-session.repository.ts:19`、`apps/api/src/main.ts:13`
- 依據：`nurse_sessions` 每次登入加一列，從不刪除。helmet 的預設值是給回傳網頁的站台用的，後端只回 JSON 而且目前走 HTTP，HSTS 等標頭沒有作用，經病人端轉送時還會把它帶到 HTTPS 來源。
- 做法：每日排程刪除到期超過一定天數的登入階段；helmet 明寫要哪幾項。工作量：小。
- 預期效益：表不無限成長；標頭行為可預期。

## 版本歷程

| 定版                                                                                          | 日期       | 異動                                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/project-audit-security-auth-detail/) | 2026-12-02 | 首次定版。1201 建立：稽核之二之一（認證、授權與安全面）完整版，共 17 則（高 3）與最佳化 3 則；高是傳輸加密（SEC-01）、登入嘗試限制（SEC-02）、帳號停用與密碼重設（SEC-03），5 則獨立查證成立或部分成立；牽涉安全細節的 15 則只列主題，內容在私人紀錄 |

[← 回上層文件](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit-security/index.md)　[← 回系列入口](https://94sh09sh19sh.github.io/hd-docs/latest/notes/project-audit/index.md)　[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)
