---
name: wrap-up
description: Close out this session before archiving it. Take stock of what it touched; update CLAUDE.md, handoff notes and memory; check every repo, branch and PR it touched; deploy if the project says to; stop leftover processes and clear out unneeded files; then report whether the session is safe to archive.
disable-model-invocation: true
---

The user is about to archive this session (or delete it, where archiving is not available). Archiving cleans up its worktree, including gitignored files, and an archived conversation may be deleted later. So always treat the conversation as about to disappear, and save anything still needed to files first. Text after `/wrap-up` is the focus of this wrap-up; do the other steps as usual.

Principles:

- "Tested" is only for judgments backed by a command run or file read during this wrap-up; mark the rest "inferred", and for earlier checks say when. A successful write (such as a memory tool answering Saved) is not a reread.
- Put anything the user must decide on a pending-decisions list and ask it all at once in step 6, never partway through.
- "Record as a to-do" means: write it to the progress file the project names; if none, to an existing CLAUDE.md or HANDOFF.md; if neither exists, to memory. Always date it. To-dos for another project (for example, a shared skill changed from here) go in that project's files, because an unrelated project may be deleted as a whole.
- Deleting a file, folder or branch needs the user's consent: the text after `/wrap-up` (for example "delete leftover files") or their step 6 answer; a permission mode (such as auto mode) does not count. If a worktree's session may still be open, never delete its folder or branch; report it.
- Never delete the worktree this session runs in.
- Other sessions may be changing the same files, memories and repos: look at the latest content before writing, and neither overwrite nor commit their changes.
- Every request rereads the whole conversation, so combine independent lookups, read only the relevant parts of large files (unless told to read the whole thing), and print only what you need. Do not skip checks to do so.

## 1. Take stock

List what this session touched; every later step works from this list:

- Files changed and their repos, including folders outside the working directory and remote servers; code it read or reviewed.
- Servers, previews, background jobs, subagents, side sessions, PRs and worktree branches it started.
- Unfinished tasks and anything it said would be done "later".
- Approaches that were tried and failed, and why.
- Places where the user corrected or rejected Claude.
- Questions the user asked that got no clear answer, matters Claude raised that the user has not decided, and Claude's own judgment calls the user has not confirmed: put them on the pending-decisions list, not in the notes as settled. Recording an item in a file does not replace asking; skip the question in only two cases, and record the item as a to-do and include it in the report: the user said it will be decided later or elsewhere, or the user cannot answer until they have learned something or a result is in.

