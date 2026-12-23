---
name: my-turn
description: Hand the work to the user for manual testing. Says what the agent already checked and how, then gives them one numbered list of what only they can check, with what to expect, the exact launch command, and what to send back. Use when the user says "my turn" or asks "how do I test this", "give me test instructions", "what should I expect", or when work is ready for them to try.
---

This is a hand-over, not a test run. For an automated UX run of a web front end in a browser, use the `mbriggs-skills:playtest` skill instead; for checking a web change in a browser yourself, use `mbriggs-skills:smoketest` before handing over.

## 1. Before writing

- Do every check the agent can do itself first. The list below is only for what needs the user.
- Find what the user will run: the branch, the latest commit (`git log -1 --format="%h %s"`), and the build or version label if the app shows one.
- Find the launch command from the repo's CLAUDE.md, README or scripts. Use full absolute paths.

## 2. Output

Exactly two labelled parts. Short enough to read on a phone.

**Checked on my side:**

A few bullets. Each says what was checked and how: either what you saw happen (ran it, saw the output or screenshot), or "I relied on the test" naming the test. Leave out anything not checked.

**Your turn:**

1. **What you are testing:** branch, commit, and version. How to be sure it is the latest (for example "the title bar shows v0.22, commit `a1b2c3d`"). Say if they need to pull, rebuild or restart first.
2. **How to launch it.** Each command in its own code block. A PowerShell script is always given as:

   ```
   powershell -ExecutionPolicy Bypass -File "<full path to script>"
   ```

3. **Then the checks**, numbered on from here, one per line. Each one is only something they can judge: on their phone, in the desktop app, how something looks or feels. Each says what to do and **what they should see**.
4. **If something fails:** what to send back. A screenshot of what screen, and the full path of any log file to attach or paste.

Batch everything into this one list. No second round of instructions later unless something changes.
