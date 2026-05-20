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
3. Create a scheduled trigger (e.g. weekdays at 7:30am) whose prompt is:

   ```
   /morning-brief
   ```

That's it — each morning the session will wake up, run the workflow, and
post your brief to Slack.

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
- Google Calendar — today + tomorrow
- ClickUp — overdue, due today, stalled in-progress
- Slack — DMs and @mentions awaiting reply
