# git-ac Wiki

`git ac` 預設快速模式（最多 2 次生成、120 秒）；`-f` 完整模式預設 12 次、300 秒，可用 `-n`／`-T` 明確提高預算。快速模式超量會明示選樣與省略，完整模式超過已知最低呼叫預算會在生成前中止。

`git ac` 會從 Git staged snapshot 或目前 `HEAD` commit 的 diff 產生一則繁體中文 Conventional Commits 訊息，驗證結果後建立單一 commit，或只替換目前 commit 的 message。

> **平台限制：** 目前僅支援並驗證 macOS 與 zsh。Linux、Windows 及其他 shell 尚不在支援範圍。

本 Wiki 是完整的使用者與開發者文件；專案入口、最短安裝流程與安全摘要位於 [git-ac README](https://github.com/eric112035/git-ac#readme)。

## 從這裡開始

- [快速開始](Quick-Start)：完成安裝、選擇 backend、preview，然後建立第一個 commit。
- [安裝與更新](Installation-and-Update)：前置條件、setup script 行為、更新與驗證。
- [CLI 參考](CLI-Reference)：所有參數、`config` 子指令、type 與 commit message 格式。
- [設定](Configuration)：TOML schema、解析優先序、環境變數與 trace。
- [Backend](Backends)：AFM、aichat、Codex、Claude 的資料流、預設 model 與隔離方式。
- [Staging 與安全邊界](Staging-and-Safety)：snapshot、preview、estimate、送出的 prompt 格式、大型 diff、排除規則及失敗行為。
- [疑難排解](Troubleshooting)：安裝、設定、model、逾時、呼叫上限與 commit 錯誤。
- [架構與開發](Architecture-and-Development)：元件、流程、prompt payload 流向、map-reduce、離線測試與真實 backend 評測。

## 核心保證

- 一般模式只建立一個 commit；reword 模式只替換目前 commit 的 message，不由 AI 拆分 commit、改變 tree 或改動 staging 邊界。
- backend 失敗時不自動 fallback；服務與資料去向必須由使用者明確決定。
- `-p` 與 `-e` 在沒有 staged 內容時使用隔離 index，不改變真實 index。
- 模型輸出必須通過 Conventional Commits、繁體中文與 snapshot 一致性驗證。

## 支援範圍

- macOS 與 zsh；目前不支援 Linux、Windows 或其他 shell。
- Git、Python 3.11 以上。
- Backend：`aichat`、`codex`、`claude`。
- 執行期不需要第三方 Python 套件；開發與測試使用 `uv`。
