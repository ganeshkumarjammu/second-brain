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
- **Journal:** short questions every evening, and 24 small sets of [extra questions](01_Journal/Extra%20Questions.md) to copy when you want to write more

## 🗒️ The daily note

It takes about 2 minutes if you write a few words. You can leave any part empty.

| Part | What goes there |
| --- | --- |
| The top | Wake-up, last bed time, energy, and minutes of study, reading, research and fitness |
| 🌅 Start of the day | What you are thankful for |
| ✅ Tasks today | Type a task, or click **My task list** to open the tasks you added |
| 🕒 Log | What you did, with the time. Day Logger writes here |
| 🌙 End of the day | Short questions, easiest first. A few words each |
| 📝 Notes | Anything else |

## 🚀 Start in 5 steps

**📲 [Getting Started](GETTING-STARTED.md) shows every step in simple words, with pictures.** You don't need to know anything about technology.

1. Install the free app **Obsidian** on your phone or computer.
2. **[Download this notebook](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log-tasks-students.zip)**. You get one packed file.
3. Unpack the file, then open the folder in Obsidian. The right folder has `00_Inbox` inside it.
4. When the app asks, tap **Trust author and enable plugins**.
5. Open the page **START-HERE**. Its first lines are all you need.

## ☀️ Every day

| I want to… | On a phone: tap the **three lines** at the bottom right, then | On a computer |
| --- | --- | --- |
| Start my day | **Open today's daily note** | The calendar picture at the far left |
| Write what I did | **Log something** | Hold **Ctrl** and **Alt**, press **L** |
| Add a task | **Log something** → **Task** | The same keys, then pick **Task** |
| See what to do | **Open Yukti** | The board picture at the far left |
| Time my study | **Start the timer** | Hold **Ctrl** and **Alt**, press **F** |
| Finish my day | Answer a question under *End of the day* | The same |
| Write a little more | Copy a set from *Extra Questions* | The same |

On a Mac, **Ctrl** is **Cmd** and **Alt** is **Option**.

You can add details to any task:

```
- [ ] Solve one past paper [due:: 2027-01-15] [est:: 2h] [priority:: high]
    - [ ] a step (press Tab to indent it)
```

## 📁 The folders

```
00_Inbox/        Anything you can't place yet. Empty it once a week
01_Journal/      Daily, weekly, monthly, semester and yearly notes, Extra Questions
02_Areas/        Parts of life: studies, health, money, friends, career…
03_Projects/     Things to finish. One folder = one project in Yukti
04_Resources/    Subjects (class notes), Life-Basics, books, courses, cheat sheets
05_Notes/        Your own ideas and questions
06_People/       Friends, teachers, and Emergency Contacts
07_Archive/      Finished projects and old subjects
08_Meta/         Templates, overview pages, help
GETTING-STARTED.md   Download, open and turn on the plugins, with pictures
START-HERE.md        How it all works, on one page
```

## 🙃 Three ways to fail with it

1. **Using everything on day one.** Start with the daily note only.
2. **Stopping after a missed day.** Leave it empty and go on today.
3. **Writing and never looking back.** Open *My task list* every morning, and do the weekly review on Sunday.

*START-HERE* has the full list.

## 🛠️ If something is wrong

| Problem | Fix |
| --- | --- |
| The vault looks empty, with one folder in it | You opened the outer folder. Open the one inside it, where `00_Inbox` is |
| There is no **Log something** or **Open Yukti** | Settings → Community plugins → **Exit Restricted mode**, then turn on **Yukti** and **Day Logger** |
| A new note shows `{{title}}` or `{{date}}` | Add templates with `Ctrl+P` → *Insert template*, not by copying the file |
| An overview table is missing | Update Obsidian to 1.9 or newer, and keep the *Bases* core plugin on |
| A task isn't on Today or the Board | It's over 14 days old with no date. Look in Yukti → **Review** |
| A task isn't in *My task list* | That list shows only the tasks in `00_Inbox/Tasks Inbox`. Add them with `Ctrl+Alt+L` → **Task** |
| I can't type in a note | It's open for reading only. Tap the pencil at the top right |
| A checklist shows up as tasks | Add `tasks: false` to that note's properties |

More answers are in [`08_Meta/FAQ.md`](08_Meta/FAQ.md).

## 💡 Good to know

- **Private:** the plugins never go online. If you put your own vault on GitHub, make that repository private, because it holds your diary, your money notes and phone numbers. Never write passwords, PINs or card numbers in it.
- **On a phone:** copy or sync the whole folder, with the hidden `.obsidian` folder, and leave Restricted mode there once. [Getting Started](GETTING-STARTED.md) shows how.
- **To update a plugin:** copy the new `main.js`, `manifest.json` and `styles.css` over the old ones in `.obsidian/plugins/`. Keep `data.json`, which holds your settings.

## 📜 License

[MIT No Attribution](LICENSE) for this vault: use it, change it, share it. A link back is welcome, not required. The Soft Paper theme by Nick Milo is under GPL-3.0.
