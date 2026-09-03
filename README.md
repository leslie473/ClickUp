# Priority Tools

A set of slash commands that run as Claude Code sessions to keep my day,
inbox, and tasks under control across Gmail, Superhuman, Google Calendar,
ClickUp, Slack, and GitHub.

## Commands

| Command | What it does | Suggested schedule |
| --- | --- | --- |
| `/morning-brief` | Publishes a designed HTML page (editorial style, see `.claude/templates/brief-style.md`) with headline, time bar, top three, overdue/due today, meeting prep, email review, data gaps. Pings your Slack DM with the link. Acts on low-stakes items, flags the rest. | Daily 9am |
| `/morning-act` | Reads the latest morning brief and walks the "Needs your call" items, asking you to confirm each. **Manual only** (interactive). | Manual |
| `/evening-wrap` | Publishes a designed HTML page (same style as the morning brief) with what shipped, what slipped, tomorrow's setup, drafts waiting, actions taken. Pings your Slack DM with the link. | Daily 6pm |
| `/event-prep` | Deep prep cards for today's meetings: attendees, recent threads, related ClickUp, talking points. | Manual or daily 8:30am |
| `/inbox-zero` | Aggressive label + archive sweep across Gmail and Superhuman; only `needs-reply` left in the inbox. | Manual (run mid-day) |
| `/slack-triage` | Finds threads where you're the bottleneck, drafts replies in-channel. | Manual |
| `/clickup-hygiene` | Finds orphaned / undated / stale / misplaced ClickUp tasks; auto-fixes obvious ones, reports the rest. | Weekly (Sunday 7pm) |
| `/brain-dump` | Reads new messages in your Slack self-DM starting with `dump:` and turns them into ClickUp tasks in your Inbox list. | Hourly or daily |
| `/weekly-review` | Recap of the last 7 days: shipped, throughput, where time went, themes. | Friday 4pm |
| `/follow-ups` | Finds emails you sent that got no reply; drafts polite nudges. **Never sends.** | Manual |

All commands live in [`.claude/commands/`](.claude/commands/). The
permissions that allow each command to act live in
[`.claude/settings.json`](.claude/settings.json).

## How it runs

This repo is opened as scheduled sessions on Claude Code on the web. Each
slash command above can be wired to its own trigger.

### Setup

1. In Claude Code on the web, open this repository.
2. Make sure the MCP servers for Gmail, Google Calendar, ClickUp, and Slack
   are connected to the environment.
3. Set up the morning schedule (see below).

### Scheduling

Scheduled triggers are configured in the Claude Code web UI, not in the
repo — there's no file in here that turns these into cron jobs.

1. Go to [claude.ai/code](https://claude.ai/code) and open this repo
   (`leslie473/ClickUp`).
2. Open the **Schedules** panel for the repo.
3. Create one trigger per command you want automated:

   | Trigger | Prompt | When |
   | --- | --- | --- |
   | Morning brief | `/morning-brief` | Daily 9:00 AM |
   | Evening wrap | `/evening-wrap` | Daily 6:00 PM |
   | Event prep | `/event-prep` | Daily 8:30 AM (optional) |
   | Brain dump intake | `/brain-dump` | Hourly or daily (DM yourself starting with `dump:`) |
   | ClickUp hygiene | `/clickup-hygiene` | Weekly, Sunday 7:00 PM |
   | Weekly review | `/weekly-review` | Friday 4:00 PM |

   For each: set the **branch** to `claude/morning-priority-tool-JiGmE`
   (or `main` once merged), and make sure Gmail, Superhuman, Google
   Calendar, ClickUp, Slack, and GitHub MCP servers are attached.

4. `/inbox-zero`, `/slack-triage`, and `/follow-ups` are best run
   manually when you want them — open the repo in the web UI and run
   the slash command in a new session.

To change a time, edit the schedule in the UI — prompts and permissions
live in this repo and don't need to change.

### Permissions

`.claude/settings.json` allows the agent to read, draft, send email,
create/update ClickUp tasks, move due dates, RSVP to calendar events, and
post to your Slack DM. It denies the few truly destructive actions:
`clickup_delete_task`, `trash_thread`, `mark_spam`. The guardrails on
what to send vs. draft live in the slash command prompt, not the
permission layer.

## Changing the autonomy level

Today: **full autonomy with guardrails** (see "Mode" section in
`.claude/commands/morning-brief.md`).

To dial back, tighten the rules in that file (e.g. "draft only, never
send") or add specific tools to the `deny` list in
`.claude/settings.json`.

## Sources covered

- **Gmail** — read, draft, send, label
- **Superhuman** — read, draft, send, update threads
- **Google Calendar** — read, RSVP, create/update events
- **ClickUp** — read, update due dates, create/move tasks, comment
- **Slack** — read all channels you belong to, post to your own DM,
  draft replies in other channels (never auto-posted)
- **GitHub** — read repo activity (used by `/evening-wrap` and
  `/weekly-review`)
