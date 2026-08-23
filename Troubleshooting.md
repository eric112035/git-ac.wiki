# 疑難排解

先執行這組低風險檢查：

```sh
git status --short
git diff --cached
git ac config show
git ac config check
git ac -e
```

`config check` 不呼叫模型，`-e` 也不呼叫模型或改變真實 index。不要在公開 issue、log 或 trace 貼出憑證、私有 diff 或敏感 `--message`。

## `git: 'ac' is not a git command`

檢查安裝與 PATH：

```sh
./scripts/setup-git-ac.sh check
source ~/.zshrc
command -v git-ac
git config --global --get alias.ac
git ac -h
```

預期：

- `command -v git-ac` 指向 `$HOME/bin/git-ac`。
- `alias.ac` 是 `!git-ac`。

如果目前 shell 尚未載入 `$HOME/bin`，執行 `source ~/.zshrc` 或重新開啟 zsh。

## 安裝拒絕覆寫 `alias.ac`

錯誤代表全域 `alias.ac` 已存在且不是 `!git-ac`。先查看內容：

```sh
git config --global --get alias.ac
```

確認既有 alias 的用途後，自行更名或移除，再重跑安裝。git-ac 不會靜默覆寫可能屬於其他工具的 alias。

## `~/.zshrc` 管理區塊不完整或重複

檢查：

```sh
grep -n 'git-ac setup' ~/.zshrc
```

應各有一行開始與結束標記：

```text
# >>> git-ac setup >>>
# <<< git-ac setup <<<
```

備份 `~/.zshrc` 後，人工修正重複或缺一側的區塊，再重新執行 setup script。不要在未確認其他 shell 設定的情況下整份覆寫檔案。

## `找不到 aitext`

只有 aichat backend 需要 `aitext`：

```sh
aichat --version
./scripts/setup-aitext.sh install
source ~/.zshrc
./scripts/setup-aitext.sh check
```

若你想使用 Codex 或 Claude，可改為：

```sh
git ac config set backend codex
# 或
git ac config set backend claude
```

git-ac 不會因 `aitext` 缺少而自動切換 backend。

## `aitext` 已存在且內容不同

`setup-aitext.sh install` 不會覆寫內容不同的 `$HOME/bin/aitext`。先確認檔案來源並備份。若它確實是舊版 git-ac wrapper，可在確認後執行：

```sh
./scripts/setup-aitext.sh update
./scripts/setup-aitext.sh check
```

`update` 會覆寫已存在的一般檔案，因此只應在確認 ownership 後使用。Symlink 或非一般檔案會被拒絕。

## `aichat 尚未設定預設 model`

```sh
aichat --info
aichat --list-models
```

在 aichat 設定 top-level 預設 model，或給 git-ac 一個完整 override：

```sh
git ac config set model aichat provider:model-id
git ac config check
```

git-ac 不修改 aichat YAML。Model ID 必須精確出現在 `aichat --list-models`。

## `aichat 尚未設定 model`

目前 override 不在 aichat model 清單。檢查是否拼錯完整 ID、aichat 設定是否載入預期檔案，以及 provider/client 是否已定義：

```sh
aichat --list-models
git ac config show
```

若要回到 aichat 預設 model：

```sh
git ac config unset model aichat
git ac config check
```

## 找不到 `codex` 或 `claude`

確認 CLI：

```sh
codex --version
claude --version
```

