# CLI 參考

## 指令總覽

```text
git ac [--backend aichat|codex|claude] [--model MODEL]
       [-c | --claude]
       [-t [TYPE]] [-m MESSAGE]
       [-r|--reword]
       [-p] [-e|--estimate]

git ac config show
git ac config check
git ac config get backend
git ac config get model BACKEND
git ac config set backend BACKEND
git ac config set model BACKEND MODEL
git ac config unset backend
git ac config unset model BACKEND
```

執行 `git ac -h` 可查看目前安裝版本的 help。

## 產生 commit message

### `--backend BACKEND`

只覆寫本次執行的 backend。值只能是：

- `aichat`
- `codex`
- `claude`

```sh
git ac --backend aichat -p
git ac --backend codex -p
git ac --backend claude -p
```

### `-c`

相容捷徑，等同 `--backend codex`：

```sh
git ac -c -p
```

### `--claude`

等同 `--backend claude`：

```sh
git ac --claude -p
```

`--backend`、`-c` 與 `--claude` 位於同一互斥群組，不能同時指定。

### `--model MODEL`

只覆寫本次所選 backend 的 model：

```sh
git ac --backend codex --model gpt-5.6-terra -p
git ac --backend claude --model sonnet -p
git ac --backend aichat --model provider:model-id -p
```

Model ID：

- 不得為空。
- 不得超過 512 個字元。
- 不得以 `-` 開頭。
- 不得包含空白或控制字元。

aichat model override 必須完整符合 `aichat --list-models` 中的一個 ID。

### `-t TYPE`、`--type TYPE`

指定 commit type：

```sh
git ac -p -t fix
git ac -p --type feat
```

可用 type：

|Type|選擇原則|
|---|---|
|`feat`|新增或擴充功能|
|`fix`|修正錯誤行為|
|`docs`|只有文件變更|
|`style`|只有格式或空白，不代表 UI 樣式功能|
|`refactor`|不改外部行為的結構調整|
|`perf`|改善效能|
|`test`|只有測試變更|
|`build`|建置、依賴或封裝|
|`ci`|CI/CD 設定|
|`chore`|無法歸入其他類型的一般維護|
|`revert`|回復既有變更|

若指定 type，prompt 會將它設為硬性規則。若模型仍回傳其他有效 type，git-ac 會只替換標題的 type，保留 scope、`!`、description、body 與 footer，再重新執行完整驗證。

沒有指定 type 時，模型會依整個 commit 的主要目的判斷；配套測試或文件不應主導 type，breaking change 與 type 分開判斷。

### `-t`、`--type` 不帶值

省略值時會從 `/dev/tty` 顯示 type 選單：

```sh
git ac -t -p
```

可輸入選單編號或 type 名稱。若目前沒有可用 TTY，指令會安全中止並列出可直接指定的 type；例如在 script 或 CI 中應使用：

```sh
git ac -t docs -p
```

### `-m MESSAGE`、`--message MESSAGE`

提供模型一次參考資訊：

```sh
git ac -p -m "修正登入逾時，對應 issue #123"
```

規則：

- 每次執行只能指定一次。
- 去除前後空白後不得為空。
- 最多 4,096 UTF-8 bytes。
- 適合描述目的、術語、issue 編號或設計理由。
- 程式行為、測試結果與相容性聲明仍須由 diff 支持。
- 會加入 map、reduce 與 final prompt，因此也計入 48,000-byte prompt budget。
- 不保存於設定檔或 trace；錯誤訊息中的 retry command 也不回顯原文。

它不是完整 commit message，也不會繞過輸出驗證。

### `-r`、`--reword`

從目前 `HEAD` commit 的 diff 重新產生完整訊息：

```sh
git ac -r
git ac --reword
git ac -r -t fix
git ac -r -m "補充原 commit 的設計理由或 issue #123"
```

`-r` 與 `--reword` 完全等價。Reword 模式：

- 固定分析目前 `HEAD`，不分析或提交目前 staged、unstaged、untracked 內容。
- 一般 commit 相對第一個 parent；root commit 相對空 tree；merge commit 相對第一個 parent。
- 不把舊 commit message 送給模型；要保留的目的、footer、sign-off 或 issue reference 必須透過 `-m` 提供。
- 沿用 backend、model、type、map-reduce、validator、repair 與 call cap。
- 通過驗證後執行 `git commit --amend --only -F <private-temporary-file>`，保留原 tree、parents、author、真實 index 與 working tree。
- 照常執行 commit hooks 與簽章設定，不使用 `--no-verify`。

Reword 會建立新的 commit object、更新 committer metadata 並改變 commit hash。若舊 commit 已推送，後續同步可能需要協調並改寫遠端歷史；git-ac 不會自動 push。

可先 preview 或 estimate：

```sh
git ac -r -p
git ac -r -e
```

沒有 `HEAD`、目前 `HEAD` 是沒有 diff 的 empty commit，或分析期間 `HEAD` 被其他程序移動時，指令會在改寫前中止。

### `-p`

Preview 模式：呼叫 backend、產生並驗證 commit message，將結果輸出到 stdout，但不建立 commit。首次格式驗證失敗時，會以相同 backend／model 自動 repair 一次。

```sh
git ac -p
```

若執行前沒有 staged 內容，`-p` 使用隔離 index 模擬 `git add -A`，不改變真實 index。

搭配 `-r／--reword` 時，`-p` 改為預覽目前 `HEAD` diff 產生的新訊息，不使用隔離 index，也不改變 `HEAD`。

