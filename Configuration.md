# 設定

git-ac 提供使用者層級 TOML、環境變數與單次 CLI 覆寫。它不修改 aichat YAML，也不支援 repository-level git-ac 設定。

## 設定檔位置

```text
~/Library/Application Support/git-ac/config.toml
```

最小內容：

```toml
version = 1
default_backend = "aichat"
```

含各 backend model override 的範例：

```toml
version = 1
default_backend = "aichat"

[models]
afm = "system"
aichat = "omlx:mlx-community/gemma-4-26B-A4B-it-qat-4bit:git-ac"
codex = "gpt-5.6-terra"
claude = "sonnet"
```

所有 model 欄位都是選填。若 `default_backend` 省略，內建預設為 `aichat`。

## Schema 與檔案安全

允許的 top-level 欄位只有：

- `version`
- `default_backend`
- `models`

目前 `version` 必須是整數 `1`。`default_backend` 只能是 `afm`、`aichat`、`codex` 或 `claude`；`models` table 也只能含這四個 key。AFM model 只接受 `system`。新增 AFM 不改寫既有使用者選擇。

設定檔安全規則：

- 必須是一般檔案，不能是 symlink。
- 權限必須正好是 `0600`。
- 拒絕未知欄位、未知 schema version、無效 backend 與無效 model ID。
- `config set`／`unset` 會以暫存檔、`fsync` 與原子 replace 寫入，最後確保權限為 `0600`。
- 父目錄建立時使用 `0700`。
- 不保存 endpoint、憑證、token 或其他祕密。

不要直接在設定檔加入未列出的欄位；程式會拒絕讀取整份設定。

## 解析優先序

### Backend

1. CLI `--backend`、`-c`、`--claude`
2. `GIT_AC_BACKEND`
3. TOML `default_backend`
4. 內建 `aichat`

### Model

1. CLI `--model`
2. 所選 backend 對應的 `GIT_AC_<BACKEND>_MODEL`
3. TOML `[models].<backend>`
4. Backend fallback

Backend fallback：

|Backend|Fallback|
|---|---|
|`afm`|`system`，只使用本機模型|
|`aichat`|不傳 `-m`，沿用 aichat 自己的預設 model|
|`codex`|`gpt-5.6-luna`|
|`claude`|`haiku` alias|

舊環境變數 `DEFAULT_GIT_AC_LOCAL_MODEL` 仍是 aichat model 的低優先序相容 fallback；其優先序低於 `GIT_AC_AICHAT_MODEL`，但高於 TOML。

## 支援的環境變數

|環境變數|用途|預設／限制|
|---|---|---|
|`GIT_AC_BACKEND`|選擇 `afm`、`aichat`、`codex` 或 `claude`|未設定時依 TOML／內建值|
|`GIT_AC_AFM_MODEL`|覆寫 AFM model|只接受 `system`|
|`GIT_AC_AICHAT_PROMPT_BYTES`|aichat 每個完整 prompt 的容量|整數 8,000–48,000，預設 `24000`|
|`GIT_AC_AICHAT_MODEL`|覆寫 aichat model|必須存在於 `aichat --list-models`|
|`GIT_AC_CODEX_MODEL`|覆寫 Codex model|Model ID 最多 512 字元|
|`GIT_AC_CLAUDE_MODEL`|覆寫 Claude model|Model ID 最多 512 字元|
|`DEFAULT_GIT_AC_LOCAL_MODEL`|舊版 aichat model 相容 fallback|僅在未設定 `GIT_AC_AICHAT_MODEL` 時使用|
|`GIT_AC_CODEX_MAX_CALLS`|Codex 單次指令最大模型呼叫數|正整數，預設 `12`|
|`GIT_AC_CLAUDE_MAX_CALLS`|Claude 單次指令最大模型呼叫數|正整數，預設 `12`|
|`GIT_AC_MODEL_TIMEOUT`|每一次 backend 呼叫的 timeout 秒數|正整數，預設 `120`|
|`GIT_AC_TRACE_FILE`|寫入 JSONL 模型呼叫 trace|新檔以 `0600` 建立|
|`GIT_AC_TRACE_CASE`|附加到 trace event 的案例名稱|預設空字串|

