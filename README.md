# MSV Time Audit Plugin

Weekly time analysis for Main Sequence team members. Answers the question: "Where did my time go?"

## What it does

Pulls data from Google Calendar, Gmail, and Tana, then classifies all time into five categories:

- **Firm** - internal MSV operations (team meetings, 1:1s, admin, tool building)
- **Portfolio** - active work on invested companies (board meetings, support calls, emails)
- **Dealflow** - evaluating new investments (pitches, IC, diligence)
- **Fundraising/LP** - fund and LP-related work
- **Ecosystem** - external network, events, community

Portfolio companies are verified against PitchBook to ensure accurate classification.

## Output

A branded HTML dashboard with three views:

1. **Meetings vs Building** - how time splits between being in meetings and doing actual work
2. **Firm vs Portfolio** - where time goes by organisational purpose
3. **Portfolio Company Proportions** - which companies got attention and how much

Can also produce a PDF version on request.

## Usage

**Slash command:**
- `/time-audit` - audit the most recent completed week
- `/time-audit W12` - audit a specific week
- `/time-audit compare` - compare the last two weeks

**Natural language:**
- "Where did my time go last week?"
- "Run a time audit"
- "Compare my last two weeks"

## Required Connections

- Google Calendar (for meeting data)
- Gmail (for email activity)
- Tana (for tasks, meetings, insights)
- PitchBook (for portfolio verification)

## Components

| Type | Name | Purpose |
|------|------|---------|
| Skill | `time-audit` | Core analysis workflow and classification logic |
| Command | `/time-audit` | Quick-launch the audit with optional arguments |

## How classification works

Events are matched against a keyword list of known portfolio companies and key people.
When a company or person cannot be classified, the plugin asks the user and stores the
answer for future use. Over time, classification accuracy improves as the team uses it.

## Version

0.1.0 - Initial release
