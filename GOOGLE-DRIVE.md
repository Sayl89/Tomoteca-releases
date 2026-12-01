# Shared library with Google Drive

**English** · [Italiano](GOOGLE-DRIVE.it.md) · [Back to the guide](README.md)

A shared library lets your gaming group have the same entries, shelves and glossaries, rate the manuals and comment on them. Tomoteca has no servers or accounts: it uses a Google Drive folder that Drive keeps in sync on every computer.

**Everyone reads with their own copy of the manuals.** By default only the entries are shared, not the PDFs.

It takes about 15 minutes. In this guide, whoever creates the library is **A** and whoever joins is **B**.

## 1. What you need (everyone)

1. **Tomoteca** installed, from the [downloads](../../releases/latest) page.
2. **Google Drive for desktop**, free: download it from [google.com/drive/download](https://www.google.com/drive/download/) and sign in with your Google account.
   When it's ready, File Explorer shows a **Google Drive** drive with **My Drive** inside.
3. **Correct date and time on the computer** (Windows automatic setting). When two people change the same thing, Tomoteca uses the time to tell which change is the latest.

## 2. A creates the library

1. In Tomoteca, click the library name at the top left (under “Tomoteca”) and choose **New shared library…**.
2. Give it a name, for example “Thursday group”.
   Leave **Share the PDFs too** off, unless they're materials you have the right to distribute (your own adventures, character sheets, free quickstarts).
3. Click **Choose the folder…** and select **My Drive** on the Google Drive drive.
   Tomoteca creates a folder named after the library in there.
4. Type the name you'll take part with and pick a color.
5. To fill it: go back to **My library** from the same menu, select the manuals, right-click and choose **Copy to** → the shared library's name.

## 3. A keeps the folder always available

By default Google Drive for desktop keeps files online only and downloads them when needed. For a library it's better to have them always on the computer:

1. Open File Explorer → **Google Drive** → **My Drive**.
2. Right-click the library folder → **Offline access** → **Available offline**.

## 4. A shares the folder

1. Open [drive.google.com](https://drive.google.com) and find the library folder in **My Drive**.
2. Right-click → **Share**.
3. Type the email address of each person in the group and choose the role:
   - **Editor**: can add manuals, edit entries, rate and comment;
   - **Viewer**: sees everything but can't change anything (Tomoteca will show “Read only”).
4. Click **Send**.

## 5. B joins the library

1. Open [drive.google.com](https://drive.google.com) → **Shared with me**.
2. Right-click the library folder → **Organize** → **Add shortcut** → **My Drive** → **Add**.
   **This step is essential:** without the shortcut the folder stays on the web only and never reaches the computer.
3. Wait a minute: the folder appears in File Explorer → **Google Drive** → **My Drive**.
4. Right-click the folder → **Offline access** → **Available offline**.
5. In Tomoteca: menu at the top left → **Open shared library…** → choose that folder.
6. Type your name. If you already take part from another computer of yours, choose **I already take part from another computer** and your name from the list instead.

The entries arrive in **Without a copy**: these are the group's manuals you don't have the PDF of yet. When you add your PDF, if it's identical to the others' it links by itself; otherwise open the entry and use **Link my copy…**.

## 6. Check that it works

At the bottom left, Tomoteca tells you how it's going:

| Message | Meaning |
| --- | --- |
| In sync with the shared folder | All good |
| Sending changes… | It's writing to the folder: Drive will carry the changes to the others |
| Folder can't be reached | Google Drive for desktop isn't running or the folder is gone. Changes wait and go out later |
| Read only | Your role is Viewer: your changes stay on your computer only |

Other people's changes usually arrive within a minute, depending on Google Drive. Click the message to check right away.

## What is shared and what isn't

| With the group | Yours only |
| --- | --- |
| Entries (title, system, type, publisher…), tags, shelves, systems, glossaries | Notes, favorites, page reached, translations |
| Ratings, reading status and bookmarks, **only if you choose** (click your name at the bottom left) | Anything you didn't choose to share |
| Comments, signed with your name | |
| The PDFs, only if the library's creator turned it on, and only for distributable material | |

## Common problems

- **B can't see the folder on the computer.** The shortcut from step 5.2 is missing, or Google Drive for desktop hasn't finished: wait and check the Drive icon next to the clock.
- **“There is no Tomoteca shared library here”.** The wrong folder was chosen: the right one contains the file `tomoteca-libreria.json`.
- **A manual shows up in “To decide”.** Two people changed the same field without seeing each other's change. Open the entry and choose the version to keep: it applies to everyone.
- **I deleted a manual by mistake.** Menu at the top left → **Trash…** → **Restore**. Anyone in the group can do it.
- **Don't touch the files inside the folder** with File Explorer or on the Drive website: Tomoteca manages them. To leave a library, use **Leave this library…** in the menu.

## With OneDrive or Dropbox

It works the same way with any service that syncs a folder to your computer:

- **OneDrive**: create the library inside your OneDrive folder, then right-click → **Share**. Whoever receives it adds it with **Add to My files**. To keep it on the computer: right-click → **Always keep on this device**.
- **Dropbox**: create the library inside your Dropbox folder and share it from there. Whoever receives it accepts the invitation and finds it in their own Dropbox folder.
