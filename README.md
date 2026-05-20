# Morning Priority Tool

A scheduled Claude Code session that reads across email, calendar, ClickUp,
and Slack each morning, decides what matters most, and posts a prioritized
briefing to your Slack DM. It also creates Gmail drafts for messages that
need a reply.

## What it does

- **Reads** Gmail, Google Calendar, ClickUp, and Slack via their MCP servers.
- **Creates** email drafts (does not send) for items that need a reply.
- **Proposes** ClickUp changes (new due dates, new tasks) in the briefing —
  doesn't apply them automatically.
- **Delivers** the briefing as a Slack DM to yourself.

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

`.claude/settings.json` pre-allows the read-only MCP calls plus
`create_draft` (Gmail) and `slack_send_message` (so the brief can be posted),
and explicitly denies anything that would send mail, mutate ClickUp, or
trash threads. That way the scheduled run goes through without prompting
but can't take destructive action.

## Changing the autonomy level

Today: **digest + drafts only**.

To let it actually apply ClickUp changes (move due dates, create tasks),
remove the relevant `clickup_*` entries from the `deny` list in
`.claude/settings.json` and update the "Mode" section in
`.claude/commands/morning-brief.md` to authorize those actions.

To let it actually send email replies, remove `send_draft` from the deny
list — but consider doing this only for specific labels, not blanket.

## Sources covered

- Gmail — unread / flagged in last 48h
- Google Calendar — today + tomorrow
- ClickUp — overdue, due today, stalled in-progress
- Slack — DMs and @mentions awaiting reply
