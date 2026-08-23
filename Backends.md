# Backend

git-ac 支援三個公開 backend：`aichat`、`codex`、`claude`。`aitext` 與 oMLX 不是 backend：前者是內部 wrapper，後者可作為 aichat 使用的 client／endpoint。

## 比較

|Backend|執行路徑|未設定 model 時|資料去向|預設呼叫上限|
|---|---|---|---|---|
|`aichat`|`git-ac → aitext → aichat`|aichat 預設 model|由 aichat client／endpoint 決定|未設定|
|`codex`|`git-ac → codex exec`|`gpt-5.6-luna`|OpenAI|12|
|`claude`|`git-ac → claude --print`|`haiku` alias|Claude Code 使用的服務|12|

Backend 失敗時指令中止，不自動改用其他 backend。這可避免在未經確認的情況下改變資料去向、model、成本或輸出品質。

## 選擇 backend

持久設定：

```sh
git ac config set backend aichat
git ac config set backend codex
git ac config set backend claude
```

單次覆寫：

```sh
git ac --backend aichat -p
git ac -c -p
git ac --claude -p
```

確認實際解析結果：

```sh
git ac config show
git ac config check
```

## aichat

### 適用情境

- 已透過 aichat 管理本機 oMLX 或其他 OpenAI-compatible endpoint。
- 使用 aichat 支援的雲端 provider。
- 希望 client、endpoint、model 與 provider 認證完全留在既有 aichat 設定中。

### 資料流

```text
git-ac
  └─ aitext
       └─ aichat
            └─ 使用者設定的 client／endpoint／model
```

git-ac 會把 prompt 經 stdin 傳給 `aitext`。`aitext` 再呼叫 aichat，移除模型輸出的 `<think>...</think>` 區段，保留 aichat exit code 並正規化結尾換行。

### 前置檢查

沒有 model override 時，git-ac 執行 `aichat --info` 取得預設 model；此時 `aitext` 不傳 `-m`。

有 model override 時，git-ac 執行 `aichat --list-models`，要求完整 ID 精確存在，然後呼叫：

```text
aitext -m <完整 model ID>
```

常用檢查：

```sh
aichat --info
aichat --list-models
git ac config get model aichat
git ac config check
```

### 資料去向

git-ac 不解析或修改 aichat YAML，也無法從 backend 名稱保證資料位於本機。若 aichat 預設 model 指向 oMLX，本次 diff 會送往該本機服務；若指向雲端 provider，資料就會送往該 provider。

執行 preview 或 commit 前，git-ac 會顯示：

```text
資料去向：由 aichat client／endpoint 設定決定。
```

使用者仍須用 aichat 設定與 `aichat --info` 確認實際 endpoint。

### Timeout 與失敗

每次 aichat 呼叫預設 timeout 為 120 秒，可用 `GIT_AC_MODEL_TIMEOUT` 調整。aichat exit code 非零、輸出為空或 timeout 都會中止，不會切換到 Codex 或 Claude。

## Codex

### 前置需求

依 [Codex CLI 官方文件](https://learn.chatgpt.com/docs/codex/cli) 安裝並完成登入：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex
```

設定：

```sh
git ac config set backend codex
git ac config check
```

未設定 model 時，git-ac 使用 `gpt-5.6-luna`。這是專案版本化的 fallback，不代表 Codex CLI 對所有帳戶的通用預設。實際帳戶是否能使用指定 model，由正式 CLI 呼叫判定。

單次改用其他 model：

```sh
git ac --backend codex --model gpt-5.6-terra -p
```

### 隔離方式

每次模型呼叫都在權限 `0700` 的臨時空 Git repository 內執行 `codex exec`，而不是在目標 repository 內執行。git-ac 以 stdin 傳入已建立的 prompt，並使用 private output file 讀取最後訊息。

目前呼叫會設定：

- strict config。
- ignore rules。
- ephemeral session。
- ignore user config。
- read-only sandbox。
- approval policy `never`。
- web search disabled。
- 停用 shell、multi-agent、apps、plugins、hooks、browser、computer use、image generation 等功能。

這些限制的目的，是讓 Codex 只回傳文字，不能讀寫目標 repository、執行工具、存取網路或延續 session。官方 CLI 的必要全域認證狀態仍由 Codex 提供。

### 資料與呼叫上限

執行前會顯示 staged diff 與 `--message` 參考資訊將傳送至 OpenAI。預設最多 12 次呼叫：

```sh
GIT_AC_CODEX_MAX_CALLS=16 git ac -c -p
```

若大型 diff 在 map 階段已知最低呼叫數超過上限，會在送出第一個 request 前中止。執行過程若因 reduce 額外增加呼叫，也會在下一次呼叫前受硬上限保護。

### 失敗分類

git-ac 不直接回顯 Codex stderr，而會將常見錯誤分類為：

- 指定模型需要更新版 Codex CLI。
- 指定模型不可用。
- 尚未登入或登入已失效。
- 用量或速率限制不足。
- 其他指定模型呼叫失敗。

失敗後不 fallback，並保留選定的 staged／`HEAD` snapshot。

## Claude

### 前置需求

依 [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart) 安裝並登入：

```sh
brew install --cask claude-code
claude
```

設定：

```sh
git ac config set backend claude
git ac config check
```

未設定 model 時使用 Claude Code 的 `haiku` alias。實際 alias 對應與帳戶存取權由 Claude Code 判定。

單次改用其他 model：

```sh
git ac --backend claude --model sonnet -p
```

### 隔離方式

每次呼叫都在權限 `0700` 的臨時空 Git repository 內執行 `claude --print`，並設定：

- text output。
- no session persistence。
- tools 為空。
- slash commands disabled。
- Chrome disabled。
- permission mode `dontAsk`。
- 一般 setting sources 為空。
- strict MCP config 與空 MCP 設定。
- auto memory disabled。
- prompt history disabled。

這些限制讓 Claude 只處理 stdin prompt 並輸出文字，不操作目標 repository 或呼叫工具。依 Claude Code 的設定模型，managed policy、認證等必要全域狀態仍可能載入；git-ac 不宣稱能覆蓋組織管理政策。

### 資料與呼叫上限

執行前會顯示 staged diff 與 `--message` 參考資訊將傳送至 Claude Code。預設最多 12 次呼叫：

```sh
GIT_AC_CLAUDE_MAX_CALLS=16 git ac --claude -p
```

呼叫上限的 preflight 與執行中保護方式和 Codex 相同。

### 失敗分類

常見錯誤會分類為：

- 指定模型不可用。
- 尚未登入或登入已失效。
- 用量或速率限制不足。
- 其他指定模型呼叫失敗。

原始 stderr 不會直接回顯；失敗後不 fallback。

## Model 選擇與發行品質

Codex 的 `gpt-5.6-luna` 與 Claude Code 的 `haiku` alias 是成本敏感的內建 fallback。這些值屬於 git-ac 的版本化產品決策，變更時必須同步更新測試、評測與文件。

帳戶方案、model availability、速率限制、額度與官方服務費用可能不同；git-ac 不宣稱固定單次成本。發行預設前，專案要求使用固定 ground-truth 案例評估：

- 繁體中文與 Conventional Commits 格式。
- 小型、混合型與大型 map-reduce diff。
- breaking change。
- 必要事實保留。
- 虛構內容門檻。
- staged snapshot 不變。

評測方式請見[架構與開發](Architecture-and-Development)。
