# Voice and screen control

Talk to Taibu out loud, dictate instead of typing, and let Taibu open pages for you. This page covers the voice assistant, dictation, and how agents operate the app's screen.

## The voice assistant

The voice assistant is a spoken back and forth with Taibu: ask what is going on, what an agent just answered, or tell it what to open or do. It hands real work to your agents and says which agent is on it.

![The voice assistant](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-orb.png)

Open it with the round voice button at the bottom right of the window, or the soundwave button beside the message box. Say goodbye, or that you are done, to end the conversation.

**It never sends anything on its own word.** A waiting draft is sent only after it reads it back to you and you clearly say yes.

## How do I turn on the voice assistant?

The voice assistant runs on your own AssemblyAI key. Until a key is saved, its buttons stay hidden. That is expected, not a fault.

1. Open **Settings → Customise → "Voice assistant"**.
2. Press **"Open AssemblyAI"**, sign up or log in at assemblyai.com, open API keys and copy your key.
3. Paste it into **"AssemblyAI API key"** and press **"Save"**. **"Test"** checks that AssemblyAI accepts it.
4. Make sure the **"Voice assistant"** switch is on.

The voice buttons appear right away, no restart needed. Under **"Voice"** you pick how Taibu sounds when it answers.

![The Voice assistant settings](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-voice-settings.png)

Never paste the key in a chat. It belongs in that field only. The key is saved with the project.

**Where does my voice go?** When the voice assistant is on, what you say to it and its spoken answers are processed on AssemblyAI's servers in the EU. Its thinking runs on your own Claude plan.

## Dictation

The mic button in the message box turns your speech into text, which you check before sending. It needs no key:

- Dictation runs on this computer. The first time, Taibu asks to download speech recognition, a one-time download of about 200 MB. After that it works offline and your voice never leaves the machine.
- **Settings → Customise → "Voice assistant" → "Dictation"** lets you choose **"This computer"** or **"AssemblyAI"** for the mic button.

## Agents can open things for you

Any agent, and the voice assistant, can change what is on your screen. Ask in plain words, for example "open my apps", "show the playbook", "open the keys settings" or "switch to dark":

- open a page: Home, Agents, Apps, Approvals, To-do, Routines, Company, Help, Settings
- open a section of Settings or a tab of Company
- open an agent, an app or a file
- show or hide [Quick access](quick-access.md) or the Files drawer
- switch between the light and dark theme
- start the tour
- open the Share dialog for a folder

These controls navigate and change the appearance of the app. They do not send or approve drafts, delete files, or change keys or secure mode. Opening a local app can start its saved server.

## Ask Taibu how Taibu works

Every agent can read these help pages. Ask "how do I share a folder with Jakob?" or "what does Can use mean?" and the agent answers from the right page and names it, so you can read more under Help.
