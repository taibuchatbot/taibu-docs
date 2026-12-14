# Troubleshooting

Start by asking any agent: it can read these help pages and often knows what to do. If you are stuck, write to hello@taibu.eu.

## The engine

**"Claude isn't installed" or "Claude isn't signed in"**
Click the banner and follow the sign-in helper. If it still fails after installing, restart Taibu so it finds the new program.

**Your sign-in expired**
Normal after a long gap, a password change or signing out elsewhere. Open **Settings → General → "Sign-in"**, sign in again in the browser and carry on.

**Codex says a model is "not supported when using Codex with a ChatGPT account"**
The Codex on your computer is older than the model list. Taibu offers **"Install the latest Codex"**. Press it and try again.

**A message spins, or stops with nothing**
Press Stop and send it again. If it keeps happening, type /clear to start a clean session. Your files and memory are safe.

**"That session ended"**
Usually after switching engines. Send your message again.

## Pages and buttons

**I cannot find Apps or Routines in the rail**
They are under **"More"** (…). Right-click the rail and use **"Show in the bar"** to pin them.

**The voice buttons are missing**
The voice assistant needs your AssemblyAI key. Add it in **Settings → Customise → "Voice assistant"**. See [Voice and screen control](voice-assistant.md).

**Apps or team features are locked**
They are part of the Team plan. See [Licence and billing](licence.md).

**An app is blank**
Its server is not running. Open the app again from Apps, or ask the agent that built it to start it.

## Licence

**"This licence is on its full number of computers"**
Remove a computer you no longer use under **Settings → Licence → "Your devices"**, then press **"Check again"**. If you have used your removals for now, ask your admin.

**"This licence key was reset"**
An admin issued a new key. Ask them for it and enter it. Your files are untouched.

## Routines and team

**A routine did not run**
Taibu must be open for routines to run. Check that the routine is switched on and read its last run. If it says you were signed out, sign in again.

**Team sync is not working**
Open **Company → "Team settings"** and read the message at the top. **"Couldn't reach your company's Supabase just now"** usually passes on its own; Taibu keeps trying.

**A folder cannot be shared**
The dialog says why: too big, personal, temporary, already shared inside another folder, or holding Taibu's own settings. See [Shared folders](shared-folders.md).

**A local model is very slow**
Expected on ordinary hardware. Use Claude Code or Codex for demanding work.

## Your data and backups

Everything is in your projects folder; nothing is stored on a Taibu server. To back up, copy the project folder or use **"Export (zip)"** in the project switcher. To move to a new computer, install Taibu, activate it, then **"Import (zip)…"**.

What leaves your computer is listed in [Security](security.md).