四種 backend 快速模式最多 2 次生成、總時間 120 秒；`-f` 完整模式預設 12 次生成、300 秒。完整模式 `-n` > 對應 backend 明確環境上限 > 預設 12；快速模式也尊重更嚴格的環境上限。`-T` 覆寫兩種模式總期限，從 preflight 前開始，Git commit／hook 不計入。不新增 TOML 欄位。AFM 完整 prompt 上限為 3,000 tokens；aichat 預設 24,000 bytes；Codex／Claude 為 48,000 bytes。完整模式最多 12 層 reduce。外部程序 timeout 為既有單次值與剩餘總時間的較小值。

範例：

```sh
GIT_AC_BACKEND=codex \
GIT_AC_CODEX_MODEL=gpt-5.6-terra \
GIT_AC_CODEX_MAX_CALLS=16 \
GIT_AC_MODEL_TIMEOUT=180 \
git ac -p
```

環境變數只影響該程序與子程序；若要持久設定，優先使用 `git ac config set`。

## 常用設定操作

```sh
git ac config show
git ac config check

git ac config get backend
git ac config get model afm
git ac config get model aichat
git ac config get model codex
git ac config get model claude

git ac config set backend codex
git ac config set model codex gpt-5.6-terra

git ac config unset model codex
git ac config unset backend
```

`config show` 顯示來源與資料去向，適合人工檢查；`config get` 只輸出單一有效值，適合 shell script。

`git ac --backend afm config check` 只檢查本次指定的 AFM，覆蓋環境變數及設定檔中的 backend，不改動持久設定；`--model` 也可用於 check。AFM check 只檢查授權及模型可用性，不生成回應。

## aichat 設定的責任邊界

git-ac 不修改 aichat 的 `config.yaml`。以下項目都由 aichat 自己管理：

- client 與 provider。
- endpoint。
- 認證與憑證。
- top-level 預設 model。
- model metadata、`max_tokens`、temperature 與 request patch。

沒有 git-ac model override 時：

```text
git-ac → aitext → aichat 預設 model → aichat 設定的 client
```

此時 `aitext` 不傳 `-m`。有 override 時：

```text
git-ac → aitext -m <完整 aichat model ID> → aichat 設定的 client
```

使用：

```sh
aichat --info
aichat --list-models
git ac config check
```

確認有效 model 與資料去向。

## Trace

開啟 trace：

```sh
GIT_AC_TRACE_FILE="$PWD/git-ac-trace.jsonl" \
GIT_AC_TRACE_CASE="preview-small" \
git ac -p
```

每次 map、reduce 或 final 呼叫會追加一筆 JSON event，欄位包含：

- UTC timestamp。
- case。
- backend 與 model。
- stage。
- prompt bytes 與 output bytes。
- 輸出內出現的唯一 `FACT_` 標記。
- elapsed seconds。
- success 與 error type。

Trace 不包含：

- prompt 原文。
- diff 原文。
- `--message` 原文。
- 完整模型輸出。
- 憑證。

若 trace 無法寫入，git-ac 會中止，避免產生不完整的驗收紀錄。新檔以 `0600` 建立；若路徑已存在，使用前仍應自行確認其類型、權限與保存位置。評測 trace 可能包含檔案規模、model 與案例 metadata，不應提交含敏感資訊的紀錄。

## 驗證目前有效設定

```sh
git ac config show
git ac config check
```

範例輸出概念：

```text
設定檔：/Users/example/Library/Application Support/git-ac/config.toml
backend：aichat（built-in）
model：omlx:...（aichat default）
資料去向：由 aichat client／endpoint 設定決定
```

來源標籤可能是 `CLI`、環境變數名稱、`config.toml`、`built-in` 或 `aichat default`。
