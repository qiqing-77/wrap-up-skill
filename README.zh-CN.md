# wrap-up

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

Claude Code skill，用于归档或删除 session 前的整理。它会保存后续需要的信息，检查 git 与进程状态，并报告 session 是否可以归档。

## 执行内容

1. 盘点 session 涉及的文件、仓库、服务器、附属 session、PR 与分支，以及失败的做法和用户的更正。不适用的步骤会略过。
2. 将决定与待办写入 CLAUDE.md、HANDOFF.md 和记忆，并修正过时的内容。
3. commit 这个 session 修改的文件，不包含其他 session 的修改、密码、密钥或私人文件。项目规定须先询问时，取得同意后才 commit。
4. 检查未合并的分支、打开中的 PR 与其他 worktree。
5. 核对线上版本对应的 commit。只在项目说明要求时部署。
6. 停止这个 session 启动的进程，并找出可删除的多余文件，包括先前 session 遗留的文件。
7. 集中询问需要用户决定的事项。
8. 重新核对后报告「可以归档 session」，或「先别归档」及原因。

## 使用方式

输入 `/wrap-up`。可附加说明指定重点，例如 `/wrap-up 删除测试产生的临时文件`。

- 只在输入命令时执行。
- 删除文件、文件夹或分支前须经用户同意。附加说明要求删除时视为同意，可能不再询问。
- 只在项目说明或用户要求时推送。
- 项目另有 session 结束规定时，以项目规定为准。

## 安装

### Plugin

```
/plugin marketplace add qiqing-77/wrap-up-skill
/plugin install wrap-up@wrap-up
```

Plugin 提供英文版，命令为 `/wrap-up:wrap-up`。

### 手动安装

将下列其中一个文件夹复制到 `~/.claude/skills/wrap-up/`，或项目内的 `.claude/skills/wrap-up/`。命令为 `/wrap-up`。

| 语言 | 文件夹 |
| --- | --- |
| 英文 | `skills/wrap-up/` |
| 繁体中文 | `zh-TW/wrap-up/` |
| 简体中文 | `zh-CN/wrap-up/` |

三个版本的指示内容相同，依需要选择版本。

## 许可证

MIT
