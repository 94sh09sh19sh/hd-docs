# 實作規格書 3.11 部署環境（0926 改寫：容器＋git clone）

上層文件：《[實作規格書](../../implementation-spec.md)》第 3 章

**完整規則見《[部署規範](../../deployment-spec.md)》v3.0，本節只保留 Agent 在寫程式時要記得的幾件事。** 0919 版的「離線安裝包」相關要求（包內執行期、包內 Prisma 引擎、排程工作常駐、安裝包目錄唯讀、乾淨機器驗收）**全部撤除**，不再是限制。

開發環境：

- 日常開發維持本機直跑（`npm run dev`，DEP-02）
- **部署實測一律用容器**，在開發機上以與院內一字不差的指令從零部署，並以開發手機當平板走完一輪（DEP-22）
- 不設計雲端部署流程

正式環境（院內一台共用 Windows 工作站，Docker Desktop）：

| Agent 要做到的事 | 對應 |
|---|---|
| 任何路徑、連接埠、端點、金鑰一律由設定提供，不寫死；compose 不用 `env_file`，逐一列出變數 | DEP-13、DEP-17 |
| **對主機的要求只有 Git 與 Docker**。任何腳本不得假設主機有 Node.js、Python 或 Android SDK | DEP-04 |
| **資料庫只能在具名資料卷**；只准繫結掛載備份目錄與設定目錄 | DEP-08、DEP-23、DEP-37 |
| 不用 `--privileged`、不掛 Docker socket、不用 host 網路；compose 專案名稱固定 | DEP-37 |
| 映像檔在院內主機上就地建置；PWA 的後端位址是建置參數，**不得假設開發機建的映像檔能搬去用** | DEP-11、DEP-39 |
| 時間計算依容器內時區；後端啟動時檢查為 Asia/Taipei，不符拒絕啟動 | DEP-15 |
| 不在本專案內載入任何模型；**AI 一律經 AI 閘道**，閘道沒起來時主線功能必須完整可用 | DEP-16、DEP-24、DEP-41 |
| **正式環境設定下 `LLM_PROVIDER=lab` 拒絕啟動** | DEP-40 |
| 執行期零院外連線；`check:egress` 掃描範圍改為映像檔內容、compose 檔與 AI 閘道 | DEP-14 |
| 建置階段可以連外，但**建置不得掛載資料卷** | DEP-14 |
| Prisma 引擎在映像檔建置時取得，版本鎖定；正式環境只用「套用既有遷移」 | DEP-30、DEP-31 |
| 部署與更新一律 checkout tag；映像檔標籤帶版本號，舊版不刪 | DEP-19、DEP-44 |

**院內部署的前置清單**（給資訊室）

| 項次 | 需要什麼 |
|---|---|
| 應用主機 | 院內共用 Windows 工作站，**Git 與 Docker（含 Compose）**；連接埠（0930 定為後端 `13000`、護理端 `18080`、病人端 `18081`）；本系統專屬的備份目錄與設定目錄 |
| 取得程式碼 | 在主機上產生兩把 SSH 部署金鑰，公鑰登記到兩個私人 repo（唯讀）（DEP-43） |
| 對外連線 | 部署與更新時連得到 GitHub、映像檔來源、套件來源與 Android 建置相依（Q-32；**0930 確認是常態、沒有限制**） |
| AI 推論端點 | 院內正式 GPU API，不由本專案部署（Q-07）；AI 閘道隨本系統部署 |
| 常駐總覽螢幕 | 護理站固定螢幕加一台不休眠的主機 |
| 備份目的地 | **院內另一台機器**（DEP-06） |
| 開機 | 斷電重開後 Docker Desktop 要能在無人操作下起來（DEP-21 第 4 項、Q-27）。**1007 答覆**：不設自動登入，斷電後出現警示由護理長重新登入；要求改成「護理長登入之後不必再做任何事」 |
| 防毒 | **Docker 的資料目錄加入排除清單**（DEP-21） |

**1205 現況（迭代 36.1～46 疊上去的規則）**：

| 規則 | 現況 | 見 |
|---|---|---|
| 常駐服務重新啟動 | 六個常駐服務的 `restart` 由 `unless-stopped` 改 `always`，`check:container` 會檢查；院內 v0.5.0 仍是舊值，換版後才生效 | 4.36.1 |
| 換版與還原 | 停後端改成連容器一起移除（`rm --stop --force api`）；遷移中途失敗照 W-20 退回；正式環境 seed 拒跑 | 4.41 |
| 零院外連線盤點 | `check:egress` 讀 lockfile 全部套件、全部 compose 疊加檔、Dockerfile 逐條指令；`--config-dir` 掃主機設定目錄 | 4.44 |
| 健康檢查 | `/api/health` 多回版本與資料庫延遲；每個回應帶 `X-Request-Id`，日誌一行一個請求、不記病歷號 | 4.43 |
| 正式環境強制 | 首次登入改密碼一律開（`PASSWORD_CHANGE_ENFORCED`）；`LLM_PROVIDER=onprem` 時推論端點要是院內位址 | 4.44 |
| 時區 | 後端時區取 `TZ` 或主機時區，登入與串流 `HELLO` 回傳給前端；啟動時檢查 Asia/Taipei 照舊 | 4.46 |
| 新設定值 | 迭代 44～46 新增的設定值都有預設，換版不必改 `.env` | 4.44～4.46 |

**還沒做**：`SQLITE_READER_CONNECTIONS`、`SQLITE_TRANSACTION_MAX_WAIT_MS`、`SQLITE_TRANSACTION_TIMEOUT_MS` 與 `AI_JOB_SWEEP_INTERVAL`、`AI_JOB_TIME_LIMIT`、`AI_JOB_MAX_MODEL_CALLS`、`SOP_ANSWER_TIMEOUT` 七個還沒列進 `docker-compose.yml`（compose 不用 `env_file`、逐一列變數），院內在 `.env` 改了也不會生效，只能用預設值；要開放調整得改 compose，屬程式工作，另排。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
