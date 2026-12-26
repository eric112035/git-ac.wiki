# CLI 參考

## 指令總覽

```text
git ac [--backend afm|aichat|codex|claude] [--model MODEL]
       [-c | --claude]
       [-t [TYPE]] [-m MESSAGE]
       [-r|--reword]
       [-p] [-e|--estimate]
       [-f|--full] [-n|--max-calls CALLS] [-T|--max-time SECONDS]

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

## 快速與完整模式

`git ac` 預設快速模式，`-p`、`-e` 與 `-r` 也沿用快速模式；不需要額外參數。

```sh
git ac
git ac -p
git ac -f
git ac -f -e
git ac -f -n 24 -T 600
```

|參數|用途|
|---|---|
|`-f`、`--full`|完整可分析文字經 map-reduce；預設 12 次生成、300 秒|
|`-n CALLS`、`--max-calls CALLS`|僅完整模式，正整數；CLI > 既有對應 backend 明確上限環境變數 > 預設 12|
|`-T SECONDS`、`--max-time SECONDS`|兩種模式皆可用，正整數總秒數；快速預設 120、完整預設 300|

快速模式最多 final＋必要時一次 repair，共 2 次生成，並尊重既有更嚴格的 backend 環境上限。內容同時放得進 final／repair 才完整納入，否則選取代表片段；不跑 map-reduce、不自動切換模式或 backend。完整模式最低呼叫數超過上限時，在任何生成前中止；失敗、拆批重試、reduce、final、repair 都計入上限。估算最低值不含未知 reduce、重試與 repair。

總期限涵蓋 backend preflight、資料整理、token 計數與生成；所有外部程序受既有單次 timeout 與剩餘期限的較小值限制。到期清理程序，不再重試。Git commit／hook 不計入 AI 期限。錯誤重試指令保留這三個新參數；不新增持久設定欄位。

輸入整理、選樣取捨與省略統計見 [Staging 與安全邊界](Staging-and-Safety#大型-diff)。

## 產生 commit message

### `--backend BACKEND`

只覆寫本次執行的 backend。值只能是：

- `afm`（只支援本機 `system` model）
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
|`refactor`|重整結構或重新命名，主要處理邏輯不變|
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
- 會加入 map、reduce、final 與 repair prompt，計入所選 backend 的完整輸入預算：AFM 3,000 tokens、aichat 預設 24,000 bytes、Codex／Claude 48,000 bytes。
- 明確要求保留且由證據支持的名稱或編號，生成提示會要求完整列出；標題放不下時使用 body。這是模型的生成要求，格式驗證器不保證完整語意，重要變更仍可先用 `-p` 檢視。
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
- 沿用 backend、model、type、快速／完整模式、validator、repair、呼叫與時間預算。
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
- 顯示模式、原始／整理後／實際納入大小、各檔案處理原因、選樣與省略量、呼叫／總時間預算、完整模式 map 批次與最低呼叫數。
- 快速模式超量選樣時，另列代表片段涵蓋的檔案數、非空白增刪行數與片段數。未列路徑數只針對檔案狀態摘要。AFM 估算時須待正式 token 計數才能確認選樣結果。

```sh
git ac -e
git ac --estimate --backend claude --model sonnet -t feat \
  -m "這次要統一 backend 設定介面"
