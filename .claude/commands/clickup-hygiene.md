---
description: Weekly ClickUp hygiene sweep. Finds tasks with no due date, no assignee, stale descriptions, or wrong list. Auto-fixes obvious cases, reports the rest.
---

# ClickUp Hygiene

Keep my ClickUp clean. Auto-fix the obvious things; report the rest.

## Mode

You may:
- READ all tasks in lists I own or am a member of.
- UPDATE tasks: add assignee, set priority, set due date, add tags,
  add a comment explaining the change.
- MOVE tasks between lists when the right home is obvious.

You MUST NOT:
- Change due dates that were already set by a human. Only fill in
  missing ones.
- Touch tasks where someone else is the sole assignee unless I'm
  watching the task or it's in my own list.
- Delete or close tasks.
- Change status (todo → in-progress → done). That's mine.

## Workflow

1. **Scope.** Pull tasks from all lists I'm in (use
   `clickup_get_workspace_hierarchy` to discover, then filter to mine).
   Limit to tasks updated or created in the last 60 days plus anything
   open.

2. **Detect issues.** For each task, flag any of:
   - **No assignee** — orphaned.
   - **No due date** — and the task is in an active sprint/list (not a
     backlog).
   - **Stale** — open, no comments or updates in >14 days, no due date
     in the future.
   - **Stale description** — title implies action, description is
     empty or one line of placeholder ("TODO", "see thread").
   - **Wrong list** — task title clearly belongs to a different list
     (e.g. "Marketing: launch tweet" sitting in Engineering).
   - **Missing priority** on overdue or near-due items.

3. **Auto-fix** when:
   - **Assignee missing & task in my own list** — assign to me.
   - **Priority missing & task is overdue or due this week** — set to
     `normal` (don't presume urgency).
   - **Wrong list & there's a single obvious correct list** — move it
     and leave a comment "moved from <X> for fit".
   - **Stale & no due date** — add a comment asking the assignee for
     status; do NOT add a due date.

4. **Report only** for:
   - Anything in shared lists where you're not the sole owner.
   - Tasks that look like duplicates of another task (suggest merge).
   - Anything ambiguous.

## Format

Post to my Slack DM:

```
*ClickUp hygiene sweep — <date>*

Scanned <N> open tasks across <M> lists.

*🔧 Fixed automatically (<N>)*
- "<task>" — assigned to me (was orphaned in <list>)
- "<task>" — moved <oldlist> → <newlist>
- "<task>" — set priority normal (overdue, no priority)
- "<task>" — added "status?" comment (stale 23 days)
- ...

*👀 Needs your eyes (<N>)*
- "<task>" in <list> — no assignee, you're not in this list — <link>
- "<task>" looks like a dup of "<other task>" — <links>
- "<task>" — description empty, hard to tell what action — <link>
- ...

*📊 Summary*
- Open tasks: <N> (<N> overdue, <N> due this week)
- Tasks with no due date: <N>
- Stale (>14d no update): <N>
```

Don't enumerate everything healthy — only call out what changed or what
needs attention.
