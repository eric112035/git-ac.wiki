# 快速開始

本頁提供從 clone repository 到建立第一個 commit 的最短流程。`git ac` 預設快速模式，最多 2 次生成、120 秒；`git ac -f -e` 可估算完整分析，`git ac -f -n 24 -T 600` 明確提高完整模式預算。快速模式超量會選取代表片段並明示省略，完整模式預設超過 12 次最低呼叫需求則在生成前中止。詳細規則請依頁面內連結查閱。

> **平台限制：** 本流程目前僅支援並驗證 macOS 與 zsh。請勿將下列安裝步驟視為 Linux、Windows 或其他 shell 的支援說明。

## 1. 確認前置條件

```sh
git --version
python3 --version
zsh --version
```

需要 macOS、zsh、Git 與 Python 3.11 以上；目前不支援 Linux、Windows 或其他 shell。先設定 Git commit 身分：

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 2. 安裝 git-ac

在 `git-ac` repository 根目錄執行：

```sh
./scripts/setup-git-ac.sh install
source ~/.zshrc
git ac -h
```

安裝結果是 `$HOME/bin/git-ac` 與全域 Git alias：

```text
git ac → git-ac
```

## 3. 選擇一種 backend

安裝完成後若顯示 backend 尚未就緒，請先完成以下任一路線，再執行 `./scripts/setup-git-ac.sh check`。檢查失敗不會撤銷已完成的安裝。

### 路徑 AFM：Apple 本機模型

需要 macOS 27 的 `fm` 與可用的 Apple Intelligence 模型。先檢查：

```sh
fm license --status
git ac --backend afm config check
```

若尚未同意授權，自行執行 `sudo fm license` 閱讀並同意條款，再重跑 check。模型未就緒時，依提示在系統設定啟用 Apple Intelligence 或等待模型下載。

```sh
git ac --backend afm -p
# 確認輸出品質適合後才持久選用：
git ac config set backend afm
```

這條路線只用本機 `system` 模型，不需要 API key 或 server。AFM 尚未通過全部預設品質門檻，內建預設仍為 aichat。

### 路徑 A：aichat

適合已使用 aichat 管理本機或雲端 model 的情境。

```sh
brew install aichat
aichat
aichat --info
aichat --list-models
```

確認 aichat 能正常回應後，在 `git-ac` repository 根目錄安裝 wrapper：

```sh
./scripts/setup-aitext.sh install
./scripts/setup-aitext.sh check
git ac config set backend aichat
git ac config check
```

資料流：

```text
git-ac → aitext → aichat → aichat 設定的 client／endpoint
```

沒有設定 model override 時，git-ac 沿用 `aichat --info` 顯示的預設 model。aichat 的 endpoint 可能是本機或遠端；執行前應自行確認資料去向。

### 路徑 B：Codex

依 [Codex CLI 官方文件](https://learn.chatgpt.com/docs/codex/cli) 安裝 CLI：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex --version
```

在任一 Git repository 執行 `codex`，第一次執行時完成登入，接著設定 backend：

```sh
codex
git ac config set backend codex
git ac config check
git ac config get model codex
```

未設定 model 時使用 `gpt-5.6-luna`。

### 路徑 C：Claude Code

依 [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart) 安裝並登入：

```sh
brew install --cask claude-code
claude --version
claude
```

接著設定 backend：

```sh
git ac config set backend claude
git ac config check
git ac config get model claude
```

未設定 model 時使用 `haiku` alias。

## 4. 先確認資料與預估成本

進入你要提交的 repository：

```sh
cd /path/to/your/repository
git status --short
git diff --cached
git ac config show
git ac -e
```

`git ac -e` 只計算檔案數、文字行數、payload 大小、分塊方式與最低模型呼叫數；不呼叫模型、不 commit，也不改變真實 index。

AFM estimate 不需要 `fm` 或授權，使用保守 byte 估算；實際 token 檢查、reduce、逾時拆批重試與格式 repair 都可能調整呼叫數。

若沒有 staged 內容，`-e` 會以隔離 index 模擬 `git add -A`。若已有 staged 內容，則只估算該 staged snapshot。

## 5. Preview

```sh
git ac -p
```

Preview 會呼叫目前選定的 backend 並輸出 commit message，但不建立 commit。沒有 staged 內容時，它也只在隔離 index 內模擬 `git add -A`。

常用變化：

```sh
git ac -c -p
git ac --claude -p
git ac --backend aichat -p
git ac -p -t fix
git ac -p -t feat -m "新增 backend 設定，對應 issue #123"
```

`-m` 是提供給模型的參考資訊，不是指定完整 commit message；行為或測試聲明仍須有 diff 證據。

## 6. 建立 commit

確認 staged 範圍與 preview 後執行：

```sh
git ac
```

若已存在 staged 內容，只會分析並提交該 snapshot。若沒有 staged 內容，git-ac 會先完成 backend preflight，成功後執行 `git add -A`，再分析與提交。

完成後自行檢查：

```sh
git show --stat --oneline HEAD
git status --short
```

## 7. 重新產生目前 commit message

若剛建立的訊息需要調整 type、目的或 body，可先預覽目前 `HEAD` diff 重新產生的訊息：

```sh
git ac -r -p
git ac -r -p -t fix
git ac -r -p -m "補充設計理由或 issue #123"
```

確認後移除 `-p`：

```sh
git ac -r -t fix -m "補充設計理由或 issue #123"
```

`-r` 等同 `--reword`。它只替換目前 commit 的完整訊息，不納入目前 staged、unstaged 或 untracked 內容；舊訊息也不會送給模型。Commit tree 與 parents 保持不變，但 commit hash 會改變。若舊 commit 已推送，先與協作者確認遠端歷史改寫的影響。

## 下一步

- 所有旗標與 config 指令：[CLI 參考](CLI-Reference)
- 預設 backend、model 與環境變數：[設定](Configuration)
- 資料送往哪裡：[Backend](Backends)
- staging 與失敗時的保護：[Staging 與安全邊界](Staging-and-Safety)
- 安裝問題：[疑難排解](Troubleshooting)
