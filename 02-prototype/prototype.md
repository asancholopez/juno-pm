# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://htmlpreview.github.io/?https://github.com/asancholopez/juno-pm/blob/claude/gallant-noether-pz94o1/02-prototype/juno-prototype.html

_____

## What it demonstrates

A RocketShip PM opens Juno at the start of the week and clears the queue Juno has built from Slack, Jira and ProductBoard. The queue is grouped into the four sections from the skill file (Top risks, Decisions needed, Emerging feedback trends, Needs clarification), plus contract or legal requests handed to a human PM.

For each item the PM sees the claim, its cited sources, why it is on the list, a suggested next step and a draft. They then decide: Prioritize this week / Snooze / Delegate / Dismiss, and Juno moves to the next open item. For decision items, the PM picks an option and Juno rewrites the draft to match. When every item is decided, the week plan screen lists the outcomes by bucket.

What the skill file's rules look like on screen:

Every item names its source (Slack thread, Jira key, ProductBoard card).
Ambiguous items are labelled NEEDS CLARIFICATION, and the draft is a clarifying question, not a guess.
Customers appear only as themes, counts and ticket keys, never by name.
Drafts are marked "not sent". The only output action is Copy draft (no Post or Send button).
The contract request (ROCK-433) is handed off with no customer-facing draft.
The trend item below the 3-note threshold (Dark mode, 1 note) is listed as left out.
All tickets, channels, cards and counts are fictional placeholders.

_____

## Debrief

- **What worked:** Grouping items as cards under the skill file's sections (Top risks, Decisions needed, Emerging feedback trends, Needs clarification, plus Handed to human PM). Clicking a card opens it on the right without losing your place in the queue. That kept the flow "scan, open, decide, next" instead of jumping between Slack, Jira and ProductBoard. The skill file's guardrails showed up on screen instead of staying rules on paper
- **What broke / felt like a toy:** The Delegate action was unclear. It changes the item's status to "Delegated" but doesn't ask to whom. It records no owner or due date and produces nothing the PM can hand over, so the item disappears from the queue with no follow-up. The same happened with Snooze. Nothing says when/if the item will come back.
- **What I'd change next pass:** adding more clarity in what each action does before the button is clicked: 
-- Delegate asks for an owner and an optional due date. It then rewrites the draft as a handoff message to that person ("Can you take ROCK-412? Context: …"), and the week plan lists who owns what.
-- A one-line description under each button, e.g. "Snooze: returns to your queue Mon 21 Dec" or "Dismiss: removed from this week, kept in history".
-- A short confirmation after each decision, with an Undo, so the PM trusts that nothing was lost when the queue moves on.
-- Lastly and maybe... make explicit why items are in this order. Show the urgency/imporance behind each item, such as days waiting or a deadline, so "what first" is explicit rather than implied by the list order.
