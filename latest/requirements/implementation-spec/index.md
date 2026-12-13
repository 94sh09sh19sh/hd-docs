# 血液透析中心平板照護輔助系統 — 實作規格書（給 AI Coding Agent）

版本：v2.0　文件性質：實作導向補充規格，與《軟體需求規格書 SRS》《資料庫使用規範》《部署規範》《FDE 評估報告》共同構成完整需求脈絡　適用讀者：Claude Code／任何協助本專案開發的 AI coding agent

______________________________________________________________________

## 摘要

- 給 AI coding agent 的實作規格：把 SRS 的需求收斂成可執行的決策；與 SRS、資料庫使用規範、部署規範衝突時的裁決見第 0 章
- 1126 起改成「入口＋一節一檔」：本頁只留範圍（第 1 章）、技術棧（第 2 章）、每次迭代前的自我檢查（第 5 章）、開放問題與風險（第 6、7 章），其餘各節在 `implementation-spec/` 底下，節號照舊
- 找東西：程式註解或 migration 寫「實作規格書 3.5」→ 第 3 章清單；寫「4.25」→ 第 4 章對照表；寫「0.5」→ 異動紀錄
- 要做新迭代：先讀《迭代一覽與排序原則》的 4.18（各迭代完成狀態與卡在哪個 Q），再讀那個迭代的檔案與它用到的機制檔
- 新的異動接在異動紀錄最後（0.17 起）；新迭代加一份 `iterations/4-<節>-iteration-<迭代>.md`，小迭代寫進主迭代那一份
- 子資料夾裡的檔案沒有自己的版本歷程，改了記在本頁的版本歷程

## 0. 本文件與其他文件的關係

本文件**不取代**另外四份文件，而是把「設計層級」的需求收斂成「可執行」的實作決策：

- 《[軟體需求規格書](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/srs/index.md)》：功能需求來源（FR 編號皆引用自此）
- 《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》：資料庫使用的強制規則，**Agent 必須全程遵守，優先權等同本文件**
- 《[部署規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/deployment-spec/index.md)》：部署形態、環境界線與交付方式的強制規則（`DEP` 編號），**優先權等同本文件**
- 《[FDE 數位化／數位優化評估報告](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/fde-assessment/index.md)》：背景脈絡與技術選型理由
- [兩張架構圖](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/architecture-diagrams/index.md)：系統實體與邏輯架構的視覺依據

若本文件與上述文件有衝突，以本文件的**範圍界定與技術棧決策**為準；資料治理與存取控制規則仍以《資料庫使用規範》為準，部署形態與環境界線以《部署規範》為準。

**架構圖現況**：兩張架構圖已於 **2026-09-19 重繪**——應用伺服器由 DGX Spark 改為院內另一台 Windows 工作站（仍與其他專案共用），AI 推論端點獨立成另一台機器，MDM 那一格拿掉改為自包外殼與螢幕固定，臨床數值來源改標為院方 API。**這一次圖二的分區與線有動**（多了一台機器、少了一條 MDM 線），與 0912 那次「只換標籤」不同。圖與文字若有出入，架構相關疑義仍以 SRS 第 7 章與本文件第 3 章為準。**1213**：應用伺服器改為院內一台 Linux 主機（部署規範 0.1.3），圖上的「Windows 工作站」等切換到新主機後再改，分區與線不變。

**異動紀錄**：0.1～0.19 各次異動收在《[實作規格書：異動紀錄](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/changes/index.md)》，節號照舊；新的異動接在那份的最後（下一個是 0.20），這裡只加一行。

- 0.1 v1.0 → v2.0 異動摘要
- 0.2 0912 異動：正式部署環境確定
- 0.3 0919 異動：第一次正式部署前的修正
- 0.4 0926 異動：第一次進院失敗之後的四件事
- 0.5 1005 異動：院方 API 全面取代手動輸入
- 0.6 1010 異動：護理紀錄接上現有作業、院方的兩項意見、遊戲化，以及一直順延的迭代 18、19
- 0.7 1026 異動：連點成畫、蒐集資料的完整取出
- 0.8 1110 異動：院方資料改讀檔、連點成畫 B 部分、點數漸進與揭圖
- 0.9 1111 異動：迭代 32 完成、「未更新」提示只在透析時段
- 0.10 1111 開會：三班時間、下一次進院連本系統一起上線
- 0.11 1118 開會：四小時照上機時間、床位代號、護理師填的數值
- 0.12 1123 異動：求助的倒數與錄音、AI 推論端點、護理師回饋、維運小修正
- 0.13 1125 開會：護理師回饋四題、下機、開發端平板
- 0.14 1201 異動：思考型模型
- 0.15 1201 異動：取出的資料和實驗室既有資料對上
- 0.16 1201 異動：跑馬燈不等 AI、護理紀錄初稿提早算

## 1. 範圍界定

### 1.1 已完成（不重做）

| 迭代   | 內容                                                                                                                                | 狀態               |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 迭代 1 | 專案基礎建設、護理端身分驗證與審核、FR-N01 排班與裝置指派、裝置綁定服務、FR-P01 中性等待畫面、FR-S02 稽核軌跡、FR-S01 MDM 介面層    | 完成               |
| 迭代 2 | FR-P02 症狀問卷、FR-P06 求助按鈕、FR-N02 即時總覽、FR-N03 緊急通報、離線韌性                                                        | 完成               |
| 迭代 3 | 封閉網路化與資料層遷移、功能開關中心、模型供應者與臨床資料來源兩個介面層、備份與還原                                                | 完成               |
| 迭代 4 | FR-P04／P07 衛教與測驗、FR-P08 回饋、FR-N04／N05 護理記錄 AI 草擬、FR-N07 適足性、FR-N08 心理社會趨勢、FR-N09 SOP 查詢              | 完成               |
| 迭代 5 | FR-N10 求助處理結果登記、FR-N11 再發標示、FR-P12 結果回饋、FR-M01／M02 班表與床位分配、FR-M04 勞動條件硬性檢查、FR-M07 成效基準建檔 | 完成（2026-09-11） |
| 迭代 6 | FR-P09～P11 閒置輪播三層、FR-P13 主線保護、FR-S05 `FileImportAdapter` 與可設定的欄位對應、輪播瀏覽事件                              | 完成（2026-09-12） |

