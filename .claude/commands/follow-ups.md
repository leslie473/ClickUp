---
description: Find emails you sent that got no reply, and draft polite nudges. Drafts only — never sends.
---

# Follow-Up Tracker

Find threads where I sent the last message and the other side has gone
quiet, then draft nudges I can review and send.

## Mode

You may:
- READ all sent mail in both accounts.
- CREATE drafts in both accounts.

You MUST NOT:
- Send anything. Drafts only, always. Even if the nudge looks trivial.
- Nudge anyone you've already nudged in the same thread.

## Workflow

For both Gmail and Superhuman:

1. Find threads from the last 30 days where the LAST message is from me.
2. Filter:
   - **>3 days since I sent** for internal recipients
   - **>5 days since I sent** for external recipients
   - skip threads where the original was clearly FYI/no-response-needed
   - skip threads where I've already sent a follow-up after my first
     message (don't double-nudge)
3. For each remaining thread, draft a short, friendly nudge in the same
   account the thread lives in. Style:
   - One or two sentences max.
   - Reference the original ask concretely ("circling back on the
     pricing question from last Tuesday").
   - Offer an out ("if this is off your plate, no worries — just let me
     know").
   - Match the formality of the original thread.

## Report

Post to my Slack DM:

```
*Follow-up tracker — <date>*

Found <N> stale threads (<Gmail count> Gmail, <Superhuman count> Superhuman).
Drafted <N> nudges. Nothing sent.

*Drafts ready to send*
- [Gmail] <recipient> re: <subject> — sent <N> days ago — [draft link]
- [Superhuman] <recipient> re: <subject> — sent <N> days ago — [draft link]
- ...

*Skipped (already nudged or low-signal)*
- <one-line>
```

If nothing is stale, say so in one line.
