# 迭代 37 手動測試 — 思考型模型：思考開到最高、截斷照實回報

> 《[完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)》的分冊之一，對應《實作規格書》4.37 節。共用的環境準備、啟動與疑難排解都在主手冊，這一冊只寫迭代 37 的部分。為什麼做在 4.37 開頭（1201 實驗室重寫跑馬燈草稿時 gpt-oss 回空白）；AI 閘道的設定在部署手冊《[AI 閘道](https://94sh09sh19sh.github.io/hd-docs/latest/deployment/ref-ai-gateway/index.md)》。§37.3 要連實驗室（院外），**只准送合成資料**（FR-S06）。

## 摘要

這一冊驗四件事（項次 `au1`～`au13`，自動化另跑 `npm run verify:iteration37` 與 `npm run verify:iteration37:api`）：

- 自動化：閘道自我測試第 [7] 段（假的思考型模型照 1201 前的送法會回空白）、兩支驗收腳本、迭代 13 端對端回歸
- 設定檔：`reasoning` 不寫＝`auto`；`num_ctx` 裝不下思考額度就是「設定有誤」；舊設定檔的 `reasoning: false` 照樣讀得懂
- 實驗室真模型：gpt-oss 等思考型模型寫得出回答、思考不混進回答；不思考的模型上限不變；故意關掉思考時照實記成失敗
- 護理端：AI 生成失敗時寫「達長度上限」或「沒有產生回答」，不出現空白的草稿

| 標記          | 意思                                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------------------------- |
| 🛠 **開發機**  | 閘道的 Python 虛擬環境（照 `services/ai-gateway/requirements.txt` 裝），`AI_GATEWAY_PYTHON` 指到它的 `python` |
| 🧪 **實驗室** | 部署手冊《AI 閘道》Z-10 的 SSH 轉送開著、開發機上的閘道 `config.yaml` 指到實驗室 Ollama                       |
| 🖥 **護理端**  | 開發機 `.env` 暫時 `LLM_PROVIDER=lab`（部署手冊《AI 閘道》Z-13），看完改回 `mock`                             |

## 這一冊有什麼

| 節    | 內容                 | 在哪裡做 | 對應               |
| ----- | -------------------- | -------- | ------------------ |
| §37.1 | 自動化驗收           | 🛠        | 4.37「驗收現況」   |
| §37.2 | 設定檔               | 🛠        | 4.37 第 1、4 列    |
| §37.3 | 實驗室真模型         | 🧪       | 4.37 第 1～3、5 列 |
| §37.4 | 護理端看到的失敗訊息 | 🧪 🖥     | 4.37 第 6 列       |

**前置**：主手冊 §01 走完。§37.3、§37.4 要實驗室帳號與 SSH 轉送（部署手冊《AI 閘道》Z-08～Z-10）。

______________________________________________________________________

## §37.1 自動化驗收

- `au1` **［開發機］** 🛠 `services/ai-gateway` 底下跑 `python -m gateway.selftest`。 → 最後一行「全部通過」；第 [7] 段「思考型模型（迭代 37）」每一項都打勾，其中一項寫「模型照樣思考（像 gpt-oss）、回答被截斷：照實回報 length，不再一律回 stop」。
- `au2` **［開發機］** 🛠 `npm run verify:iteration37`（先設 `AI_GATEWAY_PYTHON`）與 `npm run verify:iteration37:api`。 → 兩支都「全部通過」；`:api` 那一支 `lab` 與 `onprem` 各驗一次 length、空白、只有空白字元。
- `au3` **［開發機］** 🛠 `npm run verify:iteration13:api`（要 Docker）。 → 「全部通過」：閘道映像檔建得起來（建置最後一步就是自我測試），方法一、方法二、換模型、端點不通都照舊。

## §37.2 設定檔

- `au4` **［開發機］** 🛠 開發機起閘道（`python -m gateway`，`AI_GATEWAY_CONFIG` 指到一份照 `config.example.yaml` 填的檔，`reasoning` 那一行維持註解），開 `<閘道>/health`。 → 有 `"reasoning": "auto"`。
- `au5` **［開發機］** 🛠 同一份檔把 `num_ctx` 改 8192 存檔，再開 `/health`。 → 503，`detail` 寫「num_ctx（8192）裝不下思考：至少要比 reasoning_budget_tokens（16384）多 4096，建議 32768」。改回 32768 存檔，下一次就恢復，閘道沒有重新啟動。
- `au6` **［開發機］** 🛠 加一行 `reasoning: false`（1201 前的寫法）存檔，開 `/health`。 → 200、`"reasoning": "off"`：舊設定檔讀得懂。拿掉那一行。

## §37.3 實驗室真模型

- `au7` **［實驗室］** 🧪 `config.yaml` 的 `model` 改 `gpt-oss:20b`，用跑馬燈的提示（`apps/api/src/modules/carousel/marquee-draft.ts` 的系統提示與「每天量體重」衛教提示）、`max_tokens: 200` 直接呼叫閘道的 `/v1/chat/completions`。 → 200，`finish_reason` 是 `stop`，內容是「標題：…」「內容：…」兩行，**沒有思考過程**。1201 前同一個呼叫是空白。
- `au8` **［實驗室］** 🧪 看閘道的紀錄檔。 → 一行「呼叫成功 ollama／gpt-oss:20b，… 思考 high、上限 16584（含思考額度 16384），思考 N 字、回答 M 字」；紀錄檔裡找不到提示與思考的原文。
- `au9` **［實驗室］** 🧪 `model` 改 `qwen2.5:72b-instruct`（不思考的模型）再呼叫一次。 → 紀錄檔寫「思考 照模型預設、上限 200（含思考額度 0）」：模型資訊標明不思考的，上限跟以前一樣。
- `au10` **［實驗室］** 🧪 `model` 改回 `gpt-oss:20b`、加 `reasoning: off`，再呼叫一次。 → 200 但 `finish_reason` 是 `length`、內容空白；紀錄檔寫「呼叫被截斷」。這就是 1201 的情形，現在照實回報。**做完拿掉 `reasoning: off`**。
- `au11` **［實驗室］** 🧪 （選做）`model` 改 `qwen3:30b-a3b`、`gemma4:31b` 各呼叫一次。 → 都寫得出回答、沒有推想過程混進來（1201 前一個只寫推想過程、一個空白）。

## §37.4 護理端看到的失敗訊息

- `au12` **［護理端］** 🧪 🖥 開發機後端接實驗室（`LLM_PROVIDER=lab`），閘道 `gpt-oss:20b`、`reasoning` 不寫；開 AI 總開關，替一位病歷號 `HD-TEST-` 開頭的病人產生衛教。 → 產生完成，草稿有內容；系統管理的呼叫紀錄這一筆是「成功」、模型 `gpt-oss:20b`。
- `au13` **［護理端］** 🧪 🖥 閘道加 `reasoning: off` 存檔，再產生一次。 → 工作失敗，原因寫「模型輸出達長度上限，回答沒寫完（思考型模型可調高 AI 閘道 config.yaml 的 reasoning_budget_tokens）」；呼叫紀錄這一筆是「失敗」，**沒有空白的草稿**。拿掉 `reasoning: off`、關 AI 總開關、`.env` 改回 `mock`。

## 版本歷程

| 定版 | 日期 | 異動 |
| ---- | ---- | ---- |
|      |      |      |

[← 回完整手動測試手冊](https://94sh09sh19sh.github.io/hd-docs/latest/testing/manual-test-guide/index.md)
