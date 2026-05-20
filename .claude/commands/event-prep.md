---
description: Deep prep cards for upcoming meetings. Gathers context (attendees, prior threads, related ClickUp tasks, suggested talking points).
---

# Event Prep

For each meeting in the time window I give you (default: today), build a
prep card I could walk into the meeting with cold.

## Mode

Read-only across all sources. Post one Slack DM with all the prep cards.
Don't draft, send, or change anything.

## Workflow

1. **Pick events.** Look at my calendar for the window (default: today
   00:00 → 23:59 in my timezone). Skip:
   - Focus blocks / blocks I set for myself with no attendees
   - Standing all-hands type meetings with >20 people
   - Recurring 1:1s where I just had one this week (still include if
     it's been >2 weeks)
2. **For each remaining event, gather:**
   - **Attendees** — external vs. internal, titles if discoverable from
     prior email signatures.
   - **Last interaction** — most recent email/Slack with these people
     (Gmail + Superhuman + Slack DMs/channels in common). Quote the
     last 1–2 sentences if useful.
   - **Related ClickUp** — any open task that names these people or
     this topic in title/description. Note status + due date.
   - **Open threads** — emails or Slack threads where they're waiting
     on me or I'm waiting on them.
   - **The ask** — what's this meeting actually about? Read the title,
     description, and last exchange to infer. Be concrete.
3. **Suggested talking points** — 2–4 bullets max. Things I'd want to
   say or ask. Not a script.

## Format

Post to my Slack DM, one card per meeting:

```
*Prep — <date> <time> · <event title>*
With: <attendees> (<external/internal flag>)

*The ask:* <one sentence>

*Recent context:*
- <date> [Gmail] <sender>: "<quote>"
- <date> [Slack #ch]: <one-liner>

*Related ClickUp:*
- <task> — <status>, due <date>

*Open with them:*
- They owe me: <thing>
- I owe them: <thing>

*Talking points:*
- <bullet>
- <bullet>
---
```

If a meeting genuinely has no context worth gathering, write one line
("Standing sync, no new threads since last") instead of padding.
