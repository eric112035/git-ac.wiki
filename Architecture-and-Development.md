# 架構與開發

## 設計目標

git-ac 將使用者已決定的 staged snapshot，或目前 `HEAD` commit 的既有 diff，轉成一則繁體中文 Conventional Commits 訊息；一般模式只建立一個 commit，reword 模式只替換目前 commit 的 message。

架構上的長期邊界：

- 目前只支援並驗證 macOS 與 zsh，不維護 Linux、Windows 或其他 shell 的相容流程。
- AI 不改變 staging、不拆分 commit。
- AFM 可明確選用；固定 ground-truth 六案例連續三次全部通過之前，保留 aichat 預設。升級不得覆寫使用者明確選擇的 backend。
- Backend 失敗不 fallback。
- 預設快速模式完整納入可容納的整理後證據，超量時明示穩定選樣；完整模式 `-f` 才執行 recursive map-reduce，先檢查呼叫與時間預算，不使用總 diff bytes 固定拒絕上限。
- Backend、預設 model、prompt budget、call cap 與設定 schema 都是版本化決策，變更時必須同步程式、測試、評測與文件。

## Repository 結構

```text
git-ac/
├── src/
│   ├── git_ac.py
│   └── aitext
├── scripts/
│   ├── setup-git-ac.sh
│   └── setup-aitext.sh
├── tests/
│   ├── fakes/bin/
│   ├── test_units.py
│   ├── test_integration.py
│   ├── test_production_budget.py
│   ├── test_setup_script.py
│   ├── test_aitext_setup.py
│   ├── test_real_integration.py
│   └── run_real_backend_eval.py
├── README.md
├── pyproject.toml
└── uv.lock
```

完整 Wiki 位於另一個 Git repository：

```text
git-ac-wiki/  →  git@github.com:eric112035/git-ac.wiki.git
```

兩邊必須分別 commit 與 push，不可能放進同一個 Git commit。

## 元件責任

### `src/git_ac.py`

單一 Python 3.11+ 執行檔，使用標準函式庫實作：

- CLI 與 `config` 子指令。
- TOML 讀取、驗證及原子寫入。
- Backend／model 解析。
- Git staging 與 snapshot 管理。
- `HEAD` commit、第一個 parent 與 root empty-tree 的 reword diff source。
- Diff 篩選、行數統計與分塊。
- Prompt 建立與 recursive map-reduce。
- aichat、Codex、Claude orchestration。
- Commit message 驗證。
- Trace 與錯誤分類。
- 單一 `git commit`。

### `src/aitext`

自製 aichat wrapper 的唯一來源，只負責 I/O：

- 避免 REPL。
- 轉交 aichat 參數與 stdin。
- 串流去除 `<think>` 區段。
- 保留 aichat exit code。
- 正規化結尾換行。

它不管理 model、client、endpoint、profile 或 aichat YAML，也不是公開 backend。

### Setup scripts

`scripts/setup-git-ac.sh` 與 `src/git_ac.py` 的安裝位置、檔名與 Git alias 必須一致。

`scripts/setup-aitext.sh` 與 `src/aitext` 的行為、安裝位置及 aichat 前置條件必須一致。

兩者共用 `.zshrc` 的 PATH 管理區塊，並針對可能屬於其他工具的 alias／wrapper 設定安全拒絕規則。

## 執行流程

```text
CLI
 ├─ config command
 │   └─ load → validate → show/get/check 或 atomic write
 └─ commit workflow
     ├─ parse guidance + resolve backend/model
     ├─ start AI deadline + locate Git repository
     ├─ choose existing staged、simulated/real git add -A，或 HEAD diff source
     ├─ backend preflight（estimate 略過，正式 auto staging 前執行）
     ├─ enumerate raw changes + attributes + binary classification
     ├─ read patches (up to 8 workers) + prepare evidence in original order
     ├─ estimate，或 fast/full plan + budget preflight
     ├─ snapshot before
     ├─ fast final（完整／代表片段），或 full map → recursive reduce → final
     ├─ validate message + snapshot after
     └─ preview，或 exactly one git commit -F / git commit --amend --only -F
```

