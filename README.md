# Project Plan for a Lead and Onboarding Automation (Excel)

A working project plan for taking an automation from a practice version to a live launch. Change a task's length and every later date, the critical path and the status report update.

**This is a practice plan.** The [practice version of the automation](https://github.com/Techsis-22/Lead-and-Onboarding-Automation) exists. The client roles, dates and task lengths are planned examples.

**[See the plan (PDF)](project-plan.pdf)** or open `project-plan.xlsx` in Excel 2019 or later.

## What the plan shows

- **62 working days**, from 4 January to 5 April 2027, across five phases: discover, design, build, test, launch.
- **Only four tasks have any spare time**, one or two days each. A delay to any other task moves the finish date.
- **The biggest risk is waiting for the client's answers.** If they take 10 working days instead of 5, the finish moves from 5 to 12 April.

## What is inside

| Tab | What it answers |
|---|---|
| Charter | Why are we doing this, what is included and what is not? |
| Plan | Who does what, when, and which tasks cannot slip? |
| Risks | What could go wrong, and what are we doing about it? |
| Roles | Who does the work, and who decides? |
| Status | Are we on track, and what is needed next? |
| Calc | The formulas behind the dates |

## Three tools, one job each

| Tool | Its job |
|---|---|
| Excel | Works out the dates and the critical path |
| Jira | Holds the full plan: 5 phases (epics) and 27 tasks and milestones |
| Trello | Shows the client only the 13 cards that matter to them: their own tasks and the milestones |

If a date changes, it changes in Excel first. The Jira and Trello boards are private, so the lists behind them are in `jira/jira-import.csv` and `trello/cards.csv`.

## How I checked it

The dates were calculated a second way outside Excel, for the plan and three delay scenarios. All 27 tasks and milestones matched each time. That check also confirmed the person building is never given two tasks at once. The 32 items in Jira were read back and compared with the plan, and all matched.

## Limits

Task lengths and risk scores are estimates. There is no budget, because it depends on choices the client has not made. Eid dates are expected, not confirmed.
