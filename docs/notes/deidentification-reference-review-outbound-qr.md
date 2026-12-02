# 之一附錄：動態 QR 碼的加速技術

版本：v0.1　文件狀態：草案（2026-12-01 開立；同日補授權與專利、APP 組回覆的照片大小與最差情況）　適用讀者：使用者本人、APP 組

上層文件：《[固定金鑰假名化程式參考評估之一](deidentification-reference-review-outbound.md)》第 3.4 節（床邊交換、不接外網）

給 APP 組照著做的整理：《[床邊 QR 碼交換：給 APP 組的說明](bedside-qr-exchange.md)》（1201）

---

## 摘要

- 1201 使用者問：有沒有 QR 碼相關技術能大幅提高傳輸速度。有：上層文件估的「每秒 1～5 KB」是一次一個碼、照順序一輪輪重播的水準，現成開源實作公開實測**每秒 60～1700 KB**（第 2、3 節）
- 同日使用者要求先確認授權：**能用，而且不犧牲速度**。QR 碼＋LT 噴泉碼＋ZXing 解碼這一套全是 MIT、Apache 授權，專利都已到期；AGPL 的 Decimen、blastQR 只拿來量速度、不嵌進 APP；RaptorQ 程式授權沒問題但專利有灰色地帶，改用 LT 只多約 1～2 成影格（第 5 節）
- APP 組 1201 回覆：照片 JPEG、最長邊不超過 1600 像素、約 180～200 KB；兩次透析之間 12～18 張，點心與發票另計（第 6.1 節）
- 技術全用上的最差情況（第 6.3 節）：**床邊鏡頭選對，最多 24 張約 3 分 40 秒**；床邊鏡頭選錯（固定焦距廣角網路攝影機），會退回約 17 分鐘。床邊鏡頭的規格是硬條件
- 公開實測都是高階手機當接收端，本案是病人手機螢幕送、床邊鏡頭收；上面的最差情況是推估，要做雛型量過（第 4 節）
- 進來的仍是手機給的檔案，上層文件「要驗格式、清隱藏資料」不變（第 7 節）

## 1. 原本的估法慢在哪裡

- 上層文件用的假設：一個 QR 碼最多約 2.9 KB，一秒播幾張，照順序一輪輪重播
- 一輪輪重播的問題：漏掉一張就要等整輪重播才補得到，檔案越大越慢；TXQR 的作者就是因此改用噴泉碼
- 再加上 QR 碼預設的錯誤更正等級偏高、解碼器慢，實際只剩每秒幾 KB

## 2. 讓速度變快的技術

| 技術 | 做法 | 效果（公開數字） | 代價 |
|---|---|---|---|
| 噴泉碼（LT、RaptorQ、wirehair） | 檔案切塊後產生無限多個編碼塊，每張 QR 碼放一塊；收到任何約 1.05～1.15 倍塊數就拼得回原檔，不管順序、不管漏了哪幾張 | 不用等重播，是其他招能發揮的前提；現在的專案都用 | LT 多約 15% 的塊、RaptorQ 幾乎不多；接收端要把整個檔放在記憶體 |
| QR 碼的錯誤更正調到最低（L） | 漏掉或解壞的那張交給噴泉碼補，單張不必自己扛錯誤 | 40 號 QR 碼的二進位容量：H 級 1273 bytes，L 級 2953 bytes，約 2.3 倍 | 單張比較容易解失敗，但噴泉碼不在乎 |
| 一個畫面放多個碼 | 螢幕上同時排 2～12 個 QR 碼 | blastQR 在 25 fps：1 個碼每秒 59～65 KB，6 個碼 392～422 KB | 每個碼變小，鏡頭解析度不夠就解不出來 |
| 提高影格率 | 送出端播 30～60 fps，接收端鏡頭 60 fps 以上 | blastQR 6 個碼：25 fps 每秒 422 KB、30 fps 526 KB、60 fps 1044 KB（iPhone 17） | 要看送出端螢幕更新率與接收端鏡頭 |
| 快的解碼器 | 用 zxing-cpp 或編譯成 WASM 的 ZXing、RaptorQ 也用 WASM | RaptorQR 自稱比原本純 JavaScript 的版本快 50 倍以上 | 無 |
| 彩色高密度格式（不用 QR 碼） | libcimbar：1024×1024 像素的格子，每格是 16 種圖形之一再配 4 種顏色，一格 6 位元 | 每張 7500 bytes（QR 碼 L 級的 2.5 倍）；監視器→2016 年中階手機（Snapdragon 625）實測每秒 106 KB | 要專用的送出與接收程式，一般 QR 掃描器讀不了；8 色模式不穩已拿掉 |
| 先縮小照片 | 長邊縮到模型實際看得到的大小 | 不是 QR 技術，但通常是最大的一招；見第 6.4 節 | 畫質要夠 LLM 辨識 |

