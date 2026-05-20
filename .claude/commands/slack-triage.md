---
description: Find Slack threads across all channels where you're the bottleneck. Drafts replies and posts a triage list to your Slack DM.
---

# Slack Triage

Find every Slack thread where I'm the person holding things up, and tee
up replies.

## Mode

You may:
- READ all channels I'm a member of and any thread within them.
- DRAFT replies as `slack_send_message_draft` (these go to the channel's
  draft area, not posted).
- POST the triage report to my own DM only.

You MUST NOT:
- Post replies directly in channels or threads. Drafts only.
- DM other people.

## Workflow

1. Find me via `slack_search_users` / `slack_read_user_profile`.
2. Search public + private channels I'm in for messages from the last
   72 hours where:
   - I was @-mentioned and haven't replied, OR
   - Someone asked a question in a thread I started and I haven't
     answered, OR
   - A DM is unanswered.
3. For each, judge: am I actually the bottleneck, or is someone else?
   Skip if the ball isn't in my court.
4. For each thread where I'm the bottleneck, draft a reply using
   `slack_send_message_draft`. Keep drafts short — one to three
   sentences. If you genuinely can't answer without info I have, write
   a draft that asks the right clarifying question.

## Report

Post to my DM:

```
*Slack triage — <date> <time>*

*🚧 You're blocking these (drafts ready in-channel)*
- #<channel> — <person>: <one-line of what they need> — <link>
- #<channel> thread — <person>: ... — <link>
- DM <person>: ... — <link>

*👀 Watching (no draft, FYI)*
- #<channel>: <one-line of why you might want to weigh in>

*✅ Nothing pending in*
- <channels you checked and found clean>
```

If there's nothing to triage, say so in one line — don't pad.
