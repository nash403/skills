---
name: challenging-ticket
description: "Challenge a ticket before it's built: compare its start states with the state it projects to find holes in its rules and acceptance criteria, grill me on its why, then patch it until it reads clear. Use when I ask to challenge, critique, poke holes in, tighten or improve a ticket, a story or a written need."
---

Each step waits for my yes, and nothing reaches the tracker without it.

1. **Read** the ticket whole and what it links to. Flag each ticket it depends on that isn't built yet; when one blocks nearly all of it, recommend challenging that one first.
2. **Map the states**, for yourself: for each start state the need can meet (data present or absent, statuses, permissions, items in flight), the state the ticket projects. Each pair it leaves open is a hole.
3. **Flag** what to change, each with a kebab-case id and where it sits (rule or criterion tag, else a quote):
   - **Unstated precondition**: the need only holds from some start states, unnamed.
   - **Missing or vague rule**: another start state would end in an error or an inconsistency once built, or leave an agent facing an ambiguity. Same for a criterion that can't be checked or misses a branch.
   - **Thin why**: an important reason is missing or doesn't hold.
   - **Noise**: a rephrasing, a rule stated twice, a mention that confuses more than it clarifies.
   - **Cryptic reference**: an id, name or link left unexplained, for a reader without the outside context.

   Output, in the conversation's language: one or two lines to put me back in context, then only the findings, each as the change, then why in plain words a newcomer gets at a glance. A replacement is a `diff` block, an addition a translated "Addition:" line then the new text quoted, a removal one line naming what goes; ticket text stays in the ticket's language. Group the changes that share a reason. Never recap the ticket or list what it leaves out. End with one question, worded so my yes keeps every finding as you recommend it: which ones I want to adjust or drop.
4. **Grill** with `grilling` on the findings as I left them: does each reason hold for the user, is each hole real. Recommend an intermediate ticket when the holes are big enough to stand alone.
5. **Patch** the agreed findings: additions, removals, corrections, typos, references spelled out. Keep the ticket's structure and language, word new content with `ticket-conventions`, show each change as in step 3.
6. **Score** the agreed version out of 10, for yourself only: concision, neutral product voice, precise instructions, unambiguous conditions and branches, references a newcomer can follow. Score the page as read by someone who missed this conversation. Below 8, rerun steps 2 to 5 on it, aiming for 9; at 8 or more, tell me it's ready.
