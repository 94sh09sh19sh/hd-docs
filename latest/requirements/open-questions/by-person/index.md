# 尚待確認事項清冊第 6 章：按要問的人分組

上層文件：《[尚待確認事項清冊](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/index.md)》第 6 章

## 摘要

- 把清冊第 2～5 章的事項按要問的人重新分組，同一單位一次問完；共 6 個單位，各有表格（事項、急迫度、一句話）
- 護理長：Q-01（A 級，要單獨先談）、Q-15、Q-30、Q-31、Q-34、Q-37
- 護理部（含透析室醫師）：Q-03、Q-04、Q-14、Q-17、Q-19、Q-20、Q-25、Q-28、Q-36、Q-26 公式面、Q-38、Q-40 第 1、3 題、Q-41 第 2～4 題、Q-42 第 3、6 題（1209 重問）、Q-44 問醫師的兩題（1213）、Q-45 第 1～3 題（1213，問母計畫主持人），另有 Q-09 內容面、Q-10 位置面；Q-13、Q-18、Q-23、Q-24 已於 0919 結案
- 資訊室：Q-27、Q-09 技術面、Q-35、Q-07、Q-10 硬體面、Q-11、Q-33、Q-12、Q-21、Q-39、Q-26 輸入面、Q-41 第 1 題、Q-44 問資訊室的（1213）、Q-45 第 2、4 題（1213），另協辦 Q-02、Q-05、Q-06；Q-32 已結案
- 法務：Q-02、Q-05、Q-06、Q-39；Q-40 第 2 題 1110 醫師放行，不再問法務
- 人資：Q-04、Q-14；實驗室：Q-08（0926 已回覆，剩使用期限與資料留存）；感染管制室：Q-22
- 各表後有建議談法與優先順序，如資訊室先談 Q-27、法務三項一起談並帶 SRS 5.6 節

同一個單位的問題一次問完，不要分好幾次打擾。下表把第 2～5 章的事項重新切一次，每一格是一場會議或一封信可以帶走的份量。

## 護理長

| 事項                                                                                            | 急迫度 | 一句話                                                                                                                                                                                              |
| ----------------------------------------------------------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Q-01](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-01/index.md) | **A**  | **這一項要單獨先談，而且要快。** 系統上線前沒測到，就永遠測不到                                                                                                                                     |
| [Q-15](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-15/index.md) | D      | 現行班表長什麼樣，能不能給一份範例                                                                                                                                                                  |
| [Q-30](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-30/index.md) | D      | 護理師在班上有沒有可能配發行動裝置                                                                                                                                                                  |
| [Q-31](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-31/index.md) | D      | 能不能指定一兩位護理師、一位病人先試用新介面                                                                                                                                                        |
| [Q-34](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-34/index.md) | D      | ~~三個療程時段各從幾點到幾點~~（1111 答）；~~下機是護理師手動還是機器自動~~（1125 答：院方系統決定）；剩 `E` 開頭的床是不是急診（1125 改問學長或護理師；1228 的床位手繪圖看起來不是，順口確認即可） |
| [Q-37](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-37/index.md) | D      | 護理紀錄現在是什麼形式，系統簽核的記錄要怎麼接上（1007 新增；電子紀錄的部分加問資訊室）                                                                                                             |

**建議談法**：Q-01 單獨約，因為它要決定人力與時程；Q-15 可以在同一場順帶問完，兩者本來就相關（班表格式會影響工作量統計）。**1007 新增的 Q-37 也放同一場**：它第 1 題要的空白表單，與 Q-01 第 2 題要的紙本記錄單是同一份。**0919 新增的 Q-31 要排在首波試用開始之前**，事後才問等於沒問；Q-30 則可以放在同一場最後五分鐘帶過。

## 護理部（含透析室醫師）

