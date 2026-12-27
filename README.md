# Daily Log and Tasks for Students

![Second Brain](08_Meta/Attachments/Second-brain.png)

A ready-to-use [Obsidian](https://obsidian.md) vault for **school and college**: subjects, class notes, exams and assignments, together with your daily log, money, health and other basics of life.

It comes with two plugins, already in place and set up:

| Plugin | What it does |
| --- | --- |
| **Yukti** | Shows what to do today, your projects and your routines, with a timer to focus |
| **Day Logger** | Writes down what you did and how long it took |

It works on a computer and a phone, without internet or an account. Your notes are plain text files that stay with you.

> Not a student? Use [`daily-log-and-tasks`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log-and-tasks), or the simpler [`daily-log`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log).

## ✨ What you can do with it

- **Studies:** one folder for each subject, class notes with your own test questions, a list of notes to revise, your mistakes, exam dates
- **Tasks:** assignments and projects with their last days, and what to do today
- **Money:** one page for each month, fees, scholarships and savings
- **Reading and research:** minutes and pages read in books outside college, minutes of your own research, and what you found
- **Health:** fitness minutes, wake-up time and hours of sleep, worked out for you
- **Life basics:** short pages about money, health, cooking, your room, important papers, staying safe, and writing to teachers

## 🚀 Start in 4 steps

You need Obsidian 1.9 or newer (free).

1. **[Download this vault (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log-tasks-students.zip)** and unzip it where you keep your files.
2. In Obsidian: **Open folder as vault** → choose the unzipped folder.
3. When Obsidian asks if you trust the author, choose **Trust author and enable plugins**. If it doesn't ask: Settings → Community plugins → **Turn on community plugins**.
4. Click the **board icon** on the left. That's Yukti: open **Projects** and you'll see the examples.

## 🎨 Make it yours

1. **Emergency contacts:** fill in the first five in `06_People`.
2. **Subjects:** in `04_Resources/Subjects`, make one folder for each subject, like *Example Subject*. Add the exam dates.
3. **Projects:** every folder in `03_Projects` is one project in Yukti. Keep 2 to 4 of the examples and delete the rest:

   **Exam Preparation · Assignments and Lab Work · Semester Project · Internship or First Job · Money Plan · Health · Hobby**

You don't have to use everything. *START-HERE* and *First 30 Days* add it a little at a time.

## ☀️ Every day

| I want to… | Do this |
| --- | --- |
| See what to do now | Yukti → **Today** |
| Add a task | Yukti → **Add task**, or write `- [ ] my task` in any note |
| Work on one task | The crosshair icon on the left → **Start focus** |
| Do something again and again | Yukti → Today → **Add routine** |
| Write down what I did | `Ctrl+Alt+L`, type, `Ctrl+Enter` |
| Time my study, or anything else | `Ctrl+Alt+F`, then `Enter` |
| See exams, notes to revise and tasks | the *Home* note in `08_Meta/Dashboards` |
| Track wake-up time, study, reading, research and fitness | the numbers at the top of the daily note |
| Finish the day | Yukti → **Plan tomorrow** |

On a Mac, `Ctrl` is `Cmd` and `Alt` is `Option`.

You can add details to any task:

```
- [ ] Solve one past paper [due:: 2027-01-15] [est:: 2h] [priority:: high]
    - [ ] a step (press Tab to indent it)
```

## 📁 The folders

```
00_Inbox/        Anything you can't place yet. Empty it once a week
01_Journal/      Daily, weekly, monthly, semester and yearly notes
02_Areas/        Parts of life: studies, health, money, friends, career…
03_Projects/     Things to finish. One folder = one project in Yukti
04_Resources/    Subjects (class notes), Life-Basics, books, courses, cheat sheets
05_Notes/        Your own ideas and questions
06_People/       Friends, teachers, and Emergency Contacts
07_Archive/      Finished projects and old subjects
08_Meta/         Templates, overview pages, help
START-HERE.md    How it all works, on one page
```

## 🛠️ If something is wrong

| Problem | Fix |
| --- | --- |
| No board icon on the left | Settings → Community plugins → turn on **Yukti** and **Day Logger** |
| A new note shows `{{title}}` or `{{date}}` | Add templates with `Ctrl+P` → *Insert template*, not by copying the file |
| An overview table is missing | Update Obsidian to 1.9 or newer, and keep the *Bases* core plugin on |
| A task isn't on Today or the Board | It's over 14 days old with no date. Look in Yukti → **Review** |
| A checklist shows up as tasks | Add `tasks: false` to that note's properties |

More answers are in [`08_Meta/FAQ.md`](08_Meta/FAQ.md).

## 💡 Good to know

- **Private:** the plugins never go online. If you put your own vault on GitHub, make that repository private, because it holds your diary, your money notes and phone numbers. Never write passwords, PINs or card numbers in it.
- **On a phone:** copy or sync the whole folder, with the hidden `.obsidian` folder, and turn on community plugins there once.
- **To update a plugin:** copy the new `main.js`, `manifest.json` and `styles.css` over the old ones in `.obsidian/plugins/`. Keep `data.json`, which holds your settings.

## 📜 License

[MIT No Attribution](LICENSE) for this vault: use it, change it, share it. A link back is welcome, not required. The Soft Paper theme by Nick Milo is under GPL-3.0.
