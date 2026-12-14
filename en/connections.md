# Connections and keys

Connect a tool once and every agent, skill, routine and app can use it. Open **Settings → "Connections"**.

![Connections](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-connections.png)

Each tool shows **"Connected"** or **"Available"**. **"Test"** makes one small read only call to confirm a connection works, and **"Guide"** opens its setup guide.

## Three kinds of connection

- **API key tools** (for example Stripe, HubSpot, QuickBooks, Meta Ads, Google Ads, and in some markets Merit Aktiva, Montonio or Pipedrive). Press **"Connect"** and Taibu explains which keys you need, where to get them and walks you through adding them.
- **Live connections** (for example Notion, Slack, GitHub or a browser). Press **"Connect"** and Taibu sets it up with you step by step.
- **Claude account connectors** (Gmail, Google Drive, Google Calendar). These are switched on in Claude's own connector settings and work in every project. They are available on the Claude Code engine only.

The tools on offer differ by market, because the useful accounting and CRM tools differ.

If you switch engines, **"Copy them here"** copies connections you already set up for the other engine.

## Keys

Open **Settings → "Keys"**. Add a key with its name (like STRIPE_SECRET_KEY) and its value, then **"Add"**. **"Show"** reveals a value, **"Remove"** deletes it.

![Settings, Keys](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-keys.png)

**Never paste an API key into a chat.** Taibu always sends you to this tab instead. Keys are saved per project in a plain file on your disk and never shown in the chat. Keep that folder out of public repositories and shared drives.

The AssemblyAI key for the voice assistant is managed in **Settings → Customise → "Voice assistant"**.
