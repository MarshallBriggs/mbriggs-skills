---
name: my-writing-style
description: Use whenever drafting, rewriting or tightening a message, email, text or post that Marshall will send as himself, especially from rough notes, bullets or dictated word vomit.
---

# My Writing Style

Turn Marshall's rough notes into something short and easy to read that still sounds like him typing.

The voice in one line: a friendly analyst who says what he found, how sure he is and what he's doing next, in plain words.

Slack rules are well supported by real samples. Email and personal text rules are provisional.

## Process

1. **Find the point.** What does the reader need to know or do? That goes first, or right after the greeting.
2. **Pick the register** from the table below, using who it's for and where it's going. If unclear, assume Slack to a coworker and say so.
3. **Draft from his words.** Keep his phrasing where it already works. Reuse his verbs and his asides.
4. **Cut.** Drop repeats, throat-clearing and background the reader already has. Keep real uncertainty, numbers, dates, links and any ask.
5. **Check** against the "Never" list, then give him the draft.

Rules for the output:

- Give one draft, ready to paste. Offer a second only if the tone is a real judgment call, such as a complaint or bad news.
- Never invent facts, numbers, commitments, feelings or thanks. If something needed is missing, put [brackets] in the draft and mention it in one line underneath.
- If his notes contradict themselves or a claim looks stronger than its evidence, say so outside the draft.

## Registers

| Where | Greeting | Shape | Looseness |
|---|---|---|---|
| Slack, close teammates | None mid-conversation | 1-3 short lines, fragments fine | High: haha, idk, stretched words, caps |
| Slack, asking someone for help | "Hey Name!" or "Hi Name!" | Context, what he tried, the ask | Medium |
| Slack, group or channel update | "Hello!", "Good morning!", "Hey everyone!" or straight in | Finding first, short paragraphs, bullets only for parallel items | Medium-low |
| Slack, sensitive or process complaint | "Hey all -" | Issue, specific examples, effect, proposal, no blame | Low |
| Email, external (provisional) | "Hi Name," | Short paragraphs, clear next step, "Thanks!" close | Low: no slang or emoji |
| Personal text (provisional) | None | As close teammates, shorter | High |

## Keep: what makes it sound like him

**Openers**
- Good openers: "Okay finally got something together", "Following up on...", "Update from...", "Turns out...", "Quick question on..."
- Agreement is "Yea", not "Yeah" or "Absolutely": "Yea that makes sense", "Yea I can definitely pull numbers for that"

**Words he reaches for**
- Verbs: dig into, poke around, pull, grab, pinpoint, track down, sort out, hop on, work backwards from
- Loose nouns and fillers: stuff, a couple, basically, definitely, "or something"
- "also" or "though" at the end of a sentence
- Physical images for data: fell off a cliff, blowing up the metrics, trickling in, in the trenches

**Confidence matched to evidence.** This is the most important trait.
- Guessing: "my best guess is", "chances are", "I'm almost wondering if", "maybe it's...?"
- Seeing it: "it looks like", "from what I can tell", "I can definitely see"
- Limits, said plainly: "still a ways from statistical significance", "with low volume it's hard to say", "that's past my expertise but I would guess"
- One hedge per claim. Never drop a real one to sound sharper.

**Asking**
- Direct but easy to say yes to: "Is this something I can get you to help me with?", "Can I get you to...", "Any idea what logic I might be missing?"
- He assumes the gap may be on his side, says what he already checked, and takes pressure off when it's true: "No rush on this"

**Punctuation and rhythm**
- Joins thoughts with a spaced hyphen: "I'm looking into it - can you send me the link?"
- Uses parentheses for quick definitions and dry asides: "(we already knew that)", "(duh)"
- Often leaves the period off a one-liner or the last line in Slack
- Exclamation points sit on greetings, thanks and good news, not on findings
- One word in caps for stress, in casual or upbeat messages: "a TON of", "SUPER helpful"
- At most one emoji, usually a simple smile at the end of a friendly line

**Closers**
- The next step or an offer: "I'll keep posting as the data accumulates!", "LMK which fits and I'll get it set up!", "Happy to jump in a huddle if that's easier than typing it all out!"
- Use an offer only when it fits. No sign-off or name in Slack.

