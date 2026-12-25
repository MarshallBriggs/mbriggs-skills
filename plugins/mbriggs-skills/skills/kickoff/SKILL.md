---
name: kickoff
description: End-of-session hand-off. Saves the live state where the repo keeps it, then opens the next session with a short brief, or prints a paste block where it cannot. Use when the user says "kickoff", "give me a kickoff for a new chat", "hand this to a new session", or the session is wrapping up with work left over.
---

**First:** if this repo has its own kickoff skill (`.claude/skills/kickoff/SKILL.md` in the repo root), read it and follow it instead of everything below. Say in one line that you did.

The repo's file carries the state between sessions. The brief only points the next session at it and names the task.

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
- **No file:** do not invent one. Put the state into the brief's Facts instead, and say so in the closing line.

Committing the file follows the repo's normal branch flow. This skill never pushes or opens a pull request by itself.

## 3. Write the brief

One brief per work stream. Exactly these five headings, in this order:

```
Read first: <the state file, plus the one or two files or issues the task depends on>
Goal: <the task, in one or two sentences>
Facts: <branch, worktree path, what is already done, numbers or decisions the task needs>
Done looks like: <the checkable end state, and where the session stops and reports>
Not in scope: <what to leave alone, including files another running session owns>
```

Target 6 to 12 lines per brief.

The brief carries the task and its facts only. Standing rules (how to talk to the user, branches, tests, subagents) live in CLAUDE.md and skills, and a fresh session already loads them. If a rule seems needed in the brief, say in one sentence which file it belongs in instead, and offer to put it there.

## 4. Open the next session

The user should not have to copy anything. Look for a tool that starts a session (`start_session`; it may need loading first).

- **The tool is there and the user asked for this hand-off:** start the session, with the brief as its prompt. Asking for a kickoff is the go, so do not ask again.
- **The tool is there but this hand-off was your idea:** propose it, so the user gets a card to tap.
- **No such tool, or the start fails:** print the brief in one fenced block to paste, and say in one line why.

When starting it:

- Use a fresh session, not a copy of this conversation. Open it in the project's own folder.
- If the state file is not committed, the new session must share this folder. A separate worktree would not contain the file.
- Several work streams: start together only those that touch different files. For the rest, start the first and list the others in the state file, or in the first brief if there is none.
- Never start the same work stream twice. Do not carry on with that work here afterwards.

Do not print the brief as well when a session was started.

## 5. Close

Two lines at most: what was started (with a link if the tool gives one) or that a card or block is waiting; then which file was updated (or that none exists) and whether it is committed.
