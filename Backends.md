# Backend

git-ac 支援四個公開 backend：`afm`、`aichat`、`codex`、`claude`。`aitext` 與 oMLX 不是 backend：前者是內部 wrapper，後者可作為 aichat 使用的 client／endpoint。

## 比較

|Backend|執行路徑|未設定 model 時|資料去向|預設呼叫上限|
|---|---|---|---|---|
|`afm`|`git-ac → fm respond`|只支援 `system`|本機 Apple Foundation Model|快速 2／完整 12|
|`aichat`|`git-ac → aitext → aichat`|aichat 預設 model|由 aichat client／endpoint 決定|快速 2／完整 12|
|`codex`|`git-ac → codex exec`|`gpt-5.6-luna`|OpenAI|快速 2／完整 12|
|`claude`|`git-ac → claude --print`|`haiku` alias|Claude Code 使用的服務|快速 2／完整 12|

快速／完整模式的總期限預設 120／300 秒，`-T` 可覆寫；涵蓋 preflight、整理、token 計數與生成，Git commit／hook 不計入。每次外部程序使用既有單次 timeout 與剩餘期限的較小值。`-n` 僅完整模式，CLI 優先於對應明確環境上限，再採預設 12；快速模式也尊重更嚴格的環境上限。

Backend 失敗時指令中止，不自動改用其他 backend。這可避免在未經確認的情況下改變資料去向、model、成本或輸出品質。

## 選擇 backend

持久設定：

```sh
git ac config set backend aichat
git ac config set backend afm
git ac config set backend codex
git ac config set backend claude
```

單次覆寫：

```sh
git ac --backend aichat -p
git ac --backend afm -p
git ac -c -p
git ac --claude -p
```

確認實際解析結果：

```sh
git ac config show
git ac config check
```

## Apple Foundation Models（AFM）

需要 macOS 27 的官方 `fm`、支援 Apple Intelligence 的 Mac、已同意 fm 授權，以及已啟用並下載完成的模型。這條路線不使用第三方同名 `afm` CLI、aichat、Python SDK 或 HTTP server。

```sh
git ac --backend afm config check
git ac --backend afm -p
git ac config set backend afm
```

Preflight 在自動 staging 前依序執行 `fm license --status`、`fm available --model system`，各限 10 秒；不產生模型回應。授權尚未同意或狀態不明時，顯示 `sudo fm license`，由使用者自行閱讀與同意，再重跑 check。模型停用、下載未完成或不支援的環境會顯示對應提示，不自動切換 backend。

每次獨立呼叫：

```text
fm respond --model system --no-stream --greedy
```

完整 UTF-8 prompt 經 stdin 傳入，不保存 transcript、不沿用 session、不啟用工具。`--model`、`GIT_AC_AFM_MODEL` 與 `[models].afm` 都只接受 `system`；省略時亦使用 `system`。資料不離開本機。

完整 prompt 以 `fm count-tokens --quiet` 確認不超過 3,000 tokens（計數每次限 10 秒），包括固定指令、使用者參考資訊及資料。這是保守輸入預算。規劃大型輸入時，同一份 prompt 分段寫入同一個計數程序的 stdin，保留跨段的 token 邊界。超出時，快速模式依來源選樣，完整模式依來源分塊，再重新計數。不可容納的標頭／參考資訊會明確中止。Final 預留 repair 錯誤說明的容量。估算模式不啟動 `fm`。

AFM 目前供明確選用；內建預設維持 aichat，直到固定 ground-truth 三輪品質驗收全部通過。系統更新可能更換模型，因此 `system` 並非固定權重版本。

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

每次 aichat 呼叫預設 timeout 為 120 秒，可用 `GIT_AC_MODEL_TIMEOUT` 調整。完整 prompt 預設 24,000 UTF-8 bytes，`GIT_AC_AICHAT_PROMPT_BYTES` 可設為 8,000–48,000。Exit code 非零、空輸出或 final／repair 逾時會中止；map／reduce 逾時先清理整組子程序，只拆該批一次再重試，子批次失敗即中止。此有限重試亦適用 AFM，不適用 Codex／Claude，且不切換 backend。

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

執行前會顯示 staged diff 與 `--message` 參考資訊將傳送至 OpenAI。快速模式預設最多 2 次生成；`-f` 完整模式預設最多 12 次，可用 `-n` 覆寫：

```sh
GIT_AC_CODEX_MAX_CALLS=16 git ac -c -f -p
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

執行前會顯示 staged diff 與 `--message` 參考資訊將傳送至 Claude Code。快速模式預設最多 2 次生成；`-f` 完整模式預設最多 12 次，可用 `-n` 覆寫：

```sh
GIT_AC_CLAUDE_MAX_CALLS=16 git ac --claude -f -p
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
