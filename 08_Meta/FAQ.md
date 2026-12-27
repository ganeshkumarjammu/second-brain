---
type: meta
tags: [meta]
---

# ❓ FAQ

## 🔌 How do I turn on the plugins?

Settings → **Community plugins** → **Exit Restricted mode**, then switch on **Day Logger** and **Yukti**. They came with the download, so don't look for them under *Browse*. [[GETTING-STARTED]] has pictures.

## ✍️ How do I type? What are the signs like `**` and `##`?

Tap on an empty line and type. The signs change how the words look: `**` makes them bold, `##` makes a heading. [[How to Write]] shows them all, with a place to practise.

## 🧭 Task, project, area or idea?

| | Does it end? | Example |
| --- | --- | --- |
| **Task** | Yes, in one step | *Hand in the lab record* |
| **Project** | Yes, in many steps | *Pass the physics exam in May* |
| **Subject** | At the end of the course | *Physics* |
| **Area** | Never | *Health* |
| **Idea** | You haven't decided yet | *Maybe learn the guitar* |

## 📚 How do I add a subject?

1. Make a folder in `04_Resources/Subjects`, for example `Physics`.
2. In it, make a note with the same name and insert the template `T - Subject`.
3. Put every class note of that subject in the same folder. The subject's note lists them by itself.

When the course is over, move the folder to `07_Archive`.

## 🔢 Do I have to fill in all the numbers in the daily note?

No. An empty one is just left out. Write only the number, without words, or it can't be added up. Hours of sleep are worked out for you from `last_bed_time` and `wake_up`.

| Field | Write |
| --- | --- |
| `wake_up` | Click it and pick the date and time you got up today |
| `last_bed_time` | Click it and pick the date and time you went to bed last night |
| `energy_out_of_5` | Your energy today: 1 = very tired, 3 = normal, 5 = full of energy |
| `study_min` | Minutes of study |
| `reading_min` | Minutes with a book outside your college subjects |
| `pages_read` | Pages of that book. Time with textbooks goes in `study_min` |
| `research_min` | Minutes of your own research |
| `fitness_min` | Minutes of sport, walking or exercise |

## 📝 Where do longer notes go?

The daily note is meant to take 2 minutes: a few words under each question, and leave a question empty if it doesn't fit today. Write more only when you want to, under *Notes*. [[Extra Questions]] has more questions to copy, all optional. A class gets a `T - Class Note`, a book a `T - Book Note`, and something you want to find out a `T - Question`.

## 🌙 Do I have to answer every question?

No. They go from easy to hard, so start at the top and stop when you like. One word is fine.

## 📆 I missed some days. What now?

Nothing. Leave them empty and write today's note. Don't fill in old days: that's how people give up.

## 🎨 Can I change the questions?

Yes. Open `08_Meta/Templates/T - Daily Note` and change, move or delete them. New days use the new version. Keep the heading **Log**, because Day Logger writes under it.

## 💬 How do I use Extra Questions?

Open [[Extra Questions]], click a set, press the copy button in the corner of the box, and paste it under *End of the day*. 👉 marks something to do.

## 💰 Where do I write down money?

Not every day. Make one page a month with the template `T - Money Month`, in `02_Areas/Money-and-Finance`, and add a line every few days.

## ✍️ Can I use handwritten notes?

Yes. Take a photo and paste it into the class note. Still type the *In one sentence* line and the three questions: that's the part that makes you remember.

## 📱 Can I use this on my phone in class?

Yes, once the vault is on your phone: [[GETTING-STARTED]] shows how. The three lines at the bottom right → **Log something** writes down a line. The toolbar above the keyboard has headings, lists, checkboxes and the paper clip for photos.

## 📁 Where are the Active and Someday folders?

You don't need them. Every folder in `03_Projects` is a project, and `status` in its note says how it stands: `active`, `someday`, `waiting` or `done`. When it's finished, move the folder to `07_Archive`.

## ✅ Where do my tasks go?

- **In a project:** under `## Tasks` in the project's note.
- **Without a project:** in [[Tasks Inbox]]. They also show in the daily note, under *My task list*. Once a week, move each one to its project or delete it.
- **In any other note:** they can stay there. [[Home]] lists every open task.

*My task list* is one live list, so old daily notes show the same tasks as today's. Tick a task there and it's ticked everywhere. Tasks made with Yukti → **Add task** become notes of their own in `03_Projects`, so you find them in Yukti, not in this list.

## ⏱️ What does `[est:: 15m]` mean?

It says the task takes about 15 minutes. You can leave it out. The Yukti plugin uses it to tell you what still fits today.

## 📅 How do I make a weekly or monthly note?

Make a new note in `01_Journal/Weekly`, name it `2027-W02`, then `Ctrl+P` → **Insert template** → `T - Weekly Review`.

## 🏷️ Can I rename the folders?

Yes. For the journal, put the new name in Settings → Daily notes too. For the others, only the lists on [[Home]] and Yukti's settings use the names.

## 🔒 What should I not rename?

| Keep this | Because |
| --- | --- |
| The heading **Log** in the daily note | Day Logger writes under it |
| The heading **Tasks** in a project | Yukti adds the project's tasks under it |
| The note `Tasks Inbox` | New tasks go there, and *My task list* shows it |
| The template `T - Daily Note` | Every new day is made from it |

## 💾 How do I keep a copy?

Close Obsidian and copy the whole vault folder to a USB stick or your cloud storage. Once a month is good, and before you change phone or computer. The copy must include the hidden `.obsidian` folder.

## 🔍 A task has disappeared from Yukti

A task older than 14 days with no date waits in Yukti → **Review**. Give it a date, do it, or delete it.

## 📋 A checklist shows up as tasks

Add `tasks: false` to that note's properties. The review templates already have it.

## ⏲️ Which timer do I use?

**Focus** (in Yukti) for a task or a routine. **Start the timer** (three lines at the bottom right) for everything else, such as travel or a call. Only one runs at a time.

---

**See also:** [[GETTING-STARTED]] · [[START-HERE]] · [[Home]] · [[First 30 Days]]
