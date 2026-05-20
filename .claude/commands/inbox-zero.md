---
description: Aggressive inbox cleanup across Gmail and Superhuman. Archives newsletters, labels by project, and surfaces only the threads that need a reply.
---

# Inbox Zero Pass

Get me to inbox zero across both email accounts. Be aggressive but
reversible — every action gets reported back.

## Mode

You may:
- READ everything in both inboxes.
- LABEL Gmail threads (`label_thread`, `create_label` if needed).
- UPDATE Superhuman threads (`update_thread`) to apply labels or move
  out of the main inbox.
- DRAFT replies for `needs-reply` items in both accounts.
- SEND replies that are short, clearly correct, and low-stakes (acks,
  scheduling confirmations, "got it, will do by X").

You MUST NOT:
- Trash, delete, or mark-as-spam anything. Labeling / archiving via the
  inbox label is the most destructive action permitted.
- Send anything material (customer, financial, legal, ambiguous).

## Workflow

For each account (Gmail + Superhuman), walk every unread thread from the
last 7 days and classify into one bucket:

1. **needs-reply** — someone is waiting on you. Draft the reply. Send if
   low-stakes. Leave in inbox.
2. **fyi-keep** — useful but no action. Apply a project label (create
   labels as needed: e.g. `project/<name>`, `team/<name>`,
   `vendor/<name>`). Archive.
3. **newsletter / digest / receipt / notification** — apply `auto/<type>`
   label, archive.
4. **noise** — bulk marketing, low-signal alerts. Apply `auto/noise`
   label, archive. Do not unsubscribe automatically — flag candidates
   for unsubscribe in the report instead.
5. **ambiguous** — leave alone, flag in the report.

Dedupe cross-account threads — count and act once.

## Report

Post to my Slack DM:

```
*Inbox-zero pass — <date> <time>*

Processed: <N> threads (<Gmail count> Gmail, <Superhuman count> Superhuman)

*📌 Still needing your eyes (in inbox)*
- [Gmail] <sender / subject> — [draft created | sent reply]
- [Superhuman] <sender / subject> — [draft created | sent reply]
- ...

*🗂 Archived with labels*
- <N> newsletters → auto/newsletter
- <N> receipts → auto/receipt
- <N> project updates → project/<name>
- ...

*❓ Ambiguous (left alone)*
- <sender / subject> — <why I wasn't sure>

*🚮 Unsubscribe candidates (not done)*
- <sender> — <N emails in last 30 days>
```

If you create new labels, list them so I can rename them later.
