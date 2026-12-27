---
name: group-review
description: Has two or three independent reviewers check a piece of work at the same time, each from the viewpoint of someone who would really use it or be hurt by it, then judges what they found and fixes what is real. Works on anything - a design, a plan, a document, a shopping list, a trip, code. Use when the user says "group review", "get a few perspectives on this", "have some agents check our work", "review this from different angles", or otherwise asks for more than one reviewer. Not for a single quick review or a plain bug hunt on a code diff.
---

Work looks right to whoever made it. Its worst mistakes show up when someone else tries to follow it, rely on it or pay for it. So send in those people.

For a plain bug hunt on a code diff, use the built-in `/code-review`. Use this when different viewpoints are wanted, on code or anything else.

## Pick the viewpoints

- Ask who will use this, depend on it, or be hurt if it is wrong. Make each reviewer one of those people, doing what that person would do. "The person following these steps in order" finds more than "check for clarity".
- Two or three is the default. Use more only if the work is large or the user asks.
- Overlap them on purpose. Whatever would hurt most if wrong should be looked at by at least two.

## Brief them

Run them in parallel, each starting fresh. Use a read-only or checker-style helper if there is one, otherwise a plain one. With no helpers, as in plain chat, take the viewpoints one after another and finish each before comparing any.

- **Give each one** its viewpoint, the goal, the real files, and the facts and decisions the user has already settled, so those are not reopened.
- **Hold back** your reasoning, your worries and the other reviewers' findings. A reviewer handed a theory tends to confirm it.
- **Ask them to try it, not just read it:** run it, do the sums, walk the steps, look things up. They change nothing.
- **Ask for** each problem with its evidence and what it would cause, worst first, then what they checked and found right, and what they could not check.

## Judge what comes back

Findings are leads, not verdicts. Confirm each against the real thing before acting, and drop the wrong and the fussy. Two reviewers hitting the same thing independently is a strong signal. Where they disagree, look hard: one of them has seen something.

## Fix or report

- **Fix** when it is our own work and the fix is in scope and can be undone. Then re-run the checks, because fixes break things that used to pass.
- **Only report** when the user asked just for a review, the work is someone else's, or the fix would change a decision the user made. Bring that last kind to them as a choice.

Finish with a short summary: what was caught, what changed, what is still uncertain, and what only the user can check. Do not paste in the reviewers' reports.
