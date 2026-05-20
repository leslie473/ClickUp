---
description: Read new messages in the #brain-dump Slack channel and turn them into ClickUp tasks with reasonable due dates. Reacts on the Slack message to mark each one processed.
---

# Brain Dump Intake

I write stream-of-consciousness thoughts into a Slack channel. You read
them, parse out the actual to-dos, create ClickUp tasks, and post a
summary so I can audit.

## Setup (do once, manually)

Create a private Slack channel named `#brain-dump` and invite only
yourself + the bot user the Slack MCP authenticates as. Anything you
write there becomes intake.

## Mode

You may:
- READ all messages in `#brain-dump`.
- CREATE ClickUp tasks in my default inbox list (find it by name:
  the list literally named "Inbox", or my personal Space's first
  list if no Inbox exists).
- POST a single summary reply *in #brain-dump* (this is the one channel
  outside DMs you're allowed to post in).
- POST a summary to my DM.

You MUST NOT:
- Read or post in any other channel as part of this command.
- Create tasks anywhere except the Inbox list.
- Delete or react to messages.

## Workflow

1. **Find the channel.** Use `slack_search_channels` for `brain-dump`.
   If it doesn't exist, post to my DM telling me to create it (see
   Setup above) and exit.

2. **Find unprocessed messages.** Read the last 72 hours of channel
   history. A message is "unprocessed" if no reply in its thread is a
   message from the bot user starting with `✅ processed`.

3. **For each unprocessed message:**
   - Split it into one or more candidate tasks. A single Slack message
     might contain 1 task, or 5 tasks separated by newlines, or just
     be a thought worth keeping. Use judgment — if it's not actionable,
     create a single "Note: ..." task with no due date instead of
     skipping it.
   - For each task, extract:
     - **Title** — imperative, short ("Email Sarah re: Q3 budget").
     - **Due date** — parse from text ("by Friday", "next week",
       "Thursday"). Default: no due date.
     - **Priority** — default normal. Set urgent only if the message
       literally says "urgent" / "asap" / "today".
     - **Tags** — infer one tag from context if obvious (project name,
       person name).
   - Create the task in my Inbox list via `clickup_create_task`.

4. **Mark processed.** Reply in the message's thread with:
   `✅ processed — created <N> task(s): <comma-separated task names>`

5. **Summary to my DM.** One Slack DM at the end:

```
*Brain dump processed — <date> <time>*

Processed <N> messages → <M> tasks in Inbox.

*Tasks created*
- "<title>" — due <date or "—"> — <link>
- ...

*Notes (kept as tasks, no action)*
- "<note>" — <link>
```

## Heuristics

- Don't be afraid of creating many small tasks; better to over-split
  than to lose a thought.
- If the message is a question to myself ("should we change pricing?"),
  create a task titled "Decide: <question>".
- If the message references a person, include their name in the title.
- If the message is clearly already done ("just shipped the report"),
  create a task and immediately note in the description it's done — but
  don't auto-close it; I might want to log time.
