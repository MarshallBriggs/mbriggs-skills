---
name: bedtime
description: The user is going to sleep and wants the work in this conversation to keep going unattended until it is done, with no questions and no stopping, picking up again after each 5-hour usage limit resets. Use when the user types /bedtime, or says "keep working overnight", "run this while I sleep", "continue without me", or "I'll check in the morning".
---

The user is leaving. From now until they write again, nobody answers questions. A run that stalls on a question wastes their whole night. The user can keep or reverse your picks in the morning, so decide, write it down, and keep going.

Anything they typed after `/bedtime` (a goal, a stop time, a limit they are lifting) overrides the defaults below. A goal they name is the night's finish line: for example "get these two branches joined so I can test them together in the morning" means the queue is whatever gets them to that one testable branch, and the morning report opens with whether they have it. The repo's own rules (its CLAUDE.md) also win over these defaults.

## 1. Set up (a few minutes, then start working)

1. **Work out the night's queue** from this conversation: the jobs in order, and what "ready for them to test" looks like. If the plan is already written in the repo, use that. Do not widen the scope.
2. **Write the run file** in the repo, where the repo keeps status or plans (otherwise `docs/bedtime-run.md`). It holds: the mandate (this skill's rules in five lines, plus anything they said tonight), the queue, the job in flight with its branch, and the decision list. It is the restart record: a session that lost its memory must be able to carry on from this file alone. Keep it current as jobs finish.
3. **Leave their PC settings alone.** Do not ask the app to keep the PC awake or change any power, sleep or app setting for the run.
4. **Set one recurring wake-up** (`CronCreate`, every 30 minutes). Its prompt says: this is a scheduled prompt, not the user typing; read the run file and carry on; restart any helper that died; never wait on the user; the limits in section 3 still hold; when the queue is finished, write the morning report and delete this wake-up.
5. **Tell them in three lines or fewer** what will run tonight, where the work will land, and what they will find in the morning. No question in it. Then begin.

Only if something makes the whole night impossible without them (a login, a purchase), say so in that message, once, and carry on with everything else.

## 2. Through the night

- **Never stop to ask.** Pick the default that fits how they have decided before. Where it is cheap, add a dial or switch so they can change it later.
- **Use the budget.** Run independent jobs side by side with the usual helpers; the main session orchestrates and reviews.
- **Usage limits.** When the 5-hour limit hits, work pauses; nothing can run through it. The app sends its own "limit has reset, please continue" message when the window reopens, and the wake-up is the backup. On either one: read the run file, check which helpers were cut off, and resume each one (same helper, told to check `git status` first). Do not rebuild what is already on a branch.
- **Skip polish.** Cosmetic problems and flaky checks get one line in the run file, not a hunt, unless polish is tonight's job.
- **Stay quiet.** No heartbeats overnight. A wake-up that finds nothing changed replies with one line.
- **Queue finished early?** Have a fresh helper check the finished work, and fix what it finds. Then stop. Do not invent new work.

## 3. Limits that hold all night

Unless they lifted one in this conversation:

- Work on branches. Bring finished jobs together on **one** branch they can test everything from.
- Nothing is merged into the main line. Nothing is pushed. No branch or work folder is deleted.
- Nothing visible or audible on their PC: no app or game windows, no sound, no mouse or screen control. Headless checks only.
- No spending, no sign-ins, nothing sent to anyone.

## 4. The decision list

Log only what would have warranted a decision from the user. Not routine engineering choices. Two kinds, kept as two short lists:

**Things they will see or feel.** Numbers, behaviours, looks, anything they have to live with. One line each: what you picked, the other choice, how to reverse it.

**Strategy choices.** Where there was more than one real way to attack a problem and the pick shapes what comes after. The model case: enemies approaching a location along planned routes instead of plain pathfinding. The user should know these were chosen on purpose, and may not have the technical context you do, so each entry teaches as it reports, in plain words and a few lines:

- The problem, as they would notice it in the game or app.
- The approaches you weighed, each described by what it does, not what it is called (the name goes in parentheses after).
- Which one you picked and why, and what it makes easier or harder later.
- How hard it is to change course: a switch, a day's work, or a rebuild.

Think these through before building, not after. When a strategy choice is expensive to undo, prefer the approach that keeps the other door open, and say so.

Aim for lists they can read in a few minutes; do not pad them.

Keep a second short list, "Questions waiting", for things a default could not settle.

## 5. Morning report

When the queue is done, or when they write ("I'm awake", "where are we at"), delete the wake-up and report. Save the same text next to the run file. Short enough for a phone, in this order:

1. **Short version**: is tonight's goal met, in one or two sentences.
2. **Try it**: the one branch, the commit, and the launch command, following the `my-turn` skill (PowerShell scripts in the `-ExecutionPolicy Bypass -File "<full path>"` form).
3. **Built overnight**: a few bullets.
4. **Checked on my side** / **Your turn**: as the `my-turn` skill lays out.
5. **Not done / known, not fixed**.
6. **Strategy choices**, then **decisions you may want to reverse**: numbered, as in section 4.
7. **Questions waiting**: numbered.
8. One line confirming nothing was merged to the main line or pushed (or what was, if they lifted that).
