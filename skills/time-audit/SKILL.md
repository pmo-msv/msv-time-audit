---
name: time-audit
description: >
  Weekly time audit for Main Sequence team members. Use this skill whenever someone asks
  "where did my time go", "time audit", "run a time audit", "analyse my week",
  "how did I spend my time", "weekly time report", "time breakdown", "meetings vs building",
  "firm vs portfolio", or any request about understanding how their week was spent.
  Also triggers on "run the time audit for last week", "time audit for W12", or
  "compare my last two weeks". This skill pulls data from Google Calendar, Gmail,
  and Tana, classifies events using a PitchBook-verified MSV portfolio list, and
  produces a branded HTML dashboard with three core views.
version: 0.1.0
---

# MSV Weekly Time Audit

Produce a weekly time analysis for an MSV team member by combining Google Calendar events,
Gmail activity, and Tana tasks/meetings, then classifying all time into five categories
using PitchBook-verified portfolio data.

## Workflow

### Step 1: Determine scope

Establish which week(s) to analyse. Default to the most recently completed week (Mon-Sun).
If the user asks for a comparison, pull two consecutive weeks.

Calculate the ISO week number and date range (Mon 00:00 to Sun 23:59 AEST).

### Step 2: Pull data from three sources in parallel

**Google Calendar** (`gcal_list_events`):
- Query the user's primary calendar for the date range
- Use `timeZone: "Australia/Sydney"`, `maxResults: 250`, `condenseEventDetails: true`
- Data will likely exceed token limits. Save the tool result file and parse via Python/Bash
- De-duplicate overlapping events by merging time intervals per day (some events run in parallel)
- Skip cancelled events and all-day events (>10h duration)

**Gmail** (`gmail_search_messages`):
- Run two searches: `from:me after:YYYY/M/D before:YYYY/M/D` and `to:me after:YYYY/M/D before:YYYY/M/D`
- Use `maxResults: 100` for each
- Filter out calendar auto-responses (subject contains "Invitation:", "Accepted:", "Declined:", "Updated invitation:", "Tentative:")
- Parse via Python if result exceeds token limits

**Tana** (`search_nodes`):
- Search for tasks created in the date range: `{"and": [{"hasType": "KXA8DPB5LC"}, {"created": {"last": N}}]}`
- Search for meetings: `{"and": [{"hasType": "Gc0n02sDfR"}, {"created": {"last": N}}]}`
- Search for insights: `{"and": [{"hasType": "qI29eNjw_G"}, {"created": {"last": N}}]}`
- Tana workspace ID: `3Fs7rtBcDJ`

### Step 3: Classify all events

Read `references/portfolio-companies.md` for the full classification keyword list.

Apply this priority order:
1. **Portfolio company** - match against PitchBook-verified company names and key people
2. **Fundraising/LP** - fund-related keywords (Sakura, Daiwa, NRFC, LP, fundrais, etc.)
3. **Ecosystem** - external network, events, community (DTW, Innovation Bay, Blackbird, etc.)
4. **Dealflow** - new investment evaluation (pitch, IC meeting, diligence, memo review)
5. **Firm** - everything else, including internal meetings, tool building, admin

For calendar events, use both the event title and attendee email addresses for classification.
For emails, use subject line + from/to addresses.
For Tana tasks, use the task name.

If the user's identity is known, check attendee domains: `@mseq.vc` and `@csiro.au` are internal (Firm).

### Step 4: Estimate email time

Use a conservative model that does not scale linearly with attachment size:

| Type | Time estimate |
|------|--------------|
| Sent reply (Re:) | 3 min |
| Sent forward (Fwd:) | 4 min |
| Sent new thread | 5 min |
| Received, substantive (>10KB or long subject) | 2 min reading |
| Received, scanning | 30 sec |

### Step 5: Build the report

Produce a self-contained HTML file using the MSV brand design system.
Read `references/brand-tokens.md` for exact colors, fonts, and layout rules.

The report must contain these three views:

**View 1: Meetings vs Building**
- Horizontal stacked bar showing meetings, composing email, task execution, reading email, travel, admin
- Show both weeks if comparison mode

**View 2: Firm vs Portfolio**
- Horizontal stacked bar: Firm, Portfolio, Dealflow, Fundraising/LP, Ecosystem
- Include a data table with hours, percentages, and week-over-week deltas if comparison mode

**View 3: Portfolio Company Proportions**
- Donut chart(s) showing time per portfolio company
- Company detail rows with dual bars (W1/W2) if comparison mode
- Note which companies appeared in only one week

**Cross-week observations** (if comparison mode):
- Deep work blocks detected (or not)
- Portfolio coverage (X of 68 companies touched)
- Category ratio shifts
- Weekend overflow signals

### Step 6: Save and deliver

Save the HTML to the outputs folder as `time-audit-wNN-YYYY.html`.
If the user asks for PDF, generate it with reportlab using the MSV brand design system.

### Step 7: Log to Tana

Find or create the day page node for today. Import a #claude-log entry under it:
```
- Time Audit WNN (DD-DD Mon YYYY) #claude-log
  - [summary bullet]
  - [key finding]
  - Output: [file path]
```

## Ambiguous classifications

When a person or event cannot be confidently classified, ask the user. Store their answer
for reuse. Known classifications from previous sessions:

See `references/learned-classifications.md` for accumulated mappings.

## PitchBook verification

When encountering an unfamiliar company name, use `pitchbook_search` to check if it is in
the MSV portfolio. MSV's PitchBook investor ID is `188109-37`. Use `pitchbook_get_investor_investments`
to pull the full portfolio list if needed.

## Multi-week trends

When running multiple weeks, calculate and highlight:
- Total hours trend (up/down)
- Meeting percentage trend
- Portfolio attention distribution shifts
- Companies that dropped off or appeared
- Deep work block count (likely zero, worth flagging)
