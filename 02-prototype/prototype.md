# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

[Pre-meeting briefing prototype (Claude artifact)](https://claude.ai/artifact/93JjgkXAZCFz79ZuGEK4U5)

Note: this link is private to the owner until it is shared. It uses sample data only.

_____

## What it demonstrates

The one flow this prototype proves: **before a recurring review, a PM sets a Slack channel and time window, reviews a generated brief of what changed, what's blocked, and what needs a decision, and selects the items to add to the agenda.**

Steps shown:

1. Set up: enter the channel, the meeting, and the "read since" date.
2. Brief: review the three sections with owner, impact, confidence, and source for each item.
3. Agenda: toggle items in or out and see the draft agenda list update.

Not shown yet: reading the optional agenda and meeting-notes doc, and filtering out topics already covered in earlier meetings.

_____

## Debrief

- **What worked:** The interface is clean and easy to follow. Adding a Slack channel, setting a time window, and choosing which topics go on the agenda all work in a clear, linear flow.
- **What broke / felt like a toy:** The brief can propose topics we already discussed in the previous meeting. The prototype only looks at the channel since the last meeting, so it has no memory of what was already covered, and it repeats old items.
- **What I'd change next pass:** Add optional meeting notes from previous sessions as a second input, next to the Slack channel and time window. The brief would check those notes and leave out topics already discussed, so repeats stop showing up. The prototype has a doc field for the agenda and notes, but it does not read the doc yet, so this change is still to build.
