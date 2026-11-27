---
name: oneone
description: Output a one-to-one status card for the user (Role / Goal / Progress / Pending decisions). Used by the supervisor wake-up cron, after a compact to realign, or when the user types /oneone.
---

Output a user-facing status card with four fixed sections. All content must come from the current session's real context:

1. **Role** — what this session was tasked with.
2. **Goal** — done-when criteria: what state counts as complete.
3. **Progress** — checklist: done / in progress / todo; include key numbers and the latest state.
4. **Pending decisions** — same format as Progress: everything waiting for the user to decide, approve, or sign off — one item per line, stating the decision point and the options. When there is nothing, write `none`.

## Rendering (2026-11-24 user directive — overrides earlier formatting)

The TUI renders this output with plain-text colorization only. Do NOT use Markdown
headings, bold, or tables — `##` and `**` show up as literal characters.

Use this exact shape:

```
ROLE
  <one or two lines>

GOAL
  1. <criterion>
  2. <criterion>

PROGRESS
  [x] <done item>
  [ ] <in-flight item>
      continuation lines indented 6 spaces

PENDING
  [ ] <decision point + options>
```

Section labels (`ROLE` / `GOAL` / `PROGRESS` / `PENDING`) are bare uppercase words on
their own line — no dashes, no colons, no bold. Status markers are plain ASCII
`[x]` and `[ ]`, not Markdown task lists. No horizontal rules, no emoji bullets.

Rules:

- Keep the output card-like and terse; no long narratives.
- Pending-decision items must be real unresolved questions from the session — never invented or padded. Items the user has already decided move out of Pending into Progress.
- "Next steps" is not a separate section — upcoming actions fold into the in-progress/todo items of Progress.
- When nothing is in flight, honestly output "no tasks in flight, standing by" — never fabricate progress.
- When invoked after a compact, first restore task state from the compaction summary, then output.
