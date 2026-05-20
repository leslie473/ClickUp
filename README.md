# Morning Priority Tool

A scheduled Claude Code session that reads across email, calendar, ClickUp,
and Slack each morning, decides what matters most, and posts a prioritized
briefing to your Slack DM. It also creates Gmail drafts for messages that
need a reply.

## What it does

- **Reads** Gmail, Google Calendar, ClickUp, and Slack via their MCP servers.
- **Replies** to low-stakes email directly; drafts (does not send) anything
  sensitive, ambiguous, or customer/legal/financial.
- **Adjusts** ClickUp due dates and **creates** new ClickUp tasks from
  signals in email/Slack/calendar when the action is obvious.
- **Delivers** a briefing to your Slack DM that lists everything it did
  (so you can reverse anything) and everything it deliberately didn't.

## How it runs

This repo is meant to be opened as a scheduled session on Claude Code on the
web. The schedule runs the `/morning-brief` slash command defined in
[`.claude/commands/morning-brief.md`](.claude/commands/morning-brief.md).

### Setup

1. In Claude Code on the web, open this repository.
2. Make sure the MCP servers for Gmail, Google Calendar, ClickUp, and Slack
   are connected to the environment.
3. Set up the morning schedule (see below).

### Scheduling (daily at 9am)

Scheduled triggers are configured in the Claude Code web UI, not in the
repo — there's no file in here that turns this into a cron.

1. Go to [claude.ai/code](https://claude.ai/code) and open this repo
   (`leslie473/ClickUp`).
2. Open the **Schedules** (a.k.a. Scheduled triggers) panel for the repo.
3. Create a new schedule with:
   - **Branch:** `claude/morning-priority-tool-JiGmE` (or `main` once
     merged) — the branch must contain `.claude/commands/morning-brief.md`
     and `.claude/settings.json`.
   - **Time:** `9:00 AM` in your timezone, repeating **daily** (switch to
     Mon–Fri if you don't want weekend briefs).
   - **Prompt:** `/morning-brief`
   - **MCP servers:** Gmail, Google Calendar, ClickUp, and Slack all
     attached to the trigger's environment.
4. Save. The first run will fire at the next 9am.

To change the time, edit the schedule in the same UI — the prompt and
permissions live in this repo and don't need to change.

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

- Gmail — unread / flagged in last 48h
- Superhuman — unread / split-inbox / important in last 48h
- Google Calendar — today + tomorrow
- ClickUp — overdue, due today, stalled in-progress
- Slack — DMs and @mentions awaiting reply
