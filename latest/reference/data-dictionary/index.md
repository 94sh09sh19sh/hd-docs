# 血液透析平板照護輔助系統 — 資料字典

**範圍**：目前資料庫實際蒐集的全部資料 — 112 張表、1204 個欄位、44 個 migration（`init`、`iteration3_closed_network`、`iteration4_ai_content`、`iteration5_help_resolution_shifts_baseline`、`iteration6_carousel_file_import`、`iteration7_update_runs`、`iteration9_navigation_content`、`iteration9_help_category_label`、`iteration10_kiosk_foreground`、`iteration12_kiosk_shell_version`、`iteration14_beds`、`iteration15_hospital_api`、`iteration17_marquee_approval`、`iteration17_7_device_targets`、`iteration17_8_nursing_record_format`、`iteration18_rule_engine`、`iteration18_1_rule_gate`、`iteration19_performance_rewards_external`、`iteration20_gamification_existing`、`iteration21_garden_gifts_shared`、`iteration22_mahjong_trends`、`iteration23_memory_album`、`iteration24_seed_bag_visitors`、`iteration25_emergency_quick_view`、`iteration26_1_dashboard_data`、`iteration26_3_handler_declarations`、`iteration27_1_patient_task_timing`、`iteration28_export_runs`、`iteration29_connect_dots`、`iteration30_4_connect_dots_part_b`、`iteration31_connect_dots_norm`、`iteration32_hospital_files`、`iteration32_1_stale_alert_hours`、`iteration33_help_countdown`、`iteration34_push_to_talk`、`iteration35_bedside_transcript`、`iteration36_feedback_form_url`、`iteration38_export_hb_compatible`、`iteration44_nurse_session_activity`、`iteration45_data_guard`、`iteration45_hospital_sync`、`iteration45_ai_game`、`iteration46_query_indexes`、`iteration46_reward_period_counts`）

**來源**：`apps/api/prisma/schema.prisma`、`apps/api/prisma/migrations/`、`packages/shared/src/constants.ts`、`packages/shared/src/platform.ts`、`packages/shared/src/education.ts`、`packages/shared/src/nursing.ts`、`packages/shared/src/operations.ts`、`packages/shared/src/carousel.ts`、`packages/shared/src/rules.ts`、`packages/shared/src/gamification.ts`、`packages/shared/src/mahjong.ts`、`packages/shared/src/patient-detail.ts`、`packages/shared/src/album.ts`、`packages/shared/src/connect-dots.ts`、`packages/shared/src/performance.ts`、`packages/shared/src/bedside.ts`、`packages/shared/src/data-export.ts`（匯出分類）；1205 迭代 46 起只有後端用的值搬到 `packages/shared/src/server/` 底下的同名檔（`performance.ts`、`rules.ts`、`operations.ts`、`platform.ts`，由 `@hd/shared/server` 匯入），只給舊紀錄還原用的版本字串在 `apps/api/src/modules/content/content-defaults.ts`

**環境**：SQLite 單一檔案。開發階段在開發者本機、專案目錄外；正式部署在院內伺服器的本機磁碟。見《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》

## 摘要

- 目前資料庫實際蒐集的全部資料：112 張表、1204 個欄位、44 個遷移（迭代 27.1 與 32.1 的兩個只改兩個營運參數的值，不動欄位；迭代 36 只在 `operational_settings` 加一欄；迭代 38 只在 `export_runs` 加兩欄；迭代 44 只在 `nurse_sessions` 加一欄；迭代 45 加一張 `dialysis_vital_revisions`、在五張表加七欄、加三個唯一索引，其中兩個是只寫在遷移裡的部分唯一索引；迭代 46 在九張表加 11 個查詢用索引、在 `reward_periods` 加兩欄）；寫的是現況，與 `schema.prisma` 不一致時以後者為準
- 每個欄位兩欄說明：給人看的（在真實世界是什麼、為什麼蒐集）、給 Agent 的（合法值、誰填、動了會踩到什麼）；1027 起每欄多一格「匯出分類」（研究用資料取出時怎麼處理，第三十一章）
- 第一～五章是核心：帳號與憑證、主檔、排班與綁定、病人自述內容、稽核軌跡
- 第六章起依迭代分章，從迭代 3 的系統治理一路到第三十四章迭代 35 的床邊對話記錄與護理人員錄音同意；迭代 31 的常模對照寫在第二十一章（規則引擎）與第二章（病人的教育年數）
- 有兩列不是人的帳號（「院方資料同步」「隨版本帶入」），登入不了，不要刪、不要改狀態
- 附錄 A 寫資料不流向哪裡，附錄 B 是 Agent 動 schema 前的自我檢查；改欄位前先讀《資料庫使用規範》第 6 條與第 16 條

______________________________________________________________________

## 0. 怎麼讀這份文件

每張表的欄位清單都有**兩欄說明**，寫給兩種不同的讀者：

| 欄位                          | 寫給誰                      | 回答什麼問題                                                                                                                                                                          |
| ----------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **給人看的說明**              | 臨床端、專案管理、接手的人  | 這個欄位在真實世界裡是什麼？**為什麼要蒐集它？**                                                                                                                                      |
| **給 Agent 的說明**           | AI coding agent、寫程式的人 | 合法值有哪些？誰負責填？不變條件是什麼？**動這個欄位會踩到什麼？**                                                                                                                    |
| **匯出分類**（1027，迭代 28） | 取資料的人、院方            | 研究與後續計畫取出資料時這一欄怎麼處理：一般、直接識別、準識別、自由文字、刻意不取（第三十一章）。真本是 `packages/shared/src/data-export.ts`，這一格與它不一致時 `check:export` 會擋 |

> **給 Agent 的總則**：本文件描述的是**現況**，不是規格。若與 `schema.prisma` 不一致，以 `schema.prisma` 為準並回報本文件已過時。修改任何欄位前，先讀《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》第 6 條與第 16 條的檢查清單。

### 全表共通的設計約束

這些約束來自《資料庫使用規範》6.1。資料庫已經是 SQLite，它們的理由從「將來要遷到醫院資料庫」變成「不要被任何一種資料庫綁死」——優先權下降，但一條都不放寬：

1. **不使用 Prisma enum** — 所有列舉值都是 `TEXT`，合法值由 `@hd/shared` 常數與 class-validator 在**應用層**把關。
1. **不使用 JSON 欄位**承載結構化關聯資料 — 一律正規化成資料表與外鍵。唯一的例外是遊戲盤面快照（1010 起，規範 6.1 的例外段落與六條界線）；遊戲的資料表還沒建立，建立時在本文件逐欄寫明快照的格式與版本。
1. **不使用資料庫專屬預設值** — UUID 由 Prisma client 在應用層產生。
1. **命名**：欄位 `snake_case`，表名複數 `snake_case`。
1. **稽核欄位不因階段省略** — 誰、何時、對誰、做了什麼，設計時就納入。
1. **級聯路徑只留一條** — 多條級聯刪除路徑本身就難以推理。除了指定的那一條外鍵，其餘一律 `NO ACTION`。迭代 3 新增的五張表全部不帶級聯刪除。迭代 4 的十四張表只讓「主表 → 自己的明細」帶級聯（勾選欄位、測驗作答、回饋分數、文件段落、查詢引用），其餘一律 `NO ACTION`。迭代 5 的七張表同理：求助的後續追蹤沿用 `help_requests` 既有的那一條，床位分配與調班申請掛在 `nurse_shifts` 底下，其餘（選項清單、營運參數、成效基準）不帶任何級聯——它們是治理紀錄，成效基準更是過期就拿不到的一次性資料。迭代 6 的三張表同樣一條級聯都不帶：輪播內容與欄位對應是設定，瀏覽事件是成效資料。

另依規範 6.2：**任何劑量、體重、脫水量等臨床數值不得使用浮點數**，一律以整數最小單位或「整數＋小數位數」記錄。

### 型別對照

| 本文件寫法 | migration 宣告      | SQLite 實際儲存         | Prisma 型別 | 說明                                                        |
| ---------- | ------------------- | ----------------------- | ----------- | ----------------------------------------------------------- |
| `TEXT`     | `TEXT NOT NULL`     | TEXT                    | `String`    | 必填字串                                                    |
| `TEXT?`    | `TEXT`              | TEXT 或 NULL            | `String?`   | 選填字串                                                    |
| `BOOL`     | `BOOLEAN NOT NULL`  | INTEGER 0／1            | `Boolean`   | 必填布林，皆有 DEFAULT。程式端一律當布林用，不直接比對 0／1 |
| `TS`       | `DATETIME NOT NULL` | Prisma 寫入的毫秒時間值 | `DateTime`  | 必填時間戳，**一律以 UTC 寫入**，顯示時才轉當地時間         |
| `TS?`      | `DATETIME`          | 同上或 NULL             | `DateTime?` | 選填時間戳                                                  |
| `INT`      | `INTEGER NOT NULL`  | INTEGER                 | `Int`       | 必填整數                                                    |
| `INT?`     | `INTEGER`           | INTEGER 或 NULL         | `Int?`      | 選填整數                                                    |
| `BIGINT?`  | `BIGINT`            | INTEGER 或 NULL         | `BigInt?`   | 選填大整數；API 回應時轉成一般數字                          |

SQLite 沒有嚴格型別（未使用 STRICT 表），欄位可以塞進任何型別的值。**應用層驗證是唯一防線**，class-validator 不可省略。字串比對預設區分大小寫。

### 資料分類一覽

| 類別                                                  | 表                                                                                                                                                                                                        | 蒐集的本質                                                                                                                                                                    |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 一、帳號與登入憑證                                    | `nurses`、`nurse_sessions`                                                                                                                                                                                | 誰有權操作系統，以及他現在持有哪張有效的通行證                                                                                                                                |
| 二、主檔                                              | `patients`、`devices`                                                                                                                                                                                     | 系統管理的實體：人與平板                                                                                                                                                      |
| 三、排班與綁定                                        | `treatment_sessions`、`device_bindings`                                                                                                                                                                   | 系統核心：哪台平板在哪個時段屬於哪位病人                                                                                                                                      |
| 四、病人自述內容                                      | `symptom_reports`、`symptom_answers`、`help_requests`                                                                                                                                                     | 病人自己填的、自己按的 — **全部是自述，不含任何系統推論**                                                                                                                     |
| 五、稽核軌跡                                          | `audit_logs`                                                                                                                                                                                              | 所有類別發生的每一次操作留下的不可否認紀錄                                                                                                                                    |
| 六、系統治理（迭代 3）                                | `feature_flags`、`ai_invocations`、`backup_runs`                                                                                                                                                          | 哪些功能開著、AI 被呼叫過幾次送了什麼、資料庫有沒有備份                                                                                                                       |
| 七、院方臨床數值（迭代 3）                            | `clinical_value_imports`、`clinical_values`                                                                                                                                                               | 院方提供的少數臨床數值，以及它們從哪裡、什麼時候、由誰匯入                                                                                                                    |
| 八、背景佇列（迭代 4）                                | `ai_jobs`                                                                                                                                                                                                 | 「可以等」的 AI 生成工作排在哪、做到哪、成功或為什麼失敗                                                                                                                      |
| 九、衛教、測驗與病人回饋（迭代 4）                    | `education_contents`、`education_completions`、`quiz_attempts`、`quiz_answers`、`feedback_responses`、`feedback_answers`                                                                                  | AI 產生、護理師核可的衛教內容；病人讀了什麼、答對了什麼、自己填的心情與滿意度                                                                                                 |
| 十、護理記錄與計算（迭代 4）                          | `nursing_records`、`nursing_record_fields`、`nursing_record_sections`（1010 迭代 17.8）、`adequacy_calculations`                                                                                          | 護理師簽核的記錄與它的起點（預填文字或 AI 初稿）；依公式算出的透析適足性                                                                                                      |
| 十一、SOP 文件與查詢（迭代 4）                        | `sop_documents`、`sop_sections`、`sop_queries`、`sop_query_citations`                                                                                                                                     | 查詢範圍內的文件原文，以及每一次查詢引用了哪幾段                                                                                                                              |
| 十二、求助處理與可設定的暫代值（迭代 5）              | `help_resolution_options`、`operational_settings`、`help_request_follow_ups`                                                                                                                              | 求助結案時選的是哪一項處理方式與結果、那份清單本身、以及外部答覆未到前的各項暫定參數                                                                                          |
| 十三、護理師班表與成效基準（迭代 5）                  | `nurse_shifts`、`shift_bed_assignments`、`shift_change_requests`、`baseline_measurements`                                                                                                                 | 誰上哪一班、負責哪幾床、調班的來龍去脈；以及系統啟用前的人工量測結果                                                                                                          |
| 十四、閒置輪播與檔案匯入（迭代 6）                    | `carousel_items`、`carousel_view_events`、`import_field_mappings`                                                                                                                                         | 衛教與公告播什麼（1005 起在跑馬燈播）、哪一類內容有播到、匯入檔案的欄位怎麼對上                                                                                               |
| 十五、版本更新紀錄（迭代 7）                          | `update_runs`                                                                                                                                                                                             | 每一次版本更新前備份了什麼、驗證還原成不成功、套用了哪幾個遷移、誰執行的                                                                                                      |
| 十六、導覽版位與內容資料化（迭代 9）                  | `nav_placement_settings`、`help_categories`、`help_request_methods`、`questionnaire_*`、`quiz_*`、`feedback_form_*`、`symptom_answer_options`                                                             | 哪些功能出現在哪裡；病人與護理師看到的選項與題目是什麼，以及它們改過幾版                                                                                                      |
| 十七、床位圖（迭代 14）                               | `beds`、`carousel_item_targets`、`carousel_item_device_targets`（1007 迭代 17.7；另有 `devices.bed_no`）                                                                                                  | 透析室有哪幾床、每台平板貼在哪一床、哪則輪播內容（1005 起是跑馬燈內容）只在哪幾床、哪幾台平板播                                                                               |
| 十八、院方 API 介接（迭代 15；迭代 32 改讀檔）        | `hospital_api_fetch_runs`、`dialysis_vital_records`、`hospital_lab_read_runs`（迭代 32）、`dialysis_vital_revisions`（迭代 45）                                                                           | 每一次抓院方 API 的結果；有綁定平板的病人在透析中的血壓、脈搏與脫水量；院方更正前的那一版                                                                                     |
| 十九、「本次透析」面板與跑馬燈（迭代 16）             | 沒有新表（讀 `dialysis_vital_records`、`clinical_values`、`carousel_items`）                                                                                                                              | 病人平板上的兩張圖、五個數字與一條跑馬燈，各從哪裡來                                                                                                                          |
| 二十、跑馬燈內容的 AI 草稿與核准（迭代 17）           | 沒有新表（`carousel_items` 加七欄）                                                                                                                                                                       | 跑馬燈的每一則是誰生成、從哪個主題或事由來、誰核准、什麼時候上架                                                                                                              |
| 二十一、規則引擎與三項高風險功能（迭代 18）           | `rule_definitions`、`rule_versions`、`rule_version_parameters`、`rule_evaluations`、`rule_evaluation_inputs`、`rule_evaluation_reviews`、`rule_gate_changes`（1010 迭代 18.1）                            | 判斷規則與它的每一版、每一次比對引用了什麼、誰檢視過、書面確認閘門的登記                                                                                                      |
| 二十二、管理儀表板、獎勵制度與對外揭露（迭代 19）     | `metric_definitions`、`metric_snapshots`、`reward_rules`、`reward_periods`、`reward_scores`、`score_disputes`、`nurse_skill_tags`、`external_reports`、`external_report_metrics`、`external_report_items` | 指標怎麼算、每天全單位與各班的值；計分規則、期間、結算的計分與更正；誰有哪些技能；哪些聚合數字經誰核准離開醫院。**沒有總分、沒有排名、沒有同時掛護理師與病人的表**            |
| 二十三、平板現有功能的遊戲化（迭代 20）               | `peer_tip_presets`、`peer_tip_submissions`、`nurse_replies`（另有 `carousel_items.peer_tip_preset_id`）                                                                                                   | 病人能選的預設小撇步、誰在哪一次透析選了哪一則、護理師回的貼圖與預設回覆與病人什麼時候看到。**沒有任何自由文字欄**                                                            |
| 二十四、透析小花園、送花、共同花園（迭代 21）         | `game_saves`、`game_events`、`garden_collection`、`flower_gifts`、`shared_gardens`、`shared_garden_plots`                                                                                                 | 每位病人每款遊戲的盤面快照（**JSON 的唯一例外**）、每一步的操作紀錄、圖鑑、送給護理站的花、每一班每個月的共同花園與格子。**送花沒有收花的護理師、共同花園的格子沒有種花的人** |
| 二十五、麻將連連看與狀態評估彙整（迭代 22）           | 沒有新表（`game_events` 加十二欄；`game_saves` 多一款 `MAHJONG`）                                                                                                                                         | 麻將的每一步：第幾桌、哪兩張、找到一對花了多久、點的位置離牌心多遠、是不是提示的那一對、這一步完成了整桌。**狀態評估彙整讀的時候才算，不存陳述**                              |
| 二十六、老台灣記憶相簿（迭代 23）                     | `album_cards`、`album_card_versions`、`album_card_options`、`album_responses`（`game_saves` 多一款 `ALBUM`）                                                                                              | 圖卡與每一版的字、選項；每看完一張選了什麼、點了哪些貼紙、有沒有跳過、看的是第幾版。**「想起某個人」不進任何彙總；沒有護理師欄位**                                            |
| 二十七、種子袋、小訪客與兩個圖鑑（迭代 24.4）         | `garden_visitors`（另有 `game_events.visitor_code`；花園快照第 2 版）                                                                                                                                     | 這一次療程種了幾顆、在等的小訪客、第一次點開某一種訪客的時間。**相簿圖鑑從作答算，不另存**                                                                                    |
| 二十八、床邊前速覽與求助處置記錄（迭代 25）           | `dialysis_session_settings`（另有 `dialysis_vital_records` 加四欄、`nursing_records.source_help_request_id`）                                                                                             | 護理師去床邊之前要看的透析設定與機器量測；結案那一下建好的護理紀錄草稿來自哪一則求助。**只給護理端看，不上病人平板**                                                          |
| 二十九、儀表板的資料補齊與對外報表的修正（迭代 26.1） | `device_connection_gaps`、`metric_definition_changes`、`external_report_suppressions`、`external_report_baselines`（另有 `external_reports` 加兩欄）                                                      | 平板斷線的起訖、指標從哪一天起開始記或改了意思、對外報表沒有呈現的那幾格與原因、產生當下抄的一份基準                                                                          |
| 三十、處理者指名與名冊身分（迭代 26.3）               | `handler_declarations`（另有 `nurses.roster_added_by_id`、`nurses.status` 兩個新值）                                                                                                                      | 接手、結案、簽核、審閱、完成追蹤的那一件事是哪一位護理師做的（不是誰的帳號開著）；沒有帳號的支援人力                                                                          |
| 三十一、資料取出紀錄與匯出分類（迭代 28）             | `export_runs`                                                                                                                                                                                             | 每一次研究用資料取出：範圍、等級、用途、核准文號、經手人、每張表筆數與雜湊。**取出指令不寫資料庫，紀錄由後端收進來**                                                          |
| 三十二、連點成畫（迭代 29）                           | `connect_dots_boards`、`connect_dots_taps`（`game_saves` 多一款 `CONNECT_DOTS`）                                                                                                                          | 每一盤的版面代號、療程第幾分鐘、完成時間、錯點次數、有沒有中斷；每一下的落點、應點與點到的號碼、離圓心多遠、離上一下多久。**沒有血壓、體重、脫水量；病人端不顯示任何一筆**    |

### 每張表都有的三個欄位

以下三個欄位在多數表重複出現，個別表的欄位清單中不再逐一解釋：

| 欄位         | 型別   | 給人看的說明                                       | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------ | ------ | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`         | `TEXT` | 這筆資料的唯一識別碼，系統內部使用，不對使用者顯示 | UUID v4 字串，主鍵。**由 Prisma client 在應用層產生**（`@default(uuid())`），不是資料庫函式                                                                                                                                                                                                                                                                                                                                             |
| `created_at` | `TS`   | 這筆資料被建立的時間                               | `DEFAULT CURRENT_TIMESTAMP`，寫入時不要手動指定                                                                                                                                                                                                                                                                                                                                                                                         |
| `updated_at` | `TS`   | 這筆資料最後一次被修改的時間                       | Prisma `@updatedAt` 自動維護。**只有會被更新的表才有這欄** — 事實紀錄（`symptom_reports`、`symptom_answers`、`audit_logs`）與迭代 3 的五張治理表刻意沒有這欄。迭代 4 只有會隨審閱、簽核改變狀態的 `education_contents`、`nursing_records` 有這欄。迭代 5 為 `help_resolution_options`、`nurse_shifts`、`shift_change_requests` 三張會被改動的表保留這欄；`operational_settings.updated_at` 例外——它**刻意可為空**，空代表「從未被改過」 |

______________________________________________________________________

## 一、帳號與登入憑證

### `nurses` — 護理端使用者（13 欄；迭代 26.3 加 1 欄，見第三十節）

**蒐集的意義**：本系統的所有寫入操作都必須追溯到一個具名的護理人員（SRS 4.1）。這張表就是「具名」的來源 — 沒有這張表，稽核軌跡上的每一筆都會變成匿名操作，整個資料治理設計就失效了。

病人**不在這張表裡**，病人不登入（SRS 4.3）。醫院管理層與稽核角色的帳號也在這張表，以 `role` 區分。

**1005 迭代 15 起多一列不是人的帳號**：`work_id` 為 `SYSTEM-HOSPITAL-SYNC`、顯示名稱「院方資料同步」。院方 API 自動建立療程、接上平板、寫入臨床數值時，那幾張表的「建立者」欄位是必填的護理師外鍵，由這一列承擔。它**登入不了**（狀態 `SUSPENDED`、密碼是當場產生又丟掉的亂數），帳號清單、審核清單與「資料庫裡有沒有使用者」（初始最高權限帳號的建立條件）都不算它；畫面與稽核顯示「院方資料同步」，不顯示它的帳號識別字。 ⛔ 不要刪它、不要改它的狀態——同步會在下次啟動時找不到它而再建一列。

**1005 迭代 17 起再多一列**：`work_id` 為 `SYSTEM-RELEASE-CONTENT`、顯示名稱「隨版本帶入」。隨版本帶進院內的跑馬燈衛教草稿（`carousel_items.source = BUNDLED`）首次啟動匯入時，`created_by_id` 由這一列承擔。規則與「院方資料同步」完全相同：登入不了、不算人、畫面顯示「隨版本帶入」。

| 欄位                       | 型別          | 給人看的說明                                                                                                                                | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                             | 匯出分類 |
| -------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                       | `TEXT`        | 帳號的內部識別碼                                                                                                                            | 主鍵，見上方共通欄位                                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `work_id`                  | `TEXT` UNIQUE | 護理人員的**工作識別碼**，也就是登入時輸入的帳號。蒐集它是因為稽核軌跡必須對得上醫院的人事編制，而不是一個系統自己發明的流水號              | 唯一鍵。登入查詢的入口。**不要**用 `id` 當登入帳號。SQLite 字串比對區分大小寫                                                                                                                                                                                                                                                                                                                               | 直接識別 |
| `display_name`             | `TEXT`        | 顯示名稱，護理站主控台上看到的名字                                                                                                          | 僅供顯示。測試環境為 faker 合成資料                                                                                                                                                                                                                                                                                                                                                                         | 直接識別 |
| `password_hash`            | `TEXT`        | 密碼的雜湊值。**系統不儲存密碼明文**                                                                                                        | bcrypt 雜湊。⛔ **禁止**改用任何第三方託管身分服務（《資料庫使用規範》第 3 條）。⛔ 禁止出現在任何 API 回應或 log 中                                                                                                                                                                                                                                                                                        | 刻意不取 |
| `role`                     | `TEXT`        | 角色，決定這個人能做什麼：最高權限、護理站管理者、護理長、一般護理師，以及兩個唯讀角色——醫院管理層、稽核                                    | 合法值 `SUPER_ADMIN` / `NURSE_MANAGER` / `NURSE_LEAD` / `NURSE` / `HOSPITAL_VIEWER` / `AUDITOR`，1011 迭代 22 起多 `SOCIAL_WORKER`（社工）/ `PHYSICIAN`（醫師）兩個唯讀角色（只看得到病人詳細資訊與狀態評估彙整，每一次調閱寫稽核），定義於 `@hd/shared` 的 `NurseRole`。⛔ 權限判斷寫在後端守衛與 service 層（第 4 條）。唯讀角色由全域守衛**預設全擋**，只放行標示 `@AllowReadOnlyRoles()` 的端點。有索引 | 一般     |
| `status`                   | `TEXT`        | 帳號狀態。新註冊的人是「待審核」，要由有權限的人核准才能用；也可以被駁回或停權。1018 起另有「名冊身分」與「待確認的名冊身分」（見第三十節） | 合法值 `PENDING` / `ACTIVE` / `REJECTED` / `SUSPENDED` / `ROSTER` / `ROSTER_PENDING`（後兩個迭代 26.3），見 `NurseStatus`。**只有 `ACTIVE` 能通過 `NurseAuthGuard`**。有索引                                                                                                                                                                                                                                | 一般     |
| `can_approve_nurses`       | `BOOL`        | 是否被單獨授予「審核他人註冊」的權限。這是為了讓最高權限帳號能把審核工作分出去，而不必把整個管理權限一起給出去                              | `DEFAULT false`。與 `role` **正交** — 一個 `NURSE` 也可以有這個權限。唯讀角色一律為 `false`，後端拒絕授予。授予／收回都要寫 `NURSE_PERMISSION_GRANTED` / `_REVOKED` 稽核                                                                                                                                                                                                                                    | 一般     |
| `password_change_required` | `BOOL`        | 是否強制下次登入要改密碼。用於初始帳號與管理員重設密碼後                                                                                    | `DEFAULT false`。為 `true` 時前端只顯示改密碼畫面                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `approved_by_id`           | `TEXT?`       | **是誰核准這個帳號的**。蒐集它是因為「授權可追溯到哪一位護理師核准」是 SRS 4.1 的明文要求                                                   | 自關聯外鍵 → `nurses.id`，`ON DELETE NO ACTION`。`PENDING` 狀態時為 NULL                                                                                                                                                                                                                                                                                                                                    | 一般     |
| `approved_at`              | `TS?`         | 核准的時間                                                                                                                                  | 與 `approved_by_id` 同時寫入，不要只填其中一個                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `last_login_at`            | `TS?`         | 最後一次成功登入的時間。用於辨識長期未使用而該停權的帳號                                                                                    | 只在登入**成功**時更新。失敗不動這欄（失敗記在 `audit_logs`）                                                                                                                                                                                                                                                                                                                                               | 一般     |
| `created_at`               | `TS`          | 註冊申請送出的時間                                                                                                                          | 見共通欄位                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `updated_at`               | `TS`          | 帳號資料最後修改時間                                                                                                                        | 見共通欄位                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |

**索引**：`work_id`（唯一）、`status`、`role`

**被參照**：`nurse_sessions`、`treatment_sessions.created_by_id`、`device_bindings.bound_by_id`／`released_by_id`、`help_requests.acknowledged_by_id`／`resolved_by_id`、`audit_logs.actor_nurse_id`、`feature_flags.changed_by_id`、`ai_invocations.actor_nurse_id`、`backup_runs.initiated_by_id`、`clinical_value_imports.imported_by_id`；迭代 4：`ai_jobs.requested_by_id`、`education_contents.requested_by_id`／`reviewed_by_id`、`nursing_records.created_by_id`／`signed_by_id`、`adequacy_calculations.calculated_by_id`、`sop_queries.asked_by_id`；迭代 5：`help_requests.arrived_by_id`、`help_request_follow_ups.created_by_id`／`closed_by_id`、`operational_settings.updated_by_id`、`nurse_shifts.nurse_id`／`created_by_id`、`shift_bed_assignments.assigned_by_id`、`shift_change_requests.requested_by_id`／`proposed_nurse_id`／`decided_by_id`、`baseline_measurements.recorded_by_id`

______________________________________________________________________

### `nurse_sessions` — 已核發的登入憑證（10 欄）

**蒐集的意義**：JWT 本身是無狀態的，簽出去就收不回來。但本系統需要在「改密碼」「降權」「停權」時**立刻讓已核發的 token 失效**。這張表存的就是每一張已核發 token 的留底，讓後端能主動作廢。同時它也記錄登入來源的 IP 與裝置，作為非預期存取的追查依據。

| 欄位               | 型別          | 給人看的說明                                                | 給 Agent 的說明                                                                                                                                                                                                                                                                                                  | 匯出分類 |
| ------------------ | ------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`        | 這筆憑證紀錄的內部識別碼                                    | 主鍵                                                                                                                                                                                                                                                                                                             | 一般     |
| `nurse_id`         | `TEXT`        | 這張憑證是發給哪一位護理人員的                              | 外鍵 → `nurses.id`，**`ON DELETE CASCADE`**（本表唯一的級聯來源）。有索引                                                                                                                                                                                                                                        | 一般     |
| `token_id`         | `TEXT` UNIQUE | 憑證的序號。系統靠比對這個序號來判斷一張 token 是否仍然有效 | JWT 的 `jti` claim。`NurseAuthGuard` 每次驗證都查這張表。⛔ **不存 token 本身**，只存 jti                                                                                                                                                                                                                        | 刻意不取 |
| `issued_at`        | `TS`          | 核發時間                                                    | `DEFAULT CURRENT_TIMESTAMP`                                                                                                                                                                                                                                                                                      | 一般     |
| `expires_at`       | `TS`          | 到期時間。過了就要重新登入                                  | 有索引，供批次清理過期紀錄。判定失效時 `expires_at` 與 `revoked_at` **兩者都要檢查**。1204 迭代 44 起每天 3 點刪掉到期超過 7 天的列（`NURSE_SESSION_RETENTION_DAYS`），這是本表唯一會刪列的地方                                                                                                                  | 一般     |
| `revoked_at`       | `TS?`         | 被提前作廢的時間。NULL 代表未被作廢                         | 作廢是寫入這欄，**不是刪除該列** — 刪除會讓作廢這件事本身失去紀錄（到期超過 7 天後才由上一列說的清理刪掉）                                                                                                                                                                                                       | 一般     |
| `revoked_reason`   | `TEXT?`       | 作廢的原因（登出、改密碼、權限異動、閒置逾時等）            | 自由文字。與 `revoked_at` 同時寫入                                                                                                                                                                                                                                                                               | 一般     |
| `ip_address`       | `TEXT?`       | 登入來源的 IP。用於事後追查非預期的存取                     | 選填，取自請求標頭。院內網路環境下為內網位址                                                                                                                                                                                                                                                                     | 準識別   |
| `user_agent`       | `TEXT?`       | 登入所用的瀏覽器／裝置資訊。同樣用於追查                    | 選填，原樣記錄不解析                                                                                                                                                                                                                                                                                             | 準識別   |
| `last_activity_at` | `TS?`         | 這張憑證最後一次被用來發請求的時間                          | **1204 迭代 44**（遷移 `iteration44_nurse_session_activity`，只加這一欄）：`NurseAuthGuard` 節流寫入（最多每 60 秒一次，輪詢也算）；距今超過 `NURSE_SESSION_IDLE_TIMEOUT`（預設 30 分鐘）就作廢、理由寫閒置逾時、回 401。NULL 代表核發後還沒寫過，以 `issued_at` 計；升級前已核發的列也是 NULL，照樣受閒置上限管 | 一般     |

**索引**：`token_id`（唯一）、`nurse_id`、`expires_at`

**注意**：本表沒有 `updated_at` — 憑證紀錄只會被「作廢」一次，狀態變化由 `revoked_at` 表達；迭代 44 起另外節流更新 `last_activity_at`，那不是狀態變化。

______________________________________________________________________

## 二、主檔

### `patients` — 病人（13 欄）

**蒐集的意義**：綁定、排班、症狀回報、求助全部要指向一個明確的病人。這張表刻意**只存識別與基本人口學資料，不存臨床數值**。院方提供的少數臨床數值（理想體重、Kt/V 等）另存於第七類的 `clinical_values`，每一筆都帶資料時間與來源批次。

> ⚠️ **測試資料鐵則**：開發者本機不是院內環境，《資料庫使用規範》第 10 條**絕對禁止**在此放入任何接近真實病人的可識別資訊。現行測試資料由 `prisma/seed.ts` 以 `fakerZH_TW` 產生 8 筆全合成資料。

| 欄位                      | 型別                | 給人看的說明                                                                                                                                                                                  | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                    | 匯出分類 |
| ------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                      | `TEXT`              | 病人的內部識別碼                                                                                                                                                                              | 主鍵。**跨表一律用這個**，不要用病歷號串接                                                                                                                                                                                                                                                                                                                         | 一般     |
| `medical_record_no`       | `TEXT` UNIQUE       | 病歷號。護理師在主控台上是用這個找病人的，蒐集它是為了讓系統對得上醫院既有的病人識別方式                                                                                                      | 唯一鍵。測試環境格式固定為 `HD-TEST-0001`。⛔ 產生測試資料時**只能**用這個合成格式。AI 閘道以 `HD-TEST-` 前綴判定合成資料，**無法證明是合成資料者一律視為真實病人資料**（`isSyntheticMedicalRecordNo`）。取出時（迭代 38）：假名化級加 `--hb-compatible` 時這一欄換成和實驗室 Hb 資料相同的代號，而不是 `ps-` 代號；只有 1～8 位純數字換得了，有一位不合就整次不取 | 直接識別 |
| `display_name`            | `TEXT`              | 病人姓名，護理站畫面與平板歡迎畫面上顯示                                                                                                                                                      | ⛔ 測試環境必為 faker 假名。送進 AI 流程前一律由去識別化移除                                                                                                                                                                                                                                                                                                       | 直接識別 |
| `birth_date`              | `TS?`               | 出生日期。臨床上用於基本身分核對                                                                                                                                                              | 選填。只有日期有意義，時間部分忽略                                                                                                                                                                                                                                                                                                                                 | 準識別   |
| `gender`                  | `TEXT?`             | 性別                                                                                                                                                                                          | 選填。seed 產生 `'M'` / `'F'`，**應用層目前未強制列舉**，屬已知粗糙處                                                                                                                                                                                                                                                                                              | 準識別   |
| `note`                    | `TEXT?`             | 備註欄，護理端自由填寫                                                                                                                                                                        | 自由文字。⛔ 不要用它承載結構化資料（違反 6.1）— 需要結構就開欄位或開表。測試資料一律標註「合成測試資料，非真實病人」                                                                                                                                                                                                                                              | 自由文字 |
| `active`                  | `BOOL`              | 這位病人是否仍在本中心接受治療。轉院或結案的病人設為否，但資料保留                                                                                                                            | `DEFAULT true`。有索引。**停用是設 false，不是刪除** — 刪除會連帶影響歷史綁定與稽核                                                                                                                                                                                                                                                                                | 一般     |
| `preferred_device_id`     | `TEXT?` → `devices` | （迭代 15）~~**配給這位病人的平板**。院方資料判定透析開始時，系統就以這一台自動開始這次療程；護理師每位病人只配一次~~ **1006（迭代 17.1）起不再使用**：平板每次透析由護理師配，不長期配給病人 | `ON DELETE NO ACTION`，有索引。**程式不讀不寫**，欄位留著不刪（只做加法），已經填過的值不清；共用型別 `PatientSummary` 已沒有這個欄位。舊的 `PATIENT_PREFERRED_DEVICE_SET` 稽核照舊查得到，不會再產生新的                                                                                                                                                          | 一般     |
| `education_years`         | `INT?`              | （1028 迭代 31）**教育年數**。連點成畫常模對照依年齡與教育程度分組，院方資料沒有這一欄，由護理端在病人趨勢「判斷輔助」那張卡登記                                                              | 0～30 的整數，空值＝沒填。只有常模對照讀它（`RulesService.loadContext`）；沒填時，分教育程度的年齡組不比對。院方資料同步不碰這一欄。每一次登記寫 `PATIENT_EDUCATION_UPDATED`（前後的值）；已經比對過的那一則不改（比對時的值留在 `rule_evaluation_inputs`）                                                                                                        | 準識別   |
| `education_updated_by_id` | `TEXT?` → `nurses`  | （迭代 31）最近一次登記教育年數的人                                                                                                                                                           | `ON DELETE NO ACTION`。以 `ADD COLUMN … REFERENCES` 加上，不重建表                                                                                                                                                                                                                                                                                                 | 一般     |
| `education_updated_at`    | `TS?`               | （迭代 31）最近一次登記教育年數的時間                                                                                                                                                         | 清掉教育年數也會更新這兩欄                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `created_at`              | `TS`                | 建檔時間                                                                                                                                                                                      | 見共通欄位                                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `updated_at`              | `TS`                | 最後修改時間                                                                                                                                                                                  | 見共通欄位                                                                                                                                                                                                                                                                                                                                                         | 一般     |

**1005 迭代 15 起，接了院方 API 的環境病人主檔由院方資料自動建立與更新**：以病歷號對應，沒有就建立、有就以院方資料為準更新姓名、性別（院方的「男」「女」轉成 `M`／`F`）、生日；寫 `PATIENT_CREATED`／`PATIENT_UPDATED`，操作者「院方資料同步」。院方資料的病歷號是 8 碼數字，不是 `HD-TEST-` 格式——**接院方 API 的只有院內主機**，開發機接的模擬院方 API 用 `99` 開頭的虛構病歷號。

**索引**：`medical_record_no`（唯一）、`active`、`preferred_device_id`

**被參照**：`treatment_sessions`、`device_bindings`、`symptom_reports`、`help_requests`、`audit_logs`、`ai_invocations`、`clinical_values`；迭代 4：`ai_jobs`、`education_contents`、`education_completions`、`quiz_attempts`、`feedback_responses`、`nursing_records`、`adequacy_calculations`

______________________________________________________________________

### `devices` — 病人端平板（18 欄）

**蒐集的意義**：透析中心共 15 台平板（SRS 第 9 章）。平板**沒有病人登入機制**，它憑什麼證明自己是「3 號床那台」？靠的就是這張表裡的序號與 API 金鑰雜湊。這張表同時記錄 MDM（行動裝置管理）狀態，因為平板是共用裝置，必須能遠端鎖定與限制為單一 App。

| 欄位                     | 型別           | 給人看的說明                                                                                                | 給 Agent 的說明                                                                                                                                                                                                                                                                                             | 匯出分類 |
| ------------------------ | -------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                     | `TEXT`         | 平板的內部識別碼                                                                                            | 主鍵                                                                                                                                                                                                                                                                                                        | 一般     |
| `serial_no`              | `TEXT` UNIQUE  | 平板序號。護理師在主控台上是靠這個認出「哪一台」，稽核紀錄也是靠這個追溯                                    | 唯一鍵。平板每次請求都用 `x-device-serial` 標頭帶上（`DEVICE_SERIAL_HEADER`）。SRS 4.3 步驟 9 明列為必要稽核欄位                                                                                                                                                                                            | 一般     |
| `label`                  | `TEXT`         | 給人看的標籤，例如床號或位置。序號不好記，這欄是實際貼在機器上的名字                                        | 僅供顯示，不參與任何邏輯判斷                                                                                                                                                                                                                                                                                | 直接識別 |
| `status`                 | `TEXT`         | 平板目前的狀態：可用、使用中、已報廢                                                                        | 合法值 `AVAILABLE` / `BOUND` / `RETIRED`（`DeviceStatus`）。有索引。⚠️ `schema.prisma` 註解另列了 `LOCKED`，**那是過時的註解**，以 `@hd/shared` 常數為準                                                                                                                                                    | 一般     |
| `api_key_hash`           | `TEXT`         | 平板身分金鑰的雜湊。平板要向後端取得綁定狀態時，必須出示金鑰證明自己是登記在案的裝置                        | SHA-256（金鑰是 256-bit 隨機值而非使用者密碼，故不需 bcrypt）。平板以 `x-device-key` 標頭送出。⛔ 明文金鑰只在註冊當下產生一次，不存入資料庫                                                                                                                                                                | 刻意不取 |
| `mdm_enrolled`           | `BOOL`         | 是否已納入行動裝置管理                                                                                      | `DEFAULT false`。本階段 MDM 只做**介面層**（《實作規格書》3.3），此欄反映的是介面層的狀態                                                                                                                                                                                                                   | 一般     |
| `mdm_enrollment_id`      | `TEXT?`        | MDM 系統給這台平板的註冊編號                                                                                | 選填。Android Enterprise 的識別碼，本階段為介面層預留                                                                                                                                                                                                                                                       | 一般     |
| `mdm_locked`             | `BOOL`         | 是否已停用（1006 以前畫面上叫「遠端鎖定」）                                                                 | `DEFAULT false`。**與 `status` 正交**，不要把兩者合併成單一狀態機。1006（迭代 17.1）起畫面上的「停用」就是這一欄（`status` 的 `RETIRED` 沒有流程會設定）；**正在服務病人的平板後端不讓停用**，停用時 `bed_no` 一併清空。稽核動作 `DEVICE_MDM_LOCKED`／`UNLOCKED` 的中文名稱改成「停用平板」「解除停用平板」 | 一般     |
| `mdm_kiosk_url`          | `TEXT?`        | Kiosk（單一 App）模式要鎖定顯示的網址                                                                       | 選填。設定時寫 `DEVICE_MDM_KIOSK_CONFIGURED` 稽核                                                                                                                                                                                                                                                           | 一般     |
| `last_seen_at`           | `TS?`          | 這台平板最後一次與後端通訊的時間。用來發現離線或故障的機器                                                  | 平板請求時更新。⚠️ 更新頻繁，避免放進頻繁查詢的交易中                                                                                                                                                                                                                                                       | 一般     |
| `kiosk_foreground`       | `BOOL?`        | 平板最後一次回報時是否停在病人端畫面上（迭代 10 逸出偵測；迭代 12 起在外殼裡是「可見而且仍釘選」）          | 空值＝從未回報（還沒裝外殼），與「已跳出」分開                                                                                                                                                                                                                                                              | 一般     |
| `kiosk_reported_at`      | `TS?`          | 最後一次收到前景回報的時間。超過 90 秒沒有回報，護理端顯示「失去回報」                                      | 每 30 秒更新一次                                                                                                                                                                                                                                                                                            | 一般     |
| `kiosk_exited_at`        | `TS?`          | 最後一次回報「離開前景」的時間。回到前景之後仍保留，答得出上一次是什麼時候跳出去的                          | 只在回報離開時更新                                                                                                                                                                                                                                                                                          | 一般     |
| `shell_version`          | `TEXT?`        | 外殼 App 最後一次回報的自身版本，例 `0.2.0`（迭代 12，FR-S14）                                              | 空值＝未回報版本（迭代 12 之前的外殼或一般瀏覽器）。不帶版本的回報不會把它洗掉                                                                                                                                                                                                                              | 一般     |
| `shell_contract_version` | `INT?`         | 外殼 App 實作的契約版本。與系統的契約版本不同時，護理端標為「版本不相容」                                   | 與 `shell_version` 同進退；「外殼過舊」由最低可用版本設定當場推算，不存欄位                                                                                                                                                                                                                                 | 一般     |
| `bed_no`                 | `TEXT?` UNIQUE | 這台平板貼在哪一床（迭代 14，簡易版床位圖）。**病人在哪一床就是看他那台平板在哪一床**，所以病人本身不存床號 | 空值＝還沒放上床位或停用後拿下。唯一（一床一台）；SQLite 允許多個空值。換床走 `POST /devices/:id/bed`，目的床有平板時兩台對調，寫 `DEVICE_BED_CHANGED`。床號要在 `beds` 的啟用清單裡                                                                                                                        | 直接識別 |
| `created_at`             | `TS`           | 建檔時間                                                                                                    | 見共通欄位                                                                                                                                                                                                                                                                                                  | 一般     |
| `updated_at`             | `TS`           | 最後修改時間                                                                                                | 見共通欄位                                                                                                                                                                                                                                                                                                  | 一般     |

**索引**：`serial_no`（唯一）、`status`、`bed_no`（唯一）

**被參照**：`device_bindings`、`symptom_reports`、`help_requests`、`audit_logs`

______________________________________________________________________

## 三、排班與綁定（系統核心）

### `treatment_sessions` — 當日排班（15 欄）

**蒐集的意義**：綁定不能憑空發生 — SRS 4.3 要求「護理師在主控台選定當日該時段的病人」才能綁定平板。這張表就是那份當日名單（FR-N01），它同時是綁定的**前置條件**與**授權範圍的邊界**：一次綁定只在它所屬的療程時段內有效。

| 欄位                    | 型別    | 給人看的說明                                                             | 給 Agent 的說明                                                                                                                                                                                                   | 匯出分類 |
| ----------------------- | ------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                    | `TEXT`  | 這筆排班的內部識別碼                                                     | 主鍵                                                                                                                                                                                                              | 一般     |
| `patient_id`            | `TEXT`  | 這個時段排的是哪位病人                                                   | 外鍵 → `patients.id`，`ON DELETE CASCADE`                                                                                                                                                                         | 一般     |
| `scheduled_date`        | `TS`    | 排班日期                                                                 | **只取日期部分**，實務上存當日 `00:00 UTC`。⚠️ 這個慣例不要改（規範 6.2 已踩過一次）；比較日期時務必正規化到同一時區（見 `common/date.util.ts`）                                                                  | 一般     |
| `shift`                 | `TEXT`  | 班別：早班、午班、晚班。透析是固定時段輪班制，同一台機器一天服務多位病人 | 合法值 `MORNING` / `AFTERNOON` / `EVENING`（`TreatmentShift`）。中文標籤在 `TREATMENT_SHIFT_LABELS`                                                                                                               | 一般     |
| `status`                | `TEXT`  | 這次療程的進度：已排定、進行中、已完成、已取消                           | 合法值 `SCHEDULED` / `IN_PROGRESS` / `COMPLETED` / `CANCELLED`（`TreatmentSessionStatus`）。與 `scheduled_date` 組成複合索引                                                                                      | 一般     |
| `started_at`            | `TS?`   | 實際上機時間。排定時間與實際時間常有落差，兩者分開記錄                   | 轉入 `IN_PROGRESS` 時寫入                                                                                                                                                                                         | 一般     |
| `ended_at`              | `TS?`   | 實際下機時間                                                             | 轉入 `COMPLETED` 時寫入。0929 起今天的療程可以**重新開啟**（誤下機），回到 `SCHEDULED` 時清為 NULL；下機時間仍留在 `audit_logs`                                                                                   | 一般     |
| `created_by_id`         | `TEXT`  | **是誰排的這個班**。稽核要求每筆資料都能追溯到具名操作者                 | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。院方資料帶進來的是「院方資料同步」那一列                                                                                                                               | 一般     |
| `created_at`            | `TS`    | 排班建立時間                                                             | 見共通欄位                                                                                                                                                                                                        | 一般     |
| `updated_at`            | `TS`    | 最後修改時間                                                             | 見共通欄位                                                                                                                                                                                                        | 一般     |
| `source`                | `TEXT`  | （迭代 15）這筆排班是護理師建的，還是院方資料帶進來的                    | 合法值 `MANUAL` / `HOSPITAL_API`（`RecordSource`），`DEFAULT 'MANUAL'`。護理師今天先拖上床的那一筆，院方資料出現之後改成 `HOSPITAL_API`、由同步接手                                                               | 一般     |
| `bed_no`                | `TEXT?` | （迭代 15）院方資料說病人在哪一床                                        | 護理師建的療程為空：病人在哪一床看他那台平板（迭代 14）。**有平板時畫面以平板所在的床為準，沒有平板時用這一欄**——沒有平板的病人也要在床位圖上                                                                     | 直接識別 |
| `expected_end_at`       | `TS?`   | （迭代 15）院方資料的透析結束時間，當「預計」用                          | ⚠️ 可能是預排值，**不拿它判定下機**（下機看結束體重）。~~療程進度條與「待確認下機」用它~~ **1007 迭代 17.5 起只記錄**：透析一律開始後四小時結束（院方硬性規定），進度與「待確認下機」都以 `started_at` 加四小時計 | 一般     |
| `nurse_modified_at`     | `TS?`   | （迭代 15）護理師改過這次療程的狀態：提前結束、取消、重新開啟、確認下機  | 有值時同步就不再動這筆的狀態，也不再自動接上平板——**護理師的更正優先**（SRS FR-S15 第 1 條界線）。只標記 `HOSPITAL_API` 的療程                                                                                    | 一般     |
| `bed_nurse_modified_at` | `TS?`   | （迭代 15）護理師把這位病人換到別床（把他的平板拖到另一床）              | 有值時同步不再依院方資料換床。與上一欄分開：換了床的病人，結束體重出現時照樣要自動下機                                                                                                                            | 一般     |

**1005 迭代 15 起院方資料判斷得出來的狀態轉換由同步完成**：當天出現在院方資料就排班（`SCHEDULED`）；開始時間已過、至少一筆紀錄就開始（`IN_PROGRESS`，`started_at` 寫院方的透析開始時間）；結束體重大於 0 就下機（`COMPLETED`）。班別依開始時間判斷（12 點前早班、17 點前午班、之後晚班，暫代值待 Q-34）；開始時間從預排值變成實際值、跨過班別界線時，**還沒開始的那一筆換班別**，不另建一筆。

**唯一約束**：`(patient_id, scheduled_date, shift)` — 同一位病人在同一天的同一班別**只能有一筆排班**，從資料庫層擋掉重複排班。

**索引**：`(scheduled_date, status)` — 供「今天還有哪些班沒開始」這類查詢使用。

______________________________________________________________________

### `device_bindings` — 裝置綁定與限時憑證（16 欄）

**蒐集的意義**：**這是整個系統的核心表。** SRS 4.3 要求綁定「病人 ID ＋ 平板序號 ＋ 當次療程時段」三者，並核發限時 Session Token。它同時回答四個問題：這台平板現在屬於誰、這個授權什麼時候失效、是誰授權的、平板端的暫存資料清乾淨了沒有。

| 欄位                   | 型別          | 給人看的說明                                                                                                             | 給 Agent 的說明                                                                                                                                                    | 匯出分類 |
| ---------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                   | `TEXT`        | 這筆綁定的內部識別碼                                                                                                     | 主鍵。`symptom_reports` 與 `help_requests` 都掛在它底下                                                                                                            | 一般     |
| `patient_id`           | `TEXT`        | 綁定的病人（三方之一）                                                                                                   | 外鍵 → `patients.id`，`ON DELETE CASCADE`。與 `status` 組成複合索引                                                                                                | 一般     |
| `device_id`            | `TEXT`        | 綁定的平板（三方之二）                                                                                                   | 外鍵 → `devices.id`，`ON DELETE CASCADE`。與 `status` 組成複合索引                                                                                                 | 一般     |
| `treatment_session_id` | `TEXT`        | 綁定的療程時段（三方之三）。少了這一項，授權就沒有時間邊界                                                               | 外鍵 → `treatment_sessions.id`，`ON DELETE CASCADE`                                                                                                                | 一般     |
| `status`               | `TEXT`        | 綁定狀態：使用中、已解除、已逾時失效                                                                                     | 合法值 `ACTIVE` / `RELEASED` / `EXPIRED`（`BindingStatus`）。與 `expires_at` 組成複合索引，供批次逾時掃描                                                          | 一般     |
| `session_token_id`     | `TEXT` UNIQUE | 核發給平板那張憑證的序號。**憑證本身不存在資料庫裡** — 明文只在核發當下送給平板一次                                      | JWT 的 `jti`。⛔ **絕對不要**把 token 明文寫進本表或 log。失效判定一律回頭比對本列的 `status` 與 `expires_at`，不是解 token 就算數                                 | 刻意不取 |
| `bound_by_id`          | `TEXT`        | **是哪一位護理師按下綁定的**。SRS 4.1 要求授權可追溯到具名的人，這欄就是那項要求的具體體現                               | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                          | 一般     |
| `bound_at`             | `TS`          | 綁定成立的時間                                                                                                           | `DEFAULT CURRENT_TIMESTAMP`                                                                                                                                        | 一般     |
| `expires_at`           | `TS`          | 授權到期時間。到點自動失效，不需人工介入                                                                                 | 綁定時依療程時段上限計算。**每次驗證都要檢查**，不能只靠 JWT 自己的 `exp`                                                                                          | 一般     |
| `released_by_id`       | `TEXT?`       | 是誰解除的。NULL 代表尚未解除，或是系統自動逾時（此時 `release_reason` 為 `TIMEOUT`）                                    | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                          | 一般     |
| `released_at`          | `TS?`         | 解除時間                                                                                                                 | 與 `status` 轉為 `RELEASED`／`EXPIRED` 同時寫入                                                                                                                    | 一般     |
| `release_reason`       | `TEXT?`       | 為什麼解除：正常下機、護理師手動提前解除、超過時間上限自動失效。三種情境的臨床意義完全不同，必須分開記錄                 | 合法值 `NORMAL_DISCHARGE` / `MANUAL_RELEASE` / `TIMEOUT`（`BindingReleaseReason`），對應 SRS 4.3 步驟 7 的三種觸發條件。中文標籤在 `BINDING_RELEASE_REASON_LABELS` | 一般     |
| `device_acked_at`      | `TS?`         | 平板**確認收到**憑證的時間。核發成功不等於平板收到，SRS 4.3 步驟 4 要求送達確認                                          | 平板回報時寫入，同時記 `DEVICE_SESSION_DELIVERED` 稽核                                                                                                             | 一般     |
| `device_cleared_at`    | `TS?`         | 平板回報**留在平板上的暫存資料已清除**的時間。這是「下一位病人不會看到上一位資料」這件事的唯一書面證據（SRS 4.3 步驟 8） | 平板回報時寫入，同時記 `DEVICE_LOCAL_DATA_CLEARED` 稽核。⚠️ 解除綁定後這欄仍為 NULL，代表清除未被確認，是需要追查的狀況                                            | 一般     |
| `created_at`           | `TS`          | 紀錄建立時間                                                                                                             | 見共通欄位                                                                                                                                                         | 一般     |
| `updated_at`           | `TS`          | 最後修改時間                                                                                                             | 見共通欄位                                                                                                                                                         | 一般     |

**索引**：`session_token_id`（唯一）、`(status, expires_at)`、`(patient_id, status)`、`(device_id, status)`、`treatment_session_id`（1205 迭代 46，稽核 DATA-O2：小花園、麻將、綁定檢查以療程找綁定，原本完全沒有索引）

**兩條不變條件**（由應用層在同一個 Serializable 交易內維護，違反時寫稽核而非拋錯）：

- 一位病人同時只能有一筆 `ACTIVE` 綁定 → 否則記 `BINDING_REJECTED_DUPLICATE_PATIENT`
- 一台平板同時只能有一筆 `ACTIVE` 綁定 → 否則記 `BINDING_REJECTED_DEVICE_BUSY`

______________________________________________________________________

## 四、病人自述內容

> ⚠️ **這一類全部是「病人自己說的」**。這幾張表**不存**風險分層、趨勢預警或嚴重度推論——那屬 FR-P03／FR-P05，**1010 迭代 18 以規則引擎實作**（0919 起編號幾度重排：7 → 11 → 15 → 18），受功能開關與書面確認閘門約束，結果另存專屬資料表（第二十一節的 `rule_evaluations`）。任何看起來像「分級」的欄位（`present`、`severity`、`routed_to`）在下方都有明確說明它為什麼**不是**臨床判斷。

### `symptom_reports` — 透析前症狀問卷送出紀錄（13 欄）

**蒐集的意義**：FR-P02。病人上機前在平板上填一份結構化問卷，護理師在主控台看到彙整結果。蒐集的重點不只是答案本身，還有「**這份答案是什麼時候填的、什麼時候到的、是不是離線補傳的**」 — 因為平板在院內可能斷線，而斷線期間的資料不能遺失也不能重複。

| 欄位                    | 型別          | 給人看的說明                                                                                         | 給 Agent 的說明                                                                                                                                              | 匯出分類 |
| ----------------------- | ------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                    | `TEXT`        | 這份問卷的內部識別碼                                                                                 | 主鍵                                                                                                                                                         | 一般     |
| `client_report_id`      | `TEXT` UNIQUE | **平板端產生的識別碼**。平板離線時會把答案暫存，連線後補傳；補傳可能重送同一份，靠這個碼認出是同一份 | 唯一鍵，**冪等保證的關鍵**。重送時應判定為重複並記 `SYMPTOM_REPORT_DUPLICATE_IGNORED`，⛔ 不要拋錯，也不要寫入第二筆                                         | 一般     |
| `patient_id`            | `TEXT`        | 這份問卷是哪位病人填的                                                                               | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `reported_at` 組成複合索引（趨勢查詢用）                                                                     | 一般     |
| `treatment_session_id`  | `TEXT`        | 屬於哪一次療程                                                                                       | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`。有索引                                                                                                | 一般     |
| `device_binding_id`     | `TEXT`        | 透過哪一次綁定送出的。這是「這份資料當時確實有合法授權」的證明                                       | 外鍵 → `device_bindings.id`，**`ON DELETE CASCADE`** — 本表**唯一**的級聯路徑，其餘外鍵一律 `NO ACTION`。有索引                                              | 一般     |
| `device_id`             | `TEXT`        | 從哪一台平板送出的                                                                                   | 外鍵 → `devices.id`，`ON DELETE NO ACTION`。與 `device_binding_id` 冗餘，但可在綁定紀錄之外獨立追溯裝置                                                      | 一般     |
| `report_type`           | `TEXT`        | 問卷類型。目前只有「透析前」一種                                                                     | 合法值目前僅 `PRE_DIALYSIS`（`SymptomReportType`）。保留欄位以便日後加透析中／後問卷                                                                         | 一般     |
| `questionnaire_version` | `TEXT`        | 填答時用的是哪一版題目。題目日後改版時，舊紀錄仍能對回當時的題目                                     | 現值 `PRE-DIALYSIS-v1`（`SYMPTOM_QUESTIONNAIRE_VERSION`）。⛔ **題目本身不進資料庫**，它是程式版本的一部分，放在 `@hd/shared` 常數。改題目時必須同時升版本號 | 一般     |
| `source`                | `TEXT`        | 是即時送出的，還是離線暫存後補傳的。護理師看到一份「兩小時前填的」問卷時，需要知道它為什麼現在才到   | 合法值 `ONLINE` / `OFFLINE_SYNC`（`SymptomReportSource`）                                                                                                    | 一般     |
| `reported_at`           | `TS`          | **病人實際在平板上填寫的時間**                                                                       | 由平板端提供。離線時會早於 `received_at`。臨床判讀應以此為準                                                                                                 | 一般     |
| `received_at`           | `TS`          | **後端收到的時間**                                                                                   | `DEFAULT CURRENT_TIMESTAMP`。與 `reported_at` 刻意分開記錄，兩者皆供稽核。⛔ 不要用其中一個蓋掉另一個                                                        | 一般     |
| `note`                  | `TEXT?`       | 病人自由補充的文字                                                                                   | 自由文字，原樣記錄。⛔ 不做任何解析、分類或摘要推論                                                                                                          | 自由文字 |
| `created_at`            | `TS`          | 紀錄寫入時間                                                                                         | 見共通欄位                                                                                                                                                   | 一般     |

**索引**：`client_report_id`（唯一）、`(patient_id, reported_at)`、`treatment_session_id`、`device_binding_id`、`(report_type, reported_at)`（1205 迭代 46，稽核 DATA-O2：成效儀表板與每日快照依期間查，不帶病人）

**注意**：本表**沒有 `updated_at`** — 送出的問卷是事實紀錄，不修改。要更正就送新的一份。

______________________________________________________________________

### `symptom_answers` — 單題作答（6 欄）

**蒐集的意義**：一份問卷有 10 題，答案沒有塞進 JSON 欄位而是正規化成獨立的列（《資料庫使用規範》6.1）。好處是可以直接查「這位病人最近五次有幾次回報水腫」，而且換到任何資料庫都不需要處理 JSON 型別差異。

| 欄位                | 型別   | 給人看的說明                                                                                                 | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                         | 匯出分類 |
| ------------------- | ------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                | `TEXT` | 這筆作答的內部識別碼                                                                                         | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                                                    | 一般     |
| `symptom_report_id` | `TEXT` | 屬於哪一份問卷                                                                                               | 外鍵 → `symptom_reports.id`，`ON DELETE CASCADE`                                                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `item_code`         | `TEXT` | 題目的識別字。10 題分別是水腫、喘、發燒、通路出血、通路紅腫痛、胸悶、頭暈、抽筋、噁心、皮膚癢                | 合法值取自 `PRE_DIALYSIS_SYMPTOM_QUESTIONS`：`EDEMA` `DYSPNEA` `FEVER` `ACCESS_BLEEDING` `ACCESS_ABNORMAL` `CHEST_DISCOMFORT` `DIZZINESS` `CRAMP` `NAUSEA` `ITCHING`。有索引。題目中文與白話說明：迭代 9 起查這份問卷當時的版本在 `questionnaire_items` 裡同一個代號的那一題（第十六章）；舊版 `PRE-DIALYSIS-v1` 的題目就是 `PRE_DIALYSIS_SYMPTOM_QUESTIONS` 同一個 `code`（後端 `content-defaults.ts` 的 `LEGACY_QUESTIONNAIRE_ITEMS` 由它寫進資料表） | 一般     |
| `answer_value`      | `TEXT` | 病人選的答案。多數題目是四級（沒有／輕微／中等／嚴重），發燒與通路出血是二選一（沒有／有）                   | 合法值 `NONE` `MILD` `MODERATE` `SEVERE` `NO` `YES`（`SYMPTOM_ANSWER_VALUES`）。**量表由題目決定**：`SEVERITY` 題只能用前四個，`YES_NO` 題只能用後兩個，對照表在 `SYMPTOM_SCALE_OPTIONS`                                                                                                                                                                                                                                                                | 一般     |
| `present`           | `BOOL` | 病人是否表示「有這個症狀」。**這只是把答案原樣轉成是／否方便計數與顯示，不是嚴重度分級，也不是任何風險判斷** | 由 `SYMPTOM_PRESENT_VALUES`（`MILD` `MODERATE` `SEVERE` `YES`）機械式推導。⛔ **禁止**在此欄之上疊加任何加權、評分或門檻邏輯 — 那屬 FR-P03 風險分層，只能經由迭代 18 的規則引擎（第二十一節）                                                                                                                                                                                                                                                           | 一般     |
| `created_at`        | `TS`   | 寫入時間                                                                                                     | 見共通欄位                                                                                                                                                                                                                                                                                                                                                                                                                                              | 一般     |

**唯一約束**：`(symptom_report_id, item_code)` — 同一份問卷的同一題只能有一個答案。

**索引**：`item_code`（跨病人的單一症狀查詢用）

**注意**：無 `updated_at`，理由同 `symptom_reports`。

______________________________________________________________________

### `help_requests` — 求助按鈕與緊急通報（30 欄；1204 迭代 45 加兩欄）

**蒐集的意義**：FR-P06（病人端求助）與 FR-N03（護理端緊急通報）是同一件事的兩端，因此共用同一筆紀錄，完整記錄從「病人按下」到「護理師處理完成」的生命週期。蒐集的重點包含**兩個時間戳的差**（按下 vs 收到）— 那是 SRS 第 6 章「五秒內送達」這條非功能需求的量測依據。

迭代 5 起，這筆紀錄的生命週期是**四段**而非三段：按下求助 → 確認通報 → 到達床邊 → 結案登記處理方式與結果（FR-N10）。中間兩段刻意分開記錄，理由見下方 `arrived_at`。

| 欄位                   | 型別          | 給人看的說明                                                                                                           | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                   | 匯出分類 |
| ---------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`        | 這筆通報的內部識別碼                                                                                                   | 主鍵                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `client_request_id`    | `TEXT` UNIQUE | 平板端產生的識別碼。病人可能連按好幾下，或離線後補送，靠這個碼避免同一次求助變成多筆通報                               | 唯一鍵，冪等保證。重送應視為同一筆                                                                                                                                                                                                                                                                                                                                | 一般     |
| `patient_id`           | `TEXT`        | 是哪位病人求助                                                                                                         | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `raised_at` 組成複合索引                                                                                                                                                                                                                                                                                          | 一般     |
| `treatment_session_id` | `TEXT`        | 發生在哪一次療程                                                                                                       | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`。有索引                                                                                                                                                                                                                                                                                                     | 一般     |
| `device_binding_id`    | `TEXT`        | 透過哪一次綁定送出                                                                                                     | 外鍵 → `device_bindings.id`，**`ON DELETE CASCADE`** — 本表唯一級聯路徑。有索引                                                                                                                                                                                                                                                                                   | 一般     |
| `device_id`            | `TEXT`        | 從哪一台平板送出。護理師要知道跑去哪一床                                                                               | 外鍵 → `devices.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                        | 一般     |
| `category`             | `TEXT`        | 求助類型，由病人自己從七個選項中挑：身體不舒服、打針處或管路有狀況、機器在叫、需要上廁所、環境調整、口渴或肚子餓、其他 | 合法值見 `HelpRequestCategory`：`PHYSICAL_DISCOMFORT` `ACCESS_PROBLEM` `MACHINE_ALARM` `TOILET` `ENVIRONMENT` `THIRST_HUNGER` `OTHER`。中文在 `HELP_REQUEST_CATEGORY_LABELS`                                                                                                                                                                                      | 一般     |
| `severity`             | `TEXT`        | 急迫度，**由病人自己選**：非常緊急／不太舒服／不急。**不是系統依資料推論出來的分級**                                   | 合法值 `EMERGENCY` / `URGENT` / `ROUTINE`（`HelpRequestSeverity`）。與 `status` 組成複合索引。⛔ **禁止**由系統覆寫或「修正」病人的選擇                                                                                                                                                                                                                           | 一般     |
| `routed_to`            | `TEXT`        | 這筆通報被分派給誰：緊急處置團隊、護理師、或護佐。**分派結果會被記錄下來**，這樣事後查核時能看出當時套用的是哪一版規則 | 合法值 `EMERGENCY_TEAM` / `NURSE` / `NURSE_AIDE`（`HelpRequestRoute`）。由 `routeHelpRequest(category, severity)` 計算 — 那是一條**靜態規則**，輸入只有病人自選的兩個值，不讀歷史資料、不做趨勢推論，因此不屬於 FR-P03／FR-P05。⛔ 改規則要改 `@hd/shared` 那個函式，不要在各處寫死                                                                               | 一般     |
| `status`               | `TEXT`        | 處理進度：待處理、已接收前往中、已處理完成、已取消                                                                     | 合法值 `PENDING` / `ACKNOWLEDGED` / `RESOLVED` / `CANCELLED`（`HelpRequestStatus`）。中文在 `HELP_REQUEST_STATUS_LABELS`                                                                                                                                                                                                                                          | 一般     |
| `message`              | `TEXT?`       | 病人自己打的補充說明                                                                                                   | 自由文字，原樣記錄。⛔ 不做語意分析或自動分類                                                                                                                                                                                                                                                                                                                     | 自由文字 |
| `raised_at`            | `TS`          | **病人按下按鈕的時間**                                                                                                 | 由平板端提供                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `received_at`          | `TS`          | **後端收到的時間**。與上一欄相減就是實際延遲，這是驗證「五秒內送達」的原始資料                                         | `DEFAULT CURRENT_TIMESTAMP`。⛔ 兩個時間戳必須分開記錄，不可合併                                                                                                                                                                                                                                                                                                  | 一般     |
| `acknowledged_by_id`   | `TEXT?`       | 哪一位護理師按下「我收到了，前往中」                                                                                   | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                         | 一般     |
| `acknowledged_at`      | `TS?`         | 接收的時間                                                                                                             | 與 `acknowledged_by_id` 同時寫入，並記 `HELP_REQUEST_ACKNOWLEDGED` 稽核                                                                                                                                                                                                                                                                                           | 一般     |
| `arrived_by_id`        | `TEXT?`       | 哪一位護理師在床邊登記「我到了」（迭代 5）                                                                             | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                         | 一般     |
| `arrived_at`           | `TS?`         | **到達床邊的時間**（迭代 5，FR-N10）                                                                                   | ⛔ \*\*必須與 `acknowledged_at` 分開記錄，不可合併、不可互相填補。\*\*兩者的差距是資料品質的檢查點：只記確認時間的話，一旦這個數字被拿去算績效，最省力的做法就會變成「先按確認再慢慢走過去」，指標就失去意義。分開記錄讓這種情況看得見。補登記時可回填，但不得早於 `raised_at`、不得晚於現在，且同一筆只能登記一次                                                | 一般     |
| `handling_method_code` | `TEXT?`       | 處理方式（迭代 5，FR-N10）                                                                                             | 值為 `help_resolution_options.code`（`kind=METHOD`）。⛔ 選項清單存在資料表、**不寫死在程式裡**——實際選項待護理部確認（Q-13）                                                                                                                                                                                                                                     | 一般     |
| `outcome_code`         | `TEXT?`       | 處理結果（迭代 5，FR-N10）                                                                                             | 值為 `help_resolution_options.code`（`kind=OUTCOME`）                                                                                                                                                                                                                                                                                                             | 一般     |
| `follow_up_required`   | `BOOL`        | 是否需後續追蹤（迭代 5，FR-N10）                                                                                       | 預設 `false`。為 `true` 時必定伴隨一筆 `help_request_follow_ups`，兩者同一個交易                                                                                                                                                                                                                                                                                  | 一般     |
| `resolved_by_id`       | `TEXT?`       | 哪一位護理師結案。可能與接收者不同人                                                                                   | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                         | 一般     |
| `resolved_at`          | `TS?`         | 結案時間                                                                                                               | 與 `resolved_by_id` 同時寫入，並記 `HELP_REQUEST_RESOLVED` 稽核                                                                                                                                                                                                                                                                                                   | 一般     |
| `resolution_note`      | `TEXT?`       | 護理師填寫的補充說明                                                                                                   | 自由文字，**選填**。⛔ 這**不是**正式護理記錄——正式記錄在迭代 4 的 `nursing_records`。⛔ 迭代 5 起它也**不能單獨用來結案**：`handling_method_code`、`outcome_code`、`follow_up_required` 三欄缺一不可，只填這一欄會被擋下（FR-N10）。理由不是刁難忙碌的護理師，而是沒有結構化欄位，求助資料就只能拿來數件數，「哪一類處置最常見、哪一類最常無法處理」全都問不出來 | 自由文字 |
| `created_at`           | `TS`          | 紀錄建立時間                                                                                                           | 見共通欄位                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `updated_at`           | `TS`          | 最後狀態變更時間                                                                                                       | 見共通欄位。本類三張表中**只有這張有** — 因為通報的狀態會隨處理流程改變                                                                                                                                                                                                                                                                                           | 一般     |
| `opened_at`            | `TS?`         | 病人開啟求助畫面的時間（迭代 33，FR-P06 1123）                                                                         | 平板帶來，比送出晚或早一小時以上的不記。與 `category_chosen_at` 相減是「開啟到點類別的秒數」，工作量取第 90 百分位調倒數。迭代 33 之前與平板沒帶的為空                                                                                                                                                                                                            | 一般     |
| `category_chosen_at`   | `TS?`         | 病人點類別的時間（迭代 33）                                                                                            | 一點就送出時與送出同時；倒數跑完自動送出的「還沒選」先是空的，病人之後點了類別由 `PATCH /device/help-requests/:id` 補上，**只記第一次**                                                                                                                                                                                                                           | 一般     |
| `auto_raised`          | `BOOL`        | 是不是倒數跑完自動送出的「病人還沒選」（迭代 33）                                                                      | 預設 `false`。之後病人點了類別、`category` 換掉，這一欄照樣是 `true`——工作量的「還沒選的比例」數的是它。`category` 為 `SX_UNSPECIFIED` 時必為 `true`；那個代號是系統類別，不在 `help_categories`                                                                                                                                                                  | 一般     |
| `repeat_count`         | `INT`         | 還沒人接手時，病人又按了幾次同一種求助（迭代 45，稽核 CARE-14）。不另建一則，併在原本這一則記次數，護理端照樣再響一次  | 預設 `0`。併入條件：同一次綁定、`status` 仍是 `PENDING`、`category` 與 `severity` 都相同、這次沒帶附註或附註與原本相同；其餘照舊另建一則。同一個 `client_request_id` 重送是重複，不算一次。併入在交易內做，寫 `HELP_REQUEST_REPEATED` 稽核，回應帶 `duplicate: true`、`merged: true`                                                                              | 一般     |
| `last_repeated_at`     | `TS?`         | 最後一次又按的時間（迭代 45）                                                                                          | 與 `repeat_count` 同時寫入；從沒併入過為空                                                                                                                                                                                                                                                                                                                        | 一般     |

**索引**：`client_request_id`（唯一）、`(status, severity)`、`(patient_id, raised_at)`、`(patient_id, category, raised_at)`、`treatment_session_id`、`device_binding_id`、`raised_at`、`(status, resolved_at)`（後兩個 1205 迭代 46 加，稽核 DATA-O2：成效儀表板依期間查，不帶病人） **`(patient_id, category, raised_at)` 是給 FR-N11 用的**：同一病人、同一類別、在設定期間內的前一次求助，通報畫面要顯示它當初的處理方式。期間長度取自 `operational_settings`，不寫死（暫定 72 小時，Q-13 第 6 題）。

**FR-P12**：結案後平板顯示「已處理」與簡短結果。⛔ 送到平板的只有處理方式與結果的**文字**，不含 `resolution_note`、不含護理師工作 ID——補充是寫給護理端看的，未必適合直接呈現在病床旁的畫面上。

**已知缺口**：`CANCELLED` 狀態沒有對應的 `cancelled_by_id` / `cancelled_at` 欄位，取消者只能從 `audit_logs` 的 `HELP_REQUEST_CANCELLED` 回查。

______________________________________________________________________

## 五、稽核軌跡

### `audit_logs` — 誰、何時、對誰、做了什麼（15 欄）

**蒐集的意義**：FR-S02，也是整份《資料庫使用規範》最在意的一張表。SRS 4.1 要求「存取授權可追溯到哪一位護理師、何時、為哪一位病人核准」，這張表就是那項要求真正被實現的地方。它同時被拿去算護理師績效（規範第 11 條），因此更不能開放修改或刪除。

它有兩個刻意的設計：**關聯欄位全部正規化為外鍵**（不用 JSON 欄位，符合 6.1），同時**冗餘記錄操作者標籤與平板序號的字串** — 因為帳號可能改名、平板可能報廢，若只留外鍵，多年後回查軌跡會失真。

| 欄位               | 型別    | 給人看的說明                                                                                         | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 匯出分類 |
| ------------------ | ------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`  | 這筆軌跡的內部識別碼                                                                                 | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 一般     |
| `occurred_at`      | `TS`    | **事件發生的時間**                                                                                   | `DEFAULT CURRENT_TIMESTAMP`，有索引。本表沒有 `created_at`／`updated_at`，這一欄就是時間軸                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `actor_type`       | `TEXT`  | 動作是誰做的類型：護理人員、系統自動、平板，或（迭代 15）院方資料同步                                | 合法值 `NURSE` / `SYSTEM` / `DEVICE` / `HOSPITAL_SYNC`（`AuditActorType`）。逾時自動失效、每日排程備份這類事件是 `SYSTEM`；院方 API 自動建立病人、排班、開始療程、接上平板、下機、寫入數值是 `HOSPITAL_SYNC`，`actor_label` 為「院方資料同步」——**同一件事不論誰做都是同一個動作代號，靠這一欄分辨人與同步**（SRS FR-S15）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `actor_nurse_id`   | `TEXT?` | 若是護理人員操作，是哪一位                                                                           | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`，有索引。`actor_type` 非 `NURSE` 時為 NULL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 一般     |
| `actor_label`      | `TEXT`  | **操作者當下的識別字串**，例如「N001（王小明）」。即使這個帳號日後改名或停用，軌跡上仍看得到當時是誰 | **必填**，冗餘欄位。實際格式：護理師 `工作ID（顯示名稱）`、系統 `SYSTEM`、平板 `平板 序號`（見 `audit.service.ts`）。⛔ 不要改成從 `nurses` join 出來 — 冗餘正是重點                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 直接識別 |
| `action`           | `TEXT`  | 做了什麼動作，例如「裝置綁定」「登入失敗」「開啟功能開關」「資料庫線上備份」                         | 合法值目前 **66 個**，全部定義在 `AuditAction`，中文對照在 `AUDIT_ACTION_LABELS`。迭代 3 新增 8 個：`FEATURE_FLAG_ENABLED` `FEATURE_FLAG_DISABLED` `FEATURE_FLAG_CHANGE_REJECTED` `DATABASE_BACKUP_CREATED` `CLINICAL_VALUES_IMPORTED` `CLINICAL_VALUES_IMPORT_REJECTED` `AI_INVOKED` `AI_INVOCATION_BLOCKED`。迭代 4 新增 12 個：`EDUCATION_CONTENT_REQUESTED` `EDUCATION_CONTENT_APPROVED` `EDUCATION_CONTENT_REJECTED` `EDUCATION_CONTENT_COMPLETED` `QUIZ_SUBMITTED` `FEEDBACK_SUBMITTED` `NURSING_RECORD_CREATED` `NURSING_RECORD_DRAFT_REQUESTED` `NURSING_RECORD_SIGNED` `ADEQUACY_CALCULATED` `SOP_QUERIED` `AI_JOB_FAILED`。迭代 5 新增 14 個：`HELP_REQUEST_ARRIVED` `HELP_FOLLOW_UP_CREATED` `HELP_FOLLOW_UP_CLOSED` `HELP_RESOLUTION_OPTION_UPDATED` `OPERATIONAL_SETTING_UPDATED` `NURSE_SHIFT_CREATED` `NURSE_SHIFT_CANCELLED` `NURSE_SHIFT_REJECTED_LABOUR_RULE` `NURSE_SHIFTS_IMPORTED` `NURSE_SHIFTS_IMPORT_REJECTED` `SHIFT_BEDS_ASSIGNED` `SHIFT_CHANGE_REQUESTED` `SHIFT_CHANGE_DECIDED` `BASELINE_MEASUREMENT_RECORDED`。其中 `NURSE_SHIFT_REJECTED_LABOUR_RULE` 與 `NURSE_SHIFTS_IMPORT_REJECTED` 記的是**被擋下的嘗試**，`outcome` 為 `FAILURE`——事後檢討「那週的班為什麼排不出來」時，看得到系統擋了幾次、擋的是哪一條。有索引。⛔ 新增功能時**必須**在 `@hd/shared` 補上識別字與中文標籤，不可直接寫死字串 | 一般     |
| `target_type`      | `TEXT?` | 這個動作作用在哪一種東西上，例如帳號、綁定紀錄、功能開關                                             | 實際使用的值：`'Nurse'`、`'DeviceBinding'`、`'FeatureFlag'`、`'BackupRun'`、`'ClinicalValueImport'`、`'AiInvocation'`，迭代 4 起另有 `'AiJob'`、`'EducationContent'`、`'QuizAttempt'`、`'FeedbackResponse'`、`'NursingRecord'`、`'AdequacyCalculation'`、`'SopQuery'`，迭代 5 起另有 `'HelpRequestFollowUp'`、`'HelpResolutionOption'`、`'OperationalSetting'`、`'NurseShift'`、`'NurseShiftImport'`、`'ShiftChangeRequest'`、`'BaselineMeasurement'` 等（模型名，PascalCase）。⚠️ **未以常數約束**，屬已知粗糙處                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 一般     |
| `target_id`        | `TEXT?` | 作用目標的識別碼                                                                                     | 與 `target_type` 成對使用。刻意不設外鍵 — 目標可能跨多張表。功能開關的 `target_id` 是開關識別字（如 `AI_FEATURES`），不是 UUID；班表匯入被拒時是上傳的檔名。匯出登記為一般，但迭代 45（HOSP-04）起列在 `EXPORT_ID_OR_FREE_TEXT`：值是 UUID 照一般換代號，不是 UUID 時假名化級比照自由文字（第三十一章）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | 一般     |
| `patient_id`       | `TEXT?` | **這個動作牽涉到哪一位病人**。SRS 4.1「為哪一位病人」對應的欄位                                      | 外鍵 → `patients.id`，`ON DELETE NO ACTION`，有索引。與病人無關的動作（如護理師登入）為 NULL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `device_id`        | `TEXT?` | 牽涉到哪一台平板                                                                                     | 外鍵 → `devices.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `device_serial_no` | `TEXT?` | **平板序號的字串副本**。SRS 4.3 步驟 9 明列序號為必要稽核欄位，即使該平板日後報廢除役，軌跡仍須可讀  | 冗餘欄位，**有獨立索引**（實務上是靠序號查軌跡，不是靠 `device_id`）。有 `device_id` 時應同時填這欄                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `outcome`          | `TEXT`  | 成功還是失敗。**失敗也要記** — 連續的登入失敗、被擋掉的綁定、被拒的開關切換，本身就是要追查的訊號    | 合法值 `SUCCESS` / `FAILURE`（`AuditOutcome`）。⛔ 不要只在成功時寫稽核                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | 一般     |
| `detail`           | `TEXT?` | 自由描述文字，補充上述欄位講不清楚的部分。功能開關切換時，**核准依據**就寫在這裡                     | ⛔ **不承載結構化關聯資料**（6.1）。需要被查詢的資訊要開成正式欄位，不要塞進這裡。⛔ 不得出現資料庫或備份目錄的實際路徑（規範第 9 條）。內文由程式組字、常夾帶病歷號、床號、姓名與工號原值，迭代 45（HOSP-01）起假名化級**加 `--keep-free-text` 也一律不出**（`EXPORT_PSEUDONYMIZED_WITHHELD`，第三十一章）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 自由文字 |
| `ip_address`       | `TEXT?` | 操作來源 IP                                                                                          | 選填                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 準識別   |
| `user_agent`       | `TEXT?` | 操作所用的瀏覽器／裝置                                                                               | 選填，原樣記錄                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 準識別   |

**索引**：`occurred_at`、`action`、`actor_nurse_id`、`patient_id`、`device_serial_no`、`(action, occurred_at)`（1205 迭代 46，稽核 DATA-O2：稽核查詢帶動作篩選再依時間排序；單欄的 `action` 照留，遷移只做加法）

**寫入與查詢原則**：

- 所有外鍵都是 `ON DELETE NO ACTION` — **軌跡不因主檔異動而消失**
- 本表**只增不改不刪**，沒有 `updated_at` 是刻意的
- 稽核寫入與即時廣播是**平行**進行的（見技術報告第 8 章），不要改成依序等待
- 查詢走 `query_only` 的唯讀連線，不佔用臨床寫入（規範 7.1）

______________________________________________________________________

## 六、系統治理（迭代 3）

這三張表記錄的是「系統本身的狀態與行為」，不是臨床資料。它們共同的原則：**只增、只標記，不刪除**——留存期限未由醫院定案前（Q-05），一律不做實際刪除（規範 8.2）。

### `feature_flags` — 功能開關目前狀態（7 欄）

**蒐集的意義**：FR-S08。三項高風險功能、AI 功能、輪播三層、個人層級績效，都要能獨立開關，而且**預設全關**。這張表只存每個開關「現在開著還是關著、最後一次是誰依什麼理由切換的」；每一次切換的完整歷程連同核准依據，一律寫進 `audit_logs`。

| 欄位            | 型別          | 給人看的說明                            | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 匯出分類 |
| --------------- | ------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`        | 內部識別碼                              | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `flag_key`      | `TEXT` UNIQUE | 開關的識別字，例如「AI 輔助功能總開關」 | 合法值見 `@hd/shared` 的 `FeatureFlagKey`：`RISK_STRATIFICATION` `INTRA_DIALYSIS_ALERT` `DOSE_REFERENCE` `AI_FEATURES` `REAL_PATIENT_DATA_TO_AI` `PERF_INDIVIDUAL_L3` `REWARD_PROGRAM`（1018 迭代 26.3，獎勵制度含處理者指名，取代 `REWARD_SCORING`） `HANDHELD_FEATURES` `HELP_NON_CLINICAL_GROUP`（0929）`LAB_VALUE_FEATURES`（1005，需要抽血數值的功能）`MANUAL_PATIENT_CREATE`（1007 迭代 17.7，護理師自己新增病人，預設關閉）`TODAY_PANEL` `MARQUEE`（1005 迭代 16，「本次透析」面板與跑馬燈）`ADEQUACY_PREDICTION`（1010 迭代 18，透析適足性趨勢推估）`GAMIFY_EXISTING` `PEER_TIPS` `NURSE_REPLIES`（1010 迭代 20，現有功能的小幅遊戲化、病友小撇步、護理師回貼圖）`GARDEN` `FLOWER_GIFTS` `PEER_INTERACTION`（1010 迭代 21，透析小花園、送花、病人之間的互動；送花跟著小花園開關，連動的那一次切換照樣寫稽核）`MAHJONG` `GAME_TREND`（1011 迭代 22，麻將連連看、狀態評估彙整的護理端顯示；彙整關著時操作紀錄照樣寫）`ALBUM`（1011 迭代 23，老台灣記憶相簿；上架中的圖卡至少 60 張、六個主題都有才開得起來，見第二十六節）`CONNECT_DOTS`（1027 迭代 29，連點成畫，見第三十二節）。後端啟動時自動補齊缺少的列，套用各自的預設值（預設開啟的只有 `TODAY_PANEL` 與 `GAMIFY_EXISTING`；9.1～15 是輪播三層）。**`CAROUSEL_LAYER_1`～`3` 於 1005 停用、`REWARD_SCORING` 於 1018 停用**（`RETIRED_FEATURE_FLAG_KEYS`）：那幾列與它們的切換紀錄留在表裡，後端載入時略過、畫面上不再出現 | 一般     |
| `enabled`       | `BOOL`        | 目前是否開啟                            | `DEFAULT false`。⛔ **不得直接改資料庫開啟**——開啟必須經 `FeatureFlagsService`：它會判定開啟條件（實作規格書 3.7）、要求核准依據、寫入稽核。後端以記憶體中的狀態為準，直接改資料庫在重新啟動前也不會生效                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `last_reason`   | `TEXT?`       | 最後一次切換時登記的核准依據或理由      | 開與關都必填（FR-S08、FR-M11），長度 2～500 字                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | 自由文字 |
| `changed_by_id` | `TEXT?`       | 最後一次是誰切換的                      | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。從未切換過時為 NULL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `changed_at`    | `TS?`         | 最後一次切換的時間                      | 從未切換過時為 NULL，藉此與「系統建立的預設值」區分                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 一般     |
| `created_at`    | `TS`          | 這個開關列被建立的時間                  | 見共通欄位                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |

**唯一約束**：`flag_key`

**與功能的關係**：開關關閉時，相關介面元素完全不出現，後端端點以 `@RequireFeatureFlag()` 回應 404。

______________________________________________________________________

### `ai_invocations` — AI 呼叫紀錄（20 欄）

**蒐集的意義**：實作規格書 3.4 第 5 點、規範第 14 條。每一次經 `LlmProviderPort` 呼叫模型——不論成功、失敗、還是因為帶了真實病人資料而被擋下——都留一列。這批紀錄是三件事的依據：事後查核「當時系統對護理師說了什麼」、治理證據（有沒有去識別化、有沒有擋下）、成效與成本分析。

| 欄位                         | 型別    | 給人看的說明                                       | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                  | 匯出分類 |
| ---------------------------- | ------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                         | `TEXT`  | 內部識別碼                                         | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                             | 一般     |
| `invoked_at`                 | `TS`    | 呼叫時間                                           | `DEFAULT CURRENT_TIMESTAMP`，有索引                                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `provider`                   | `TEXT`  | 用的是哪一種模型供應者：模擬、實驗室 API、院內推論 | 合法值 `mock` / `lab` / `onprem`（`LlmProviderId`）。與 `outcome` 組成複合索引                                                                                                                                                                                                                                                                                                                                   | 一般     |
| `model_id`                   | `TEXT?` | 用的是哪一個模型                                   | 以推論端點實際回報的為準；經 AI 閘道時就是閘道 `config.yaml` 的那一個（後端 `LLM_MODEL_ID` 留空，迭代 13）。被擋下的請求沒有送出，此欄可能為空。⛔ 模型名稱只由設定提供，不寫在程式裡                                                                                                                                                                                                                            | 一般     |
| `purpose`                    | `TEXT`  | 哪一項功能發起的呼叫                               | 合法值見 `AiPurpose`：`CONNECTIVITY_TEST`（迭代 3 的連線測試）；迭代 4 的 `EDUCATION_CONTENT`（個人化衛教）、`DISCHARGE_SUMMARY`（離院衛教重點）、`NURSING_RECORD_DRAFT`（護理記錄草擬）、`SOP_ANSWER`（SOP 查詢回答）；迭代 17 的 `MARQUEE_CONTENT`（跑馬燈內容草稿：只送主題或事由，`patient_id` 一律為空、`contains_real_patient_data` 一律為 false）。每項 AI 功能各登記一個，新增功能時在 `@hd/shared` 補上 | 一般     |
| `max_output_tokens`          | `INT?`  | 輸出長度上限                                       | 呼叫參數逐項成欄，不以 JSON 承載（6.1）                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `temperature_permille`       | `INT?`  | 取樣溫度                                           | 以千分位整數記錄（200 代表 0.2），不用浮點數                                                                                                                                                                                                                                                                                                                                                                     | 一般     |
| `reasoning_effort`           | `TEXT?` | 思考程度                                           | `low` / `medium` / `high`                                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `outcome`                    | `TEXT`  | 結果：成功、失敗、已擋下                           | 合法值 `SUCCESS` / `FAILURE` / `BLOCKED`（`AiInvocationOutcome`）                                                                                                                                                                                                                                                                                                                                                | 一般     |
| `block_reason`               | `TEXT?` | 被擋下的原因                                       | 合法值 `LAB_PROVIDER_REAL_DATA`（供應者在院外）/ `REAL_DATA_NOT_ALLOWED`（開關未開），見 `AiBlockReason`                                                                                                                                                                                                                                                                                                         | 一般     |
| `duration_ms`                | `INT?`  | 耗時（毫秒）                                       | 被擋下時為 NULL                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `deidentified`               | `BOOL`  | 送出前是否實際移除了可識別資訊                     | `DEFAULT false`。治理證據，**永久保留**                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `redaction_count`            | `INT`   | 移除了幾處可識別資訊                               | `DEFAULT 0`                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `contains_real_patient_data` | `BOOL`  | 這次請求是否帶有真實病人資料                       | 呼叫端宣告**或**系統依病歷號判定（無法證明是合成資料即為真實）。為 true 且供應者在院外時一律擋下                                                                                                                                                                                                                                                                                                                 | 一般     |
| `prompt_text`                | `TEXT?` | 送給模型的提示，**已去識別化**                     | ⛔ **原始提示從不寫入資料庫**，去識別化在寫入之前完成（第 14 條）。被擋下的請求此欄為 NULL                                                                                                                                                                                                                                                                                                                       | 自由文字 |
| `output_text`                | `TEXT?` | 模型回傳的內容                                     | 呼叫失敗或被擋下時為 NULL。**迭代 17.3 起有一種失敗有值**：輸出含簡體字或中國大陸用語而被退回重寫的那一次，記成 `FAILURE` 並留下模型寫的原文，查得到它為什麼被退回。**這幾列只在資料庫裡**，系統管理的「AI 呼叫紀錄」不列（前端不留這道把關的痕跡）                                                                                                                                                              | 自由文字 |
| `error_message`              | `TEXT?` | 失敗原因                                           | 不含推論伺服器的回應原文，避免夾帶提示內容。用語不合格被退回的，開頭固定是「輸出含簡體字或中國大陸用語：」，後面列出哪個詞改成什麼（迭代 17.3）；前端濾掉這幾列時認的就是這個開頭                                                                                                                                                                                                                                | 一般     |
| `content_expires_at`         | `TS`    | 提示與輸出內容的留存到期日                         | 呼叫時設為 12 個月後（規範 8.2 建議值）。**期限未定案前只標記、不實際刪除**                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `actor_nurse_id`             | `TEXT?` | 誰發起的                                           | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                                                                        | 一般     |
| `patient_id`                 | `TEXT?` | 與哪一位病人相關                                   | 外鍵 → `patients.id`，`ON DELETE NO ACTION`，有索引                                                                                                                                                                                                                                                                                                                                                              | 一般     |

**索引**：`invoked_at`、`(provider, outcome)`、`patient_id`

**查詢**：走唯讀連線。稽核角色可讀（實作規格書 3.1）。 **被參照**（迭代 4）：`ai_jobs`、`education_contents`、`nursing_records`、`sop_queries` 的 `ai_invocation_id`——每一段 AI 產出都能由此追到發出它的那一次呼叫（實作規格書 4.2）。

______________________________________________________________________

### `backup_runs` — 備份歷程（11 欄）

**蒐集的意義**：FR-S09、規範第 8 條。SQLite 是單一檔案，壞了就全壞；「有沒有備份、多久沒備份、備份檔有沒有被動過」必須看得見。每一次線上備份（手動或每日排程）一列。

| 欄位              | 型別      | 給人看的說明                                             | 給 Agent 的說明                                                                                                                              | 匯出分類 |
| ----------------- | --------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`              | `TEXT`    | 內部識別碼                                               | 主鍵                                                                                                                                         | 一般     |
| `trigger`         | `TEXT`    | 手動觸發、每日排程，或版本更新前的強制備份               | 合法值 `MANUAL` / `SCHEDULED` / `BEFORE_UPDATE`（`BackupTrigger`）。第三種於迭代 7 新增，由更新腳本觸發（規範 18.1 第一關）                  | 一般     |
| `status`          | `TEXT`    | 進行中、成功、失敗                                       | 合法值 `RUNNING` / `SUCCEEDED` / `FAILED`（`BackupRunStatus`）。服務在備份途中停止留下的 `RUNNING` 列，啟動時會收斂為 `FAILED`               | 一般     |
| `started_at`      | `TS`      | 開始時間                                                 | `DEFAULT CURRENT_TIMESTAMP`，有索引                                                                                                          | 一般     |
| `finished_at`     | `TS?`     | 結束時間                                                 |                                                                                                                                              | 一般     |
| `duration_ms`     | `INT?`    | 耗時（毫秒）                                             |                                                                                                                                              | 一般     |
| `file_name`       | `TEXT`    | 備份檔名                                                 | ⛔ **只記檔名**，目錄由伺服器設定 `BACKUP_DIR` 決定，完整路徑不寫進資料庫（第 9 條）                                                         | 一般     |
| `file_size_bytes` | `BIGINT?` | 備份檔大小                                               |                                                                                                                                              | 一般     |
| `sha256`          | `TEXT?`   | 備份檔的雜湊值。還原前拿來比對，確認檔案沒有損毀或被更動 | 還原腳本 `npm run db:restore -- --sha256` 會比對這個值。同一個值另存在備份旁邊的 `<檔名>.sha256`（格式同 `sha256sum`），資料庫壞掉時仍查得到 | 一般     |
| `error_message`   | `TEXT?`   | 失敗原因                                                 | 已把資料庫與備份目錄的實際路徑換成設定名稱                                                                                                   | 一般     |
| `initiated_by_id` | `TEXT?`   | 誰觸發的                                                 | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。排程備份為 NULL                                                                                   | 一般     |

**索引**：`started_at`

**注意**：備份一律用 `VACUUM INTO`，不直接複製資料庫檔案。舊備份不自動刪除，留存世代數待醫院定案（Q-05）。

______________________________________________________________________

## 七、院方臨床數值（迭代 3）

FR-S05。院方尚未確定給 API 還是 Excel（Q-09），因此先立 `ClinicalDataSourcePort` 介面層：人工輸入、檔案匯入、院方 API 三種來源**共用同一組內部資料表**，病人端面板（1005 起取代輪播）與儀表板只讀這兩張表、不認來源。迭代 3 只有人工輸入（`ManualEntryAdapter`）。 **1005 迭代 15 起院方 API（`HospitalApiAdapter`）是唯一的日常來源**：一次透析一批（全有或全無的單位），批次的 `source_type` 為 `HOSPITAL_API`、匯入者是「院方資料同步」，`content_hash` 留空（相同的值在送進來之前就濾掉了）。人工輸入與檔案匯入只留在專業版當備援。

**三條硬性規則**（實作規格書 3.5、規範第 13 條）：

- **全有或全無** — 一批之中任何一筆不合格，整批不寫入，只留一筆 `CLINICAL_VALUES_IMPORT_REJECTED` 稽核並逐列回報原因
- **每筆都有資料時間** — 呈現時必須一併顯示，避免病人看到三週前的體重以為是今天的
- **重複要擋下或明確覆蓋** — 同病人、同種數值、同資料時間已有值時預設擋下；明確勾選覆蓋時，舊值保留並指向新值

### `clinical_value_imports` — 匯入批次（8 欄）

| 欄位             | 型別          | 給人看的說明                                                | 給 Agent 的說明                                                                                                                                                                                                                                                                                           | 匯出分類 |
| ---------------- | ------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`             | `TEXT`        | 內部識別碼                                                  | 主鍵                                                                                                                                                                                                                                                                                                      | 一般     |
| `batch_no`       | `TEXT` UNIQUE | 人可讀的批次編號，例如 `CV-20260910-110540-3F2A`            | UTC 時間加隨機碼，由應用層產生                                                                                                                                                                                                                                                                            | 一般     |
| `source_type`    | `TEXT`        | 來源種類：人工輸入、檔案匯入、院方 API、院方檢驗（迭代 32） | 合法值 `MANUAL_ENTRY` / `FILE_IMPORT` / `HOSPITAL_API` / `HOSPITAL_LAB_FILE`（`ClinicalValueSourceType`）。`HOSPITAL_LAB_FILE`＝檢驗資料腳本（`hb`）的留底檔，只有血紅素、白蛋白、Kt/V、透析前後 BUN 五種；**「需要抽血數值的功能」關著時，這個來源的值與批次在臨床數值清單、匯入批次與判斷輔助一律濾掉** | 一般     |
| `source_label`   | `TEXT`        | 來源描述：檔名或端點                                        | 人工輸入為固定字樣「護理端人工輸入」。檔名是人取的，迭代 45（HOSP-04）起匯出歸自由文字                                                                                                                                                                                                                    | 自由文字 |
| `content_hash`   | `TEXT?`       | 來源內容的雜湊，用來偵測同一份檔案重複匯入                  | SHA-256。人工輸入為 NULL。有索引                                                                                                                                                                                                                                                                          | 一般     |
| `row_count`      | `INT`         | 這批有幾筆                                                  | 單批上限 200 筆（`CLINICAL_BATCH_MAX_ROWS`）                                                                                                                                                                                                                                                              | 一般     |
| `imported_by_id` | `TEXT`        | 誰匯入的                                                    | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                 | 一般     |
| `imported_at`    | `TS`          | 匯入時間                                                    | `DEFAULT CURRENT_TIMESTAMP`，有索引                                                                                                                                                                                                                                                                       | 一般     |

**注意**：被拒的批次**不會出現在這張表**——它們一筆都沒寫入。

### `clinical_values` — 臨床數值（11 欄）

| 欄位               | 型別    | 給人看的說明                                                                                | 給 Agent 的說明                                                                                                                                                                                                                                                                           | 匯出分類 |
| ------------------ | ------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`  | 內部識別碼                                                                                  | 主鍵。由應用層先產生，才能在同一個交易裡把舊值指向新值                                                                                                                                                                                                                                    | 一般     |
| `import_id`        | `TEXT`  | 屬於哪一批匯入                                                                              | 外鍵 → `clinical_value_imports.id`，`ON DELETE NO ACTION`。有索引                                                                                                                                                                                                                         | 一般     |
| `patient_id`       | `TEXT`  | 哪一位病人的數值                                                                            | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `value_code`、`measured_at` 組成複合索引                                                                                                                                                                                                  | 一般     |
| `value_code`       | `TEXT`  | 數值種類：理想體重、目標脫水量、血紅素、白蛋白、Kt/V；迭代 4 另加透析適足性計算的五個輸入值 | 合法值見 `CLINICAL_VALUE_DEFINITIONS`：`DRY_WEIGHT` `UF_TARGET` `HEMOGLOBIN` `ALBUMIN` `KT_V`（原輪播第三層；1005 起病人端面板只顯示理想體重與目標脫水量，抽血數值與 Kt/V 病人端不顯示）；`BUN_PRE` `BUN_POST` `WEIGHT_POST` `UF_VOLUME` `SESSION_MINUTES`（迭代 4，FR-N07 的輸入，Q-26） | 一般     |
| `value_scaled`     | `INT`   | 數值本身                                                                                    | ⛔ **不用浮點數**（規範 6.2）。以整數記錄、搭配下一欄的小數位數：理想體重 62.5 kg 存為 `625`。十進位字串與整數的轉換用 `parseScaledDecimal` / `formatScaledDecimal`，全程字串運算                                                                                                         | 一般     |
| `value_scale`      | `INT`   | 小數位數                                                                                    | 理想體重 1、目標脫水量 0、Kt/V 2。逐列記錄，種類定義日後改變也不影響舊資料的解讀                                                                                                                                                                                                          | 一般     |
| `unit`             | `TEXT`  | 單位                                                                                        | 如 `kg`、`mL`、`g/dL`；Kt/V 無單位時為空字串                                                                                                                                                                                                                                              | 一般     |
| `measured_at`      | `TS`    | **資料時間**：這個數值是什麼時候量的                                                        | 必填，不得晚於現在。⛔ 呈現時必須一併顯示                                                                                                                                                                                                                                                 | 一般     |
| `superseded_by_id` | `TEXT?` | 若已被更正，指向取代它的那一列                                                              | 自關聯外鍵 → `clinical_values.id`，`ON DELETE NO ACTION`。現行值為 NULL。**舊值保留不刪**                                                                                                                                                                                                 | 一般     |
| `superseded_at`    | `TS?`   | 被覆蓋的時間                                                                                | 與 `superseded_by_id` 同時寫入                                                                                                                                                                                                                                                            | 一般     |
| `created_at`       | `TS`    | 寫入時間（輸入時間）                                                                        | 見共通欄位。與 `measured_at` 刻意分開                                                                                                                                                                                                                                                     | 一般     |

**索引**：`(patient_id, value_code, measured_at)`、`import_id`；部分唯一索引 `clinical_values_one_current_per_key`（迭代 45，稽核 DATA-11）：`(patient_id, value_code, measured_at)` 在 `superseded_by_id` 與 `superseded_at` 都是空時唯一，也就是同病人、同種數值、同資料時間只能有一列現行值。Prisma 的 schema 寫不出 `WHERE`，只寫在遷移裡；覆蓋時先寫 `superseded_at` 讓舊值離開索引、再寫新值、最後補 `superseded_by_id`，所以條件兩欄都看。遷移加索引前先把重複的現行值標成被最晚寫入的那一列覆蓋（前一版保留不刪） **格式防呆的上下限**（`minScaled` / `maxScaled`）只用來擋漏打小數點這類輸入錯誤，**不是臨床判斷門檻**——門檻值屬 FR-R02，必須由臨床端書面提供。

______________________________________________________________________

## 八、背景佇列（迭代 4）

### `ai_jobs` — 生成類 AI 工作（13 欄；1204 迭代 45 加一欄）

**蒐集的意義**：實作規格書 3.4 第 6 點。衛教生成、記錄草擬這類「可以等」的工作不得阻擋 HTTP 請求，也不得在資料庫交易裡等模型回應——那會佔住 SQLite 唯一的寫入位置。這張表就是那條佇列：護理師按下「產生」時只排入一列、立刻回應；後端依序處理，前端依這一列的狀態顯示「排隊中第幾位／產生中／完成／失敗」。

| 欄位               | 型別    | 給人看的說明                                                                                                    | 給 Agent 的說明                                                                                                                                                                                                                  | 匯出分類 |
| ------------------ | ------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`  | 工作的內部識別碼                                                                                                | 主鍵。前端以 `GET /api/ai-jobs/:id` 查進度                                                                                                                                                                                       | 一般     |
| `job_type`         | `TEXT`  | 什麼工作：產生個人化衛教、產生離院衛教重點、草擬護理記錄、（迭代 17）產生跑馬燈內容草稿                         | 合法值 `EDUCATION_CONTENT` / `DISCHARGE_SUMMARY` / `NURSING_RECORD_DRAFT` / `MARQUEE_CONTENT`（`AiJobType`）。各功能模組在啟動時向 `AiJobQueueService` 登記自己的處理程式                                                        | 一般     |
| `status`           | `TEXT`  | 排隊中、產生中、已完成、失敗                                                                                    | 合法值 `QUEUED` / `RUNNING` / `SUCCEEDED` / `FAILED`（`AiJobStatus`），與 `queued_at` 組成複合索引。只有 `QUEUED` 能被改成 `RUNNING`（條件式更新），同一件不會被處理兩次。後端重新啟動時仍為 `RUNNING` 的工作一律收斂為 `FAILED` | 一般     |
| `priority`         | `INT`   | 處理順序，數字小的先做（迭代 45，稽核 AI-03）：護理紀錄草擬排在衛教與跑馬燈內容前面，護理師不必等前面一長串衛教 | 預設 `100`；`NURSING_RECORD_DRAFT` 排入時寫 `10`。取下一件與「排隊中第幾位」都先比這一欄、同順位再比 `queued_at`。遷移把既有的護理紀錄工作補成 `10`；只有 `QUEUED` 的列看這一欄                                                  | 一般     |
| `target_type`      | `TEXT`  | 工作結果要寫回哪一種資料                                                                                        | `EducationContent`、`NursingRecord` 或（迭代 17）`CarouselItem`（模型名）。比照 `audit_logs` 的寫法，刻意不設外鍵                                                                                                                | 一般     |
| `target_id`        | `TEXT`  | 要寫回的那一列                                                                                                  | 與 `target_type` 組成複合索引，用來找「這筆記錄最近一次的工作」                                                                                                                                                                  | 一般     |
| `patient_id`       | `TEXT?` | 與哪位病人相關                                                                                                  | 外鍵 → `patients.id`，`ON DELETE NO ACTION`                                                                                                                                                                                      | 一般     |
| `requested_by_id`  | `TEXT`  | 誰按下產生的                                                                                                    | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。背景執行時發出的模型呼叫也記在這個人名下                                                                                                                                              | 一般     |
| `ai_invocation_id` | `TEXT?` | 這件工作實際發出的那一次模型呼叫                                                                                | 外鍵 → `ai_invocations.id`，`ON DELETE NO ACTION`。被擋下或呼叫失敗時同樣有值；開關已關閉這類根本沒送出的情況為 NULL                                                                                                             | 一般     |
| `error_message`    | `TEXT?` | 失敗原因                                                                                                        | 例如「允許真實病人資料進入 AI 流程」開關未開啟、後端重新啟動而中斷。上限 500 字                                                                                                                                                  | 一般     |
| `queued_at`        | `TS`    | 排入時間                                                                                                        | 排隊順位依此排序                                                                                                                                                                                                                 | 一般     |
| `started_at`       | `TS?`   | 開始處理的時間                                                                                                  |                                                                                                                                                                                                                                  | 一般     |
| `finished_at`      | `TS?`   | 完成或失敗的時間                                                                                                | 驗收腳本以「下一件的 `started_at` 不早於上一件的 `finished_at`」確認工作依序處理                                                                                                                                                 | 一般     |

**索引**：`(status, queued_at)`、`(status, priority, queued_at)`（迭代 45，取下一件用；舊的 `(status, queued_at)` 照留，遷移只做加法）、`(target_type, target_id)`

**注意**：沒有 `created_at`／`updated_at`，三個時間欄位就是完整的生命週期。失敗的工作另寫一筆 `AI_JOB_FAILED` 稽核。

______________________________________________________________________

## 九、衛教、測驗與病人回饋（迭代 4）

> ⚠️ **AI 產生的衛教內容「先審後給」**：護理師核可前，病人端看不到（Q-06 第 5 題確認前的暫代做法）。AI 總開關關閉時，已核可的 AI 內容也一併從病人端消失。測驗出題、對錯判定、知識點狀態、心理社會的趨勢比對都是固定規則，**不經模型**，比對結果也**不寫入任何資料表**。

### `education_contents` — AI 衛教內容（16 欄）

**蒐集的意義**：FR-P04 個人化衛教與 FR-P07 離院衛教重點。記下「為誰、依什麼主題、用什麼語言產生、誰審閱核可」——病人端看到的每一段 AI 文字，都能追到產生它的那一次呼叫與核可它的那一位護理師。

| 欄位                   | 型別    | 給人看的說明                               | 給 Agent 的說明                                                                                                                                                                                         | 匯出分類 |
| ---------------------- | ------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`  | 內部識別碼                                 | 主鍵                                                                                                                                                                                                    | 一般     |
| `patient_id`           | `TEXT`  | 給哪一位病人                               | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `status` 組成複合索引                                                                                                                                   | 一般     |
| `content_type`         | `TEXT`  | 個人化衛教，或這次療程的離院衛教重點       | 合法值 `PERSONALIZED` / `DISCHARGE_SUMMARY`（`EducationContentType`）                                                                                                                                   | 一般     |
| `topic_code`           | `TEXT?` | 衛教主題（知識點），例如「水分與體重控制」 | 合法值見 `EDUCATION_TOPICS`：`FLUID_CONTROL` `DIET_POTASSIUM` `DIET_PHOSPHORUS` `ACCESS_CARE` `INTRADIALYTIC_DISCOMFORT` `MEDICATION`（版本 `EDU-TOPICS-v1`，待護理部審閱，Q-23）。離院衛教重點為 NULL  | 一般     |
| `treatment_session_id` | `TEXT?` | 離院衛教重點屬於哪一次療程                 | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`，有索引。病人端只看得到「本次療程」的離院重點                                                                                                     | 一般     |
| `language`             | `TEXT`  | 內容語言                                   | BCP 47 標籤，合法值見 `EDUCATION_LANGUAGES`：`zh-TW` / `en` / `vi` / `id`。平板介面本身維持繁體中文                                                                                                     | 一般     |
| `title`                | `TEXT`  | 標題                                       | 個人化衛教取主題名稱；離院重點為「今天回家要注意的事（日期）」                                                                                                                                          | 自由文字 |
| `body_text`            | `TEXT?` | 模型產生的內文                             | 產生中或失敗時為 NULL。只有 `GENERATING` 狀態會被寫入（條件式更新）                                                                                                                                     | 自由文字 |
| `status`               | `TEXT`  | 產生中、待審閱、已核可、已退回、產生失敗   | 合法值 `GENERATING` / `PENDING_REVIEW` / `APPROVED` / `REJECTED` / `FAILED`（`EducationContentStatus`）。**只有 `APPROVED` 會出現在病人端**。審閱只能由 `PENDING_REVIEW` 轉出，兩人同時審閱只有一人成功 | 一般     |
| `ai_invocation_id`     | `TEXT?` | 產生這段文字的那一次模型呼叫               | 外鍵 → `ai_invocations.id`，`ON DELETE NO ACTION`                                                                                                                                                       | 一般     |
| `requested_by_id`      | `TEXT`  | 誰要求產生                                 | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                               | 一般     |
| `reviewed_by_id`       | `TEXT?` | 誰核可或退回                               | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                               | 一般     |
| `reviewed_at`          | `TS?`   | 審閱時間                                   |                                                                                                                                                                                                         | 一般     |
| `review_note`          | `TEXT?` | 審閱備註                                   | 退回時必填，上限 300 字                                                                                                                                                                                 | 自由文字 |
| `created_at`           | `TS`    | 要求產生的時間                             | 見共通欄位                                                                                                                                                                                              | 一般     |
| `updated_at`           | `TS`    | 最後一次狀態變更                           | 見共通欄位                                                                                                                                                                                              | 一般     |

**索引**：`(patient_id, status)`、`treatment_session_id`

______________________________________________________________________

### `education_completions` — 衛教完成紀錄（5 欄）

**蒐集的意義**：SRS 4.2「衛教完成度」。病人在平板上讀完一份內容、按下「我看完了」。這是個人化衛教「依衛教完成紀錄動態生成」的依據之一，也讓護理師知道哪些內容病人真的看過。

| 欄位                   | 型別   | 給人看的說明     | 給 Agent 的說明                                                                        | 匯出分類 |
| ---------------------- | ------ | ---------------- | -------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT` | 內部識別碼       | 主鍵                                                                                   | 一般     |
| `education_content_id` | `TEXT` | 讀完哪一份       | 外鍵 → `education_contents.id`，`ON DELETE NO ACTION`                                  | 一般     |
| `patient_id`           | `TEXT` | 哪位病人         | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `completed_at` 組成複合索引            | 一般     |
| `device_binding_id`    | `TEXT` | 在哪一次綁定讀完 | 外鍵 → `device_bindings.id`，`ON DELETE NO ACTION`。平板只能對本次綁定看得到的內容送出 | 一般     |
| `completed_at`         | `TS`   | 讀完的時間       | `DEFAULT CURRENT_TIMESTAMP`                                                            | 一般     |

**唯一約束**：`(education_content_id, device_binding_id)` — 同一次綁定重複按只記一次。 **索引**：`(patient_id, completed_at)`、`completed_at`（後者 1205 迭代 46 加，稽核 DATA-O2：成效儀表板依期間查，不帶病人）

______________________________________________________________________

### `quiz_attempts` — 適性測驗作答（9 欄）

**蒐集的意義**：FR-P07「適性測驗，標記需加強衛教之知識點」。一次作答一列，答案逐題存在 `quiz_answers`。題目本身在 `@hd/shared` 的題庫常數（`QUIZ_QUESTIONS`，版本 `EDU-QUIZ-v1`，待護理部審閱，Q-23），比照症狀問卷的做法：題目是程式版本的一部分，紀錄只存版本號。

| 欄位                    | 型別          | 給人看的說明       | 給 Agent 的說明                                                                                                                                                                                                                                        | 匯出分類 |
| ----------------------- | ------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                    | `TEXT`        | 內部識別碼         | 主鍵                                                                                                                                                                                                                                                   | 一般     |
| `client_attempt_id`     | `TEXT` UNIQUE | 平板產生的識別碼   | 重送同一次作答時以此去重，回傳既有紀錄並標記 `duplicate`                                                                                                                                                                                               | 一般     |
| `patient_id`            | `TEXT`        | 哪位病人           | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `submitted_at` 組成複合索引                                                                                                                                                                            | 一般     |
| `treatment_session_id`  | `TEXT`        | 在哪一次療程作答   | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                  | 一般     |
| `device_binding_id`     | `TEXT`        | 透過哪一次綁定送出 | 外鍵 → `device_bindings.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                     | 一般     |
| `question_bank_version` | `TEXT`        | 當時用的題庫版本   | 寫入護理站當下的現行版（`quiz_bank_versions`）；隨版本帶入的附錄 C 題庫是 `EDU-QUIZ-v2`，迭代 9 以前的作答是 `EDU-QUIZ-v1`（後端 `content-defaults.ts` 的 `LEGACY_QUIZ_BANK_VERSION`，只在有舊作答時寫進題庫供還原）。平板送來的版本與現行版不符時拒收 | 一般     |
| `question_count`        | `INT`         | 這次作答幾題       | 通常 5 題（`QUIZ_QUESTION_COUNT`）                                                                                                                                                                                                                     | 一般     |
| `correct_count`         | `INT`         | 答對幾題           | 由後端依題庫計算。**這是病人自己的作答結果，不是對病人的評分，也不給任何人排名**                                                                                                                                                                       | 一般     |
| `submitted_at`          | `TS`          | 送出時間           | `DEFAULT CURRENT_TIMESTAMP`                                                                                                                                                                                                                            | 一般     |

**索引**：`client_attempt_id`（唯一）、`(patient_id, submitted_at)`、`submitted_at`（1205 迭代 46，稽核 DATA-O2：成效儀表板依期間查，不帶病人）

______________________________________________________________________

### `quiz_answers` — 單題作答（6 欄）

| 欄位              | 型別   | 給人看的說明           | 給 Agent 的說明                                                       | 匯出分類 |
| ----------------- | ------ | ---------------------- | --------------------------------------------------------------------- | -------- |
| `id`              | `TEXT` | 內部識別碼             | 主鍵                                                                  | 一般     |
| `attempt_id`      | `TEXT` | 屬於哪一次作答         | 外鍵 → `quiz_attempts.id`，**`ON DELETE CASCADE`**（本表唯一的級聯）  | 一般     |
| `question_code`   | `TEXT` | 哪一題                 | 合法值見 `QUIZ_QUESTIONS`（`FLUID-01`、`K-01`、`ACCESS-02` 等 12 題） | 一般     |
| `topic_code`      | `TEXT` | 這一題屬於哪個衛教主題 | 冗餘保留：題庫改版後仍能還原當時考的是哪個知識點。有索引              | 一般     |
| `selected_option` | `TEXT` | 病人選了哪個選項       | `A` / `B` / `C`                                                       | 一般     |
| `correct`         | `BOOL` | 答對了沒有             | ⛔ **由後端依題庫判定，不接受平板送上來的對錯**                       | 一般     |

**唯一約束**：`(attempt_id, question_code)`

**知識點狀態不入庫**：「需加強／已掌握／尚未測驗」是查詢時由每一題最近一次的作答即時整理（同主題任何一題最近答錯即為需加強），不另存欄位。

______________________________________________________________________

### `feedback_responses` — 情緒／滿意度回饋（9 欄）

**蒐集的意義**：FR-P08。病人在平板上填 5 題（心情、睡眠、有人可以幫忙或聊天、對照護與環境的滿意度），分數 1～5 越高越好。護理端以此彙整心理社會趨勢（FR-N08）。**病人看不到任何比對結果。**

| 欄位                    | 型別          | 給人看的說明           | 給 Agent 的說明                                                                                                                                                                                                                                                    | 匯出分類 |
| ----------------------- | ------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                    | `TEXT`        | 內部識別碼             | 主鍵                                                                                                                                                                                                                                                               | 一般     |
| `client_response_id`    | `TEXT` UNIQUE | 平板產生的識別碼       | 重送時以此去重                                                                                                                                                                                                                                                     | 一般     |
| `patient_id`            | `TEXT`        | 哪位病人               | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `responded_at` 組成複合索引                                                                                                                                                                                        | 一般     |
| `treatment_session_id`  | `TEXT` UNIQUE | 在哪一次療程填的       | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`。**每次療程最多一份**，避免同一天重複填寫拉偏趨勢；第二份回 409                                                                                                                                              | 一般     |
| `device_binding_id`     | `TEXT`        | 透過哪一次綁定送出     | 外鍵 → `device_bindings.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                 | 一般     |
| `questionnaire_version` | `TEXT`        | 題目版本               | 寫入護理站當下的現行版（`feedback_form_versions`）；隨版本帶入的是 `FEEDBACK-v2`，迭代 9 以前的回饋是 `FEEDBACK-v1`（後端 `content-defaults.ts` 的 `LEGACY_FEEDBACK_VERSION`，只在有舊回饋時寫進資料表供還原）。平板送來的版本與現行版不符時拒收。題目待 Q-24 確認 | 一般     |
| `responded_at`          | `TS`          | 病人在平板上填寫的時間 | 平板時間明顯超前伺服器時間時夾回現在，與症狀回報的做法一致                                                                                                                                                                                                         | 一般     |
| `received_at`           | `TS`          | 後端收到的時間         | `DEFAULT CURRENT_TIMESTAMP`                                                                                                                                                                                                                                        | 一般     |
| `comment`               | `TEXT?`       | 病人寫的文字意見       | 自由文字，原樣記錄，上限 500 字。⛔ 不做語意分析或自動分類                                                                                                                                                                                                         | 自由文字 |

**唯一約束**：`client_response_id`、`treatment_session_id`

______________________________________________________________________

### `feedback_answers` — 單題分數（4 欄）

| 欄位          | 型別   | 給人看的說明   | 給 Agent 的說明                                                                                 | 匯出分類 |
| ------------- | ------ | -------------- | ----------------------------------------------------------------------------------------------- | -------- |
| `id`          | `TEXT` | 內部識別碼     | 主鍵                                                                                            | 一般     |
| `response_id` | `TEXT` | 屬於哪一份回饋 | 外鍵 → `feedback_responses.id`，**`ON DELETE CASCADE`**（本表唯一的級聯）                       | 一般     |
| `item_code`   | `TEXT` | 哪一題         | 合法值見 `FEEDBACK_ITEMS`：`MOOD` `SLEEP` `SUPPORT`（情緒相關）、`CARE` `ENVIRONMENT`（滿意度） | 一般     |
| `score`       | `INT`  | 分數           | 1～5，越高越好，由 DTO 把關                                                                     | 一般     |

**唯一約束**：`(response_id, item_code)`

**趨勢比對不入庫**：暫定規則 `PSY-DEV-v1`（近 3 次情緒相關平均比先前最多 6 次低 1.0 分以上即列出，至少 6 份才套用，Q-24）在查詢時即時計算，結果只以事實陳述呈現給護理師，不寫入任何資料表，也不自動觸發轉介。平均分數以十分位整數計算，不用浮點數。

______________________________________________________________________

## 十、護理記錄與計算（迭代 4）

### `nursing_records` — 護理記錄（22 欄；1010 迭代 17.8 加一欄、1018 迭代 25 加一欄）

**蒐集的意義**：FR-N04 事件記錄快速範本、FR-N05 依病人自報預填。每筆記錄一建立就有一份「預填文字」（依勾選內容或病人自述組出，不經模型）；AI 初稿是另一個起點；**護理師簽核的定稿才是正式記錄**。記下「是否採納 AI 初稿」是《資料庫使用規範》第 14 條要求永久保留的治理證據。

| 欄位                       | 型別    | 給人看的說明                         | 給 Agent 的說明                                                                                                                                                                                                                      | 匯出分類 |
| -------------------------- | ------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                       | `TEXT`  | 內部識別碼                           | 主鍵                                                                                                                                                                                                                                 | 一般     |
| `patient_id`               | `TEXT`  | 哪位病人                             | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `created_at` 組成複合索引                                                                                                                                                            | 一般     |
| `treatment_session_id`     | `TEXT`  | 哪一次療程                           | 外鍵 → `treatment_sessions.id`，`ON DELETE NO ACTION`，有索引。已取消的療程不能建立記錄                                                                                                                                              | 一般     |
| `record_type`              | `TEXT`  | 事件記錄、依病人自報預填，或求助處置 | 合法值 `EVENT` / `SELF_REPORT_PREFILL` / `HELP_RESPONSE`（`NursingRecordType`）。**1018 迭代 25 加 `HELP_RESPONSE`**（「求助處置」）：求助結案時系統建立的草稿，見第二十八節                                                         | 一般     |
| `template_code`            | `TEXT?` | 用了哪一個事件範本                   | 合法值見 `NURSING_EVENT_TEMPLATES`：`DISCOMFORT` `ACCESS_BLEEDING` `MACHINE_ALARM` `FALL` `OTHER`（待 Q-25）。自報預填為 NULL                                                                                                        | 一般     |
| `template_version`         | `TEXT?` | 範本版本                             | 現值 `EVENT-TEMPLATES-v2`（1005 新增「透析中低血壓處置」；之前的記錄是 v1）。範本改版後舊記錄仍能對回當時的欄位                                                                                                                      | 一般     |
| `occurred_at`              | `TS?`   | 事件發生時間                         | 事件記錄必填，不得晚於現在（容許 5 分鐘時鐘誤差）                                                                                                                                                                                    | 一般     |
| `source_symptom_report_id` | `TEXT?` | 預填所依據的那一份病人自報           | 外鍵 → `symptom_reports.id`，`ON DELETE NO ACTION`                                                                                                                                                                                   | 一般     |
| `supplement_text`          | `TEXT?` | 護理師補充的自由文字                 | 上限 500 字，不取代結構化欄位；「其他事件」範本必填。送進模型前由閘道去識別化                                                                                                                                                        | 自由文字 |
| `prefill_text`             | `TEXT`  | 依勾選內容或病人自述組出的預填文字   | ⛔ **不經模型**。AI 總開關關閉時，護理師照樣可以從這段文字改起並簽核。**迭代 17.8 起**是各段（`nursing_record_sections`）以「D：」這類段名開頭、一段一行串起來的整份，與畫面上「整份複製」同一支函式（`composeNursingCopyText`）組出 | 自由文字 |
| `record_format`            | `TEXT?` | 這筆記錄用哪一種格式：DART 或 SOAP   | 合法值 `DART` / `SOAP`（`NursingRecordFormat`，SRS FR-N18）。建立時照營運參數 `NURSING_RECORD_FORMAT` 決定，之後不變——切換格式只影響之後才建立的記錄。**1010 迭代 17.8 加**：之前建立的記錄為 NULL，照舊是一整段文字、沒有分段       | 一般     |
| `ai_draft_text`            | `TEXT?` | AI 草擬的初稿                        | 只有 `DRAFT` 狀態會被寫入。AI 總開關關閉時畫面不顯示                                                                                                                                                                                 | 自由文字 |
| `ai_invocation_id`         | `TEXT?` | 產生初稿的那一次模型呼叫             | 外鍵 → `ai_invocations.id`，`ON DELETE NO ACTION`                                                                                                                                                                                    | 一般     |
| `status`                   | `TEXT`  | 草稿或已簽核                         | 合法值 `DRAFT` / `SIGNED`（`NursingRecordStatus`）。⛔ **簽核後不得再修改**：所有寫入都帶 `status=DRAFT` 條件，第二次簽核與簽核後的草擬一律回 409                                                                                    | 一般     |
| `final_text`               | `TEXT?` | 簽核的定稿                           | 上限 4000 字。迭代 17.8 起有格式的記錄由各段的定稿組出（同 `prefill_text` 的樣子），護理師「整份複製」貼進院內正式紀錄的就是這一段                                                                                                   | 自由文字 |
| `source_help_request_id`   | `TEXT?` | 這一筆求助處置記錄來自哪一則求助     | **1018 迭代 25 加**。外鍵 → `help_requests.id`，`ON DELETE NO ACTION`，**唯一**（一則求助最多一筆）。其他記錄類型為 NULL。卡片上的「來自 HH:MM 的求助」照它找那一則按下的時間                                                        | 一般     |
| `ai_draft_disposition`     | `TEXT?` | 是否採納 AI 初稿                     | 合法值 `ADOPTED_AS_IS` / `EDITED` / `NOT_USED`（`AiDraftDisposition`），簽核時依起點與內容判定：從 AI 初稿改起且一字未改＝原樣採用；從 AI 初稿改起有修改＝修改後採用；從預填文字或自行撰寫＝未採用。簽核時沒有 AI 初稿為 NULL        | 一般     |
| `created_by_id`            | `TEXT`  | 誰建立的                             | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                            | 一般     |
| `signed_by_id`             | `TEXT?` | 誰簽核的                             | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                            | 一般     |
| `signed_at`                | `TS?`   | 簽核時間                             |                                                                                                                                                                                                                                      | 一般     |
| `created_at`               | `TS`    | 建立時間                             | 見共通欄位                                                                                                                                                                                                                           | 一般     |
| `updated_at`               | `TS`    | 最後修改時間                         | 見共通欄位                                                                                                                                                                                                                           | 一般     |

**索引**：`(patient_id, created_at)`、`treatment_session_id`、`(status, signed_at)`、`(record_type, created_at)`（後兩個 1205 迭代 46 加，稽核 DATA-O2：成效儀表板依期間查，不帶病人）；唯一：`source_help_request_id`（1018）

______________________________________________________________________

### `nursing_record_fields` — 快速範本的勾選內容（4 欄）

| 欄位          | 型別   | 給人看的說明                                 | 給 Agent 的說明                                                        | 匯出分類 |
| ------------- | ------ | -------------------------------------------- | ---------------------------------------------------------------------- | -------- |
| `id`          | `TEXT` | 內部識別碼                                   | 主鍵                                                                   | 一般     |
| `record_id`   | `TEXT` | 屬於哪一筆記錄                               | 外鍵 → `nursing_records.id`，**`ON DELETE CASCADE`**（本表唯一的級聯） | 一般     |
| `field_code`  | `TEXT` | 範本裡的哪一個欄位，例如「病人表現」「處置」 | 範本欄位代號（`SYMPTOMS`、`ACTIONS`、`OUTCOME` 等）                    | 一般     |
| `option_code` | `TEXT` | 勾了哪一個選項                               | 選項代號。單選欄位最多一列，必填欄位至少一列，由應用層把關             | 一般     |

**唯一約束**：`(record_id, field_code, option_code)` — 一個選項一列，不以 JSON 承載（6.1）。欄位與選項的中文在 `@hd/shared` 的範本常數，紀錄只存代號加上範本版本。

______________________________________________________________________

### `nursing_record_sections` — 護理記錄依格式分的段（6 欄，1010 迭代 17.8）

**蒐集的意義**：SRS FR-N18（清冊 Q-37 的答覆）。院方的護理紀錄不讓本系統寫入，由護理師**複製貼上**；院內的正式紀錄是 DART 或 SOAP 的幾格，所以一段存一列，護理師可以逐段複製、貼進對應的那一格。**事件時間與院方量測值寫在段落文字裡**，不另立欄位——另立的欄位貼不過去。

| 欄位            | 型別    | 給人看的說明    | 給 Agent 的說明                                                                                                                                                                                             | 匯出分類 |
| --------------- | ------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`  | 內部識別碼      | 主鍵                                                                                                                                                                                                        | 一般     |
| `record_id`     | `TEXT`  | 屬於哪一筆記錄  | 外鍵 → `nursing_records.id`，**`ON DELETE CASCADE`**（與 `nursing_record_fields` 同一條級聯路徑的另一支，都從記錄出發，6.1 第 6 條仍是一條）                                                                | 一般     |
| `section_code`  | `TEXT`  | 哪一段          | 合法值 `DART_D`、`DART_A`、`DART_R`、`DART_T`、`SOAP_S`、`SOAP_O`、`SOAP_A`、`SOAP_P`（`NURSING_RECORD_SECTIONS`）。兩種格式都有 A、意思不同，所以代號帶格式前綴                                            | 一般     |
| `prefill_text`  | `TEXT`  | 這一段的預填    | ⛔ **不經模型**：只有護理師勾的選項、補充、病人自述、院方 API 的量測值（附量測時間，讀到 0 的不帶）。**不含姓名、病歷號**。SOAP 的 A 段只放護理師點的事件類別。「帶入處置後數值」會在 R（或 P）段後面補一句 | 自由文字 |
| `ai_draft_text` | `TEXT?` | AI 潤飾的這一段 | 模型照段名回的文字拆回來；對不上段名的段落留空。AI 沒有時永遠是空的                                                                                                                                         | 自由文字 |
| `final_text`    | `TEXT?` | 簽核的這一段    | 未簽核為空。逐段複製的內容                                                                                                                                                                                  | 自由文字 |

**唯一約束**：`(record_id, section_code)`。**複製本身不存內容**：按了複製只在 `audit_logs` 記一筆 `NURSING_RECORD_COPIED`（誰、哪一筆、整份或哪一段，是不是還沒簽核），《資料庫使用規範》19.2。

______________________________________________________________________

### `adequacy_calculations` — 透析適足性計算結果（13 欄）

**蒐集的意義**：FR-N07。依院方提供（或人工輸入）的五個數值計算 URR 與 spKt/V。計算本身是公式（Daugirdas 第二代單池公式，Q-26 待確認），**不含任何判讀**；本迭代只畫趨勢，不預測（預測於迭代 11 併入規則引擎）。每一個結果都指回五筆原始數值，事後可追溯。

| 欄位                       | 型別   | 給人看的說明         | 給 Agent 的說明                                                                                                 | 匯出分類 |
| -------------------------- | ------ | -------------------- | --------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                       | `TEXT` | 內部識別碼           | 主鍵                                                                                                            | 一般     |
| `patient_id`               | `TEXT` | 哪位病人             | 外鍵 → `patients.id`，`ON DELETE NO ACTION`。與 `measured_at` 組成複合索引                                      | 一般     |
| `formula_version`          | `TEXT` | 用哪一版公式         | 現值 `DAUGIRDAS2-SPKTV-v1`。換公式時新結果用新版本，舊結果不改                                                  | 一般     |
| `measured_at`              | `TS`   | 這次療程的資料時間   | 取透析後 BUN 的資料時間                                                                                         | 一般     |
| `urr_tenths`               | `INT`  | 尿素下降率 URR       | ⛔ 不用浮點數：68.4% 存 `684`                                                                                   | 一般     |
| `kt_v_hundredths`          | `INT`  | spKt/V               | 1.35 存 `135`。計算的當下才轉成數值，結果立刻四捨五入回整數                                                     | 一般     |
| `bun_pre_value_id`         | `TEXT` | 用了哪一筆透析前 BUN | 外鍵 → `clinical_values.id`，`ON DELETE NO ACTION`                                                              | 一般     |
| `bun_post_value_id`        | `TEXT` | 用了哪一筆透析後 BUN | 同上                                                                                                            | 一般     |
| `weight_post_value_id`     | `TEXT` | 用了哪一筆結束體重   | 同上                                                                                                            | 一般     |
| `uf_volume_value_id`       | `TEXT` | 用了哪一筆實際脫水量 | 同上                                                                                                            | 一般     |
| `session_minutes_value_id` | `TEXT` | 用了哪一筆透析時間   | 同上。五筆必須是同一位病人、對應的數值種類、現行版本，且資料時間相差不超過 12 小時（`ADEQUACY_MAX_SPAN_HOURS`） | 一般     |
| `calculated_by_id`         | `TEXT` | 誰按下計算           | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。權限與臨床數值輸入相同（護理長以上）                                 | 一般     |
| `calculated_at`            | `TS`   | 計算時間             | `DEFAULT CURRENT_TIMESTAMP`                                                                                     | 一般     |

**唯一約束**：五個輸入值的組合 — 同一組數值只算一次。

**輸入值被更正時**：舊結果保留；API 以「輸入值已被覆蓋」標示需重新確認，不自動重算。

______________________________________________________________________

## 十一、SOP 文件與查詢（迭代 4）

FR-N09 只能在收錄的文件範圍內回答，並標出原文出處。開發階段只有 4 份**標示為虛構**的範例文件（由 `db:seed` 建立；醫院真實文件待 Q-17）。檢索用字詞比對；**檢索不到就直接回答查無資料，不呼叫模型**，模型沒有機會在文件範圍外自行補寫。

### `sop_documents` — 查詢範圍內的文件（8 欄）

| 欄位           | 型別          | 給人看的說明                | 給 Agent 的說明                                                                   | 匯出分類 |
| -------------- | ------------- | --------------------------- | --------------------------------------------------------------------------------- | -------- |
| `id`           | `TEXT`        | 內部識別碼                  | 主鍵                                                                              | 一般     |
| `doc_code`     | `TEXT` UNIQUE | 文件編號，例如 `SOP-HD-001` | seed 以此判斷文件是否已建立                                                       | 一般     |
| `title`        | `TEXT`        | 文件標題                    | 虛構文件的標題以「【虛構範例】」開頭                                              | 一般     |
| `version`      | `TEXT`        | 文件版本                    | 查詢結果一併顯示                                                                  | 一般     |
| `is_fictional` | `BOOL`        | 是否為開發用虛構文件        | 查詢結果會標示「虛構範例」。⛔ 虛構文件的流程、藥品名稱與數值不得作為任何臨床依據 | 一般     |
| `source_label` | `TEXT`        | 文件來源說明                | 虛構文件為「開發用虛構範例（非院內文件，不得作為臨床依據）」                      | 一般     |
| `active`       | `BOOL`        | 是否在查詢範圍內            | `DEFAULT true`。停用的文件不列入檢索                                              | 一般     |
| `created_at`   | `TS`          | 建立時間                    | 見共通欄位                                                                        | 一般     |

______________________________________________________________________

### `sop_sections` — 文件段落（6 欄）

| 欄位          | 型別   | 給人看的說明   | 給 Agent 的說明                                                      | 匯出分類 |
| ------------- | ------ | -------------- | -------------------------------------------------------------------- | -------- |
| `id`          | `TEXT` | 內部識別碼     | 主鍵                                                                 | 一般     |
| `document_id` | `TEXT` | 屬於哪一份文件 | 外鍵 → `sop_documents.id`，**`ON DELETE CASCADE`**（本表唯一的級聯） | 一般     |
| `section_no`  | `TEXT` | 第幾節         |                                                                      | 一般     |
| `heading`     | `TEXT` | 段落標題       | 參與檢索                                                             | 一般     |
| `body_text`   | `TEXT` | 段落原文       | ⛔ 查詢結果一律原樣引用，不經模型改寫。維持單一段落                  | 一般     |
| `sort_order`  | `INT`  | 在文件中的順序 |                                                                      | 一般     |

**唯一約束**：`(document_id, section_no)`

______________________________________________________________________

### `sop_queries` — 查詢紀錄（7 欄）

**蒐集的意義**：每一次查詢一列：誰問的、結果是什麼、引用了哪幾段。問題文字只存去識別化後的版本；模型的回答存在對應的 `ai_invocations` 列（12 個月留存），這裡不重複存。

| 欄位               | 型別    | 給人看的說明                                       | 給 Agent 的說明                                                                                                                 | 匯出分類 |
| ------------------ | ------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`  | 內部識別碼                                         | 主鍵                                                                                                                            | 一般     |
| `asked_by_id`      | `TEXT`  | 誰問的                                             | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                       | 一般     |
| `question_text`    | `TEXT`  | 問題                                               | **去識別化後**才寫入（規範第 14 條）；護理師可能順手打進病人姓名或電話                                                          | 自由文字 |
| `outcome`          | `TEXT`  | 結果：已依文件回答、查無資料、僅列出原文、回答失敗 | 合法值 `ANSWERED` / `NOT_FOUND` / `PASSAGES_ONLY` / `FAILED`（`SopQueryOutcome`）。`PASSAGES_ONLY` 代表 AI 總開關關閉，只列原文 | 一般     |
| `uncited`          | `BOOL`  | 模型的回答有沒有標出處                             | `DEFAULT false`。為 true 時畫面提醒以原文為準                                                                                   | 一般     |
| `ai_invocation_id` | `TEXT?` | 回答來自哪一次模型呼叫                             | 外鍵 → `ai_invocations.id`，`ON DELETE NO ACTION`。查無資料或只列原文時為 NULL——**沒有呼叫模型**                                | 一般     |
| `asked_at`         | `TS`    | 查詢時間                                           | `DEFAULT CURRENT_TIMESTAMP`，有索引                                                                                             | 一般     |

______________________________________________________________________

### `sop_query_citations` — 查詢引用的段落（6 欄）

| 欄位             | 型別   | 給人看的說明               | 給 Agent 的說明                                                    | 匯出分類 |
| ---------------- | ------ | -------------------------- | ------------------------------------------------------------------ | -------- |
| `id`             | `TEXT` | 內部識別碼                 | 主鍵                                                               | 一般     |
| `query_id`       | `TEXT` | 屬於哪一次查詢             | 外鍵 → `sop_queries.id`，**`ON DELETE CASCADE`**（本表唯一的級聯） | 一般     |
| `section_id`     | `TEXT` | 檢索到的段落               | 外鍵 → `sop_sections.id`，`ON DELETE NO ACTION`                    | 一般     |
| `rank`           | `INT`  | 在提示中的順位             | 1 代表引用標記 `S1`                                                | 一般     |
| `score_permille` | `INT`  | 檢索分數                   | 千分位整數，供事後查核「為什麼找到這一段」                         | 一般     |
| `cited_by_model` | `BOOL` | 模型的回答有沒有引用這一段 | 依回答中的 `[S1]` 這類標記判定                                     | 一般     |

**唯一約束**：`(query_id, section_id)`

______________________________________________________________________

## 十二、求助處理與可設定的暫代值（迭代 5）

本節兩張表都是為了同一件事存在：**外部答覆還沒回來，但開發不能停。**

護理部尚未確認求助的處理方式與處理結果該有哪些選項（Q-13），人資也還沒給勞動條件的醫院規定（Q-14）。把暫定值寫死在程式裡，答覆回來那天就得改程式、重新部署、重跑一次測試；寫成資料，改的就只是幾列資料。這兩張表是那個決定的結果。

### `help_resolution_options` — 求助處理的選項清單（8 欄）

**蒐集的意義**：FR-N10 要求結案時以結構化欄位登記處理方式與結果。「結構化」的前提是有一份清單，而這份清單的內容**不是開發端說了算**——暫定值取自 SRS 5.2 的表格，實際選項待護理部確認。

| 欄位         | 型別   | 給人看的說明                                 | 給 Agent 的說明                                                                                                                                                       | 匯出分類 |
| ------------ | ------ | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `kind`       | `TEXT` | 這是「處理方式」還是「處理結果」的選項       | 合法值 `METHOD` / `OUTCOME` / `FOLLOW_UP`（`HelpResolutionOptionKind`；`FOLLOW_UP` 是迭代 9 附錄 C.4 的後續追蹤事項）。與 `code` 組成唯一鍵，與 `sort_order` 組成索引 | 一般     |
| `code`       | `TEXT` | 選項的內部識別字，例如 `ON_SITE_CARE`        | 大寫英數與底線。`help_requests.handling_method_code` / `outcome_code` 存的就是這個值                                                                                  | 一般     |
| `label`      | `TEXT` | 護理師在結案畫面上看到的字，例如「現場處置」 | 可改。改了之後既有紀錄跟著顯示新字——因為紀錄存的是 `code` 不是文字                                                                                                    | 一般     |
| `sort_order` | `INT`  | 在選單上的排列順序                           | 小的在前                                                                                                                                                              | 一般     |
| `active`     | `BOOL` | 這個選項現在還用不用                         | 預設 `true`。⛔ 不要刪列：停用即可。刪掉會讓既有紀錄的 `code` 查不到文字                                                                                              | 一般     |

**唯一約束**：`(kind, code)`　**索引**：`(kind, sort_order)`

**初始資料**：後端啟動時補種隨版本帶入的內容，**整套只做一次**（以稽核 `CONTENT_DEFAULTS_SEEDED` 有沒有記過為準）：照 `DEFAULT_HELP_RESOLUTION_SEEDS`（`packages/shared/src/content.ts`，附錄 C.3／C.4：處理方式 16 項、處理結果 10 項、後續追蹤 7 項）補上 `(kind, code)` 還沒有的列，並把不在這份清單裡的舊處理方式與結果停用（不刪）。補過之後一律以資料表為準，不會回頭覆蓋——護理部改過的清單不該被下一次重新啟動蓋掉。（早期寫的 `DEFAULT_HELP_RESOLUTION_OPTIONS`「整張表空的才寫入、處理方式 8 項、處理結果 6 項」是迭代 5 的做法，那個常數 1205 迭代 46 已刪。）

### `operational_settings` — 可設定的營運參數（8 欄）

**蒐集的意義**：FR-N11 的「設定期間」與 FR-M04 的五條勞動條件，目前都是暫定值。這張表讓那些數字有個可以被改、而且改了有跡可循的地方。

| 欄位            | 型別          | 給人看的說明                         | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 匯出分類 |
| --------------- | ------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `setting_key`   | `TEXT` UNIQUE | 這是哪一個參數                       | 合法值見 `OperationalSettingKey`：`HELP_RECURRENCE_WINDOW_HOURS`（FR-N11 的再發判定期間，暫定 72 小時）、`LABOUR_MAX_SHIFT_HOURS`、`LABOUR_MIN_REST_HOURS`、`LABOUR_MAX_DAILY_HOURS`、`LABOUR_MAX_WEEKLY_HOURS`、`LABOUR_MAX_CONSECUTIVE_DAYS`（FR-M04，暫以勞動基準法基本條件為值）。迭代 6 另加六項輪播參數：`CAROUSEL_IDLE_THRESHOLD_SECONDS`（FR-P09，預設 60 秒；0926 起用在任務畫面閒置回首頁）、`CAROUSEL_CARD_INTERVAL_SECONDS`、`CAROUSEL_DETAIL_TIMEOUT_SECONDS`（FR-P10）、`CAROUSEL_NIGHT_MODE_START_HOUR`／`CAROUSEL_NIGHT_MODE_END_HOUR`（夜間模式）、`SYMPTOM_DUE_INTERVAL_MINUTES`（透析前問卷到期的判定）。**1005 迭代 16**：卡片停留與細節頁退回兩項停用（`RETIRED_OPERATIONAL_SETTING_KEYS`，列與修改紀錄保留），另加跑馬燈三項，見第十九節。**1010 迭代 17.8**：`NURSING_RECORD_FORMAT`（護理紀錄格式，1＝DART 預設、2＝SOAP；定義帶 `choices`，畫面顯示選項名稱、不顯示數字）。**1010 迭代 21**：`GAME_IDLE_THRESHOLD_SECONDS`（遊戲畫面閒置回首頁，預設 180 秒）、`PEER_MIN_COUNT_DONE`／`PEER_MIN_COUNT_NOT_DONE`（人數句的最低人數門檻，預設 3、不得低於 3，迭代 22 的今日牌局、迭代 23 的共同記憶用）、`SHARED_GARDEN_START_PLOTS`／`SHARED_GARDEN_MAX_PER_BOARD`／`SHARED_GARDEN_SHRINK_PERCENT`（共同花園起始 12 格、一座上限 24 格、縮減門檻 50％）。**1011 迭代 22**：狀態評估彙整的七個門檻 `GAME_TREND_PRACTICE_TABLES`（前幾桌只當練習，預設 10、不得低於 10）、`GAME_TREND_RECENT_DAYS`（14 天）、`GAME_TREND_MIN_RECENT_TABLES`（3 桌）、`GAME_TREND_BASELINE_TABLES`（20 桌）、`GAME_TREND_MIN_BASELINE_TABLES`（5 桌）、`GAME_TREND_CHANGE_PERCENT`（30％）、`GAME_TREND_CHANGE_COUNT`（2 次），見第二十五節；1028 迭代 30 加連點成畫的五個：`CONNECT_DOTS_STANDARD_FROM_MINUTE`（標準模式時窗起，30 分鐘）、`CONNECT_DOTS_STANDARD_TO_MINUTE`（止，90 分鐘）、`CONNECT_DOTS_PRACTICE_BOARDS`（前幾盤只當練習，10，下限 10）、`CONNECT_DOTS_BASELINE_STANDARDS`（取前幾次標準版，6）、`CONNECT_DOTS_MIN_BASELINE_STANDARDS`（至少幾次，3），見第三十二章；1111 迭代 32 加三個：`HOSPITAL_LAB_READ_INTERVAL_MINUTES`（院方檢驗資料讀檔頻率，30 分鐘）、`HOSPITAL_STALE_ALERT_FROM_HOUR`／`HOSPITAL_STALE_ALERT_UNTIL_HOUR`（「院方資料未更新」提示的起訖時刻，起始 0～23、結束 1～24，起訖相同當全天）——**1111 迭代 32.1** 預設改成 8、23 時（三班 08:00～22:00），遷移 `iteration32_1_stale_alert_hours` 把還是 0、24 的改掉並各寫一筆系統稽核，護理站改過的照留 | 一般     |
| `value`         | `INT`         | 目前的值                             | 整數參數（小時、日數）。日後若出現非整數參數，比照臨床數值改為「整數＋小數位數」，**不得改用浮點數**。文字參數那一列固定 0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `text_value`    | `TEXT?`       | 文字參數的值（目前只有意見表單網址） | **1125 迭代 36**（SRS FR-N23 第一段，遷移 `iteration36_feedback_form_url` 只加這一欄）：鍵 `NURSE_FEEDBACK_FORM_URL`（`OperationalTextSettingKey`，定義在 `OPERATIONAL_TEXT_SETTING_DEFINITIONS`，與整數參數分開，`valueOf` 讀不到）。空（null）＝從沒填過、空字串＝清掉，兩者護理端都不出現「意見」；只收 `https://`、500 字以內、沒有空白與帳密（`feedbackFormUrlProblem`）。系統本身從不連這個網址。整數參數這一欄是空的                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `last_reason`   | `TEXT?`       | 最後一次改動時填的理由               | 必填才改得動（後端驗證 2～500 字）。理由連同新舊值另寫入 `audit_logs` 的 `OPERATIONAL_SETTING_UPDATED`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | 自由文字 |
| `updated_by_id` | `TEXT?`       | 誰改的                               | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `updated_at`    | `TS?`         | 什麼時候改的                         | **刻意可為空**：空代表「從未被改過，仍是預設值」，與「有人把它改回預設值」是兩件事                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 一般     |

**預設值的補齊方式**：後端啟動時比對 `OPERATIONAL_SETTING_DEFINITIONS` 與 `OPERATIONAL_TEXT_SETTING_DEFINITIONS`（迭代 36，補的那一列 `text_value` 是空的），**缺哪一筆補哪一筆**。既有的值不會被覆蓋，新增參數也不必另寫遷移腳本。每個參數在程式常數中都帶著 `basis`（這個數字現在是誰說的），並原樣顯示在設定畫面上——要改的人得先看得到「這是勞基法第 34 條」還是「這是開發端猜的」。

### `help_request_follow_ups` — 求助的後續追蹤事項（9 欄）

**蒐集的意義**：FR-N10 的「是否需後續追蹤」勾了「是」，就會落在這張表上。結案不等於事情結束——「下次上機前確認穿刺處是否仍紅腫」這種事，沒有地方放就只會被忘記。

| 欄位              | 型別    | 給人看的說明           | 給 Agent 的說明                                                                                         | 匯出分類 |
| ----------------- | ------- | ---------------------- | ------------------------------------------------------------------------------------------------------- | -------- |
| `help_request_id` | `TEXT`  | 從哪一筆求助來的       | 外鍵 → `help_requests.id`，**`ON DELETE CASCADE`** — 本表唯一級聯路徑，沿用該筆通報既有的那一條。有索引 | 一般     |
| `description`     | `TEXT`  | 要追蹤什麼             | 最長 300 字。結案時勾了「需追蹤」卻沒填這欄，**結案會被擋下**                                           | 自由文字 |
| `status`          | `TEXT`  | 待追蹤／已完成／已取消 | 合法值 `OPEN` / `DONE` / `CANCELLED`（`HelpFollowUpStatus`）。有索引                                    | 一般     |
| `created_by_id`   | `TEXT`  | 誰開的追蹤事項         | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。與結案是同一個交易，要嘛都成立、要嘛都不成立                 | 一般     |
| `closed_by_id`    | `TEXT?` | 誰結束的               | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                               | 一般     |
| `closed_at`       | `TS?`   | 什麼時候結束的         | 與 `closed_by_id` 同時寫入，並記 `HELP_FOLLOW_UP_CLOSED` 稽核                                           | 一般     |
| `closing_note`    | `TEXT?` | 結束時的說明           | 選填自由文字                                                                                            | 自由文字 |

**索引**：`status`、`help_request_id`

______________________________________________________________________

## 十三、護理師班表與成效基準（迭代 5）

**這一節的資料級別與前面所有章節都不同。** 前十二節談的是病人的資料；這一節談的是**護理師自己的資料**，而它的風險不在外洩，在**目的外利用**：同一批班表資料，拿來排班是管理工具，拿來算個人績效就是另一回事（《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》第 11 條）。

因此本節三張表一律為 **L2 班次層級**：一般護理師只看得到自己的班，看他人的班需 `shift:manage`，而這個限制是**後端縮查詢範圍**做到的，不是前端少畫幾列。 `baseline_measurements` 是 **L1 單位聚合**，不含任何個人識別。

⛔ 本節**不得**新增以下欄位，這是硬性界線（SRS 5.3「禁止事項」）：總分、排名、「護理師×病人臨床結果」的關聯評分、任何回寫到臨床資料表的績效彙整結果。

### `nurse_shifts` — 護理師班表（13 欄）

**蒐集的意義**：FR-M01。要協助排班、要檢查勞動條件、要知道當班的人負責哪幾床，都得先有班表。迭代 8 的工作量實測儀表板（FR-M05）也以這張表為分母——沒有班表，「這一班有多忙」算不出來。

| 欄位              | 型別    | 給人看的說明          | 給 Agent 的說明                                                                                                                         | 匯出分類 |
| ----------------- | ------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `nurse_id`        | `TEXT`  | 誰上這一班            | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。與 `shift_date` 組成索引                                                                     | 一般     |
| `shift_date`      | `TS`    | 這一班屬於哪一天      | 正規化為當日 00:00 UTC，與 `treatment_sessions.scheduled_date` 同一套處理。有索引                                                       | 一般     |
| `shift_type`      | `TEXT`  | 白班／小夜班／大夜班  | 合法值 `MORNING` / `AFTERNOON` / `NIGHT`（`NurseShiftType`）。⚠️ 班別分法與起訖時間**待護理長確認（Q-15）**，目前是透析中心常見的三班制 | 一般     |
| `start_at`        | `TS`    | 實際開始時間          | **逐筆記錄，不由班別反推**——跨日班與臨時調整都靠這兩欄。由「日期＋HH:MM」依伺服器當地時區換算後存 UTC                                   | 一般     |
| `end_at`          | `TS`    | 實際結束時間          | 結束不大於開始時視為跨日（大夜班），自動加一天。這是班表唯一允許的隱含推斷                                                              | 一般     |
| `status`          | `TEXT`  | 已排定／已取消        | 合法值 `PLANNED` / `CANCELLED`（`NurseShiftStatus`）。⛔ 取消**不刪列**，否則調班歷程追不回來                                           | 一般     |
| `source`          | `TEXT`  | 手動建立還是檔案匯入  | 合法值 `MANUAL` / `FILE_IMPORT`（`NurseShiftSource`）                                                                                   | 一般     |
| `import_batch_no` | `TEXT?` | 從哪一個匯入批次來的  | 例如 `NS-20260921-134501-9C1E`。手動建立時為空。有索引                                                                                  | 一般     |
| `note`            | `TEXT?` | 備註，例如「代 N003」 | 自由文字                                                                                                                                | 自由文字 |
| `created_by_id`   | `TEXT`  | 誰排的班              | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。與 `nurse_id` 是不同的人：一個是排班者，一個是上班的人                                       | 一般     |

**唯一約束**：`(nurse_id, shift_date, shift_type)` — 同一人同一天同一班別只能有一筆

**索引**：`shift_date`、`(nurse_id, shift_date)`、`import_batch_no`

**FR-M04 勞動條件檢查**：寫入前一律先跑 `evaluateLabourRules()`，違反就**擋下儲存**並逐條說明。六條規則（單一班次工時、班距、單日工時、連續七日工時、連續出勤日數、同時段重複排班）的判定函式放在 `@hd/shared`，前後端共用同一份，畫面提示與後端擋下的理由不會不一致；規則的數值一律從 `operational_settings` 取，**程式裡沒有寫死任何一個數字**。被擋下的嘗試會寫入 `NURSE_SHIFT_REJECTED_LABOUR_RULE` 稽核——事後檢討「那週的班為什麼排不出來」時，看得到系統擋了幾次、擋的是哪一條。

**檔案匯入**：全有或全無。格式、查無此人、與既有班次重複、勞動條件，任一關不過整批退回並逐列回報原因，一筆都不寫入。⚠️ 現行班表格式待護理長提供（Q-15），目前收的是最小欄位集的 CSV。

### `shift_bed_assignments` — 當班床位分配（5 欄）

**蒐集的意義**：FR-M02。一床一列，不以 JSON 承載（規範 6.1 第 2 條）。

| 欄位             | 型別   | 給人看的說明     | 給 Agent 的說明                                                                                                     | 匯出分類 |
| ---------------- | ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------- | -------- |
| `nurse_shift_id` | `TEXT` | 屬於哪一個班次   | 外鍵 → `nurse_shifts.id`，**`ON DELETE CASCADE`** — 本表唯一級聯路徑                                                | 一般     |
| `bed_no`         | `TEXT` | 床號，例如 `A01` | 限英數與連字號，最長 12 字。⛔ 病人可識別資訊**只到床號層級**，姓名與病歷號不得出現在此（SRS 5.1 補充說明）。有索引 | 直接識別 |
| `assigned_by_id` | `TEXT` | 誰指派的         | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                                           | 一般     |
| `assigned_at`    | `TS`   | 指派時間         | `DEFAULT CURRENT_TIMESTAMP`                                                                                         | 一般     |

**唯一約束**：`(nurse_shift_id, bed_no)`

**一床兩主的防呆**：同一天同一班別、同一張床已指派給別人時，後端擋下並指出是誰——一床兩主等於沒有分配。

**寫入方式**：整組取代（先清後寫，同一個交易），避免出現半套的分配。

### `shift_change_requests` — 調班申請（12 欄）

**蒐集的意義**：請假與換班是班表一定會發生的事。有紀錄，事後才查得出「那天為什麼換人」。

| 欄位                | 型別    | 給人看的說明                   | 給 Agent 的說明                                                                                  | 匯出分類 |
| ------------------- | ------- | ------------------------------ | ------------------------------------------------------------------------------------------------ | -------- |
| `nurse_shift_id`    | `TEXT`  | 針對哪一個班次                 | 外鍵 → `nurse_shifts.id`，**`ON DELETE CASCADE`**。有索引                                        | 一般     |
| `requested_by_id`   | `TEXT`  | 誰提出的                       | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。⛔ 後端限定**只能對自己的班次提出**，他人的班一律 403 | 一般     |
| `change_type`       | `TEXT`  | 請假還是換班                   | 合法值 `LEAVE` / `SWAP`（`ShiftChangeType`）                                                     | 一般     |
| `reason`            | `TEXT`  | 申請理由                       | 最長 300 字，必填                                                                                | 自由文字 |
| `proposed_nurse_id` | `TEXT?` | 換班時由誰接手                 | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。請假時為空                                            | 一般     |
| `status`            | `TEXT`  | 待核示／已核准／已駁回／已撤回 | 合法值見 `ShiftChangeStatus`。有索引                                                             | 一般     |
| `decided_by_id`     | `TEXT?` | 誰核示的                       | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                        | 一般     |
| `decided_at`        | `TS?`   | 核示時間                       | 與 `decided_by_id` 同時寫入                                                                      | 一般     |
| `decision_note`     | `TEXT?` | 核示時的說明                   | 選填                                                                                             | 自由文字 |

**核准的副作用**：請假核准 → 該班次轉為 `CANCELLED`；換班核准 → 班次改掛到接手的人身上，而且**要對接手的人重跑一次勞動條件檢查**——換班最容易換出違規班表。兩者都各自寫一筆班表異動的稽核，與「核示申請」分開記錄：查班表異動史的人不必先知道當初有一張申請單。

⚠️ **FR-M03 的候補人選排序不在本迭代**：依技能標記、連續工時、近期負荷產生排序屬 **L3 個人層級**，須先通過規範 11.3 的啟用流程（護理部書面同意＋計分規則公告＋觀察期），留待後續迭代。

### `baseline_measurements` — 成效基準（15 欄）

**蒐集的意義**：FR-M07。這是全系統唯一「**過了時點就再也拿不到**」的資料。

系統上線後，「病人按鈴到護理師到床邊要多久」會自動被記錄；但**上線前的數字不存在於任何地方**，它只存在於現在正在發生的紙本與口頭流程裡。紙本流程一消失，就再也無從量測。這張表的存在理由，就是趕在那之前把數字留下來。

| 欄位                            | 型別    | 給人看的說明                     | 給 Agent 的說明                                                                                                                                                                                                                                                                                                     | 匯出分類 |
| ------------------------------- | ------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `metric_code`                   | `TEXT`  | 量的是哪一件事                   | 合法值見 `BASELINE_METRIC_DEFINITIONS`：`CALL_TO_BEDSIDE_MINUTES`、`EVENT_RECORD_MINUTES`、`REPEAT_EDUCATION_COUNT`、`HANDOVER_LOOKUP_MINUTES`、`LATE_CHARTING_PERCENT`（Q-01 建議量測的五項，請護理長刪減）。與 `superseded` 組成索引。⛔ 不允許自行新增指標：新增的指標沒有上線後的對照來源，會變成擺著沒用的數字 | 一般     |
| `value_scaled`                  | `INT`   | 量到的數字                       | 「整數＋小數位數」，**不用浮點數**（規範 6.2）。4.2 分鐘存為 `42` + `value_scale=1`                                                                                                                                                                                                                                 | 一般     |
| `value_scale`                   | `INT`   | 小數位數                         | 隨指標定義。小數位數超過定義時視為格式錯誤，**不四捨五入**                                                                                                                                                                                                                                                          | 一般     |
| `sample_size`                   | `INT`   | 測了幾筆                         | 樣本數太少的基準禁不起追問，因此與數值一起呈現，不藏起來                                                                                                                                                                                                                                                            | 一般     |
| `source`                        | `TEXT`  | 現場實測／護理部既有指標／估算   | 合法值 `MEASURED` / `EXISTING_INDICATOR` / `ESTIMATED`（`BaselineSource`）。⛔ `ESTIMATED` 是 Q-01 的退路，這種資料在所有畫面與報表上都會標示「估算」，**引用時不得當成實測數字陳述**                                                                                                                               | 一般     |
| `shift_type`                    | `TEXT?` | 哪一班量的                       | `NurseShiftType`。全單位一起量、不分班時為空                                                                                                                                                                                                                                                                        | 一般     |
| `measured_from` / `measured_to` | `TS`    | 量測期間                         | 起日不得晚於迄日，也不得是未來——基準記錄的是已經發生的事                                                                                                                                                                                                                                                            | 一般     |
| `method`                        | `TEXT`  | 怎麼量的                         | 例如「現場碼表抽測，分三班各 20 次」。必填                                                                                                                                                                                                                                                                          | 自由文字 |
| `endorsed_by`                   | `TEXT`  | 誰背書說「這是本單位認可的基準」 | **必填**（Q-01 第 6 題）。空著等於這個數字沒有出處，之後被院長室問到「這數字哪來的」就答不出來                                                                                                                                                                                                                      | 直接識別 |
| `note`                          | `TEXT?` | 備註                             | 選填                                                                                                                                                                                                                                                                                                                | 自由文字 |
| `superseded`                    | `BOOL`  | 已被新版本取代                   | ⛔ 一律**只新增不覆寫**：同一指標同一班次有新版本時，舊版標記為 `true` 保留，事後才查得出基準改過幾次                                                                                                                                                                                                               | 一般     |
| `recorded_by_id`                | `TEXT`  | 誰建的檔                         | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。權限限護理長以上（`baseline:manage`）                                                                                                                                                                                                                                    | 一般     |
| `recorded_at`                   | `TS`    | 建檔時間                         | `DEFAULT CURRENT_TIMESTAMP`。有索引                                                                                                                                                                                                                                                                                 | 一般     |

**索引**：`(metric_code, superseded)`、`recorded_at`

**建檔進度**：`/baselines/overview` 逐指標列出「尚未建檔」與「只有估算值」兩種缺口。上線前只有這個畫面看得出來還差什麼——這是它比輸入表單更重要的理由。

______________________________________________________________________

## 十四、閒置輪播與檔案匯入（迭代 6）

三張表，兩件事。

> **1005 迭代 16 拿掉病人端的輪播**：表不變、欄位不變。`carousel_items` 的內容改在面板底部的跑馬燈播（一則「標題：內容」，內容取 `body_text`、留白時取 `summary`）， `carousel_view_events` 改記跑馬燈每一則的播放（`layer` 多一個值 `MARQUEE`）。下面兩張表的說明是迭代 6 寫的，與現況不同的地方各自標了 1005。
>
> **1005 迭代 17**：`carousel_items` 加七欄（核准狀態、核准者、核准時間、生成它的背景工作、公告事由、衛教主題、來源），**只播「已核准」的**；「內容留白時播一句話」的退路拿掉，`summary` 不再使用。新欄位的說明在第二十節，下表的列也各自標了。

前兩張是**輪播**：第一層取自系統既有資料、第三層讀 `clinical_values`，兩層都不需要自己的表；只有第二層（中心自己寫的衛教與公告）與瀏覽事件需要存進資料表。第三張是**檔案匯入的欄位對應**——院方匯出檔的欄位名稱會被人改動，那是別人的系統，不會為了我們保持不變，所以「哪一欄是理想體重」必須是資料而不是程式。

### `carousel_items` — 輪播第二層內容，1005 起是跑馬燈內容（23 欄；迭代 17 加七欄，見第二十節；迭代 20 加一欄，見第二十三節；1204 迭代 45 加 `rejected_at`）

**蒐集的意義**：FR-P11 的第二層是靜態衛教與中心公告，由護理端在管理介面上架。這是輪播三層中唯一「人自己寫」的一層，因此也是唯一需要編輯、排序與上下架的一層。

| 欄位                    | 型別    | 給人看的說明                                              | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                    | 匯出分類 |
| ----------------------- | ------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `item_kind`             | `TEXT`  | 這則是衛教還是公告（1010 起另有「你知道嗎」與病友小撇步） | 合法值 `STATIC_EDUCATION` / `ANNOUNCEMENT`（`CarouselItemKind`）；**迭代 20 加** `DID_YOU_KNOW`（你知道嗎，AI 起草）/ `PEER_TIP`（病友小撇步，病人選的預設小撇步，不經 AI）。`carousel_view_events.card_kind` 照樣記這個值                                                                                                         | 一般     |
| `title`                 | `TEXT`  | 卡片標題                                                  | 最長 60 字。**迭代 17 起**：上限 12 字（`marqueeLengthProblem`，以 Unicode 字元計），超過的核准不了；產生中時是空字串                                                                                                                                                                                                              | 自由文字 |
| `summary`               | `TEXT`  | 卡片上顯示的一句話                                        | 最長 120 字。輪播畫面一次只讀得完一句。**1005**：跑馬燈只在 `body_text` 留白時播它。**迭代 17 起不再使用**：新內容一律寫空字串，舊資料保留；API 的請求與回應都沒有這個欄位。只有一句話、內容留白的舊內容整則不播。⛔ 欄位不刪（只做加法），下一版才考慮                                                                            | 自由文字 |
| `body_text`             | `TEXT?` | 點開細節頁後看到的說明                                    | 最長 1000 字。留空代表這張卡片不能點開（FR-P10）。**1005**：跑馬燈的「內容」——一則就是「`title`：`body_text`」，沒有細節頁。**迭代 17 起**：上限 60 字；產生中、產生失敗時為空                                                                                                                                                     | 自由文字 |
| `language`              | `TEXT`  | 內容語言                                                  | BCP 47 語言標籤，預設 `zh-TW`。多語言輪播由日後的語言篩選使用                                                                                                                                                                                                                                                                      | 一般     |
| `sort_order`            | `INT`   | 播放順序                                                  | 小的在前；同值時以建立時間排序                                                                                                                                                                                                                                                                                                     | 一般     |
| `active`                | `BOOL`  | 現在還播不播                                              | 預設 `true`。⛔ 不要刪列：下架即可，刪掉會讓稽核軌跡指向不存在的內容。**迭代 17 起**：只有已核准的才可能是 `true`（核准即設為 `true`；退回、撤回設為 `false`）；新列一律明確寫入                                                                                                                                                   | 一般     |
| `starts_at` / `ends_at` | `TS?`   | 上架與下架時間                                            | 皆可為空，代表不限期間。過濾在資料庫做，平板拿到的就已經是「現在播得出來」的內容                                                                                                                                                                                                                                                   | 一般     |
| `created_by_id`         | `TEXT`  | 誰上架的                                                  | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。**迭代 17 起**是「誰要的草稿或誰寫的公告」；隨版本帶入的是「隨版本帶入」那個系統帳號                                                                                                                                                                                                    | 一般     |
| `updated_by_id`         | `TEXT?` | 最後誰改的                                                | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。從未被改過時為空                                                                                                                                                                                                                                                                        | 一般     |
| `rejected_at`           | `TS?`   | 護理師審閱後退回的時間（迭代 45，稽核 GAME-03）           | **只有「待核准」被退回才寫**（退回是 `from = PENDING` 的條件式更新）；收起產生中、產生失敗的列雖然也是 `REJECTED`，這一欄照樣空。成效指標的 AI 內容退回數與獎勵的計分事件只認這一欄，不看 `approval_status`。遷移把既有「有標題也有內容」的退回列補成 `updated_at`（分不出退回前的狀態，產生中與失敗的列標題是空字串、內容是空值） | 一般     |

**索引**：`(active, sort_order)`、（迭代 17）`(approval_status)`

**與功能開關的關係**：~~第二層開關（`CAROUSEL_LAYER_2`）的開啟條件是「至少有一則在架上的內容」——沒有內容就開啟，病人只會看到空白的輪播，因此後端直接擋下（`FeatureFlagsService`）。~~ **1005 起**是 `MARQUEE`：開啟條件是速度經長者看過（把關在核准依據），不再以內容擋——一則都沒有時跑馬燈整條不出現，不會是空白。

### `carousel_view_events` — 輪播瀏覽事件（7 欄）

**蒐集的意義**：迭代 8 要回答「哪一類內容真的有人看」。這張表刻意**只**回答那個問題：沒有病人、沒有綁定、沒有平板序號、沒有卡片內容。不留可識別欄位，日後也就不會有人想從這裡回推個人行為（SRS FR-P11 補充說明）。

| 欄位                | 型別   | 給人看的說明                                      | 給 Agent 的說明                                                                                                                                                                       | 匯出分類 |
| ------------------- | ------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `occurred_at`       | `TS`   | 什麼時候看的                                      | 有索引。這是全表唯一與時間有關的欄位，且只到「事件寫入的時刻」                                                                                                                        | 一般     |
| `layer`             | `TEXT` | 哪一層（1005 起：從哪裡播的）                     | 合法值 `LAYER_1` / `LAYER_2` / `LAYER_3`（1005 以前的輪播，由後端依 `card_kind` 推出），**1005 起另有 `MARQUEE`**（跑馬燈，`CarouselViewSource`）。一律由後端寫，不採信平板送上來的值 | 一般     |
| `card_kind`         | `TEXT` | 哪一類卡片（1005 起：哪一類內容）                 | 1005 以前是卡片種類（療程進度、今日已回報內容、衛教完成度、靜態衛教、中心公告、臨床數值）；跑馬燈只記 `STATIC_EDUCATION` / `ANNOUNCEMENT`。有索引                                     | 一般     |
| `dwell_ms`          | `INT`  | 這一輪停留多久（1005 起：這一則從出現到離開多久） | 1005 以前超過 30 分鐘的一律丟棄；跑馬燈超過 10 分鐘的丟棄（標題 12 字、內容 60 字以最慢速度跑完約 73 秒，上限放寬給 1005 以前的長內容）                                               | 一般     |
| `detail_open_count` | `INT`  | 這一輪被點開細節頁幾次                            | 預設 0。跑馬燈沒有細節頁，一律 0                                                                                                                                                      | 一般     |
| `night_mode`        | `BOOL` | 當下是否為夜間模式                                | 預設 `false`。供日後比較晚班與日班的閱讀行為                                                                                                                                          | 一般     |

**⛔ 不要加欄位**：任何「哪一位病人」「哪一台平板」「哪一則內容」的欄位都會改變這張表的性質。要做個人層級的閱讀分析，先回頭看《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》第 11 條與 SRS 5.3。端點的 DTO 開著 `forbidNonWhitelisted`，前端多送一個 `patientId` 會讓整包請求被擋下，而不是默默存起來。

### `import_field_mappings` — 匯入欄位對應設定（8 欄）

**蒐集的意義**：FR-S05 的檔案匯入要能對上院方的匯出檔，而那份檔案的欄位名稱不在我們手上。把對應寫成資料，院方改名那天要改的就是一列設定，不是一次部署（實作規格書 3.5）。

| 欄位            | 型別    | 給人看的說明           | 給 Agent 的說明                                                                          | 匯出分類 |
| --------------- | ------- | ---------------------- | ---------------------------------------------------------------------------------------- | -------- |
| `profile_code`  | `TEXT`  | 這組對應用在哪一種匯入 | 目前只有 `CLINICAL_VALUE`（`ImportProfileCode`）。與 `target_field` 組成唯一鍵           | 一般     |
| `target_field`  | `TEXT`  | 系統這一側的欄位       | `MEDICAL_RECORD_NO`、`MEASURED_AT`，或 `CLINICAL_VALUE_DEFINITIONS` 的任一個 `code`      | 一般     |
| `column_label`  | `TEXT`  | 檔案裡的欄位名稱       | 比對時忽略大小寫、半形與全形空白。兩個目標欄位不得同時對應到同一個檔案欄位，設定時就擋下 | 一般     |
| `active`        | `BOOL`  | 這一項現在還匯不匯     | 預設 `true`。病歷號與資料時間是必填欄位，停用它們等於整批匯不進來                        | 一般     |
| `updated_by_id` | `TEXT?` | 誰改的                 | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`                                                | 一般     |
| `updated_at`    | `TS?`   | 什麼時候改的           | 與 `operational_settings` 同樣的取捨：空代表從未被改過，仍是預設值                       | 一般     |

**唯一約束**：`(profile_code, target_field)`　**索引**：`(profile_code, active)`

**預設值的補齊方式**：後端啟動時缺哪一筆補哪一筆，既有設定不覆蓋。預設欄位名稱是**開發端的猜測**，不是院方給的格式（Q-09）；每次修改連同新舊名稱寫入 `audit_logs` 的 `IMPORT_FIELD_MAPPING_UPDATED`。

______________________________________________________________________

## 十五、版本更新紀錄（迭代 7）

FR-S12、規範第 18 條。**第一次正式部署之後，每一次更新面對的都是真實病人資料，而那份資料只有一個檔案。** 這一類只有一張表，記的是「更新這件事本身」——與第八條的日常備份是兩回事。

### `update_runs` — 版本更新紀錄（14 欄）

**蒐集的意義**：規範 18.4。沒有這份紀錄，半年後發現資料對不上時，沒有人答得出「那是哪一次更新帶進來的」。每一次執行更新流程（`npm run db:update`）留一列，**成功與中止都留**。

| 欄位                   | 型別      | 給人看的說明                             | 給 Agent 的說明                                                                                                  | 匯出分類 |
| ---------------------- | --------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`    | 內部識別碼                               | 主鍵                                                                                                             | 一般     |
| `status`               | `TEXT`    | 進行中、完成、中止                       | 合法值 `RUNNING` / `SUCCEEDED` / `FAILED`（`UpdateRunStatus`）                                                   | 一般     |
| `started_at`           | `TS`      | 開始時間                                 | `DEFAULT CURRENT_TIMESTAMP`，有索引                                                                              | 一般     |
| `finished_at`          | `TS?`     | 結束時間                                 |                                                                                                                  | 一般     |
| `from_version`         | `TEXT?`   | 更新前的版本標記                         | 取自上一筆成功的 `to_version`；第一次更新為空                                                                    | 一般     |
| `to_version`           | `TEXT`    | 更新後的版本標記                         | 取自 `apps/api/package.json` 的 `version`                                                                        | 一般     |
| `backup_file_name`     | `TEXT?`   | 更新前那份備份的檔名                     | ⛔ 同 `backup_runs`：**只記檔名**，目錄由 `BACKUP_DIR` 決定（第 9 條）。空代表備份根本沒做成，那次更新不該往下走 | 一般     |
| `backup_size_bytes`    | `BIGINT?` | 備份檔大小                               |                                                                                                                  | 一般     |
| `backup_sha256`        | `TEXT?`   | 備份檔的雜湊值                           | 還原時拿來比對                                                                                                   | 一般     |
| `backup_verified_at`   | `TS?`     | 備份**實際還原並通過完整性檢查**的時間   | 規範 18.1 第一關。空代表沒有通過，流程會停在遷移之前                                                             | 一般     |
| `backup_verify_result` | `TEXT?`   | 驗證結果：完整性檢查與各主要資料表的筆數 | 驗證用的暫存檔檢查完即刪，只留這句結論                                                                           | 一般     |
| `applied_migrations`   | `TEXT?`   | 這次套用了哪幾個遷移                     | 以換行分隔；沒有待套用的遷移時為空字串。**這是「遷移只能前滾」留下的唯一證據**                                   | 一般     |
| `operator_label`       | `TEXT`    | 誰執行的                                 | **作業系統帳號＠主機名稱**，不是護理端帳號——更新進行時服務是停著的，沒有人登入                                   | 直接識別 |
| `error_message`        | `TEXT?`   | 中止原因                                 | 已把資料庫與備份目錄的實際路徑換成設定名稱（第 9 條）                                                            | 一般     |

**索引**：`started_at`

**誰寫這張表**：只有更新腳本。**後端只讀不寫**（`UpdateRunRepository` 走唯讀連線），護理端「系統管理 → 資料庫與備份」最下方呈現它。

**同一次更新在稽核軌跡留下的**：`DATABASE_UPDATE_STARTED`、`DATABASE_BACKUP_CREATED`、 `DATABASE_BACKUP_VERIFIED`、`DATABASE_UPDATE_COMPLETED`（或 `DATABASE_UPDATE_FAILED`）。在正式環境誤用開發用遷移指令而被擋下時，另留一筆 `DATABASE_MIGRATION_BLOCKED`。

______________________________________________________________________

## 十六、導覽版位與內容資料化（迭代 9）

FR-S11、SRS 附錄 C。**這一類的每一張表都是為了同一件事：讓「有哪些、放在哪、問什麼」不必改程式就能改。** 寫在程式裡的選項，每改一次就要重新部署一次；而重新部署的門檻高到最後大家就不改了——不改的結果不是穩定，是護理部放棄使用這一部分。

### `nav_placement_settings` — 導覽版位（7 欄）

**蒐集的意義**：FR-S11。半年後有人問「這個功能什麼時候不見的」要答得出來。

| 欄位            | 型別    | 給人看的說明         | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                    | 匯出分類 |
| --------------- | ------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`  | 內部識別碼           | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                               | 一般     |
| `nav_key`       | `TEXT`  | 哪一個功能           | 唯一鍵。合法值為 `@hd/shared` 的 `NavItemKey`（~~17 項~~ 1007 迭代 17.6 起 16 項：`PATIENTS` 拿掉，舊環境留下的那一列不刪，載入時認不得的識別碼略過）。1006（迭代 17.1）起 `DISCHARGE_EDUCATION` 是「結束與離院衛教」頁裡的一段（定義帶 `partOf`）：沒有自己的連結，`placement` 不收 `PRIMARY`，所屬那一頁關了它也跟著關；畫面名稱 `CAROUSEL` 叫「公告與院內衛教」、`EDUCATION` 叫「結束與離院衛教」（名稱在共用常數，不在這張表） | 一般     |
| `placement`     | `TEXT`  | 主列／更多選單／關閉 | `PRIMARY` / `MENU` / `OFF`（`NavPlacement`）。⛔ **`OFF` 不是「藏起來」**：前端不註冊路由、後端回 404                                                                                                                                                                                                                                                                                                                              | 一般     |
| `last_reason`   | `TEXT?` | 上一次調整的理由     | 每次調整必填，長度下限由服務層把關                                                                                                                                                                                                                                                                                                                                                                                                 | 自由文字 |
| `changed_by_id` | `TEXT?` | 誰調的               | → `nurses.id`                                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `changed_at`    | `TS?`   | 什麼時候調的         | **刻意可為空**：空代表從未被調過，與「有人把它調回預設值」是兩件事                                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `created_at`    | `TS`    | 這一列建立的時間     | 第一次啟動時由 `NAV_ITEM_DEFINITIONS` 補齊                                                                                                                                                                                                                                                                                                                                                                                         | 一般     |

**誰寫這張表**：`NavigationService`。預設值來自共用常數，**只在那一列還不存在時寫入一次**——之後一律以資料表為準，否則每次重新部署都會把護理長的調整洗掉。

**稽核**：`NAV_PLACEMENT_CHANGED`（改版位）、`NAV_ITEM_ACCESS_BLOCKED`（關閉的端點被呼叫）。

### `help_categories` — 求助類別（10 欄）

**蒐集的意義**：SRS 附錄 C.2。原為共用常數，迭代 9 起以本表為準。

| 欄位               | 型別    | 給人看的說明     | 給 Agent 的說明                                                                                      | 匯出分類 |
| ------------------ | ------- | ---------------- | ---------------------------------------------------------------------------------------------------- | -------- |
| `code`             | `TEXT`  | 識別碼           | 唯一鍵。⛔ **建立後不可編輯**——一改，這個選項之前累積的所有紀錄就與之後的對不起來（附錄 C.0 規則 1） | 一般     |
| `label`            | `TEXT`  | 病人看到的字     | 白話症狀，不是診斷名稱。可改                                                                         | 一般     |
| `group_code`       | `TEXT`  | 臨床／非臨床     | `CLINICAL` / `NON_CLINICAL`。分派規則的輸入之一                                                      | 一般     |
| `default_severity` | `TEXT`  | 分派表預設急迫度 | ⛔ 只決定「先跳到誰的畫面上」。**病人自選的優先於它**（FR-N03）                                      | 一般     |
| `sort_order`       | `INT`   | 顯示順序         | 臨床組刻意依常見程度排，不依字母                                                                     | 一般     |
| `active`           | `BOOL`  | 還在用嗎         | ⛔ **停用是唯一的移除方式**，沒有刪除                                                                | 一般     |
| `is_other`         | `BOOL`  | 是不是「其他」   | ⛔ 為真時不可停用（附錄 C.8 護欄 3）                                                                 | 一般     |
| `clinical_note`    | `TEXT?` | 對應的常見併發症 | ⛔ **不顯示給病人，也不顯示給護理師**——顯示了就變成系統在給診斷提示，那是 FR-P03／P05 的範圍         | 一般     |

**稽核**：`HELP_CATEGORY_UPDATED`、首次寫入時的 `CONTENT_DEFAULTS_SEEDED`。

### `help_request_methods` — 處理方式的執行順序（5 欄）

**蒐集的意義**：附錄 C.3。一次求助常常做了不只一件事，而且**順序有意義**——「先平躺再回填食鹽水」和「先回填再平躺」是不同的處置路徑。

| 欄位              | 型別   | 說明                                                 | 匯出分類 |
| ----------------- | ------ | ---------------------------------------------------- | -------- |
| `help_request_id` | `TEXT` | → `help_requests.id`（級聯刪除）                     | 一般     |
| `method_code`     | `TEXT` | `help_resolution_options` 中 `kind=METHOD` 的 `code` | 一般     |
| `sequence`        | `INT`  | 1 起算的執行順序                                     | 一般     |

`help_requests.handling_method_code` 保留為「第一個做的處置」，既有紀錄與既有查詢照舊可用。

### 三組帶版本號的內容

`questionnaire_versions` ＋ `questionnaire_items` ＋ `questionnaire_item_options` ＋ `questionnaire_item_triggers`（附錄 C.5）、 `quiz_bank_versions` ＋ `quiz_bank_questions` ＋ `quiz_bank_question_options` ＋ `quiz_topics`（附錄 C.6）、 `feedback_form_versions` ＋ `feedback_form_items`（附錄 C.7）。

**三組是同一個形狀，規則也一樣**：

| 規則                                                       | 為什麼                                                                                                                           |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **改一題＝整份複製成新版本再套上改動**，在同一個交易裡完成 | 半成品的版本比沒有版本更難查                                                                                                     |
| 每一份作答記錄它當時的版本字串                             | 沒有版本號，改過題目之後的趨勢圖就是把兩種不同的問題畫在同一條線上                                                               |
| 舊版本原封不動留著                                         | 舊作答要還原得出當時問的是什麼                                                                                                   |
| 版本號從 **2** 起算                                        | 第 1 版留給迭代 9 之前那一版題目，**只在既有環境才寫入**（全新環境沒有人填過它）。同一個版本字串在任何一套環境裡都要指同一份題目 |
| 知識點與題目的識別碼**不可重用**                           | 一個識別碼一輩子只對應一個知識點，否則「這位病人在鉀離子上錯了三次」會變成假的                                                   |

**`symptom_answer_options`** 是複選題的子表：單選題不會有這裡的資料，`answer_value` 就是答案本身；複選題的 `answer_value` 記 `SELECTED` 或 `NONE`，選了哪幾項存在這張表，順序即病人點選的順序。

**`help_requests.category_label`**（迭代 9 新增的欄位）：按下求助的當下，病人在平板上看到的那行字。類別的顯示文字之後可能被改掉（識別碼不動），但**這一筆紀錄要留住當時的措辭**——事後回頭看，要知道病人按的是哪一個按鈕上的哪幾個字。迭代 9 之前的紀錄為空，顯示時退回以識別碼查目前的文字。

**趨勢偏離仍然不入庫**：規則 `PSY-DEV-v2`（這位病人自己近六次的移動中位數，連續兩次低於它達 2 分才標示；三個門檻皆可在 `operational_settings` 調整）在查詢時即時計算，結果只以事實陳述呈現給護理師，**不寫入任何資料表，也不自動觸發轉介**。

______________________________________________________________________

## 十七、床位圖（迭代 14）

**蒐集的意義**：護理端簡易版的畫面是一張床位圖（SRS FR-N15）。迭代 14 之前系統裡沒有「床」：病人綁的是平板，班表記的床號只是一串字。空床也要畫得出來、平板要貼得上去、輪播內容要能只推給某一床，床位因此成為資料。三處都**只做加法**，既有資料不必搬。

### `beds` — 床位清單（8 欄）

| 欄位            | 型別               | 給人看的說明                                        | 給 Agent 的說明                                                                                                                                                                                             | 匯出分類 |
| --------------- | ------------------ | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`             | 內部識別碼                                          | 主鍵                                                                                                                                                                                                        | 一般     |
| `bed_no`        | `TEXT` UNIQUE      | 床號，例 `05`。只到床位層級，不含姓名與病歷號       | 格式同班表的 `BED_NO_PATTERN`（英數與連字號，最長 12 字）。一律大寫                                                                                                                                         | 直接識別 |
| `sort_order`    | `INT`              | 床位圖上的順序                                      | 依清單順序寫 10、20、30……                                                                                                                                                                                   | 一般     |
| `active`        | `BOOL`             | 這一床現在在不在床位圖上                            | `DEFAULT true`。**拿掉的床不刪列只停用**：舊的求助、班表紀錄寫著那個床號，要看得懂它曾經存在。有病人正在治療的床拿不掉（迭代 15 起沒有平板、院方資料說正在透析的病人也算）                                  | 一般     |
| `source`        | `TEXT`             | （迭代 15）這一床是護理長建的，還是院方資料帶進來的 | 合法值 `MANUAL` / `HOSPITAL_API`，`DEFAULT 'MANUAL'`。院方資料出現沒看過的床號（依營運參數 `HOSPITAL_BED_NO_FORMAT` 正規化、符合 `BED_NO_PATTERN`）就建一床、加在最後；**只新增，停用的床不會被同步再啟用** | 一般     |
| `updated_by_id` | `TEXT?` → `nurses` | 最後一次調整清單的人                                | 首次自動建立時為空                                                                                                                                                                                          | 一般     |
| `created_at`    | `TS`               | 建檔時間                                            | 見共通欄位                                                                                                                                                                                                  | 一般     |
| `updated_at`    | `TS`               | 最後修改時間                                        | 見共通欄位                                                                                                                                                                                                  | 一般     |

**預設值**：~~全新環境第一次啟動時，資料表是空的就寫入共用常數 `DEFAULT_BED_NOS`（15 床，01～15）~~。**1005 迭代 15 起後端不再預設床位**：床位由院方資料帶進來，沒接院方 API 的環境由護理長在系統管理建；`DEFAULT_BED_NOS` 只剩開發環境的 seed 在用（**1007 迭代 17.7 起是醫院的寫法**：A1、A2、A3、A5～A9、B1～B3、B5～B8 共 15 床，區碼＋數字、沒有 4 號床；原本是 01～15，已建好的開發資料庫不會自己換）。1005 之前已經建過 15 床的環境，那 15 床照舊在，接上院方資料後由護理長拿掉。床位數不設上限，床號照醫院編號。 **之後一律以資料表為準**，重新部署不會洗掉護理長的調整。整組取代走 `PUT /beds`（營運參數權限、要填理由），寫 `BEDS_UPDATED`。

**索引**：`bed_no`（唯一）、`(active, sort_order)`

### `carousel_item_targets` — 輪播內容的播放床位（5 欄）

| 欄位               | 型別                      | 給人看的說明 | 給 Agent 的說明                            | 匯出分類 |
| ------------------ | ------------------------- | ------------ | ------------------------------------------ | -------- |
| `id`               | `TEXT`                    | 內部識別碼   | 主鍵                                       | 一般     |
| `carousel_item_id` | `TEXT` → `carousel_items` | 哪一則內容   | 內容刪除時一併刪除（實際上內容只停用不刪） | 一般     |
| `bed_no`           | `TEXT`                    | 只在這一床播 | 床號要在 `beds` 的啟用清單裡               | 直接識別 |
| `created_by_id`    | `TEXT` → `nurses`         | 誰推送的     | —                                          | 一般     |
| `created_at`       | `TS`                      | 推送時間     | —                                          | 一般     |

**一列都沒有＝全部床位**，因此迭代 14 之前的內容維持原本的行為。整組取代走 `PUT /carousel/items/:id/targets`，寫 `CAROUSEL_ITEM_TARGETS_CHANGED`（說明寫出改前與改後的範圍）。病人端取第二層內容時，只拿「沒有指定床位」或「指定床位裡有自己那台平板所在床號」的內容；平板沒放上床位時只看得到全部床位的內容。 **索引**：`(carousel_item_id, bed_no)`（唯一）、`bed_no`

**1007 迭代 17.7 起**另有下一張表指定平板；「一列都沒有＝全部床位」改成**兩張表都沒有列**才是全部床位。

### `carousel_item_device_targets` — 只在哪幾台平板播（5 欄，1007 迭代 17.7）

| 欄位               | 型別                      | 給人看的說明   | 給 Agent 的說明                                                                             | 匯出分類 |
| ------------------ | ------------------------- | -------------- | ------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`                    | 內部識別碼     | 主鍵                                                                                        | 一般     |
| `carousel_item_id` | `TEXT` → `carousel_items` | 哪一則內容     | 內容刪除時一併刪除（與上一張表同一條級聯路徑）                                              | 一般     |
| `device_id`        | `TEXT` → `devices`        | 只在這台平板播 | `NO ACTION`；平板要存在（`CarouselService.requireDevices`），不檢查它有沒有床號、有沒有病人 | 一般     |
| `created_by_id`    | `TEXT` → `nurses`         | 誰推送的       | —                                                                                           | 一般     |
| `created_at`       | `TS`                      | 推送時間       | —                                                                                           | 一般     |

**為什麼要這張表**：簡易版中間 1007 起是平板，把內容拖到平板時，平板不一定有床號（使用者 1007：有病人配著就要能播）。指定的是平板，病人換床時平板跟著病人走，內容也跟著走。不改 `carousel_item_targets` 的理由：把 `bed_no` 改成可為空要重建表，違反只做加法。寫入走同兩支端點：核准 `POST /carousel/items/:id/approve` 與播放範圍 `PUT /carousel/items/:id/targets` 的 `deviceIds`（可不帶），與床號**一起整組取代**；稽核說明寫平板序號（「平板 DEMO-01」）。病人端的查詢（`listPlayable`）：兩張表都沒列＝全部床位；有列時，**床號對得上或平板對得上**就播。

**索引**：`(carousel_item_id, device_id)`（唯一）、`device_id`

**`operational_settings` 多兩個鍵**（值存在既有的表裡，不是新欄位）： `PATIENT_TASK_FEEDBACK_AFTER_MINUTES`（心情問卷在綁定後幾分鐘出現，預設 120）、 `PATIENT_TASK_EDUCATION_AFTER_MINUTES`（衛教在綁定後幾分鐘出現，預設 180）。FR-P15。 **1005 迭代 15 起兩者都從院方資料的透析開始時間起算**（沒有院方資料時仍從綁定起算），鍵與預設值不變。

______________________________________________________________________

## 十八、院方 API 介接（迭代 15）

**蒐集的意義**：1005 使用者指示院方透析清單 API **全面取代手動輸入**（SRS FR-S15、FR-S16）。病人主檔、床位、療程寫進上面幾張既有的表，四種數值經 `ClinicalDataImportService` 寫進 `clinical_values`（來源 `HOSPITAL_API`）；這一節的兩張表只記兩件新的事：**每一次抓取的結果**，與**有綁定平板的病人的生命徵象紀錄**。院方 API 每次回傳全中心當天到目前為止的全部紀錄，**原始回應不存**（《資料庫使用規範》第 13 條 1005 補充）。兩張表都不帶級聯刪除：抓取紀錄是治理證據，生命徵象是照護紀錄。

### `hospital_api_fetch_runs` — 院方資料的抓取紀錄（22 欄；1111 迭代 32 加六欄；1204 迭代 45 加兩欄）

| 欄位                     | 型別    | 給人看的說明                                                          | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                              | 匯出分類 |
| ------------------------ | ------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                     | `TEXT`  | 內部識別碼                                                            | 主鍵                                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `started_at`             | `TS`    | 這一次抓取開始的時間                                                  | 有索引。同步現況（多久沒更新）以最近一筆成功的這一欄計算                                                                                                                                                                                                                                                                                                     | 一般     |
| `finished_at`            | `TS?`   | 結束的時間                                                            | 抓取開始時先建一列（生命徵象要指得到它），結束時補                                                                                                                                                                                                                                                                                                           | 一般     |
| `outcome`                | `TEXT`  | 結果：成功、失敗、拒收                                                | 合法值 `SUCCESS` / `FAILED` / `REFUSED`（`HospitalFetchOutcome`）。`REFUSED`＝正式環境設定下收到模擬院方 API 的回應，整次作廢（DEP-46）                                                                                                                                                                                                                      | 一般     |
| `attempt_count`          | `INT`   | 含重試共試了幾次                                                      | 30 秒逾時、失敗再試 3 次，最多 4                                                                                                                                                                                                                                                                                                                             | 一般     |
| `http_status`            | `INT?`  | 院方伺服器回的狀態碼                                                  | 連不上時為空                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `row_count`              | `INT`   | 回應裡有幾列                                                          | `DEFAULT 0`                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `dialysis_count`         | `INT`   | 回應裡有幾次透析（依病歷號＋開始時間分組）                            | `DEFAULT 0`。一位病人的一次透析＝全有或全無的單位                                                                                                                                                                                                                                                                                                            | 一般     |
| `rejected_count`         | `INT`   | 其中幾次因格式不符整個不寫入                                          | `DEFAULT 0`。格式不符的每一次另寫 `HOSPITAL_API_DIALYSIS_REJECTED` 稽核（同一天同一組原因只寫一次）                                                                                                                                                                                                                                                          | 一般     |
| `vital_record_count`     | `INT`   | 這一次新增了幾筆生命徵象紀錄                                          | `DEFAULT 0`。同一份回應抓兩次，第二次是 0                                                                                                                                                                                                                                                                                                                    | 一般     |
| `content_hash`           | `TEXT?` | 回應內容的雜湊                                                        | SHA-256。**原始內容不存**——同一份回應抓兩次看得出來就夠了                                                                                                                                                                                                                                                                                                    | 一般     |
| `simulated`              | `BOOL`  | 回應是不是模擬院方 API 給的                                           | 依回應的模擬標頭（`x-hd-simulated`）判斷。開發機與模擬部署為 true                                                                                                                                                                                                                                                                                            | 一般     |
| `error_message`          | `TEXT?` | 失敗的原因，一句話                                                    | ⛔ **不得含院方 API 的位址與任何一個欄位值**。由程式自己寫的句子組成（「逾時」「連線被拒」「回應格式不符」），不轉錄院方的回應                                                                                                                                                                                                                               | 一般     |
| `duration_ms`            | `INT?`  | 花了多久                                                              | —                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `source`                 | `TEXT`  | （迭代 32）這一次是直接打院方 API，還是讀抓取腳本的檔                 | 合法值 `API` / `FILE`（`HospitalDataMode`），`DEFAULT 'API'`（舊的每一筆都是打 API）。院內是 `FILE`；兩種同時設定後端拒絕啟動                                                                                                                                                                                                                                | 一般     |
| `script_result`          | `TEXT?` | （迭代 32）讀檔時抓取腳本最近一輪的結果                               | 合法值 `OK` / `PARTIAL` / `FAILED` / `SKIPPED` / `UNKNOWN`（`HospitalScriptResult`）；`UNKNOWN`＝狀態檔不在或讀不出。API 模式為空                                                                                                                                                                                                                            | 一般     |
| `script_reason`          | `TEXT?` | （迭代 32）抓取腳本寫的失敗或跳過原因                                 | 照狀態檔的 `reason`，截到 200 字；腳本保證不含網址與欄位值                                                                                                                                                                                                                                                                                                   | 一般     |
| `script_last_success_at` | `TS?`   | （迭代 32）抓取腳本最後一次成功的時間                                 | 讀檔模式下「已 N 分鐘未更新」看這一欄（取最近一筆有值的），不看段落的 `Date:`；狀態檔看不到時記當月檔的修改時間                                                                                                                                                                                                                                              | 一般     |
| `skipped_segment_count`  | `INT`   | （迭代 32）解析不出、略過的段落數                                     | `DEFAULT 0`。壞掉的 JSON、不是 UTF-8、檔尾寫到一半的那一段；不擋其他段                                                                                                                                                                                                                                                                                       | 一般     |
| `content_unchanged`      | `BOOL`  | （迭代 32）合起來的清單與上一輪相同，沒有寫入                         | `DEFAULT false`。比的是 `content_hash`（讀檔模式是合起來的清單的雜湊）；抓取紀錄照寫                                                                                                                                                                                                                                                                         | 一般     |
| `nothing_applied`        | `BOOL`  | （迭代 45，稽核 HOSP-02）這一輪記成功，但清單裡的透析一次都沒有寫進來 | `DEFAULT false`。全部格式不符或寫入出錯、或有略過的段落而且 0 列時為 true；空的清單（凌晨、還沒有人排班）不算；內容沒變的那一輪沿用上一次套用時的判斷。**資料多舊不看這種輪次**（只看有套用的輪次），護理端「已 N 分鐘未更新」句尾加「（格式不符）」，原因帶在 `error_message`（`HOSPITAL_NOTHING_APPLIED_MESSAGE`）。過期照樣等門檻才示警，不因一輪就立刻跳 | 一般     |
| `vital_corrected_count`  | `INT`   | （迭代 45，稽核 HOSP-09）這一輪依院方更正覆蓋了幾筆生命徵象           | `DEFAULT 0`。同一個紀錄時間數值不同而改寫的筆數，含只補上空白欄位的；蓋掉非空值的那幾筆，前一版留在 `dialysis_vital_revisions`。抓取紀錄表的「新增生命徵象」欄顯示「（更正 N）」，`HOSPITAL_VITALS_RECORDED` 稽核補一句「依院方更正覆蓋 N 筆（前一版保留）」，不寫值                                                                                         | 一般     |

**誰寫這張表**：只有後端的同步排程（預設每 3 分鐘，營運參數）與「立即同步」。**1111 迭代 32 起院內讀檔**：讀的是透析清單資料夾當月 `YYYY-MM.txt` 當天的所有段落（唯讀掛載），留底的內容一樣不存；錯誤原文只說「透析清單資料夾」，不含路徑。

**稽核只寫狀態變了的那一次**：開始失敗（`HOSPITAL_API_FETCH_FAILED`）、恢復（`HOSPITAL_API_FETCH_RECOVERED`）、拒收（`HOSPITAL_API_FETCH_REFUSED`）；每 3 分鐘一筆的成功不寫稽核，這張表本身就是紀錄。⚠️ 一天約 480 列，留存期限待 Q-05；定案前不刪。

### `hospital_lab_read_runs` — 院方檢驗資料的讀檔紀錄（16 欄；1111 迭代 32 新增）

**蒐集的意義**：抽血數值（FR-N07）第一次有來源：主機上的檢驗資料腳本（`hb`）每 6 小時抓一次、存成 `hospital_dataset/raw_txt/YYYY-MM.txt`，本系統每 30 分鐘（營運參數）唯讀讀一次（**1111 稍晚學長答 `hb` 不用這邊處理，院內先不掛檢驗資料資料夾，這張表在院內不會有列**）。這張表記每一次讀了什麼、寫了幾筆、退回幾筆與原因，與透析清單的抓取紀錄分開。**留底的內容不存**；病歷號、檢驗值、路徑一律不進這張表。

| 欄位                     | 型別    | 給人看的說明             | 給 Agent 的說明                                                                                               | 匯出分類 |
| ------------------------ | ------- | ------------------------ | ------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                     | `TEXT`  | 內部識別碼               | 主鍵                                                                                                          | 一般     |
| `started_at`             | `TS`    | 這一次讀檔開始的時間     | 有索引                                                                                                        | 一般     |
| `finished_at`            | `TS?`   | 結束的時間               | 開始時先建一列，結束時補                                                                                      | 一般     |
| `outcome`                | `TEXT`  | 結果：成功、失敗、拒收   | 合法值同 `hospital_api_fetch_runs.outcome`；`REFUSED`＝正式環境設定下資料夾裡有模擬標記檔                     | 一般     |
| `files_read`             | `INT`   | 真的讀了幾個月份檔       | 大小與修改時間沒變的不重讀                                                                                    | 一般     |
| `record_count`           | `INT`   | 讀到幾筆                 | 同一位病人同一個 `ExecuteDate` 多筆時取 `FetchedAt` 最後那筆，只算一筆                                        | 一般     |
| `value_count`            | `INT`   | 新寫入或更新的臨床數值   | 同一資料時間值沒變的跳過；變了才覆蓋（前一版保留）                                                            | 一般     |
| `rejected_count`         | `INT`   | 退回的數值               | 單位不符、超出範圍、對照表兩欄都有值而且不同、不是數值；**一種退回不擋同一筆的其他種**                        | 一般     |
| `unmatched_count`        | `INT`   | 對不到本系統病人的筆數   | 病歷號不記                                                                                                    | 一般     |
| `skipped_line_count`     | `INT`   | 解析不出、略過的行數     | 不是 JSON、不是 UTF-8                                                                                         | 一般     |
| `script_result`          | `TEXT?` | `hb-status.json` 的結果  | 同 `hospital_api_fetch_runs.script_result`；`PARTIAL` 照樣讀                                                  | 一般     |
| `script_reason`          | `TEXT?` | 腳本寫的原因             | 腳本保證不含網址與病人資料                                                                                    | 一般     |
| `script_last_success_at` | `TS?`   | 腳本最後一次成功的時間   | —                                                                                                             | 一般     |
| `simulated`              | `BOOL`  | 資料夾裡有沒有模擬標記檔 | `.hd-simulated`；開發機與模擬部署為 true                                                                      | 一般     |
| `error_message`          | `TEXT?` | 失敗原因或退回原因的彙總 | 例「退回 2 筆：白蛋白：單位不符 1 筆、透析適足度 Kt/V：兩欄都有值而且不同 1 筆」；⛔ 不含路徑、病歷號與檢驗值 | 一般     |
| `duration_ms`            | `INT?`  | 花了多久                 | —                                                                                                             | 一般     |

**誰寫這張表**：只有後端的檢驗資料讀檔排程與「立即讀檢驗資料」（`POST hospital-sync/lab-run`）。讀到的值經 `ClinicalDataImportService` 寫進 `clinical_values`，批次的 `source_type` 是 `HOSPITAL_LAB_FILE`；對照表在設定目錄 `.env` 的 `HOSPITAL_LAB_FIELD_MAP`（空白用暫定值：`Hb`→血紅素、`ALBUMIN`／`ALB`→白蛋白、`Kt/V(Daugirdas)`／`Kt/V(Gotch)`→Kt/V、`本次透析前BUN`、`本次透析後BUN`）。量測時間記成採檢那一天的 00:00（院內時間）。**稽核只寫狀態變了的那一次**：`HOSPITAL_LAB_READ_FAILED`／`RECOVERED`／`REFUSED`；退回原因變了才寫 `HOSPITAL_LAB_VALUES_REJECTED`。

### `dialysis_vital_records` — 院方的生命徵象紀錄（17 欄；1018 迭代 25 加四欄）

**只收這次療程有綁定平板的病人**（SRS FR-S16、規範第 13 條 1005 補充「最小蒐集」）：病人端「本次透析」面板只需要他們的，其餘病人的紀錄留在院方。剛配平板的病人不會少掉前面幾點——下一次抓取本來就回傳當天全部。

| 欄位                    | 型別                               | 給人看的說明               | 給 Agent 的說明                                                                                                                                                                                 | 匯出分類 |
| ----------------------- | ---------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                    | `TEXT`                             | 內部識別碼                 | 主鍵                                                                                                                                                                                            | 一般     |
| `patient_id`            | `TEXT` → `patients`                | 哪一位病人                 | `ON DELETE NO ACTION`                                                                                                                                                                           | 一般     |
| `treatment_session_id`  | `TEXT` → `treatment_sessions`      | 哪一次療程                 | `ON DELETE NO ACTION`。與 `recorded_at` 組成索引，面板依它取一次療程的全部紀錄；迭代 45 起這一組也是唯一鍵（見下方）                                                                            | 一般     |
| `fetch_run_id`          | `TEXT` → `hospital_api_fetch_runs` | 第一次寫入這一筆的那次抓取 | 來源可追溯（規範第 13 條）。有索引                                                                                                                                                              | 一般     |
| `dialysis_started_at`   | `TS`                               | 院方資料的透析開始時間     | 去重鍵的一部分。**不用透析次數去重**（參考調查 9.2 第 5 項：意義不確定）。迭代 45（稽核 HOSP-08）起同步改以療程＋紀錄時間比對，院方事後更正開始時間時既有的列跟著改成新開始時間，不整組再寫一份 | 一般     |
| `recorded_at`           | `TS`                               | 院方資料的紀錄時間         | 沒有秒。同一分鐘兩筆只留後面那一列                                                                                                                                                              | 一般     |
| `sbp_mmhg`              | `INT?`                             | 收縮壓                     | 院方第 36 欄（每一筆紀錄的血壓，不是第 22～25 欄的開始／結束血壓）。空字串存空值；0 照實存，顯示時才擋                                                                                          | 一般     |
| `dbp_mmhg`              | `INT?`                             | 舒張壓                     | 第 37 欄。同上                                                                                                                                                                                  | 一般     |
| `pulse_bpm`             | `INT?`                             | 脈搏                       | 第 38 欄                                                                                                                                                                                        | 一般     |
| `uf_cumulative_ml`      | `INT?`                             | 機器累計的脫水量（毫升）   | 第 46 欄。⚠️ **單位當公升讀、乘 1000**，與其他容量欄同單位；第三次進院以探測工具的數值大小分布確認，錯了改換算那一行                                                                            | 一般     |
| `weight_pre_g`          | `INT?`                             | 透析前體重（公克）         | 第 13 欄，透析層級的值，每一列重複；乘 1000 存公克                                                                                                                                              | 一般     |
| `uf_set_ml`             | `INT?`                             | 設定脫水量（毫升）         | 第 19 欄。面板脫水量圖的參考線用它，**不用目標脫水量**（實作規格書 0.5：與機器累計同基準）                                                                                                      | 一般     |
| `created_at`            | `TS`                               | 寫入時間                   | 見共通欄位                                                                                                                                                                                      | 一般     |
| `blood_flow_ml_min`     | `INT?`                             | 血流速（ml/min）           | **1018 迭代 25 加**，第 40 欄。只給護理端的床邊前速覽看，不上病人平板。認不出的值當沒有（不擋整次透析）；0 照實存，顯示時才擋                                                                   | 一般     |
| `dialysate_flow_ml_min` | `INT?`                             | 透析液流速（ml/min）       | 同上，第 41 欄                                                                                                                                                                                  | 一般     |
| `venous_pressure_mmhg`  | `INT?`                             | 靜脈壓（mmHg）             | 同上，第 42 欄。速覽的血壓圖畫它                                                                                                                                                                | 一般     |
| `dialysate_temp_x10`    | `INT?`                             | 透析液溫度（℃ 乘 10）      | 同上，第 47 欄。36.5 ℃ 存 365（規範 6.2，不用浮點數）                                                                                                                                           | 一般     |

**唯一約束**：`(patient_id, dialysis_started_at, recorded_at)`——資料表層的最後一道防線，同步本身先查過已寫的紀錄時間才寫；**迭代 45（稽核 HOSP-08）加** `(treatment_session_id, recorded_at)` 唯一：同一次療程、同一個紀錄時間只有一筆（遷移加索引前先刪掉院方更正開始時間留下的重複副本，每組留最後寫入的那一筆；同一組欄位原本的一般索引照留）。 **院方更正數值（迭代 45，稽核 HOSP-09）**：同一個紀錄時間數值不同就覆蓋這一列；蓋掉非空值時，舊值整組先寫進 `dialysis_vital_revisions`，只補上原本空白的欄位不留前一版。 **寫入時**推一則「有新紀錄」給那一台平板（`GET /device/stream`，事件不帶數值），並寫一筆 `HOSPITAL_VITALS_RECORDED` 稽核（一次抓取一筆，寫幾筆、幾位病人）。

**`operational_settings` 多四個鍵**：`HOSPITAL_API_FETCH_INTERVAL_MINUTES`（抓取頻率，預設 3、範圍 1～30）、 `HOSPITAL_API_STALE_ALERT_MINUTES`（多久沒更新就提示，預設 10）、`HOSPITAL_END_CONFIRM_AFTER_MINUTES`（過了預計結束多久標示待確認下機，預設 60；1007 迭代 17.5 起預計結束一律是開始後四小時）、 `HOSPITAL_BED_NO_FORMAT`（院方床位轉床號：0 原樣、1 改字母在前、2 改數字在前，預設 0）。

**院方 API 的位址不在資料庫裡**：只在主機設定目錄的 `.env`（DEP-46），不寫進資料庫、日誌、稽核或任何回應。

### `dialysis_vital_revisions` — 院方更正前的生命徵象（14 欄；1204 迭代 45 新增）

**蒐集的意義**：稽核 HOSP-09。院方事後改了某個紀錄時間的數值（例如收縮壓 190 更正成 109），`dialysis_vital_records` 那一列改成新值，舊值整組留在這裡、記下是哪一次抓取改的——不默默改掉，事後看得出面板與速覽當時顯示的是什麼。**只補上原本空白的欄位（沒有蓋掉任何值）不留前一版**。護理師已確認、帶進事件記錄的值存在事件記錄自己的欄位，不受影響。遷移 `iteration45_hospital_sync`，只做加法；兩條外鍵都不帶級聯。

| 欄位                    | 型別                               | 給人看的說明                   | 給 Agent 的說明                                                                                                                | 匯出分類 |
| ----------------------- | ---------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                    | `TEXT`                             | 內部識別碼                     | 主鍵                                                                                                                           | 一般     |
| `vital_record_id`       | `TEXT` → `dialysis_vital_records`  | 被更正的是哪一筆生命徵象       | `ON DELETE NO ACTION`。有索引；同一筆被更正幾次就有幾列                                                                        | 一般     |
| `fetch_run_id`          | `TEXT` → `hospital_api_fetch_runs` | 寫入更正值的那一次抓取         | `ON DELETE NO ACTION`。有索引。那一輪的 `vital_corrected_count` 也數只補空白的筆數，所以這張表那一輪的列數可能比它少           | 一般     |
| `revised_at`            | `TS`                               | 什麼時候被更正                 | `DEFAULT CURRENT_TIMESTAMP`                                                                                                    | 一般     |
| `sbp_mmhg`              | `INT?`                             | 更正前的收縮壓                 | 以下十欄都是**更正前的值**，意義、單位與 `dialysis_vital_records` 同名欄位相同；整組照抄那一列被蓋掉前的樣子，沒變的欄位也照抄 | 一般     |
| `dbp_mmhg`              | `INT?`                             | 更正前的舒張壓                 | 同上                                                                                                                           | 一般     |
| `pulse_bpm`             | `INT?`                             | 更正前的脈搏                   | 同上                                                                                                                           | 一般     |
| `uf_cumulative_ml`      | `INT?`                             | 更正前的機器累計脫水量（毫升） | 同上                                                                                                                           | 一般     |
| `weight_pre_g`          | `INT?`                             | 更正前的透析前體重（公克）     | 同上                                                                                                                           | 一般     |
| `uf_set_ml`             | `INT?`                             | 更正前的設定脫水量（毫升）     | 同上                                                                                                                           | 一般     |
| `blood_flow_ml_min`     | `INT?`                             | 更正前的血流速（ml/min）       | 同上                                                                                                                           | 一般     |
| `dialysate_flow_ml_min` | `INT?`                             | 更正前的透析液流速（ml/min）   | 同上                                                                                                                           | 一般     |
| `venous_pressure_mmhg`  | `INT?`                             | 更正前的靜脈壓（mmHg）         | 同上                                                                                                                           | 一般     |
| `dialysate_temp_x10`    | `INT?`                             | 更正前的透析液溫度（℃ 乘 10）  | 同上                                                                                                                           | 一般     |

**索引**：`vital_record_id`、`fetch_run_id`

**誰寫這張表**：只有院方同步；同一輪的更正（寫前一版、覆蓋 `dialysis_vital_records`）在同一個交易裡，不會只寫一半。匯出歸「臨床數值」類。

______________________________________________________________________

## 十九、「本次透析」面板與跑馬燈（迭代 16）——沒有新表

1005 病人端首頁中間那一區由輪播改成「本次透析」面板與跑馬燈（SRS FR-P09～P11）。**一張表、一個欄位都沒加**，讀的是既有的表：

| 畫面上的東西                 | 讀哪裡                                                                        | 怎麼讀                                                                             |
| ---------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 血壓、累積脫水量兩張圖，脈搏 | `dialysis_vital_records`                                                      | 這次療程（`treatment_session_id`）的全部紀錄；值是 0 或空的那一筆不送              |
| 「預計」參考線、透析前體重   | 同上                                                                          | `uf_set_ml`、`weight_pre_g` 是透析層級的值，取最後一筆不是 0 的                    |
| 理想體重                     | `clinical_values` 的 `DRY_WEIGHT`                                             | 目前有效、不是 0、最近的一筆；不限這一次透析，不是今天的畫面會帶月日               |
| 目標脫水量                   | `clinical_values` 的 `UF_TARGET`                                              | 同上，但**只認與透析開始同一天的**——上一次透析的不拿來當今天的                     |
| 跑馬燈                       | `carousel_items`（＋`carousel_item_targets`、`carousel_item_device_targets`） | 在架上、期間內、指定給這一床、這台平板（1007 迭代 17.7）或全部床位；夜間一則都不送 |
| 每一則的播放                 | 寫 `carousel_view_events`                                                     | `layer = MARQUEE`                                                                  |

**送到平板的只有畫面要用的欄位**：時間與值。SRS 取捨表標「不顯示」的東西（靜脈壓、血流速、透析液設定、體溫、肝素、透析器、血管通路、低血壓預測、姓名、病歷號）本來就不在這幾張表裡，或在表裡但不讀。平板端的本機快取掛在 Session 前綴底下，綁定解除時一併清掉。

**`operational_settings` 多三個鍵**：`MARQUEE_CHARS_PER_MINUTE`（跑馬燈速度，預設 120 字／分鐘＝每秒 2 字，範圍 60～180）、 `MARQUEE_LEAD_PAUSE_SECONDS`（每一則開頭靜止，預設 3）、`MARQUEE_GAP_SECONDS`（兩則之間的空白，預設 5）。速度經長者試看之後，採用的值與試看結果寫在那一列的 `last_reason`。 **停用兩個鍵**：`CAROUSEL_CARD_INTERVAL_SECONDS`、`CAROUSEL_DETAIL_TIMEOUT_SECONDS`（跑馬燈不換卡、沒有細節頁）。列留在表裡，畫面上不再出現、改不到。

**`feature_flags` 多兩個鍵**：`TODAY_PANEL`（預設開啟）、`MARQUEE`（預設關閉）；**停用三個鍵**：`CAROUSEL_LAYER_1`～`3`，列與切換紀錄保留。

______________________________________________________________________

## 二十、跑馬燈內容的 AI 草稿與核准（迭代 17）——沒有新表

1005 SRS FR-N17：護理師不再寫衛教與公告，只核准 AI 生成的標題與內容；「一句話」拿掉。**只做加法**：`carousel_items` 加七欄，遷移 `iteration17_marquee_approval`。

| 欄位                  | 型別    | 給人看的說明                                           | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------- | ------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `approval_status`     | `TEXT`  | 這一則現在是產生中、待核准、已核准、已退回還是產生失敗 | 合法值 `GENERATING` / `PENDING` / `APPROVED` / `REJECTED` / `FAILED`（`CarouselApprovalStatus`），預設 `PENDING`。**病人端的查詢（`listPlayable`）只撈 `APPROVED`**——沒核准的不會被讀出來，不是讀出來再藏。核准、退回都是條件式更新（只動 `PENDING` 的那一列），兩人同時按不會核准兩次。遷移時既有的列由 `UPDATE … WHERE approval_status = 'PENDING'` 改成 `APPROVED`：它們是核准制度以前護理師直接上架的，本來就在播。⛔ 預設值刻意不是 `APPROVED`：新程式忘了指定時寧可不播 |
| `approved_by_id`      | `TEXT?` | 誰核准的                                               | 外鍵 → `nurses.id`，`ON DELETE NO ACTION`。核准制度以前上架的內容為空。撤回成待核准時清掉（原本的核准者留在稽核軌跡 `CAROUSEL_ITEM_REOPENED`）                                                                                                                                                                                                                                                                                                                                |
| `approved_at`         | `TS?`   | 什麼時候核准、上架                                     | 同上。畫面上「核准制度以前上架」就是這一欄為空的已核准內容                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `ai_job_id`           | `TEXT?` | 生成它的那一件背景工作                                 | 外鍵 → `ai_jobs.id`，`ON DELETE NO ACTION`。經它找得到那一次模型呼叫（`ai_jobs.ai_invocation_id` → `ai_invocations` 的模型、提示與輸出）；重新生成過的，最後一次那一筆記在 `ai_jobs` 上，每一次都在 `ai_invocations`                                                                                                                                                                                                                                                          |
| `announcement_reason` | `TEXT?` | 公告事由：護理師輸入的那一句（例如「10/10 停診」）     | 最長 100 字（`ANNOUNCEMENT_REASON_MAX_LENGTH`）。AI 只依它寫，送進模型的只有這一句。衛教與護理師直接寫的公告為空。**1201 迭代 39 起公告不再由 AI 寫，新的一則這一欄一律為空**，舊的照留                                                                                                                                                                                                                                                                                       |
| `topic_code`          | `TEXT?` | 衛教草稿的主題                                         | 附錄 C.6 的主題識別碼（衛教題庫 `quiz_topics.code`，`EDU_*`），**只能是啟用中的主題**。刻意不設外鍵，與 `education_contents.topic_code` 同一個寫法。公告為空。挑「最久沒生成過的主題」靠這一欄（~~1201 迭代 39 起不再挑~~：院內衛教改由護理師直接寫，`source = MANUAL` 的院內衛教這一欄必填，由護理師選）                                                                                                                                                                     |
| `source`              | `TEXT`  | 這一則是怎麼來的                                       | 合法值 `MANUAL`（護理師撰寫，含核准制度以前的全部內容）/ `AI_GENERATED` / `BUNDLED`（隨版本帶入）（`CarouselItemSource`），預設 `MANUAL`；**迭代 20 加** `PATIENT_SELECTED`（病友選的小撇步，建立者是登入不了的系統帳號「病友選的小撇步」）                                                                                                                                                                                                                                   |

**隨版本帶入的草稿**：院內推論端點就位之前（Q-07），衛教草稿由開發端事先生成、存在 `apps/api/src/modules/carousel/marquee-bundle.ts`， **首次啟動時匯入為 `PENDING`、`source = BUNDLED`**，建立者是「隨版本帶入」那個系統帳號。每一則寫一筆 `MARQUEE_DRAFT_IMPORTED` 稽核（記下生成的模型與閘道設定），整批再寫一筆以 `MARQUEE-BUNDLE-<版本>` 為 `target_id` 的——**有這一筆就不再匯入**，護理師全部退回之後重新啟動也不會再倒一次。

**稽核軌跡多七個動作**：`MARQUEE_DRAFT_REQUESTED`（要一份草稿）、`MARQUEE_DRAFT_GENERATED`（生成完成，記模型與次數）、`MARQUEE_DRAFT_IMPORTED`、 `CAROUSEL_ITEM_APPROVED`（記核准者、播放範圍、上下架時間；修改後核准時記下改前與改後＝留稿）、`CAROUSEL_ITEM_REJECTED`、`CAROUSEL_ITEM_REOPENED`、`CAROUSEL_ITEM_SCHEDULE_CHANGED`。 `CAROUSEL_ITEM_UPSERTED` 留著，迭代 17 起只用在「護理師寫一則公告（待核准）」。

**沒有送進模型的東西**：任何病人資料。衛教只送主題名稱與主題重點，公告只送事由；`ai_invocations.patient_id` 一律為空。

## 二十一、規則引擎與三項高風險功能（迭代 18）

**蒐集的意義**：風險分層（FR-P03）、療程中預警（FR-P05）、劑量調整參考（FR-N06）與適足性的趨勢推估（FR-N07 的預測部分）**一律由規則計算，不經語言模型**（SRS FR-R01）。這一節的七張表記四件事（第七張 `rule_gate_changes` 是 1010 迭代 18.1 加的書面確認閘門登記紀錄）：**規則與它的每一個版本**（門檻、文字範本、書面依據出處）、**每一次比對**（對誰、用哪一版、引用了哪幾筆資料、組出什麼字）、**誰檢視過、有沒有採納**（FR-R06、FR-N13）。規格書列的是四張；門檻值與引用的資料各拆一張明細表，不用 JSON 欄位承載（規範 6.1 第 2 條）。遷移 `iteration18_rule_engine`，只做加法。級聯刪除只留「版本 → 門檻」「比對 → 引用資料」兩條；其餘一律 `NO ACTION`——這些是治理紀錄，留存期限定案前不刪。

> **1028 迭代 31（FR-N21）**：第五項「連點成畫常模對照」也記在這幾張表，多一張 `rule_version_norm_strata`（規則版本的常模表），成為八張。遷移 `iteration31_connect_dots_norm`，只做加法（同一支另在 `patients` 加教育年數三欄，見第二章）。常模對照的比對記在那一盤標準版上（`subject_key = connect-dots:<那一盤>`），引用的資料是那一盤（`CONNECT_DOTS_BOARD`）與病人的年齡、教育年數（`PATIENT`）。對到常模表某一組一律 `met = true`（沒有門檻，每一則都要有人看過）；常模表沒有那個年齡的組時 `met = false`（「沒有對照」，不必檢視）。
>
> ⚠️ **這一節的表才是「系統的判讀」放的地方**。第四節的症狀與求助是病人自己說的，第十八節的生命徵象是院方量的；把它們拿來比門檻、組成文字的，只有這裡。每一筆比對都標了**合成資料或真實病人**（`data_mode`）與**當時版本是草稿還是生效中**：書面確認閘門沒開（`rule_gate_changes` 最新一列不是登記；迭代 18 時看的是院內主機設定檔，18.1 起改在系統管理登記）時，`data_mode = REAL` 的列一筆都不會出現。

### `rule_definitions` — 規則（7 欄）

| 欄位         | 型別   | 給人看的說明                                            | 給 Agent 的說明                                                                                                                                                                                       | 匯出分類 |
| ------------ | ------ | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`         | `TEXT` | 內部識別碼                                              | 主鍵                                                                                                                                                                                                  | 一般     |
| `rule_code`  | `TEXT` | 規則代號，印在每一則輸出裡（例如 RISK-IDWG-01）         | 唯一。第一次啟動寫入預設規則（`DEFAULT_RULE_DEFINITIONS`，迭代 31 起七條），**之後只補資料庫裡還沒有的代號**（迭代 31 的 NORM-TMTA-01，`RulesService.seedMissingDefaults`）；畫面上沒有新增規則的入口 | 一般     |
| `name`       | `TEXT` | 規則名稱                                                | —                                                                                                                                                                                                     | 一般     |
| `feature`    | `TEXT` | 屬於哪一項功能                                          | 合法值 `RISK_STRATIFICATION` / `INTRA_DIALYSIS_ALERT` / `DOSE_REFERENCE` / `ADEQUACY_PREDICTION` / `CONNECT_DOTS_NORM`（迭代 31）（`RuleFeature`，就是那一項的功能開關識別字）。有索引                | 一般     |
| `kind`       | `TEXT` | 比對的形態（體重增幅、收縮壓低於門檻的次數、同一時段…） | 合法值見 `RuleKind`（迭代 31 起七種，多 `TMT_A_NORM`）。決定後端用哪一個評估器（`modules/rules/evaluators.ts`）；新增一種形態才要改程式                                                               | 一般     |
| `active`     | `BOOL` | 整條規則還用不用                                        | `DEFAULT true`。目前沒有畫面會改它                                                                                                                                                                    | 一般     |
| `created_at` | `TS`   | 寫入時間                                                | 見共通欄位                                                                                                                                                                                            | 一般     |

### `rule_versions` — 規則版本（15 欄）

**一經使用即不可修改**（實作規格書 3.6 第 1 條）：有任何一筆 `rule_evaluations` 指向的版本，內容改不了；要改門檻就出新版本。

| 欄位                | 型別                        | 給人看的說明                           | 給 Agent 的說明                                                                                                                                                                                                                                            | 匯出分類 |
| ------------------- | --------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                | `TEXT`                      | 內部識別碼                             | 主鍵                                                                                                                                                                                                                                                       | 一般     |
| `definition_id`     | `TEXT` → `rule_definitions` | 哪一條規則                             | `ON DELETE NO ACTION`。與 `version_no` 唯一                                                                                                                                                                                                                | 一般     |
| `version_no`        | `INT`                       | 第幾版                                 | 從 1 起，新版本接在最大的後面                                                                                                                                                                                                                              | 一般     |
| `status`            | `TEXT`                      | 草稿、生效中、已停用                   | 合法值 `DRAFT` / `ACTIVE` / `RETIRED`（`RuleVersionStatus`），有索引。**草稿只對合成資料病人執行**；`source_citation` 是空的不得為 `ACTIVE`（FR-R02）；同一條規則同時只有一版 `ACTIVE`，新的生效時舊的改 `RETIRED`（同一個交易）；`RETIRED` 不能再生效     | 一般     |
| `met_template`      | `TEXT`                      | 符合時的文字範本                       | 大括號裡是這一種規則登記過的欄位（`RULE_KIND_BY_KEY[kind].placeholders`）。⛔ 出現 `RULE_CONCLUSION_WORDS`（風險、診斷、建議、低血壓…）存不進去（FR-R04）。最長 300 字                                                                                     | 一般     |
| `not_met_template`  | `TEXT`                      | 未符合時的文字範本                     | 同上                                                                                                                                                                                                                                                       | 一般     |
| `source_citation`   | `TEXT?`                     | 臨床端書面依據的出處                   | 空值＝標不了生效。預設規則只有兩條收縮壓相關的有值（同院 IDH 系統）                                                                                                                                                                                        | 一般     |
| `protocol_excerpt`  | `TEXT?`                     | 逐字照抄的 protocol 條文               | 劑量調整參考（`HB_OUT_OF_RANGE`）必填；符合時原樣接在輸出後面。不受結論字詞的限制（是原文引用）                                                                                                                                                            | 一般     |
| `note`              | `TEXT?`                     | 備註                                   | 預設規則：兩條收縮壓的寫套用同院 IDH 系統；其餘四條迭代 18 寫「合成資料示範值」，**18.1 起寫「開發端依文獻選的建議值，尚未經臨床端確認，不是書面依據」與出處**（文獻不填進 `source_citation`）                                                             | 一般     |
| `created_by_id`     | `TEXT?` → `nurses`          | 誰建立的                               | `ON DELETE NO ACTION`。系統建立的為空（畫面顯示「系統預設」）：第一次啟動寫入的第 1 版，以及 **18.1 起預設規則的門檻或備註改了時，啟動時補上的草稿版本**（`RulesService.upgradeDefaults`：沒有一版的門檻與備註跟新的一樣才補，有 `ACTIVE` 版本的規則不補） | 一般     |
| `created_at`        | `TS`                        | 建立時間                               | —                                                                                                                                                                                                                                                          | 一般     |
| `activated_by_id`   | `TEXT?` → `nurses`          | 誰標為生效                             | `ON DELETE NO ACTION`。只有系統管理者標得了                                                                                                                                                                                                                | 一般     |
| `activated_at`      | `TS?`                       | 什麼時候標為生效                       | —                                                                                                                                                                                                                                                          | 一般     |
| `activation_reason` | `TEXT?`                     | 標為生效的依據（誰確認的、哪一份文件） | 必填才標得了；同時寫進稽核 `RULE_VERSION_ACTIVATED`                                                                                                                                                                                                        | 自由文字 |
| `retired_at`        | `TS?`                       | 什麼時候被較新的版本取代               | —                                                                                                                                                                                                                                                          | 一般     |

### `rule_version_parameters` — 規則版本的門檻（4 欄）

| 欄位           | 型別                     | 給人看的說明 | 給 Agent 的說明                                                                                                                                       | 匯出分類 |
| -------------- | ------------------------ | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`           | `TEXT`                   | 內部識別碼   | 主鍵                                                                                                                                                  | 一般     |
| `version_id`   | `TEXT` → `rule_versions` | 哪一版       | `ON DELETE CASCADE`（主表 → 自己的明細）。與 `param_key` 唯一                                                                                         | 一般     |
| `param_key`    | `TEXT`                   | 哪一項門檻   | 合法值見那一種規則的 `params`（例如 `gainPercentTenths`、`nadirLowMmhg`）。畫面只顯示中文名稱與單位                                                   | 一般     |
| `value_scaled` | `INT`                    | 門檻值       | **整數＋小數位數**（小數位數由參數定義決定），不用浮點數（規範 6.2）：4.0% 存 40、1.20 存 120。超出參數定義的上下限存不進去（只擋打錯，不是臨床判斷） | 一般     |

### `rule_version_norm_strata` — 規則版本的常模表（9 欄，迭代 31）

**蒐集的意義**：連點成畫常模對照（FR-N21）的「規則」是一張常模表：依年齡、教育年數分組的平均與標準差，由臨床端書面提供（出處填在那一版的 `source_citation`）。與門檻同一條規則：版本一經使用就不能改。**沒有任何病人的資料**。預設規則 NORM-TMTA-01 第 1 版的 8 組是**開發端編的示範整數、不取自任何文獻**（備註標「合成資料示範用，不是常模」），沒有出處、標不了生效。

| 欄位                             | 型別                     | 給人看的說明                       | 給 Agent 的說明                                                                                               | 匯出分類 |
| -------------------------------- | ------------------------ | ---------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                             | `TEXT`                   | 內部識別碼                         | 主鍵                                                                                                          | 一般     |
| `version_id`                     | `TEXT` → `rule_versions` | 哪一版                             | `ON DELETE CASCADE`（主表 → 自己的明細；改未使用的草稿時整批刪掉重寫）。與 `sort_order` 唯一                  | 一般     |
| `sort_order`                     | `INT`                    | 第幾組                             | 從 1 起，照系統管理輸入的順序                                                                                 | 一般     |
| `age_min`、`age_max`             | `INT`                    | 這一組的年齡範圍（含兩端，歲）     | 18～110，下限不大於上限（`validateNormStrata`）                                                               | 一般     |
| `education_min`、`education_max` | `INT?`                   | 這一組的教育年數範圍（含兩端，年） | 0～30；**兩個都空＝不分教育程度**（只填一邊擋下）。同一位病人不會對到兩組：年齡與教育年數都重疊的兩組存不進去 | 一般     |
| `mean_tenths`                    | `INT`                    | 這一組點完的平均時間               | 十分之一秒的整數（42.5 秒存 425），5～300 秒                                                                  | 一般     |
| `sd_tenths`                      | `INT`                    | 這一組的標準差                     | 同上，1～200 秒。百分位＝以平均與標準差、假設常態分布換算（`normPercentile`，越快越高，封頂第 1、99 百分位）  | 一般     |

### `rule_evaluations` — 每一次比對（13 欄）

**同一版規則對同一筆資料只比一次**（`rule_version_id`＋`patient_id`＋`subject_key` 唯一）：定時比對（每 3 分鐘）與護理師按「立即比對」撞在一起，唯一鍵擋下後一筆。資料不夠（例如還沒有透析前體重）就不寫這一列。

| 欄位                    | 型別                           | 給人看的說明                   | 給 Agent 的說明                                                                                                                                   | 匯出分類 |
| ----------------------- | ------------------------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                    | `TEXT`                         | 內部識別碼                     | 主鍵                                                                                                                                              | 一般     |
| `rule_version_id`       | `TEXT` → `rule_versions`       | 用哪一版                       | `ON DELETE NO ACTION`。**永遠指向當時的版本**，之後出了新版本也不改                                                                               | 一般     |
| `patient_id`            | `TEXT` → `patients`            | 哪一位病人                     | `ON DELETE NO ACTION`。與 `evaluated_at` 組成索引                                                                                                 | 一般     |
| `treatment_session_id`  | `TEXT?` → `treatment_sessions` | 哪一次療程                     | `ON DELETE NO ACTION`。風險分層與療程中預警才有；劑量調整參考與適足性推估為空                                                                     | 一般     |
| `subject_key`           | `TEXT`                         | 比的是哪一筆資料               | `session:<療程>`、`hb:<血紅素那一筆臨床數值>`、`ktv:<最近一次適足性計算>`、`connect-dots:<那一盤標準版>`（迭代 31）                               | 一般     |
| `feature`               | `TEXT`                         | 屬於哪一項功能                 | 冗餘保留，待檢視依開關篩選不必再 join 兩層                                                                                                        | 一般     |
| `met`                   | `BOOL`                         | 符不符合                       | 只有 `true` 的是要檢視的輸出；與 `evaluated_at` 組成索引。常模對照：對到一組就是 `true`，常模表沒有那個年齡的組是 `false`（護理端寫「沒有對照」） | 一般     |
| `statement`             | `TEXT`                         | 組出來的那一句事實陳述         | 由版本範本組出，**不經模型**（FR-R01、FR-R04）。不含姓名與病歷號；劑量調整參考符合時條文原樣接在後面                                              | 一般     |
| `data_mode`             | `TEXT`                         | 這位病人是合成資料還是真實病人 | 合法值 `SYNTHETIC` / `REAL`（`RuleDataMode`），依病歷號前綴判定（規範第 10 條）。閘門沒開時不會有 `REAL`                                          | 一般     |
| `version_status_at_run` | `TEXT`                         | 比對當下這一版是草稿還是生效中 | `DRAFT` 只會出現在 `SYNTHETIC`                                                                                                                    | 一般     |
| `trigger`               | `TEXT`                         | 定時比對還是有人按了立即比對   | 合法值 `SCHEDULED` / `MANUAL`（`RuleTrigger`）                                                                                                    | 一般     |
| `triggered_by_id`       | `TEXT?` → `nurses`             | 誰按的                         | `ON DELETE NO ACTION`。定時比對為空                                                                                                               | 一般     |
| `evaluated_at`          | `TS`                           | 比對的時間                     | —                                                                                                                                                 | 一般     |

### `rule_evaluation_inputs` — 一次比對引用的資料（8 欄）

「點開看得到完整依據」（FR-R03）的那一半。來源不只一張表，比照 `audit_logs` 以來源型別＋識別碼記錄，**並留下當時的值**——來源那一列之後被更正，依據照樣看得到比對當下的數字。

| 欄位            | 型別                        | 給人看的說明                                                        | 給 Agent 的說明                                                                                                                                                                                  | 匯出分類 |
| --------------- | --------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`            | `TEXT`                      | 內部識別碼                                                          | 主鍵                                                                                                                                                                                             | 一般     |
| `evaluation_id` | `TEXT` → `rule_evaluations` | 哪一次比對                                                          | `ON DELETE CASCADE`（主表 → 自己的明細）。有索引                                                                                                                                                 | 一般     |
| `sort_order`    | `INT`                       | 顯示順序                                                            | 從 1 起                                                                                                                                                                                          | 一般     |
| `source_type`   | `TEXT`                      | 資料來自哪裡                                                        | 合法值 `VITAL_RECORD` / `CLINICAL_VALUE` / `HELP_REQUEST` / `TREATMENT_SESSION` / `ADEQUACY_CALCULATION` / `CONNECT_DOTS_BOARD` / `PATIENT`（後兩個迭代 31）（`RuleInputSource`）                | 一般     |
| `source_id`     | `TEXT`                      | 那一列的識別碼                                                      | **刻意不設外鍵**（來源表不只一種）。對到 `dialysis_vital_records`、`clinical_values`、`help_requests`、`treatment_sessions`、`adequacy_calculations`、`connect_dots_boards`、`patients` 其中之一 | 一般     |
| `label`         | `TEXT`                      | 這一筆是什麼（「本次透析前體重」「求助『頭暈、冒冷汗、快昏倒』」…） | 由評估器組出；求助用按下當時的字（`help_requests.category_label`）                                                                                                                               | 一般     |
| `value_text`    | `TEXT`                      | 當時的值（含單位）                                                  | 例如「64.0 kg」「開始後第 120 分鐘 86 mmHg（開始收縮壓 130，門檻 90）」                                                                                                                          | 一般     |
| `observed_at`   | `TS?`                       | 那一筆的時間（量測時間、按下的時間）                                | —                                                                                                                                                                                                | 一般     |

### `rule_evaluation_reviews` — 檢視與是否採納（6 欄）

| 欄位                 | 型別                        | 給人看的說明 | 給 Agent 的說明                                                                                                       | 匯出分類 |
| -------------------- | --------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                 | `TEXT`                      | 內部識別碼   | 主鍵                                                                                                                  | 一般     |
| `evaluation_id`      | `TEXT` → `rule_evaluations` | 哪一則輸出   | `ON DELETE NO ACTION`。有索引。**一筆都沒有＝待檢視**，即時總覽一直顯示；可以不只一筆（換人看、改判斷），以最新的為準 | 一般     |
| `reviewer_id`        | `TEXT` → `nurses`           | 誰檢視的     | `ON DELETE NO ACTION`                                                                                                 | 一般     |
| `adopted`            | `BOOL`                      | 有沒有採納   | 只能對 `met = true` 的比對登記                                                                                        | 一般     |
| `not_adopted_reason` | `TEXT?`                     | 未採納的原因 | 選填，最長 300 字；採納時一律為空。連同採納與否寫進稽核 `RULE_OUTPUT_REVIEWED`                                        | 自由文字 |
| `reviewed_at`        | `TS`                        | 檢視的時間   | —                                                                                                                     | 一般     |

**稽核軌跡多九個動作**：`RULE_DEFAULTS_SEEDED`（第一次啟動寫入預設規則）、`RULE_VERSION_CREATED`、`RULE_VERSION_UPDATED`（只有沒用過的草稿）、`RULE_VERSION_ACTIVATED`、 `RULE_VERSION_CHANGE_REJECTED`（沒有出處標為生效、改用過的版本、範本有結論字詞…）、`RULE_EVALUATION_REQUESTED`（按了立即比對）、`RULE_EVALUATION_BLOCKED`（真實病人被閘門擋下；定時比對同一位病人一天記一筆）、 `RULE_OUTPUT_REVIEWED`、`RULE_GATE_STATE_RECORDED`（啟動時閘門狀態與上一次記的不同才記；**18.1 起不再產生**）。 18.1 再多一個：`RULE_GATE_CHANGED`（系統管理者登記或取消登記書面確認，記文號與理由）。預設規則補上草稿版本時沿用 `RULE_DEFAULTS_SEEDED`，`detail` 寫「補上草稿版本」與哪幾條第幾版。

### `rule_gate_changes` — 書面確認閘門的登記紀錄（6 欄，迭代 18.1）

法務／資訊室對 TFDA 分類的書面確認（SRS FR-R08）。**只增不改**：每一次登記或取消登記都是新的一列，**最新一列就是現況**；一列都沒有＝從來沒登記過（閘門沒開）。迭代 18 時閘門是院內主機設定檔的 `HIGH_RISK_WRITTEN_CONFIRMATION`；1010 使用者指示改放進系統管理，設定檔不再有這一項。

| 欄位            | 型別              | 給人看的說明                         | 給 Agent 的說明                                                                                           | 匯出分類 |
| --------------- | ----------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`            | 內部識別碼                           | 主鍵                                                                                                      | 一般     |
| `opened`        | `BOOL`            | 這一次是登記（開）還是取消登記（關） | 現況＝最新一列的這一欄（同時要有 `reference`）                                                            | 一般     |
| `reference`     | `TEXT?`           | 書面確認的文號                       | 登記時必填、最長 200 字（`RULE_GATE_REFERENCE_MAX_LENGTH`）；取消登記時為空。只是給人核對的字，系統不解析 | 一般     |
| `reason`        | `TEXT`            | 理由                                 | 必填。連同文號寫進稽核 `RULE_GATE_CHANGED`                                                                | 自由文字 |
| `changed_by_id` | `TEXT` → `nurses` | 誰登記或取消的                       | `ON DELETE NO ACTION`。只有系統管理者（`system:configure`）做得到                                         | 一般     |
| `changed_at`    | `TS`              | 什麼時候                             | `DEFAULT now`，有索引（取最新一列用）                                                                     | 一般     |

**沒有送進模型的東西**：這一節的全部。規則模組不引用 AI 閘道與模型供應者（`verify:iteration18` 第 1 步逐檔檢查），比對前後 `ai_invocations` 一筆都不多（`verify:iteration18:api` 第 6 步）。

______________________________________________________________________

## 二十二、管理儀表板、獎勵制度與對外揭露（迭代 19）

**蒐集的意義**：成效儀表板（FR-M06）、各班工作量（FR-M05）、獎勵制度（FR-M08～M11）、臨時調動候補（FR-M03）與對外報表（FR-X01～X04）。 **算數字用的全部是既有紀錄**（求助、護理紀錄、衛教、症狀問卷的時間戳；FDE 評估 5.1），這一節的表只存三種東西：**定義**（指標、計分規則、技能標記）、**算過一次就不再改的結果**（每日快照、結算的計分、產生的對外報表）、**人的決定**（計分期間、更正申請、核准）。規格書列的是七張；對外報表的指標與每一格、護理師的技能標記各一張，不用 JSON 欄位承載（規範 6.1 第 2 條）。遷移 `iteration19_performance_rewards_external`，只做加法。級聯刪除只留「對外報表 → 指標、每一格」兩條（主表 → 自己的明細）；其餘一律 `NO ACTION`。

> ⚠️ **這一節是「跟人有關的數字」放的地方，硬性界線三條**（實作規格書 3.10、《資料庫使用規範》11.2）：
>
> 1. **沒有總分、沒有排名**欄位——`reward_scores` 一列只有一條規則；要排就在查詢時算（目前畫面上也不排）
> 1. **沒有任何一張表同時掛護理師與病人**——計分事件只有流程面，歸給做那件事的人，不看病人的臨床結果
> 1. **不回寫任何臨床資料表**——讀臨床資料走唯讀連線、只取算數字要的欄位（不取姓名、病歷號、床號）
>
> 每一次看別人的個人層級數字（L3）、每一次查稽核原始列（L4），寫在 `audit_logs`（`PERFORMANCE_L3_QUERIED`、`AUDIT_LOG_QUERIED`），不另開表。

### `metric_definitions` — 指標定義（9 欄）

| 欄位            | 型別    | 給人看的說明                 | 給 Agent 的說明                                                                                                                             | 匯出分類 |
| --------------- | ------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`  | 內部識別碼                   | 主鍵                                                                                                                                        | 一般     |
| `code`          | `TEXT`  | 指標代號                     | 唯一。真本是 `@hd/shared` 的 `METRIC_DEFINITIONS`（九條），啟動時補上沒有的；**已有的不回頭改**，改名只改共用定義                           | 一般     |
| `label`         | `TEXT`  | 指標名稱                     | 寫入當時的名稱                                                                                                                              | 一般     |
| `unit`          | `TEXT`  | 單位                         | —                                                                                                                                           | 一般     |
| `scale`         | `INT`   | 小數位數                     | 值以「整數＋小數位數」記錄（規範 6.2）                                                                                                      | 一般     |
| `level`         | `TEXT`  | 最細到哪一級                 | 目前全部是 `L1`；切到透析班別的數字由端點宣告為 L2                                                                                          | 一般     |
| `direction`     | `TEXT`  | 越低越好、越高越好、沒有方向 | 合法值 `LOWER_IS_BETTER` / `HIGHER_IS_BETTER` / `NEUTRAL`。決定畫面寫「改善」還是「變差」                                                   | 一般     |
| `baseline_code` | `TEXT?` | 對照哪一條成效基準           | `baseline_measurements.metric_code`；沒有對應的為空。量的不是同一件事的（衛教次數）照樣填，但共用定義標 `baselineComparable: false`，不相減 | 一般     |
| `created_at`    | `TS`    | 寫入時間                     | —                                                                                                                                           | 一般     |

### `metric_snapshots` — 每日指標快照（8 欄）

| 欄位            | 型別                          | 給人看的說明       | 給 Agent 的說明                                                                                                                                                  | 匯出分類 |
| --------------- | ----------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`                        | 內部識別碼         | 主鍵                                                                                                                                                             | 一般     |
| `definition_id` | `TEXT` → `metric_definitions` | 哪一個指標         | `ON DELETE NO ACTION`。與 `period_date`、`scope_key` 唯一                                                                                                        | 一般     |
| `period_date`   | `TS`                          | 哪一天（台北日期） | 存「當日 00:00 UTC」，與 `treatment_sessions.scheduled_date` 同一套。有索引                                                                                      | 一般     |
| `scope_key`     | `TEXT`                        | 範圍               | `UNIT`（全單位）或 `MORNING` / `AFTERNOON` / `EVENING`（透析班別）。**沒有個人**                                                                                 | 一般     |
| `value_scaled`  | `INT?`                        | 值                 | 沒有樣本時為空                                                                                                                                                   | 一般     |
| `value_scale`   | `INT`                         | 小數位數           | —                                                                                                                                                                | 一般     |
| `sample_size`   | `INT`                         | 樣本數             | —                                                                                                                                                                | 一般     |
| `computed_at`   | `TS`                          | 什麼時候算的       | **一天過完才記，記了不改**：啟動時與之後每小時補還沒記的日子（往回最多 60 天），今天不記。之後補登的結案不回頭改已記的那一天；儀表板的期間值是當場算的，不受影響 | 一般     |

### `reward_rules` — 計分規則（14 欄）

**一經公告即不可修改**：要改就以它為底新增一版（同一個 `rule_code`，`version_no` 加一），公告新版時同代號原本公告中的那一版改 `RETIRED`（同一個交易）。設定內容對全體護理師公開（已公告與已停用的都看得到，FR-M08）。

| 欄位               | 型別               | 給人看的說明            | 給 Agent 的說明                                                                                                                                                                                                                                                                                   | 匯出分類 |
| ------------------ | ------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`             | 內部識別碼              | 主鍵                                                                                                                                                                                                                                                                                              | 一般     |
| `rule_code`        | `TEXT`             | 規則代號（RW-HELP-01…） | 與 `version_no` 唯一                                                                                                                                                                                                                                                                              | 一般     |
| `version_no`       | `INT`              | 第幾版                  | —                                                                                                                                                                                                                                                                                                 | 一般     |
| `event_source`     | `TEXT`             | 算哪一種事              | 合法值（`RewardEventSource`，**只有流程面**）：`HELP_RESOLVED_COMPLETE`（結案且處理方式與結果都有填，歸結案者）、`NURSING_RECORD_SIGNED`（歸簽核者）、`EDUCATION_REVIEWED`（衛教核可或退回，歸審閱者）、`FOLLOW_UP_CLOSED`（追蹤事項完成，歸完成者）。⛔ 不得加回應速度、不得加任何病人的臨床結果 | 一般     |
| `title`            | `TEXT`             | 名稱                    | —                                                                                                                                                                                                                                                                                                 | 一般     |
| `description`      | `TEXT`             | 說明                    | —                                                                                                                                                                                                                                                                                                 | 一般     |
| `points_per_event` | `INT`              | 每件幾點                | 0～100。預設的都是 1（只表示「這件事算」；1018 起五條），權重待護理部確認（Q-20）                                                                                                                                                                                                                 | 一般     |
| `status`           | `TEXT`             | 草稿、已公告、已停用    | 合法值 `DRAFT` / `PUBLISHED` / `RETIRED`，有索引。第一次啟動寫入的預設規則是 `DRAFT`（1018 起五條；已存在的環境只改系統寫的、還是草稿的那幾條，見第三十節）；草稿不計分                                                                                                                           | 一般     |
| `created_by_id`    | `TEXT?` → `nurses` | 誰建立的                | `ON DELETE NO ACTION`。預設規則為空                                                                                                                                                                                                                                                               | 一般     |
| `created_at`       | `TS`               | 建立時間                | —                                                                                                                                                                                                                                                                                                 | 一般     |
| `published_by_id`  | `TEXT?` → `nurses` | 誰公告的                | `ON DELETE NO ACTION`。只有護理長（`reward:manage`）                                                                                                                                                                                                                                              | 一般     |
| `published_at`     | `TS?`              | 什麼時候公告            | —                                                                                                                                                                                                                                                                                                 | 一般     |
| `publish_reason`   | `TEXT?`            | 公告依據                | 必填才公告得了；同時寫稽核 `REWARD_RULE_PUBLISHED`                                                                                                                                                                                                                                                | 自由文字 |
| `retired_at`       | `TS?`              | 什麼時候停用            | —                                                                                                                                                                                                                                                                                                 | 一般     |

### `reward_periods` — 計分期間（14 欄；1204 迭代 45 加一欄；1205 迭代 46 加兩欄）

| 欄位            | 型別               | 給人看的說明                                        | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                         | 匯出分類 |
| --------------- | ------------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`             | 內部識別碼                                          | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                    | 一般     |
| `label`         | `TEXT`             | 名稱                                                | —                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |
| `start_date`    | `TS`               | 起日                                                | 「當日 00:00 UTC」，含頭含尾                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `end_date`      | `TS`               | 訖日                                                | 同上。與進行中的期間重疊的開不起來                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `mode`          | `TEXT`             | 觀察期或計分期                                      | `OBSERVATION`（只計算不計分，FR-M09）/ `SCORING`。計分期要「獎勵計分」開著才開得起來                                                                                                                                                                                                                                                                                                                    | 一般     |
| `status`        | `TEXT`             | 進行中、已結算                                      | `OPEN` / `CLOSED`，有索引。**過了訖日才能結算**                                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `opened_by_id`  | `TEXT` → `nurses`  | 誰開始的                                            | `ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                                                                                   | 一般     |
| `opened_at`     | `TS`               | —                                                   | —                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |
| `closed_by_id`  | `TEXT?` → `nurses` | 誰結算的                                            | `ON DELETE NO ACTION`                                                                                                                                                                                                                                                                                                                                                                                   | 一般     |
| `closed_at`     | `TS?`              | —                                                   | —                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |
| `scored`        | `BOOL`             | 結算時有沒有產生點數                                | `DEFAULT false`。計分期而且結算當下「獎勵計分」開著才是 true；觀察期一律 false。**已結算的觀察期是兩個績效開關的開啟條件**                                                                                                                                                                                                                                                                              | 一般     |
| `count_from`    | `TS?`              | 這一期從什麼時候開始算事件（迭代 45，稽核 GAME-07） | 建立期間時寫入「獎勵制度」開關的開啟時間，**之後不再變**；計分範圍只看這一欄，不再每次查開關最後一次切換的時間（以前一切換開關，進行中的期間事件數會歸零）。遷移把既有的期間補成升級當下的開啟時間；開關從沒開過為空                                                                                                                                                                                    | 一般     |
| `event_count`   | `INT?`             | 這一期一共幾件計分事件（迭代 46，稽核 GAME-O2）     | 結算時寫入，與計分用同一次撈出的事件，含沒有指名的；**全單位的件數，不分人、不含個人**。期間總覽遇到已結算而且這一欄有值的，直接用它、不再重撈計分事件。進行中的期間為空；迭代 46 以前結算的期間遷移不回填（要跑整套計分事件查詢，遷移的 SQL 做不到），留空，總覽照舊即時算。**結算後就凍結**：之後補指名、認領核准，總覽的件數不再跟著變（計分本來就凍結在結算那一刻）；自我檢視那一期的件數照舊即時算 | 一般     |
| `unnamed_count` | `INT?`             | 其中沒有指名的件數（迭代 46）                       | 與 `event_count` 同時寫入、同樣全單位不分人；「沒有指名」＝事件沒有處理者，或指名到待確認、沒被確認的名冊身分。總覽的「未指名比例」＝這一欄除以 `event_count`。空值的規則同 `event_count`                                                                                                                                                                                                               | 一般     |

### `reward_scores` — 結算出來的計分（7 欄）

| 欄位             | 型別                      | 給人看的說明 | 給 Agent 的說明                                                                      | 匯出分類 |
| ---------------- | ------------------------- | ------------ | ------------------------------------------------------------------------------------ | -------- |
| `id`             | `TEXT`                    | 內部識別碼   | 主鍵                                                                                 | 一般     |
| `period_id`      | `TEXT` → `reward_periods` | 哪一期       | `ON DELETE NO ACTION`。與 `nurse_id`、`reward_rule_id` 唯一                          | 一般     |
| `nurse_id`       | `TEXT` → `nurses`         | 哪一位護理師 | `ON DELETE NO ACTION`，有索引                                                        | 一般     |
| `reward_rule_id` | `TEXT` → `reward_rules`   | 哪一版規則   | `ON DELETE NO ACTION`。結算當下公告中的那一版；之後停用照樣指著它                    | 一般     |
| `event_count`    | `INT`                     | 算到幾件     | 已接受「這一筆不該算」的事件不算                                                     | 一般     |
| `points`         | `INT`                     | 點數         | `event_count × points_per_event`。**沒有總分欄**：一位護理師一期的總點數只在查詢時加 | 一般     |
| `computed_at`    | `TS`                      | 什麼時候算的 | 衍生資料：結算後接受了一筆更正，那位護理師那一期的列整批換掉                         | 一般     |

### `score_disputes` — 計分更正申請（12 欄）

| 欄位            | 型別                      | 給人看的說明             | 給 Agent 的說明                                                                                               | 匯出分類 |
| --------------- | ------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`                    | 內部識別碼               | 主鍵                                                                                                          | 一般     |
| `period_id`     | `TEXT` → `reward_periods` | 哪一期                   | `ON DELETE NO ACTION`                                                                                         | 一般     |
| `nurse_id`      | `TEXT` → `nurses`         | 誰提出的                 | `ON DELETE NO ACTION`。與 `period_id` 有索引                                                                  | 一般     |
| `kind`          | `TEXT`                    | 這一筆不該算、少算了一筆 | `EXCLUDE_EVENT` / `MISSING_EVENT`。接受「這一筆不該算」後那一筆不再計入；「少算了一筆」只留紀錄，由護理長查證 | 一般     |
| `event_source`  | `TEXT?`                   | 哪一種事件               | `RewardEventSource`                                                                                           | 一般     |
| `event_id`      | `TEXT?`                   | 哪一筆                   | 來源表的識別碼（比照 `audit_logs` 以型別＋識別碼指向，不掛外鍵）。只能指提出者自己那一期的事件                | 一般     |
| `description`   | `TEXT`                    | 申請的說明               | —                                                                                                             | 自由文字 |
| `status`        | `TEXT`                    | 處理中、已接受、未接受   | `OPEN` / `ACCEPTED` / `REJECTED`，有索引                                                                      | 一般     |
| `filed_at`      | `TS`                      | 提出時間                 | —                                                                                                             | 一般     |
| `decided_by_id` | `TEXT?` → `nurses`        | 誰處理的                 | `ON DELETE NO ACTION`。不能是提出者自己                                                                       | 一般     |
| `decided_at`    | `TS?`                     | —                        | —                                                                                                             | 一般     |
| `decision_note` | `TEXT?`                   | 查證結果                 | 必填才處理得了                                                                                                | 自由文字 |

### `nurse_skill_tags` — 護理師的技能標記（5 欄）

| 欄位             | 型別              | 給人看的說明 | 給 Agent 的說明                                                                                        | 匯出分類 |
| ---------------- | ----------------- | ------------ | ------------------------------------------------------------------------------------------------------ | -------- |
| `id`             | `TEXT`            | 內部識別碼   | 主鍵                                                                                                   | 一般     |
| `nurse_id`       | `TEXT` → `nurses` | 哪一位       | `ON DELETE NO ACTION`。與 `tag` 唯一                                                                   | 一般     |
| `tag`            | `TEXT`            | 標記         | 護理長自己訂的字，系統不預設；每人最多 10 個、每個 20 字內。臨時調動候補依「與請假的人相同的標記」排序 | 一般     |
| `assigned_by_id` | `TEXT` → `nurses` | 誰標的       | `ON DELETE NO ACTION`                                                                                  | 一般     |
| `assigned_at`    | `TS`              | —            | —                                                                                                      | 一般     |

### `external_reports` — 對外報表（15 欄；迭代 26.1 加 2 欄，見第二十九節）

**產生階段就排除**：只存聚合值，樣本少於 5 的分組**不寫進資料庫**（只記拿掉了幾組）；姓名、病歷號、床號、工作 ID、精確時間戳在計算時就不取，期間只到「日」（《資料庫使用規範》12.2）。

| 欄位                     | 型別               | 給人看的說明             | 給 Agent 的說明                                                                    | 匯出分類 |
| ------------------------ | ------------------ | ------------------------ | ---------------------------------------------------------------------------------- | -------- |
| `id`                     | `TEXT`             | 內部識別碼               | 主鍵                                                                               | 一般     |
| `title`                  | `TEXT`             | 報表名稱                 | 產生時與每一格一起過禁止欄位的檢查（`findForbiddenExternalText`），命中整份不產生  | 一般     |
| `recipient`              | `TEXT`             | 給誰                     | —                                                                                  | 一般     |
| `purpose`                | `TEXT`             | 用途                     | —                                                                                  | 一般     |
| `from_date`              | `TS`               | 起日                     | 「當日 00:00 UTC」                                                                 | 一般     |
| `to_date`                | `TS`               | 訖日                     | 最晚昨天（只報過完的日子）                                                         | 一般     |
| `grouping`               | `TEXT`             | 怎麼分組                 | `UNIT`（全單位）/ `TREATMENT_SHIFT`（透析班別）                                    | 一般     |
| `suppressed_group_count` | `INT`              | 樣本不足、沒呈現的分組數 | —                                                                                  | 一般     |
| `status`                 | `TEXT`             | 待核准、已核准、已退回   | `PENDING_APPROVAL` / `APPROVED` / `REJECTED`，有索引。**只有 `APPROVED` 取得出來** | 一般     |
| `generated_by_id`        | `TEXT` → `nurses`  | 誰產生的                 | `ON DELETE NO ACTION`                                                              | 一般     |
| `generated_at`           | `TS`               | —                        | —                                                                                  | 一般     |
| `decided_by_id`          | `TEXT?` → `nurses` | 誰核准或退回             | `ON DELETE NO ACTION`。不能是產生者；暫由護理長與最高權限帳號擔任（Q-21）          | 一般     |
| `decided_at`             | `TS?`              | —                        | —                                                                                  | 一般     |
| `decision_note`          | `TEXT?`            | 核准或退回的說明         | —                                                                                  | 自由文字 |
| `export_count`           | `INT`              | 取出了幾次               | `DEFAULT 0`。每一次取出另寫稽核 `EXTERNAL_REPORT_EXPORTED`                         | 一般     |

### `external_report_metrics` — 報表要了哪些指標（4 欄）

| 欄位          | 型別                        | 給人看的說明 | 給 Agent 的說明                                                 | 匯出分類 |
| ------------- | --------------------------- | ------------ | --------------------------------------------------------------- | -------- |
| `id`          | `TEXT`                      | 內部識別碼   | 主鍵                                                            | 一般     |
| `report_id`   | `TEXT` → `external_reports` | 哪一份       | `ON DELETE CASCADE`（主表 → 自己的明細）。與 `metric_code` 唯一 | 一般     |
| `metric_code` | `TEXT`                      | 哪一個指標   | 整個指標都因樣本不足被拿掉時，這裡照樣查得到「有要過」          | 一般     |
| `sort_order`  | `INT`                       | 順序         | —                                                               | 一般     |

### `external_report_items` — 報表的每一格（9 欄）

| 欄位           | 型別                        | 給人看的說明 | 給 Agent 的說明                      | 匯出分類 |
| -------------- | --------------------------- | ------------ | ------------------------------------ | -------- |
| `id`           | `TEXT`                      | 內部識別碼   | 主鍵                                 | 一般     |
| `report_id`    | `TEXT` → `external_reports` | 哪一份       | `ON DELETE CASCADE`，有索引          | 一般     |
| `sort_order`   | `INT`                       | 順序         | —                                    | 一般     |
| `metric_code`  | `TEXT`                      | 哪一個指標   | —                                    | 一般     |
| `metric_label` | `TEXT`                      | 指標名稱     | 產生當時的名稱                       | 一般     |
| `group_label`  | `TEXT`                      | 哪一組       | 「全單位」或「早班」「午班」「晚班」 | 一般     |
| `value_text`   | `TEXT`                      | 值           | 產生當時的文字，之後不重算           | 一般     |
| `unit`         | `TEXT`                      | 單位         | —                                    | 一般     |
| `sample_size`  | `INT`                       | 樣本數       | 一定 ≥ 5                             | 一般     |

## 二十三、平板現有功能的遊戲化（迭代 20）

**蒐集的意義**：問卷、衛教、跑馬燈開始做心理支援（SRS FR-P17、FR-P18、FR-N19；實作規格書 4.20）。這一節記三件事：**病人能選的預設小撇步**（資料，不是程式常數）、**哪位病人在哪一次透析選了哪一則**、**護理師對病人回的貼圖或預設回覆與病人什麼時候看到**。

**我的衛教小本子不另存**：亮了哪些主題，每次由 `quiz_answers`（主題、對錯）與 `quiz_attempts.submitted_at` 算（`notebookLitTopics`，同一個主題連對兩題亮起，亮了不熄）。遷移 `iteration20_gamification_existing`，只做加法：三張新表、`carousel_items` 多一欄可為空的 `peer_tip_preset_id`（以 `ADD COLUMN` 加，不重建表）。三張表一條級聯都不帶。這是遊戲化的第一批資料，照《資料庫使用規範》第 19 條比照平板其他資料：留存、告知與同意相同；**沒有任何自由文字欄**——病人不能打字分享，護理師的回覆也只有代號。

> 遊戲盤面快照（規範 6.1 的 JSON 例外）**不在這一節**：迭代 20 沒有遊戲，快照在第二十四節的 `game_saves`（迭代 21）。

### `peer_tip_presets` — 預設小撇步（8 欄）

病人看完衛教後能選的那幾則。**首次啟動時寫入 12 則預設**（`@hd/shared` 的 `DEFAULT_PEER_TIP_PRESETS`；表裡有任何一列就不再寫），之後一律以資料表為準，護理長在系統管理「內容與選項 → 病友小撇步」改字、停用、新增（實作規格書 3.14 的護欄）。

| 欄位         | 型別          | 給人看的說明                   | 給 Agent 的說明                                                                                                                                              | 匯出分類 |
| ------------ | ------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`         | `TEXT`        | 內部識別碼                     | 主鍵                                                                                                                                                         | 一般     |
| `code`       | `TEXT` UNIQUE | 識別碼（例如 `TIP_FLUID_ICE`） | upsert 的條件，**建立後不可改**：改了就是新增一則                                                                                                            | 一般     |
| `topic_code` | `TEXT?`       | 跟哪個衛教主題有關             | 附錄 C.6 的主題識別碼（`quiz_topics.code`），刻意不設外鍵（與 `education_contents.topic_code` 同一個寫法）。空值＝不限主題。病人端選單先列這次透析碰過的主題 | 一般     |
| `text`       | `TEXT`        | 小撇步原文                     | 上限 53 字（`PEER_TIP_TEXT_MAX_CHARS`）：加上署名「（本中心病友）」要在跑馬燈內容 60 字內。用字限在自帶字型的子集裡                                          | 一般     |
| `active`     | `BOOL`        | 還能不能選                     | 預設 1。**停用是唯一的移除方式**，沒有刪除                                                                                                                   | 一般     |
| `sort_order` | `INT`         | 排序                           | —                                                                                                                                                            | 一般     |
| `created_at` | `TS`          | 寫入時間                       | —                                                                                                                                                            | 一般     |
| `updated_at` | `TS`          | 最後修改時間                   | 改字不影響已核准上架的那一則（跑馬燈播的是核准當時的字）                                                                                                     | 一般     |

**稽核**：首次寫入 `PEER_TIP_PRESETS_SEEDED`；每一次改字、停用、新增 `PEER_TIP_PRESET_UPSERTED`（改前、改後、理由）。

### `peer_tip_submissions` — 病人選的小撇步（5 欄）

| 欄位                   | 型別                          | 給人看的說明   | 給 Agent 的說明                                                                                      | 匯出分類 |
| ---------------------- | ----------------------------- | -------------- | ---------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                        | 內部識別碼     | 主鍵                                                                                                 | 一般     |
| `patient_id`           | `TEXT` → `patients`           | 哪一位病人選的 | `ON DELETE NO ACTION`。**不會送到任何一台平板、也不會出現在跑馬燈**：播出時署名只到「本中心病友」    | 一般     |
| `treatment_session_id` | `TEXT` → `treatment_sessions` | 哪一次透析     | `ON DELETE NO ACTION`。與 `preset_id` 唯一：**同一次透析同一則只算一次**（重送、連點回 `duplicate`） | 一般     |
| `preset_id`            | `TEXT` → `peer_tip_presets`   | 選了哪一則     | `ON DELETE NO ACTION`。**沒有文字欄**：病人只能選，不能打字                                          | 一般     |
| `submitted_at`         | `TS`                          | 什麼時候選的   | 與 `patient_id` 有索引；1205 迭代 46（稽核 DATA-O2）另有單欄索引，成效儀表板依期間查                 | 一般     |

選了之後系統確保那一則有一份待核准的跑馬燈草稿（`carousel_items.item_kind = PEER_TIP`）：已經有一份在等核准或在架上就不再多建。稽核 `PEER_TIP_SUBMITTED`，操作者是那台平板。

### `nurse_replies` — 被聽見的回覆（8 欄）

護理師對心情問卷「想讓我們知道的事」回一張貼圖或一句預設回覆；病人**下一次透析開始時**看到一次。**以病人為準存，不以平板**（換平板照樣看得到）。

| 欄位          | 型別                | 給人看的說明           | 給 Agent 的說明                                                                                                                                                                                                                                                                   | 匯出分類 |
| ------------- | ------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`          | `TEXT`              | 內部識別碼             | 主鍵                                                                                                                                                                                                                                                                              | 一般     |
| `patient_id`  | `TEXT` → `patients` | 回給哪一位病人         | `ON DELETE NO ACTION`。與 `seen_at` 有索引                                                                                                                                                                                                                                        | 一般     |
| `source_kind` | `TEXT`              | 回的是哪一種東西       | 合法值 `FEEDBACK_COMMENT`、`FLOWER_GIFT`（`NurseReplySource`；後者 1010 迭代 21 加，送花關著時回不了）                                                                                                                                                                            | 一般     |
| `source_id`   | `TEXT`              | 回的是哪一筆           | `FEEDBACK_COMMENT` 時是 `feedback_responses.id`，**必須是這位病人寫了字的那一份**；`FLOWER_GIFT` 時是 `flower_gifts.id`，必須是這位病人送的（服務層檢查，刻意不設外鍵：來源種類會變多）。同一筆只回一次（服務層，409）                                                            | 一般     |
| `reply_code`  | `TEXT`              | 回了什麼               | 合法值見 `NURSE_REPLY_PRESETS`：貼圖 `STICKER_HEART` / `STICKER_THUMBS_UP` / `STICKER_SUN` / `STICKER_HAND_HEART`、預設回覆 `TEXT_HEARD` / `TEXT_THANKS` / `TEXT_WILL_CARE`；送花只能回 `TEXT_THANKS_FLOWER`（「謝謝你的花」，`NURSE_REPLY_CODES_BY_SOURCE`）。**沒有自由文字欄** | 一般     |
| `nurse_id`    | `TEXT` → `nurses`   | 哪位護理師回的         | `ON DELETE NO ACTION`。只給護理端看（誰回的），**平板拿不到**。這不是績效資料：不計分、不統計誰回了幾則                                                                                                                                                                           | 一般     |
| `created_at`  | `TS`                | 什麼時候回的           | 1205 迭代 46（稽核 DATA-O2）起有索引，成效儀表板依期間查。平板只收 `created_at` **早於這次透析開始**（`treatment_sessions.started_at`，沒有就是綁定時間）的——這次透析裡才寫的，等下一次                                                                                           | 一般     |
| `seen_at`     | `TS?`               | 病人在平板上看到的時間 | 平板一出現就回報；只動這位病人自己的、還沒看過的。**護理端不據此做任何未讀數或提醒**（H-13）                                                                                                                                                                                      | 一般     |

**稽核**：`NURSE_REPLY_SENT`（誰、對哪一份、回了什麼）。

### `carousel_items` 多一欄

| 欄位                 | 型別                         | 給人看的說明                   | 給 Agent 的說明                                                                                                                                                                        | 匯出分類 |
| -------------------- | ---------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `peer_tip_preset_id` | `TEXT?` → `peer_tip_presets` | 病友小撇步出自哪一則預設小撇步 | `ON DELETE NO ACTION`。只有 `item_kind = PEER_TIP` 的有值。**同一則同時只有一份在等核准或在架上**（`findOpenPeerTip`）；護理端核准清單的「選過幾次」由它對到 `peer_tip_submissions` 算 | 一般     |

______________________________________________________________________

## 二十四、透析小花園、送花、共同花園（迭代 21）

**蒐集的意義**：小花園是遊戲化的骨幹（SRS FR-P16、FR-P19、FR-S17；實作規格書 4.21）。這一節記四件事：**每位病人的花園存到哪裡**（換平板、換床接得上）、**每一步做了什麼**（斷線補送的依據，也是將來狀態評估的資料）、**送給護理站的花**、**每一班每個月大家一起種的花園**。遷移 `iteration21_garden_gifts_shared`，只做加法：六張新表，既有的表一欄都不動（`nurse_replies.source_kind` 多一種值，不是新欄位）。六張表一條級聯都不帶。照《資料庫使用規範》第 19 條比照平板其他資料：留存、告知與同意相同；**沒有任何自由文字欄**。 **植物沒有自己的表**（實作規格書 4.21 列的 `garden_plants` 沒有建）：狀態評估與彙總都不查它，只在盤面快照裡。

### `game_saves` — 遊戲盤面快照（8 欄）

**《資料庫使用規範》6.1 第 2 條的唯一例外**：每位病人每款遊戲一列，快照是一段 JSON 文字，只用來「接著玩」——整份讀出、整份寫回。

| 欄位             | 型別                | 給人看的說明       | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 匯出分類 |
| ---------------- | ------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`             | `TEXT`              | 內部識別碼         | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | 一般     |
| `patient_id`     | `TEXT` → `patients` | 哪一位病人的       | `ON DELETE NO ACTION`。與 `game_code` 唯一（每位病人每款一列）。**以病人為準，不以平板**                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 一般     |
| `game_code`      | `TEXT`              | 哪一款遊戲         | 合法值 `GARDEN`、`MAHJONG`（1011 迭代 22，快照格式見第二十五節）、`ALBUM`（1011 迭代 23，快照格式見第二十六節）、`CONNECT_DOTS`（1027 迭代 29，快照格式見第三十二節）（`GameCode`）                                                                                                                                                                                                                                                                                                                                                                     | 一般     |
| `format_version` | `INT`               | 快照的格式第幾版   | 花園 1018 起第 2 版（迭代 24.4，見第二十七節），麻將、相簿第 1 版。讀出時認不得就**擋下、不猜、不覆寫**（後端回 422）；舊版的升級寫在程式裡（`upgradeGardenSnapshot` 把第 1 版轉成第 2 版），不動資料庫結構                                                                                                                                                                                                                                                                                                                                             | 一般     |
| `snapshot`       | `TEXT`              | 花園現在的樣子     | JSON：12 格（每格是空地或一棵植物：平板產生的植物編號、種子、花的代號、成長點數、這次療程的照顧點數）、算到第幾次療程、澆過水的療程、給過的養分、種過幾棵、開過哪幾種；第 2 版（迭代 24.4）多花園編號、這次療程種了幾顆、在等的訪客與判斷的紀錄、看過哪幾種訪客（第二十七節）。**寫入前與讀出後都驗格式（白名單欄位）、上限 16 KB**；一份約 300～900 位元組。⛔ **沒有病人識別資料、臨床數值，也沒有任何其他資料表的編號**（「第幾次療程」是序數，不是療程的編號）；⛔ **資料庫裡不查它的內容**（程式裡沒有任何查 JSON 內容的函式），也沒有任何表參照它 | 一般     |
| `last_seq`       | `INT`               | 已經套用到第幾步   | 平板只送得進 `last_seq + 1`；接不上回「衝突」與這一份——每一步的序號因此不顛倒                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `created_at`     | `TS`                | 第一次存檔的時間   | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |
| `updated_at`     | `TS`                | 最後一次存檔的時間 | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |

**誰寫這張表**：`GardenService`。~~第一次點開花園時不寫（空花園照算），第一步之後才有這一列~~ **1018 起（迭代 24.4）第一次點開花園就寫下空花園**：花園編號（小訪客照它算）從那時起固定；點開花園時若這段期間有新的療程，會把成長寫回去。

### `game_events` — 每一步的操作紀錄（16 欄；迭代 22 再加 12 欄，見第二十五節；迭代 24.4 再加 1 欄，見第二十七節）

統計、評估、彙總要用的東西**一律在這裡**，不從快照裡挖（規範 6.1 例外第 5 條）。

| 欄位                   | 型別                          | 給人看的說明           | 給 Agent 的說明                                                                                                                                                                                                                           | 匯出分類 |
| ---------------------- | ----------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                        | 內部識別碼             | 主鍵                                                                                                                                                                                                                                      | 一般     |
| `patient_id`           | `TEXT` → `patients`           | 哪一位病人             | `ON DELETE NO ACTION`。與 `game_code`、`seq` 唯一                                                                                                                                                                                         | 一般     |
| `treatment_session_id` | `TEXT` → `treatment_sessions` | 哪一次療程             | `ON DELETE NO ACTION`。由後端依這台平板這次的綁定決定，**不由平板傳**                                                                                                                                                                     | 一般     |
| `game_code`            | `TEXT`                        | 哪一款遊戲             | 同上。與 `occurred_at` 有索引                                                                                                                                                                                                             | 一般     |
| `seq`                  | `INT`                         | 第幾步                 | 這位病人這款遊戲從 1 起連續編號                                                                                                                                                                                                           | 一般     |
| `client_id`            | `TEXT` UNIQUE                 | 平板產生的識別碼       | 重送同一步不會多一筆（斷線補送）                                                                                                                                                                                                          | 一般     |
| `action`               | `TEXT`                        | 做了什麼               | `PLANT` 種下、`WATER` 澆水、`NOURISH` 給養分、`GIFT` 送給護理站、`SHARE` 種到大家的花園；1018 迭代 24.4 起多 `LOOK`（點開花園時判斷一次小訪客要不要來）、`VISITOR`（點開門口的訪客）；麻將（迭代 22）見第二十五節；格式不對的記 `INVALID` | 一般     |
| `applied`              | `BOOL`                        | 這一步有沒有套用       | 做不了的一步（重複澆水、沒做的任務給養分；迭代 24.4 起還有這次療程的 3 顆種完了的第 4 顆、同一次療程第二次判斷、沒有訪客時點訪客）記 0，**序號照樣用掉**                                                                                  | 一般     |
| `plot_index`           | `INT?`                        | 自己花園的第幾格       | 0～11                                                                                                                                                                                                                                     | 一般     |
| `seed_kind`            | `TEXT?`                       | 種下的是哪一種種子     | `TREE` / `FIELD` / `COURTYARD`（`SeedKind`）                                                                                                                                                                                              | 一般     |
| `flower_code`          | `TEXT?`                       | 哪一種花               | 種下時抽到的花，或送出、種走的那一朵（`FlowerCode`）                                                                                                                                                                                      | 一般     |
| `nutrient_kind`        | `TEXT?`                       | 哪一種養分             | `SYMPTOMS` / `FEEDBACK` / `EDUCATION`，1011 迭代 22 起多 `GAME`（這一次療程完成過至少一桌麻將；迭代 23 起記憶相簿看完一次也算，兩款都做也只有一份）（`NutrientKind`）。**只看那個任務做了沒，不讀答案**                                   | 一般     |
| `shared_garden_id`     | `TEXT?` → `shared_gardens`    | 種到大家的花園的哪一座 | `ON DELETE NO ACTION`。**誰種了共同花園的哪一格只記在這裡**，畫面上不出現                                                                                                                                                                 | 一般     |
| `shared_plot_index`    | `INT?`                        | 那一座的第幾格         | —                                                                                                                                                                                                                                         | 一般     |
| `occurred_at`          | `TS`                          | 平板上發生的時間       | 平板時鐘偏差超過兩天就改用伺服器時間（只用來決定「當季的花」）                                                                                                                                                                            | 一般     |
| `received_at`          | `TS`                          | 後端收到的時間         | 斷線補送時與 `occurred_at` 不同                                                                                                                                                                                                           | 一般     |

**不寫稽核軌跡**：送花、種花都在這張表；稽核軌跡再寫一次「誰」，共同花園的種花人就多一個查得到的地方。

### `garden_collection` — 花園圖鑑的花（4 欄；1018 起畫面上叫「圖鑑」，照種子分頁）

| 欄位               | 型別                | 給人看的說明           | 給 Agent 的說明                                                                                                    | 匯出分類 |
| ------------------ | ------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`               | `TEXT`              | 內部識別碼             | 主鍵                                                                                                               | 一般     |
| `patient_id`       | `TEXT` → `patients` | 哪一位病人             | `ON DELETE NO ACTION`。與 `flower_code` 唯一                                                                       | 一般     |
| `flower_code`      | `TEXT`              | 開過哪一種花           | `FlowerCode`；花的名字與一句說明在 `@hd/shared` 的 `FLOWER_CATALOG`（《透析中的遊戲化之二：小花園的植物》第 3 節） | 一般     |
| `first_bloomed_at` | `TS`                | 第一次開出這種花的時間 | 之後再開不改。**送走、種走之後照樣在**                                                                             | 一般     |

### `flower_gifts` — 送給護理站的花（5 欄）

| 欄位                   | 型別                          | 給人看的說明   | 給 Agent 的說明                                                                                                                     | 匯出分類 |
| ---------------------- | ----------------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                        | 內部識別碼     | 主鍵                                                                                                                                | 一般     |
| `patient_id`           | `TEXT` → `patients`           | 誰送的         | `ON DELETE NO ACTION`。只給專業版病人趨勢那一格看；**總覽螢幕的花瓶只有花與床號**（床號取那一次療程的平板或療程的床，不存在這張表） | 一般     |
| `treatment_session_id` | `TEXT` → `treatment_sessions` | 哪一次療程送的 | `ON DELETE NO ACTION`                                                                                                               | 一般     |
| `flower_code`          | `TEXT`                        | 哪一種花       | `FlowerCode`                                                                                                                        | 一般     |
| `given_at`             | `TS`                          | 什麼時候送的   | 花瓶只列當地今天的（跨日清空）。有索引                                                                                              | 一般     |

⛔ **沒有護理師欄位**：不記哪位護理師收到，也沒有任何以護理師為單位的查詢（《資料庫使用規範》11.2：那就是病人對特定護理師的評分）。護理師回的「謝謝你的花」在 `nurse_replies`（`source_kind = FLOWER_GIFT`）。

### `shared_gardens` — 共同花園的一座（9 欄）

一班（療程的班別：早、午、晚，不分星期）一個月一片，超過一座上限就平均分成幾座。**第一朵花種下時才建**：那個月沒人種就沒有列，也就不歸檔。

| 欄位              | 型別   | 給人看的說明   | 給 Agent 的說明                                                                                                                                                     | 匯出分類 |
| ----------------- | ------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`              | `TEXT` | 內部識別碼     | 主鍵                                                                                                                                                                | 一般     |
| `shift`           | `TEXT` | 哪一班         | `MORNING` / `AFTERNOON` / `EVENING`（`TreatmentShift`）。**種進哪一班一律取種花那一次療程的 `treatment_sessions.shift`**，不用病人平常的班別、不由平板傳            | 一般     |
| `year_month`      | `TEXT` | 哪個月         | `YYYY-MM`，伺服器所在地時間。與 `shift`、`board_index` 唯一                                                                                                         | 一般     |
| `board_index`     | `INT`  | 第幾座         | 從 0 起                                                                                                                                                             | 一般     |
| `plot_count`      | `INT`  | 這一座幾格     | 6 的倍數、最多 24（營運參數）。依上個月：全部種滿 ×1.5、種下的不到一半就是種下格數 ×1.5（不少於起始格數）、其他不變（`nextSharedGardenTotal`、`splitSharedGarden`） | 一般     |
| `background_code` | `TEXT` | 背景是哪一張   | `M01-A`～`M12-B`，兩年一輪（偶數年 A、奇數年 B）。**歸檔後不換**                                                                                                    | 一般     |
| `status`          | `TEXT` | 開放中或已歸檔 | `OPEN` / `ARCHIVED`。跨月後下一次讀寫時補做歸檔（排程或讀取時補做結果一樣）                                                                                         | 一般     |
| `archived_at`     | `TS?`  | 歸檔的時間     | —                                                                                                                                                                   | 一般     |
| `created_at`      | `TS`   | 建立的時間     | —                                                                                                                                                                   | 一般     |

**歸檔不刪**，留存比照平板其他資料（規範第 19 條）。圖鑑「我們的花園」只列這位病人那個月透析過的班別的歸檔（由 `treatment_sessions` 算，不另存）。

### `shared_garden_plots` — 共同花園的一格（5 欄）

| 欄位               | 型別                      | 給人看的說明 | 給 Agent 的說明                                                                                                                 | 匯出分類 |
| ------------------ | ------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`                    | 內部識別碼   | 主鍵                                                                                                                            | 一般     |
| `shared_garden_id` | `TEXT` → `shared_gardens` | 哪一座       | `ON DELETE NO ACTION`。與 `plot_index` 唯一：**同一格同時被種，後到的那一個撞到唯一鍵退回**（「這一格剛剛有人種了，換一格吧」） | 一般     |
| `plot_index`       | `INT`                     | 第幾格       | —                                                                                                                               | 一般     |
| `flower_code`      | `TEXT`                    | 什麼花       | `FlowerCode`                                                                                                                    | 一般     |
| `planted_at`       | `TS`                      | 種下的時間   | —                                                                                                                               | 一般     |

⛔ **沒有病人欄位**：只看得到花。誰種的只在 `game_events`；共同花園的回應也沒有人數。

______________________________________________________________________

## 二十五、麻將連連看與狀態評估彙整（迭代 22）

**蒐集的意義**：麻將連連看是遊戲裡資料最乾淨的一款（SRS FR-P16、FR-N20；實作規格書 4.22）。這一節記兩件事：**麻將的每一步**（存檔的依據，也是狀態評估彙整唯一的來源）、**彙整怎麼算**。遷移 `iteration22_mahjong_trends`，只做加法：`game_events` 多十二個**可為空**的欄位與一個索引（`patient_id`、`game_code`、`table_no`），花園的列這十二欄都是空的。沒有新表。照《資料庫使用規範》第 19 條比照平板其他資料：留存、告知與同意相同；**沒有任何自由文字欄**。**「狀態評估彙整」開關關著時照樣寫**（FR-N20：只是不顯示）。

**麻將的存檔**在 `game_saves`（`game_code = 'MAHJONG'`）：快照是 JSON，只有難度級數、連續順利／要提示的桌數、開過與完成過幾桌、還沒消完的那一桌（這一桌的編號、第幾桌、是不是今日牌局與哪一天哪一班、大小、要不要連線、每一格的牌碼、重排過幾次、這一桌的提示與點錯次數）、最近完成過的今日牌局識別。驗格式與上限 16 KB 同第二十四節（`validateMahjongSnapshot`）。⛔ 沒有病人識別資料、臨床數值與其他資料表的編號；**存牌碼不存圖**（換牌面不影響存檔）。

### `game_events` — 迭代 22 加的 12 欄（麻將的每一步）

`action` 的麻將值：`NEW_TABLE` 開一桌、`PAIR` 消一對、`MISS` 點錯（兩張不一樣或連不起來）、`HINT` 按提示。

| 欄位                           | 型別    | 給人看的說明                   | 給 Agent 的說明                                                                                                       | 匯出分類 |
| ------------------------------ | ------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------- | -------- |
| `table_no`                     | `INT?`  | 這位病人的第幾桌               | 從 1 起，由快照的「開過幾桌」接著編（伺服器算，不由平板傳）。**狀態評估「前 10 桌只當練習」看它**；與病人、遊戲有索引 | 一般     |
| `daily_table`                  | `BOOL?` | 是不是今日牌局                 | 今日牌局的人數只數這一欄是 1 的開桌與完成（依那一次療程的日期與班別，取消的療程不算）                                 | 一般     |
| `tile_a`、`tile_b`             | `INT?`  | 兩張牌在牌面上的格子           | 0 起，由左而右、由上而下（迭代 27 起最大的一桌 4×12，最多到 47）。提示那一步記框起來的那一對                          | 一般     |
| `tile_code`                    | `TEXT?` | 消掉的是哪一種牌               | `MahjongTileCode`（`M1`～`M9`、`P1`～`P9`、`S1`～`S9`、`EAST`…`RED`）。只有套用了的 `PAIR` 有值                       | 一般     |
| `elapsed_ms`                   | `INT?`  | 找到這一對花了多久（毫秒）     | 平板量：從開這一桌、上一對、提示、回到牌局起算，後端夾在 0～10 分鐘。**病人端從不顯示**（沒有計時）                   | 一般     |
| `tap_offset_a`、`tap_offset_b` | `INT?`  | 兩次點的位置離牌心多遠         | 以「牌心到角落」為 1000 的千分比；鍵盤按下沒有座標是 null。`PAIR` 與 `MISS` 有值                                      | 一般     |
| `hinted`                       | `BOOL?` | 這一對是不是提示框起來的那一對 | 是的話不算進「找一對的時間」                                                                                          | 一般     |
| `table_completed`              | `BOOL?` | 這一步消完了整桌               | 「完成了幾桌」、今日牌局的完成人數、小花園「遊戲的養分」都看它                                                        | 一般     |
| `reshuffled`                   | `BOOL?` | 這一步之後重排了剩下的牌       | 沒有能消的牌時自動重排（永遠不會卡死）                                                                                | 一般     |
| `level`                        | `INT?`  | 這一步時的難度級數             | 0 起：0～4 是迭代 22 的五級，1018 迭代 27 加 5（4×10）、6（4×12），前面的編號不變。**病人端不顯示**，只供研究分析     | 一般     |

**不寫稽核軌跡**：每一步都在這張表，與送花、種花同一個判斷。調閱（看的那一方）才寫稽核，見下方。

### 狀態評估彙整：讀的時候才算

**不建表**（實作規格書 4.22 的兩個選項之一「沿用心情問卷的做法」）：心情問卷的趨勢偏離本來就是讀的時候算；另存陳述會多一份會過期的拷貝。怎麼算（`@hd/shared` 的 `mahjongTableRecords`、`evaluateMahjongTrends`，版本 `GAME-TREND-v1`）：

1. 只讀這位病人套用了的麻將步驟，依 `table_no` 整理成「完成的每一桌」：找一對的時間的中位數（提示那一對不算）、提示次數、點錯次數、點的位置的中位數。沒完成的桌不算
1. 完成不到 11 桌：**不產生任何陳述**（前 10 桌只當練習）
1. 近期＝最近 14 天完成、而且不在練習期的桌；基準＝近期之前、不在練習期的最近 20 桌的中位數（**只跟本人比**）。近期不到 3 桌或基準不到 5 桌：說資料不夠，不硬算
1. 每一句都是「近 N 天完成的 M 桌，……中位數是……，比自己過去 K 桌的中位數（……）多／少……」。時間與距離用百分比、提示與點錯用次數；差距達設定幅度（30%、2 次）只在句尾多一行字，**不觸發任何動作**

七個門檻是營運參數（`GAME_TREND_*`，「前幾桌只當練習」不得低於 10）。每一次調閱寫一筆稽核 `GAME_TREND_VIEWED`（誰、哪一位病人、版本、幾句陳述）；病人詳細資訊本身另寫 `PATIENT_DETAIL_VIEWED`。

______________________________________________________________________

## 二十六、老台灣記憶相簿（迭代 23）

**蒐集的意義**：記憶相簿讓長輩當「懂的人」（SRS FR-P16、FR-S17；實作規格書 4.23；子文件《[透析中的遊戲化之三：記憶相簿的主題](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-album/index.md)》）。這一節記兩件事：**圖卡**（以資料表存、護理端可以改、改了就是新的一版）、**每看完一張的作答**（存檔的依據，也是護理端「可以聊的話題」、共同記憶的人數與小花園養分唯一的來源）。遷移 `iteration23_memory_album`，只做加法：四張新表，不動任何既有的表。照《資料庫使用規範》第 19 條比照平板其他資料：留存、告知與同意相同；**沒有任何自由文字欄**（病人沒有打字的地方）、**沒有任何護理師欄位**。

**圖卡怎麼進資料表**：後端啟動時把 `@hd/shared` 的 `ALBUM_SEED_CARDS`（起始 60 張）裡**資料表還沒有的代號**寫進去（第 1 版、上架中，建立者是系統），寫一筆稽核 `ALBUM_CARDS_SEEDED`。已經有的一律不碰（護理端改過的字、下架的不會被蓋回去）；之後每一季新加的圖卡照同一份常數往下加，下一次啟動自動補進來。之後平板、出卡、檢查作答一律讀資料表（實作規格書 3.14 第 5 條，沒有雙軌）。

**相簿的存檔**在 `game_saves`（`game_code = 'ALBUM'`）：快照是 JSON，只有翻開過幾次、看完過幾次、還沒看完的那一次（平板產生的編號、第幾次、這一次的幾張圖卡代號、看到第幾張），以及每一張圖卡的四個數字（看過幾次、跳過幾次、最後一次出現在第幾次、點過「想起某個人」沒有）。只用來排下一次要出哪幾張（子文件第 8 節）。驗格式與上限 16 KB 同第二十四節（`validateAlbumSnapshot`）；一張約 25 位元組，300 張的紀錄約 9 KB。⛔ 沒有病人識別資料、臨床數值與其他資料表的編號（存的是圖卡代號）；**存代號不存圖**。

### `album_cards` — 圖卡（10 欄）

| 欄位                       | 型別          | 給人看的說明                 | 給 Agent 的說明                                                                                                                                                                                     | 匯出分類 |
| -------------------------- | ------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                       | `TEXT`        | 內部識別碼                   | 主鍵                                                                                                                                                                                                | 一般     |
| `code`                     | `TEXT` UNIQUE | 圖卡代號，例如 `RICE_COOKER` | 大寫英文、數字、底線（`ALBUM_CODE_PATTERN`）。**建立後不改**，也是病人端的圖檔名 `assets/album/<代號>.svg`。upsert 的條件就是它                                                                     | 一般     |
| `theme`                    | `TEXT`        | 哪一個主題                   | `AlbumTheme`：`KITCHEN` 灶腳與餐桌 / `TRAVEL` 出門與交通 / `HOME` 家裡的東西 / `PLAY` 小時候的玩具 / `FESTIVAL` 過年過節 / `WORK` 做工與店面；以後新增的主題照同一組往下加                          | 一般     |
| `question_kind`            | `TEXT`        | 題型                         | `WHAT`（這是什麼？三個選項、一個答案）/ `HAD`（你家以前有沒有？有／沒有／不記得，沒有對錯）                                                                                                         | 一般     |
| `familiarity`              | `INT`         | 熟悉度                       | 1 第一眼就認得、2 大多數人認得、3 比較少見。出卡時常見的先出                                                                                                                                        | 一般     |
| `sort_order`               | `INT`         | 同一個熟悉度裡的先後         | 起始 60 張照子文件第 4 節的順序（10、20…），之後補進來的接在最後                                                                                                                                    | 一般     |
| `active`                   | `BOOL`        | 上架中                       | `DEFAULT true`。**下架（停用）是唯一的移除方式**，隨時可以下架；平板拿不到下架的，但已經翻開的那一次照樣看得完。開關「老台灣記憶相簿」的開啟條件數的是這一欄為 1 的張數（至少 60 張、六個主題都有） | 一般     |
| `current_version`          | `INT`         | 目前是第幾版                 | 指向 `album_card_versions.version`                                                                                                                                                                  | 一般     |
| `created_at`、`updated_at` | `TS`          | 建立、最後修改時間           | —                                                                                                                                                                                                   | 一般     |

### `album_card_versions` — 圖卡的每一版（9 欄）

改名稱、說明、選項的字或答案任何一項，**整份複製成新的一版再套上改動**，同一個交易完成（3.14 第 3 條）；舊版照留，作答記的是它當時看的那一版，還原得出當時的字。

| 欄位            | 型別                   | 給人看的說明         | 給 Agent 的說明                                                                                    | 匯出分類 |
| --------------- | ---------------------- | -------------------- | -------------------------------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`                 | 內部識別碼           | 主鍵                                                                                               | 一般     |
| `card_id`       | `TEXT` → `album_cards` | 哪一張               | `ON DELETE CASCADE`（唯一一條級聯路徑：圖卡 → 版本 → 選項；服務層沒有任何刪除）。與 `version` 唯一 | 一般     |
| `version`       | `INT`                  | 第幾版               | 從 1 起；**一張一張各自算**，不是整份題庫一個版本                                                  | 一般     |
| `name`          | `TEXT`                 | 翻出答案時的標題     | 12 字以內（`ALBUM_NAME_MAX_CHARS`）                                                                | 一般     |
| `note`          | `TEXT`                 | 翻出答案時的一句說明 | 40 字以內（`ALBUM_NOTE_MAX_CHARS`；子文件建議 8～30 字）                                           | 一般     |
| `answer_code`   | `TEXT?`                | 「這是什麼？」的答案 | `album_card_options.code` 的其中一個；「你家以前有沒有？」是 NULL                                  | 一般     |
| `created_by_id` | `TEXT?` → `nurses`     | 誰改的               | `ON DELETE NO ACTION`。首次寫入的預設內容是 NULL                                                   | 一般     |
| `change_reason` | `TEXT?`                | 為什麼改             | 至少 2 字；同一段文字連同改前改後也寫進稽核 `ALBUM_CARD_UPDATED`                                   | 自由文字 |
| `created_at`    | `TS`                   | 這一版的時間         | —                                                                                                  | 一般     |

### `album_card_options` — 「這是什麼？」的三個選項（5 欄）

| 欄位         | 型別                           | 給人看的說明             | 給 Agent 的說明                                                                  | 匯出分類 |
| ------------ | ------------------------------ | ------------------------ | -------------------------------------------------------------------------------- | -------- |
| `id`         | `TEXT`                         | 內部識別碼               | 主鍵                                                                             | 一般     |
| `version_id` | `TEXT` → `album_card_versions` | 哪一版的                 | `ON DELETE CASCADE`。與 `code` 唯一                                              | 一般     |
| `code`       | `TEXT`                         | 選項代號，例如 `STOVE_2` | **建立後不改**，改的只有字；作答與答案都存代號，所以拿舊版送來的作答照樣對得起來 | 一般     |
| `label`      | `TEXT`                         | 選項的字                 | 8 字以內（`ALBUM_OPTION_MAX_CHARS`；子文件建議 2～6 字），同一張的三個不重複     | 一般     |
| `sort_order` | `INT`                          | 顯示的順序               | 答案在第一、二、三個位置的都有                                                   | 一般     |

### `album_responses` — 每看完一張的作答（19 欄）

護理端的回應主題、共同記憶的人數、小花園的養分**一律讀這裡**，不從快照裡挖（規範 6.1 例外第 5 條）。序號與 clientId 也在這裡（相簿的每一步就是一張的作答，不另寫 `game_events`）。

| 欄位                   | 型別                          | 給人看的說明                 | 給 Agent 的說明                                                                                                                                             | 匯出分類 |
| ---------------------- | ----------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                        | 內部識別碼                   | 主鍵                                                                                                                                                        | 一般     |
| `patient_id`           | `TEXT` → `patients`           | 哪一位病人                   | `ON DELETE NO ACTION`。與 `seq` 唯一；與 `card_id` 有索引                                                                                                   | 一般     |
| `treatment_session_id` | `TEXT` → `treatment_sessions` | 看在哪一次療程               | 伺服器依平板這次的綁定決定，不由平板傳。共同記憶的「這一班、今天」看這一次療程的日期與班別（取消的療程不算）。有索引                                        | 一般     |
| `seq`                  | `INT`                         | 第幾步                       | 這位病人在相簿從 1 起連續編號（與 `game_saves.last_seq` 同一條）；平板只送得進 `last_seq + 1`                                                               | 一般     |
| `client_id`            | `TEXT` UNIQUE                 | 平板產生的識別碼             | 重送同一張不會多一筆（斷線補送）                                                                                                                            | 一般     |
| `applied`              | `BOOL`                        | 這一步有沒有套用             | 做不了的一步（不是這一次的下一張、選項不是這一張的）記 0，**序號照樣用掉**                                                                                  | 一般     |
| `card_id`              | `TEXT?` → `album_cards`       | 哪一張                       | `ON DELETE NO ACTION`。平板送來的代號認不得時是 NULL。與 `occurred_at` 有索引                                                                               | 一般     |
| `card_version`         | `INT?`                        | 平板顯示的是第幾版           | 舊版也照收，記下它看的版本（實作規格書 4.23 開發端判斷）                                                                                                    | 一般     |
| `round_no`             | `INT?`                        | 這位病人第幾次翻開相簿       | 從 1 起                                                                                                                                                     | 一般     |
| `position`             | `INT?`                        | 這一次的第幾張               | 0 起，最多 4                                                                                                                                                | 一般     |
| `round_completed`      | `BOOL?`                       | 這一張是這一次的最後一張     | 看完一次（跳過的也算看過）。**小花園「遊戲的養分」看它**（與作答無關）                                                                                      | 一般     |
| `choice_code`          | `TEXT?`                       | 選了哪一個                   | 「這是什麼？」是選項代號，「你家以前有沒有？」是 `YES` / `NO` / `NOT_SURE`；跳過是 NULL                                                                     | 一般     |
| `correct`              | `BOOL?`                       | 「這是什麼？」有沒有選到答案 | 照收到時的那一版算；「你家以前有沒有？」與跳過是 NULL。**病人端、護理端都不顯示**（畫面上沒有任何「錯」，回應主題沒有答對率），只留給日後經倫理審查的研究   | 一般     |
| `sticker_used`         | `BOOL`                        | 點了「我用過」               | `DEFAULT false`                                                                                                                                             | 一般     |
| `sticker_had_one`      | `BOOL`                        | 點了「我家也有」             | `DEFAULT false`。共同記憶的人數數它與 `choice_code = 'YES'`                                                                                                 | 一般     |
| `sticker_someone`      | `BOOL`                        | 點了「想起某個人」           | `DEFAULT false`。⛔ **永遠不進任何彙總、任何護理端統計數字**（實作規格書 4.23 驗收第 3 條）：只在那一位病人的回應主題裡看得到；出卡時點過的那一張不主動重出 | 一般     |
| `skipped`              | `BOOL`                        | 按了「跳過這張」             | `DEFAULT false`。跳過時沒有作答、沒有貼紙                                                                                                                   | 一般     |
| `occurred_at`          | `TS`                          | 平板上發生的時間             | 平板時鐘偏差超過兩天就改用伺服器時間                                                                                                                        | 一般     |
| `received_at`          | `TS`                          | 後端收到的時間               | `DEFAULT now`                                                                                                                                               | 一般     |

**不寫稽核軌跡**：每一張都在這張表，與遊戲的每一步同一個判斷。改圖卡（`ALBUM_CARD_UPDATED`）與調閱回應主題（`ALBUM_TOPICS_VIEWED`：誰、哪一位病人、看過幾張）才寫稽核。

### 共同記憶與回應主題：讀的時候才算

- **共同記憶**（FR-S17）：「今天這一班有 N 個人家裡也有電鍋」。N＝這一班今天看過這一張（沒跳過）、答「有」或點「我家也有」的**其他**病人；沒說有的＝看過但沒說有的其他病人。照最低人數門檻（`PEER_MIN_COUNT_DONE`／`_NOT_DONE`，預設 3、不得低於 3）：說有的 ≥ 門檻、沒說有的是 0 或 ≥ 門檻才說；當天湊不到改這星期，再湊不到不說。**只有人數**，沒有床號與名字；不另存
- **可以聊的話題**（病人詳細資訊）：這位病人每一張的作答整理成「說過家裡有的、用過的、想起某個人的」，依主題分列，有回應的主題在前；**不含答案對不對**。不另存
- **我的相簿**（1018 迭代 24.4，病人端的相簿圖鑑）：這位病人套用了、沒跳過的每一列（翻開過答案的每一張，不管選了什麼、點了哪個貼紙），照主題與 `album_cards.sort_order` 排，只看上架中的圖卡；每一張是目前那一版的名稱與說明、最後一列的三個貼紙。還沒收到的格子回 `null`、連代號都不給。**不讀 `choice_code`、`correct`**；不另存

## 二十七、種子袋、小訪客與兩個圖鑑（迭代 24.4）

**蒐集的意義**：使用者 1015 的六個決定（實作規格書 4.24；子文件《[透析中的遊戲化之四：花園與相簿的擴充](https://94sh09sh19sh.github.io/hd-docs/latest/notes/dialysis-gamification-expansion/index.md)》）裡，要存東西的只有三件：**這次療程種了幾顆**（種子袋每次療程補到 3 顆）、**在門口等著的小訪客**、**看過哪幾種訪客**（圖鑑「花園的訪客」）。遷移 `iteration24_seed_bag_visitors`，只做加法：一張新表、`game_events` 一個可為空的欄位，不動任何既有的表與欄位。照《資料庫使用規範》第 19 條比照平板其他資料；**沒有任何自由文字欄**。相簿圖鑑從 `album_responses` 算（第二十六節），不另開資料表。

**花園快照第 2 版**（`game_saves`，`game_code = 'GARDEN'`、`format_version = 2`）多六個欄位，全部只用來「接著玩」，統計不查它們：

| 欄位      | 內容                                      | 說明                                                                                                                                                         |
| --------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `key`     | 花園自己的編號（8～40 個英數字）          | 小訪客來不來、來哪一隻照它與第幾次療程算，平板與伺服器算出同一隻。新花園由伺服器給亂數；第 1 版升級時由舊內容的雜湊算出。⛔ 不是病人、療程或任何資料表的編號 |
| `sown`    | 第幾次療程種了幾顆（0～3）                | 袋子裡還有幾顆由它算：不是這次療程就是 3 顆。**不存「袋子裡有幾顆」**，所以不可能累積                                                                        |
| `looked`  | 最後一次判斷訪客是第幾次療程              | 一次療程只判斷一次；有一隻在等時也記下判斷過了（不判斷）                                                                                                     |
| `visitor` | 在門口等著的那一隻（`VisitorCode`）或沒有 | 不會離開、不會被換掉，點開才走                                                                                                                               |
| `misses`  | 連續幾次判斷都沒來（0～2）                | 到 2 次的下一次一定來（保底）                                                                                                                                |
| `met`     | 點開看過哪幾種                            | 抽的時候「還沒看過的 ×2」用；圖鑑以 `garden_visitors` 為準                                                                                                   |

第 1 版讀進來時這六欄當作：這次療程種了 0 顆、沒有訪客、沒判斷過、沒看過。一份種滿 12 格、看過 24 種訪客、開過 36 種花的快照約 2.3 KB（上限 16 KB）。

### `game_events` — 迭代 24.4 加的 1 欄

| 欄位           | 型別    | 給人看的說明 | 給 Agent 的說明                                                                                                                                                                                 | 匯出分類 |
| -------------- | ------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `visitor_code` | `TEXT?` | 哪一隻小訪客 | `VisitorCode`。`LOOK` 那一列是判斷之後來的那一隻（沒來是空的）、`VISITOR` 那一列是點開的那一隻；其他動作都是空的。訪客的名字與一句說明在 `@hd/shared` 的 `VISITOR_CATALOG`（《之四》第 4.4 節） | 一般     |

### `garden_visitors` — 花園圖鑑「花園的訪客」（4 欄）

比照 `garden_collection`：第一次點開某一種訪客才有一列，之後同一種再來、再點開都不動。

| 欄位            | 型別                | 給人看的說明     | 給 Agent 的說明                                                            | 匯出分類 |
| --------------- | ------------------- | ---------------- | -------------------------------------------------------------------------- | -------- |
| `id`            | `TEXT`              | 內部識別碼       | 主鍵                                                                       | 一般     |
| `patient_id`    | `TEXT` → `patients` | 哪一位病人       | `ON DELETE NO ACTION`。與 `visitor_code` 唯一                              | 一般     |
| `visitor_code`  | `TEXT`              | 看過哪一種訪客   | `VisitorCode`（24 種，三群各 8 種）                                        | 一般     |
| `first_seen_at` | `TS`                | 第一次點開的時間 | 之後再點開不改。**點開不給任何東西**（不給水、養分、點數），這張表只是圖鑑 | 一般     |

## 二十八、床邊前速覽與求助處置記錄（迭代 25）

**蒐集的意義**：使用者 1015 操作護理端之後指出，護理師手上沒有裝置（Q-30），**離開護理站之前是唯一能看資料的時間**，回來才能登記（《[緊急通報的處理流程與護理紀錄連動](https://94sh09sh19sh.github.io/hd-docs/latest/notes/emergency-handling-redesign/index.md)》）。所以兩件事要存東西：去床邊之前要看的**透析設定與機器量測**（院方 API 多收的欄位，SRS FR-N03 1015 補充說明），以及結案那一下建好的**護理紀錄草稿來自哪一則求助**（SRS FR-N10 1015）。遷移 `iteration25_emergency_quick_view`，只做加法：一張新表、`dialysis_vital_records` 四個可為空的欄位（第十八節）、`nursing_records` 一個可為空的欄位（第十節），外鍵欄以 `ADD COLUMN … REFERENCES` 加上，不重建資料表。

**最小蒐集照舊**（《資料庫使用規範》第 13 章 1015）：只收這次療程有配平板的病人——會發出求助的本來就只有他們；**只給護理端的床邊前速覽看，不上病人平板**（`GET /device/home` 不帶這些欄位，`verify:iteration16:api` 驗）。參考畫面上有、本系統不收的院方欄位（呼吸、ESA、凝血情況、膜上壓、透析次數等）照舊不收。

**求助處置記錄沒有另開資料表**：它就是 `nursing_records` 的一筆（`record_type = 'HELP_RESPONSE'`），段落存在 `nursing_record_sections`，規矩與一般護理紀錄相同（要簽核才算數、簽核後不能改、留存同病歷）。與結案寫在**同一個交易**裡；結果事後補改時，還沒簽核、沒改套範本的那一筆跟著重組。段落裡不寫姓名、病歷號、病名，事件時間是病人按下求助的時間。

### `dialysis_session_settings` — 這次透析的設定（14 欄）

院方 API 每次透析一個值的那幾欄。一次療程一列；同步每 3 分鐘一次，**值沒變不寫、變了才覆蓋**並記下是哪一次抓取（院方資料是當下的設定，不是歷程）。全部空白時不建立。

| 欄位                   | 型別                               | 給人看的說明                 | 給 Agent 的說明                                                          | 匯出分類 |
| ---------------------- | ---------------------------------- | ---------------------------- | ------------------------------------------------------------------------ | -------- |
| `id`                   | `TEXT`                             | 內部識別碼                   | 主鍵                                                                     | 一般     |
| `treatment_session_id` | `TEXT` → `treatment_sessions`      | 哪一次療程                   | `ON DELETE NO ACTION`，**唯一**                                          | 一般     |
| `patient_id`           | `TEXT` → `patients`                | 哪一位病人                   | `ON DELETE NO ACTION`，有索引                                            | 一般     |
| `fetch_run_id`         | `TEXT` → `hospital_api_fetch_runs` | 最後一次寫入這一列的那次抓取 | 來源可追溯（規範第 13 條），有索引                                       | 一般     |
| `temperature_x10`      | `INT?`                             | 體溫（℃ 乘 10）              | 第 11 欄。「發冷、發抖、覺得發燒」的求助特別需要                         | 一般     |
| `infusion_ml`          | `INT?`                             | 輸液量（毫升）               | 第 16 欄，當公升讀、乘 1000。速覽寫成設定脫水量的組成之一                | 一般     |
| `food_g`               | `INT?`                             | 食物重量（公克）             | 第 17 欄，當公斤讀、乘 1000。同上                                        | 一般     |
| `dialyzer`             | `TEXT?`                            | 透析器                       | 第 27 欄，院方的文字照原樣，截到 64 字                                   | 自由文字 |
| `dialysate_ca_x100`    | `INT?`                             | 透析液 Ca（mEq/L 乘 100）    | 第 30 欄。院方可能寫到小數兩位（2.75），所以乘 100                       | 一般     |
| `conductivity_x10`     | `INT?`                             | 傳導度（mS/cm 乘 10）        | 第 31 欄。參考系統寫死 13.9，本系統用院方的真值                          | 一般     |
| `vascular_access`      | `TEXT?`                            | 血管通路                     | 第 32 欄，照原樣、截到 64 字。對「打針的地方流血、腫、痛」的求助直接有關 | 自由文字 |
| `heparin`              | `TEXT?`                            | Heparin                      | 第 33 欄，照原樣、截到 64 字                                             | 自由文字 |
| `created_at`           | `TS`                               | 第一次寫入的時間             | 見共通欄位                                                               | 一般     |
| `updated_at`           | `TS`                               | 最後一次覆蓋的時間           | 見共通欄位                                                               | 一般     |

**單位**：容量與重量當公升、公斤讀，與其他容量欄相同；第三次進院以探測工具印出的數值大小分布確認（實作規格書 4.19、Q-09 第 9 題）。**認不出的值當沒有、不擋整次透析**（這幾欄只給護理端看一眼，不該讓一位病人的血壓與下機判斷停住）；空白存空值、0 照實存，顯示時才擋。

### 床邊前速覽讀什麼

`GET /api/help-requests/:id/bedside` 讀的時候才組，**不另存**：

| 速覽上的東西                                            | 從哪裡來                                                                         |
| ------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 這一次求助、床號                                        | `help_requests`；床號看即時狀態（平板所在的床），沒有時是療程的 `bed_no`         |
| 最新一筆血壓、脈搏、流速、透析液溫度；兩張折線圖        | 這次療程的 `dialysis_vital_records`（讀到 0 的欄改成空、全是 0 的那一筆不送）    |
| 透析前體重、設定脫水量                                  | 同上，最後一筆有值的                                                             |
| 理想體重、目標脫水量                                    | `clinical_values` 的 `DRY_WEIGHT`、`UF_TARGET`（目標脫水量只認這一次透析當天的） |
| 體溫、輸液、食物、Ca、傳導度、透析器、血管通路、Heparin | `dialysis_session_settings`                                                      |
| 透析前問卷                                              | 這次療程的 `symptom_reports`（只列答「有」的題目）                               |
| 近期求助                                                | 這次與前 3 次療程（不算取消的）的 `help_requests` 與 `help_request_methods`      |
| 待追蹤                                                  | 這位病人還沒結束的 `help_request_follow_ups`                                     |

讀速覽**不寫稽核、不改求助的狀態**——看不等於接；確認通報照舊是「我接手」那一支。

______________________________________________________________________

## 二十九、儀表板的資料補齊與對外報表的修正（迭代 26.1）

**蒐集的意義**：迭代 19 的儀表板只有九條指標，之後做了遊戲化、緊急通報的速覽與求助處置紀錄，儀表板沒跟上（《[管理儀表板、獎勵制度與對外揭露的更新與修正](https://94sh09sh19sh.github.io/hd-docs/latest/notes/management-rewards-disclosure-update/index.md)》第 2 節）。補的指標大多是**讀既有的表、讀的時候才算**；要新存的只有三件：平板什麼時候斷線（原本只有「最後一次連線」，斷過幾次、多久都留不下來）、哪一條指標從哪一天起才開始記或改了意思（不然期間跨過那一天，前後比起來像是變好或變差）、對外報表**沒有呈現的那幾格**與當時附的基準（核准之後要說得出為什麼少了一組、基準是哪一份）。遷移 `iteration26_1_dashboard_data`，只做加法：四張新表、`external_reports` 兩欄。

### `device_connection_gaps` — 平板斷線的一段（6 欄）

平板每一次輪詢綁定或前景回報都會更新「最後一次連線」；距離上一次超過 `DEVICE_ONLINE_THRESHOLD_SECONDS` 才算斷過，**在重新連上的那一個請求補記一段**（斷線期間不寫）。以「把最後一次連線從舊值改掉」的那一個請求為準，兩個請求同時進來不會記兩次。還沒連回來的那一段不寫進表，畫面上由最後一次連線即時算。**超過 365 天的刪掉**（寫一筆稽核 `DEVICE_CONNECTION_GAPS_PRUNED`，每日快照照留）。

| 欄位                   | 型別                           | 給人看的說明                             | 給 Agent 的說明                                                           | 匯出分類 |
| ---------------------- | ------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                         | 內部識別碼                               | 主鍵                                                                      | 一般     |
| `device_id`            | `TEXT` → `devices`             | 哪一台平板                               | `ON DELETE NO ACTION`；與 `disconnected_at` 組成複合索引                  | 一般     |
| `disconnected_at`      | `TS`                           | 斷線起：最後一次連線的時間               | 有索引                                                                    | 一般     |
| `reconnected_at`       | `TS`                           | 斷線訖：重新連上的時間                   | —                                                                         | 一般     |
| `treatment_session_id` | `TEXT?` → `treatment_sessions` | 斷線那一刻這台平板配著的療程；沒配著為空 | `ON DELETE NO ACTION`，有索引。**不記病人**——療程本身就是分母，病人用不到 | 一般     |
| `created_at`           | `TS`                           | 補記的時間                               | 見共通欄位                                                                | 一般     |

### `metric_definition_changes` — 指標從哪一天起開始記、改了意思（6 欄）

| 欄位             | 型別   | 給人看的說明                   | 給 Agent 的說明                                                                                         | 匯出分類 |
| ---------------- | ------ | ------------------------------ | ------------------------------------------------------------------------------------------------------- | -------- |
| `id`             | `TEXT` | 內部識別碼                     | 主鍵                                                                                                    | 一般     |
| `metric_code`    | `TEXT` | 哪一條指標                     | 合法值見 `METRIC_DEFINITIONS`                                                                           | 一般     |
| `kind`           | `TEXT` | 改了意思，或從這一天起才開始記 | `DEFINITION` / `RECORDING_START`（`MetricChangeKind`）。與 `metric_code`、`effective_date` 組成**唯一** | 一般     |
| `effective_date` | `TS`   | 生效日                         | 台北日期當日 00:00 UTC，與 `metric_snapshots.period_date` 同一套                                        | 一般     |
| `description`    | `TEXT` | 一句話說明                     | 畫面上原樣寫                                                                                            | 一般     |
| `created_at`     | `TS`   | 寫入的時間                     | 見共通欄位                                                                                              | 一般     |

**誰寫**：後端第一次啟動時——平板連線三條「開始記」＝那一天；求助處置紀錄三條「開始記」＝最早一筆求助處置紀錄那一天；接手的「改了意思」＝同一天（那一天以前從來沒有人接手過求助的環境不寫）。期間整段在「開始記」之前寫「還沒開始記」、不寫 0；每日快照不往前補。

### `external_report_suppressions` — 對外報表沒有呈現的那一格（6 欄）

| 欄位          | 型別                        | 給人看的說明                                                     | 給 Agent 的說明                                                                                             | 匯出分類 |
| ------------- | --------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------- |
| `id`          | `TEXT`                      | 內部識別碼                                                       | 主鍵                                                                                                        | 一般     |
| `report_id`   | `TEXT` → `external_reports` | 哪一份報表                                                       | **`ON DELETE CASCADE`**（報表自己的明細），有索引                                                           | 一般     |
| `sort_order`  | `INT`                       | 在報表裡的順序                                                   | 與呈現的那幾格交錯排，畫圖時照順序淡斜線                                                                    | 一般     |
| `metric_code` | `TEXT`                      | 哪一條指標                                                       | —                                                                                                           | 一般     |
| `group_label` | `TEXT`                      | 哪一組（早班、2026 年 10 月…）                                   | 不含病人、床號                                                                                              | 一般     |
| `reason`      | `TEXT`                      | 為什麼沒有呈現：樣本太少，或為了讓樣本少的那一組算不回來一起拿掉 | `SMALL_SAMPLE` / `SECONDARY`（`ExternalReportSuppressionReason`）。**沒有值、沒有樣本數**——存了就等於沒拿掉 | 一般     |

### `external_report_baselines` — 產生報表當下抄的一份基準（16 欄）

勾「附基準」時，產生那一刻從 `baseline_measurements` 抄一份，之後基準改了也不影響已經核准的報表。方法與背書人照樣過禁止欄位的檢查。

| 欄位             | 型別                        | 給人看的說明       | 給 Agent 的說明                          | 匯出分類 |
| ---------------- | --------------------------- | ------------------ | ---------------------------------------- | -------- |
| `id`             | `TEXT`                      | 內部識別碼         | 主鍵                                     | 一般     |
| `report_id`      | `TEXT` → `external_reports` | 哪一份報表         | **`ON DELETE CASCADE`**，有索引          | 一般     |
| `sort_order`     | `INT`                       | 順序               | —                                        | 一般     |
| `metric_code`    | `TEXT`                      | 對照哪一條指標     | —                                        | 一般     |
| `baseline_label` | `TEXT`                      | 基準的名稱         | —                                        | 一般     |
| `value_text`     | `TEXT`                      | 基準值（文字）     | 照報表格式寫好的字串，不是浮點數         | 一般     |
| `unit`           | `TEXT`                      | 單位               | —                                        | 一般     |
| `sample_size`    | `INT`                       | 樣本數             | —                                        | 一般     |
| `source_label`   | `TEXT`                      | 來源（實測、估算） | —                                        | 一般     |
| `measured_from`  | `TS`                        | 量測期間起         | —                                        | 一般     |
| `measured_to`    | `TS`                        | 量測期間訖         | —                                        | 一般     |
| `method`         | `TEXT`                      | 怎麼量的           | 過 `findForbiddenExternalText`           | 自由文字 |
| `endorsed_by`    | `TEXT`                      | 誰背書             | 同上                                     | 直接識別 |
| `estimated`      | `BOOL`                      | 是不是估算的       | —                                        | 一般     |
| `comparable`     | `BOOL`                      | 量的是不是同一件事 | 不是的只並列、不算差多少、圖上不畫基準線 | 一般     |
| `note`           | `TEXT?`                     | 備註               | 同上                                     | 自由文字 |

### `external_reports` 多兩欄

| 欄位                         | 型別   | 給人看的說明                                 | 給 Agent 的說明                                                | 匯出分類 |
| ---------------------------- | ------ | -------------------------------------------- | -------------------------------------------------------------- | -------- |
| `include_baseline`           | `BOOL` | 產生時有沒有勾「附基準」                     | `DEFAULT false`                                                | 一般     |
| `secondary_suppressed_count` | `INT`  | 為了讓樣本少的那一組算不回來，一起拿掉了幾組 | `DEFAULT 0`；樣本少本身拿掉幾組照舊在 `suppressed_group_count` | 一般     |

**跨報表比對不另存**：產生新報表之前讀同一段期間、已核准的報表（呈現的格子與沒有呈現的格子），互減得回被拿掉的那一組就整份不產生、寫稽核「對外報表產生遭拒」，資料庫裡沒有那一份。

______________________________________________________________________

## 三十、處理者指名與名冊身分（迭代 26.3）

**蒐集的意義**：迭代 19 的計分「歸給做那件事的人」實作成**當時登入的帳號**。護理站一人登入大家用，那是誰的帳號開著，不是誰做的（《[管理儀表板、獎勵制度與對外揭露的更新與修正](https://94sh09sh19sh.github.io/hd-docs/latest/notes/management-rewards-disclosure-update/index.md)》第 4 節）。所以多記一件事：**那一件事是哪一位護理師做的**，由接手、結案、簽核、審閱、完成追蹤的人在同一個畫面按名字。沒有帳號的支援人力也要選得到，所以護理師多兩種狀態。遷移 `iteration26_3_handler_declarations`，只做加法：一張新表、`nurses` 一欄（以 `ADD COLUMN … REFERENCES` 加上，不重建資料表），另把「獎勵制度」頁的版位從沒人改過的關閉搬成選單。

**整組跟著「獎勵制度」開關**（`REWARD_PROGRAM`）：關著時不記、畫面上沒有任何名字按鈕；已記下的保留。**不讀班表、不從登入帳號推**。

### `handler_declarations` — 一件事的處理者（12 欄）

一件事一列：改指名時更新那一列，每一次指名或改指名都寫稽核 `HANDLER_DECLARED`（當時登入的帳號、指名誰、哪一件、在哪一步）。

| 欄位                   | 型別                                | 給人看的說明                                                         | 給 Agent 的說明                                                                                                                                    | 匯出分類 |
| ---------------------- | ----------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                              | 內部識別碼                                                           | 主鍵                                                                                                                                               | 一般     |
| `subject_type`         | `TEXT`                              | 哪一種事：求助、護理紀錄簽核、衛教審閱、跑馬燈內容審閱、追蹤事項完成 | `HELP_REQUEST` / `NURSING_RECORD_SIGN` / `EDUCATION_REVIEW` / `CAROUSEL_REVIEW` / `FOLLOW_UP_CLOSE`（`HandlerSubject`）                            | 一般     |
| `help_request_id`      | `TEXT?` → `help_requests`           | 那一則求助                                                           | **唯一**、`ON DELETE NO ACTION`。下面五個外鍵只有一個有值，與 `subject_type` 對應                                                                  | 一般     |
| `nursing_record_id`    | `TEXT?` → `nursing_records`         | 那一份護理紀錄（求助處置紀錄以外）                                   | 唯一。**求助處置紀錄簽核時指名的是那一次求助的處理者**，寫在 `help_request_id` 那一列                                                              | 一般     |
| `education_content_id` | `TEXT?` → `education_contents`      | 那一份衛教                                                           | 唯一                                                                                                                                               | 一般     |
| `carousel_item_id`     | `TEXT?` → `carousel_items`          | 那一則跑馬燈內容                                                     | 唯一。產生中的取消不是審閱，不寫                                                                                                                   | 一般     |
| `follow_up_id`         | `TEXT?` → `help_request_follow_ups` | 那一項追蹤事項                                                       | 唯一                                                                                                                                               | 一般     |
| `nurse_id`             | `TEXT` → `nurses`                   | 指名的護理師（可以是名冊身分）                                       | `ON DELETE NO ACTION`；與 `declared_at` 組成複合索引（名字名單讀最近 12 小時）                                                                     | 一般     |
| `step`                 | `TEXT`                              | 最後一次指名在哪一步：接手、結案、簽核、審閱、完成、事後補選、更正   | `ACKNOWLEDGE` / `RESOLVE` / `SIGN` / `REVIEW` / `COMPLETE` / `BACKFILL` / `CORRECTION`（`HandlerStep`）；事後補選時原本已經有人的寫成 `CORRECTION` | 一般     |
| `declared_by_id`       | `TEXT` → `nurses`                   | 指名當時登入的帳號                                                   | **不一定是處理者本人**——這一欄只供稽核                                                                                                             | 一般     |
| `declared_at`          | `TS`                                | 最後一次指名的時間                                                   | 有索引                                                                                                                                             | 一般     |
| `updated_at`           | `TS`                                | 最後一次更新                                                         | 見共通欄位                                                                                                                                         | 一般     |

**分級**：處理者指名屬 L3（對應得到特定護理師），只在獎勵制度與個人層級的端點彙整；接手後的床格與卡片寫「○○ 接手」是給同班的人當場看出誰去了（選錯的話同事看得出來），不是數字。「未指名的比例」是全單位一個比例，屬 L2。

### `nurses` 多一欄、兩個狀態

| 欄位／值                                | 給人看的說明                                        | 給 Agent 的說明                                                                                                 |
| --------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `roster_added_by_id` `TEXT?` → `nurses` | 名冊身分是誰加的（或誰確認的）                      | `ON DELETE NO ACTION`。「我不在名單上」送來、還沒確認的是空的                                                   |
| `status = 'ROSTER'`                     | 名冊身分：護理長在帳號審核頁加的，只有姓名與工作 ID | **登不進去**（密碼是沒有人知道的雜湊，登入照舊只放行 `ACTIVE`）；指名時選得到；事件照記、**結算時不計分**       |
| `status = 'ROSTER_PENDING'`             | 護理師按「我不在名單上」自己登記的，等護理長確認    | 登不進去；指名到這一位的事**算未指名**，確認之後才算；不確認的改成 `REJECTED`，那幾筆仍算未指名、可以由本人認領 |

**升級成帳號**：以同一個工作 ID 申請帳號時，同一列改成 `PENDING`（姓名與密碼換成申請的；稽核 `ROSTER_IDENTITY_UPGRADED`），核准後之前的指名都在這個帳號底下，**還沒結算的期間照常計分**、已結算的不回頭重算。護理長加過的名冊身分申請被駁回時回到 `ROSTER`。

**計分讀什麼**：`reward_scores` 的來源改成**處理者指名**，`help_requests.resolved_by_id`、`nursing_records.signed_by_id`、`education_contents.reviewed_by_id`、`help_request_follow_ups.closed_by_id` 四個帳號欄位照記、只供稽核。沒有指名的事件不計分；本人認領（`score_disputes` 的「少算了一筆」帶著那一筆的 `event_source` 與 `event_id`）經護理長核准後才算。預設計分規則 1018 起五條（多 `RW-CAR-01`，`RW-HELP-01` 改讀求助處置紀錄），仍全是草稿。

______________________________________________________________________

## 三十一、資料取出紀錄與匯出分類（迭代 28）

1027 迭代 28（SRS FR-S19、《資料庫使用規範》第 20 條、DEP-47）：院方要求系統蒐集的資訊日後全部取得出來，供後續計畫分析。取出指令只在院內主機上執行（部署手冊《[取出資料](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-data-export/index.md)》），**不寫資料庫**：它把每一次取出附加到備份目錄的 `export-log.jsonl`，後端啟動時與每小時收進下面這張表與稽核軌跡（`DATA_EXPORT_RECORDED`）。

### 匯出分類

每一欄登記一種，真本在 `packages/shared/src/data-export.ts`（`EXPORT_TABLES`），本文件各表的「匯出分類」那一格與它同步；`npm run check:export`（納入 `check:all`）擋三件事：有表沒歸類、有欄位沒登記、本文件那一格與登記不一致。**之後加表、加欄，同一個 commit 裡登記並補這一格。**

| 分類     | 是什麼                                                         | 完整級           | 假名化級                                                                                                                                                                        |
| -------- | -------------------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 一般     | 其餘的欄位                                                     | 原值             | 原值；值裡的識別碼（UUID 樣式）換成這一次取出專用的代號，同一次取出裡照樣接得起來                                                                                               |
| 直接識別 | 姓名、病歷號、工作識別碼、床號、平板標籤、作業系統帳號、背書人 | 原值             | 整個值換成 `ps-` 代號；同一個值在哪一張表都是同一個代號。例外（迭代 38）：加 `--hb-compatible` 時 `patients.medical_record_no` 換成實驗室 Hb 相容代號，跨次取出相同、不記對照表 |
| 準識別   | 生日、性別、連線位址、瀏覽器資訊                               | 原值             | 原值（所以假名化級仍屬個人資料）。**時間欄也都是準識別**，分析一定要用、兩級都照留，所以不逐欄標                                                                                |
| 自由文字 | 人打的字、AI 的提示與輸出                                      | 原值             | 整欄不出；`--keep-free-text` 才保留                                                                                                                                             |
| 刻意不取 | 密碼雜湊、兩種登入憑證、平板金鑰雜湊                           | 清空（欄位照列） | 清空（欄位照列）                                                                                                                                                                |

**兩個逐欄例外（1204 迭代 45）**：`audit_logs.target_id` 登記為一般，但列在 `EXPORT_ID_OR_FREE_TEXT`——值是 UUID 照一般換代號，不是 UUID（例如班表匯入被拒時的檔名）時假名化級比照自由文字；`audit_logs.detail` 列在 `EXPORT_PSEUDONYMIZED_WITHHELD`，假名化級加 `--keep-free-text` 也一律不出（內文固定夾帶病歷號、床號、姓名與工號原值，留著等於把代號整批還原）。同一批（HOSP-04）把幾欄改登記：院方或人寫的字（匯入來源描述、成效基準與報表基準的量法與備註、跑馬燈的標題與內容、透析設定的透析器／血管通路／Heparin）改「自由文字」，`bedside_recordings.bed_no` 改「直接識別」。`check:export` 另擋名稱規則：叫 `bed_no`、`display_name` 的要登記直接識別，叫 `note`、`reason`、`*_text` 的要登記自由文字，例外寫在 `scripts/check-export.mjs` 的 `NAME_RULE_EXCEPTIONS` 並附理由。

**沒有逐欄清單的十一張表**（第十六章「三組帶版本號的內容」的 `questionnaire_*`、`quiz_bank_*`、`quiz_topics`、`feedback_form_*`，以及 `symptom_answer_options`）全部欄位都是「一般」。

**十二類**（`--category` 收的類名；每張表只歸一類，完整清單用取出指令的 `--list` 印）：病人與療程、病人自述、臨床數值、護理紀錄、衛教與測驗、遊戲、AI、營運與績效、裝置與連線、稽核、系統設定、帳號。

### `export_runs` — 資料取出紀錄（25 欄）

**蒐集的意義**：研究與模型訓練對臨床資料是目的外利用（規範 11.2、第 20 條），誰在什麼時候、依哪一份核准、取了哪些資料，日後一定會被問。取出指令寫不進資料庫（後端是唯一寫入者），所以由後端從它留下的檔案收。系統管理「資料取出紀錄」頁唯讀呈現，**頁面上沒有取出按鈕**。

| 欄位                 | 型別          | 給人看的說明                               | 給 Agent 的說明                                                                                                                                              | 匯出分類 |
| -------------------- | ------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `id`                 | `TEXT`        | 內部識別碼                                 | 主鍵                                                                                                                                                         | 一般     |
| `run_id`             | `TEXT` UNIQUE | 取出指令產生的這一次的識別碼               | `export-log.jsonl` 每一行的 `runId`。**收過沒有看它**，同一行收兩次也只有一列；檔案本身不改                                                                  | 一般     |
| `status`             | `TEXT`        | 完成或中止                                 | `SUCCEEDED` / `FAILED`（`ExportRunStatus`）。打了 yes 之後中途失敗的也記；沒打 yes、參數被擋的不算一次取出，不記                                             | 一般     |
| `started_at`         | `TS`          | 開始的時間                                 | 取出指令記的，不是收進來的時間；有索引                                                                                                                       | 一般     |
| `finished_at`        | `TS?`         | 結束的時間                                 | —                                                                                                                                                            | 一般     |
| `level`              | `TEXT`        | 完整或假名化                               | `FULL` / `PSEUDONYMIZED`（`ExportLevel`）                                                                                                                    | 一般     |
| `scope_mode`         | `TEXT`        | 全部或部分                                 | `ALL` / `PARTIAL`（`ExportScopeMode`）；部分是 `--category`、`--tables` 或兩者合用                                                                           | 一般     |
| `categories`         | `TEXT?`       | 給了哪幾類                                 | 類名以「、」分隔；沒給 `--category` 為空                                                                                                                     | 一般     |
| `tables`             | `TEXT`        | 實際取了哪些表、各幾筆                     | 一行一張「表名:筆數」，含 `--with-parents` 帶到的上一層；中止的沒有筆數（規範 20.3）。畫面上換成中文名稱（`EXPORT_TABLES` 的 `label`），不出現表名（FR-S10） | 一般     |
| `table_count`        | `INT`         | 幾張表                                     | —                                                                                                                                                            | 一般     |
| `row_count`          | `INT`         | 總共幾筆                                   | —                                                                                                                                                            | 一般     |
| `with_parents`       | `BOOL`        | 有沒有連同上一層一起取                     | —                                                                                                                                                            | 一般     |
| `keep_free_text`     | `BOOL`        | 假名化級有沒有保留自由文字欄               | —                                                                                                                                                            | 一般     |
| `hb_compatible`      | `BOOL`        | 病歷號有沒有換成和實驗室 Hb 資料相同的代號 | 迭代 38：指令的 `--hb-compatible`（只給假名化級）。舊版指令寫的行沒有這一欄，收進來當成 false                                                                | 一般     |
| `hb_key_fingerprint` | `TEXT?`       | 用的是哪一把實驗室金鑰                     | 迭代 38：金鑰指紋，8 碼十六進位；同一把金鑰每次一樣，對得出哪幾次接得起來。**算不回金鑰**，金鑰本身不存任何地方。沒用 Hb 相容模式為空                        | 一般     |
| `source_backup`      | `TEXT?`       | 從哪一份備份取                             | 只記檔名；當下的資料庫為空                                                                                                                                   | 一般     |
| `purpose`            | `TEXT`        | 用途                                       | 指令的 `--purpose`，照打的字記                                                                                                                               | 自由文字 |
| `approval_no`        | `TEXT`        | 院方核准文號                               | 指令的 `--approval`。**系統不驗真偽，驗的是院方**（Q-39）                                                                                                    | 一般     |
| `operator`           | `TEXT`        | 經手人                                     | 指令的 `--operator`，照打的字記；不是護理端帳號，所以沒有外鍵                                                                                                | 直接識別 |
| `output_name`        | `TEXT?`       | 輸出資料夾的名稱                           | 只記名稱，目錄由設定決定（規範第 9 條）                                                                                                                      | 一般     |
| `sums_sha256`        | `TEXT?`       | 這一次輸出包的雜湊                         | 輸出包裡 `SHA256SUMS.txt` 本身的 SHA-256；那個檔列了每個檔案的雜湊，記這一個就對得回整包（規範 20.3）。中止的為空                                            | 一般     |
| `app_version`        | `TEXT?`       | 系統版本                                   | 映像檔標籤（`HD_IMAGE_TAG`）；開發機是 commit                                                                                                                | 一般     |
| `migration_name`     | `TEXT?`       | 資料庫的遷移版本                           | 快照裡最後一個套用的遷移                                                                                                                                     | 一般     |
| `error_message`      | `TEXT?`       | 中止的原因                                 | 不含路徑（規範第 9 條）；最長 500 字                                                                                                                         | 一般     |
| `collected_at`       | `TS`          | 後端收進來的時間                           | —                                                                                                                                                            | 一般     |

**索引**：`run_id`（唯一）、`started_at`

**留存**：永久（規範 8.2 的表，1026 已加）。

______________________________________________________________________

## 三十二、連點成畫（迭代 29、30）

> **1028 迭代 31**：常模對照沒有在這一章加表——比對記在第二十一章的規則引擎（`rule_evaluations` 指向那一盤標準版），常模表在 `rule_version_norm_strata`，教育年數在 `patients`。這兩張表的欄位都沒變。

**蒐集的意義**：1027 迭代 29（SRS FR-P16、FR-N20；實作規格書 4.29；《透析中的遊戲化之五》3.3）。第四款遊戲，以連線測驗 A 為核心：依序點 1～25。第 1 次（本迭代）只有遊戲模式，**沒有任何評估輸出**；這兩張表記的是之後跟自己比（迭代 30）與常模對照（迭代 31）要用的每一筆。遷移 `iteration29_connect_dots`，只做加法：兩張新表。照《資料庫使用規範》19.1 比照平板其他資料：留存、告知與同意相同；**沒有任何自由文字欄，也沒有血壓、體重、脫水量**（之五 H-7）；病人端不顯示任何一筆（H-10），護理端只看得到「本月連點成畫 N 盤」。**對真實病人收資料前要先有清冊 Q-38 的答覆**（建本院參考值要先取研究同意）。

**連點成畫的存檔**在 `game_saves`（`game_code = 'CONNECT_DOTS'`）：快照是 JSON，只有開過幾盤、點完過幾盤、還沒點完的那一盤（這一盤的編號、第幾盤、下一個要點的號碼）。驗格式與上限 16 KB 同第二十四節（`validateConnectDotsSnapshot`）。**1028 迭代 30 起是第 2 版**：還沒點完的那一盤多記 `layout`（標準模式的固定版面代號 `A1`～`A4`，隨機版面是 null）；第 1 版讀出來補 null（`upgradeConnectDotsSnapshot`）。⛔ 沒有病人識別資料、臨床數值與其他資料表的編號；**不存版面**：版面由這一盤的編號（種子）以 `connectDotsLayout` 重算，平板與伺服器算出來一樣。

**時間怎麼量**：每一下的時間是平板按下去的那一刻（斷線時晚一點送到也不影響），伺服器用它算間隔與完成時間；平板時鐘偏差超過兩天才改用伺服器時間。

### `connect_dots_boards` — 每一盤（25 欄）

開始那一下建立，點完時補完成的欄位。

| 欄位                                                              | 型別                              | 給人看的說明                                            | 給 Agent 的說明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 匯出分類 |
| ----------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                                                              | `TEXT`                            | 內部識別碼                                              | 主鍵                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `patient_id`                                                      | `TEXT` → `patients`               | 哪一位病人                                              | `ON DELETE NO ACTION`；與 `board_no` 唯一                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `treatment_session_id`                                            | `TEXT` → `treatment_sessions`     | 這一盤開始在哪一次療程                                  | 伺服器依平板這次的綁定決定，不由平板傳。點到一半換一班接著點，仍記開始的那一次                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `board_key`                                                       | `TEXT`                            | 平板產生的這一盤編號，也是版面的種子                    | 唯一。同一個種子永遠同一個版面（`connectDotsLayout`）；**不是任何資料表的編號**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `client_id`                                                       | `TEXT`                            | 開始那一步的識別碼                                      | 唯一；重送不會多一盤                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `seq`                                                             | `INT`                             | 開始那一步的序號                                        | 與 `game_saves.last_seq`、`connect_dots_taps.seq` 同一條序號                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `board_no`                                                        | `INT`                             | 這位病人的第幾盤                                        | 從 1 起，由快照的「開過幾盤」接著編。**1028 迭代 30**：「前 10 次只當練習」看的是這一欄——這位病人的前 10 盤（不分模式）就算是標準模式也不比較、不列入基準（實作規格書 4.30 開發端判斷 ⑤；1027 這裡原本寫「看標準模式自己的次數」，實作時改掉）                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `mode`                                                            | `TEXT`                            | 遊戲模式或標準模式                                      | `ConnectDotsMode`：`GAME` 遊戲模式；`STANDARD` 標準模式（1028 迭代 30）——每月第一盤、而且在透析開始後第 30～90 分鐘開始、帶的版面是輪到的那一套，伺服器三條都核過才記；不合條件的照樣記 `GAME`。一位病人一個月（主機時區）最多一列 `STANDARD`                                                                                                                                                                                                                                                                                                                                                                                                                                             | 一般     |
| `layout_code`                                                     | `TEXT`                            | 版面代號                                                | `R1`＝隨機版面第 1 版（相鄰兩號相距 2～4.5 格、距離總和 72～80 格、連線不穿過別的圓、左中右各至少 6 個）；`R1F`＝兩千次抽不到時的保底版面（一萬個種子實測沒有發生）。**R1 的規則一改舊盤面就重算不出來**，要改就加 R2。**1028 迭代 30**：`A1`～`A4`＝標準模式的四套固定版面（`CONNECT_DOTS_FIXED_LAYOUTS`，距離總和 75.7～76.2 格），第 n 次標準模式用第 (n − 1) mod 4 套；用過的代號不改內容。硬帶固定版面、但不合標準模式條件的那一盤是 `GAME` 配 `A1`～`A4`。**1111 迭代 30.5**：`P-` 加圖的代號（`P-HOUSE`）＝遊戲模式的圖版面，點就是那一張圖外框的頂點（`CONNECT_DOTS_PICTURES`，20 張）；新開的遊戲模式一律是這一種，`R1` 只剩升級前開的那一盤與還沒更新的平板。用過的代號不改內容 | 一般     |
| `point_count`                                                     | `INT`                             | 一盤幾個點                                              | 標準模式（A 部分）與 `R1` 都是 25；B 部分另記在 `b_point_count`（迭代 30.4）。**1111 迭代 30.5 起遊戲模式是 8～25**：照這位病人點完過幾盤（不分模式），0～1 盤 8、2～3 盤 12、4～5 盤 16、6～7 盤 20、8 盤起 25；記的是那一張圖的點數                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 一般     |
| `path_tenths`                                                     | `INT`                             | 相鄰兩號的距離總和（難度校正用）                        | 單位是格，乘 10 存成整數（76.4 格記 764）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `reveal_code`                                                     | `TEXT`                            | 點完揭開的那一張圖                                      | **1111 迭代 30.5 起**：遊戲模式記那一張圖的代號（`HOUSE`，與 `layout_code` 去掉 `P-` 相同）；標準模式與 `R1` 那一盤不揭圖，記**空字串**（欄位必填，不動結構）。1110 以前開始的盤記的是記憶相簿預設圖卡的代號（由種子抽，與連出來的形狀無關）                                                                                                                                                                                                                                                                                                                                                                                                                                              | 一般     |
| `session_minute`                                                  | `INT?`                            | 開始時是療程開始後第幾分鐘                              | 療程還沒有開始時間、或算出來是負的時為空。之後分層與標準模式的時窗（第 30～90 分鐘）用它                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `started_at`                                                      | `TS`                              | 平板上開始的時間                                        | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `last_tap_at`                                                     | `TS?`                             | 最近一下的時間                                          | 算下一下的間隔                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `hit_count`                                                       | `INT`                             | 點對了幾個                                              | 點完是 25                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 一般     |
| `wrong_count`                                                     | `INT`                             | 點錯幾下                                                | 點到還沒點的另一個圓（之五「錯點」）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `repeat_count`                                                    | `INT`                             | 點到已經點過的幾下                                      | 不算錯點                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `empty_count`                                                     | `INT`                             | 沒點到任何一個圓幾下                                    | 落點離每個圓心都超過半格（38px）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `max_gap_ms`                                                      | `INT?`                            | 兩下之間最長隔多久（毫秒）                              | 含開始到第一下；上限一天                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `interrupted`                                                     | `BOOL`                            | 有沒有中斷                                              | 有一次間隔超過 30 秒（`CONNECT_DOTS_INTERRUPT_MS`）就是 1，**不進入之後的基準計算**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 一般     |
| `completed_at`                                                    | `TS?`                             | 點完的時間                                              | 沒點完是空。「本月連點成畫 N 盤」數這一欄落在這個月的                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 一般     |
| `completion_ms`                                                   | `INT?`                            | 開始到點完花了多久（毫秒）                              | 上限一天。**病人端不顯示**（沒有計時）。有 B 部分的那一盤（迭代 30.4）這一欄與 `completed_at` 是 **A 部分**點完                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `b_layout_code`                                                   | `TEXT?`                           | B 部分的固定版面（迭代 30.4）                           | B1～B4，與 A 同一個序號輪替；沒有 B 的那一盤是空。用過的代號不改內容                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 一般     |
| `b_point_count`、`b_path_tenths`                                  | `INT?`                            | B 部分幾個點、相鄰兩點的距離總和（格 × 10）             | 50、1603                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `b_client_id`、`b_started_at`、`b_session_minute`                 | `TEXT?` 唯一、`DATETIME?`、`INT?` | 在 B 前那一張圖按「接著點」的那一步、時間、療程第幾分鐘 | B 的時間與施測時點從這一刻算；重送不重記                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | 一般     |
| `b_last_tap_at`                                                   | `DATETIME?`                       | B 部分最近一下                                          | 算下一下的間隔                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `b_hit_count`、`b_wrong_count`、`b_repeat_count`、`b_empty_count` | `INT` 預設 0                      | B 部分點對、錯點、點到點過的、點空白各幾下              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 一般     |
| `b_max_gap_ms`、`b_interrupted`                                   | `INT?`、`BOOLEAN` 預設否          | B 部分最長間隔、有沒有超過 30 秒                        | 只標 B，A 照舊                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `b_completed_at`、`b_completion_ms`                               | `DATETIME?`、`INT?`               | B 部分點完、按「接著點」到點完多久（毫秒）              | **病人端不顯示**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 一般     |
| `b_minus_a_ms`、`b_over_a_hundredths`                             | `INT?`                            | B−A（毫秒，可為負）、B÷A（× 100）                       | B 點完時一併記                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |
| `received_at`                                                     | `TS`                              | 伺服器收到開始那一步的時間                              | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 一般     |
| `updated_at`                                                      | `TS`                              | 最後一次更新                                            | 每一下都會更新                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 一般     |

**索引**：`board_key`（唯一）、`client_id`（唯一）、`patient_id`＋`board_no`（唯一）、`treatment_session_id`、`patient_id`＋`completed_at`

### `connect_dots_taps` — 每一下（16 欄）

畫面上只有點對的那一下會變；點錯、點到點過的、點到空白都照樣記一筆。

| 欄位          | 型別                           | 給人看的說明                    | 給 Agent 的說明                                                                                                                                                       | 匯出分類 |
| ------------- | ------------------------------ | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`          | `TEXT`                         | 內部識別碼                      | 主鍵                                                                                                                                                                  | 一般     |
| `board_id`    | `TEXT` → `connect_dots_boards` | 哪一盤                          | 與 `tap_no` 唯一                                                                                                                                                      | 一般     |
| `patient_id`  | `TEXT` → `patients`            | 哪一位病人                      | 與 `seq` 有索引                                                                                                                                                       | 一般     |
| `seq`         | `INT`                          | 這位病人在連點成畫的第幾步      | 與 `game_saves.last_seq` 同一條序號；後端只收 `last_seq + 1`                                                                                                          | 一般     |
| `client_id`   | `TEXT`                         | 平板產生的識別碼                | 唯一；重送不會多一筆                                                                                                                                                  | 一般     |
| `tap_no`      | `INT`                          | 這一盤的第幾下                  | 從 1 起                                                                                                                                                               | 一般     |
| `kind`        | `TEXT`                         | 這一下點在哪裡                  | `ConnectDotsTapKind`：`HIT` 點對、`WRONG` 點到還沒點的另一個、`REPEAT` 點到點過的、`EMPTY` 沒點到圓。由伺服器依版面重算（`classifyConnectDotsTap`），不收平板說的對錯 | 一般     |
| `part`        | `TEXT` 預設 A                  | 點在 A 還是 B 部分（迭代 30.4） | B 部分的 `expected_no`、`touched_no` 是第幾個（1～50：單數是圓、雙數是方，點上的數字除以 2 進位）                                                                     | 一般     |
| `expected_no` | `INT`                          | 這一下應該點的號碼              | 1～25                                                                                                                                                                 | 一般     |
| `touched_no`  | `INT?`                         | 實際點到的號碼                  | `EMPTY` 是空                                                                                                                                                          | 一般     |
| `x`、`y`      | `INT`                          | 落點在牌面上的位置（px）        | 牌面 1140×456、左上角為原點；超出牌面的夾回邊上。鍵盤或無障礙功能按的記那一個圓的圓心                                                                                 | 一般     |
| `distance_px` | `INT?`                         | 落點離圓心多遠（px）            | 點到圓的是那一個圓，`EMPTY` 是應點的那一個；鍵盤按的為空。之五「動作穩定」用                                                                                          | 一般     |
| `interval_ms` | `INT`                          | 離上一下多久（毫秒）            | 第一下是離開始；上限一天                                                                                                                                              | 一般     |
| `occurred_at` | `TS`                           | 平板上點下去的時間              | —                                                                                                                                                                     | 一般     |
| `received_at` | `TS`                           | 伺服器收到的時間                | —                                                                                                                                                                     | 一般     |

**索引**：`client_id`（唯一）、`board_id`＋`tap_no`（唯一）、`patient_id`＋`seq`

**不寫稽核軌跡**：每一下都在這張表，與麻將、相簿同一個判斷。護理端「本月連點成畫 N 盤」在病人詳細資訊裡，那一次調閱照舊寫 `PATIENT_DETAIL_VIEWED`。

______________________________________________________________________

## 三十三、按住說話與錄音同意（迭代 34）

**蒐集的意義**：1124 迭代 34（SRS FR-P20、FR-N22、FR-S20；實作規格書 4.34；《[緊急求助的語音說明](https://94sh09sh19sh.github.io/hd-docs/latest/notes/emergency-voice-help/index.md)》第 3.2、5、7 節）。「其他」兩類求助送出之後，病人可以按住說話，轉寫接進那一則的說明。**這是本系統第一次收可識別的聲音**：原音認得出是誰，屬個資法的特種個資範圍；錄音前要有病人的同意登記，**原音轉寫完不刪**（1110 醫師：之後訓練透析場景的台語語音模型），留存與研究用途照《資料庫使用規範》8.2 與清冊 Q-39。轉寫的字同時寫進 `help_requests.message`（說明），所以那一欄也可能是病人說的話。

### `speech_consents` — 錄音同意登記（8 欄）

一位病人同時只有一份有效的（`withdrawn_at` 為空）；撤回後再簽是新的一列，舊的照留。**迭代 45（稽核 DATA-05）起由資料庫擋**：部分唯一索引 `speech_consents_one_active_per_patient`，`patient_id` 在 `withdrawn_at` 為空時唯一（Prisma 的 schema 寫不出 `WHERE`，只寫在遷移裡）；登記在交易內先查再寫，撞到索引當作已登記，撤回會撤掉全部有效列。遷移加索引前先清重複：留最新登記的那一列，較舊的標成撤回（撤回時間與撤回人取最新那一列的登記時間與登記人）。

| 欄位               | 型別                | 給人看的說明       | 給 Agent 的說明                                                          | 匯出分類 |
| ------------------ | ------------------- | ------------------ | ------------------------------------------------------------------------ | -------- |
| `id`               | `TEXT`              | 內部識別碼         | 主鍵                                                                     | 一般     |
| `patient_id`       | `TEXT` → `patients` | 哪一位病人         | 與 `withdrawn_at` 有索引；「有沒有有效同意」查 `withdrawn_at IS NULL`    | 一般     |
| `consented_at`     | `TS`                | 病人簽同意書的時間 | 護理師填，沒填是登記當下；不得晚於現在                                   | 一般     |
| `form_reference`   | `TEXT?`             | 同意書的版本或編號 | 格式待院方（Q-41 第 2 題），先收自由文字，最多 100 字                    | 自由文字 |
| `registered_by_id` | `TEXT` → `nurses`   | 誰登記的           | 求助處理權限的護理師以上                                                 | 一般     |
| `registered_at`    | `TS`                | 登記的時間         | 預設現在                                                                 | 一般     |
| `withdrawn_at`     | `TS?`               | 撤回的時間         | 撤回之後首頁不畫按鈕、錄音端點回 403；**已收的不刪**（照同意書寫的處理） | 一般     |
| `withdrawn_by_id`  | `TEXT?` → `nurses`  | 誰登記撤回的       |                                                                          | 一般     |

### `help_voice_recordings` — 按住說話，每按一次一列（20 欄）

| 欄位              | 型別                     | 給人看的說明           | 給 Agent 的說明                                                                                                                                                 | 匯出分類 |
| ----------------- | ------------------------ | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`              | `TEXT`                   | 內部識別碼             | 主鍵                                                                                                                                                            | 一般     |
| `client_id`       | `TEXT`                   | 平板產生的識別碼       | 唯一；重送「按下」拿回同一列                                                                                                                                    | 一般     |
| `help_request_id` | `TEXT` → `help_requests` | 哪一則求助             | 只收「其他」兩類（`is_other`）、這台平板這次綁定、還沒結案的；求助刪除時連帶刪除                                                                                | 一般     |
| `patient_id`      | `TEXT`                   | 哪一位病人             | 沒有外鍵，與 `started_at` 有索引                                                                                                                                | 一般     |
| `device_id`       | `TEXT`                   | 哪一台平板             | 沒有外鍵；之後的段與「放開」只收同一台                                                                                                                          | 一般     |
| `take`            | `INT`                    | 第幾次                 | 1～3；`TOO_SHORT` 不算次數，下一次沿用同一個號碼                                                                                                                | 一般     |
| `status`          | `TEXT`                   | 結果                   | `HelpVoiceStatus`：`RECORDING` 按著、`DONE` 已轉寫、`NO_SPEECH` 沒有聽到說話、`TOO_SHORT` 只碰一下（0.6 秒以內，不送辨識）、`FAILED` 語音閘道不通或平板沒送放開 | 一般     |
| `started_at`      | `TS`                     | 平板上按下的時間       | 平板時鐘差一分鐘以上就用收到的時間                                                                                                                              | 一般     |
| `ended_at`        | `TS?`                    | 放開的時間             | 讀不懂、早於按下或晚於現在一分鐘的用收到的時間                                                                                                                  | 一般     |
| `received_at`     | `TS`                     | 後端收到「按下」的時間 | 還在 `RECORDING` 超過 45 秒，下一次按下時收成 `FAILED`                                                                                                          | 一般     |
| `chunk_count`     | `INT`                    | 收到幾段               | 一秒一段，最多 31 段                                                                                                                                            | 一般     |
| `duration_ms`     | `INT?`                   | 原音多長               | 由位元組數換算（32 位元組一毫秒）                                                                                                                               | 一般     |
| `rms`             | `INT?`                   | 整段的平均音量         | 16 位元刻度的 RMS；語音閘道判斷「幾乎沒聲音」用同一種算式                                                                                                       | 一般     |
| `transcript`      | `TEXT?`                  | 轉寫出來的字           | 防幻覺之後留下的句子串起來；`DONE` 才有，同時接進那一則的 `message`                                                                                             | 自由文字 |
| `asr_model`       | `TEXT?`                  | 採用的是哪一個辨識模型 | 語音閘道設定裡端點的名稱，例如 `breeze-asr-26`                                                                                                                  | 一般     |
| `confidence`      | `REAL?`                  | 採用那一個的分數       | 各句 `avg_logprob` 依長度加權，小於等於 0，**不是 0～1 的機率**                                                                                                 | 一般     |
| `lexicon_hits`    | `TEXT?`                  | 詞庫命中的詞           | JSON 陣列；沒有命中為空                                                                                                                                         | 一般     |
| `transcribed_at`  | `TS?`                    | 轉寫完成的時間         | `DONE`、`NO_SPEECH` 才有                                                                                                                                        | 一般     |
| `failure_reason`  | `TEXT?`                  | 失敗原因               | 給系統管理看，不含音訊與字（例如「語音閘道回 502」「平板沒有送出『放開』」）                                                                                    | 一般     |
| `updated_at`      | `TS`                     | 最後更新               |                                                                                                                                                                 | 一般     |

### `help_voice_chunks` — 原音，一秒一段（6 欄）

16 kHz、單聲道、16 位元小端 PCM，不壓縮（訓練用語料要無損；一次最長 30 秒約 0.96 MB，一則三次約 2.9 MB）。**每一種結果的原音都留著**，轉寫完不刪。

| 欄位           | 型別                             | 給人看的說明 | 給 Agent 的說明                                                                           | 匯出分類 |
| -------------- | -------------------------------- | ------------ | ----------------------------------------------------------------------------------------- | -------- |
| `id`           | `TEXT`                           | 內部識別碼   | 主鍵                                                                                      | 一般     |
| `recording_id` | `TEXT` → `help_voice_recordings` | 哪一次       | 與 `seq` 唯一；同一個序號重送不再存                                                       | 一般     |
| `seq`          | `INT`                            | 第幾段       | 0～30                                                                                     | 一般     |
| `audio`        | `BLOB`                           | 原音         | 最多 32000 位元組、偶數；**聲音認得出是誰**，假名化級換成代號、完整級才照原值（十六進位） | 直接識別 |
| `byte_length`  | `INT`                            | 幾個位元組   | 與 `audio` 相同，查大小不必讀 BLOB                                                        | 一般     |
| `received_at`  | `TS`                             | 收到的時間   |                                                                                           | 一般     |

### `help_voice_segments` — 轉寫的句子（8 欄）

| 欄位             | 型別                             | 給人看的說明                 | 給 Agent 的說明              | 匯出分類 |
| ---------------- | -------------------------------- | ---------------------------- | ---------------------------- | -------- |
| `id`             | `TEXT`                           | 內部識別碼                   | 主鍵                         | 一般     |
| `recording_id`   | `TEXT` → `help_voice_recordings` | 哪一次                       | 與 `seq` 唯一                | 一般     |
| `seq`            | `INT`                            | 第幾句                       | 從 0 起                      | 一般     |
| `start_ms`       | `INT`                            | 從這一次的開頭算起幾毫秒開始 | 語音閘道回的時間             | 一般     |
| `end_ms`         | `INT`                            | 幾毫秒結束                   |                              | 一般     |
| `text`           | `TEXT`                           | 這一句的字                   | 已經過語音閘道的防幻覺       | 自由文字 |
| `avg_logprob`    | `REAL?`                          | 辨識的分數                   | whisper.cpp 的 `avg_logprob` | 一般     |
| `no_speech_prob` | `REAL?`                          | 「沒有語音」的機率           | 高於閘道門檻的句子已被丟掉   | 一般     |

## 三十四、床邊對話記錄與護理人員錄音同意（迭代 35）

**蒐集的意義**：1125 迭代 35（SRS FR-P21、FR-N05、FR-N22、FR-S20、FR-S21；實作規格書 4.35；《[緊急求助的語音說明](https://94sh09sh19sh.github.io/hd-docs/latest/notes/emergency-voice-help/index.md)》）。求助送出後，平板在這一床錄下護理師與病人的對話，結案後挑出可以放進護理紀錄草稿的原句。**錄的是兩個人的聲音**：病人的同意見第三十三章，護理人員的同意由系統管理者登記，1125 使用者定「整台」——那一床此刻當班的負責護理師**每一位**都有有效登記才錄，沒有排到人也不錄。**原音轉寫完不刪**（1110 醫師：之後訓練透析場景的台語語音模型），例外只有兩個：病人按「不要記錄」、「護理師最後一句」之後超過 60 秒的部分。型別與數字在 `packages/shared/src/bedside.ts`。

**只存不顯示（SRS FR-S21）**：語氣（`emotion`）、聲音事件（`sound_event`）、音量語速停頓（`rms`、`chars_per_second`、`pause_before_ms`）、推估的到床邊與離開（`estimated_arrived_at`、`estimated_left_at`）只存在資料庫。**任何畫面、獎勵制度與儀表板都不得讀**，不得用於個人考核；護理端的 `BedsideTranscriptView` 型別刻意沒有這幾欄。匯出（第三十一章）照一般欄位取出，只供研究。

**留存與刪除**：

- 病人按「不要記錄」：刪掉該則已收的 `bedside_chunks`、`bedside_segments`、`bedside_suggestions`，推估時間清空，只留 `bedside_recordings` 一列（狀態 `DISCARDED`，記誰、何時）
- 「護理師最後一句」之後超過 60 秒的音訊與逐字稿裁掉，`trimmed_from_ms` 記從第幾毫秒起裁；AI 沒開時不推估、不裁
- 護理師簽核後，建議只留按過「加入」的，其餘刪掉（可從逐字稿重新產生）
- 求助刪除時，這一則的四張子表連帶刪除；`SKIPPED`、`FAILED`、`NO_SPEECH` 的原音照留

### `staff_speech_consents` — 護理人員錄音同意登記（8 欄）

一位護理人員同時只有一份有效的（`withdrawn_at` 為空）；撤回後再簽是新的一列，舊的照留。登記與撤回由系統管理者操作，都寫稽核軌跡。

| 欄位               | 型別               | 給人看的說明           | 給 Agent 的說明                                                          | 匯出分類 |
| ------------------ | ------------------ | ---------------------- | ------------------------------------------------------------------------ | -------- |
| `id`               | `TEXT`             | 內部識別碼             | 主鍵                                                                     | 一般     |
| `nurse_id`         | `TEXT` → `nurses`  | 哪一位護理人員         | 與 `withdrawn_at` 有索引；只有在職的人可以登記，已有有效登記再登記回 409 | 一般     |
| `consented_at`     | `TS`               | 護理人員簽同意書的時間 | 管理者填，沒填是登記當下；晚於現在一分鐘以上回 400                       | 一般     |
| `form_reference`   | `TEXT?`            | 同意書的版本或編號     | 格式待院方（Q-41 第 2 題），先收自由文字                                 | 自由文字 |
| `registered_by_id` | `TEXT` → `nurses`  | 誰登記的               | 系統管理者                                                               | 一般     |
| `registered_at`    | `TS`               | 登記的時間             | 預設現在                                                                 | 一般     |
| `withdrawn_at`     | `TS?`              | 撤回的時間             | 撤回之後這位負責的床不再錄；**已收的不刪**（照同意書寫的處理）           | 一般     |
| `withdrawn_by_id`  | `TEXT?` → `nurses` | 誰登記撤回的           |                                                                          | 一般     |

### `bedside_recordings` — 床邊對話記錄，每一則求助最多一列（26 欄）

| 欄位                   | 型別                     | 給人看的說明                 | 給 Agent 的說明                                                                                                                                                                                                                                                            | 匯出分類 |
| ---------------------- | ------------------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`                   | `TEXT`                   | 內部識別碼                   | 主鍵                                                                                                                                                                                                                                                                       | 一般     |
| `help_request_id`      | `TEXT` → `help_requests` | 哪一則求助                   | 唯一，一則求助最多一列；求助刪除時連帶刪除                                                                                                                                                                                                                                 | 一般     |
| `patient_id`           | `TEXT`                   | 哪一位病人                   | 沒有外鍵，與 `started_at` 有索引                                                                                                                                                                                                                                           | 一般     |
| `device_id`            | `TEXT`                   | 哪一台平板                   | 沒有外鍵；之後的音訊段、停止、不要記錄只收同一台                                                                                                                                                                                                                           | 一般     |
| `bed_no`               | `TEXT?`                  | 開始時是哪一床               | 判斷負責護理師用；取自這次綁定的治療場次，沒有就取平板的床號，都沒有就不錄                                                                                                                                                                                                 | 直接識別 |
| `status`               | `TEXT`                   | 這一次記錄的結果             | `BedsideStatus`：`RECORDING` 正在錄、`PROCESSING` 排隊或整段處理中、`DONE` 建議已出來（可能零句）、`NO_SPEECH` 整段沒聽到說話、`SKIPPED` 停的時候已改成非臨床組（原音留、不轉寫）、`FAILED` 語音閘道或辨識端點不通（原音留）、`DISCARDED` 病人按了不要記錄；有索引         | 一般     |
| `started_at`           | `TS`                     | 平板上開始的時間             |                                                                                                                                                                                                                                                                            | 一般     |
| `stopped_at`           | `TS?`                    | 停止的時間                   |                                                                                                                                                                                                                                                                            | 一般     |
| `stop_reason`          | `TEXT?`                  | 為什麼停                     | `BedsideStopReason`：`HELP_CLOSED` 結案或取消、`ENDED_ON_TABLET` 平板按結束記錄、`SILENCE` 有人說過話之後連續 3 分鐘沒人說話、`MAX_DURATION` 錄滿 10 分鐘、`UNBOUND` 下機或解除配對、`TABLET_LOST` 平板 90 秒沒送音訊、`NON_CLINICAL` 改成非臨床類別、`DISCARDED` 不要記錄 | 一般     |
| `last_chunk_at`        | `TS?`                    | 最後收到音訊的時間           | 巡檢判斷平板是不是斷了                                                                                                                                                                                                                                                     | 一般     |
| `chunk_count`          | `INT`                    | 收到幾段                     | 一秒一段，最多 601 段（10 分鐘加停的那一刻的尾巴）                                                                                                                                                                                                                         | 一般     |
| `voiced_chunk_count`   | `INT`                    | 其中幾段有人說話             | 音量過門檻（RMS 50）的段數；自寫的音量判斷，不用模型                                                                                                                                                                                                                       | 一般     |
| `last_voice_seq`       | `INT?`                   | 最後一段有人說話的序號       | 「有人說過話之後 3 分鐘沒人說話」用它算                                                                                                                                                                                                                                    | 一般     |
| `duration_ms`          | `INT?`                   | 原音多長                     | 由位元組數換算                                                                                                                                                                                                                                                             | 一般     |
| `asr_model`            | `TEXT?`                  | 採用的辨識模型               | 語音閘道設定裡端點的名稱                                                                                                                                                                                                                                                   | 一般     |
| `confidence`           | `REAL?`                  | 採用那一個的分數             | 各句 `avg_logprob` 的加權，小於等於 0，**不是 0～1 的機率**                                                                                                                                                                                                                | 一般     |
| `emotion_model`        | `TEXT?`                  | 語氣端點的名稱               | SenseVoice，跟著辨識端點，閘道不載模型；沒設定是空                                                                                                                                                                                                                         | 一般     |
| `ai_used`              | `BOOL`                   | 有沒有經 AI 挑句與推估       | 沒有就只列含詞庫用語的原句、不推估、不裁；AI 用途 `BEDSIDE_SENTENCE_PICK`                                                                                                                                                                                                  | 一般     |
| `estimated_arrived_at` | `TS?`                    | 逐字稿推估的護理師到床邊時間 | **只存不顯示**（FR-S21）：任何畫面、獎勵、儀表板不得讀                                                                                                                                                                                                                     | 一般     |
| `estimated_left_at`    | `TS?`                    | 逐字稿推估的護理師離開時間   | 同上                                                                                                                                                                                                                                                                       | 一般     |
| `trimmed_from_ms`      | `INT?`                   | 從錄音開頭第幾毫秒起裁掉     | 「護理師最後一句」之後超過 60 秒；沒裁是空；裁掉的音訊段與逐字稿已刪                                                                                                                                                                                                       | 一般     |
| `processed_at`         | `TS?`                    | 整段處理完的時間             |                                                                                                                                                                                                                                                                            | 一般     |
| `failure_reason`       | `TEXT?`                  | 失敗原因                     | 給系統管理看，不含音訊與字                                                                                                                                                                                                                                                 | 一般     |
| `discarded_at`         | `TS?`                    | 病人按不要記錄的時間         | 有值時狀態一定是 `DISCARDED`，子表已清空                                                                                                                                                                                                                                   | 一般     |
| `created_at`           | `TS`                     | 建立時間                     | 預設現在                                                                                                                                                                                                                                                                   | 一般     |
| `updated_at`           | `TS`                     | 最後更新                     |                                                                                                                                                                                                                                                                            | 一般     |

### `bedside_chunks` — 床邊對話的原音，一秒一段（7 欄）

格式同 `help_voice_chunks`：16 kHz、單聲道、16 位元小端 PCM，不壓縮。**轉寫完不刪**。

| 欄位           | 型別                          | 給人看的說明 | 給 Agent 的說明                                                                                 | 匯出分類 |
| -------------- | ----------------------------- | ------------ | ----------------------------------------------------------------------------------------------- | -------- |
| `id`           | `TEXT`                        | 內部識別碼   | 主鍵                                                                                            | 一般     |
| `recording_id` | `TEXT` → `bedside_recordings` | 哪一次記錄   | 與 `seq` 唯一，同一個序號重送不再存；記錄刪除時連帶刪除                                         | 一般     |
| `seq`          | `INT`                         | 第幾段       | 從 0 起                                                                                         | 一般     |
| `audio`        | `BLOB`                        | 原音         | **兩個人的聲音都認得出是誰**，假名化級換成代號、完整級才照原值（十六進位）                      | 直接識別 |
| `byte_length`  | `INT`                         | 幾個位元組   | 與 `audio` 相同，查大小不必讀 BLOB                                                              | 一般     |
| `rms`          | `INT`                         | 這一段的音量 | 16 位元刻度的 RMS，停止條件用；與 `bedside_segments.rms` 不同，那一欄是整句的音量而且只存不顯示 | 一般     |
| `received_at`  | `TS`                          | 收到的時間   | 預設現在                                                                                        | 一般     |

### `bedside_segments` — 轉寫的句子（15 欄）

時間相對於錄音開頭。語氣、聲音事件、音量、語速、停頓這五欄**只存不顯示**（FR-S21）。

| 欄位               | 型別                          | 給人看的說明             | 給 Agent 的說明                                                                                                                               | 匯出分類 |
| ------------------ | ----------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`               | `TEXT`                        | 內部識別碼               | 主鍵                                                                                                                                          | 一般     |
| `recording_id`     | `TEXT` → `bedside_recordings` | 哪一次記錄               | 與 `seq` 唯一；記錄刪除時連帶刪除                                                                                                             | 一般     |
| `seq`              | `INT`                         | 第幾句                   | 從 0 起                                                                                                                                       | 一般     |
| `start_ms`         | `INT`                         | 從錄音開頭算起幾毫秒開始 | 護理端「說出口的時間」由 `started_at` 加它算出來                                                                                              | 一般     |
| `end_ms`           | `INT`                         | 幾毫秒結束               |                                                                                                                                               | 一般     |
| `text`             | `TEXT`                        | 這一句的字               | 已經過語音閘道的防幻覺；病人與護理師的話混在一起                                                                                              | 自由文字 |
| `avg_logprob`      | `REAL?`                       | 辨識的分數               | 低於 -1.0 的句子不送去挑句、也不列                                                                                                            | 一般     |
| `no_speech_prob`   | `REAL?`                       | 「沒有語音」的機率       |                                                                                                                                               | 一般     |
| `lexicon_hits`     | `TEXT?`                       | 詞庫命中的詞             | JSON 陣列；AI 沒開時靠它挑含詞庫用語的原句                                                                                                    | 一般     |
| `nurse_to_patient` | `BOOL?`                       | 是不是護理師對病人說的   | AI 標的；AI 沒開是空；推估到床邊與離開、裁尾都靠它                                                                                            | 一般     |
| `emotion`          | `TEXT?`                       | 語氣標籤                 | **只存不顯示**；SenseVoice 的標籤：`HAPPY`、`SAD`、`ANGRY`、`NEUTRAL`、`FEARFUL`、`DISGUSTED`、`SURPRISED`、`EMO_UNKNOWN`；沒設定語氣端點是空 | 一般     |
| `sound_event`      | `TEXT?`                       | 聲音事件                 | **只存不顯示**；例如 `Speech`、`Cry`、`Cough`、`Breath`、`Sneeze`、`Laughter`                                                                 | 一般     |
| `rms`              | `INT?`                        | 這一句的音量             | **只存不顯示**；16 位元刻度的 RMS                                                                                                             | 一般     |
| `chars_per_second` | `REAL?`                       | 這一句的語速             | **只存不顯示**；每秒幾個字                                                                                                                    | 一般     |
| `pause_before_ms`  | `INT?`                        | 跟上一句之間停了多久     | **只存不顯示**；毫秒                                                                                                                          | 一般     |

### `bedside_suggestions` — 草稿旁的建議句子（11 欄）

護理端草稿旁「床邊對話裡可以用的句子」。每一條都是逐字稿的原句，可刪字、不可加字，寫入前程式檢查（`isFaithfulExcerpt`）。**不按「加入」就不進草稿**。

| 欄位              | 型別                          | 給人看的說明           | 給 Agent 的說明                                                                                                                                     | 匯出分類 |
| ----------------- | ----------------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `id`              | `TEXT`                        | 內部識別碼             | 主鍵                                                                                                                                                | 一般     |
| `recording_id`    | `TEXT` → `bedside_recordings` | 哪一次記錄             | 與 `seq` 唯一；記錄刪除時連帶刪除                                                                                                                   | 一般     |
| `help_request_id` | `TEXT`                        | 哪一則求助             | 沒有外鍵，有索引；簽核後清沒加入的建議用它找                                                                                                        | 一般     |
| `seq`             | `INT`                         | 第幾條建議             | 從 0 起                                                                                                                                             | 一般     |
| `segment_seq`     | `INT`                         | 來自哪一句             | 對應 `bedside_segments.seq`                                                                                                                         | 一般     |
| `kind`            | `TEXT`                        | 哪一種句子             | `BedsideSuggestionKind`：`SYMPTOM` 病人說的症狀與感受、`RESPONSE` 處置後的反應、`TEACHING` 護理師說的衛教或叮嚀；放哪一段依紀錄格式換（DART／SOAP） | 一般     |
| `text`            | `TEXT`                        | 建議的句子             | 原句只刪字；簽核後只留加入的                                                                                                                        | 自由文字 |
| `spoken_at`       | `TS`                          | 這一句說出口的時間     | 護理端顯示用                                                                                                                                        | 一般     |
| `added_at`        | `TS?`                         | 護理師按「加入」的時間 | 有值才算加入；試用時量加入了幾條                                                                                                                    | 一般     |
| `added_by_id`     | `TEXT?` → `nurses`            | 誰按的加入             | 稽核詳情只寫第幾條，不寫句子的字                                                                                                                    | 一般     |
| `created_at`      | `TS`                          | 建立時間               | 預設現在                                                                                                                                            | 一般     |

## 附錄 A：資料不流向哪裡

同樣重要的是**沒有**蒐集什麼。以下都不在資料庫裡，且都是刻意的：

| 沒有蒐集                                                                                               | 原因                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 透析處方、透析機台參數；**沒有綁定平板的病人的生命徵象**                                               | 本系統不是電子病歷；機台整合屬未來擴充。1005 迭代 15 起生命徵象只收**有綁定平板的病人**（`dialysis_vital_records`，給病人端面板用），院方 51 欄裡本系統不用的欄位（透析器、肝素、透析液參數等）一律不讀不存                                                                                               |
| 院方 API 的原始回應                                                                                    | 規範第 13 條 1005 補充：回應含全中心當天的資料。只留內容雜湊（`hospital_api_fetch_runs`），原始內容不寫進資料庫、日誌、備份目錄                                                                                                                                                                           |
| 風險分數、嚴重度分級、趨勢預警                                                                         | 屬 FR-P03／FR-P05／FR-N06，迭代 11 以規則引擎實作並受書面確認閘門約束，不會寫進現有的任何一張表                                                                                                                                                                                                           |
| 未去識別化的 AI 提示                                                                                   | 規範第 14 條：沒有任何理由需要保留它，去識別化在寫入之前完成                                                                                                                                                                                                                                              |
| 密碼明文、Session Token 明文、平板 API 金鑰明文                                                        | 一律只存雜湊或 jti                                                                                                                                                                                                                                                                                        |
| 資料庫檔案與備份檔的完整路徑                                                                           | 規範第 9 條：不寫進資料庫、日誌、稽核或 API 回應；`backup_runs` 只記檔名                                                                                                                                                                                                                                  |
| 任何真實病人可識別資訊                                                                                 | 規範第 10 條，開發與測試環境鐵則                                                                                                                                                                                                                                                                          |
| 病人的登入帳號                                                                                         | 病人不登入，身分由護理師觸發的裝置綁定代理（SRS 4.3）                                                                                                                                                                                                                                                     |
| 症狀問卷的題目文字                                                                                     | 題目是程式版本的一部分，放在 `@hd/shared`，紀錄只存版本號。迭代 4 的衛教主題、測驗題庫、回饋題目、事件範本同樣如此                                                                                                                                                                                        |
| 知識點狀態、心理社會的趨勢比對結果                                                                     | 查詢時由原始作答與分數即時計算，不寫入資料表；比對結果只給護理師看，不自動觸發任何動作                                                                                                                                                                                                                    |
| 我的衛教小本子（1010 迭代 20）                                                                         | 由作答紀錄即時算，不另存；病人端只拿得到已經亮起的主題，錯題與錯題數不出後端                                                                                                                                                                                                                              |
| 花園裡每一棵植物的正規紀錄（1010 迭代 21）                                                             | 只在盤面快照裡（`game_saves`）：狀態評估與彙總都不查它；開了什麼花另存在 `garden_collection`，每一步在 `game_events`                                                                                                                                                                                      |
| 遊戲資料的狀態評估陳述（1011 迭代 22）                                                                 | 讀的時候由固定算式從 `game_events` 算，不寫入資料表；只在護理端病人詳細資訊顯示，調閱寫稽核                                                                                                                                                                                                               |
| 記憶相簿的共同記憶人數、回應主題、答對率（1011 迭代 23）                                               | 人數與回應主題讀的時候從 `album_responses` 算，不另存；答對率不算也不顯示（`correct` 只留在每一筆作答上）。「想起某個人」不進任何彙總                                                                                                                                                                     |
| 收花的護理師；共同花園每一格是誰種的                                                                   | `flower_gifts` 沒有護理師欄位（不做以護理師為單位的統計，規範 11.2）；`shared_garden_plots` 沒有病人欄位（誰種的只在 `game_events`，畫面上不出現）                                                                                                                                                        |
| 病人自己寫的小撇步、護理師自由寫的回覆                                                                 | 迭代 20 刻意不開放：病人只能從預設小撇步選，護理師只能點貼圖與預設回覆。錯誤的醫療資訊不會因此上架，病人看到的一定是看得懂的話                                                                                                                                                                            |
| 對病人或護理師的任何評分、排名                                                                         | 測驗的答對題數是病人自己的作答結果，不是評分；「是否採納 AI 初稿」是治理證據，不是績效指標                                                                                                                                                                                                                |
| SOP 查詢的模型回答全文                                                                                 | 只存在對應的 `ai_invocations` 列（12 個月留存）；`sop_queries` 只存去識別化的問題、結果與引用段落                                                                                                                                                                                                         |
| 護理師的個人績效總分、排名、任何「護理師×病人臨床結果」的關聯評分                                      | SRS 5.3 的硬性禁止事項。班表是管理工具，不是計分板；排名若日後有需要，一律於查詢時即時計算，**不寫入資料表**（規範 11.2、11.3）                                                                                                                                                                           |
| 病人端首頁（1005 前是輪播畫面，之後是「本次透析」面板與跑馬燈）上的病人姓名與病歷號                    | 治療區內鄰床可見。床位分配只到 `bed_no` 層級（SRS 5.1 補充說明）。面板與跑馬燈由後端組好再送到平板，這條規則只在一處判定                                                                                                                                                                                  |
| 播放紀錄（1005 前是輪播瀏覽事件）中的病人、綁定、平板與內容                                            | `carousel_view_events` 只回答「哪一類內容有播到」；那個問題不需要知道是誰在看                                                                                                                                                                                                                             |
| 研究用取出的內容與假名化金鑰（1027 迭代 28）                                                           | 取出檔只在主機的匯出目錄；假名化金鑰與對照表從 1204 迭代 45 起放在匯出目錄以外的假名化對照目錄（`HD_EXPORT_KEY_DIR`，沒設時是 Docker 資料卷 `hd-tablet-care-export-keys`），都不進資料庫、映像檔與任何 repo（DEP-47）；資料庫只有 `export_runs` 這一列紀錄                                                |
| 匯入檔案的原始內容                                                                                     | 只留內容雜湊供重複匯入偵測，以及解析後寫入 `clinical_values` 的數值；檔案本身不存進資料庫                                                                                                                                                                                                                 |
| 床邊對話的語氣、聲音事件、音量語速停頓與推估的到床邊離開時間，以及 AI 挑句的提示與輸出（1125 迭代 35） | 前一類存在 `bedside_segments`、`bedside_recordings` 但**只存不顯示**（SRS FR-S21）：任何畫面、獎勵制度與儀表板都不讀，不得用於個人考核。後一類不存：`ai_invocations` 只記發生過、用哪個模型（用途 `BEDSIDE_SENTENCE_PICK`），不存提示與輸出；挑出的句子只在 `bedside_suggestions`，簽核後只留護理師加入的 |

## 附錄 B：Agent 動 schema 前的自我檢查

摘自《[資料庫使用規範](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/database-policy/index.md)》第 16 條，逐條確認：

- 這個改動是否讓前端直接碰資料庫檔案？→ 改走後端 API
- 存取控制是否寫在後端應用層？→ 不得依賴檔案權限或前端隱藏
- 是否在業務邏輯中直接寫 SQL 或 SQLite 方言？→ 改走 Repository／Prisma；非用不可時集中在 Repository 具名方法並標 `SQLITE-SPECIFIC`
- 新欄位若帶小數，是否誤用了浮點數？→ 臨床數值一律整數最小單位或「整數＋小數位數」
- 是否新增了第二個會寫入資料庫的常駐行程？→ 不允許
- 測試資料是否為 faker 合成資料？→ 一律替換
- 新欄位是否已納入稽核軌跡（誰、何時、對誰、做了什麼）？→ 補齊再實作
- 是否用了 Prisma enum、JSON 欄位、或資料庫專屬預設值？→ 改成 `TEXT` ＋ 應用層常數
- 新外鍵是否在同一張表製造第二條級聯路徑？→ 除指定的那一條外一律 `NO ACTION`
- 這次的功能是否會產生 L3 個人層級績效資料？→ 先確認 `PERF_INDIVIDUAL_L3` 開關
- 匯入外部資料時，是否做到全有或全無？→ 部分寫入不允許
- 改完後本文件是否需要同步更新？

______________________________________________________________________

## 版本歷程

| 定版                                                                           | 日期       | 異動                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/reference/data-dictionary/) | 2026-12-02 | `operational_settings` 加 `text_value`（迭代 36 意見表單網址）；`export_runs` 加 `hb_compatible`、`hb_key_fingerprint`，假名化級加 `--hb-compatible` 時病歷號換成和實驗室 Hb 資料相同的代號（迭代 38）；第二十章公告事由、衛教主題兩欄加註迭代 39 起公告與院內衛教改由護理師直接寫；改成 1180 欄、38 個遷移 |
| [1125](https://94sh09sh19sh.github.io/hd-docs/1125/reference/data-dictionary/) | 2026-11-25 | 迭代 33 `help_requests` 加三欄；新增第三十三章（迭代 34 錄音四張表）、第三十四章（迭代 35 床邊對話五張表）；改成 1177 欄、36 個遷移                                                                                                                                                                         |
| [1118](https://94sh09sh19sh.github.io/hd-docs/1118/reference/data-dictionary/) | 2026-11-18 | 遷移改成 33 個（迭代 32.1 只改兩個營運參數的值）；「未更新」提示時段參數預設改成 8～23 時；部署手冊 1117 重寫、1118 拆檔，舊冊號的稱呼與連結改指到內容現在所在的那一份                                                                                                                                      |
| [1111](https://94sh09sh19sh.github.io/hd-docs/1111/reference/data-dictionary/) | 2026-11-11 | 迭代 30.4、30.5 連點成畫的版面代號與點數；迭代 32 讀檔紀錄與相關營運參數；1111 檢驗資料先不讀                                                                                                                                                                                                               |
| [1028](https://94sh09sh19sh.github.io/hd-docs/1028/reference/data-dictionary/) | 2026-10-28 | 迭代 27.1～31：每欄多「匯出分類」、第三十一章取出紀錄與匯出分類、第三十二章連點成畫、常模表與教育年數，對到 101 張表 1025 個欄位、30 個遷移                                                                                                                                                                 |
| [1021](https://94sh09sh19sh.github.io/hd-docs/1021/reference/data-dictionary/) | 2026-10-21 | 迭代 24～26 新增的資料表與欄位逐欄說明（第二十七～三十章），對到 97 張表 950 個欄位、26 個遷移                                                                                                                                                                                                              |
| [1014](https://94sh09sh19sh.github.io/hd-docs/1014/reference/data-dictionary/) | 2026-10-14 | 迭代 17.8～23 新增的資料表與欄位逐欄說明，對到 90 張表 877 個欄位（含遊戲盤面快照的 JSON 例外）                                                                                                                                                                                                             |
| [1007](https://94sh09sh19sh.github.io/hd-docs/1007/reference/data-dictionary/) | 2026-10-07 | 改寫到迭代 17.7：迭代 15 院方 API 介接（同步紀錄、院方紀錄的來源欄位）、迭代 16 跑馬燈播放紀錄、迭代 17 草稿核准欄位、迭代 17.7 `carousel_item_device_targets`（59 張表 593 個欄位）；開關清單補 `LAB_VALUE_FEATURES`、`TODAY_PANEL`、`MARQUEE`、`MANUAL_PATIENT_CREATE`；開發 seed 床號改成醫院格式        |
| [0930](https://94sh09sh19sh.github.io/hd-docs/0930/reference/data-dictionary/) | 2026-09-30 | 改寫到迭代 14.2：新增 `beds`、`carousel_item_targets`（56 張表 547 個欄位），平板的外殼版本與所在床位、病人端任務時點的營運參數、求助「其他」框的開關；備份另存同名 .sha256                                                                                                                                 |
| [0923](https://94sh09sh19sh.github.io/hd-docs/0923/reference/data-dictionary/) | 2026-09-23 | 補到 54 張表 529 個欄位：迭代 7 的執行環境與版本更新紀錄（第十五節）、迭代 9 的導覽版位與內容資料化（第十六節）；附錄 C 的內容全部搬進資料表，三組帶版本號的內容用同一個形狀，`help_requests` 多一欄 `category_label`，`symptom_answers` 多一張複選子表                                                     |
| [0916](https://94sh09sh19sh.github.io/hd-docs/0916/reference/data-dictionary/) | 2026-09-16 | 補到 39 張表 408 個欄位：改述為 SQLite 現況，補上迭代 3 的五張表與迭代 4 的十四張表，新增第十二～十四節（求助處理與可設定暫代值、班表與成效基準、閒置輪播與檔案匯入）                                                                                                                                       |
| [0909](https://94sh09sh19sh.github.io/hd-docs/0909/reference/data-dictionary/) | 2026-09-09 | 首次定版                                                                                                                                                                                                                                                                                                    |

[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
