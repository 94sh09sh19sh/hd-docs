# 實作規格書 3.9 SQLite 連線與運作設定（取代原 Supabase 連線資訊）

上層文件：《[實作規格書](../../implementation-spec.md)》第 3 章

`.env` 由使用者填入，Agent 產生 `.env.example` 時保留空值，**不得寫入任何真實金鑰或路徑**：

```
DATABASE_URL=              # Prisma SQLite 連線字串，指向專案目錄外的本機檔案
SUPER_ADMIN_WORK_ID=
SUPER_ADMIN_INITIAL_PASSWORD=
LLM_PROVIDER=mock          # mock / lab / onprem
LLM_ENDPOINT=
LLM_API_KEY=
LLM_MODEL_ID=
BACKUP_DIR=                # 備份輸出目錄，須與資料庫檔案同機
```

**必須做到的事**（《資料庫使用規範》第 7、8 條）：

- 連線建立時套用四項 `PRAGMA`（見 2.1）
- 資料庫檔案放在**專案目錄外**，並確認已被 `.gitignore` 涵蓋
- 後端是唯一的常駐寫入行程；跑資料修補腳本前先停掉後端
- 統計與報表查詢走唯讀連線，不與臨床寫入競爭
- 備份用 SQLite 線上備份機制（`VACUUM INTO`），不用檔案複製；WAL 模式的 `-wal`／`-shm` 與主檔是一組

**1205 現況（迭代 41、45、46）**：

| 範圍 | 現況 | 設定值（預設） | 見 |
|---|---|---|---|
| 唯讀連線 | 由 1 條改 N 條，每條各一個單一連線的 PrismaClient，挑執行中查詢最少的那條；平板驗證、綁定與 Session、求助與問卷清單、稽核、成效與內容清單、遊戲與床邊錄音的純讀取走唯讀；寫完立刻讀的留在寫入連線；唯讀連線上不能用 `$transaction([...])`；每多一條約多 5 MB | `SQLITE_READER_CONNECTIONS`（3，範圍 1～4） | 4.46 |
| 寫入交易等候 | 全域 `maxWait` 2 → 10 秒、`timeout` 15 秒；臨床數值匯入拿掉自己的 5 秒上限 | `SQLITE_TRANSACTION_MAX_WAIT_MS`（10000）、`SQLITE_TRANSACTION_TIMEOUT_MS`（15000） | 4.46 |
| 條件式寫入 | 求助接手、到達、結案、取消，綁定解除、床位分配、調班核示改條件式寫入或同一交易，同時操作只有一台成功、另一台 409 | — | 4.45 |
| 索引與唯一 | 迭代 46 加 11 個索引；迭代 45 錄音同意、臨床數值現行版本改部分唯一索引（遷移先去重） | — | 4.45、4.46 |
| 更新與還原 | 雜湊改串流；遷移中途失敗指向還原備份、重跑一開始就擋；排程備份錯過或失敗會補做；正式環境 Prisma 外套只放行白名單、seed 拒跑 | — | 4.41 |

**還沒做**：上面三個 SQLite 設定值（與迭代 45 的四個 AI／SOP 設定值）還沒列進 `docker-compose.yml`，院內只能用預設值；要調得先改 compose（程式工作，另排）。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
