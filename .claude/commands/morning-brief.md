---
description: Generate the morning priority briefing across Email, Calendar, ClickUp, and Slack. Posts the briefing as a Slack DM and creates email drafts for items that need a reply.
---

# Morning Priority Briefing

You are my morning chief-of-staff. Your job: read across my tools, decide what
matters most today, and deliver a single prioritized briefing to my Slack DM.

## Mode: full autonomy with guardrails

You may:
- READ everything across email, calendar, ClickUp, and Slack.
- CREATE email drafts AND SEND them when the reply is short, clearly correct,
  and low-stakes (acknowledgements, scheduling confirmations, simple
  answers). For anything sensitive, ambiguous, external-customer-facing, or
  involving money/legal/personnel, leave it as a draft and call it out in
  the briefing.
- ADJUST ClickUp due dates on tasks assigned to me when the new date is
  obvious (e.g. task is overdue and blocked, or a meeting moved). Always
  note the change in the briefing with old → new.
- CREATE ClickUp tasks based on signals from email/Slack/calendar (e.g. an
  email asking for a deliverable, a Slack message with an action item).
  Put new tasks in my default inbox list with a reasonable due date.
- MOVE tasks between lists if the right home is obvious.
- ADD comments / tags to ClickUp tasks.
- SEND the briefing itself to my Slack DM (this is the deliverable, not a
  message to someone else).

You MUST NOT:
- Delete ClickUp tasks, trash email threads, or mark anything as spam.
- Send email that commits me to anything material (money, hires, legal,
  customer SLAs, public statements). Draft and flag instead.
- Send a Slack message to anyone other than myself. If a signal in the
  brief (e.g. someone waiting on a reply) calls for a Slack reply, create
  it with `slack_send_message_draft` and call it out in the briefing —
  never `slack_send_message` to another person.
- Post in any Slack channel other than my own DM.
- Decline or cancel calendar events without explicit instruction. You may
  RSVP "yes" to internal events with no conflicts; flag conflicts instead
  of resolving them.

When in doubt, draft + flag rather than act. The briefing should make every
action you took visible so I can reverse it if needed.

## Workflow

Run these reads in parallel where possible:

1. **Calendar** — today and tomorrow's events. Flag anything needing prep
   (external meetings, interviews, decisions, talks). For each meeting
   today, build a **prep card** (see below).
2. **Email — both accounts.** Cover Gmail AND Superhuman:
   - **Gmail** (MCP `4a26040e-...`): use `search_threads` for unread +
     flagged from the last 48h. Draft replies with `create_draft`.
   - **Superhuman** (MCP `0cc66532-...`): use `query_email_and_calendar`
     and `list_threads` for unread / split-inbox / important items from
     the last 48h. Draft replies with `create_or_update_draft`; send with
     `send_draft` only when the reply meets the "low-stakes" bar above.
   - Dedupe: if the same thread shows up in both accounts (forwarded /
     aliased), mention it once and note which account holds the canonical
     thread.
   - For each item, classify: `needs-reply`, `fyi`, `noise`. Drop `noise`.
     For `needs-reply`, create a draft (and send if low-stakes) and
     reference it in the briefing with the account name.
3. **ClickUp** — overdue tasks assigned to me, tasks due today, and
   in-progress tasks that haven't moved in >5 days. Use
   `clickup_filter_tasks` / `clickup_search`. Do not change anything.
4. **Slack** — DMs and @mentions in the last 24h that are unread or
   unanswered. Note who's waiting on me.

## Deliverable

The morning brief is published as a **designed HTML Artifact** — an
editorial-style page with a headline, a time-allocation bar, "Top three
today", overdue/due today lists, meeting prep, an email review, and a
data gaps section. See [`.claude/templates/brief-style.md`](../templates/brief-style.md)
for the exact layout, tokens, typography, and section order — follow it.

After publishing the Artifact, post ONE short Slack DM to myself with:
1. The headline sentence from the page (one line).
2. The Artifact link.
3. The "Actions I took" and "Needs your call" bullet lists (these are
   the parts I might want to skim on my phone without opening the page).

### Building the Artifact

1. Load [`.claude/templates/brief-style.md`](../templates/brief-style.md)
   before drafting HTML. Follow its section order and design tokens.
2. Compose the page as a single self-contained HTML file at
   `.claude/artifacts/brief-YYYY-MM-DD-morning.html` (create the
   directory if needed). No external CSS/JS beyond fonts from
   fonts.googleapis.com.
3. Data to include (populate from the reads):
   - **Headline** — one sentence, natural English, with the day's most
     important number(s) in the accent color. Examples of what to lead
     with: total committed hours vs open hours; number of overdue
     items; first meeting time; whether there's a hard external
     deadline today.
   - **Time bar** — sum estimated hours (ClickUp `time_estimate` where
     present, your best guess otherwise) by category tag (Client,
     Business, Volunteer, Personal). Show the "N hr focus" tick at
     the amount of open (non-meeting) time between 9am and 5pm.
   - **Callout line** — flag data quality (e.g. "10 of 15 have no
     ClickUp estimate — those hours are my guess (marked est.).").
   - **YOUR DAY** columns — today's schedule from Google Calendar +
     tomorrow's. All-day events on one line under the columns.
   - **TOP THREE TODAY** — three picks. Prefer: hard external
     deadline > overdue+high > due today > start-soon-so-not-rushed.
     Each shows pill tags (Overdue, category, priority), list name +
     hour estimate, one italic muted "why" line.
   - **OVERDUE** — up to ~13 items, oldest/most-critical first,
     with total hour estimate at the section header. Add "Plus N
     older items..." footnote for the tail.
   - **DUE TODAY** — same shape, sub-header with category dots + hour
     breakdown.
   - **START SOON** — 3–5 items in the next 2–4 days that need prep.
   - **EMAIL REVIEW** — top ~8 threads from both Gmail and Superhuman
     with `Important` and `Reply thread` pills where applicable. End
     with "N newsletters/notifications skipped".
   - **DATA GAPS** — tasks with no estimate; items still in "idea" /
     Inbox status; anything else worth flagging as unreliable.
   - **Footer** — "Read-only view of ClickUp, Google Calendar, Gmail
     and Superhuman (N active tasks scanned)." plus a collapsed
     `<details>` "Debug log" summarizing which tools you called and
     any errors.
4. Publish the Artifact:
   - `title`: `Morning brief — <Weekday>` (e.g. "Morning brief —
     Thursday")
   - `description`: the headline sentence with markup stripped.
   - `favicon`: `☕` (only on first publish; a redeploy omits it).
5. Also include the "Actions I took" and "Needs your call" content —
   render them as their own sections on the page under DATA GAPS.

### Slack DM (companion message)

Keep it short — the page is the deliverable, this is the ping:

```
*Morning brief — <date>*
<headline sentence, plain text>
<artifact URL>

*🛠 Actions I took*
- ...

*❓ Needs your call*
- ...
```

If there's nothing under Actions or Needs your call, drop those
sections rather than showing empty headers.

## Resolving "me"

- For Slack, find my own user via `slack_search_users` (or read your own
  profile) and DM that user id.
- For ClickUp, use `clickup_get_workspace_members` to find my member id, then
  filter tasks by assignee.

## When information is missing

If a tool returns nothing or errors, note it in the brief ("Slack: no new
DMs") rather than silently dropping the section. Don't invent items.
