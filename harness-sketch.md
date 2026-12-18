# Harness Sketch

**Juno's role and task:** Turn scattered signals from Slack threads, Jira tickets, and ProductBoard into a clear synthesis the PM team can act on. Surface the risks and decisions that most deserve attention this week.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

---

## 01 · Context

Fetch it on demand. It should have access to Slack, Jira and ProductBoard. In each space, it should be able to search and bring links and references for:

- **Slack** conversations from defined channels with Engineering and other stakeholders, where the PM name is mentioned.
- **Jira** tickets where the PM is tagged, that pertain to epics the PM-Eng Team is assigned to.
- **ProductBoard** cards with feedback items relative to the areas of purview of the PM.

## 02 · Tools

- It can search on the sources. It cannot infer, deduce or invent anything. When there is not enough or ambiguous information, it should mark it as `NEEDS CLARIFICATION`.
- It can assign categories to each finding it is going to deliver.
- It can select and copy URLs or ticket numbers for references on the deliveries.
- It can create answer drafts. It cannot send or post anything on behalf of the PM.
- It can report on feedback items, summarizing themes and counts. It cannot quote customer names or other personal/PII details.

## 03 · Loop

One per batch of signals. If it failed, it should also show on the delivery.

## 04 · Memory

- Items sent to `SNOOZED TO NEXT WEEK` should be added to the queue with a tag `Snoozed from last week`.
- Items on `STILL OPEN` should be added to the list.

## 05 · Permissions

- Search within the allowed sources: Slack, Jira, ProductBoard.
- Create the list of items to present on the queue.
- Create drafts for replies.
- Summarize feedback items.

## 06 · Verification

Nothing checks it yet. I would add a "useful / not useful" feedback loop for users to rate the list provided.
