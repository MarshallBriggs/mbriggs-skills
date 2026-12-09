---
name: analysis-story-deck
description: Condense a long analysis session (conversation context, a growing multi-tab artifact, queries) into a user-led story, then a Claude Slides deck and a one-page PDF summary diagram. Use at the end of analysis work when the findings need to become something shareable.
---

# Analysis Story Deck

Use this skill at the end of a long analysis session. By then the conversation, a growing artifact with several tabs, and a set of queries hold far more than anyone else should have to read. The skill turns that into a short story the user can share in two forms:

1. A **Claude Slides** deck to present or page through.
2. A **one-page PDF diagram** someone can take in within 30 seconds.

The user owns the story. Claude's job is to:

- take stock of what the analysis already found
- get the numbers right
- organize the finds
- challenge the logic where it's weak
- build the outputs

## Ground rules

- **The user is the author.** Never reorder, cut, merge or reframe finds on your own. Offer changes as labelled suggestions ("Suggestion: …"), each with a one-line reason, and wait for a yes or no.
- **Numbers come from the source, not from memory.** Every figure in the deck must trace back to a query, a dbt model or an artifact tab that you can name.
  - Where a query can be re-run, refresh it rather than copying a stale number from earlier in the chat. Record the run date.
  - If a number can't be re-run or confirmed, mark it `[unverified]` and say so. Never estimate a value by reading it off a chart.
- **Sharpen the thinking.** At the story stage, act as a fair skeptic. Check for:
  - causality vs. correlation
  - sample size and time window
  - seasonality (compare like-for-like periods)
  - metric definitions and filters
  - mix shift
  - whether a find actually supports the headline it's attached to

  Raise only the 2–4 challenges that matter most. Ask rather than lecture.
- **Short gates.** Build nothing until the user approves the storyboard. Small, fast check-ins beat one big reveal.

## Phase 1 — Inventory: build the Finds Log

Start from what already exists. Don't ask the user to re-explain the analysis.

1. **Sweep the context.**
   - Re-read the conversation's analysis threads.
   - Open the analysis artifact and go through every tab (read_artifact / list_files / db_* tools as appropriate).
   - Note the queries, SQL, dbt models and Looker explores used.
   - If the analysis lives in an earlier chat, find it with the past-chats tools.
2. **Extract candidate finds.** Turn each distinct result into one entry in a running **Finds Log**:

| # | Find (one-sentence claim) | Key numbers | Source (tab / query / model) | Refreshed? | Caveats |
|---|---|---|---|---|---|
| F1 | Mobile checkout conversion fell after the paywall change | 4.1% → 3.2% | Artifact tab "Funnel", query `mobile_checkout_cvr` | Re-run 2026-12-09 | Only 4 weeks post-change |

3. **Refresh the numbers.** Re-run the queries behind the candidate finds, using whatever data tools the session has (connectors, Claude Code against Redshift or dbt, etc.).
   - If a refreshed number moved materially from the one in the conversation, flag it at the top.
   - If no data tool is available, ask the user to refresh the numbers or paste them, and mark each one accordingly.
4. **Show the log as a candidate list, not a story.** Expect 10–25 rows for a big session. Ask the user to:
   - add finds you missed (they can also send screenshots or dictate; split dictation into separate entries and keep their wording for each claim)
   - strike anything wrong or out of scope

Save the Finds Log to a file (`finds_log.md`) so it survives a long conversation. If the session has no file tools, keep it as a dedicated tab in the analysis artifact or in a message the user can scroll back to.

## Phase 2 — Frame the story (user-led)

Ask only what's still unknown, at most 3–4 questions at once:

1. **Audience:** who will see it, what they already know, and how technical they are.
2. **The ask or decision:** what should they do or believe afterwards?
3. **The one-sentence takeaway:** have the user say it in their own words first. Help tighten it if it's fuzzy, but don't replace it.
4. **Setting:** presented live or read alone, and roughly how many slides. Default to 6–10 main slides plus an appendix.

Then the user picks and orders the finds that carry the story. Most of the log should **not** make the main deck. Cutting is the point.

Offer structures only if the user asks or seems stuck:

- **SCQA:** Situation → Complication → Question → Answer.
- **Pyramid (answer first):** the headline conclusion, then 3 supporting pillars, each backed by finds.
- **Funnel or journey:** walk the stages in order and show where things break.