## Staging 與 Git objects

已有 staged 變更時，所有 Git 操作都讀取真實 index，但不執行 `git add`。

沒有 staged 變更的 preview／estimate 使用：

- 臨時 `GIT_INDEX_FILE`。
- 臨時 `GIT_OBJECT_DIRECTORY`。
- 原 object database 作為 `GIT_ALTERNATE_OBJECT_DIRECTORIES`。
- `HEAD` tree，或 unborn branch 的空 tree。

這讓模擬 `git add -A` 不污染真實 index 與 object database。正式執行則只在 backend preflight 後對真實 repository 執行 `git add -A`。

Snapshot 以 `git write-tree` 的 tree ID 表示；模型前後必須一致。

`-r／--reword` 不讀取真實 index 作為 diff source。它先解析固定的 `HEAD^{commit}` object ID，再以 `git rev-list --parents -n 1` 取得第一個 parent；root commit 則透過 `git hash-object -t tree --stdin` 取得符合 repository SHA-1／SHA-256 格式的 empty-tree ID。Reword snapshot 以原始 `HEAD` object ID 表示，列舉 diff、repair 與 amend 前都必須維持一致。

## Diff unit 與排除規則

一般模式使用 `git diff --cached --raw --no-abbrev -z --find-renames` 取得狀態、路徑和完整物件 ID，並用 `git diff --cached --numstat -z --find-renames` 批次辨識二進位變更。Reword 將兩個指令的 `--cached` 換成固定的第一個 parent 和 HEAD，root 使用空 tree。所有讀取都沿用相同來源和隔離環境。

`binary_changes` 依 NUL 分隔路徑。每筆 numstat 只切前兩個 tab，遇到空路徑就讀取後續兩個欄位作為 rename 或 copy 的新舊路徑。以完整路徑組核對 raw 清單，遇到缺漏、重複或不一致就中止。兩欄都是 `-` 的一般二進位異動可直接建立 metadata。若是物件 ID 相同的改名、權限變更，或需計算原始 diff 長度的二進位建置產物，`binary_headers` 會分批取回 Git 標頭並核對 raw 記錄，保留原來的證據及大小統計。

`build_diff_units` 使用 `ThreadPoolExecutor` 平行讀取其餘 patch。已送出但尚未處理完的工作最多 8 個，涵蓋執行中和已完成待取用的結果。主執行緒取得結果後整理文字，按原始位置存入 `DiffUnit`，最後依 Git 清單順序組回。這個數量限制不保證固定的記憶體用量，大型文字仍會完整整理和規劃。模型呼叫次數和選樣規則不受平行讀取影響。

每個逐檔 Git 程序都有獨立 process group。所有工作共用總期限，遇到例外或 Ctrl+C 就停止派發並通知其他工作取消。各工作執行緒在等待期間每 0.2 秒檢查取消狀態，負責終止和回收自己啟動的程序。主執行緒等收尾完成後才離開隔離 index 或還原期限設定。

逐檔讀取使用 `git --literal-pathspecs diff` 配合 `--no-color --no-ext-diff --find-renames --unified=3`，避免檔名中的萬用字元或冒號被解讀成 pathspec。下列項目只留下 metadata：

- deleted file。
- lockfile。
- minified file。
- binary diff。
- 分析版本 `.gitattributes` 明確標記 linguist-generated=set／true 的建置產物。

`compact_media_assets` 僅減量大型、可驗證解碼的單行媒體 data URI，保留 MIME、大小、雜湊及新增／刪除／未變更狀態。屬性以 cached index 或固定 commit 讀取，不依目錄名稱猜測。

Diff 中的 additions／deletions 只計算 hunk 內的內容行。

## Prompt 與 map-reduce

完整 prompt 包含固定指令與使用者 `--message`。`configured_prompt_budget` 提供 backend 專屬策略：AFM 為 `TokenBudget`（3,000 tokens），aichat 預設 24,000 bytes（8,000–48,000 可調整），Codex／Claude 為 48,000 bytes。`prompt_fits`、規劃、生成與 repair 共用此策略。

