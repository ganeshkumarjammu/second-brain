---
type: dashboard
tags: [meta/dashboard]
---

# 🏠 Home

## ✅ Open tasks
*Every task you haven't ticked yet, from all your notes. Click one to go to it.*

```query
task-todo:/[^\s\[\]*-]/ -path:05_Meta -path:04_Archive -file:README
```

## 📁 Projects
```base
filters:
  and:
    - 'file.inFolder("02_Projects")'
    - 'type == "project"'
views:
  - type: table
    name: Projects
    order:
      - file.name
      - deadline
      - status
    sort:
      - property: deadline
        direction: ASC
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

---

[[START-HERE]] · [[GETTING-STARTED]] · [[How to Write]] · [[Extra Questions]] · [[Tasks Inbox]]
