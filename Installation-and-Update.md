# 安裝與更新

> **平台限制：** git-ac 目前僅支援並驗證 macOS 與 zsh。Linux、Windows 及其他 shell 不在支援範圍，setup script 也會拒絕在非 macOS 平台執行。

## 支援範圍

- macOS 與 zsh。
- Git。
- Python 3.11 以上。
- 執行期不需要第三方 Python 套件。
- 開發與測試才需要 `uv`。

目前不支援 Linux、Windows、bash-only 使用流程或其他 shell；即使核心 Python 程式在個別環境可能可以啟動，也不代表該平台屬於支援或驗證範圍。

安裝腳本會使用系統上的 `git`、`python3` 與 `zsh`，並拒絕在非 macOS 平台執行。

## Clone

```sh
git clone git@github.com:eric112035/git-ac.git
cd git-ac
```

也可以使用你有權存取的 HTTPS clone URL。

## 安裝 git-ac

```sh
./scripts/setup-git-ac.sh install
source ~/.zshrc
git ac -h
```

`install` 會：

1. 確認 macOS、Git、zsh 與 Python 3.11 以上可用。
2. 將 `src/git_ac.py` 安裝為 `$HOME/bin/git-ac`，權限為 `0755`。
3. 在 `~/.zshrc` 加入一組具名且可重複使用的 PATH 管理區塊。
4. 設定全域 `alias.ac` 為 `!git-ac`。
5. 檢查目前選定 backend；未就緒時顯示引導並保留安裝成果，安裝仍回傳成功。設定好 backend 後執行 `./scripts/setup-git-ac.sh check`。

管理區塊內容等同：

```sh
# >>> git-ac setup >>>
if [[ ":$PATH:" != *":$HOME/bin:"* ]]; then
  export PATH="$HOME/bin:$PATH"
fi
# <<< git-ac setup <<<
```

腳本可重複執行。若管理區塊只剩單邊標記、出現重複標記，或既有全域 `alias.ac` 的值不是 `!git-ac`，安裝會中止，要求先人工確認，而不會靜默覆寫。

### 安裝動作

```text
./scripts/setup-git-ac.sh [install|update|check|help]
```

|動作|行為|
|---|---|
|`install`|安裝或重新安裝執行檔，管理 PATH 並設定 Git alias；省略動作時為預設|
|`update`|以目前 `src/git_ac.py` 更新既有 `$HOME/bin/git-ac`，再檢查 backend 並提供引導；不改設定|
|`check`|檢查執行檔、PATH 管理區塊、全域 alias、help 與目前 backend；任一未就緒時回傳失敗|
|`help`|顯示 setup script 說明|

`update` 不會建立缺少的安裝；若 `$HOME/bin/git-ac` 不存在，請先執行 `install`。

## 準備 AFM backend

需要 macOS 27 內建的 `fm`、支援 Apple Intelligence 的 Mac，且已啟用並下載模型；不用安裝 aichat、額外 SDK 或常駐服務。

```sh
fm license --status
git ac --backend afm config check
```

若授權尚未同意，使用者自行執行 `sudo fm license` 閱讀並同意。這項設定適用整台機器；git-ac 不會自動接受條款或執行 sudo。完成後：

```sh
git ac config set backend afm
./scripts/setup-git-ac.sh check
```

更新 git-ac 不覆寫已明確設定的 backend；AFM 品質門檻未全數通過前，內建預設保留 aichat。

## 準備 aichat backend

只有 `aichat` backend 需要這一節。AFM、Codex 與 Claude 不經過 aichat 或 `aitext`。

先安裝 aichat：

```sh
brew install aichat
aichat --version
```

第一次執行 `aichat` 時依互動提示建立設定，或參考：

