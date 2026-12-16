# Tomoteca

**English** · [Italiano](README.it.md)

A library for the tabletop role-playing game PDFs you've bought: it gathers them, sorts them by game and type, and makes them comfortable to read. Your files stay on your computer.

This page is for downloading and using Tomoteca. The source code is not public.

## Download

**On Android** phones and tablets, see **[Tomoteca for Android](ANDROID.md)**. The rest of this page is about Windows.

Download **`Tomoteca-Setup-<version>.exe`** from **[Releases](../../releases/latest)** and run it. Requires 64-bit Windows 10 or 11. During installation you can choose where to put the program; Tomoteca always installs into its own `Tomoteca` folder there. The other files on that page (`latest.yml`, `.blockmap`) are used by automatic updates: you don't need them.

Tomoteca isn't digitally signed yet: Windows may show “Windows protected your PC”. Choose **More info** and then **Run anyway**.

## Updates

Tomoteca checks for updates when it starts and every few hours. It downloads only the parts that changed, usually a few MB, in the background. When it's ready, a message appears at the bottom left: click **Restart and update**, or simply close Tomoteca and the update installs itself.

You can check by hand or turn automatic updates off in **Folder and appearance**.

## First steps

1. Drag your PDFs (or a whole folder) into the window, or click **Add manuals**. The files are copied: your originals are never touched.
2. Tomoteca guesses game, type and language from the file names. What it doesn't recognize ends up in **To catalog**.
3. Use the **+** next to **Shelves** and **Systems** to create your groups, then drag manuals onto them.
4. Double-click a manual to read it.

| Keys | Action |
| --- | --- |
| Ctrl+F | Search the library, including the text of the manuals, or search inside the open manual |
| B | Bookmark the page you're reading |
| T | Translate the page (or the selected text) |
| F11 | Full-screen reading |
| Ctrl+Tab, Ctrl+W | Switch between open manuals, close one |

Scanned PDFs (images only) can be read and organized, but not searched or translated.

## Languages

The interface is available in English, Italian, German, Spanish, French and Portuguese. It follows the Windows language; change it in **Folder and appearance → Language**.

## Translating a manual

Open a manual and press **T**. At the top of the panel choose the source and target language, among the same six. The first time you use a language, Tomoteca asks to download its language pack from Mozilla (about 35 MB, once only); after that translation works offline.

Each language pair has a **glossary** where you choose how game terms are translated (“hit points”, “saving throw”…). Common D&D terms are already there.

Machine translation helps you understand a page; it doesn't replace an official translation.

## Shared libraries

**Step by step: [Shared library with Google Drive](GOOGLE-DRIVE.md)** (it also covers OneDrive and Dropbox).

You can share a library with your gaming group through a folder that Google Drive, OneDrive, Dropbox or a NAS keeps in sync. No accounts are needed: permissions are handled by the service you already use.

- Open the menu under the Tomoteca name, top left: **New shared library** to create one, **Open shared library** to join one that was shared with you.
- Entries, shelves, systems and glossaries are shared. Everyone reads with **their own copy** of each manual.
- Ratings, reading status, comments and bookmarks are shared only if you choose to, signed with your name. Notes, favorites and the page you reached always stay private.
- If two people change the same thing at the same time, Tomoteca shows both versions and lets you choose. Deleted manuals go to a trash that anyone can restore from.


## Fair use

Tomoteca is for **reading and organizing the manuals you own**. It contains no manuals, doesn't download them and doesn't tell you where to find them.

- It doesn't remove protections: for password-protected PDFs it asks for the password.
- Translations stay on the computer of whoever makes them and are never shared.
- In shared libraries each person uses their own purchased copy. Sharing the PDFs themselves can only be turned on with an explicit statement, and only for material you may distribute: your own adventures, character sheets, free quickstarts, openly licensed content. Never for purchased manuals.

Game names, used to recognize which system a manual belongs to, are trademarks of their respective owners. Tomoteca is not affiliated with or endorsed by any of them.

## Privacy and internet

Tomoteca has no accounts and sends nothing about you or your manuals. It connects to the internet only to:

- check for and download updates from this page (GitHub);
- download a language pack from Mozilla, the first time you translate into a language.

## Where your data lives

Everything is in `C:\Users\<name>\Tomoteca`. To back up, copy that folder while Tomoteca is closed. To move it: **Folder and appearance → Change folder**.

**Uninstalling or updating Tomoteca never deletes your manuals**, notes or settings: they live outside the program folder, the uninstaller removes only the files it installed (never anything else in the folder), and Tomoteca keeps the library and the program in separate folders. If you reinstall, you'll find everything where you left it.

## Problems and suggestions

Open an **[issue](../../issues)** describing what happened and, if you can, add a screenshot. Please don't attach manuals or other copyrighted material.

## License

Tomoteca is free to download and use for personal purposes. All rights reserved: see [LICENSE](LICENSE). It includes third-party components under their own licenses: Electron and Chromium (MIT and Chromium licenses), pdf.js (Apache-2.0), React (MIT), Bergamot Translator and Mozilla Translations models (MPL-2.0), Grenze and Commissioner fonts (SIL Open Font License 1.1).
