# Routines and briefs

A routine is work that runs on a schedule, even while you do something else: a morning brief at 08:00, a weekly audit, a Friday check of what you learned.

Open **Routines** under **"More"** in the rail (or pin it with a right-click on the rail). Home shows your routines and the latest briefs too.

![The Routines page](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-routines.png)

## How do I add a routine?

Press **"Add a routine"** (or **"Add"**), then start from a recipe or write your own:

| Recipe | Runs |
|---|---|
| Morning brief | Daily 08:00 |
| Weekly audit | Mondays 09:00 |
| Unanswered leads | Daily 09:00 |
| Competitor watch | Mondays 08:00 |
| Monthly report | The 1st of each month, 08:30 |
| Yearly review | 5 January, 09:00 |
| Evening journal | Daily 18:00 |
| Memory tidy-up | Sundays 20:00 |
| Learn how I write | Fridays 16:00 |

Give it a name, what to do and when. Leave catch-up on, so a run missed while the app was closed happens once when you open it.

## Choosing when it runs

Under **"Schedule"** pick how often:

- **"Every day"**, **"Monday to Friday"**, **"Weekends"** or **"Pick days"** for the weekdays you choose.
- **"Monthly"**: a day of the month from 1 to 31, or **"Last day of the month"**.
- **"Yearly"**: a month and a day, for example 5 January.

Then set the time. Times follow your computer's clock. If a month does not have the day you chose (31 in April, 30 in February), the routine runs on that month's last day instead. A yearly routine on 29 February runs on 28 February in years that are not leap years. A routine's page shows when it runs next.

You can also just ask an agent or the voice assistant: "every weekday at 08:30, give me a brief of new leads" or "on the 1st of every month, build my monthly report". It adds the routine and tells you when it runs.

## How scheduling works

**Routines run only while Taibu is open**, on your own computer, by its local clock. Nothing runs in the cloud.

- Catch-up runs only the most recent missed time, never a backlog. A monthly routine that was missed for three months runs once when you open Taibu, not three times.
- One routine runs at a time, across all your projects.
- Routines run for every project on your list, not only the open one.

## What a routine may do

Routines never send anything on their own. During a run, every outside system is read only: no emails, posts or purchases. Anything that needs sending becomes a draft in [Approvals](outbox.md), and the brief mentions it.

A routine earns trust over time. While it is new, its runs are checked against what it really did and wait under **"Routine runs to review"** in Approvals.

## Briefs

A brief is what a routine produced. Unread briefs are marked on Home and on the Routines page. Click one to read it.

![A brief open](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-brief.png)

Each routine has **"Previous runs"**, **"Run now"** and **"Open in a window"**. **"Delete this run"** or **"Clear all"** removes old runs from the list.

## Sharing routines with your team

In a team, the admin can share a routine. Colleagues see it under **"From"** your team name and choose **"Turn on"** to run it on their computer. See [Company and your team](team.md).