- [AIChat Configuration Guide](https://github.com/sigoden/aichat/wiki/Configuration-Guide)
- [AIChat Command Line Guide](https://github.com/sigoden/aichat/wiki/Command-Line-Guide)

確認有效 client 與 model：

```sh
aichat
aichat --info
aichat --list-models
```

再從 `git-ac` repository 安裝 wrapper：

```sh
./scripts/setup-aitext.sh install
source ~/.zshrc
./scripts/setup-aitext.sh check
```

`setup-aitext.sh install` 會：

1. 確認 aichat、bash、Perl、zsh 與 `cmp` 可用。
2. 將 `src/aitext` 安裝為 `$HOME/bin/aitext`，權限為 `0755`。
3. 與 git-ac 共用同一組 `~/.zshrc` PATH 管理區塊。

`aitext` 是本專案內部 I/O wrapper，負責：

- 避免無輸入時意外進入 aichat REPL。
- 原樣轉交參數與 stdin 給 aichat。
- 從串流輸出移除 `<think>...</think>` 區段。
- 保留 aichat exit code。
- 正規化輸出結尾換行。

### aitext 安裝動作

```text
./scripts/setup-aitext.sh [install|update|check|help]
```

|動作|行為|
|---|---|
|`install`|安裝 wrapper 並在需要時管理 PATH；省略動作時為預設|
|`update`|以目前 `src/aitext` 覆寫已安裝的一般檔案|
|`check`|檢查 aichat、wrapper、Perl、PATH 與 repository 版本一致性|
|`help`|顯示 setup script 說明|

安全規則：

- `install` 不會覆寫內容不同的既有 `$HOME/bin/aitext`。
- 既有目標必須是一般檔案且不能是 symlink。
- `update` 只允許更新已存在的一般檔案；使用前應確認該檔案確實由本專案管理。

## 安裝 Codex CLI

依 [Codex CLI 官方文件](https://learn.chatgpt.com/docs/codex/cli) 安裝：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex --version
```

在專案目錄執行 `codex`，第一次啟動時依官方介面完成登入：

```sh
codex
```

接著設定並檢查 git-ac：

```sh
git ac config set backend codex
git ac config check
```

`config check` 不呼叫模型，也無法保證帳戶具備特定 model 的使用權；正式呼叫仍由 Codex CLI 判定。

## 安裝 Claude Code CLI

依 [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart) 安裝：

```sh
brew install --cask claude-code
claude --version
claude
```

完成登入後：

```sh
git ac config set backend claude
git ac config check
```

`config check` 不呼叫模型，也無法保證帳戶具備特定 model 的使用權。

## 更新 git-ac

先在 repository 取得新版本，再更新已安裝副本：

```sh
git pull --ff-only
./scripts/setup-git-ac.sh update
./scripts/setup-git-ac.sh check
```

若新版修改 `src/aitext`，且你使用 aichat backend：

```sh
./scripts/setup-aitext.sh update
./scripts/setup-aitext.sh check
```

`git pull --ff-only` 會在本機歷史無法 fast-forward 時中止，避免自動建立 merge commit；請先檢查本機 branch 狀態再處理。

## 版本與安裝內容核對

```sh
git ac -h
git ac config show
git ac config check

cmp src/git_ac.py "$HOME/bin/git-ac"
cmp src/aitext "$HOME/bin/aitext"  # 僅 aichat backend 需要
```

`setup-git-ac.sh check` 會驗證 help 可執行，但不比對已安裝 `git-ac` 與目前 source 的內容；更新後應依序執行 `update` 與 `check`。`setup-aitext.sh check` 會額外比對 wrapper 內容。

## 移除

目前沒有自動 uninstall 動作。若要移除，應先人工確認以下由安裝腳本管理的項目，再分別處理：

- `$HOME/bin/git-ac`
- `$HOME/bin/aitext`（若曾安裝）
- `~/.zshrc` 中的 `git-ac setup` 管理區塊
- 全域 Git 設定 `alias.ac`

查看 alias：

```sh
git config --global --get alias.ac
```

移除屬於 git-ac 的 alias：

```sh
git config --global --unset alias.ac
```

刪除檔案或修改 shell 設定前，請先確認目標仍由本專案管理；安裝腳本不提供自動回復。
