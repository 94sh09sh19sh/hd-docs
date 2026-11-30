# 實作規格書 4.37 迭代 37：思考型模型——思考開到最高、截斷照實回報

上層文件：《[實作規格書](../../implementation-spec.md)》第 4 章

## 摘要

- 來源：1201 實驗室重寫跑馬燈草稿，`gpt-oss:20b`、`qwen3:30b-a3b`、`gemma4:31b` 回空白或只有推想過程（4.15「1201 實驗室模型重寫」）。1201 使用者定：現在的模型多半會思考，不能靠挑不思考的模型，排迭代修正，務必讓模型盡量完整思考
- 原因：後端給的回答長度原樣送成模型的輸出上限，思考與回答共用這個上限，思考吃光就沒有回答；閘道又一律回「正常結束」，空白與半截回答被當成成功
- 4.37（1201 規劃、完成）：AI 閘道的思考預設開到最高（`high`）；輸出上限＝回答長度＋思考額度（預設 16384）；只回傳回答；還是被截斷就照實回報，後端當成失敗
- 設定：`config.yaml` 多 `reasoning`（不寫＝`auto`）與 `reasoning_budget_tokens`；`num_ctx` 至少比思考額度多 4096，範本改 32768；院內逾時 300 秒、後端 330 秒
- 程式：閘道 `gateway/reasoning.py`（新）、`app.py`、`config.py`、`llm_factory.py`；後端 `http-llm.provider.ts`；不改資料庫、不加路由、各項 AI 功能的程式不動
- 驗收：閘道自我測試第 [7] 段、`verify:iteration37` 三步、`verify:iteration37:api` 三步通過；迭代 13 端對端回歸通過；實驗室實測見「驗收現況」
- 院內：Q-07 第 9 題改回「用對方常駐的模型」，gpt-oss 也能用；院內換到含迭代 37 的 tag、`config.yaml` 照新範本填才生效

## 4.37 迭代 37：思考型模型（1201 新增，1201 完成）

> 來源：1201 以實驗室模型重寫隨版本帶入的跑馬燈草稿（4.15「1201 實驗室模型重寫」、《[AI 推論端點參考調查](../../../notes/ai-endpoint-reference-survey.md)》5.3）：同一個提示、回答上限 400，`gpt-oss:20b` 與 `gemma4:31b` 內容空白，`qwen3:30b-a3b` 只寫出推想過程，只有不思考的 `qwen2.5:72b-instruct` 寫得出兩行。當時的結論是「院內要嘛選不思考的模型，要嘛另排小迭代」，清冊 Q-07 第 9 題改成先問院內有沒有不思考的模型。**1201 使用者定：這是程式的錯，現在的模型多半會思考；排迭代修正，務必讓模型盡量完整思考。**

**為什麼會空白**：

| # | 1201 前 | 結果 |
|---|---|---|
| 1 | 後端各項 AI 功能的 `maxOutputTokens`（200～2000，原意是回答多長）由閘道原樣送成 Ollama 的 `num_predict` | 思考型模型的思考與回答**共用**這個上限：思考把額度用完，回答一個字都沒寫 |
| 2 | `config.yaml` 的 `reasoning: false` | gpt-oss 不理會（Ollama 的 gpt-oss 只認 `low`／`medium`／`high`，關不掉思考）；`qwen3` 關了思考，推想過程改寫進回答裡 |
| 3 | 閘道的回應一律寫 `finish_reason: stop` | 被截斷的空白或半截回答被當成成功：跑馬燈因為格式不對重生三次後失敗；衛教、護理紀錄草稿、SOP 問答會拿到空白或半截的草稿 |
| 4 | 後端送的 `reasoning_effort` | 閘道沒讀，送了等於沒送 |

**範圍**：

| # | 改什麼 | 37 |
|---|---|---|
| 1 | 思考程度 | `config.yaml` 的 `reasoning` 不寫＝`auto`：會思考的模型一律開到最高 `high`；也可寫 `high`、`medium`、`low`；`off`＝不開思考、不加額度，只在明知模型不思考時用。舊設定檔的 `true` 當 `auto`、`false` 當 `off`。後端這一次帶了 `reasoning_effort` 就照後端的 |
| 2 | 輸出上限 | 送給推論端點的上限＝後端要的回答長度＋**思考額度** `reasoning_budget_tokens`（預設 16384、最少 1024）。各項功能的 `maxOutputTokens` 意思不變（回答多長），不必替思考預留 |
| 3 | 不會思考的模型 | Ollama 的模型資訊（`/api/show`，唯讀）標明不會思考的，不送思考、上限不加額度，跟 1201 前一樣；查不到就當成會思考（照模型預設、加額度）。OpenAI 相容介面看不出來，一律加額度，思考程度只在 `reasoning` 明確寫了才送 |
| 4 | 上下文 | Ollama 的 `num_ctx` 要裝得下提示、思考與回答：至少比思考額度多 4096，不夠閘道回「設定有誤」、AI 總開關開不起來；沒填＝思考額度＋16384。兩份範本改 32768 |
| 5 | 回傳 | 只回傳回答。思考過程不回給後端、不寫進閘道紀錄檔，紀錄檔只記思考與回答的字數；回答前面的 `<think>` 只有開頭沒有結尾，當成被截斷 |
| 6 | 截斷 | 閘道照實回 `finish_reason: length`；後端遇到 `length` 或空白回答一律當成呼叫失敗（呼叫紀錄記失敗，訊息不帶模型的輸出），不交出半截的草稿 |
| 7 | 逾時 | 思考開到最高要時間：院內範本閘道 `timeout_seconds` 120 → 300、`.env` 的 `LLM_TIMEOUT_SECONDS` 150 → 330；實驗室範本 240 → 600、`.env.example` 建議後端 630 |
| 8 | 不收思考程度的模型 | Ollama 有些模型只收 `true`／`false`：送 `high` 被退回（HTTP 400）就改送 `true` 重送一次，並記住這個模型，之後直接送 `true` |

