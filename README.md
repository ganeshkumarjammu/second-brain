# Daily Log and Tasks

![Second Brain](08_Meta/Attachments/Second-brain.png)

A ready-to-use [Obsidian](https://obsidian.md) vault for your **tasks, projects, daily log and notes** in one place. Use it for an exam, a job, a hobby or your home.

It comes with two plugins, already in place and set up:

| Plugin | What it does |
| --- | --- |
| **Yukti** | Shows what to do today, your projects and your routines, with a timer to focus |
| **Day Logger** | Writes down what you did and how long it took |

It works on a computer and a phone, without internet or an account. Your notes are plain text files that stay with you.

> Want it simpler? [`daily-log`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log) is this same vault without Yukti. You can add Yukti to it later.

## Start in 4 steps

You need Obsidian 1.9 or newer (free).

1. **[Download this vault (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log-and-tasks.zip)** and unzip it where you keep your files.
2. In Obsidian: **Open folder as vault** → choose the unzipped folder.
3. When Obsidian asks if you trust the author, choose **Trust author and enable plugins**. If it doesn't ask: Settings → Community plugins → **Turn on community plugins**.
4. Click the **board icon** on the left. That's Yukti: open **Projects** and you'll see the examples.

## Make the projects yours

Every folder inside `03_Projects` is one project in Yukti. Six examples are there:

**Exam Preparation · Study · Job · Hobby · Health · Family and Home**

- **Keep** the ones that fit your life and change their tasks.
- **Delete** the folders you don't need.
- **Add** one with Yukti → Projects → **New project**.
- **Finished?** Move the folder to `07_Archive`.

Two or three projects are enough to start.

## Every day

| I want to… | Do this |
| --- | --- |
| See what to do now | Yukti → **Today** |
| Add a task | Yukti → **Add task**, or write `- [ ] my task` in any note |
| Work on one task | The crosshair icon on the left → **Start focus** |
| Do something again and again | Yukti → Today → **Add routine** |
| Write down what I did | `Ctrl+Alt+L`, type, `Ctrl+Enter` |
| Time something that isn't a task | `Ctrl+Alt+F`, then `Enter` |
| Finish the day | Yukti → **Plan tomorrow** |

On a Mac, `Ctrl` is `Cmd` and `Alt` is `Option`.

You can add details to any task:

```
- [ ] Solve one past paper [due:: 2027-01-15] [est:: 2h] [priority:: high]
    - [ ] a step (press Tab to indent it)
```

## The folders

```
00_Inbox/        Anything you can't place yet. Empty it once a week
01_Journal/      Daily, weekly, monthly and yearly notes, and your routines
02_Areas/        Parts of life that never end: health, money, career…
03_Projects/     Things you want to finish. One folder = one project in Yukti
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
| No board icon on the left | Settings → Community plugins → turn on **Yukti** and **Day Logger** |
| A new note shows `{{title}}` or `{{date}}` | Add templates with `Ctrl+P` → *Insert template*, not by copying the file |
| An overview table is missing | Update Obsidian to 1.9 or newer, and keep the *Bases* core plugin on |
| A task isn't on Today or the Board | It's over 14 days old with no date. Look in Yukti → **Review** |
| A checklist shows up as tasks | Add `tasks: false` to that note's properties |

More answers are in [`08_Meta/FAQ.md`](08_Meta/FAQ.md).

## Good to know

- **Private:** the plugins never go online. If you put your own vault on GitHub, make that repository private, because it holds your diary.
- **On a phone:** copy or sync the whole folder, with the hidden `.obsidian` folder, and turn on community plugins there once.
- **To update a plugin:** copy the new `main.js`, `manifest.json` and `styles.css` over the old ones in `.obsidian/plugins/`. Keep `data.json`, which holds your settings.

## License

[MIT No Attribution](LICENSE) for this vault: use it, change it, share it. A link back is welcome, not required. The Soft Paper theme by Nick Milo is under GPL-3.0.
