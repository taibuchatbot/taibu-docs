# Team apps

A team app is an app your whole team uses together: shared tables with live data, comments, files and assignments, and optionally a screen of your own. The data stays in your company's own Supabase, encrypted, and everyone sees the same rows.

Team apps need a team on your company's own Supabase and the Business plan. Apps that only you use are on the [Apps](apps.md) page.

![A team app table](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app.png)

## How do I make a team app?

1. Open **Apps** (under **"More"** in the rail) and find **"Team apps"**.
2. Press **"New team app"** and start from **"Blank app"**, **"CRM"** (customers and deals on a board) or **"Team tasks"** (a shared task board).
3. Give it a **"Name"** and **"What it is for"**, then **"Create for the team"**.
4. Choose who gets it with **"Choose who gets it"**, the same way you share anything (see [Company and your team](team.md)).

Then ask Taibu to add the tables and fields you need, for example: "add a table for our laptops with who has each one and its state". **"Ask Taibu"** in the app does the same.

## Working with rows

- Switch between **"Table"** and **"Board"** views. **"Search"** and **"Filter"** narrow the list.
- **"Add"** puts in a new row. Click a row to open and change it. **"History"** shows who changed what, version by version.
- If someone changed a row while you were editing, your change is not saved and you see the newest values. Make your change again.
- A deleted row can be brought back: **"Show deleted rows"**, then **"Restore"**.

Who may change what depends on the table: everyone, only the rows you added or own (group leads change all rows), or view only. The app tells you which rule applies.

![A row with comments and files](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app-row.png)

## Files, comments and notices

- **Files on a row**: **"Attach"**, or drop files on the row. Up to 10 MB each, encrypted.
- **"Comments"**: type **@** to mention someone. They get a notice in the bell.
- **Notices**: a team app can send a notice to a person or group. Notices and mentions show in the bell with **"Open the row"**.

## Assign from a row

**"Assign"** turns a row into an assignment for a person or group (**"To"**, **"What to do"**, **"Details"**). A group gets one assignment per person. In **"Table settings"**, **"When an assignment is done"** can set a field on the row automatically, for example State to Checked.

## Agent buttons

In **"Table settings"** → **"Agent buttons"**, add buttons that hand a row to each person's own agent with a fixed instruction, for example "Write a care note for this device". Pressing one first shows **"Send this to your agent?"** with exactly what will be sent. Anything the agent then changes in the team asks again, one Approve card at a time.

## CSV import, export and backup

- **"Import CSV"**: choose a file (up to 2 MB) and pick a field for each column. Rows with errors are skipped and listed.
- **"Export CSV"**: saves the rows into your project.
- **"Back up the app"**: saves a full copy into your project.

## Custom screens

A team app can have its own screen instead of the plain data view: a dashboard, a form, a board laid out your way. Ask an agent to build one.

- A new screen version is a **"Preview, not published"** that only its author sees, with the real data and their rights.
- The team owner approves each version: **"Look at it"**, then **"Approve"** or **"Reject"**. Colleagues keep the live version until then.
- Under **"Versions"** the owner can **"Roll back to this"** or **"Stop this screen"**, which brings back the data view.
- Screens are sealed: they can only read and change the app's own data through Taibu, and asking to add, change or delete a row, add a file, comment, assign or send a notice asks the person first.

## For agents

Agents work with team apps through the helper `node .taibu/bin/team.mjs`:

- `team.mjs data help` lists everything: apps, tables (define, alter), rows (list, get, add, update, remove, restore, batch, history), changes, files, comments, notices, assignments, agent buttons, import, export, backup and restore.
- `team.mjs app help` covers custom screens: example, check, preview, publish and versions.

Reads run at once. Every change waits for the person's Approve card.