### `-e`、`--estimate`

Estimate 模式：

- 不呼叫模型。
- 不要求選定 backend CLI 已安裝。
- 不 commit。
- 不改變真實 index。
- 顯示分析與排除的檔案、文字行數、payload 大小、map chunk 數、最低呼叫數、條件式 repair、backend 上限與規模建議。

```sh
git ac -e
git ac --estimate --backend claude --model sonnet -t feat \
  -m "這次要統一 backend 設定介面"
```

`-e` 可搭配 backend、model、type 與 message，但不可與 `-p` 同時使用。

搭配 `-r／--reword` 時，estimate 的來源固定為目前 `HEAD` diff，不分析目前 index 或 working tree。

Estimate 的最低呼叫數是根據目前 diff 與 prompt budget 計算的 map chunks 加 final；若後續摘要仍過大而需要 reduce，實際呼叫數可能增加。最低呼叫數不包含首次格式驗證失敗時才會執行的一次 repair；repair 仍受選定 backend 的 call cap 限制。

## 設定指令

`config` 指令可在 Git repository 外執行，設定檔位置為：

```text
~/Library/Application Support/git-ac/config.toml
```

### `git ac config show`

顯示設定檔位置、有效 backend、model、解析來源與資料去向：

```sh
git ac config show
```

aichat 沒有 model override 時，會嘗試查詢 `aichat --info`；若無法讀取，輸出 `<尚未設定或無法讀取>`，但 `show` 本身仍完成。

### `git ac config check`

```sh
git ac config check
```

不呼叫模型，只檢查目前選定 backend 的可離線條件：

- aichat：`aitext`、aichat、有效預設 model，或 override 是否存在於 `aichat --list-models`。
- Codex：`codex` CLI 是否存在，以及 model ID 格式。
- Claude：`claude` CLI 是否存在，以及 model ID 格式。

Codex／Claude 的登入有效性、帳戶 model 存取權、額度與服務狀態只有正式呼叫時能由官方 CLI 判定。

### `git ac config get backend`

只輸出有效 backend 值，適合 shell script：

```sh
backend="$(git ac config get backend)"
```

輸出已套用環境變數、TOML 與內建 fallback 的解析優先序。

### `git ac config get model BACKEND`

```sh
git ac config get model aichat
git ac config get model codex
git ac config get model claude
```

只輸出指定 backend 的有效 model。aichat 沒有 override 時會查詢 `aichat --info`。

### `git ac config set backend BACKEND`

```sh
git ac config set backend codex
git ac config set backend claude
git ac config set backend aichat
```

更新使用者層級 `default_backend`，並顯示新的有效設定。

### `git ac config set model BACKEND MODEL`

```sh
git ac config set model aichat omlx:model-id
git ac config set model codex gpt-5.6-terra
git ac config set model claude sonnet
```

對 aichat 設值時會立即用 `aichat --list-models` 驗證完整 ID。Codex 與 Claude 只驗證 ID 格式；實際可用性由正式模型呼叫判定。

### `git ac config unset backend`

移除 TOML 內的 backend override：

```sh
git ac config unset backend
```

若沒有更高優先序的 `GIT_AC_BACKEND`，會恢復內建預設 `aichat`。

### `git ac config unset model BACKEND`

```sh
git ac config unset model aichat
git ac config unset model codex
git ac config unset model claude
```

只移除指定 backend 的 TOML model override；環境變數仍可提供更高優先序的值。

## Commit message 格式

基本格式：

```text
<type>[optional scope][!]: <繁體中文描述>
```

可包含 body 與 footer：

```text
feat(config)!: 新增多 backend 設定介面

統一 CLI、環境變數與 TOML 的解析流程。

BREAKING CHANGE: 移除舊版單一 model 設定欄位
Refs: #123
```

驗證規則：

- type 必須位於允許清單。
- scope 若存在，只能使用小寫英數字開頭，後續可含小寫英數字、`.`、`_`、`/`、`-`。
- description 必須是非空文字且包含 CJK 字元；設計目標為繁體中文。
- type 與技術性 scope 可保留英文。
- body 若存在，標題後必須有一個空白行，且一般 prose 必須包含 CJK 字元。
- `BREAKING CHANGE:` footer 必須有包含 CJK 字元的說明。
- 支援 `Refs:`、`Closes:`、`Fixes:`、`Relates-to:` 等 footer。
- 拒絕空訊息、NUL、code fence、重複標題、無效格式或未允許 type。

模型輸出首次不符合規則時，git-ac 會把同一份 diff／彙整證據與 validator 錯誤交給相同 backend／model，重新產生一次；不會提供首次無效輸出，也不會切換 backend。repair 結果仍須通過完整 validator，否則不建立或改寫 commit，並保留選定的 staged／`HEAD` snapshot。只有使用者明確指定 type 時，才允許在 validator 前以 deterministic 方式進行前述 type 替換。

## Exit code 與輸出

- 成功回傳 `0`。
- 預期錯誤回傳 `1`，stderr 以 `git ac:` 開頭。
- argparse 的語法錯誤依其標準行為回傳非零值。
- 非 `config` 錯誤會附上可重試指令；model 與 `--message` 會以 placeholder 隱藏，互動選擇的 type 也不回顯，直接指定的 type 則會保留。

正式 commit 或 reword 成功時輸出 `git commit` 的摘要；preview 將 commit message 輸出到 stdout，進度、分析來源、資料去向、repair 狀態與實際模型呼叫次數寫到 stderr。