**做法（1201）**：

- 閘道：思考的判斷集中在新的 `services/ai-gateway/gateway/reasoning.py`（`plan_reasoning` 算思考程度與上限、`split_answer` 拿掉 `<think>` 並判斷截斷）；`config.py` 讀 `reasoning`、`reasoning_budget_tokens` 並檢查 `num_ctx`；`llm_factory.py` 把思考程度交給 `ChatOllama` 的 `reasoning`（思考另外收、不混進回答），OpenAI 相容介面另送 `reasoning_effort`；`app.py` 查模型資訊（快取 300 秒）、處理 400 重送、回報 `finish_reason`，`/health` 多回報 `reasoning`
- 後端：`apps/api/src/modules/llm/http-llm.provider.ts` 遇到 `finish_reason: length` 丟「模型輸出達長度上限，回答沒寫完」、內容空白丟「模型沒有產生回答」；各項 AI 功能與 `AiGatewayService` 的程式不動（失敗本來就會記呼叫紀錄、背景工作照原本的方式回報）
- 範本：`config.example.yaml`、`config.hospital.example.yaml`、`deploy/hospital.env.example`、`.env.example` 照第 4、7 列改，並寫明 gpt-oss 不要寫 `reasoning: off`
- 驗收腳本：閘道自我測試的假端點多兩個思考型模型（一個認得思考程度、一個只收 `true`／`false`），思考 300 個 token 才寫回答，照 1201 前的送法就回空白；`verify:iteration13:api` 的假端點補 `/api/show`、`num_ctx` 改 32768（《[實作規格書之一：驗收腳本異動](../../implementation-spec-script-changes.md)》第三十六次）

**代價與沒做的**：

- 思考開到最高比較慢；護理師按下去要等的功能（SOP 問答、衛教與護理紀錄草稿）最久等到閘道的逾時。實際多久看下面的實驗室實測，院內看推論主機
- `num_ctx` 32768 比 8192 多佔推論主機的記憶體；改這個值 Ollama 會重新載入模型。院內推論主機與那套 RAG 系統共用（Q-07），對方沒在用（1125），影響小
- 各項功能都沒有指定 `reasoning_effort`，一律照閘道的 `high`；要哪一項想快一點，之後在那一項的選項加，不必改閘道
- 呼叫紀錄（`ai_invocations`）沒有記思考用了多少，只在閘道紀錄檔記字數；不改資料表
- 思考額度用完還是可能被截斷（例如模型想太久）：照實記成失敗，紀錄檔寫「被截斷」，要調高 `reasoning_budget_tokens`（`num_ctx` 跟著調）

**排在哪裡**：沒有相依，做好進下一個 tag（與 32.2～36.1 同一個）。院內推論端點的位址與模型清單照舊等 Q-07 第 6、9 題；問到後 `config.yaml` 照新範本填，不必再挑不思考的模型。

**驗收現況（1201）**：閘道自我測試（`python -m gateway.selftest`）全部通過，第 [7] 段 20 項；`npm run verify:iteration37` 三步、`npm run verify:iteration37:api` 三步全部通過；回歸：`verify:iteration13`、`verify:iteration13:api`（Docker，建映像檔時跑自我測試）通過，後端建置通過。手動測試在《[迭代 37](../../../testing/iteration-37.md)》（`au1`～`au13`）。

實驗室實測（Ollama 0.30.10，經 SSH 轉送；改過的閘道在開發機上跑；跑馬燈的提示照 `marquee-draft.ts`、回答上限 200、溫度 0.5，就是正式的送法；合成提示，沒有病人資料）：

| 模型 | 1201 前的送法（`reasoning: off`、上限 200） | 迭代 37（`reasoning` 不寫） |
|---|---|---|
| `gpt-oss:20b` | 空白，現在照實回 `length` | **寫出兩行**，17.6 秒；思考 3979 字 |
| `gpt-oss:120b` | 空白，回 `length` | **寫出回答**，21.8 秒；思考 2918 字；這一次漏了「標題：」「內容：」 |
| `qwen3:30b-a3b` | 只寫推想過程、被截斷，回 `length` | **寫出回答**，26.0 秒；思考 2940 字；漏了「標題：」「內容：」 |
| `gemma4:31b` | 寫得出兩行（Ollama 這一版關得掉它的思考） | **寫出兩行**，27.9 秒；思考 1644 字 |
| `qwen2.5:72b-instruct`（不思考） | 寫得出兩行 | 寫得出兩行，8.9 秒；模型資訊標明不思考，上限照舊 200、不加額度 |

照後端跑馬燈的重生規則（格式不對或超過字數就把問題附進提示再生，最多 3 次）每個思考型模型各跑 3 輪：**12 輪都拿到合格的草稿**。`gpt-oss:20b`、`gemma4:31b` 都是第 1 次就合格（12～32 秒）；`gpt-oss:120b`、`qwen3:30b-a3b` 每輪第 1 次都漏「標題：」，第 2、3 次合格（一輪 26～56 秒）。漏格式是模型照不照指示的事，不是截斷；重生規則本來就收得住，這次不改提示。完整的回應與工具在私人 repo 的 `deploy/records/1201-iteration37-lab/`。

沒做的：院內推論主機上實測（位址與模型待 Q-07）；護理端畫面上的 `au12`、`au13`（後端遇到 `length` 與空白的處理由 `verify:iteration37:api` 驗，接實驗室的整條路走一次留給手動測試）。

---

[← 回實作規格書](../../implementation-spec.md)　[← 回進度首頁](../../../index.md)
