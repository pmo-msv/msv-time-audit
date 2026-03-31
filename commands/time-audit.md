---
description: Run a weekly time audit with MSV-branded report
argument-hint: [week-number or "compare"]
---

Run the MSV weekly time audit using the time-audit skill.

If `$ARGUMENTS` contains a week number (e.g., "W12", "12"), audit that specific week.
If `$ARGUMENTS` contains "compare" or "contrast" or two week numbers, run both weeks and produce a comparison report.
If `$ARGUMENTS` is empty, audit the most recently completed full week (Mon-Sun).

Read the time-audit skill for the full workflow:
@${CLAUDE_PLUGIN_ROOT}/skills/time-audit/SKILL.md

Follow every step in order:
1. Determine scope (which week(s))
2. Pull Calendar, Gmail, and Tana data in parallel
3. Classify using the portfolio keyword list
4. Estimate email time with the conservative model
5. Build the branded HTML report with all three views
6. Save to the outputs folder
7. Log to Tana with #claude-log tag

If any company or person cannot be classified, ask the user and record the answer in the learned-classifications reference file for future use.

Always de-duplicate overlapping calendar events by merging time intervals per day before calculating totals.

Present the final report link and a brief summary of key findings. Do not itemise individual emails, tasks, or events unless the user specifically asks.