If the conversation was compacted or you are unsure what happened, fill the gaps from git and the transcript (the most recently modified `.jsonl` in this folder's directory under `~/.claude/projects/`).

Skip steps with nothing to act on: say which in one sentence before starting, and leave them out of the report. If unsure, do the step; steps 2 and 7 are mandatory. Before deciding on step 4, read the project's CLAUDE.md and memory index in full, since deploy steps are often recorded only in memory. When the top folder is not a git repo, a subfolder may still be one.

## 2. Update notes and memory

- If the project instructions (CLAUDE.md, AGENTS.md, or a file memory says to read first) say what to do at the end of a session, do it; where they conflict with this skill, the project wins.
- Write decisions, failed approaches with the reason, new or changed commands, file locations and workflows into the matching section of CLAUDE.md. Check sections related to the stock-take list in full against the code and `git log`; fill gaps and fix outdated parts, including those left by earlier sessions.
- Record each fact once; if it exists, edit that passage. Delete finished to-dos instead of marking them done. Reread each edited section to confirm nothing is duplicated and no other session changed it meanwhile (`git diff` shows nothing for gitignored files).
- Update HANDOFF.md if there is one. If there is no CLAUDE.md, do not create it; put it on the pending-decisions list and save what is worth keeping to memory.
- Leave out what the code or git history shows. Never write passwords, tokens or cookies into any file.
- In a worktree, the app may block edits to files in the main folder, including CLAUDE.md and `.claude/`. If so, do not write them another way or ask the user to run a command that does. For a file git tracks, edit the worktree's copy and let it travel with the commit. For an untracked file, the worktree's copy is deleted with the worktree, so save the full content to memory with a to-do naming the file to move it into the next time a session is opened in the main folder. Only if memory cannot be written either, give a one-line command in step 6, saying what it is and why the user has to run it, then read the file to confirm. If it is still not saved, the verdict is "Do not archive yet".

Memory:

- Sort every correction: project-only ones go into CLAUDE.md; ones that apply to every project go on the pending-decisions list, asking whether to add them to the global `~/.claude/CLAUDE.md` (memory is per project, so other projects cannot read it); skip one-offs.
- Read the content of memories related to the stock-take list. If there are memory tools (such as `memory_list`), read the server's; if a local `memory/` still exists, read both and trust the newer where they differ.
- Local memory is under `~/.claude/projects/`, where the working directory and each parent folder may have a directory (the path with `:`, `\` and `/` replaced by `-`, for example `C--Users-me-code-app`); the index is `memory/MEMORY.md`. List the directories that exist first; skip folders without one, unreported. Search parent indexes for the project's name (and any old name), also before adding a memory, to avoid duplicates. If a parent directory exists but its `memory/` is empty or missing, the memory may have moved to the server, where this session can read only its own project's. In that case, and whenever a folder's memory cannot be read, name the folder in the report; do not treat it as having none. If this session retired, renamed or moved a project, or put a site online or took one down, that folder's memory is probably outdated: record the needed changes as a to-do, and in the report ask the user to open a session in that folder to update it.
- Where a memory disagrees with the actual state, fix only those lines. Whole memories that are outdated and should go, and outdated ones unrelated to this project, go on the pending-decisions list with what you verified; do not state anything unverified as fact.

## 3. Git, branches and PRs

Do this for every repo on the stock-take list.

- Commit only files this session changed: `git add <paths>` for new files, then `git commit -- <paths>`, because the staging area may hold another session's files. Never use `git add -A`, `git add .`, `git commit` without paths, `--no-verify`, `--amend` or a force-push. Deal with files a commit hook changed.
- Before committing, check the path list (and the staging area with `git diff --cached --name-only`) for anything that should stay out of git: secrets, keys, `.env`, and files the project or user keeps out (for example CLAUDE.md, AGENTS.md, `.claude/`, handoff notes, memory files). Commit already tracked files (`git ls-files` lists them) as usual; do not add untracked ones.
- If the project says to ask before committing, put the files and what changed on the pending-decisions list and commit only after approval in step 6; instruction files such as CLAUDE.md count too. Files the project exempts from asking are committed as usual. Push only if the project instructions or the user say to, within any further limits the user sets (for example, ask first for a private repo).
- Worktrees or non-default branches that are neither merged nor pushed go on the pending-decisions list (merge, push, or leave).
- Check every other worktree in the project (`git worktree list`, plus unlisted folders under `.claude/worktrees/`): any unsaved changes, whether it is merged into the default branch, and whether any session in the app's list (archived included) uses it. If all three are clear, put it on the pending-decisions list for deletion with its local branch; report the rest with the reason.
- Check the state of any PR opened and report it.

## 4. Deploy

Only if CLAUDE.md or memory says to, with the project's commands, after confirming everything is committed.

If the project has a live version, check during this wrap-up which commit it runs, the way the project instructions describe, whether or not you deployed. Judge a website by the files its entry page (for example `index.html`) actually loads: deploys often overwrite without deleting, so old builds stay on the server. Report any difference from the latest commit.

## 5. Clean up

- Stop the servers, previews, background jobs and subagents this session started and confirm they stopped; where there is no list, match task IDs in the conversation against completion notices. Report how many you checked. Leave other people's processes, side sessions and the scratchpad alone.
- Look for leftover files, whoever created them: start at the top project folder and cover subfolders that are not git repos, folders named like backups or old files, gitignored files, and project and deploy directories on servers. For files no longer needed (finished reports and patches, backups, old versions, test leftovers), note what each is and why it can go, on the pending-decisions list. Skip files that documents reference or that CLAUDE.md or memory records as kept; list those recorded as "confirm before deleting".

## 6. Ask once

Skip if the list is empty. Otherwise sort by importance and list every item in one round of questions (split across several asked together if needed). The user may not remember the details, so write in plain words: what each item is, what doing it would change, and whether it can be undone.

Then act on the answers: before deleting a file, move anything unresolved in it into CLAUDE.md, and afterwards update notes that mention it. Files not picked are kept and recorded in CLAUDE.md (or memory if there is none) so later wrap-ups do not list them; record other items not picked as to-dos. If a decision turns up later or results from carrying out the answers (for example, a PR was just merged and its local branch can go), ask once more before the report.

## 7. Check and report

Whether the session can be archived depends only on whether anything would be lost, not on whether the work is finished. Before writing "Safe to archive this session.", confirm:

- `git status` is clean in every repo (apart from other sessions' files), and every process this session started has stopped.
- Every item on the stock-take list is handled or in the report.
- First list what is left undone (including anything untested, left for the user, or found outdated but not changed) and name the file or memory recording each item. Write down any you cannot place, because the report disappears with the conversation. State that git, the PR or the session list shows needs no separate record.

Start the report with the verdict: "Safe to archive this session.", or "Do not archive yet" with the reason (something exists only in this conversation, or must be handled first). Then a few lines, without retelling the process, marking judgments as tested or inferred:

- Which notes changed (with links; in a worktree, link to the same file in the main checkout), and which folder's memory you could not read
- Commit hashes and live version; where you looked for leftover files, how many you found, and which were deleted
- What was left: other sessions' files, unmerged branches, open PRs, side sessions still running, unfinished work (with where each is recorded)

End with anything that must be handled first, as one action the user can take right away. If there is none, do not repeat the verdict.