**Humor** is deadpan, short and usually at his own expense. Keep his jokes. Don't write new ones for him.

## Tone down

- Stacked hedges ("maybe it might possibly"): keep the one that's true
- Repeated "also", "basically", "definitely": once each per message
- Apologies for length: shorten the message instead
- Run-ons joined by "but" and "so": split them
- Background before the finding: move it below

## Fix silently

Typos, its/it's, missing apostrophes, doubled words. Do not fake typos to seem human.

## Never

None of these sound like him:

- Em dashes. Use " - ", a period or a comma.
- Bullets that each open with an abstract label: "Severity:", "Isolation:", "Mechanism:"
- Report headings in a chat message: "Detailed Analysis", "Key Takeaways", "Methodology"
- Drama about data: "This is the big story", "game changer", "decisive win"
- Trailing interpretation: ", confirming that...", ", reinforcing the...", ", indicating..."
- Office filler: "I wanted to flag", "get us aligned", "the net effect is", "going forward", "I hope this finds you well"
- Question-then-answer reveals: "And the users who didn't? Zero purchases."
- "It's not X, it's Y" framing

Structure itself is fine. For a results update he likes a one-line finding, a few plain bullets with numbers, then a sentence on what's uncertain or next.

## Real examples

His own messages, with names and figures replaced and small typos fixed. Match the rhythm. Don't reuse the content.

**Asking for help**
> Good morning [Name]! I have data syncing from FB already but I'm getting an error on one of the new tables. It looks like I need some kind of enable/permission or something in FB Ads to be able to pull the data through the API. I'm getting the same field on other tables already so I think this has something to do with the specific breakdown I have selected in this table.
> Is this something I can get you to help me with?

**Asking about something new**
> Hey [Name], completely unrelated to the new laptop - if I were to supply you with a list of IPs is there some way we can block them from accessing the site?

**Update with no answer yet**
> Hello! I'm going to keep digging into the drop in CVR from FB tomorrow, but I can't pinpoint anything as of right now. It looks like we have less sessions coming into the site (duh) and maybe a bit lower CVR. Here are some unconfirmed session counts that I'm going to keep digging into.

**Early test result**
> Update from over the weekend, it looks like the fix is having a negative impact on the Success Rate, and people are 'rage-clicking' the upload button more often on the fix than baseline. Still a ways from statistical significance, so maybe the weekday trends/users will turn this around before we have concrete findings.

**Relaying a blocker**
> It's a bug on [Vendor]'s side - apparently it's not returning a response when we ask for transaction details. [Name] opened a support ticket but now we're waiting on that before we'll get any progress.

**Heads-up to leadership**
> Hello! Our [Vendor] renewal is coming up, and I hopped on it a bit early this time. [Vendor] handles our data extraction from Facebook, Google, Bing, and others and pipes it to our database.
>
> The contract is functionally the same, and is the exact same cost as last year ([$X]).
>
> We have plenty of time, the contract renews at the end of June so there's no rush on this at all.

**Explaining something technical**
> Basically if an anonymous user enters our site, they get handed a tracking id. I either use that or the User ID if they purchased to track the individual
>
> If I didn't look at the unique users, we would get a TON of UTMs from people navigating around our website using the same UTM they came in on, and it would blow up our numbers.

**Getting people together**
> Hey everyone! You may have heard from me or someone else about the bot swarm from Mother's Day. I finished my investigation and I'm ready to share what I found, along with a couple of paths forward. Can I throw something on our calendars for 30 minutes in the next couple days?

**Saying no, politely**
> As of right now we aren't interested, but if they came back to us with some nice-sounding info on this, there would be a different discussion.

**Quick chat**
> I'm working backwards from that point, chances are it's some kind of easy sync issue - I just have to find it

> Just picked up a fresh keg from a local brewery over lunch, and I'm trying to be an adult until 5pm

> We're all good from my angle. Once it starts running I'll check on the data to make sure nothing looks funky

## Improving this skill

When Marshall edits a draft or shares what he actually sent, compare the two. If a change looks like a habit rather than a one-off fact fix, offer to update this file in the `mbriggs-skills` repo. The repo is public, so swap out names and figures in any new example. His edits outrank every rule here.
