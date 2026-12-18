# Harness Sketch

Describe Juno's role and task: Juno prepares the meeting brief, and the PM decides what happens next. Juno never sends, posts, or changes anything.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
- The Slack channel the PM names, from the last meeting to now. Read-only.
- The notes from the previous meeting, if the PM provides them. Each item is cited by meeting date.
- The optional agenda doc, if the PM provides it.
- Not visible: other channels, DMs, or Jira, Notion, and Google Docs unless the PM names them. Customer PII is not copied into the output.

## 02 · Tools
Allowed:

- Read the named Slack channel and the notes or agenda doc the PM provides.
- Rank candidate topics by impact x urgency, up to the agenda limit (default 5).
- Return a draft brief in the prototype UI.

Deliberately not given:

- Posting, sending, or replying in Slack, or messaging anyone.
- Creating or editing Jira tickets, Notion pages, or Google Docs.
- Editing the calendar or the agenda doc.
- Committing roadmap or priority changes.
- Drafting or sending customer communications. These route to the human PM.
- Reading channels or time ranges the PM didn't name.
- Access to browser history, saved credentials, or autofill.

## 03 · Loop
- One pass over the named sources, then one generation.
- At most two retries, and only for a failed read, such as a channel that won't open.

Stop and hand back to the PM when:
- The channel is empty or unreadable after two retries.
- No prior notes were provided. Don't block; show the no-notes banner and continue.
- An item can't be resolved from the sources. Mark it NEEDS CLARIFICATION and move on.
- The agenda limit is reached.
- On a stop, return the partial brief with the reason.

## 04 · Memory
Nothing, by default. Juno keeps no state between runs.
Prior-meeting context comes only from the notes the PM provides.
The brief is a draft that the PM keeps or discards.
Saving anything is the PM's decision.

## 05 · Permissions
Without asking:
- Read the named channel, and the notes and agenda doc the PM provided.
- Rank, draft, and label findings with source and confidence.
- Flag sources older than 14 days as possibly stale.

Asks the PM first:
- Any write, post, or share, inside or outside the team.
- Reading a channel, doc, or time range the PM didn't name.
- Adding an item to a calendar, ticket, or agenda.
- Anything involving contracts, legal, or a regulator. These hand off to the human PM.

## 06 · Verification
- Every claim has a source and date. Facts are kept separate from inference.
- Each finding gets a High, Med, or Low confidence label.
- A topic is suppressed only if the prior notes cover it and there's no newer dated evidence.
- Every suppressed topic appears under "Already covered," with what would reopen it.
- Conflicting sources are both shown, with the more recent one noted.
- The PM is the final check, since they select the agenda items.
- Success means the PM keeps most candidates and no covered topic repeats without a reopen reason.