已完成的部分在迭代 3 會因為資料庫遷移而被動到，但**功能行為不得改變**。遷移後必須跑過既有的 `verify:acceptance` 與 `verify:iteration2` 驗收腳本，全綠才算遷移完成。

**迭代 5 是第一次刻意改動既有行為**，且只有一處：FR-N10 要求求助結案必須登記結構化的處理方式與結果，因此 `verify:iteration2` 中「只填自由文字即可結案」那一段跟著改成新的結案方式。迭代 2 原本要驗的行為（狀態轉換、留下處理者、總覽不再顯示待處理）一條都沒有放寬——改的是怎麼結案，不是結案之後會發生什麼事。除此之外，任何迭代都不得以「配合新功能」為由修改既有驗收腳本。

**第二次起的每一次都收在子文件**：《[實作規格書之一：既有驗收腳本的刻意改動紀錄](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec-script-changes/index.md)》（迭代 16 的第二次～迭代 27.2 的第二十三次）。

> **收入方式：永久收入**（1015 起）。這是逐次累加的紀錄，**往後的第十七次、第十八次……一律直接寫進子文件、接在最後一次下面**，本節不再寫。次數照舊連號；程式註解、修正紀錄與週報寫的「實作規格書 1.1 第 N 次」都到子文件找。本節只留上方的總表與「檢查內容不得放寬」的規矩。

### 1.2 本階段納入

SRS 第 5 章全部 85 條需求（FR-P01～P19、FR-N01～N21、FR-M01～M13、FR-X01～X05、FR-S01～S19、FR-R01～R08），依第 4 章分次迭代實作：迭代 3～27 共二十五次，1018 全部做完；1025～1026 再排 27.1、27.2、28～31，27.1、27.2、28 於 1027 完成，29～31 規劃中。**0919 由 60 條增為 63 條**：新增 FR-S10（介面不得洩漏內部技術識別）、FR-S11（版位與功能可設定）、FR-S12（更新不得破壞既有資料）。**0926 由 63 條增為 70 條**：新增 FR-P14～P15（病人端首頁三區、任務依時點出現）、FR-N14～N16（簡易版與專業版、單一工作台、一步完成）、FR-S13（AI 閘道）、FR-S14（外殼 App 契約）。**1005 由 70 條增為 73 條**：新增 FR-N17（跑馬燈內容由 AI 生成、護理師核准）、FR-S15（院方 API 優先）、FR-S16（院方 API 介接與即時推送）。**1010 由 73 條增為 81 條**：新增 FR-P16～P19（遊戲、現有功能的小幅遊戲化、病友小撇步、送花）、FR-N18（護理紀錄交給院內的正式紀錄）、FR-N19～N20（被聽見的回覆、遊戲資料的狀態評估彙整）、FR-S17（病人之間只有匿名的彙總）。**1017 由 81 條增為 83 條**：新增 FR-M13（處理者指名）、FR-S18（平板連線紀錄）。**1026 由 83 條增為 85 條**：新增 FR-N21（認知遊戲的常模對照）、FR-S19（蒐集資料的完整取出），連同 FR-P16 的第四款遊戲排成迭代 28～31（規劃中）。**1123 由 85 條增為 91 條**：新增 FR-P20（「其他」用說的）、FR-P21（床邊對話記錄）、FR-N22（錄音同意登記）、FR-N23（意見入口）、FR-S20（語音處理）、FR-S21（語氣與推估的到床邊只存不顯示），連同 FR-P06 改寫排成迭代 33～35（只寫文件；33 於 1124 做完，34 的開發機部分同日做完，35 的開發機部分 1125 做完）；FR-N23 是候選、不給迭代編號（0.12）。**1125 需求數不變**：FR-N23 第一段（表單連結）排成迭代 36（0.13），第二段照舊候選；迭代 36 同日做完。**1201 需求數不變**：思考型模型的回答被思考吃光，排成迭代 37（0.14），同日做完；FR-S19 加「取出的假名化資料要能和實驗室既有的 Hb 假名化資料對上」，排成迭代 38（0.15），同日做完。

### 1.3 明確排除（本階段完全不碰）

| 項次                                         | 排除原因                                                                                                        |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| 血管通路影像的 AI 初篩（拍照上傳＋視覺判讀） | 影像判讀的 SaMD 分類風險高於文字規則；正式主機雖已確定，但與其他專案共用，視覺模型的資源需求無法保證            |
| 透析機台參數整合                             | 需硬體通訊協定，屬未來擴充                                                                                      |
| HIS／EMR 雙向寫入                            | 本階段只做單向匯入（FR-S05）。**1010**：護理紀錄同樣不寫入院方資料庫，由護理師複製貼上（FR-N18）                |
| 任何院外推播機制                             | 違反封閉網路前提（FR-S07）                                                                                      |
| 模型微調與訓練                               | 本階段只做推論。**1026**：資料取出（FR-S19，迭代 28）只負責把資料完整取出、交給後續計畫；分析與訓練仍不在本階段 |

### 1.4 有條件納入（閘門未開前不得對真實病人啟用）