| 事項                                                                                                         | 急迫度 | 一句話                                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Q-03](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-03/index.md)              | B      | 三項高風險功能的門檻值與 protocol 條文（低血壓門檻 1005 已決定套用同院 IDH 系統的門檻）                                                                                                                                                            |
| [Q-04](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-04/index.md)              | B      | 個人績效資料要走什麼同意流程                                                                                                                                                                                                                       |
| ~~[Q-13](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-13/index.md)~~          | —      | **0919 已結案**（授權採用）。改成上線一段時間後拿實際使用狀況回來談                                                                                                                                                                                |
| [Q-14](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-14/index.md)              | D      | 連續工時與班距的規定                                                                                                                                                                                                                               |
| [Q-17](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-17/index.md)              | D      | 真實 SOP 文件                                                                                                                                                                                                                                      |
| ~~[Q-18](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-18/index.md)~~          | —      | **0919 已結案**（授權採用）                                                                                                                                                                                                                        |
| [Q-19](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-19/index.md)              | D      | 求助分派表確認                                                                                                                                                                                                                                     |
| [Q-20](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-20/index.md)              | D      | 獎勵指標定義與權重                                                                                                                                                                                                                                 |
| [Q-09](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-09/index.md) 的內容面     | C      | ~~哪些臨床數值適合直接給病人看~~ **1005 開發端已判斷**（SRS FR-P09～P11 的取捨表），請護理部看過有沒有異議                                                                                                                                         |
| [Q-10](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-10/index.md) 的位置面     | C      | 常駐總覽螢幕放哪裡、音效會不會吵到病人                                                                                                                                                                                                             |
| ~~[Q-23](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-23/index.md)~~          | —      | **0919 已結案**（授權採用）                                                                                                                                                                                                                        |
| ~~[Q-24](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-24/index.md)~~          | —      | **0919 已結案**（授權採用）                                                                                                                                                                                                                        |
| [Q-25](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-25/index.md)              | D      | 事件記錄範本的事件類型與欄位（1005 已併入低血壓處置，帶 v2 畫面去看）                                                                                                                                                                              |
| [Q-28](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-28/index.md)              | D      | ~~輪播第二層要放哪些衛教與公告~~ **1005 起**：跑馬燈內容由 AI 生成，~~誰有權核准、公告事由誰輸入~~（1007 已答：所有護理師）；剩多語言                                                                                                              |
| [Q-36](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-36/index.md)              | D      | 院內衛教、結束衛教與測驗、離院衛教三種都要嗎，哪一種可以捨棄（1007 新增）                                                                                                                                                                          |
| [Q-26](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-26/index.md) 的公式面     | D      | Kt/V 用哪一個公式（1005 起功能預設關閉，要開啟時再問）                                                                                                                                                                                             |
| [Q-38](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-38/index.md)              | **C**  | 要不要立案建立本院透析病人的連點成畫參考值，誰主持、倫理審查怎麼走（1026 新增，**1102 那週問醫師**）                                                                                                                                               |
| [Q-40](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-40/index.md) 的第 1、3 題 | **C**  | TMT-A 的常模用哪一份（書面提供）、遊戲資料和常模對照的病人告知怎麼做（1026 新增，可與 Q-38 同一場）                                                                                                                                                |
| [Q-41](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-41/index.md) 的第 2～4 題 | B      | 求助錄音的同意怎麼取得、病人常用的台語說法、按不完三下的人說不說得出話（1123 新增）                                                                                                                                                                |
| [Q-42](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-42/index.md) 的第 3、6 題 | **C**  | ~~管道、聯絡人、跟班~~（1125 答）；~~護理站電腦開不開得了表單、紙卡誰收~~（1209 使用者定）；回饋哪些要用在論文（1209 使用者轉達醫師說問卷不入研究，範圍待確認）、送審要不要與 Q-41 併成一次                                                        |
| [Q-45](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-45/index.md) 的第 1～3 題 | B      | 未收案病人能不能用平板求助、院方資料存到哪、誰在系統上登記收案（1213 新增，問母計畫主持人；IRB 送審稿 v3 寫不蒐集未收案病人的個人資料）                                                                                                            |
| [Q-44](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-44/index.md) 問醫師的兩題 | **C**  | 新主機的磁碟沒有加密怎麼辦（`LQ-14`，1228 新增，第七次部署前要有）；切換到新主機後，現在這台上本系統的資料留多久再刪（`LQ-07`；資料不搬，1213 定）；~~交接教學與平板到床要不要等搬完再做~~（1226 已答：等搬完）。學長與 APP 組的題目在那一題的表裡 |