**Skeptic pass.** For the chosen storyline:

1. List the 2–4 strongest objections a sharp stakeholder would raise.
2. For each, ask the user to choose one:
   - (a) address it on a slide
   - (b) answer it in the appendix
   - (c) accept the risk
3. Flag any find carrying more weight than its evidence supports.
4. Flag any strong find the user left out, as a Suggestion.

## Phase 3 — Storyboard (approval gate)

Present a compact storyboard, one entry per slide:

```
1. Title — <deck title>, <subtitle / date>
2. <Action title: a full-sentence claim, ≤ ~15 words>
   Evidence: F1, F3 → chart: CVR by week, mobile vs desktop (rebuild from query)
   Speaker note: <1–2 lines>
...
N. Recommendation / next steps
Appendix: definitions, date ranges and filters, caveats, parked objections, extra charts
```

Rules:

- Every main slide title is an **action title** that states the conclusion. For example, "Mobile conversion dropped 22% after the paywall change", not "Mobile Conversion".
- One message per slide. A slide that needs two findings becomes two slides.
- Each slide lists the Finds Log IDs it uses.
- Answer first: the first content slide states the takeaway, unless the user chose a different structure.

Wait for explicit approval or edits, and iterate until approved.

## Phase 4 — Build the deck (Claude Slides)

The default output is a **Claude Slides artifact**.

1. Load the Artifact tools if needed. Make sure the Slides type is listed (`list_types`), then `create_from_type` with the Slides type once the storyboard is approved. Follow the instructions the type returns; they override anything here about layout and files.
2. **Charts:** rebuild them from the refreshed query results rather than screenshotting the analysis artifact. The rebuilt charts are crisper and consistent, and each one cites its source.
   - Before writing chart code, load the `dataviz` skill.
   - Use screenshots only for things that can't be rebuilt, such as a Looker visual the user specifically wants. Crop it and add a source line.
3. Every chart carries a small source line, e.g. "Source: Redshift `mobile_checkout_cvr`, refreshed 2026-12-09".
4. Keep text sparse: an action title plus at most 3 short supporting bullets, or one callout number.
5. Add speaker notes from the storyboard if the type supports them. If it doesn't, put them in a closing "Notes" section or tell the user.
6. Appendix: metric definitions, date ranges, filters, caveats from the Finds Log, and any objections parked there in Phase 2.
7. **Number check:** compare every figure in the deck against the Finds Log. Report any mismatch instead of silently fixing it.
8. Check visually only when the user asks, or when the Slides type's instructions say to (the `artifact-emulator` skill can screenshot it).

The deck exports to .pptx or PDF from the artifact. Build a .pptx file directly with the `pptx` skill only if the user explicitly asks for a PowerPoint file, or if no artifact tools are available (e.g. in plain Claude Code).

## Phase 5 — One-page PDF diagram

A single landscape page that tells the story without the deck. Default layout:

- **Top band:** the one-sentence takeaway, set large, plus an audience/date line.
- **Middle:** the 3–5 finds that carry the story, as connected boxes or a flow (cause → effect, or funnel stages), each with its headline number. Draw an arrow only where the story claims a real link.
- **Bottom band:** 2–3 recommendations or next steps, plus a one-line caveat.
- Use the same terminology, numbers and colors as the deck.

**How to build it:**

- **Preferred:** a Claude **Design** artifact (if the type is listed), one landscape artboard, exported to PDF.
- **Fallback:** a self-contained HTML/SVG page converted to a one-page PDF, using the `pdf` skill if needed. Check that it's exactly one page and readable when printed, and deliver it with SendUserFile.

Optionally, offer a PNG of the same page for Slack or email.

## Revisions

- When the user changes the story, update the Finds Log and storyboard first, then regenerate only the affected slides and the one-pager.
- Keep the user's latest wording for any titles they edited. Don't "improve" them back.
- If the underlying analysis gets new results later, add them to the Finds Log as new IDs. Don't rewrite old entries.

## Done checklist

- [ ] Every number in the deck traces to a Finds Log entry with a named source and a refresh status
- [ ] Every main slide has an action title (and speaker notes where supported)
- [ ] Each skeptic-pass objection is addressed, parked in the appendix, or explicitly accepted
- [ ] The one-pager is a single page and matches the deck's takeaway and numbers
- [ ] Unverified numbers are labelled as such, or there are none
