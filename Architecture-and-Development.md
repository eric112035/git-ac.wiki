# 架構與開發

## 設計目標

git-ac 將使用者已決定的 staged snapshot，或目前 `HEAD` commit 的既有 diff，轉成一則繁體中文 Conventional Commits 訊息；一般模式只建立一個 commit，reword 模式只替換目前 commit 的 message。

架構上的長期邊界：

- 目前只支援並驗證 macOS 與 zsh，不維護 Linux、Windows 或其他 shell 的相容流程。
- AI 不改變 staging、不拆分 commit。
- aichat-first 是預設，但可明確選擇官方 Codex CLI 或 Claude Code CLI。
- Backend 失敗不 fallback。
- 大型 diff 透過分塊與 recursive map-reduce 處理，不使用總 diff bytes 的固定拒絕上限。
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
     ├─ locate Git repository
     ├─ choose existing staged、simulated/real git add -A，或 HEAD diff source
     ├─ enumerate changes + build safe diff units
     ├─ estimate，或 backend preflight
     ├─ snapshot before
     ├─ direct final 或 map → recursive reduce → final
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

一般模式的檔案列表以 `git diff --cached --name-status -z --find-renames` 取得；reword 模式改用 `git diff --name-status -z --find-renames <base-tree> <head-commit>`。兩者都使用 NUL delimiter 以安全處理空白、換行或其他特殊路徑。

未排除內容使用相同 diff source 加上 `--no-color --no-ext-diff --find-renames --unified=3` 取得。下列項目只留下 metadata：

- deleted file。
- lockfile。
- minified file。
- binary diff。

Diff 中的 additions／deletions 只計算 hunk 內的內容行。

## Prompt 與 map-reduce

每個 prompt 上限為 48,000 UTF-8 bytes，包含固定指令與使用者 `--message`。

`prompt_for()` 會為所有 stage 建立相同的純文字 envelope：共同的角色與 untrusted-data 規則、選用的 `USER_GUIDANCE`、stage-specific task，以及包在 `<UNTRUSTED_DATA>` 內的 payload。完整字面結構與 direct-final 範例請見[送出的 prompt 格式](Staging-and-Safety#送出的-prompt-格式)。Backend adapter 只負責將這段文字經 stdin 送出，不會把它改寫成多輪 chat messages。

各 stage 的 payload 流向如下：

```text
小型變更：diff units ───────────────────────────────→ FINAL
大型變更：diff chunks → MAP summaries → [REDUCE] ─→ FINAL
格式失敗：FINAL 使用的同一份 payload + validator error → REPAIR
```

`--message` 的值會先以 JSON 字串編碼，再放入 `USER_GUIDANCE`；它是可信的目的／術語參考，但不能單獨作為程式行為、測試結果或相容性聲明的證據。Diff、摘要、檔名、程式碼與註解一律位於 `UNTRUSTED_DATA`。每次 map、reduce、final 或 repair 都是獨立呼叫，不沿用模型 session 或前次對話內容。

### Direct final

完整 payload 能同時放入 final 與預留 validator 錯誤的 repair prompt 時，只呼叫一次 final。若只放得進 final，仍會先進入 map-reduce，確保必要時可在相同 48,000-byte budget 內 repair。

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

Final prompt 只允許輸出一則 Conventional Commits 訊息，並納入 type taxonomy、使用者指定 type 與 `--message` guidance。輸出仍由 deterministic validator 檢查，不只依賴 prompt。

### Repair

Final 輸出首次未通過 validator 時，orchestration 會先重查選定的 staged tree ID 或 `HEAD` object ID；snapshot 未改變才以相同 backend／model 呼叫一次 repair。Repair prompt 使用原 final payload、validator 錯誤、type 與 `--message` guidance，不包含首次無效輸出。修復結果再次執行完整 validator，不形成循環，也不切換 backend。

Backend failure、timeout、空輸出、call cap、snapshot race 與 Git commit failure 不會觸發格式 repair。Repair 自身失敗時會保留首次驗證原因，但不輸出模型原文。

## Backend adapter

### aichat

在目標 repository 呼叫 `aitext`，但 wrapper 只能與 aichat 進行文字 I/O。Model override 在 preflight 時對照 `aichat --list-models`；沒有 override 時讀取 `aichat --info`。

### Codex

每次 invocation 建立獨立臨時 Git repository，使用 read-only sandbox、禁止 approval、web 與工具、忽略一般 user config，透過 private output file 取得 final text。

### Claude

每次 invocation 建立獨立臨時 Git repository，使用 print mode、空 tools、空 MCP、停用 session、slash command、Chrome、auto memory 與 prompt history。

兩個 cloud adapter 都只回傳分類後的 user-facing failure，不直接洩漏完整 stderr。

## Call budget 與 trace

`CallBudgetBackend` 包裝 adapter，在每次 map、reduce、final 或 repair 呼叫前檢查硬上限並記錄已用次數。Codex／Claude 預設 12，aichat 為無上限；格式 repair 無論 backend 均最多一次。

`trace_model_call` 在設定 `GIT_AC_TRACE_FILE` 時記錄每次 stage（包含 repair）的 metadata。例外與空輸出也會產生 failure event；若 trace 寫入失敗，整個流程中止。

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
- Call cap、timeout 相關輸入與 trace redaction。
- Commit message 格式與 guidance。

測試後必須盤點 `.test-workspace/`。一次性 case repository、trace、fake backend log 與 debug home 應由 teardown 清除；可保留的預設只有：

- `.test-workspace/tmp/` 空目錄。
- `.test-workspace/uv-cache/` cache。
- 明確命名、已確認不含敏感內容的評測 JSON 報告或 baseline。

## 真實 backend smoke test

真實測試會連線並可能消耗額度，只有取得明確授權時執行。

### aichat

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