**建議談法**：Q-03 需要醫師在場，其餘護理部主管即可；Q-26 的公式也順便問醫師。**Q-38 只問醫師、排在 1102 那週**，帶之五第 5 節的偏差表去問最快。**Q-03 與 Q-04 是 B 級，其餘是 D 級**，若時間有限先談前兩項。Q-19 從 0909 就在等，可以順便催；~~Q-28 最有效的問法是開著平板的輪播畫面問「這裡要放什麼」。~~ **1007 起** Q-28 只剩多語言；Q-36 最有效的問法是開著病人平板與「結束與離院衛教」頁，三種各給看一次再問。

**0919 之後這一格輕了很多**：Q-13、Q-18、Q-23、Q-24 四項由院方授權採用預設內容，不必逐條審。**但「不必逐條審」不等於「不必給他們看」**——首波試用開始前，帶著實際畫面走一遍那四組內容仍然值得，只是它現在是「告知」不是「請示」，十分鐘就夠。

## 資訊室

| 事項                                                                                                         | 急迫度 | 一句話                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Q-27](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-27/index.md)              | **C**  | **防毒排除（1001 查到 Defender 排除清單是空的）**、Git 的變更流程、Docker Hub 的 DNS、資料位置與備份去處（版本與連接埠 0930 已答覆；**1007 已答**：IP 固定、斷電後護理長重新登入、使用統計第三次進院關閉、市集自動更新先不改） |
| ~~[Q-32](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-32/index.md)~~          | —      | **0930 已結案**：對外連線是常態、沒有限制                                                                                                                                                                                      |
| [Q-09](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-09/index.md) 的技術面     | C      | 那支透析清單 API 的欄位正式定義、透析中的列結束欄位怎麼填（**1005 起本系統直接使用**；第三次進院用探測工具親眼看一次）                                                                                                         |
| [Q-35](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-35/index.md)              | **C**  | 本系統呼叫那支 API 要不要報備、主機連不連得到、改版會不會通知（**1005 新增**）                                                                                                                                                 |
| [Q-07](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-07/index.md)              | C      | AI 推論端點的位址、額度與維運歸屬；1123 加第 6～10 題（同主機另一套系統的 Ollama 能不能共用）；**1125** 第 7、8 題學長答（那套系統沒在用、指定共用），第 10、11 題使用者定（語音放推論主機）；剩實際位址與模型清單             |
| [Q-10](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-10/index.md) 的硬體面     | C      | 總覽螢幕的機器                                                                                                                                                                                                                 |
| [Q-11](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-11/index.md)              | C      | 平板型號、能不能側載 APK、自簽 CA 可不可以                                                                                                                                                                                     |
| [Q-33](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-33/index.md)              | C      | 15 台的平板型號、系統顯示大小有沒有統一調過（尺寸 0930 已答：10 吋；橫放 1014 已定；1025 暫用一台 Galaxy Tab S6 Lite；與 Q-11 一起問）                                                                                         |
| [Q-12](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-12/index.md)              | C      | 透析區網路覆蓋                                                                                                                                                                                                                 |
| [Q-02](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-02/index.md) 的協辦       | B      | 協助向法務或食藥署確認 SaMD 分類                                                                                                                                                                                               |
| [Q-05](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-05/index.md) 的協辦       | B      | 資料留存期限                                                                                                                                                                                                                   |
| [Q-06](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-06/index.md) 的協辦       | B      | AI 推論的資料同意範圍                                                                                                                                                                                                          |
| [Q-41](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-41/index.md) 的第 1 題    | B      | 逐字稿送 AI 前遮掉病人姓名夠不夠（1123 新增，與 Q-06 一起問）                                                                                                                                                                  |
| [Q-21](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-21/index.md)              | D      | 資料釋出的核准角色                                                                                                                                                                                                             |
| [Q-26](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-26/index.md) 的輸入面     | D      | 透析前後 BUN 存在哪裡（1005 起暫定拿不到，不急）                                                                                                                                                                               |
| [Q-39](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-39/index.md)              | B      | 研究用資料取出的核准流程、完整級能不能離開主機、匯出檔留多久與誰刪（1026 新增，與法務一起）                                                                                                                                    |
| [Q-45](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-45/index.md) 的第 2、4 題 | B      | 未收案病人的院方資料能存到哪、院方 API 讀不讀得到收案前 3 年的透析紀錄（1213 新增）                                                                                                                                            |
| [Q-44](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-44/index.md) 問資訊室的   | **C**  | 護理站與平板連不連得到 Linux 新主機（位址 1227 學長答是固定的）；Q-27 還沒答的（備份去處、磁碟門檻、休眠與更新、連接埠登記）改問新主機（1213 新增）                                                                            |

