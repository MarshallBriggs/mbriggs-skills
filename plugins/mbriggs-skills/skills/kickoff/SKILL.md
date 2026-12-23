---
name: kickoff
description: End-of-session hand-off. Saves the live state where the repo keeps it, then prints one paste block for a fresh session. Use when the user says "kickoff", "give me a kickoff for a new chat", "hand this to a new session", or the session is wrapping up with work left over.
---

**First:** if this repo has its own kickoff skill (`.claude/skills/kickoff/SKILL.md` in the repo root), read it and follow it instead of everything below. Say in one line that you did.

The repo's file carries the state between sessions. The paste block only points the next session at it and names the task.

## 1. Read the live state

Run these read-only commands from the repo root. Their output is the evidence; the session's memory is not.

- `git status --short` and `git branch --show-current`
- `git for-each-ref --format='%(refname:short) %(upstream:track)' refs/heads` (branches ahead of their remote)
- `git worktree list`
- `git log --oneline -10`
- `gh pr list --state open` (only if the repo has a GitHub remote and `gh` works)

Where the live state disagrees with what the session believes (a branch thought merged, a pull request thought closed), the live state wins. Write the disagreement down in one line.

## 2. Write the state where the repo keeps it

Find the file: the status or next-steps file the repo's CLAUDE.md names (for example `STATUS.md`). If CLAUDE.md names none, look for `STATUS.md` or `docs/process/next-steps.md`.

- **File found:** read it first. Update it in its own section order. Keep anything marked as declined or waiting on the user unless it is done or they said so. Add: what this session finished, what is unfinished and on which branch, uncommitted or unpushed work, and the next task.
- **No file:** do not invent one. Put the state into the block's Facts instead, and say so in the closing line.

Committing the file follows the repo's normal branch flow. This skill never pushes or opens a pull request by itself.

## 3. Print the paste block

One fenced block per work stream. Exactly these five headings, in this order:

```
Read first: <the state file, plus the one or two files or issues the task depends on>
Goal: <the task, in one or two sentences>
Facts: <branch, worktree path, what is already done, numbers or decisions the task needs>
Done looks like: <the checkable end state, and where the session stops and reports>
Not in scope: <what to leave alone, including files another running session owns>
```

Target 6 to 12 lines per block.

The block carries the task and its facts only. Standing rules (how to talk to the user, branches, tests, subagents) live in CLAUDE.md and skills, and a fresh session already loads them. If a rule seems needed in the block, say in one sentence which file it belongs in instead, and offer to put it there.

## 4. Close

One line: which file was updated (or that none exists), and whether it is committed.
