# 加密技術盤點與橢圓曲線升級規劃

## 摘要

- 盤點基準：2026-12-08 的 master（`968d45a`）。盤點範圍是 `apps/`、`packages/`、`services/`、`scripts/` 與部署手冊；驗收腳本只用亂數產生測試資料，不列
- 專案裡沒有可以解密回原文的資料加密：沒有 AES，資料庫與備份檔都是明碼。實際用到的是 TLS 傳輸加密、密碼雜湊、SHA-256、HMAC、JWT 簽章與安全亂數
- 1208 有報導指稱橢圓曲線（ECC）可能已被破解，但目前沒有公開、經過驗證的實際破解（第 2 節）
- 假設 ECC 已被破解，要升級的有三項：護理站與平板連到伺服器的 HTTPS 金鑰交換（最優先）、院內 CA 發的伺服器憑證（要問資訊室）、部署手冊裡的 GitHub 部署金鑰（第 3 節）
- 密碼雜湊、SHA-256、HMAC、JWT（HS256）、亂數、病歷號去識別化都不受影響（第 4 節）
- 如果 RSA 也一起被破解，APK 簽章與 RSA 憑證也會失效；目前還沒有能用的後量子簽章可以換（第 5 節）
- 處理排進下週（1209 週報「下週規劃」），程式改動等使用者開口另排迭代

## 1. 用到的密碼學技術

| 類別                    | 位置                                                                     | 方式                                                                                                                                                                                 |
| ----------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TLS 傳輸加密            | `apps/api/src/static-server.ts`                                          | 病人端與護理端的靜態服務用 `node:https`，憑證來自院內 CA（`STATIC_TLS_CERT`、`STATIC_TLS_KEY`），HTTP 一律轉到 HTTPS，憑證每小時重讀；後端以 `TLS_CERT_PROBE_TARGETS` 檢查憑證到期日 |
| 使用者密碼              | `apps/api/src/modules/auth/auth.service.ts` 等                           | bcrypt（`bcryptjs`，cost 12）；帳號不存在也比對一組假雜湊，讓回應時間一致                                                                                                            |
| 裝置金鑰、Session Token | `apps/api/src/common/token.util.ts`                                      | `randomBytes(32)` 產生，只存 SHA-256，比對用 `timingSafeEqual`                                                                                                                       |
| JWT                     | `apps/api/src/modules/auth/auth.module.ts`、`binding.service.ts`         | HS256，金鑰 `JWT_SECRET` 正式環境至少 32 位元組；護理師 access token 與病人平板 session token                                                                                        |
| HMAC                    | `apps/api/scripts/data-export.mjs`、`services/ai-gateway/gateway/app.py` | 資料取出的去識別化代號用 HMAC-SHA256、每次取出換一把隨機金鑰；AI 閘道比對呼叫端金鑰用 `hmac.compare_digest`                                                                          |
| 病歷號去識別化          | `apps/api/scripts/lib/hb-deid.mjs`                                       | 可逆的編碼（迭代 38 規定公開文件不寫運算細節，算式在私人 repo 的 `deploy/records/1128-deid-reference/`），不是標準加密；金鑰指紋用 SHA-256                                           |
| 完整性檢查              | 備份、還原、資料庫更新、資料取出、院方資料比對、前端建置、文件圖檔登記   | SHA-256（備份旁邊的 `.sha256` 檔、內容雜湊）                                                                                                                                         |
| 映像釘選                | 各份 `Dockerfile`、`scripts/check-container.mjs`                         | 基底映像釘 `@sha256:` 摘要                                                                                                                                                           |
| 安全亂數                | 請求 ID、各種客戶端 ID、班表與匯入編號、病人端 `client-id.ts`            | `randomUUID`、`randomBytes`、`randomInt`、`crypto.getRandomValues`                                                                                                                   |
| SSH 部署金鑰            | 部署手冊（安裝與進院各冊的 `ssh-keygen -t ed25519`）                     | Ed25519，部署主機拉 GitHub repo 用                                                                                                                                                   |
| APK 簽章                | 部署手冊（安裝包參考 `keytool ... -keyalg RSA -keysize 4096`）           | RSA 4096                                                                                                                                                                             |

名稱像加密、其實不是的：`packages/shared/src/garden.ts` 的 `hash()` 是 FNV-1a，只把植物編號變成固定數字；護理紀錄的 `sign()` 是簽核流程，沒有數位簽章。後端呼叫 AI 閘道、語音閘道走 compose 內網的 HTTP，院方資料改讀主機上的檔案，這幾段都不經過 ECC。

## 2. 報導現況（1208 查）

- 2026-12-02 NSA 發布公告，催促立即改用後量子密碼，提到 AI 公司回報了影響部分密碼系統的發現，但沒有點名是哪些加密方式；信任根建議用 RSA-3072 或 P-384
- 報導指稱 Anthropic 10 月發現、OpenAI 11 月重現一個橢圓曲線的弱點，沒有說是哪幾條曲線
- 專家看法分歧：有密碼學家認為 P-256 與 Curve25519 很可能已被破解或比想像中弱；前 NSA 官員說 ECC 仍然安全；Cloudflare 執行長建議假設 RSA 與 ECC 都受影響
- Chrome 預定 2027-03-15 起不再信任用 P-256 的憑證機構金鑰，理由是加速改用後量子密碼，沒有說 P-256 已被破解
- 以上多是二手報導，NSA 公告原文與兩家公司的聲明尚未讀到；處理前再查一次

## 3. 假設 ECC 已被破解：要升級的