**建議談法（0926 重排優先順序）**：**先談 Q-27 與 Q-32，它們擋的是第二次進院**——Q-29（隨身碟）已作廢。這兩項要一起談，因為它們是同一件事的兩半：程式怎麼進去（對外連線）、進去之後斷電了能不能自己回來（Docker 與開機登入）。0919 版問的服務帳號與目錄權限不必再問，院方已決定能登入者一律可信任。

**0930 起**：Q-32 已回覆，對外連線這一半成立。剩下 Q-27 未答的題目，**先問第 9、10 題**——兩項都是整台主機的設定，這台 Docker 同時在跑別的專案，要資訊室同意才能改。

**1007 起**：第 4、9、10、12 題已答。剩下的 Q-27 **先問第 6 題（防毒排除）**——~~排除之前不得輸入真實病人資料~~（**1116 改**：容器路線的資料庫在 Docker 虛擬磁碟裡，Defender 看不到 SQLite 的檔，不擋上線；照樣要問，見部署手冊第五次進院任務二之一 SY-03）；第 11 題（Git）、第 13 題（DNS）可以同一封信帶過。

其餘 C 級（Q-09 技術面、Q-07、Q-10、Q-11、Q-12）可以在同一場的後半段一次帶完，它們都不擋第一次部署。B 級三項要法務一起，另外約。

談之前先把兩件事講清楚，可以省掉一半的來回：**本系統不在 DGX Spark 上跑**（它只是一個 API 端點，本專案不需要 GPU、不需要那台機器的登入權限），以及**尖峰請求數遠低於每秒 1**（不需要準備高規格設備）。0912 那次談的時候這兩點還沒定，容易讓資訊室以為要整台機器被獨佔。

## 法務

| 事項                                                                                                          | 急迫度    | 一句話                                                                                                                |
| ------------------------------------------------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------- |
| [Q-02](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-02/index.md)               | B         | 三項功能算不算醫療器材軟體                                                                                            |
| [Q-05](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-05/index.md)               | B         | 各類資料要留多久                                                                                                      |
| [Q-06](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-06/index.md)               | B         | 去識別化資料用於院內 AI 推論的同意範圍                                                                                |
| [Q-39](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-39/index.md)               | B         | 研究用資料取出要不要倫理審查文號、假名化級的自由文字、出院的去識別化誰做（1026 新增）                                 |
| ~~[Q-40](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-40/index.md) 的第 2 題~~ | ~~**C**~~ | ~~自製的圓、方交替版面（不稱 STT、不用其版面與常模）是否不需要任何人同意（1026 新增）~~ **1110 醫師放行，不再問法務** |

**建議談法**：三項一起談，因為它們都在問同一件事的不同面——「這套系統碰病人資料與臨床判斷，界線在哪」。**要帶《FDE 評估報告》第八章與《SRS》5.6 節當附件**，那是「我們做了哪些事讓它不像醫療器材」的完整說明。

## 人資

| 事項                                                                                            | 急迫度 | 一句話                 |
| ----------------------------------------------------------------------------------------------- | ------ | ---------------------- |
| [Q-04](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-04/index.md) | B      | 個人績效資料的同意流程 |
| [Q-14](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-14/index.md) | D      | 勞動條件的內規         |

## 實驗室

| 事項                                                                                            | 急迫度 | 一句話                                                  |
| ----------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------- |
| [Q-08](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-08/index.md) | C      | **0926 已回覆**；剩使用期限與資料留存兩題，實測時順便問 |

## 感染管制室

| 事項                                                                                            | 急迫度 | 一句話       |
| ----------------------------------------------------------------------------------------------- | ------ | ------------ |
| [Q-22](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/q-22/index.md) | D      | 平板消毒 SOP |

______________________________________________________________________

[← 回尚待確認事項清冊](https://94sh09sh19sh.github.io/hd-docs/latest/requirements/open-questions/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
