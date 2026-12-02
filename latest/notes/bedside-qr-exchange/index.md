# 床邊 QR 碼交換：給 APP 組的說明

版本：v0.1　文件狀態：草案（2026-12-01 開立）　適用讀者：APP 組

來源：《[固定金鑰假名化程式參考評估之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/deidentification-reference-review-outbound/index.md)》第 3.4 節（床邊交換、不接外網）與附錄《[動態 QR 碼的加速技術](https://94sh09sh19sh.github.io/hd-docs/latest/notes/deidentification-reference-review-outbound-qr/index.md)》；本系列把那兩份裡和 APP 組有關的部分整理成可以照著做的說明

子文件：

- 《[之一：資料怎麼出](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-outbound/index.md)》（簡潔）／《[之一之一：完整版](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-outbound-detail/index.md)》
- 《[之二：資料怎麼進](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-inbound/index.md)》（簡潔）／《[之二之一：完整版](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-inbound-detail/index.md)》
- 《[之三：和外網主機加線的異同](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-vs-line/index.md)》（簡潔）／《[之三之一：完整版](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-vs-line-detail/index.md)》

______________________________________________________________________

## 摘要

- 做法：病人手機在家**離線記錄**食物照片與血壓；透析開始時在床邊用動態 QR 碼交給床邊裝置（進），透析期間地端 LLM 處理，結束時床邊裝置用 QR 碼把結果交回手機（出）
- 沒有外網主機，也沒有通到內網的線；交換只用螢幕與鏡頭，不是網路連線，外面的人沒有路進內網
- 病人就在床邊，由護理師或床號確認是誰；認人、冒名、送錯人的問題大半消失
- 代價：病人在家收不到回饋；每次透析多一道手續（床邊鏡頭選對，最差約 4 分鐘）；床邊鏡頭的規格是硬條件
- 要 APP 組先回答的一題：**病人在家時需不需要收到東西**；不需要就能走這個做法、拿掉外網主機

## 1. 一次透析怎麼走

| 時間                 | 做什麼                                                                             | 多久                                    |
| -------------------- | ---------------------------------------------------------------------------------- | --------------------------------------- |
| 在家（兩次透析之間） | APP 離線記錄食物照片、血壓；不上傳                                                 | —                                       |
| 透析開始             | 護理師確認床號與病人；手機放上架子，APP 播動態 QR 碼，床邊裝置收齊、驗過，交給內網 | 對準約 30 秒＋傳 24 張最差約 3 分 40 秒 |
| 透析中               | 地端 LLM 一次處理一位病人：在家資料＋院方資料                                      | 透析約 4 小時，時間足夠                 |
| 透析結束             | 床邊裝置顯示結果的 QR 碼，手機掃                                                   | 一兩秒                                  |

## 2. 三個主題

| 主題                 | 結論                                                                                                                           | 簡潔版                                                                                            | 完整版                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 資料怎麼出           | LLM 結果是文字，一兩個 QR 碼就裝得下；每位病人一份、一次提示只放一位病人、當面交、用手機的公開金鑰加密                         | [之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-outbound/index.md) | [之一之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-outbound-detail/index.md) |
| 資料怎麼進           | 動態 QR 碼＋LT 噴泉碼＋ZXing（全是 MIT、Apache）；照片 12～24 張最差約 2～4 分鐘；進來的先放隔離區、驗格式與簽章、標成病人自述 | [之二](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-inbound/index.md)  | [之二之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-inbound-detail/index.md)  |
| 和外網主機加線的異同 | QR 碼勝在安全與認人，輸在在家沒有回饋與每次的手續；輸入要驗、LLM 規則、同意書與核准兩邊一樣                                    | [之三](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-vs-line/index.md)  | [之三之一](https://94sh09sh19sh.github.io/hd-docs/latest/notes/bedside-qr-exchange-vs-line-detail/index.md)  |

## 3. 要 APP 組回覆的事

1. 病人在家時需不需要收到東西（決定走 QR 碼還是走線，之三）
1. 床邊裝置用哪一台、鏡頭規格（之二之一第 5 節的硬條件）
1. 點心與發票照片平均幾張（之二之一第 4 節）
1. 地端最後用哪個模型（決定照片能不能縮到長邊 896 像素，之二之一第 4.3 節）
1. LLM 結果大約幾個字、要不要附圖（之一之一第 4 節）
1. 病人那次沒帶手機、手機沒電時的備案（之一之一第 5 節）
1. 雛型由誰量：中階 Android 手機送、兩種床邊鏡頭收（之二之一第 9 節）

## 4. 前提

- 速度與時間都是推估，公開實測多是高階手機當接收端；要做雛型量過
- 本系統目前不接 APP 的在家資料，本系列不改本系統的程式
- 在家資料的蒐集（含照片）要病人同意、研究用要 IRB；結果交給病人要資訊室與法務核准；這些不因做法不同而改變
- 授權與專利的整理不是法律意見，正式上線前請院方技轉或法務確認

## 版本歷程

| 定版                                                                           | 日期       | 異動                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------ | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/bedside-qr-exchange/) | 2026-12-02 | 首次定版。1201 建立：把假名化評估之一第 3.4 節與動態 QR 碼附錄裡和 APP 組有關的部分整理成說明，手機在家離線記錄、透析開始在床邊用動態 QR 碼交進來、結束時交回 LLM 結果，不設外網主機也不拉線；代價是在家收不到回饋、每次多一道手續（最差約 4 分鐘），要 APP 組先答病人在家需不需要收到東西；下分之一～之三各有簡潔版與完整版 |

[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
