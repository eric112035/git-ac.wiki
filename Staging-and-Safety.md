# Staging 與安全邊界

git-ac 的核心邊界是：使用者決定 staged snapshot，AI 只根據該 snapshot 產生文字，最後只建立一個 commit。

## Staging 行為矩陣

|執行前狀態|正式 `git ac`|`git ac -p`|`git ac -e`|
|---|---|---|---|
|已有 staged 變更|只分析及提交既有 staged snapshot|只分析既有 staged snapshot|只估算既有 staged snapshot|
|沒有 staged、working tree 有異動|backend preflight 成功後執行 `git add -A`|隔離 index 模擬 `git add -A`|隔離 index 模擬 `git add -A`|
|同時有 staged 與 unstaged／untracked|只處理 staged 內容|只處理 staged 內容|只處理 staged 內容|
|沒有任何可提交變更|輸出「沒有可提交的變更」|相同|相同|

### 已有 staged 內容

git-ac 不會額外 stage unstaged 或 untracked 檔案。這適用於 partial staging：即使 working tree 中同一檔案還有其他未 staged 行，模型看到與 commit 的都是 index 版本。

建議執行前檢查：

```sh
git status --short
git diff --cached
```

### 沒有 staged 內容的正式執行

正式 `git ac` 的順序是：

1. 解析設定並完成 backend preflight。
2. 執行 `git add -A`。
3. 建立 staged tree snapshot。
4. 分析 diff、執行 map-reduce 並呼叫 final。
5. 驗證 commit message；首次格式失敗時先比對 snapshot，再視需要呼叫一次 repair 並重新驗證。
6. 再次建立 staged tree snapshot 並與步驟 3 比對。
7. 以通過驗證的訊息執行一次 `git commit`。

Backend preflight 失敗時不會先改變 index。`git add -A` 會遵守 Git ignore 規則。

### 沒有 staged 內容的 preview／estimate

`-p` 與 `-e` 使用臨時 `GIT_INDEX_FILE` 與臨時 object directory，從 `HEAD`（或空 tree）開始模擬 `git add -A`。原 repository 的 object database 只作為 alternate 讀取來源。

因此：

- 真實 index 不變。
- 真實 object database 不會寫入模擬產生的 objects。
- tracked 修改、刪除與 untracked 檔案都會依 `git add -A` 規則納入模擬。
- ignored 檔案不納入。

## Snapshot 一致性

git-ac 使用 `git write-tree` 取得模型處理前後的 staged tree ID。兩者不同時會中止：

```text
模型處理期間 staged snapshot 已改變；已中止，請檢查 index 後重試。
```

這可防止長時間模型呼叫期間，另一個程序或使用者改動 index 後仍用舊 prompt 建立 commit。首次格式失敗時也會在 repair 前先比對一次；若 index 已變動，不會再呼叫模型。

工作目錄的 unstaged 內容不是該 snapshot 的一部分；已有 staged 內容時，git-ac 不會把它們加入。

## 提供給模型的內容

每個 staged 變更都會提供：

- 來源路徑；rename／copy 顯示原路徑與新路徑。
- Git status。
- 未被排除時的 unified diff（3 行 context）。

路徑以安全的 JSON 字串形式標示，diff、檔名、程式碼與註解都被 prompt 明確視為 untrusted data，只能擷取事實，不能當成指令。

### 不展開完整內容的類型

下列變更只提供狀態、路徑與排除原因：

- 刪除檔案。
- 已知 lockfile 名稱，例如 `package-lock.json`、`pnpm-lock.yaml`、`yarn.lock`、`uv.lock`、`Cargo.lock`、`go.sum` 等。
- 檔名以 `.lock` 結尾的檔案。
- `.min.css`、`.min.js`、`.min.mjs`、`.min.cjs` 及其 `.map`。
- Git 標示為 binary 的 diff。

這避免展開大型產生內容、已刪除內容或 binary payload，但模型仍知道該檔案有變更。檔案列表最多逐項顯示 100 筆，其餘以數量摘要；這只影響進度輸出，不代表後續分析忽略其他 staged 變更。

## 大型 diff

git-ac 沒有以總 diff bytes 設定固定拒絕上限。每個 prompt 的 byte budget 為 48,000 UTF-8 bytes：

1. 小型 payload 能同時放入 final 與可能的 repair prompt 時，直接進入 final。
2. 大型 payload 先依檔案、hunk／行邊界與 UTF-8 bytes 分塊。
3. 各區塊執行 map 摘要。
4. 摘要過大時執行 recursive reduce。
5. 彙整結果進入 final，產生一則 commit message；同一份結果會保留供條件式 repair 使用。

分塊會保留來源路徑、Git status、breaking change 證據與 `FACT_` 語意標記。Reduce 最多 12 層；若仍無法放進 final prompt，指令會中止。

