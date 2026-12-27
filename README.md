# Daily Log

![Second Brain](08_Meta/Attachments/Second-brain.png)

A ready-to-use [Obsidian](https://obsidian.md) vault for your **daily log, projects and notes** in one place. Use it for an exam, a job, a hobby or your home.

It comes with one plugin, already in place and set up: **Day Logger**. It writes down what you did and how long it took.

It works on a computer and a phone, without internet or an account. Your notes are plain text files that stay with you.

> Want a task board, routines and a focus timer too? [Add the Yukti plugin](#add-yukti-later) whenever you like. This vault is ready for it.

## Start in 4 steps

You need Obsidian 1.9 or newer (free).

1. **[Download this vault (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log.zip)** and unzip it where you keep your files.
2. In Obsidian: **Open folder as vault** → choose the unzipped folder.
3. When Obsidian asks if you trust the author, choose **Trust author and enable plugins**. If it doesn't ask: Settings → Community plugins → **Turn on community plugins**.
4. Press `Ctrl+Alt+L`, type what you just did, and press `Ctrl+Enter`. Today's note is made for you.

## Make the projects yours

Every folder inside `03_Projects` is one project. Six examples are there:

**Exam Preparation · Study · Job · Hobby · Health · Family and Home**

- **Keep** the ones that fit your life and change their tasks.
- **Delete** the folders you don't need.
- **Add** one: make a folder, make a note in it with the same name, then `Ctrl+P` → **Insert template** → `T - Project`.
- **Finished?** Move the folder to `07_Archive`.

Two or three projects are enough to start.

## Every day

| I want to… | Computer | Phone |
| --- | --- | --- |
| Write down something I did | `Ctrl+Alt+L`, type, `Ctrl+Enter` | notebook icon |
| Write down a thought or a lesson | notebook icon on the left, pick *Note* | notebook icon |
| Time something | `Ctrl+Alt+F`, then `Enter` | play icon |
| Pause or stop | the bar at the top of the note | the bar at the top |
| Add a task | write `- [ ] my task` in a project's note | the same |
| See all open tasks and projects | the *Home* note in `08_Meta/Dashboards` | the same |

On a Mac, `Ctrl` is `Cmd` and `Alt` is `Option`.

Your day then looks like this:

```
- 06:30-06:55 · 25m · **Morning walk**
- 09:10 · **Reached office**
- 11:00-11:45 · 45m · **Team meeting**
- 12:10 · 📝 **Note:** ask about the new schedule
```

## Add Yukti later

Yukti shows what to do today, all your projects on a board, your routines, and a timer to focus. Its settings are already in this vault, so there's nothing to set up, and your notes stay as they are.

1. Download [`daily-log-and-tasks` (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log-and-tasks.zip) and unzip it somewhere else.
2. In your own vault: Settings → Community plugins → the **folder icon** beside *Installed plugins*. This opens your `plugins` folder.
3. From the unzipped download, copy the folder `.obsidian/plugins/yukti` into it. If you're asked, choose to merge or replace.
4. Restart Obsidian, then turn on **Yukti** in Settings → Community plugins.

Your vault is now the same as the `daily-log-and-tasks` version, with all your notes still in it. (On a Mac, press `Cmd+Shift+.` to see the `.obsidian` folder.)

## The folders

```
00_Inbox/        Anything you can't place yet. Empty it once a week
01_Journal/      Daily, weekly, monthly and yearly notes, and your routines
02_Areas/        Parts of life that never end: health, money, career…
03_Projects/     Things you want to finish. One folder = one project
04_Resources/    Books, articles, courses, cheat sheets
05_Notes/        Your own ideas and questions
06_People/       One note for each person who matters
07_Archive/      Finished projects
08_Meta/         Templates, overview pages, help
START-HERE.md    How it all works, on one page
```

Start with `03_Projects` and your daily note. The other folders can wait until you need them.

## If something is wrong

| Problem | Fix |
| --- | --- |
| No notebook icon on the left | Settings → Community plugins → turn on **Day Logger** |
| A new note shows `{{title}}` or `{{date}}` | Add templates with `Ctrl+P` → *Insert template*, not by copying the file |
| An overview table is missing | Update Obsidian to 1.9 or newer, and keep the *Bases* core plugin on |

More answers are in [`08_Meta/FAQ.md`](08_Meta/FAQ.md).

## Good to know

- **Private:** Day Logger never goes online. If you put your own vault on GitHub, make that repository private, because it holds your diary.
- **On a phone:** copy or sync the whole folder, with the hidden `.obsidian` folder, and turn on community plugins there once.
- **To update a plugin:** copy the new `main.js`, `manifest.json` and `styles.css` over the old ones in `.obsidian/plugins/`. Keep `data.json`, which holds your settings.

## License

[MIT No Attribution](LICENSE) for this vault: use it, change it, share it. A link back is welcome, not required. The Soft Paper theme by Nick Milo is under GPL-3.0.
