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

## AFM 授權或模型尚未就緒

```sh
fm license --status
git ac --backend afm config check
```

若尚未同意，請自行執行 `sudo fm license`，閱讀並同意後重跑 check。git-ac 不會代為接受條款。找不到 `fm` 時需要 macOS 27；Apple Intelligence 還必須受裝置、語言與地區支援，並已啟用及完成下載。Preflight 每項最多等待 10 秒，失敗時不會自動 staging。

`config check` 通過只代表授權與可用性檢查成功，不保證生成成功或內容準確。`fm` 系統服務錯誤也可能受執行環境沙箱影響；先在一般終端確認 `fm available --model system`。git-ac 不會自行提升權限或切換服務。

AFM 首版只接受 `system`；移除其他 model 覆寫後再試：

```sh
git ac config unset model afm
git ac --backend afm --model system config check
```

若提示 token 計算失敗，確認 `fm count-tokens --quiet` 可用；此檢查每次最多 10 秒，失敗時不送出該批生成請求。若固定指令、路徑或 `--message` 已占滿 3,000-token 預算，請縮短參考資訊。這是 git-ac 的保守輸入預算，不是模型 context 上限。

## 分析總時間到期

先查看「逾時階段」與「模型呼叫次數」。快速模式的 120 秒和完整模式的 300 秒都包含前處理。若顯示 0 次，模型還沒開始生成訊息。先確認 staging，再以估算模式重跑前處理。

```sh
git diff --cached --stat
git ac -e -T 300
```

- 若卡在 `git add -A`，檢查新增的大型檔案與 Git filter。正式自動 staging 已完成時，下次執行直接沿用 staged 內容。
- 若卡在列舉與分類，Git 仍需讀取物件以辨識二進位變更。若提示 numstat 或標頭與清單不一致，請先停止同時改動 index 的操作並確認變更範圍。
- 若卡在讀取 diff 與整理文字，進度分母是需要逐檔讀取的數量。等待 diff 與整理文字可重疊，等待時間只計算主執行緒等候結果的時間。大型文字仍需完整整理後才能選樣。
- 若卡在規劃分析內容與計算預算，請留意大型文字或 AFM token 計數。估算模式略過 backend 檢查與正式模型呼叫，AFM 只做保守估算。

指令只建議較長的 `-T`，不會自動重跑。若原先使用 `-r`，估算也要加上 `-r`。重試指令中的模型與參考資訊會以佔位文字遮蔽，執行前請換回原值。

## 代表片段涵蓋的檔案很少

先用 `git ac -e` 查看分類、選樣及省略量。快速模式超量時只選取變更區塊中的非空白增刪行。二進位檔案、只改權限、純重新命名或只有空白行異動的檔案可列入狀態摘要，增刪行數可能為 0。路徑很長也可能使片段放不進預算。「未列路徑」只計算狀態摘要省略的路徑。

用 `git ac -p` 預覽訊息並與 `git diff --cached` 核對。如果需要分析所有可用文字，先用 `git ac -f -e` 估算呼叫需求，再視預算使用 `git ac -f -p` 預覽。兩種預覽都會呼叫模型，估算不會。分析目前的 HEAD 時，請加上 `-r`。

## 模型呼叫逾時

每一次 backend 呼叫預設 120 秒。先確認本機服務或網路狀態，再按需求提高：

```sh
GIT_AC_MODEL_TIMEOUT=240 git ac -T 300 -p
```

值必須是正整數秒數。大型 diff 的每個 map、reduce、final 呼叫都各自套用 timeout；提高 timeout 會增加單次等待時間，不會提高 call cap。

Repair 也受相同單次 timeout 與剩餘總期限限制。快速／完整總時間預設 120／300 秒，`-T` 可提高；到期清理程序且不再拆批或 repair，Git commit／hook 不計入。四種 backend 快速最多 2 次、完整預設 12 次，`-n` 僅提高完整模式上限。12 層 reduce 是另一個限制。

aichat／AFM 的 map 或 reduce 批次逾時時，會先終止整組程序（含 wrapper 子程序），只將失敗批次拆成兩個子批次重試一次。先前成功摘要留在本次程序的記憶體；子批次再失敗即中止，不遞迴重試、不跨次保存摘要。Final／repair 逾時直接中止。即使重試成功，最後仍只建立一個 commit。

若經常逾時，先縮小 aichat 每批輸入：

```sh
GIT_AC_AICHAT_PROMPT_BYTES=12000 git ac --backend aichat -p
```

預設 24,000 UTF-8 bytes，允許 8,000–48,000，包含固定 prompt 及參考資訊。進度與錯誤會顯示失敗階段／批次、輸入量、單次及累計耗時；這些資訊比增加 reduce 層數更有助於定位慢請求。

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

完整模式會在生成前檢查最低呼叫數。確認估算成本後，可明確提高預算；若只需快速產生訊息，移除 `-f` 使用預設快速模式：

```sh
git ac -f -n 24 -T 600 -p
git ac -f -e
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
- scope 留空、含中文或大寫英文字母，例如 `feat()`、`feat(首頁)`、`feat(Home)`。
- description／body 沒有繁體中文內容。
- 使用不允許的 type。
- body 前缺少空白行。
- `BREAKING CHANGE:` 沒有中文說明。

若錯誤指出 scope 字元不符，git-ac 會要求模型省略 scope 與括號，把範圍寫進描述，例如 `feat: 新增首頁互動預覽`。中文檔名與中文描述都可以保留。即使指定 `-t feat`，scope 仍須通過相同的檢查。若模型持續產生不合法的 scope，可加上參考資訊預覽。

```sh
git ac -p -m '標題請省略 scope，直接使用「type: 繁體中文描述」。'
```

git-ac 會在首次格式驗證失敗時，以相同 backend／model 和原始證據自動 repair 一次；不會把首次無效輸出交回模型或切換服務。repair 後仍失敗時，先 preview，必要時指定 type 與精簡參考資訊：

```sh
git ac -p -t fix -m "修正登入逾時"
```

仍失敗時可改用該 backend 內更合適的 model，但 git-ac 不會自動切換。第二次驗證失敗、repair 呼叫失敗或 call cap 不足都不會建立 commit，staged 內容會保留。Timeout、連線失敗與空輸出不屬於格式問題，因此不會觸發 repair。

## 格式正確，但 type、breaking change 或必要資訊不正確

這是語意判斷問題，所有 backend 都可能發生。Validator 主要檢查格式，合法的 `fix:` 不代表變更真的屬於修正錯誤；漏掉應有的 `!` 也可能通過格式檢查，因此不一定觸發 repair。

已確定 type 時，可使用 `-t` 固定分類，並用 `-m` 提供與 diff 一致的目的或遷移資訊：

```sh
git ac -p -t docs -m "只補充手動 rollback 文件，沒有變更程式行為"
git ac -p -m "公開 API 已移除舊名稱，請標示 breaking change 並保留新舊介面名稱"
```

Final／repair prompt 會要求完整保留使用者明確指定、且證據支持的識別名稱或編號；標題容納不下時使用 body，不能只留下共同前綴或泛稱。這能改善資訊保留，但不是通用語意保證；preview 仍須確認訊息符合實際變更。

## Staged snapshot 在分析期間改變

其他程序或使用者可能在讀取 diff 或呼叫模型時改動了 index。可用以下指令確認目前狀態。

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
