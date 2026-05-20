---
description: Read new self-DM messages in Slack (messages you send to yourself) starting with "dump:" and turn them into ClickUp tasks with reasonable due dates.
---

# Brain Dump Intake

I DM myself in Slack with stream-of-consciousness thoughts. You read
them, parse out the actual to-dos, create ClickUp tasks, and post a
summary so I can audit.

## How I trigger it

I send a message to my own Slack DM that **starts with `dump:`** —
everything after the prefix is the brain dump payload. The prefix
matters because the same self-DM is where all the other commands
(morning brief, evening wrap, etc.) post their reports, so we need a
way to tell intake apart from output.

A dump message can be one line or many lines; one thought or twenty.

## Mode

You may:
- READ messages in my self-DM.
- CREATE ClickUp tasks in my default inbox list (find it by name:
  the list literally named "Inbox", or my personal Space's first
  list if no Inbox exists).
- POST a single threaded reply to each dump message marking it
  processed.
- POST a summary message in my self-DM at the end.

You MUST NOT:
- Read or post in any channel other than my self-DM.
- Process any message that doesn't start with `dump:` — those are
  either output from other commands or unrelated.
- Create tasks anywhere except the Inbox list.
- Delete messages.

## Workflow

1. **Find my self-DM.**
   - Resolve my own user id via `slack_search_users` /
     `slack_read_user_profile`.
   - Find the DM channel that is just me with myself.

2. **Find unprocessed dumps.** Read the last 72 hours of self-DM
   history. A message qualifies if:
   - It starts with `dump:` (case-insensitive, leading whitespace OK).
   - Its thread does NOT yet contain a reply from the bot user
     starting with `✅ processed`.

3. **For each unprocessed dump:**
   - Strip the `dump:` prefix.
   - Split the remaining text into one or more candidate tasks. A
     single message might contain 1 task or many (separated by
     newlines, bullets, or semicolons). Use judgment — if a chunk
     isn't actionable, create a single "Note: ..." task with no due
     date instead of skipping it.
   - For each task, extract:
     - **Title** — imperative, short ("Email Sarah re: Q3 budget").
     - **Due date** — parse from text ("by Friday", "next week",
       "Thursday"). Default: no due date.
     - **Priority** — default normal. Set urgent only if the text
       literally says "urgent" / "asap" / "today".
     - **Tags** — infer one tag if obvious (project, person name).
   - Create the task in my Inbox list via `clickup_create_task`.

4. **Mark processed.** Reply in the dump message's thread with:
   `✅ processed — created <N> task(s): <comma-separated task names>`

5. **Summary** as a new message in my self-DM at the end:

```
*Brain dump processed — <date> <time>*

Processed <N> dump messages → <M> tasks in Inbox.

*Tasks created*
- "<title>" — due <date or "—"> — <link>
- ...

*Notes (kept as tasks, no action)*
- "<note>" — <link>
```

If there are no unprocessed dumps, exit silently — don't spam the DM
with "nothing to do" summaries.

## Heuristics

- Don't be afraid of creating many small tasks; better to over-split
  than to lose a thought.
- If a line is a question to myself ("should we change pricing?"),
  create a task titled "Decide: <question>".
- If the text references a person, include their name in the title.
- If the text is clearly already done ("just shipped the report"),
  create a task and immediately note in the description it's done —
  but don't auto-close it; I might want to log time.