Codex 安裝方式見 [Codex CLI 官方文件](https://learn.chatgpt.com/docs/codex/cli)；Claude 見 [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart)。安裝後重新載入 PATH，再執行：

```sh
git ac config check
```

## Cloud backend 顯示 model 不可用

先確認 model 字串與目前解析來源：

```sh
git ac config show
git ac config get model codex
git ac config get model claude
```

可能來源依序是 CLI、環境變數、TOML、內建 fallback。測試單次 override：

```sh
git ac --backend codex --model <available-model> -p
git ac --backend claude --model <available-model> -p
```

若錯誤指出 Codex CLI 版本過舊，依官方文件更新 CLI。Model availability 與帳戶權限由官方 CLI／服務判定，`config check` 無法事前保證。

## 尚未登入、登入失效或額度不足

直接啟動對應官方 CLI，依介面重新登入或檢查帳戶狀態：

```sh
codex
claude
```

git-ac 不管理官方 CLI 認證，也不會 fallback 到其他服務。

## 模型呼叫逾時

每一次 backend 呼叫預設 120 秒。先確認本機服務或網路狀態，再按需求提高：

```sh
GIT_AC_MODEL_TIMEOUT=240 git ac -p
```

值必須是正整數秒數。大型 diff 的每個 map、reduce、final 呼叫都各自套用 timeout；提高 timeout 會增加單次等待時間，不會提高 call cap。

對本機 aichat／oMLX，另應確認 endpoint 正常、model 已載入及 aichat 自身能回應：

```sh
aichat --info
aichat "回覆 OK"
```

第二個指令會實際呼叫 aichat 目前設定的 model，可能連線並產生用量；只在已確認資料去向後執行。

## 預估呼叫數超過上限

先檢查：

```sh
git ac -e
```

優先縮小 staged 範圍，使單一 commit 保持聚焦。確認資料、成本與摘要品質後，才明確提高 cloud backend cap：

```sh
GIT_AC_CODEX_MAX_CALLS=20 git ac -c -p
GIT_AC_CLAUDE_MAX_CALLS=20 git ac --claude -p
```

值必須是正整數。若 estimate 的最低呼叫數已超過 cap，git-ac 尚未送出任何 request 就會中止。

## `-t` 沒有可用 TTY

不帶值的 `-t` 需要 `/dev/tty` 顯示選單。在 script、pipe、CI 或其他無 TTY 環境直接指定 type：

```sh
git ac -t docs -p
```

## `-m/--message` 錯誤

- 只能指定一次。
- 去除前後空白後不能為空。
- 最多 4,096 UTF-8 bytes。

精簡成目的、術語、issue 或必要理由，不要貼入整份需求或 diff。

## 設定檔權限不是 `0600`

確認路徑：

```sh
git ac config show
```

若檔案確實是你的 git-ac 設定檔，可修正：

```sh
chmod 600 "$HOME/Library/Application Support/git-ac/config.toml"
```

如果設定檔是 symlink、目錄或其他非一般檔案，git-ac 會拒絕使用；請先人工確認其來源，不要直接覆寫。

## 設定檔包含未知欄位或 version 錯誤

目前 schema version 必須是 `1`，允許欄位只有 `version`、`default_backend`、`models`。參考[設定](Configuration)備份並修正檔案。git-ac 故意拒絕未知欄位，避免拼字錯誤被靜默忽略。

## 模型輸出格式無效

常見原因：

- 模型加入前言或 code fence。
- 標題不符合 Conventional Commits。
- description／body 沒有繁體中文內容。
- 使用不允許的 type。
- body 前缺少空白行。
- `BREAKING CHANGE:` 沒有中文說明。

git-ac 會在首次格式驗證失敗時，以相同 backend／model 和原始證據自動 repair 一次；不會把首次無效輸出交回模型或切換服務。repair 後仍失敗時，先 preview，必要時指定 type 與精簡參考資訊：

```sh
git ac -p -t fix -m "修正登入逾時"
```

仍失敗時可改用該 backend 內更合適的 model，但 git-ac 不會自動切換。第二次驗證失敗、repair 呼叫失敗或 call cap 不足都不會建立 commit，staged 內容會保留。Timeout、連線失敗與空輸出不屬於格式問題，因此不會觸發 repair。

## Staged snapshot 在模型處理期間改變

表示另一個程序或使用者在模型呼叫期間改了 index。檢查：

```sh
git status --short
git diff --cached
```

確認 staging 符合預期後重新 preview／執行。不要在 `git ac` 運作期間同時執行 `git add`、`git reset` 或其他會修改 index 的工具。

## Reword 找不到可分析的 `HEAD`

`git ac -r／--reword` 需要目前已有一個包含 diff 的 commit：

- 尚未建立第一個 commit 時，會回報沒有可 reword 的 `HEAD`。
- `HEAD` 是 empty commit、相對第一個 parent 沒有 diff 時，會回報沒有可分析的 diff。

先確認：

```sh
git log -1 --oneline
git show --stat HEAD
```

Reword 不會改為分析 working tree，也不會自動 stage 內容。

## Reword 分析期間 `HEAD` 已改變

表示模型處理期間另一個程序、rebase、merge 或使用者移動了 `HEAD`。git-ac 會中止，不會用舊 diff 改寫新的 `HEAD`。檢查目前狀態後重新執行：

```sh
git status
git log -2 --oneline
git show --stat HEAD
git ac -r -p
```

## Reword 沒有納入 staged／working tree 內容

這是預期的安全邊界。`-r／--reword` 固定分析目前 commit 的 tree 相對第一個 parent，只替換 message；目前 index、partial staging、unstaged 與 untracked 內容都會保留但不會送給模型。

若要提交新的內容，先完成一般 `git ac`；若只要補充舊 commit 的目的或 footer，使用 `-m`：

```sh
git ac -r -p -m "補充設計理由或 issue #123"
git ac -r -m "補充設計理由或 issue #123"
```

## Reword 後 commit hash 改變

Reword 透過 message-only amend 建立新的 commit object，因此即使 tree 與 parents 不變，hash 仍會改變。尚未推送時可正常繼續工作；若舊 commit 已推送，先與協作者確認遠端歷史改寫。git-ac 不會自動 commit 其他內容、push 或 force push。

## `Git commit`／`Git reword` 階段失敗

一般 commit 的 staged 內容仍保留；reword 若回報「原 HEAD 未改寫」，目前 commit 仍是原 object。常見檢查：

```sh
git status
git config user.name
git config user.email
git diff --cached
```

也可能是 commit hook、簽章設定、merge／rebase 狀態或 repository 權限造成。直接執行一般 `git commit` 的診斷方式檢查；git-ac 不繞過 hook，也不回復或改寫 repository 狀態。

## Preview／estimate 看見未預期檔案

若原本沒有 staged 內容，兩者會以隔離 index 模擬 `git add -A`，因此 tracked、untracked 與刪除項目都可能出現。真實 index 仍不變。

若只想分析特定範圍，先自行 stage：

```sh
git add path/to/file
git diff --cached
git ac -p
```

一旦有任何 staged 內容，git-ac 就只處理該 staged snapshot。

## Trace 無法寫入

確認 `GIT_AC_TRACE_FILE` 的父目錄存在且可寫，目標不是目錄，且沒有不適當的 symlink／權限問題。若不需要 trace，移除環境變數：

```sh
unset GIT_AC_TRACE_FILE GIT_AC_TRACE_CASE
```

Trace 寫入失敗會中止模型流程，以免驗收紀錄缺漏。

## 回報問題時可提供的資訊

可提供：

- `git ac -h` 輸出。
- `git ac config show` 中不含祕密的 backend／model 來源資訊。
- `git ac -e` 的規模摘要。
- 版本資訊：`git --version`、`python3 --version`、backend CLI `--version`。
- 已去除路徑、diff、prompt、`--message` 與憑證的錯誤摘要。

不要提供：

- API key、token、cookie 或登入資料。
- 私有 repository diff 或原始 prompt。
- 未檢查的 aichat YAML。
- 可能包含敏感 metadata 的完整 trace。