學術界另有「人眼看不見的碼」（ChromaCode 2018、AIRCODE 2021，論文報告每秒約 700～1069 kbit 的原始速率），要特製的顯示方式、沒有能直接拿來用的程式，本案不考慮。

## 3. 現成的開源專案

授權、星數、最後推送日期是 1201 用 GitHub API 與 Codeberg API 查的。速度都是作者自己公布的數字。

| 專案 | 做法 | 公開實測 | 測試裝置 | 兩端跑在哪 | 授權 | 星數 | 最後推送 |
|---|---|---|---|---|---|---|---|
| [libcimbar](https://github.com/sz3/libcimbar)＋[cfc](https://github.com/sz3/cfc) | 自訂彩色格式、wirehair 噴泉碼、zstd 壓縮 | 4.7 MB 用 44 秒，每秒 106 KB（長時間平均） | 送：瀏覽器；收：Snapdragon 625 的 Android 手機 | 送：瀏覽器（可離線存成單一 HTML）；收：Android App，另有 Linux、Windows 的 C++ 接收程式 `cimbar_recv`（沒試過能不能直接讀網路攝影機） | MPL-2.0（cfc 為 MIT） | 6555（cfc 972） | 2026-11-18 |
| [Decimen](https://github.com/bashalarmistalt/decimen-optical-transfer) | QR 碼、LT 噴泉碼、多碼 | 桌機螢幕→手機每秒 418.5 KB（4 個碼）；手機→手機每秒 199.2 KB（2 個碼）；1 MB 檔 | iPhone 17 Pro Max | 兩端都是瀏覽器，可裝成離線 PWA | AGPL-3.0 | 7082 | 2026-11-25 |
| [blastQR](https://codeberg.org/blast/blastqr) | QR 碼、RaptorQ、多碼、可加密碼 | 2.6 MB 檔取 4 次最好：1 個碼 25 fps 每秒 59～65 KB；6 個碼 30 fps 518～526 KB；12 個碼 60 fps 1704 KB | iPhone 17、Galaxy S22、Galaxy S10e（2019 年） | App：Android、iOS、macOS、Linux；Windows 只能送 | AGPL-3.0 | 9（Codeberg） | 2026-11-30 |
| [RaptorQR](https://github.com/infrost/RaptorQR) | QR 碼、RaptorQ（WASM）、多碼 | 6.5 MB 用 36 秒，每秒 183.6 KB；95.2 KB 每秒 254 KB（30 號 L 級 QR 碼 4 個、30 fps） | 收：iPhone 16 的 Safari | 兩端都是瀏覽器；另有可在終端機送出的 CLI；有 npm 套件可整合 | MIT | 180 | 2026-07-13 |
| [qrs](https://github.com/qifi-dev/qrs) | QR 碼、LT 噴泉碼 | 沒有公布數字 | — | 瀏覽器、CLI；LT 編解碼有獨立套件 | MIT | 1711 | 2026-10-20 |
| [TXQR](https://github.com/divan/txqr) | QR 碼、LT 噴泉碼（2018 年，最早的一批） | 二手報導每秒約 9～25 KB | 舊款 iPhone | Go 函式庫、iOS 讀取 App | MIT | 3273 | 2024-04-21 |

兩個要注意的地方：

- 數字差很多，主要差在碼的個數、影格率、接收端手機；同一個專案只用 1 個碼時也只有每秒 60 KB 左右
- 對本案最有參考價值的是**接收端比較舊的數字**：libcimbar 用 2016 年的中階手機收到每秒 106 KB，blastQR 用 2019 年的 Galaxy S10e、6 個碼 25 fps 收到每秒 421 KB

## 4. 套到本案：方向與裝置不一樣

- 本案是**病人手機的螢幕送、床邊鏡頭收**；公開實測多半是電腦螢幕送、高階手機收
- 手機螢幕比電腦螢幕小，一個畫面能放的碼比較少；橫放時可以並排 2 個正方形的碼
- 床邊鏡頭如果是一般網路攝影機：多半 30 fps、廣角、自動對焦與曝光慢，手機在畫面裡只佔一小塊；如果是可近拍的自動對焦鏡頭或 Android 平板的後鏡頭，比較接近公開實測
- 病人手機什麼型號都有，舊手機螢幕亮度、更新率較差
- 手機要放在架上對準鏡頭（上層文件第 3.4 節建議 3 本來就這樣排），手不晃對速度幫助很大（Decimen 作者手持與固定差 128 對 186 KB/s）

## 5. 授權與專利：能不能用

本節是 1201 從各專案的授權檔與公開專利資料整理的，不是法律意見；要正式上線時，請院方技轉或法務單位確認。

### 5.1 程式授權

情境分三種：A 嵌進 APP 組的 APP 發給病人；B 床邊接收端在院內自用；C 只拿現成工具量速度。

| 程式 | 授權 | A 嵌進 APP | B 床邊自用 | C 量速度 |
|---|---|---|---|---|
| RaptorQR、qrs（含 luby-transform 套件）、TXQR、cfc | MIT | 可以，附上著作權與授權聲明 | 可以 | 可以 |
| ZXing 解碼：zxing-cpp（Apache-2.0）、zxing-wasm（MIT）；QR 產生：fast_qr、node-qrcode（MIT） | Apache-2.0、MIT | 可以；Apache-2.0 另附 NOTICE 檔 | 可以 | 可以 |
| raptorq（Rust） | Apache-2.0 | 程式可以，專利見 5.2 | 同左 | 可以 |
| libcimbar | MPL-2.0 | 可以；改過的 libcimbar 檔要公開、散布時告知原始碼在哪，APP 其他程式不受影響 | 可以 | 可以 |
| libcimbar 用到的 wirehair、libcorrect、OpenCV、GLFW、zstd | BSD-3、BSD-3、Apache-2.0、Zlib、BSD（與 GPLv2 雙授權，選 BSD） | 可以 | 可以 | 可以 |
| Decimen（含 decimen-codec）、blastQR | AGPL-3.0 | **不建議**：整個 APP 要改成 AGPL、公開原始碼；上架 Apple App Store 時，自由軟體基金會認為商店條款與 GPL 系授權衝突（2011 年 VLC 因此下架） | 不改程式自用可以；改了又讓別人透過網路使用，就要公開改過的原始碼 | 可以 |

### 5.2 專利

| 技術 | 狀況 | 結論 |
|---|---|---|
| QR 碼 | DENSO WAVE 聲明不行使專利、規格公開；「QR Code」是 DENSO WAVE 的註冊商標，文件或畫面寫這個字要註明 | 可用 |
| LT 噴泉碼 | 基礎專利 US 6,307,487（Digital Fountain，1999 年申請），Google Patents 標示 2019 年到期 | 可用 |
| Raptor（第一代） | US 7,139,960，2024-11 到期 | 可用 |
| RaptorQ（RFC 6330） | 核心專利 US 9,419,749 等仍有效，美國到 2030-12；Qualcomm 對 IETF 的聲明（IPR #2554）：不含行動網路（如 UMTS）的裝置、完整實作 RFC 6330 者不主張，含行動網路的裝置照它既有的手機授權條件；**病人手機屬於後者**；台灣同族 TWI437422B 在 Google Patents 標示已失效（沒寫原因，要以智慧局查詢為準） | 程式授權沒問題，專利有灰色地帶；APP 端改用 LT 最省事 |
| wirehair（libcimbar 用） | 程式 BSD-3；作者沒寫專利聲明，未查 | 待查 |
| cimbar 格式 | 作者自創，沒看到專利聲明 | 未查到限制 |

### 5.3 結論：能用、不犧牲速度的組合

- **第一選擇**：QR 碼＋LT 噴泉碼（qrs 的 luby-transform 套件，MIT）＋ZXing 解碼（zxing-cpp 或 zxing-wasm）＋多碼、高影格率、L 級；全部 MIT、Apache，專利都已到期
- 第 2 節的招數除了 RaptorQ 都沒有限制；LT 比 RaptorQ 多收約 1～2 成影格，速度差不到兩成，第 6 節的最差情況已用 LT 算
- **第二選擇**：libcimbar（MPL-2.0 可用；wirehair 專利待查）；單張容量大，接收端選對時可能比 QR 碼快
- Decimen、blastQR：只拿來量速度上限，不嵌進 APP

## 6. APP 組的回覆與最差情況

### 6.1 APP 組 1201 回覆

- 存的照片已壓縮成 JPEG，每支手機解析度不同，但最長邊不超過 1600 像素，約 180～200 KB
- 一天三餐、每餐餐前餐後各一張，一天 6 張；點心與發票照片另計；一週透析三次、間隔 2～3 天，約 12～18 張
- 地端模型實際吃的大小（APP 組整理）：
  - gemma3:12b：一律縮成 896×896，固定 256 個 token；送超過 896 的圖是浪費
  - gemma4：依比例縮放，70～1120 個 token；確切像素還要實測
  - qwen3-vl（8b、30b）：每 32×32 像素 1 個 token，超過 1677 萬像素才縮；1477×1108 約 1600 個 token，手機原圖 4000×3000 約 11700 個 token

### 6.2 要傳多少

| 情況 | 張數 | 總量（每張 200 KB） |
|---|---|---|
| 間隔 2 天 | 12 | 2.4 MB |
| 間隔 3 天 | 18 | 3.6 MB |
| 再加點心與發票（假設 3 天共多 6 張，數字要問 APP 組） | 24 | 4.8 MB |

JPEG 已經壓過，再用 zstd 或 gzip 幾乎縮不了。

### 6.3 最差情況

速率 ≈ 畫面上幾個碼 × 每個碼裝多少 × 每秒解成功幾張 ÷ 1.15（LT 要多收的份）。最差的條件：舊手機 60 Hz 螢幕、送出端放慢讓每張至少被拍到兩次、床邊鏡頭 30 fps，每秒只解成功 10 張。

| 情況 | 條件 | 速率 |
|---|---|---|
| 參考：公開實測 | Galaxy S10e 收、6 個碼、25 fps | 每秒 421 KB |
| 參考：公開實測 | 同上、1 個碼 | 每秒 59～65 KB |
| **最差，床邊鏡頭選對** | 可近拍的自動對焦鏡頭，手機佔滿大半畫面；橫放並排 2 個 25 號 L 級碼（每個 1273 bytes） | 2×1273×10÷1.15 ≈ **每秒 22 KB** |
| 最差，床邊鏡頭選錯 | 固定焦距廣角網路攝影機（1080p、約 78 度）、離 30 公分：畫面高約 27 公分，手機短邊 6.5 公分只佔約 260 像素；假設每格至少 4 像素才解得穩，只能用 10 號 L 級碼（271 bytes），2 個 | 2×271×10÷1.15 ≈ 每秒 4.7 KB |

傳完要多久（不含把手機放上架、對準的約 30 秒）：

| 速率 | 12 張 2.4 MB | 18 張 3.6 MB | 24 張 4.8 MB |
|---|---|---|---|
| 每秒 421 KB（公開實測，多碼） | 6 秒 | 9 秒 | 11 秒 |
| 每秒 60 KB（公開實測，1 個碼） | 40 秒 | 1 分鐘 | 1 分 20 秒 |
| **每秒 22 KB（最差，鏡頭選對）** | **1 分 50 秒** | **2 分 45 秒** | **3 分 40 秒** |
| 每秒 4.7 KB（最差，鏡頭選錯） | 8 分 30 秒 | 12 分 50 秒 | 17 分鐘 |

- 鏡頭選對，最差約 4 分鐘；透析約 4 小時，排在開始時傳完、LLM 在透析期間處理，時間足夠
- 鏡頭選錯會退回上層文件 1129 的估法水準；所以**床邊接收鏡頭的規格是硬條件**：自動對焦、可近拍、手機能佔滿大半畫面，或直接用 Android 平板的後鏡頭
- 第 6.3 節的速率都是推估，每秒解成功幾張、每格要幾像素都要雛型量

### 6.4 照模型縮圖還能再省

- 用 gemma3:12b：模型只看 896×896，送 1600 像素是浪費；手機端先縮到長邊 896，檔案約剩三成（估每張 60 KB），24 張約 1.5 MB，最差（每秒 22 KB）約 70 秒
- 用 qwen3-vl：送多大吃多大，縮圖會少細節；發票要看清楚字，不要縮太多
- 模型還沒定之前，以 1600 像素、每張 200 KB 估最差

## 7. 安全

- 進到內網的仍是手機給的檔案：上層文件第 3.2 節的「先驗格式與簽章、標成病人自述」與第 3.4 節的「手機端先清掉拍攝位置等隱藏資料」照樣要做
- 解碼程式處理的是外來影像，本身也是攻擊面；接收程式用低權限帳號跑，解出來的檔先驗過再交給 LLM
- 床邊接收裝置只接院內網路，不連外網、不開無線（1201 釐清：原寫「不連任何網路」，但收到的資料要交給內網，以《[床邊 QR 碼交換](bedside-qr-exchange.md)》為準）；選瀏覽器版要用離線版（PWA 或單一 HTML 檔），不能每次從外網載入頁面
- QR 碼沒有加密，旁邊的鏡頭也拍得到；床邊被偷拍的機會小，但照片是個資，可考慮 APP 組先加密再傳（blastQR 的密碼加密是 AGPL 程式的一部分，不嵌進 APP 就用不到）

## 8. 建議

1. 上層文件第 3.4 節「每秒約 1～5 KB」的假設改掉：技術全用上、床邊鏡頭選對，最差也有每秒約 22 KB，18 張約 3 分鐘
2. 選型照第 5.3 節：QR 碼＋LT＋ZXing，全是 MIT、Apache；不嵌 AGPL 的程式，APP 端不用 RaptorQ
3. 先不寫程式，拿現成工具量上限與床邊鏡頭的影響：中階 Android 手機當送出端
   - 床邊鏡頭兩種都試：一般網路攝影機、Android 平板後鏡頭
   - 試 blastQR（裝 App 就能試）與 libcimbar（送出端開 cimbar.org 的離線版、接收端裝 cfc）；這一步只是使用、不改不散布，AGPL 沒有限制
   - 檔案 2.4 MB、4.8 MB 各試 4 次，記每秒幾 KB、成功率、從對準到開始收要多久；1 個碼與多個碼都試
4. 量完再和翻拍的雛型比畫質與 LLM 辨識結果
5. 要問 APP 組：床邊接收裝置打算用什麼、點心與發票平均幾張、地端最後用哪個模型（決定能不能縮到 896）

## 9. 參考來源

- libcimbar：[README](https://github.com/sz3/libcimbar)、[PERFORMANCE](https://github.com/sz3/libcimbar/blob/master/PERFORMANCE.md)、[DETAILS](https://github.com/sz3/libcimbar/blob/master/DETAILS.md)
- Decimen：[README 與實測紀錄](https://github.com/bashalarmistalt/decimen-optical-transfer)、[Tom's Hardware 報導](https://www.tomshardware.com/networking/streaming-qr-codes-at-60-fps-achieves-nearly-190-kb-s-data-rate-in-phone-to-phone-tests-browser-based-method-requires-no-app-no-networking-no-pairing-and-no-permissions-beyond-camera-access)
- blastQR：[README（Real-world benchmarks、License 兩節）](https://codeberg.org/blast/blastqr)
- RaptorQR：[README（Performance 一節）](https://github.com/infrost/RaptorQR)
- qrs：[README](https://github.com/qifi-dev/qrs)
- TXQR：[README](https://github.com/divan/txqr)、[作者談噴泉碼](https://divan.github.io/posts/fountaincodes/)
- 專利：[Qualcomm 對 RFC 6330 的 IPR 聲明 #2554](https://datatracker.ietf.org/ipr/2554/)、[US 6,307,487](https://patents.google.com/patent/US6307487)、[US 7,139,960](https://patents.google.com/patent/US7139960B2)、[US 2011/0299629（含台灣同族 TWI437422B）](https://patents.google.com/patent/US20110299629A1)、[DENSO WAVE 的 QR 碼常見問題](https://www.qrcode.com/en/faq.html)
- 學術：[ChromaCode（MobiCom 2018）](https://walleve.github.io/ChromaCode)、[AIRCODE（NSDI 2021）](https://usenix.org/system/files/nsdi21-qian-kun.pdf)

## 版本歷程

| 定版 | 日期 | 異動 |
|---|---|---|
| [1202](https://94sh09sh19sh.github.io/hd-docs/1202/notes/deidentification-reference-review-outbound-qr/) | 2026-12-02 | 首次定版。1201 建立：動態 QR 碼的加速技術，噴泉碼、調低錯誤更正、一畫面多碼、快的解碼器，公開實測每秒 60～1700 KB；QR 碼＋LT 噴泉碼＋ZXing 全是 MIT、Apache 且專利已到期，AGPL 實作只拿來量速度；依 APP 組回覆的照片大小推估床邊鏡頭選對最差 24 張約 3 分 40 秒、選錯約 17 分鐘，要做雛型量過 |

[← 回上層文件](deidentification-reference-review-outbound.md)　[← 回其他文件總表](index.md)　[← 回進度首頁](../index.md)