| 需求                                                  | 閘門                                                                                                    | 未開前可以做什麼                                                                                                                                                                 |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-P03、FR-P05、FR-N06                                | **法務／資訊室對 TFDA 分類的書面確認**（FR-R08）＋**臨床端提供的規則門檻值**（FR-R02）                  | 規則引擎、介面、稽核紀錄全部可實作；只能對合成資料執行。**1010 迭代 18 已實作**：書面確認填進院內主機設定檔才開，規則版本附了出處才能標為生效，兩者缺一，真實病人一律擋下（3.6） |
| 所有 AI 生成功能                                      | **院內正式 GPU API 就位**。過渡期的實驗室在院外                                                         | 用 `MockLlmProvider` 開發；**0926 起經 AI 閘道接實驗室做實際測試**，只能送合成資料（FR-S06），正式環境設定下不得選用實驗室（DEP-40）                                             |
| FR-M03、FR-M08～M12 的個人層級（L3）                  | **護理部書面同意＋計分規則公告＋觀察期完成**                                                            | 資料表、開關、自我檢視介面可實作；L3 開關預設關閉。**1017**：獎勵的計分與處理者指名（FR-M13）另跟著「獎勵制度」開關，預設關閉；開啟要填護理部同意試行的文號（4.26）              |
| ~~輪播第三層臨床數值~~                                | ~~院方確定給 API 還是 Excel~~                                                                           | **0919 閘門解除**：確定走院方 API。改為實作 `HospitalApiAdapter`，見 3.5。**1005**：輪播第三層拿掉，API 改為驅動病人、床位、療程與「本次透析」面板（迭代 15、16）                |
| **院方 API 對真實資料啟用**（1005 新增）              | **第三次進院的探測**：主機連得到 API、透析進行中的回應長什麼樣、床位格式（Q-09 第 9 題、Q-35）          | 全部用模擬院方 API 開發與驗收；探測結果回來改的是設定（下機判定、床號正規化），不是程式                                                                                          |
| **跑馬燈內容的 AI 生成**（1005 新增）                 | 院內推論端點就位（Q-07）                                                                                | 衛教草稿由開發端以實驗室模型生成、隨版本以「待核准」帶入；公告由護理師在專業版直接寫                                                                                             |
| **連點成畫的常模對照**（FR-N21，1026 新增）           | 同 FR-P03 等三項：**FR-R08 書面確認**＋**臨床端書面提供的常模表**（FR-R02）；另要病人告知與同意（Q-40） | 迭代 31 全部可實作，只對合成資料病人執行；常模表沒有出處就標不了生效                                                                                                             |
| **研究用資料取出對真實資料執行**（FR-S19，1026 新增） | 院方的核准流程與文號（Q-39）                                                                            | 迭代 28 全部可實作，用合成資料驗收；指令要求填核准文號，但系統不驗文號真偽，**驗的是院方**——手冊寫明沒有核准不得執行                                                             |
| **三項高風險功能於首波不提供服務**                    | ~~尚未實作~~ **1010 迭代 18 已實作，開關預設關閉**                                                      | **介面上完全不出現，後端端點一併擋下**（DEP-34）。不做灰色按鈕、不做「敬請期待」。開關開了也只對合成資料病人執行，直到書面確認登記（3.6）                                        |

**Agent 行為規則**：實作到上表任一項時，**不得為了讓畫面看起來完整而繞過閘門**。閘門一律以 FR-S08 的功能開關實作，預設關閉，開啟需留稽核紀錄。若開發過程中發現某功能疑似需要「依資料做出會影響臨床判斷的建議或分級」，而該功能未列於 SRS 5.6 節，應先停下來提示使用者確認。

______________________________________________________________________

## 2. 技術棧