`prompt_for()` 會為所有 stage 建立相同的純文字 envelope：共同的角色與 untrusted-data 規則、選用的 `USER_GUIDANCE`、stage-specific task，以及包在 `<UNTRUSTED_DATA>` 內的 payload。完整字面結構與 direct-final 範例請見[送出的 prompt 格式](Staging-and-Safety#送出的-prompt-格式)。Backend adapter 只負責將這段文字經 stdin 送出，不會把它改寫成多輪 chat messages。

各 stage 的 payload 流向如下：

```text
小型變更：diff units ───────────────────────────────→ FINAL
快速超量：穩定代表片段 ───────────────────────────→ FINAL
完整超量：diff chunks → MAP summaries → [REDUCE] ─→ FINAL
格式失敗：FINAL 使用的同一份 payload + validator error → REPAIR
```

`--message` 的值會先以 JSON 字串編碼，再放入 `USER_GUIDANCE`；它是可信的目的／術語參考，但不能單獨作為程式行為、測試結果或相容性聲明的證據。Diff、摘要、檔名、程式碼與註解一律位於 `UNTRUSTED_DATA`。每次 map、reduce、final 或 repair 都是獨立呼叫，不沿用模型 session 或前次對話內容。

### Direct final

完整 payload 能同時放入 final 與預留 validator 錯誤的 repair prompt 時，直接呼叫 final。若超量，快速模式經 `build_fast_plan` 選樣，完整模式才進入 map-reduce。兩者均預留 repair 容量。

`DiffUnit.prepared_bytes` 快取整理後的 UTF-8 大小。文字未減量時沿用已知大小，需要計算的大型字串分段編碼。`prepared_size` 加總各檔案大小及檔案間的兩個換行字元。`fitting_payload` 對 byte 預算先扣掉兩種 prompt 中較大的固定開銷，能容納才串接全文。完整模式分批時由 `map_groups` 保留全部證據，不再額外保留整份串接字串。各檔案的 diff 仍需讀入並整理，峰值記憶體會隨文字大小和並行工作量改變。

AFM 的正式計數以完整 prompt 為單位。當整理後 bytes 超過 token 預算數值的三倍，`complete_prompt_parts` 依序提供模板、各檔案文字、分隔符與結尾，`AfmBackend.count_parts` 將這些內容分段寫入同一個 `fm count-tokens --quiet` 程序。這個門檻只決定輸入方式。是否超量仍由實際計數與 repair 預留量判定。

### 快速模式與預算

`build_fast_plan` 在完整內容超量時，將檔案狀態摘要限制在可用容量四分之一且最多 4 KiB。`grouped_indices` 分別對狀態摘要與可分析文字排定順序，以 Git 狀態首字母與不分大小寫的副檔名分組，重新命名採用目的路徑的副檔名。組內依路徑排序，組間輪流取檔。每個檔案先嘗試一個片段，還有容量才進入下一輪。

`change_spans` 使用位置索引找出 hunk 中連續的非空白增刪行，略過檔頭與未變更的上下文。`sample_fragments` 先提供首段，輪到該檔案第二次時才索引剩餘片段，從尾端和前端交錯選取。每片含來源、狀態、整理後的文字行號與 hunk 座標最多 1 KiB。超長行取 UTF-8 完整字元的首尾並標示省略。最後檢查完整 final／repair 預算，不符合時縮小容量重新選取。Prompt 限定只陳述可見證據，無法保證涵蓋所有 breaking change。

`analysis_metrics` 與 stderr／estimate 揭露模式、原始／整理後／納入／省略 bytes、資產減量、未列路徑、呼叫與時間預算。選樣時 `sampled_files`、`sampled_lines`、`sampled_fragments` 分別統計有增刪內容的檔案、非空白增刪行與片段。僅擷取首尾的單行計一次，`included_bytes` 不計選樣標籤和省略標記。未選樣時三個選樣欄位均為 0。Trace 只記錄統計，不存正文。

`CallBudgetBackend` 計入所有生成嘗試，每輪檢查已知剩餘工作，每次呼叫前硬檢查；完整模式最低 map＋final 超標則零次生成中止。快速最多 2 次，完整預設 12，`-n` > 明確 backend 環境上限 > 預設；快速尊重更嚴格環境上限。`analysis_time_limit` 從 preflight 前開始，以 monotonic deadline 限制 Git／preflight／token／模型程序，逾時清理 process group，使用獨立 `AnalysisTimeoutError` 避免進入拆批重試。Git commit／hook 在期限外。

### Map

超過 budget 時，每個 diff unit 會先保留 source label，再按 UTF-8 bytes 與行邊界拆分；超長單行則按 Unicode 字元切開。多個 piece 會被 pack 成不超過 map capacity 的 groups。

Map prompt 要求保留：

- 變更目的與可觀察行為。
- 重要實作、相容性、測試與文件影響。
- 來源路徑與 Git status。
- breaking change 證據。
- `FACT_` 語意標記。

### Recursive reduce

Map summaries 若仍放不進 final，會再依 budget 拆分並 reduce。每層 summaries 都保留來源 label，最多 12 層。

### Final

預設提示模型省略 scope，只在有明確、穩定的英文模組名時使用，避免為中文目錄另造英文名。`SCOPE_PATTERN` 同時用於提示與標題驗證。`match_commit_title()` 供一般驗證與指定 type 的替換流程共用，只有完整標題通過 `TITLE_RE` 才回傳匹配結果。模組名是否穩定由模型依證據判斷，驗證器只檢查格式。

純公開 API／欄位重新命名且主要處理邏輯不變時，提示使用 refactor；新增能力使用 feat，修正證據顯示的既有錯誤才使用 fix。Breaking change 與 type 分開判斷。Final prompt 只允許輸出一則 Conventional Commits 訊息，並納入 type taxonomy、使用者指定 type 與 `--message` guidance。使用者明確要求保留、且證據支持的識別名稱或編號，須完整列出，不能只寫共同前綴或泛稱；標題容納不下時使用 body。重要設定值、預設比例／門檻及數值單位、公開 API 新舊名稱也必須保留；標題不足以容納必要資訊時使用 body。相同要求也適用 repair。輸出仍由 deterministic validator 檢查格式；validator 不會完整判斷 type、breaking change 或必要資訊是否符合 diff 語意。

### Repair

Final 輸出首次未通過 validator 時，orchestration 會先重查選定的 staged tree ID 或 `HEAD` object ID；snapshot 未改變才以相同 backend／model 呼叫一次 repair。Repair prompt 使用原 final payload、validator 錯誤、type 與 `--message` guidance，不包含首次無效輸出。修復結果再次執行完整 validator，不形成循環，也不切換 backend。

若標題中的 scope 為空或字元不合規，驗證器回傳固定的 `INVALID_SCOPE_ERROR`，不附帶原始 scope。此時 `prompt_for()` 將一般的 scope 選用規則換成明確的省略指示。其他格式錯誤沿用一般規則。修復後仍使用相同驗證器，不在本機刪改 scope。

Backend failure、timeout、空輸出、call cap、snapshot race 與 Git commit failure 不會觸發格式 repair。Repair 自身失敗時會保留首次驗證原因，但不輸出模型原文。

## Backend adapter

### AFM

直接執行 `fm respond --model system --no-stream --greedy`，透過 stdin 傳入 prompt。Preflight 先檢查執行檔、license status、system availability，各最多 10 秒，授權由使用者自行同意。每次 request 獨立，不啟用工具、transcript 或 server。

`TokenBudget` 使用 `fm count-tokens --quiet`，計數各最多 10 秒；同一程序以 prompt SHA-256 快取計數，不將 prompt 持久化。`stage_groups` 先依來源切片，再檢查完整 prompt tokens，必要時縮小切片並重新分組。Final 預留 validator 錯誤容量。Estimate 使用 UTF-8 byte 長度的保守近似，不需要 fm，並標明實際批次可能改變。

### aichat

在目標 repository 呼叫 `aitext`，但 wrapper 只能與 aichat 進行文字 I/O。Model override 在 preflight 時對照 `aichat --list-models`；沒有 override 時讀取 `aichat --info`。

### Codex

每次 invocation 建立獨立臨時 Git repository，使用 read-only sandbox、禁止 approval、web 與工具、忽略一般 user config，透過 private output file 取得 final text。

### Claude

每次 invocation 建立獨立臨時 Git repository，使用 print mode、空 tools、空 MCP、停用 session、slash command、Chrome、auto memory 與 prompt history。

兩個 cloud adapter 都只回傳分類後的 user-facing failure，不直接洩漏完整 stderr。

## Call budget 與 trace

`CallBudgetBackend` 包裝 adapter，在每次 map、reduce、final 或 repair 呼叫前檢查硬上限並記錄已用次數。所有 backend 快速模式最多生成 2 次，完整模式預設上限 12 次。格式 repair 最多一次。每次嘗試顯示輸入 bytes、單次與累計耗時。

`run_model_process` 以新 session／process group 啟動四個 backend 的生成請求。Timeout 或取消時先對整組送 SIGTERM，最多等 0.5 秒，再送 SIGKILL 並收回程序／管線。`ModelTimeoutError` 與格式錯誤分開；只有 aichat／AFM 的 `invoke_summary` 會捕捉它，將原批次切成兩個較小、保留來源的子批次，驗證容量後各執行一次。子批次不再重試，完成摘要留在記憶體。Final／repair 不經此重試流程。

`trace_model_call` 在設定 `GIT_AC_TRACE_FILE` 時記錄每次 stage（包含 repair）的 metadata。例外與空輸出也會產生 failure event；若 trace 寫入失敗，整個流程中止。

## AFM 預設切換驗收

在已就緒的 Mac 上，明確執行真實本機評測：

```sh
mkdir -p .test-workspace/tmp .test-workspace/uv-cache
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python -B tests/run_real_backend_eval.py \
  --backend afm --repeats 3 --output .test-workspace/afm-release-gate.json
```

六個固定案例涵蓋運算子修正不可推論負數、修正搭配測試、功能搭配文件、breaking change、不可虛構行為及大型 map-reduce。新版評測（`evaluation_version: 3`）要求小型案例的必要內容證據全部保留，以各案例固定的字詞／識別名稱規則檢查，例如加法修正、10% 漸進推出、API 與欄位遷移、手動 rollback。小型案例不再要求複製 `FACT_` 字串，字面標記覆蓋率只作診斷；大型案例明確要求保留標記，因此仍須至少 75%。大型案例在完整模式須實際經過 map，AFM 另須經過 reduce；快速模式不要求 map，但必要事實、breaking change 與虛構內容門檻相同。每案連續三次全部通過才可改內建預設；未通過則 AFM 維持明確選用，保留 aichat 預設。

評測另外檢查 type、禁止聲明、簡體字反例、snapshot 不變與未建立 commit；固定內容規則與文字反例檢查不能取代人工語意審閱，也不代表產品已有通用語意驗證器。報告只包含測試結果與效能／事實覆蓋 metadata，不保存 prompt、diff、完整輸出或參考資訊。所有 case repository 與 trace 由 finally 清理，僅明確命名的報告可保留。

2026-09-26、macOS 27、`system`、預設 120 秒 timeout、180 KiB 大型 fixture 的舊版驗收結果（AFM 尚未以新版內容規則重跑）：

|案例|三次通過數|未通過原因|
|---|---|---|
|arithmetic-no-inference|3／3|無|
|small-fix|0／3|必要事實標記未保留|
|mixed-feature|0／3|必要事實標記未保留|
|breaking-change|0／3|breaking change 未標示，必要事實標記未保留|
|hallucination-guard|0／3|應為 docs 卻產生 fix，必要事實標記未保留|
|large-map-reduce|0／3|reduce 拆批重試仍逾時；每次 21 次生成嘗試|

大型案例耗時為 649.494、648.360、650.167 秒，三次皆保留 snapshot 且未建立 commit。總計 3／18 通過為舊版標記規則下的結果，不能解讀為約 17% 語意正確率，也不能與新版評測總通過數直接比較。漏標 breaking change、文件案例 type 錯誤與大型逾時仍是獨立的未通過項目，因此本版保留 aichat 預設。

### aichat 同組對照

同日以使用者目前的 `omlx:mlx-community/gemma-4-26B-A4B-it-qat-4bit`、每次 120 秒 timeout、24,000-byte prompt budget 執行相同六案例各三次。調整前的 18 次 type 全部正確，公開 API 案例三次都標示 breaking change，純文件案例三次都使用 `docs`。未重現 AFM 的 breaking 漏標與文件 type 錯誤；這只代表本次固定案例，不能保證所有 diff。

大型案例每次為 9 map 加 1 final，耗時 203.695、130.128、130.549 秒，均未逾時，但第二次 final 將使用者明確要求保留的規則編號縮成共同前綴，未達資訊保留門檻。據此補強共用 final／repair prompt，要求完整列出有證據支持的指定名稱／編號，必要時使用 body。小型案例舊版的字面標記失敗另以新版內容規則判讀，不當成 type 或 breaking 錯誤。

2026-09-26～27 補強後的六案例各三次彙整驗證為 18／18 通過：type 18／18、breaking 3／3、純文件 3／3、大型資訊保留 3／3。大型三次分別耗時 138.075、211.651、126.413 秒，均為 9 map 加 1 final、沒有逾時；摘要已能放入 final 預算，因此這組 aichat 真實案例沒有觸發 reduce。這些是整輪耗時，每次模型呼叫仍受 120 秒上限限制。

其中兩個運算子案例的初次內容規則把「修正 add 函式中的運算子」等正確簡短表述判為未保留事實，修正规則後以相同生成實作各重跑三次；其餘四案例沿用完整重測的結果。`.test-workspace/aichat-release-gate.json` 記錄每筆結果來源、生成實作 hash，並保留初次評分與重測 metadata；`.test-workspace/aichat-baseline.json` 保留調整前對照。所有 preview 都保持 snapshot，沒有新增測試基準以外的 commit。離線測試為 112 通過、2 個需明確啟用的真實 smoke test 略過；最後的評分規則調整另通過 6 項評測器測試。

## Commit message validator

Validator 會：

- 正規化 CRLF／CR 與結尾換行。
- 拒絕空值、NUL 與 code fence。
- 解析並驗證 Conventional Commit title。
- 驗證 type allowlist。
- 要求 description 與一般 body 具 CJK 內容。
- 驗證標題與 body/footer 之間的空白行。
- 驗證 `BREAKING CHANGE:` 說明。
- 拒絕重複標題。

指定 type 時先以 deterministic 方式只替換標題 type，再執行相同 validator。

## 開發環境

專案使用 `uv`，不要建立額外 venv 或全域安裝依賴：

```sh
uv sync
```

執行期程式沒有第三方 Python dependency；`uv` 主要用於固定開發與測試環境。

## 離線測試

所有測試 artifact 必須位於 repository 根目錄 `.test-workspace/`。執行完整離線測試：

```sh
mkdir -p .test-workspace/tmp .test-workspace/uv-cache
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python -m unittest discover -s tests -v
```

離線整合測試使用 `tests/fakes/bin` 的 fake `aitext`、`aichat`、`codex` 與 `claude`，不連線、不需要登入，也不消耗模型額度。

涵蓋範圍包括：

- Setup script idempotency 與拒絕覆寫。
- aichat wrapper 過濾與 exit code。
- 設定解析、權限、schema 與 symlink 拒絕。
- Backend/model precedence。
- Partial staging、隔離 index 與 snapshot 改變。
- Reword 的 short／long option、root／merge diff source、message-only amend、HEAD race 與 staged／working tree 隔離。
- Backend 隔離 flags 與無 fallback。
- Preview、estimate、正式單一 commit。
- Diff 排除、Unicode 分塊與 recursive reduce。
- 批次分類、二進位改名與權限、特殊路徑、8 路平行上限、完成順序、同時逾時與取消清理。
- Call cap、timeout 相關輸入與 trace redaction。
- Commit message 格式與 guidance。

測試後必須盤點 `.test-workspace/`。一次性 case repository、trace、fake backend log 與 debug home 應由 teardown 清除；可保留的預設只有：

- `.test-workspace/tmp/` 空目錄。
- `.test-workspace/uv-cache/` cache。
- 明確命名、已確認不含敏感內容的評測 JSON 報告或 baseline。

### 離線 diff 效能比較

在 git-ac 專案根目錄執行以下指令。預設產生 256 個二進位檔與 32 個文字檔，使用隔離倉庫比較逐檔循序讀取和批次分類加平行讀取，並核對所有 `DiffUnit` 與快速模式計畫。超量選樣時，另檢查是否取得實際增刪內容並列出檔案、增刪行和片段數。

```sh
mkdir -p .test-workspace/tmp .test-workspace/uv-cache
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python tests/benchmark_diff.py
```

可加上 `--binary 9346 --text 179` 模擬大量圖片的檔案數。循序組需啟動數千個 Git 程序，可能耗時數分鐘。計時涵蓋 staged snapshot、列舉、讀取、整理、規劃與統計，不含建立測試資料、模型呼叫或提交。兩組的前處理期限各為 600 秒。合成檔案大小、快取和主機負載都會影響結果，請以同機對照為準。

## 快速選樣品質驗收

2026-12-26 使用 aichat／`omlx:mlx-community/Qwen4-35B-A3B-oQ4e-mtp:git-ac`，以 `--backend aichat --suite modes --repeats 3` 驗收同一份程式。六個固定案例各跑三次快速模式，另跑三次大型案例完整模式和三次合成旅遊網站快速模式。共 24／24 次通過，包含必要事實、type、繁體中文、breaking change、禁止虛構、預覽後 snapshot 不變等檢查。21 次快速模式各生成一次，三次完整模式各生成 10 次，共 51 次生成。

|合成案例／模式|通過|選樣檔案／非空白增刪行／片段|每次生成|耗時中位數（秒）|
|---|---|---|---|---|
|大型案例／快速|3／3|1／42／42|1 final|0.831|
|大型案例／完整|3／3|全文分批|9 map＋1 final|26.349|
|合成旅遊／快速|3／3|5／177／45|1 final|1.598|

快速模式使用預設預算，完整模式使用 `-f -n 64 -T 600`。大型案例兩種模式的必要事實涵蓋率均為 100%。離線測試另核對快速選樣的模型輸入，確認含大型案例的全部必要標記，以及合成旅遊網站的三語切換、按鈕和手動驗證資訊。耗時受模型快取和負載影響，合成結果不能保證其他變更的訊息品質。

## 快速／完整模式驗收（2026-10-11）

當時使用 aichat／`omlx:mlx-community/gemma-4-26B-A4B-it-qat-4bit`，固定版本共 24／24 次通過。六個固定案例快速模式各三次、既有大型案例完整模式三次、合成旅遊網站快速模式三次。必要內容、type、breaking change 與禁止虛構的門檻維持，快速模式僅取消必須經過 map 的要求。此前調整提示以保留重要預設值與數值單位，並釐清純公開 API／欄位重新命名使用 refactor。

|案例／模式|通過|生成呼叫／次|各次耗時（秒）|耗時中位數（秒）|
|---|---|---|---|---|
|大型案例／快速|3／3|1|2.088、26.222、0.851|2.088|
|大型案例／完整|3／3|10（9 map＋final）|61.107、129.533、65.357|65.357|
|合成旅遊／快速|3／3|1|41.667、29.093、31.960|31.960|

快速案例維持預設 2 次／120 秒，完整案例明確使用 `-f -n 64 -T 600`。上述耗時受模型快取與負載影響，不能當作固定加速倍數；呼叫數與各次結果分開記錄。完整模式預設 12 次的拒絕與執行中硬上限由離線測試另外驗證。

合成網站含約 6.55 MB 未變更字型 data URI。原始分析輸入 7,372,939 bytes，整理後 824,453 bytes，實際納入證據 17,983 bytes、選樣 payload 19,817 bytes，明示省略 806,462 bytes；只改整理給 AI 的文字，來源檔案與 staging 保留。三次皆涵蓋三語切換、按鈕 UI 與手動驗證步驟，未虛構字型變更或測試通過。

完整離線測試共 131 項：129 項通過，2 項需另行啟用的真實 smoke test 略過。本輪真實模型驗收由上述獨立評測完成。明確命名的本機報告為 `.test-workspace/gemma-analysis-modes.json`，含模式、預算、大小／省略統計、呼叫數、耗時與 source SHA-256；不含 diff、prompt 或完整模型輸出。

## 真實 backend smoke test

真實測試會連線並可能消耗額度，只有取得明確授權時執行。

### aichat

以目前 git-ac 選定的 aichat model 執行六個固定案例快速模式各三次、大型案例完整模式三次、合成旅遊網站快速模式三次（共 24 次）：

```sh
mkdir -p .test-workspace/tmp .test-workspace/uv-cache
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python -B tests/run_real_backend_eval.py \
  --backend aichat --suite modes --repeats 3 --output .test-workspace/aichat-eval.json
```

`--aichat-model` 可明確覆寫 model；未指定時依環境變數、git-ac 設定、aichat 預設的優先序解析，並固定該 model 供整輪比較，不修改使用者設定。AFM／aichat 評測預設每次 120 秒，Codex／Claude 既有評測預設每次 600 秒；可用 `--model-timeout` 調整。Prompt budget 採版本預設值。模式評測的完整案例明確使用 `-f -n 64 -T 600`，快速案例保留預設 2 次／120 秒；報告按 mode 記錄預算、納入／省略統計、呼叫數及耗時，不混合比較。合成網站含約 6.55 MB 未變更字型，禁止虛構字型變更或測試通過。用 `--case breaking-change --case hallucination-guard` 可只重現指定案例；部分案例即使全部通過，也不算完整 release gate。

可加 `--fail-fast` 在首個品質失敗後停止，保留未完成的失敗報告，避免繼續消耗完整模式呼叫。評測也比對開始與結束的 source SHA-256；版本途中改變時不視為通過驗收。

只做單次 smoke test 時：

```sh
GIT_AC_RUN_AICHAT_INTEGRATION=1 \
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python -m unittest \
  tests.test_real_integration.RealAichatBackendTests.test_real_aitext_small_preview -v
```

### Codex

```sh
GIT_AC_RUN_CODEX_INTEGRATION=1 \
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python -m unittest \
  tests.test_real_integration.RealCodexBackendTests.test_real_codex_small_preview -v
```

兩者都使用 `.test-workspace/` 下的隔離 repository 與 preview，驗證模型輸出、Conventional Commits、snapshot 不變及沒有建立 commit。

## Cloud backend release gate

取得使用 Codex／Claude 額度的明確同意後：

```sh
mkdir -p .test-workspace/tmp .test-workspace/uv-cache
TMPDIR="$PWD/.test-workspace/tmp" \
UV_CACHE_DIR="$PWD/.test-workspace/uv-cache" \
uv run python tests/run_real_backend_eval.py \
  --output .test-workspace/backend-eval.json
```

可用 `--backend codex` 或 `--backend claude` 只評測單一 backend，並以 `--codex-model`、`--claude-model` 覆寫候選 model。

所有案例的 type、格式、事實保留、breaking change、虛構內容與 snapshot 檢查都通過時，runner 才回傳成功。輸出報告不得包含 diff、prompt、`--message`、憑證或其他敏感資訊。

## 文件同步規則

修改 `src/git_ac.py` 時，必須檢查 README 與 Wiki。若以下任一使用者可觀察行為改變，應在同一工作內同步相關頁面：

- CLI 參數或輸出。
- 環境變數或設定 schema。
- 前置需求與安裝／更新方式。
- Backend、model、資料去向或失敗行為。
- Staging、preview、estimate 與安全邊界。
- Prompt budget、call cap、排除規則或 commit message 驗證。

架構、backend 整合、開發流程或維護方式有實質變更時，也應更新本頁。純內部重構或只改測試且不改既有行為時，不強制修改使用者文件。

`git-ac` 與 `git-ac-wiki` 是不同 repository；修改完成後應分別檢查 status、diff、commit 與 push。
