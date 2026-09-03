# Brief Page Style Guide

Every morning brief and evening wrap is published as an editorial-style
HTML Artifact (see `.claude/commands/morning-brief.md` and
`evening-wrap.md`). This file is the shared visual spec.

## Feel

Restrained, editorial, print-magazine. Reads in under 60 seconds. Never
looks like a dashboard.

## Page structure (in order)

1. **Meta line** — `<Weekday>, <Month Day, Year> · refreshed <h:mm AM/PM>`
   (small, muted, no border).
2. **Headline** — one bold serif sentence with the day's key number in
   an accent color. Examples:
   - "About **11.25 hours** committed, Leslie, but only 6.5 open
     between meetings. Something has to move. First meeting: Standing
     Call with Michelle at 4:30 PM."
   - "**7 tasks** shipped today, but three of tomorrow's five have no
     estimate — worth 15 minutes tonight."
   The number(s) go in the accent color; the rest is near-black.
3. **Time bar** — horizontal stacked bar with segments per category
   (Client / Business / Volunteer / Personal), a "5 hr focus" tick
   marker if relevant, and a legend row of colored dots + labels +
   hours.
4. **Callout line** — one italic muted sentence flagging the most
   important overall constraint (e.g. "Overdue + due today: 15 tasks.
   10 of them have no ClickUp estimate — those hours are my guess
   (marked est.).").
5. **YOUR DAY** — two columns, Today and Tomorrow. Each row: `TIME
   RANGE   Event`. Grey out finished events (times before "refreshed"
   time on today's column). All-day items go under the columns in one
   short line.
6. **TOP THREE TODAY** — three numbered tasks. Each shows title (bold),
   a row of pill tags (Overdue/Client/High/Urgent/etc.), an icon +
   list name + hour estimate, and one italic muted line of "why".
7. **OVERDUE** — numbered list. Header shows total estimate hours right-
   aligned. Each item: title, pill row, list name + hours. Truncate
   after ~13 items and add a muted "Plus N older items..." footnote.
8. **DUE TODAY** — same shape as Overdue. Header shows total hours.
   Sub-header row shows category dots + hour breakdown.
9. **START SOON SO YOU'RE NOT RUSHED** — 3–5 items for the next 2–4
   days that need prep. Shows due date under each.
10. **EMAIL REVIEW** — top ~8 threads worth a look, then a "N
    newsletters/notifications skipped" line. Each thread: subject
    (bold), pill row (Important / Reply thread), sender + timestamp,
    two-line preview (grey).
11. **DATA GAPS** — one or two paragraphs listing tasks with missing
    estimates and items still sitting in "idea"/Inbox status. Muted.
12. **Footer** — one line, centered, muted: "Read-only view of ClickUp,
    Google Calendar and Gmail (N active tasks scanned). Reload to
    refresh." Followed by a `<details>` "Debug log".

Evening wrap uses the same skeleton with different sections: what
shipped, what slipped, tomorrow setup, drafts waiting, actions taken.

## Design tokens

Define these as CSS custom properties on `:root`. Light theme is the
canonical look; keep a dark override for the theme-aware reader.

```css
:root {
  --bg: #F1EBDF;           /* warm cream */
  --panel: #F5EFE4;        /* card cream */
  --ink: #1B1613;          /* near-black serif ink */
  --muted: #7B7368;        /* metadata grey */
  --rule: #D9D0BF;         /* hairline dividers */
  --accent: #B54A1C;       /* burnt orange for key numbers */
  --accent-soft: #E7B79A;  /* soft orange for backgrounds */

  --cat-client: #2E5A8A;   /* blue */
  --cat-business: #9A6C2F; /* warm brown */
  --cat-volunteer: #4A8A55;/* green */
  --cat-personal: #7B4A8A; /* purple */

  --pill-overdue-bg: #F8D9CE;
  --pill-overdue-fg: #A63A18;
  --pill-urgent-bg: #F4C7C0;
  --pill-urgent-fg: #9A2A1C;
  --pill-high-bg: #EFD2A6;
  --pill-high-fg: #7A4A0B;
  --pill-important-bg: #F8CFC5;
  --pill-important-fg: #A03323;
  --pill-neutral-bg: #E5DECC;
  --pill-neutral-fg: #4A423A;

  --serif: "Playfair Display", "Iowan Old Style", "Palatino Linotype",
           Georgia, serif;
  --sans:  "Inter", -apple-system, "Segoe UI", Roboto, sans-serif;
}

:root[data-theme="dark"],
:root:not([data-theme="light"]) {
  /* keep light — this is a print-style page. If you must dark-mode,
     invert bg to #1A1712, ink to #EFE7D8, keep accent. */
}
```

## Typography rules

- Body copy: `--sans`, 14–15px, `--ink`, 1.5 line-height.
- Section headers ("YOUR DAY", "TOP THREE TODAY", "OVERDUE" etc.):
  `--sans`, 12px, letter-spacing 0.14em, uppercase, `--muted`.
- Headline sentence: `--serif`, ~34–40px, weight 700, `--ink`.
- Numeric emphasis inside headline: `<strong style="color:var(--accent)">`.
- Muted metadata rows (senders, timestamps, "0.25 hr est."): `--muted`,
  slightly smaller (12–13px), italic where noted.
- Pill tags: 11px sans, uppercase off, 4px×10px padding, 4px radius.
  Use the pill-* tokens for color pairs.

## Layout

- Outer page has ~48px horizontal padding on desktop, ~24px on mobile.
- Max content width 780px, centered.
- Cards have `background: var(--panel)`, radius 4px, thin `var(--rule)`
  borders separating rows.
- Numbers on left of each numbered list item (01, 02, ...) rendered as
  `<span>` in `--muted`, 12px, sans, with wider tracking.
- Section separators: 1px `--rule` line, generous vertical space.

## Icons

Use small emoji or a single-glyph SVG icon in front of the list name in
each task row (e.g. 📊, 📅, 📁, ✉︎). Keep them muted — the design does
not rely on them.

## Publishing

- Publish via the Artifact tool. `favicon`: `☕` for morning, `🌙` for
  evening.
- Title (browser tab / gallery card): "Morning brief — <weekday>" or
  "Evening wrap — <weekday>".
- Description (subtitle on gallery card): the headline sentence,
  stripped of markup.
- Redeploy to the same URL each day (path stable per weekday? no —
  each day gets its own file so you can go back). File paths:
  `.claude/artifacts/brief-YYYY-MM-DD-morning.html` and
  `-evening.html`. Commit and push each one after publishing — the
  repo's stop hook requires no untracked files, so these are tracked,
  not scratch.