```

`-e` 可搭配 `-f`、`-n`（須加 `-f`）、`-T`、backend、model、type 與 message，但不可與 `-p` 同時使用。

搭配 `-r／--reword` 時，estimate 的來源固定為目前 `HEAD` diff，不分析目前 index 或 working tree。

完整模式 Estimate 的最低呼叫數是根據整理後 diff 與 prompt budget 計算的 map chunks 加 final；快速模式為一次 final；若後續摘要仍過大而需要 reduce，實際呼叫數可能增加。最低呼叫數不包含首次格式驗證失敗時才會執行的一次 repair；repair 仍受選定 backend 的 call cap 限制。

AFM 使用保守 byte 估算，不需要 fm、授權或模型；實際 token 檢查可能調整批次數，因此顯示值不是精確最低值。aichat／AFM 的逾時拆批重試也會增加呼叫數。輸出另顯示完整 prompt 容量、單次 timeout 與總期限。

若參考資訊本身超過保守 byte 估算容量，仍顯示檔案與 payload 規模，但批次／呼叫數標記為需正式 token 計數才能判定，不會僅因估算而拒絕有效請求。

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

- AFM：`fm`、`fm license --status`、`fm available --model system`；各檢查最多 10 秒，不生成回應。
- aichat：`aitext`、aichat、有效預設 model，或 override 是否存在於 `aichat --list-models`。
- Codex：`codex` CLI 是否存在，以及 model ID 格式。
- Claude：`claude` CLI 是否存在，以及 model ID 格式。

Codex／Claude 的登入有效性、帳戶 model 存取權、額度與服務狀態只有正式呼叫時能由官方 CLI 判定。

可用 `git ac --backend afm config check` 覆寫本次檢查的 backend，或加 `--model system`；這些 CLI 旗標放在 `config check` 前，不改動持久設定。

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

生成時預設省略 scope，例如 `feat: 新增首頁互動預覽`。若變更對應明確、穩定的英文模組名，可使用 `fix(api): 修正登入逾時` 這類標題。中文目錄名可直接寫在描述裡，無須翻譯成英文 scope。

可包含 body 與 footer：

```text
feat(config)!: 新增多 backend 設定介面

統一 CLI、環境變數與 TOML 的解析流程。

BREAKING CHANGE: 移除舊版單一 model 設定欄位
Refs: #123
```

驗證規則：

- type 必須位於允許清單。
- scope 若存在，必須以 `a-z` 或 `0-9` 開頭，後續可含小寫英數字、`.`、`_`、`/`、`-`。括號不能留空。
- description 必須是非空文字且包含 CJK 字元；設計目標為繁體中文。
- body 若存在，標題後必須有一個空白行，且一般 prose 必須包含 CJK 字元。
- `BREAKING CHANGE:` footer 必須有包含 CJK 字元的說明。
- 支援 `Refs:`、`Closes:`、`Fixes:`、`Relates-to:` 等 footer。
- 拒絕空訊息、NUL、code fence、重複標題、無效格式或未允許 type。

模型輸出首次不符合規則時，git-ac 會把同一份 diff／彙整證據與 validator 錯誤交給相同 backend／model，重新產生一次。若 scope 為空或含不允許的字元，會明確要求省略 scope 和括號，把範圍寫入描述。指定 `-t` 時也適用。git-ac 不會提供首次無效輸出，也不會切換 backend。

repair 結果仍須通過完整 validator，否則不建立或改寫 commit，並保留選定的 staged／`HEAD` snapshot。只有使用者明確指定 type 時，才允許在 validator 前以 deterministic 方式進行前述 type 替換。

## Exit code 與輸出

- 成功回傳 `0`。
- 預期錯誤回傳 `1`，stderr 的錯誤行以 `git ac:` 開頭，前面可能已有進度訊息。
- 使用 Ctrl+C 取消分析時回傳 `130`，並清理正在執行的分析子程序。
- argparse 的語法錯誤依其標準行為回傳非零值。
- 非 `config` 錯誤會附上可重試指令；model 與 `--message` 會以 placeholder 隱藏，互動選擇的 type 也不回顯，直接指定的 type 則會保留。

正式 commit 或 reword 成功後，stdout 顯示 Git 摘要的前 12 行。超過上限時會顯示省略行數，可執行 `git show --summary --oneline HEAD` 查看檔案異動摘要。預覽的 stdout 只有 commit message。估算的 stdout 保留分析報告。

各模式的即時進度都寫到 stderr。依實際流程顯示 backend 檢查、staging、檔案分類、讀取與整理、預算規劃及生成。讀取階段顯示完成數與總數，約每秒更新一次。完成後顯示等待 diff 和整理文字的耗時，最後彙整各階段及總分析時間。納入與排除清單各列前 10 筆，超出時顯示省略數，排除清單另列各原因總數。

達到總期限時會指出當時的階段、已知進度、耗時及模型呼叫次數。重試建議保留原選項，將 `-T` 提高至原期限的兩倍或 300 秒，取較大者。此建議不會自動執行。
