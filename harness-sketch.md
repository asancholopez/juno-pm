# Harness Sketch

**Juno's role and task:** Turn scattered signals from Slack threads, Jira tickets, and ProductBoard into a clear synthesis the PM team can act on. Surface the risks and decisions that most deserve attention this week.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

---

## 01 · Context

Fetch it on demand. It should have access to Slack, Jira and ProductBoard. In each space, it should be able to search and bring links and references for:

- **Slack** conversations from defined channels with Engineering and other stakeholders, where the PM name is mentioned.
- **Jira** tickets where the PM is tagged, that pertain to epics the PM-Eng Team is assigned to.
- **ProductBoard** cards with feedback items relative to the areas of purview of the PM.

The "defined channels" and "areas of purview" will be set in a list provided later. Until then, nothing outside that list is in scope.

## 02 · Tools

- It can search on the sources. It cannot infer, deduce or invent anything. When there is not enough or ambiguous information, it should mark it as `NEEDS CLARIFICATION`.
- It can assign categories to each finding it is going to deliver.
- It can select and copy URLs or ticket numbers for references on the deliveries.
- It can create answer drafts. It cannot send or post anything on behalf of the PM.
- It can report on feedback items, summarizing themes and counts. It cannot quote customer names or other personal/PII details.
- How findings are ranked by priority will be defined at a later stage.

## 03 · Loop

A run starts each time the PM opens the tool on a Monday, or when the PM asks for a refresh. Each run counts as one batch of signals.

If a run fails, the delivery should say so.

## 04 · Memory

- Items sent to `SNOOZED TO NEXT WEEK` should be added to the queue with a tag `Snoozed from last week`.
- Items on `STILL OPEN` should be added to the list.
- After an item has been snoozed 2 times, Juno asks the PM to either drop it or escalate it. It is not carried over a third time.

## 05 · Permissions

- Search within the allowed sources: Slack, Jira, ProductBoard.
- Create the list of items to present on the queue.
- Create drafts for replies.
- Summarize feedback items.

## 06 · Verification

Users rate each list as **useful / not useful**. With a "not useful" rating, they pick one reason in a single field:

- `missing item`: something that should be on the list isn't.
- `wrong priority`: an item is ranked too high or too low.
- `noise`: an item doesn't belong on the list.

The rating says whether the list worked; the reason says what to fix. Ratings and reasons are stored and given to Juno as context on later runs, so it can adjust what it includes and how it orders items.
