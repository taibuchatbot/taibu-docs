# Shared folders

Share a whole project folder with your team, for example `website/` or `marketing/ads/`. It lands in the same place in each colleague's project and stays in sync.

Folder sharing works on teams on your company's own Supabase. Only the team leader shares folders.

## How do I share a folder?

1. Open the [Files](files.md) drawer.
2. Right-click the folder and choose **"Share with the team…"**.
3. Under **"Who gets it"**, pick everyone, groups or people.
4. Under **"What they can do"**, pick **"Can use"** or **"Can edit"**.
5. Press **"Share"**.

![Sharing a folder from the Files drawer](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-share-folder.png)

Colleagues get it within a minute while their Taibu is open, otherwise on the next sync. To change who has it later, right-click it again and choose **"Change who has this folder…"**.

All shared folders are listed in **Company → "Team settings" → "Shared folders"**, with who has each one and when it last synced.

## Can use and Can edit

- **"Can use"**: the folder is read only in their Taibu. It shows **"Read only"** with who shared it. Changes made there would not reach the team.
- **"Can edit"**: their changes go to everyone who has the folder.

## What is left out

So that a folder stays small and safe to share, Taibu leaves out:

- build output, caches and logs (for example `node_modules`, `dist`, `build`, `.git`, `*.log`)
- local secrets (`.env` files, keys and certificates)
- videos, archives and any file over 5 MB

To leave out more, put a `.taibuignore` file at the root of the folder with one name or pattern per line, for example `drafts/` or `*.psd`.

## Limits

- Up to 2000 files and 25 MB in total. Taibu warns above 500 files or 10 MB, because every change sends the whole folder again to everyone who has it.
- Some folders cannot be shared: your memory and `context/` (personal), `scratch/` (temporary), Taibu's own settings and keys, and folders that already have their own Share (skills, Company knowledge, team files and team apps).
- A folder inside an already shared folder, or one that contains a shared folder, cannot be shared on its own.

The dialog says plainly why a folder cannot be shared.

## Conflicts

Taibu never lets one copy silently overwrite another. If a file was changed on your computer and a newer version arrives from the team, your version is kept beside it as `<name>.conflict-<date>`. The same happens the first time a shared folder arrives where you already had a file of that name. Compare the two and delete the one you do not need.

## How do I stop sharing?

Right-click the folder, choose **"Change who has this folder…"** and **"Stop sharing"**. Updates stop, and everyone keeps the copy they have. Nothing is deleted from anyone's computer.
