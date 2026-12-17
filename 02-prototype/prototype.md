# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

_The public share URL from your build tool. No share URL? A screenshot of the working flow is fine, the prompt is what is assessed._

[Juno PM · Monday triage prototype](https://claude.ai/artifact/GFAunXmaqUqWH129annDH9) (clickable page; private until shared). The same file is in this folder: [`juno-prototype.html`](juno-prototype.html), which opens in any browser.

Design canvas version (click Play to use it): [canvas](https://claude.ai/artifact/UzW21vBUovjsryCR8idXwy)

## What it demonstrates

_The one flow this prototype proves._

A RocketShip PM opens Juno at the start of the week and clears the queue Juno has built from Slack, Jira and ProductBoard. The queue is grouped into the four sections from the skill file (Top risks, Decisions needed, Emerging feedback trends, Needs clarification), plus contract or legal requests handed to a human PM.

For each item the PM sees the claim, its cited sources, why it is on the list, a suggested next step and a draft. They then decide: **Prioritize this week / Snooze / Delegate / Dismiss**, and Juno moves to the next open item. For decision items, the PM picks an option and Juno rewrites the draft to match. When every item is decided, the **week plan** screen lists the outcomes by bucket.

What the skill file's rules look like on screen:
- Every item names its source (Slack thread, Jira key, ProductBoard card).
- Ambiguous items are labelled NEEDS CLARIFICATION, and the draft is a clarifying question, not a guess.
- Customers appear only as themes, counts and ticket keys, never by name.
- Drafts are marked "not sent". The only output action is Copy draft (no Post or Send button).
- The contract request (ROCK-433) is handed off with no customer-facing draft.
- The trend item below the 3-note threshold (Dark mode, 1 note) is listed as left out.

All tickets, channels, cards and counts are fictional placeholders.

## Debrief

- **What worked:** _____
- **What broke / felt like a toy:** _____
- **What I'd change next pass:** _____