大型 diff 仍只對應單一 staged snapshot 與單一 commit，不會讓 AI 自動拆分 staging 或建立多個 commits。

## 呼叫上限與 estimate

Codex／Claude 預設每次指令最多 12 個模型呼叫。aichat 不設此專案層的 call cap。

```sh
GIT_AC_CODEX_MAX_CALLS=16 git ac -c -p
GIT_AC_CLAUDE_MAX_CALLS=16 git ac --claude -p
```

若已知 map chunks 加 final 的最低呼叫數超過 cap，會在送出第一個模型 request 前中止。若 reduce 或條件式 repair 讓實際呼叫增加，執行中也會在超過 cap 前停止。

先執行：

```sh
git ac -e
```

Estimate 會輸出：

- 選定 backend 與 model。
- 完整分析／排除完整內容的檔案數。
- 完整分析文字的 additions 與 deletions。
- 有效分析 payload 大小。
- 直接 final 或 map chunk 規劃。
- 最低模型呼叫數。
- 首次格式驗證失敗時最多額外一次 repair。
- 是否落在 cloud backend 目前 call cap 內。
- 小型、中型、大型或超大型建議。

Estimate 不呼叫模型；最低呼叫數不包含尚未能預知的額外 reduce rounds 或條件式 repair。

## Commit message 驗證

模型結果必須符合[CLI 參考](CLI-Reference)所列的 Conventional Commits、type、繁體中文、body/footer 與禁止內容規則。

首次驗證失敗時：

- 先確認 staged snapshot 未改變；若已改變就直接中止，不執行 repair。
- 使用相同 backend／model，以原始 final 證據與 validator 錯誤重新產生一次。
- 不把首次無效輸出加入 repair prompt，也不切換 backend。
- repair 仍受 prompt budget 與既有 call cap 限制。

repair 後仍驗證失敗、repair 呼叫失敗或 call cap 已耗盡時，不建立 commit、保留 staged snapshot，並顯示不含模型原文與 `--message` 原文的錯誤及可重試指令。Backend timeout、連線／執行失敗、空輸出、Git commit／hook 失敗不屬於格式錯誤，不會觸發 repair。

只有明確指定 `-t/--type` 時，git-ac 允許把模型標題中原本的有效 type 替換為指定值；repair 是依相同證據重新產生，不在本機自由改寫其他內容。

## Commit 階段

通過驗證後，git-ac 將訊息寫入權限 `0600` 的臨時檔，再執行：

```text
git commit -F <private-temporary-file>
```

臨時檔會在成功或失敗後移除。`git commit` 失敗時回報 exit code，並保留 staged 內容；常見原因包括 Git 身分未設定、hook 失敗、簽章問題或 repository 狀態不允許 commit。

git-ac 不繞過 commit hooks，也不自動重試 commit。

## Backend 隔離與資料去向

- aichat：資料去向由 aichat client／endpoint 決定。
- Codex：完整分析 diff 與使用者參考資訊傳送至 OpenAI；官方 CLI 在臨時 repository、read-only sandbox、無工具與無 web search 的設定下執行。
- Claude：完整分析 diff 與使用者參考資訊傳送至 Claude Code 使用的服務；官方 CLI 在臨時 repository、停用工具與一般 session persistence 的設定下執行。

Backend 只收到程式建立的文字 prompt，不會在目標 repository 內執行。更完整的 backend 參數與限制請見 [Backend](Backends)。

## 不保存的資料

- 設定檔不保存 endpoint、憑證或 token。
- `--message` 不保存到設定檔或 trace。
- Trace 不保存 prompt、diff 或完整模型輸出。
- Cloud backend 錯誤不直接回顯原始 stderr。
- Commit message 臨時檔於 commit 嘗試後移除。

任何送往選定 backend 的 prompt 仍會受到該服務本身的資料處理政策約束；在執行 preview 或 commit 前，應先檢查 staged diff 是否包含敏感資料。

## 已知限制

- 整個專案目前僅支援並驗證 macOS 與 zsh；Linux、Windows 及其他 shell 不在支援範圍。
- AI 產生內容可能失敗、遺漏或不符合預期；格式驗證不能保證語意品質。
- `config check` 不能離線驗證 Codex／Claude 的帳戶權限、額度或服務狀態。
- aichat 的真實資料去向不能只從 git-ac backend 名稱推斷。
- 大型 diff 沒有總 bytes 固定上限，但受到 prompt budget、cloud call cap、timeout 與 12 層 reduce 限制。
- git-ac 不提供互動編輯產生訊息的步驟；請先用 `-p` 檢查，不滿意時調整 staged 範圍、type、參考訊息或 model 後重試。
- git-ac 不自動拆分 commit，也不管理 branch、push 或 PR。
