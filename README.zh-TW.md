# wrap-up

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

Claude Code skill，用於封存或刪除 session 前的整理。它會保存後續需要的資訊，檢查 git 與程序狀態，並回報 session 是否可以封存。

## 執行內容

1. 盤點 session 涉及的檔案、repo、伺服器、附屬 session、PR 與分支，以及失敗的做法和使用者的更正。不適用的步驟會略過。
2. 將決定與待辦寫入 CLAUDE.md、HANDOFF.md 和記憶，並修正過時的內容。
3. commit 這個 session 修改的檔案，不包含其他 session 的修改、密碼、金鑰或私人檔案。專案規定須先詢問時，取得同意後才 commit。
4. 檢查未合併的分支、開啟中的 PR 與其他 worktree。
5. 核對線上版本對應的 commit。只在專案說明要求時部署。
6. 停止這個 session 啟動的程序，並找出可刪除的多餘檔案，包括先前 session 遺留的檔案。
7. 集中詢問需要使用者決定的事項。
8. 重新核對後回報「可以封存 session」，或「先別封存」及原因。

## 使用方式

輸入 `/wrap-up`。可附加說明指定重點，例如 `/wrap-up 刪除測試產生的暫存檔`。

- 只在輸入指令時執行。
- 刪除檔案、資料夾或分支前須經使用者同意。附加說明要求刪除時視為同意，可能不再詢問。
- 只在專案說明或使用者要求時推送。
- 專案另有 session 結束規定時，以專案規定為準。

## 安裝

### Plugin

```
/plugin marketplace add qiqing-77/wrap-up-skill
/plugin install wrap-up@wrap-up
```

Plugin 提供英文版，指令為 `/wrap-up:wrap-up`。

### 手動安裝

將下列其中一個資料夾複製到 `~/.claude/skills/wrap-up/`，或專案內的 `.claude/skills/wrap-up/`。指令為 `/wrap-up`。

| 語言 | 資料夾 |
| --- | --- |
| 英文 | `skills/wrap-up/` |
| 繁體中文 | `zh-TW/wrap-up/` |
| 簡體中文 | `zh-CN/wrap-up/` |

三個版本的指示內容相同，依需要選擇版本。

## 授權

MIT