| 順序 | 要升級的                                      | 現況                                                                                                                                           | 影響                                                      | 升級做法                                                                                                                                                                                                                                                                                                       |
| ---- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | HTTPS 金鑰交換（`static-server.ts`）          | 沒有明確設定，用 OpenSSL 預設；開發機是 Node 24.16＋OpenSSL 3.5.6，會優先談混合後量子的 X25519MLKEM768，但客戶端不支援時退回純 X25519 或 P-256 | 最嚴重：院內網路上被錄下的病人資料流量，事後可以被解開    | HTTPS 伺服器選項加 `ecdhCurve: 'X25519MLKEM768'` 與 `minVersion: 'TLSv1.3'`，只接受後量子金鑰交換；正式映像的 `process.versions.openssl` 要確認 ≥ 3.5（開發機的版本不代表映像）；平板 WebView 與護理站瀏覽器要 ≥ Chrome／Edge 131，先確認院內實機版本再上線；用 `openssl s_client -groups X25519MLKEM768` 驗證 |
| 2    | 伺服器憑證（院內 CA 發）                      | 金鑰型別在院方手上，程式裡看不到                                                                                                               | 只有在院內網路做主動中間人攻擊才用得上，排在第 1 列之後   | 請資訊室確認；若是 ECDSA，改發 RSA-3072 以上。瀏覽器還不支援後量子憑證（ML-DSA），目前只能換 RSA；伺服器每小時自動重讀憑證，換了不必重新啟動                                                                                                                                                                   |
| 3    | GitHub 部署金鑰（部署手冊）                   | Ed25519                                                                                                                                        | 有人可能假冒部署主機讀 repo；部署金鑰不公開列出，風險中等 | 手冊改成 `ssh-keygen -t rsa -b 4096`，或改用 HTTPS 加 fine-grained token；已登記的金鑰重新產生、重新登記，舊的刪掉；`ssh -vv` 確認談成的金鑰交換是 `sntrup761x25519` 或 `mlkem768x25519`                                                                                                                       |
| 4    | 外部供應鏈簽章（npm 的 Sigstore、Debian apt） | 專案控制不了                                                                                                                                   | 套件可能被偽造                                            | 基底映像已釘 `@sha256:`、npm 有 lockfile 的 integrity（sha512），兩者都不靠 ECC，維持現狀                                                                                                                                                                                                                      |

## 4. 不受影響的

bcrypt、SHA-256、HMAC-SHA256、JWT（HS256）、`randomBytes` 等安全亂數、病歷號去識別化都是對稱式、雜湊或模運算，跟 ECC 無關，不必改。JWT 金鑰已要求至少 32 位元組，量子電腦的加速只把強度減半，仍然足夠。

## 5. 如果 RSA 也被破解

- 失效的會多出：APK 簽章金鑰、第 3 節第 2 列換成的 RSA 憑證、第 3 列換成的 RSA SSH 金鑰
- 瀏覽器與 Android 都還沒有可用的後量子簽章，能做的只有第 1 列的混合金鑰交換保住資料機密；身分驗證暫時靠院內網路隔離，加上平板外殼釘住伺服器憑證撐住（動外殼要照外殼契約第 9 節）

## 6. 處理順序

1. 處理前再查一次第 2 節的報導與 NSA 公告原文
1. 第 1 列：確認正式映像的 OpenSSL 版本與院內平板、護理站瀏覽器版本，再改 `static-server.ts` 並補驗收；排成迭代，程式等使用者開口
1. 第 2 列：請資訊室確認伺服器憑證的金鑰型別
1. 第 3 列：改部署手冊，院內與開發機的部署金鑰換新

## 參考來源

- [NSA encryption warning flags elliptic curves（The Next Web）](https://thenextweb.com/news/nsa-encryption-guidance-elliptic-curves-rsa-bitcoin)
- [Anthropic and OpenAI found an elliptic curve weakness（AI Stock Wire）](https://aistockwire.com/blog/anthropic-ant-openai-elliptic-curve-cryptography-weakness-nsa-bitcoin-december-2026)
- [Is NIST P-256 Broken?（Bitsight）](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken)
- [Is P-256 Broken?（PostQuantum.com）](https://postquantum.com/post-quantum/is-p256-broken/)
- [NSA Urgent PQC Advisory 2026（Aviatrix）](https://aviatrix.ai/threat-research-center/nsa-post-quantum-cryptography-transition-elliptic-curve-2026/)

## 版本歷程

| 定版                                                                        | 日期       | 異動                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1223                                                                        | 2026-12-23 | 病歷號去識別化那一列拿掉運算細節，改指向私人紀錄（verify:iteration38 擋下，1208 新增時就漏的）                                                                                                                                                                                                                                                                                                                                                                                         |
| [1209](https://94sh09sh19sh.github.io/hd-docs/1209/notes/crypto-inventory/) | 2026-12-09 | 首次定版。1208 新增：盤點專案用到的密碼學技術（沒有可解密的資料加密，用的是 TLS、bcrypt、SHA-256、HMAC、JWT HS256 與安全亂數）與橢圓曲線可能被破解的報導現況；假設 ECC 已被破解，要升級的依序是 HTTPS 金鑰交換（只接受 X25519MLKEM768、TLS 1.3）、院內 CA 發的伺服器憑證（請資訊室確認，ECDSA 改 RSA-3072 以上）、部署手冊的 Ed25519 部署金鑰；雜湊、HMAC、JWT、亂數與病歷號去識別化不受影響；另列 RSA 也被破解時多失效的 APK 簽章與憑證，處理排進 1209 週報下週規劃、程式改動另排迭代 |

[← 回其他文件總表](https://94sh09sh19sh.github.io/hd-docs/latest/notes/index.md)　[← 回進度首頁](https://94sh09sh19sh.github.io/hd-docs/latest/index.md)
