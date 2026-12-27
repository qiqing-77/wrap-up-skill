# wrap-up

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

A Claude Code skill for closing out a session before it is archived or deleted. It saves information that will be needed later, checks git and running processes, and reports whether the session is safe to archive.

## What it does

1. Lists the files, repos, servers, side sessions, PRs and branches the session touched, along with failed approaches and user corrections. Steps that do not apply are skipped.
2. Saves decisions and to-dos to CLAUDE.md, HANDOFF.md and memory, and corrects outdated notes.
3. Commits the files the session changed, leaving out secrets, private files and changes from other sessions. If the project requires approval before committing, it asks.
4. Checks unmerged branches, open PRs and other worktrees.
5. Checks which commit the live version matches. Deploys only if the project instructions call for it.
6. Stops the processes the session started and looks for leftover files, including those from earlier sessions.
7. Asks about all pending decisions together.
8. Rechecks everything and reports "Safe to archive this session." or "Do not archive yet" with the reason.

## Usage

Enter `/wrap-up`. An optional note sets the focus, for example `/wrap-up delete temporary files left by the tests`.

- Runs only when the command is entered.
- Files, folders and branches are deleted only with the user's consent. A note that asks for deletion counts as consent, and Claude may not ask again.
- Pushes only when the project instructions or the user ask for it.
- If the project has its own end-of-session rules, those take precedence.

## Installation

### Plugin

```
/plugin marketplace add qiqing-77/wrap-up-skill
/plugin install wrap-up@wrap-up
```

The plugin provides the English version. The command is `/wrap-up:wrap-up`.

### Manual

Copy one of these folders to `~/.claude/skills/wrap-up/`, or to `.claude/skills/wrap-up/` inside a project. The command is `/wrap-up`.

| Language | Folder |
| --- | --- |
| English | `skills/wrap-up/` |
| Traditional Chinese | `zh-TW/wrap-up/` |
| Simplified Chinese | `zh-CN/wrap-up/` |

All three versions contain the same instructions. Choose whichever suits.

## License

MIT
