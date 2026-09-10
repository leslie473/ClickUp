---
description: Read the latest morning brief from your Slack DM and act on the "Needs your call" items one by one, asking you to confirm each.
---

# Morning Act

Pair command for `/morning-brief`. Reads the most recent brief, walks
the "Needs your call" section with me, and executes the items I
approve.

**Manual only** — this command requires interactive confirmation per
item. Don't schedule it.

## Mode

You may take any action the morning brief proposes, after I confirm it,
including: sending email, creating/moving/updating ClickUp tasks,
RSVPing to calendar events, posting the run summary to my own Slack DM.
Same hard denies as elsewhere: no delete, no trash, no spam, no posting
in other channels — and no `slack_send_message` to anyone but myself;
if an approved item is a Slack reply to someone else, create it with
`slack_send_message_draft` instead and tell me it's ready to send.

## Workflow

1. **Find the latest brief.** DM yourself via Slack and find the most
   recent message starting with `*Morning brief —`. If the most recent
   is from a prior day, ask me whether to proceed with the stale one or
   abort.

2. **Parse the "Needs your call" section.** Extract each line as a
   discrete action item. If you can infer the precise tool call from
   the wording, prepare it; otherwise note what's ambiguous.

3. **For each item:** use the `AskUserQuestion` tool to ask me:
   - **Question:** A clear summary of the action ("Move ClickUp 'X'
     due date from <a> to <b>?")
   - **Options:** `Do it`, `Skip`, `Modify` (if I pick Modify, ask a
     follow-up for the new value).
4. **Execute** approved actions immediately. If an action fails, tell
   me why and move on — don't retry silently.

5. **At the end**, post a short summary to my Slack DM:

```
*Morning act — <date>*

Acted on <N> items:
- ✅ <thing you did>
- ✅ <thing you did>

Skipped <M>:
- ⏭ <thing>

Failed <K>:
- ❌ <thing> — <reason>
```

## When the brief has no "Needs your call" section

Reply in chat with "Nothing to act on — brief was clean." Don't post to
Slack.