| 層           | 選擇                                                                                                                                                                                                                                                                                                                                                                                                                      | 0910 變動                                           |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 前端         | React（病人端 PWA、護理端 PWA 兩個應用進入點，共用元件庫；常駐總覽螢幕為護理端的一個獨立路由與版面）                                                                                                                                                                                                                                                                                                                      | 新增總覽螢幕路由                                    |
| 後端         | NestJS，以 module 劃分：`gateway`／`auth`／`binding`／`realtime`／`ai`／`rules`／`import`／`metrics`／`report`／`ops`                                                                                                                                                                                                                                                                                                     | 新增 `rules`／`import`／`metrics`／`report`／`ops`  |
| ORM          | Prisma，`provider = "sqlite"`。**0919：版本鎖成確定版本，不用可浮動的版本範圍**（DEP-30 第 3 點）                                                                                                                                                                                                                                                                                                                         | **由 postgresql 改為 sqlite**                       |
| 資料庫       | SQLite。開發：專案目錄外的本機檔案；正式：院內伺服器本機磁碟                                                                                                                                                                                                                                                                                                                                                              | **取代 Supabase／MSSQL**                            |
| 語言模型     | 由 `LlmProviderPort` 決定（見 3.4）。預設 `MockLlmProvider`。**模型 ID 與端點一律由設定提供，不寫入程式碼**                                                                                                                                                                                                                                                                                                               | **取代原本寫死的外部服務商模型**                    |
| AI 閘道      | **Python ＋ LangChain**（`langchain-ollama`、`langchain-openai`），`config.yaml` ＋ `llm_factory` 照實驗室規範的寫法；對後端提供 chat completions 相容的 HTTP 介面。以容器執行，實驗室與院內共用同一個映像檔                                                                                                                                                                                                              | **0926 新增**                                       |
| 規則引擎     | 自建，不引入第三方規則引擎套件（見 3.6）                                                                                                                                                                                                                                                                                                                                                                                  | **新增**                                            |
| 即時通知     | SSE 長連線（院內），無任何院外中繼                                                                                                                                                                                                                                                                                                                                                                                        | 取代推播                                            |
| 平板管控     | **免 MDM**：病人端 PWA 由自包 Android WebView 外殼載入，Kiosk 靠系統內建螢幕固定，自簽 CA 打包進 APK。系統內只留裝置佈建狀態的紀錄與逸出偵測。**0926：外殼 App 移到另一個私人 repo**，以契約整合（3.3）                                                                                                                                                                                                                   | **0919 改寫**（原為 Android Enterprise），0926 補充 |
| 臨床資料來源 | **院方 API 為正式來源**；檔案匯入（Excel 以 `exceljs`、CSV 自建解析）退為備援，兩者共用同一組內部資料表                                                                                                                                                                                                                                                                                                                   | **0919 改寫**（原為未定）                           |
| 介面設計     | 依《[介面設計基準](https://94sh09sh19sh.github.io/hd-docs/latest/notes/uiux-design-baseline/index.md)》，可執行版在 `.claude/skills/hd-uiux/`。**動介面前先讀**，不是一次性修正。**0926：基準改以極簡為目標**，兩份要先改再動畫面（3.12）                                                                                                                                                                                 | **0919 新增**，0926 改寫方向                        |
| 測試         | 既有 `verify:acceptance`、`verify:iteration2` 腳本延續，每個迭代新增一支對應的驗收腳本                                                                                                                                                                                                                                                                                                                                    | 擴充                                                |
| 部署形態     | 日常開發本機直跑；**正式環境為 Windows 主機上的 Docker 容器，程式以 git clone 取得並就地建置**；部署實測在開發機上以同一套指令進行，見《[部署規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/deployment-spec/index.md)》v3.0。**離線安裝包路線撤除**。**1213**：正式主機改為院內一台 Linux 主機（Docker Engine），容器與 git clone 不變；下一個 tag 直接部署到新主機、資料不搬（部署規範 0.1.3、DEP-48） | **0912 新增，0919、0926、1213 改寫**                |

### 2.1 Prisma 改用 SQLite 的注意事項

- **`provider` 改為 `sqlite`，移除 `directUrl`。** migration 檔與 PostgreSQL 不相容，`migrations/` 整組重建（既有資料為合成資料，直接捨棄，見《資料庫使用規範》第 15 條）。
- **連線行為必須實測確認。** SQLite 只允許一個寫入者，Prisma 的連線設定（如連線字串上的 `connection_limit`）要驗證實際行為，不要照抄 PostgreSQL 的設定。
- **`PRAGMA` 設定要在連線建立時套用**：`journal_mode=WAL`、`foreign_keys=ON`、`busy_timeout>=5000`、正式環境 `synchronous=FULL`。這四項是《資料庫使用規範》第 7 條的必開項，缺一個都會在多人同時操作時出問題。
- **不得用 `Float` 承載任何臨床數值**（劑量、體重、脫水量）。改用整數最小單位或 `String`，見《資料庫使用規範》6.2。
- **部分批次操作在 SQLite provider 上的支援與 PostgreSQL 不同**，使用前先確認當前 Prisma 版本的實際支援，不要假設兩邊一樣。
- 既有的六條 schema 約束（不用 enum、不用 JSON 承載關聯資料、不用資料庫專屬預設值、snake_case、稽核欄位不省略、級聯路徑只留一條）**全部保留**。

#### 0919 新增：離線環境下的 Prisma 引擎與遷移指令

**這兩件事在第一次部署時會同時撞上，而且都會毀掉當天的進度。**

**（一）引擎不在 npm 套件裡。** Prisma 的 schema engine 與 query engine 約 40MB，由 `@prisma/engines` 的安裝後腳本另外下載。全程離線的建置測試因此失敗：

```
request to https://binaries.prisma.sh/... failed, reason: getaddrinfo ENOTFOUND binaries.prisma.sh
```

只要 `node_modules` 是在沒有成功下載引擎的情況下產生的（離線安裝、跳過安裝後腳本、或從別處複製而排除了二進位檔），第一次用到 Prisma 指令時就會現場去下載。

**Agent 要做到的三件事**：

1. **建置安裝包時把引擎檔收進包裡**，來源是開發端 `node_modules` 裡已下載好的那份
1. **啟動與遷移時以環境變數指向包內的引擎路徑**，不讓 Prisma 自己去找
1. **把 `prisma` 與 `@prisma/client` 鎖成確定版本**（拿掉版本範圍前綴）。引擎版本與 CLI 版本必須一致，浮動的版本範圍會在某次重新安裝時悄悄換掉其中一邊，而症狀會是一個看起來毫不相干的錯誤

**（二）正式環境不得用開發用的遷移指令。** 目前 `npm run prisma:migrate` 對應的是開發用的那支，它在偵測到「資料庫與遷移歷史對不上」時會提議或直接**重建整個資料庫**。在開發機上那是方便，在正式主機上那是把整個透析中心的紀錄刪掉。

**正式環境一律用「套用既有遷移」的那支**（`prisma:deploy`，已存在）。這一條與《資料庫使用規範》第 18 條、DEP-31 是同一件事，此處不重複。

**驗收方式**：離線建置測試改成「連網只發生在建置安裝包的那台機器上」，院內端從解壓到服務起來不得出現任何一次對外請求。

______________________________________________________________________

## 3. 關鍵機制設計

每個機制一份檔案，節號照舊（程式註解寫的「實作規格書 3.5」就是 3.5 那一份）。改機制直接改那一份；新增機制接 3.16，在這裡加一行。

- [3.1 護理端身分驗證（沿用，補上新角色）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-01-nurse-auth/index.md)
- [3.2 裝置綁定與 Session Token（沿用）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-02-device-session/index.md)
- [3.3 裝置管控：免 MDM（0919 改寫）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-03-device-control/index.md)
- [3.4 模型供應者介面層 `LlmProviderPort`（改寫）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-04-llm-provider/index.md)
- [3.5 臨床資料來源介面層 `ClinicalDataSourcePort`（新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-05-clinical-data-source/index.md)
- [3.6 規則引擎（新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-06-rule-engine/index.md)
- [3.7 功能開關中心（新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-07-feature-flags/index.md)
- [3.8 即時通知與常駐總覽螢幕（改寫，取代推播）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-08-realtime-overview/index.md)
- [3.9 SQLite 連線與運作設定（取代原 Supabase 連線資訊）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-09-sqlite-settings/index.md)
- [3.10 績效資料分級的實作方式（新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-10-performance-tiers/index.md)
- [3.11 部署環境（0926 改寫：容器＋git clone）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-11-deployment-env/index.md)
- [3.12 介面設計基準（0919 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-12-ui-baseline/index.md)
- [3.13 導覽版位與功能可設定（FR-S11，0919 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-13-nav-slots/index.md)
- [3.14 選項與題庫改為資料（0919 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-14-options-as-data/index.md)
- [3.15 已知缺陷：解除綁定在某些條件下找不到入口（0919，**當日修正**）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/mechanisms/3-15-unbind-defect/index.md)

## 4. 迭代規劃（迭代 3～36）

一個迭代一份檔案，小迭代（4.12.1、4.32.3…）和它的主迭代放同一份；節號照舊，程式註解與 migration 寫的「實作規格書 4.25」就是 4.25 那一份。

- **先看**：《[迭代一覽與排序原則](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-00-overview/index.md)》（4.18 誰卡在誰身上、各迭代的完成狀態；4.0 排序原則）
- 編號怎麼來的：《[迭代編號重排與各週的順序](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-00-renumbering/index.md)》（4.0.1～4.0.5）
- 新迭代：在 `implementation-spec/iterations/` 加一份 `4-<節>-iteration-<迭代>.md`，4.18 一覽補一列，下表補一行；小迭代寫進主迭代那一份

| 節   | 迭代                                                                                                                                                                                                                                                                     |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 4.1  | [迭代 3：封閉網路化與資料層遷移](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-01-iteration-03/index.md)                                                                                                                   |
| 4.2  | [迭代 4：AI 輔助內容與護理記錄](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-02-iteration-04/index.md)                                                                                                                    |
| 4.3  | [迭代 5：求助處理完整紀錄、護理師班表與成效基準 —— 已完成（2026-09-11）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-03-iteration-05/index.md)                                                                           |
| 4.4  | [迭代 6：閒置輪播 —— 已完成（2026-09-12）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-04-iteration-06/index.md)                                                                                                         |
| 4.5  | [迭代 7：擋住上線的缺陷與資料安全（0919 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-05-iteration-07/index.md)                                                                                              |
| 4.6  | [迭代 8：介面重新設計（0919 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-06-iteration-08/index.md)                                                                                                          |
| 4.7  | [迭代 9：導覽版位、功能開關與內容資料化（0919 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-07-iteration-09/index.md)                                                                                        |
| 4.8  | [迭代 10：打包、平板佈建與部署演練（0919 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-08-iteration-10/index.md)                                                                                             |
| 4.9  | [迭代 11：部署改為 Docker ＋ git clone（0926 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-09-iteration-11/index.md)                                                                                         |
| 4.10 | [迭代 12：外殼 App 獨立 repo 與整合（0926 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-10-iteration-12/index.md)                                                                                            |
| 4.11 | [迭代 13：AI 閘道與實驗室實際測試（0926 新增，本週）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-11-iteration-13/index.md)                                                                                              |
| 4.12 | [迭代 14：介面極簡重設計（含 14.1～14.5）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-12-iteration-14/index.md)                                                                                                         |
| 4.13 | [迭代 15：院方 API 介接與自動化（1005 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-13-iteration-15/index.md)                                                                                                      |
| 4.14 | [迭代 16：病人端「本次透析」面板與跑馬燈（1005 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-14-iteration-16/index.md)                                                                                             |
| 4.15 | [迭代 17：跑馬燈內容由 AI 生成、護理師核准（含 17.1～17.8）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-15-iteration-17/index.md)                                                                                       |
| 4.16 | [迭代 18：規則引擎與三項高風險功能（含 18.1）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-16-iteration-18/index.md)                                                                                                     |
| 4.17 | [迭代 19：管理儀表板、獎勵制度與對外揭露（原迭代 8 → 12 → 16，1005 再順延）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-17-iteration-19/index.md)                                                                       |
| 4.19 | [第三次進院（1005 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-19-third-visit/index.md)                                                                                                                           |
| 4.20 | [迭代 20：遊戲化之一——平板現有功能的遊戲化（1010 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-20-iteration-20/index.md)                                                                                           |
| 4.21 | [迭代 21：遊戲化之二——透析小花園、送花、匿名彙總（1010 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-21-iteration-21/index.md)                                                                                     |
| 4.22 | [迭代 22：遊戲化之三——麻將連連看、狀態評估彙整、社工與醫師（1010 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-22-iteration-22/index.md)                                                                           |
| 4.23 | [迭代 23：遊戲化之四——老台灣記憶相簿（1010 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-23-iteration-23/index.md)                                                                                                 |
| 4.24 | [迭代 24：遊戲化之五——花園與相簿的擴充（1015 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-24-iteration-24/index.md)                                                                                               |
| 4.25 | [迭代 25：緊急通報——頂端橫幅、床邊前速覽、護理紀錄連動（1015 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-25-iteration-25/index.md)                                                                               |
| 4.26 | [迭代 26：管理儀表板、獎勵制度與對外揭露的更新與修正（1017 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-26-iteration-26/index.md)                                                                                 |
| 4.27 | [迭代 27：病人平板固定橫放（含 27.1～27.2）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-27-iteration-27/index.md)                                                                                                       |
| 4.28 | [迭代 28：蒐集資料的完整取出（1026 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-28-iteration-28/index.md)                                                                                                         |
| 4.29 | [迭代 29：連點成畫之一——遊戲模式（1026 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-29-iteration-29/index.md)                                                                                                     |
| 4.30 | [迭代 30：連點成畫之二（含 30.4～30.5）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-30-iteration-30/index.md)                                                                                                           |
| 4.31 | [迭代 31：連點成畫之三——常模對照（1026 新增）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-31-iteration-31/index.md)                                                                                                     |
| 4.32 | [迭代 32：院方資料改讀檔（含 32.1～32.3）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-32-iteration-32/index.md)                                                                                                         |
| 4.33 | [迭代 33：求助一點送出與倒數自動送出（1123 新增，1124 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-33-iteration-33/index.md)                                                                                      |
| 4.34 | [迭代 34：語音之一——「其他」按住說話與語音閘道（1123 新增，1124 開發機部分完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-34-iteration-34/index.md)                                                                  |
| 4.35 | [迭代 35：語音之二——床邊對話轉成護理紀錄的句子（1123 新增，1125 開發機部分完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-35-iteration-35/index.md)                                                                  |
| 4.36 | [迭代 36：護理端意見表單連結（含 36.1）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-36-iteration-36/index.md)                                                                                                           |
| 4.37 | [迭代 37：思考型模型——思考開到最高、截斷照實回報（1201 新增，1201 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-37-iteration-37/index.md)                                                                          |
| 4.38 | [迭代 38：取出時病歷號換成實驗室 Hb 相容代號（1201 新增，1201 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-38-iteration-38/index.md)                                                                              |
| 4.39 | [迭代 39：跑馬燈不等 AI、護理紀錄初稿提早算（1201 新增，1201 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-39-iteration-39/index.md)                                                                               |
| 4.40 | [迭代 40：稽核批次 A——資料不寫到錯的病人、求助一定有人看到（1202 新增，1202 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-40-iteration-40/index.md)                                                                |
| 4.41 | [迭代 41：稽核批次 B——升級與還原不會壞在半路（1202 新增，1202 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-41-iteration-41/index.md)                                                                              |
| 4.42 | [迭代 42：院方數值明顯填錯時兩端標示、不拿來計算（含 42.1）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-42-iteration-42/index.md)                                                                                       |
| 4.43 | [迭代 43：稽核批次 C——之後每一批都有回歸可靠（1204 新增，1204 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-43-iteration-43/index.md)                                                                              |
| 4.44 | [迭代 44：稽核批次 D——帳號與傳輸（1204 新增，1204 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-44-iteration-44/index.md)                                                                                          |
| 4.45 | [迭代 45：稽核批次 E——資料正確性（1204 新增，1204 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-45-iteration-45/index.md)                                                                                          |
| 4.46 | [迭代 46：稽核批次 F——效能與可維護性（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-46-iteration-46/index.md)                                                                                      |
| 4.47 | [迭代 47：稽核 G3、G4——平板與求助、護理端（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-47-iteration-47/index.md)                                                                                 |
| 4.48 | [迭代 48：稽核 G7——伺服器、容器與設定（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-48-iteration-48/index.md)                                                                                     |
| 4.49 | [迭代 49：稽核 G5、G6——AI 與指標、院方資料與資料層（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-49-iteration-49/index.md)                                                                        |
| 4.50 | [迭代 50：稽核 G8——測試、工具與結構（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-50-iteration-50/index.md)                                                                                       |
| 4.51 | [迭代 51：稽核 G1 帳號那一半——停用與重設、登出清乾淨、總覽螢幕顯示用帳號（1205 新增，1205 程式完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-51-iteration-51/index.md)                                              |
| 4.52 | [迭代 52：稽核 G1 傳輸加密那一半——護理端改加密傳輸、伺服器憑證到期警示、外殼來源核對（1205 新增，1205 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-52-iteration-52/index.md)                                      |
| 4.53 | [迭代 53：稽核 G2——臨床與制度規則（53 求助與院方同步、53.1 計分與設定、53.2 錄音與退出研究；1213 新增，53、53.1 於 1213 完成，53.2 於 1214 完成）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-53-iteration-53/index.md) |
| 4.54 | [迭代 54：改部署到 Linux 主機——程式、抓取腳本與現場腳本跟上（1213 新增，規劃）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-54-iteration-54/index.md)                                                                    |
| 4.55 | [迭代 55：收案名單——只蒐集收案者的研究資料（1213 新增，規劃，擋在清冊 Q-45）](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/iterations/4-55-iteration-55/index.md)                                                                      |

## 5. 每次迭代開始前，Agent 應自我檢查

在動工前確認（下面寫「跑檢查腳本」「跑盤點」的，指令見第 8 章；驗收時 `npm run check:all` 要全綠）：

- 本次要新增的資料表／欄位是否已對照 SRS 需求與稽核軌跡欄位需求
- 是否有任何前端程式碼企圖直接碰資料庫檔案（禁止，《資料庫使用規範》第 2 條）
- 存取控制是否寫在後端應用層（禁止依賴檔案權限或前端隱藏，第 4 條）
- 是否在業務邏輯中直接寫 SQL 或 SQLite 方言（改走 Repository／ORM 層，第 5 條）
- 新增的臨床數值欄位是否誤用浮點數（一律整數最小單位或字串，6.2）
- 是否新增了第二個會寫入資料庫的常駐行程（不允許，第 7 條）
- 是否有任何相依指向院外網域（FR-S07，跑檢查腳本）
- 呼叫語言模型是否一律透過 `LlmProviderPort`（3.4）
- 呼叫 MDM 是否一律透過 `MdmProviderPort`（3.3）
- 取用院方臨床數值是否一律透過 `ClinicalDataSourcePort`（3.5）
- 本次功能是否觸及 1.4 的有條件納入項；若是，開關是否預設關閉
- 本次功能是否會產生 L3 個人層級績效資料；若是，是否已擋在 `PERF_INDIVIDUAL_L3` 之後
- 本次的輸出是否可能離開院內；若是，是否走對外報表模組（FR-X01）
- 測試資料是否為虛構合成資料（禁止任何接近真實病人的資訊）
- 若本次功能疑似要「依資料做出會影響臨床判斷的建議或分級」而未列於 SRS 5.6，**先停下來問使用者**

**0919 新增：**

- 本次要動介面嗎？→ 若是，**先讀 `.claude/skills/hd-uiux/`**（3.12）
- 這次新增的畫面文字是否出現需求編號、待確認編號、迭代編號、資料表或欄位名、列舉常數、開關識別字？→ 一律移除（FR-S10）
- 新增的功能是否需要護理師隨身帶著裝置才能在正確時點操作？→ 若是，歸進「需手持裝置」群組，預設關閉（FR-S11）
- 這次的 schema 變更是否只做加法？→ 減法留到下一版（《資料庫使用規範》18.2）
- 是否改到已經套用過的遷移檔？→ 不允許，改成新增一個
- 新增的選項或題目是否有固定識別碼、是否保留「其他」、是否帶版本號？→ 見 3.14
- 這次新增的相依是否會在執行期連往院外？→ 跑零院外連線盤點（含字型與圖示）
- ~~路徑處理是否寫死了分隔字元、是否假設程式所在目錄可寫？~~ → 0926 起程式跑在 Linux 容器裡；仍不得假設程式目錄可寫，資料一律走資料卷（3.11）

**0926 新增：**

- 這次有沒有新增繫結掛載、`--privileged`、Docker socket 或 host 網路？→ 一律不行，只准備份與設定兩個目錄（DEP-37）
- 這次有沒有讓腳本假設主機上有 Node.js、Python 或 Android SDK？→ 主機只有 Git 與 Docker（DEP-04）
- 呼叫語言模型是否經 AI 閘道？後端是否出現推論端點位址或模型名稱？→ 不行（DEP-41）
- 實驗室的連線資訊有沒有寫進任何檔案？→ 只准在開發者本機，不進 repo（DEP-42）
- 這次改到外殼契約了嗎？→ 契約版本號加一，兩個 repo 互相註記（3.3）
- 這次的畫面符合極簡四條嗎？病人端與簡易版有沒有捲軸？顏色之外有沒有圖示形狀？（3.12）

______________________________________________________________________

## 6. 尚待確認的開放問題

**已移出本文件。** 全部待確認事項集中在《[尚待確認事項清冊](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/index.md)》。那份文件有急迫度分級（A 過期作廢／B 阻塞啟用／C 阻塞實作／D 可暫代）、不確認的後果、具體要問的問句、暫代做法，以及按要問的人分組的提問清單。

各迭代的外部依賴已寫在第 4 章各節的「外部依賴」段落，並在 4.18 節有一覽表。要知道現在卡在誰身上，看 4.18；要知道該怎麼問，看清冊。

**開工前只要記住兩件事**：

1. 清冊裡只有 Q-01（成效基準的量測人力與時程）有時效性。**0919 起它改排下週執行**——首波只開放少數人，紙本流程仍在跑，量測的時機還沒過；真正關上這扇門的是全單位改用系統的那一天
1. **Q-27 剩下的題要問出去**（0930 起 Q-32 已回覆：對外連線是常態、沒有限制）。~~它擋的是第二次進院：斷電重開後誰登入、防毒排除、Docker Desktop 的使用統計與市集自動更新——開機沒人登入，服務就回不來~~ **1007 起**斷電重開（護理長重新登入）、IP、Docker Desktop 兩項設定都已答；剩防毒排除、Git、DNS 等，不擋第三次進院，但防毒排除之前不得輸入真實病人資料

______________________________________________________________________

## 7. 已知風險

實作過程中最可能出事的五件事，以及對應的做法：

| 風險                                                                                           | 為什麼會發生                                                                                                                                                        | 對應                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **遷移改壞既有行為**                                                                           | SQLite 遷移碰到每一個資料存取點，型別對照與外鍵行為都與 PostgreSQL 不同                                                                                             | 迭代 3 驗收第 2 條：既有兩支驗收腳本必須全綠，不得修改腳本來配合                                                                                                            |
| **新增功能排擠主線**                                                                           | 輪播與績效蒐集都是「額外」的，容易在不知不覺中拖慢求助反應或增加護理師的操作步驟                                                                                    | FR-P13 列 P0；迭代 6 驗收第 2 條明確要求求助反應時間無差異。**0912 實測**：輪播輪詢與求助同時發生時，求助往返時間與非輪播狀態無實質差異（驗收腳本步驟 11 每次執行都會重測） |
| **高風險功能悄悄對真實病人開啟**                                                               | 開發時為了看畫面而繞過閘門，之後忘了關回去                                                                                                                          | 閘門一律以功能開關實作、預設關閉、切換寫稽核；不接受「寫在文件裡提醒自己」                                                                                                  |
| **績效資料變成考核工具**                                                                       | 資料一旦存在，用途就會擴散                                                                                                                                          | L3 預設關閉、查詢逐次留痕、禁止排名欄位與交叉評分（3.10）                                                                                                                   |
| ~~交付當天才發現映像檔跑不起來~~ → ~~0919：交付當天進不了院~~ → **0926：院內那一套指令走不完** | 0922 就是這樣失敗的：院方 clone 到的不是開發端以為的那一版、現場指令與手冊對不上。v3.0 之後沒有隨身碟這道關卡，但多了對外連線與開機自動登入兩個不在開發端手上的條件 | 每個交出去的 tag 先在開發機＋開發手機從零實測（DEP-22）；部署一律 checkout tag（DEP-44）；Q-32 已回覆（0930）；**Q-27 剩下的題問出去**                                      |
| **更新把資料庫弄壞**                                                                           | 第一次部署之後，每一次更新面對的都是真實病人資料，而那份資料只有一個檔案。開發用的遷移指令在偵測到差異時會重建整個資料庫                                            | 迭代 7 先把安全網做起來：強制備份並驗證還原、正式環境只用「套用既有遷移」、遷移只做加法（《資料庫使用規範》第 18 條、DEP-31）                                               |
| **介面重新設計三個月後被稀釋回去**                                                             | 一次性的改版沒有機制維持，下一個人加畫面時就地發明一組顏色與字級                                                                                                    | 設計基準寫成文件加 skill，**動介面前先讀**；檢查腳本納入驗收，不靠人工複查（3.12）                                                                                          |
| **自動化做錯事比不做更糟**（1005 新增）                                                        | 院方 API 的格式是從別人的程式讀出來的，不是院方的文件；下機判定、床號格式、透析中的回應長什麼樣都還沒親眼看過。自動放錯床、提早下機，護理師會比手動時更難發現       | 全部判斷先用模擬院方 API 驗收；**對真實資料啟用前先在院內探測一次**（4.19）；判斷不了就不猜、標示出來（SRS FR-S15 第 2 條界線）；護理師的更正優先於同步                     |
| **首波試用的印象定生死**                                                                       | 只開放少數護理師與病人，但那幾個人的評價會傳遍整個單位。一個點得到卻沒反應的按鈕就夠                                                                                | 尚未實作的功能整個不出現（DEP-34）；更新後的第一個班次要有人在（DEP-32）；Q-31 的現場試用排在首波之前                                                                       |

______________________________________________________________________

## 8. 盤點腳本（check:\*）

收在《[盤點腳本](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/implementation-spec/checks/index.md)》：七支盤點各管什麼、共同設計（8.1）、`check:ui` 的界線（8.2）、`check:offline` 抓過的浮動版本（8.3）、腳本涵蓋不到的事（8.4）。0919 原名「這四個迭代會用到的工具」，1126 改成涵蓋全部盤點。

## 版本歷程

| 定版                                                                                  | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/requirements/implementation-spec/) | 2026-12-09 | 新增 0.19（1204）：人工輸入與檔案匯入的脫水量範圍也改 0～15000 mL、體重 20.0～200.0 kg 定案，迭代 42.1 做完（4.42.1 補實作結果與驗收）；新增迭代 43～52（4.43～4.52，全專案稽核批次 C～F 與 G1、G3～G8）：43 一鍵 `npm run gate` 與分層回歸、DTO 綁 shared 型別、錯誤訊息改中文並加存取日誌，44 登入連錯暫停、首次登入後端強制改密碼、閒置逾時、平板重發金鑰、院內推論端點只准院內位址，45 求助條件式寫入、部分唯一索引、院方同步修正、AI 佇列時限與 SOP 非同步作答，46 平板改推送通知、唯讀連線改 3 條、成效改在資料庫彙總，47 平板與護理端防呆、一般護理師換班選得到同事，48 compose 補列 14 個設定值、Node 24、容器唯讀與資源上限、`JWT_SECRET` 至少 32 位元組，49 AI 閘道驗呼叫端金鑰、遊戲使用率分母改、7 處外鍵改 Restrict，50 GitHub Actions 跑 gate、`test:unit` 接進 gate，51 帳號停用與重設、總覽螢幕顯示用帳號，52 護理端改 HTTPS、伺服器憑證到期警示、外殼來源核對（推翻 4.10 第 1 點「護理端不動」）；4.18 迭代一覽補 42.1～52 完成、列 53（稽核 G2）待決定；第 3 章 3.1～3.9、3.11 補迭代 40～46 疊上去的現況（登入規則、平板金鑰、推送與輪詢、唯讀連線與交易等候、院方同步、AI 佇列、部署強制項）；1209 週報答覆同步到 4.40、4.42、4.45～4.47、4.49、4.51 的待決定：緊急求助一送出就提示按呼叫鈴、院方數值可能範圍改護理站可調、沒人接手的求助留著、臨時密碼期限一週、連點成畫算進任一款等排進稽核 G2，成效維持即時算、換班接手人範圍維持現狀等結案 |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/requirements/implementation-spec/) | 2026-12-02 | 1126 改成入口＋子資料夾（一節一檔，節號照舊），第 8 章改成「盤點腳本」並補 `check:egress`、`check:export`；新增 0.13（1125 開會：護理師回饋四題、下機、開發端平板）與 0.14～0.18（1201 思考型模型、取出對上實驗室 Hb 資料、跑馬燈不等 AI；1202 院方數值明顯填錯、開會定脫水量界線 15000 mL）；新增迭代 36、36.1、37～42、42.1（4.36～4.42.1），36～42 都做完，42.1 程式等開口；3.4 加第 12 條思考型模型的思考與回答分開算；4.15 記 1201 實驗室模型重寫隨版本帶入的草稿（`gpt-oss` 回空白、改用非思考型模型），4.32 加註迭代 42 的標示                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [1125](https://94sh09sh19sh.github.io/hd-docs/1125/requirements/implementation-spec/) | 2026-11-25 | 新增 0.11（1118 開會答覆、目標脫水量三選項，1120 定放行）與 0.12（1123 求助錄音、AI 推論端點、護理師回饋與維運小修正）；新增迭代 32.2、32.3、33～35（4.32.2～4.35），1124～1125 開發機部分做完；3.4 同主機推論端點；4.32.1 第 4 項（四小時）結案、不改                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/requirements/implementation-spec/) | 2026-11-18 | 加 0.10 節 1111 開會（三班時間、四小時怎麼算待答、下一次進院連本系統一起上線）與 4.32.1 迭代 32.1；1114 學長答覆併進 4.32；部署手冊 1117 重寫、1118 拆檔，舊冊號的稱呼與連結改指到內容現在所在的那一份                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [1111](https://94sh09sh19sh.github.io/hd-docs/1111/requirements/implementation-spec/) | 2026-11-11 | 3.5 院方 API 改讀檔（1108 定案）；新增 0.8、0.9、4.30.4、4.30.5、4.32 與驗收現況；1111 檢驗資料先不讀                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [1028](https://94sh09sh19sh.github.io/hd-docs/1028/requirements/implementation-spec/) | 2026-10-28 | 0.7 1025～1026 異動；新增迭代 27.1、27.2、28～31（4.27.1～4.31）的規格、開發端判斷與驗收現況；1028 全量回歸補做的驗收                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [1021](https://94sh09sh19sh.github.io/hd-docs/1021/requirements/implementation-spec/) | 2026-10-21 | 第 4 章迭代 3～23 收進子文件之二、1.1 的改動紀錄收進子文件之一；新增迭代 24～27（4.24～4.27）的規格與實作結果                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| [1014](https://94sh09sh19sh.github.io/hd-docs/1014/requirements/implementation-spec/) | 2026-10-14 | 0.6 1010 異動與 4.0.5 這一週的順序；迭代 17.8～23 各節的實作規格與驗收現況；3.7 新開關與 3.10 對外報表；1014 正式版病人平板固定橫放，同日定下週外殼鎖橫向、直放排法拿掉、麻將 4×8 放寬                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [1007](https://94sh09sh19sh.github.io/hd-docs/1007/requirements/implementation-spec/) | 2026-10-07 | 依 1005 新版需求重排迭代 15～19（院方 API、本次透析面板與跑馬燈、AI 草稿核准；規則引擎與儀表板順延為 18、19），三個迭代的實作結果與驗收；新增 4.15.1～4.15.7（迭代 17.1～17.7）；1.1 記下第三～九次改寫既有驗收腳本；3.7 新增 `LAB_VALUE_FEATURES`、`MANUAL_PATIENT_CREATE`（端點不跟著擋的例外）；3.5 床號正規化做成設定；透析一律開始後四小時                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| [0930](https://94sh09sh19sh.github.io/hd-docs/0930/requirements/implementation-spec/) | 2026-09-30 | 依 0926 重排迭代：新增迭代 11～14 與 4.0.3 對照表，規則引擎與管理儀表板順延為 15、16；4.9～4.12 補實作結果，新增 4.12.1～4.12.5（14.1～14.5）；迭代一覽與 0930 答覆同步                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| [0923](https://94sh09sh19sh.github.io/hd-docs/0923/requirements/implementation-spec/) | 2026-09-23 | 0919 依部署前改版重排迭代：插入迭代 7～10、原迭代 7、8 順延為 11、12；補上迭代 7～10 的實作結果，4.7 標為完成，3.13、3.14 各補一段實作說明，8.2 記錄介面技術識別由 22 筆降到 0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| [0916](https://94sh09sh19sh.github.io/hd-docs/0916/requirements/implementation-spec/) | 2026-09-16 | 改版為 v2.0 並補上迭代 4～6 的實作結果：需求總數更正為 60，4.3、4.4 節補上迭代 5、6 的實作結果與三處暫代值的處理方式；架構圖與部署決策同步更新                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| [0909](https://94sh09sh19sh.github.io/hd-docs/0909/requirements/implementation-spec/) | 2026-09-09 | 首次定版                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
