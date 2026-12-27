---
type: dashboard
tags: [meta/dashboard]
---

# 🏠 Home

> [!tip] Keep this page open: right-click its tab → **Pin**.

## ☀️ Today
| I want to… | Do this |
| --- | --- |
| See what to do | *Tasks today* in the daily note, and *Open tasks* on this page |
| Add a task for today | Type it under *Tasks today* in the daily note |
| Add a task for later | [[Tasks Inbox]] |
| Write down what I did | **Log something** |
| Time my study | **Start the timer** |
| Open today's note | Computer: the calendar picture at the far left. Phone: three lines at the bottom right → **Open today's daily note** |
| Find the buttons on a phone | The three lines at the bottom right |
| Write a little more today | [[Extra Questions]] |
| Know what to use when | [[GETTING-STARTED]] |
| Learn how to type and make lists | [[How to Write]] |
| Save a thought for later | [[Inbox]] |

## 📅 Exams coming up
*Write `exam_date` in a subject's note, and it shows up here.*

```base
filters:
  and:
    - 'type == "subject"'
    - 'exam_date >= today()'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Exams
    order:
      - file.name
      - exam_date
      - teacher
    sort:
      - property: exam_date
        direction: ASC
```

## 🔁 Class notes to revise
*Notes older than 3 days that aren't ticked `revised`. Answer your own questions first, then tick it.*

```base
filters:
  and:
    - 'type == "class-note"'
    - 'revised == false'
    - '!created.isEmpty()'
    - 'date(created) < today() - "3 days"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: To revise
    order:
      - file.name
      - subject
    sort:
      - property: created
        direction: ASC
    limit: 15
```

## 📁 Projects
```base
filters:
  and:
    - 'file.inFolder("03_Projects")'
    - 'type == "project"'
views:
  - type: table
    name: Projects
    order:
      - file.name
      - area
      - deadline
      - status
    sort:
      - property: deadline
        direction: ASC
```

## ✅ Open tasks
*Every task you haven't ticked yet, from all your notes. Click one to go to it.*

```query
task-todo:/[^\s\[\]*-]/ -path:08_Meta -path:07_Archive -file:README
```

## 📈 My last 7 days
*From the top of your daily notes.*

```base
formulas:
  woke: 'if(wake_up, date(wake_up).format("HH:mm"))'
  slept: 'if(last_bed_time && wake_up, (((number(date(wake_up)) - number(date(last_bed_time))) / 3600000 % 24 + 24) % 24).round(1))'
properties:
  formula.woke:
    displayName: woke up
  formula.slept:
    displayName: hours slept
  note.energy_out_of_5:
    displayName: energy / 5
summaries:
  Average of filled days: 'values.filter(!value.isEmpty()).mean().round(1)'
filters:
  and:
    - 'file.inFolder("01_Journal/Daily")'
    - 'type == "daily"'
views:
  - type: table
    name: Days
    order:
      - file.name
      - formula.woke
      - formula.slept
      - energy_out_of_5
      - study_min
      - reading_min
      - pages_read
      - research_min
      - fitness_min
    sort:
      - property: file.name
        direction: DESC
    limit: 7
    summaries:
      study_min: Sum
      reading_min: Sum
      pages_read: Sum
      research_min: Sum
      fitness_min: Sum
      formula.slept: Average of filled days
      energy_out_of_5: Average of filled days
```

## 💡 Ideas
```query
tag:#idea -path:08_Meta -file:Inbox
```

---

**Studies:** [[Study Hub]] · [[Knowledge]] · [[Reading]]
**Life:** [[Money and Finance]] · [[Health and Fitness]] · [[Emergency Contacts]] · [[Master MOC|All areas and basics]]
**Help:** [[START-HERE]] · [[FAQ]] · [[Review Hub]]
