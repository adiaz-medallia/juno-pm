# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

[Pre-meeting briefing prototype](https://claude.ai/artifact/93JjgkXAZCFz79ZuGEK4U5)

_____

## What it demonstrates

The one flow this prototype proves: **before a recurring review, a PM sets a Slack channel and time window, reviews a generated brief of what changed, what's blocked, and what needs a decision, and selects the items to add to the agenda.**

Steps shown:

1. Set up: enter the channel, the meeting, and the "read since" date.
2. Brief: review the three sections (What changed, What's blocked, What needs a decision) with owner, impact, confidence, and source for each item, plus the ranked agenda candidates.
3. Agenda: toggle items in or out and see the draft agenda list update.

Doc input (added):
- The setup screen takes an optional agenda and notes doc link. The brief's sources line shows whether a doc was linked.
- The prototype does not read the doc's contents yet. The brief still uses only the Slack channel.

Not shown yet:
- The "Already covered" section, which lists suppressed topics with their source date and what would reopen them.
- A warning at the top of the brief when no prior notes were provided, because repeats are then possible.
- The "Decisions needed (owner)" and "NEEDS CLARIFICATION" footer.

_____

## Debrief

- **What worked:** The interface is clean and easy to follow. Adding a Slack channel, setting a time window, and choosing which topics go on the agenda all work in a clear, linear flow.
- **What broke / felt like a toy:** The brief can propose topics we already discussed in the previous meeting. The prototype only looks at the channel since the last meeting, so it has no memory of what was already covered, and it repeats old items.
- **What I'd change next pass, in priority order:**
  1. Add optional meeting notes from previous sessions as a second input, next to the Slack channel and time window. The brief would check those notes and leave out topics already discussed, so repeats stop showing up. The prototype now takes the doc link as an input, but it does not read the doc's contents yet.
  2. Add an "Already covered" section. Each suppressed topic shows its source date and what would reopen it, so the PM can override a wrong suppression. Without it, the PM can't tell a dropped topic from a missing one.
  3. Show a banner when no prior notes are provided, since repeats are then possible.
  4. Flag ambiguous items as NEEDS CLARIFICATION instead of guessing, and end with "Decisions needed (owner)".
  5. Flag any source older than 14 days as possibly stale, and show the agenda limit (default 5) as a control.
