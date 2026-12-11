> A web app that gives roommates one place to run a shared home: chores, split expenses, schedules, supplies, house rules and bookings. Built with Team Water for CSCE 606 (Software Engineering) at Texas A&M, and live on Heroku.
>
> **Try it:** [Roommate OS on Heroku](https://roommate-os-f05137c13f1c.herokuapp.com/)

## The problem

Shared living runs on a mix of group chats, spreadsheets and memory. Chores get forgotten, nobody is sure who owes whom, two people want the washing machine at the same time, and house agreements live in a message thread nobody can find.

Roommate OS puts all of it in one household workspace, so everyone sees the same schedule, the same balances and the same rules.

## What it does

A user signs up, creates a household or joins one with an invitation code, and gets a dashboard with:

- **Chores.** Assign to one or more roommates, repeat daily, weekly or monthly, start from templates, and track completions and history.
- **Expenses.** Split costs, set up recurring bills, record payments and see running balances and spending analytics.
- **Calendar.** Personal and household views by day, week or month, recurring events, and **imported class schedules from `.ics` files**, shown privately so course details stay hidden from roommates.
- **Inventory and shopping list.** Supplies tracked room by room, low-stock alerts, a shared shopping list that suggests low items, and purchases that restock the inventory automatically.
- **House rules.** Any roommate proposes a rule, the household votes by majority, and approved rules can be amended with a full revision history. A House Hub keeps the Wi-Fi password, trash schedule and landlord contact in one place.
- **Resource reservations.** Book shared things like the laundry machine, with conflicts prevented.
- **Notifications and activity history.** In-app and email notifications with per-user preferences, and a searchable log of everything that happened in the household.

It also has light and dark themes, customizable avatars and a responsive layout for phones.

## How it's built

- **Ruby on Rails 8** in a classic MVC structure: server-rendered ERB views with **Stimulus** for interactivity, and service objects for the logic that spans models, such as expense balances, calendar recurrence and notification dispatch.
- **PostgreSQL** with the data integrity enforced in the database, not only in the app: foreign keys, unique indexes, check constraints, and **exclusion constraints that make overlapping reservations of the same resource impossible**.
- **Household-scoped authorization.** Every request is checked against the user's household membership and role (admin or member), so one household's data never leaks into another's.
- **Heroku** with Heroku Postgres in production, configured through environment variables, with SMTP for email.

## How we worked

The team ran **four Scrum sprints** on a GitHub Projects board with user stories, a backlog, burndown charts and pull-request reviews. After the MVP we ran a **usability study** and spent the final sprint on its feedback: accessibility, consistent interfaces and tighter household permissions.

## Quality

Every change ran through automated tests in GitHub Actions. At the final check:

- **667 RSpec examples**, all passing.
- **215 Cucumber scenarios** (1,107 steps) for acceptance testing, all passing.
- **97.5% combined line coverage** and 86.7% branch coverage.
- **0 RuboCop offenses** across 238 files.

<!-- TODO(Aditya): what you personally owned (which modules, the .ics import, reservations, notifications?), and your role in the Scrum team. -->
