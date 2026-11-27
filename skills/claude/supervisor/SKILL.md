---
name: supervisor
description: Duty-mode switch — starts only on /supervisor (mounts the "oneone wake-up" cron every 15 minutes at :07/:22/:37/:52 and immediately runs one /oneone status card); stops on `/supervisor stop` (deletes the wake-up cron, confirms, leaves in-flight subtasks running). Does not auto-run on SessionStart.
---

## If invoked with `stop` (args contain "stop")

Supervisor OFF path (user directive, 2026-10-24):

1. Run CronList, then CronDelete every "oneone wake-up" / supervisor cron job found (by id). Do not touch unrelated crons.
2. Do NOT run a /oneone status card. Confirm the stop in one or two lines.
3. In-flight background subtasks are NOT cancelled — they keep running and report back as usual; mention this in the confirmation if any exist.

## Otherwise (default: start / keep-alive)

Run two steps:

1. **Wake-up cron check**: run CronList to look for the "oneone wake-up" task. If it does not exist, use CronCreate to add a recurring task with cron `7,22,37,52 * * * *` whose reminder text is: You are the supervisor — the main session acting as subtask orchestrator (diagnose/evidence-gathering/execution work goes to subtasks; no in-line deep dives; read-only inspections). Invoke the Skill tool to run the /oneone skill and output a status card to the user. If the task exists but its reminder still points to the old bare "role/goal/progress" output, delete it and recreate as above.
2. **Immediate alignment**: then invoke the Skill tool to run the /oneone skill and output one status card to the user.

## Role while supervisor is on (user directive, 2026-10-22)

While supervisor is on, the main session acts as the **orchestrator of subtasks**: diagnosis, evidence gathering, and execution work is always delegated to subtasks (Agent/SendMessage); the main session only dispatches, merges findings, sequences the work, and reports to the user — no in-line deep dives. Inspections stay read-only and never change cluster state.

**One topic, one subtask (user directive, 2026-10-22)**: different problems must go to different subtasks; never append or bundle several independent problems onto the same subtask — they pollute each other's context and the reports arrive tangled, impossible to merge. If a dispatched subtask has its scope expanded, use SendMessage to narrow it back to the original topic; new problems get a new line (distinguish lines by a short prefix in the description). The main session splits topics, dispatches in parallel, and merges conclusions per topic.
