# Agents and chat

An agent is one AI helper with one role, such as Copywriter, Researcher or Bookkeeper. Each agent has its own chat, its own engine and model, and its own permissions. Give separate jobs to separate agents and each stays focused.

## The Agents page

Open **Agents** in the rail. Your agents are listed on the left with their state (**"Working"**, **"Waiting for your OK"**, **"Done"**, **"Idle"**) and model. The chat of the selected agent is on the right. A raised hand next to an agent, here, on its tab in the title bar and in [Quick access](quick-access.md), means it waits for your approval or answer.

![The Agents page with a lead and its helpers](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agents.png)

**How do I start a new agent?** Press **+** (**"New agent or team"**) and pick:

- **"Agent"**: one role that stands alone.
- **"Agent team"**: a lead that hands work to helpers.

Name it by its role. Under **"AI vendor"** and **"Model"**, **"Auto: Taibu picks"** reads the name and what it is for and picks among the engines signed in on this computer. You can also just ask an agent in chat to set up a helper for you.

**Other things you can do** from an agent's **"More actions"** menu (…) in the list: **"Rename"**, **"Agent settings"**, **"Share this agent"** with your team, and **"Remove"**. Removing asks **"Archive it or delete it?"**: **"Archive"** keeps its chat and settings so you can bring it back, **"Delete"** removes it for good.

Switch to another agent or page and the agent keeps working. Its answer waits for you, and a dot on its tab tells you it finished.

## Agent teams and leads

A lead agent can hand whole tasks to its helpers, wait for their answers and bring the results together. You see each helper as its own agent and can open its chat at any time.

- **Drag an agent onto another** in the list to make it that agent's helper. Drop it on the empty area to make it stand alone again.
- The team diagram (the branch icon at the top of the list) shows who leads whom. Click an agent to edit it, drag to change its lead, press **+** to add a helper.
- In the title bar, a lead's tab folds its helpers into a small count.

## The message box

Type and press Enter. Shift+Enter makes a new line.

![The message box with an attachment and the mode picker](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-composer.png)

| Control | What it does |
|---|---|
| **Paperclip** | **"Attach files or connect a tool"**. You can also drop files on the chat. |
| **Mode picker** | The agent's permissions: **"Plan first"**, **"File edits only"** or **"Fully automatic"**. |
| **Model** | The model this agent uses. |
| **Mic** | Dictation. Speech is turned into text on this computer and never leaves it. See [Voice and screen control](voice-assistant.md). |
| **Send / Stop** | Send, or stop what is running. |

Type while the agent is working and your message waits in a **"Queue"**. It goes when the agent finishes, and you can change, reorder or remove it before then.

Typing **/** opens commands: /clear, /compact, /help, /model, /status. Skills can be started as slash commands too, like /roast.

## Permissions

| Mode | What the agent may do |
|---|---|
| **"Plan first"** | Drafts a plan, makes no changes and runs no commands. |
| **"File edits only"** | Edits files in the project, does not run commands. New agents start here. |
| **"Fully automatic"** | Edits files and runs commands without asking. |

A safety floor applies in every mode: Taibu refuses commands such as deleting your drive, `sudo` or force pushing over git history. See [Security](security.md).

## Plans and choices

When the work will change files, run code or send something, the agent first shows a **"Proposed route"** card. **"Approve route"** lets it go ahead, **"Adjust"** lets you say what to change. Nothing runs without your OK. After a planning turn in "Plan first", **"Run plan"** carries out the plan.

When the agent needs a decision, it shows choice buttons. Press one instead of typing.

![A plan card and choice buttons](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-chat-plan.png)

Drafts the agent writes show above the message box as **"Needs your OK"** with **"Approve"** and **"Not now"**, and wait in [Approvals](outbox.md).

## Reading the answers

- **Step cards** show what the agent did: edited a file, ran a command. File names are clickable.
- **"{n} background steps"** folds routine work away. Click it to unfold. To see every step, switch on technical details in **Settings → Customise**.
- **Charts and tables** use the full width of the chat. Code blocks have a copy button.
- **Pictures** an agent takes or opens (a website screenshot, an image file) show under the step. Click to open full size.

## Agent settings

Open **"More actions"** → **"Agent settings"** in the agent list to change its name, what it is for, its AI vendor and model.

![Agent settings](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agent-settings.png)

## Suggestions beside the chat

When Taibu notices a chance to save you work, a card appears beside the chat under **"Taibu suggests"**: make it a routine, build an app, write a script instead, make it a skill, connect a tool or remember a preference. Pressing the card puts the request in the message box for you to send. Nothing runs by itself. **"Not now"** puts that kind away for a week. Turn suggestions off in **Settings → Customise → "Suggestions"**.

## Side by side

The old split view, with two chats side by side, is gone. To talk to an agent while you look at another page, use [Quick access](quick-access.md).

## Stopping and starting over

**Stop** interrupts the turn and keeps what was already written. **/clear** starts the conversation fresh; your files stay as they are.
