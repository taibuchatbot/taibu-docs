# Apps

Taibu can build software for your business: dashboards, reports, boards and small portals. You describe what you want to see, it pulls the data from the tools you connected, builds the app and keeps it on the Apps page.

Apps are part of the Business plan. Open **Apps** under **"More"** in the rail (or pin it with a right-click on the rail).

![The Apps page](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-apps.png)

## How do I build an app?

Type what you want in the box at the top, for example "ad spend next to the leads that actually closed", and send it. A new agent opens for the job: it plans the app, asks what it needs, builds it and adds it to **"Your apps"** when it is done. You can keep working meanwhile.

## App templates

Under the box are **"Ideas for your business"**, picked from your profile, your company files and your connections. **"See all 12"** shows the whole catalogue: an inquiry matcher, a CRM board, an invoice chaser, a client document inbox, client reports, a campaign board, a follow-up list, meeting notes to the CRM, an order board, a quote request handler, email triage and more.

Press **"Start"** on one. The agent first asks a few short questions, most with answers you can tap: what the app should achieve, which tools to connect, who uses it, how often the data updates and what it must never do on its own. Then it shows the plan and waits for your OK.

Anything an app would send or post lands in [Approvals](outbox.md) as a draft.

## Opening and running apps

Each tile is a live preview of the app. Click it to open the app inside Taibu.

![An app open in Taibu](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-app-open.png)

| Kind | How it works | Use it when |
|---|---|---|
| **Live** | A small local server reads the data fresh each time you open it | It is for you and you want today's numbers |
| **Snapshot** | One HTML file with the data baked in | You want to send it to a client or your accountant |

A tile that says **"Not running"** is a live app whose server is stopped. Opening the tile starts it automatically when it has a saved start command. If it does not start, use **"Start server"** and read the error shown.

**"Add one manually"** at the bottom adds an HTML file or a server you already run, with an optional start command.

## Your apps and team apps

- **"Your apps"** run on this computer with your connections. **"Only you"** see them.
- **"Team apps"** are shared live with your team, and the data stays in your company's Supabase. See [Team apps](team-apps.md).

## Where the data goes

An app runs on your computer and reads from the tools you connected. Nothing is uploaded to Taibu. The app is a set of files in your project that you can open, edit or delete.
