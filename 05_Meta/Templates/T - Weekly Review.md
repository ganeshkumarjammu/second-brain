---
type: weekly
week: "{{date:gggg-[W]ww}}"
date: "{{date:YYYY-MM-DD}}"
tasks: false
tags: [journal/weekly]
---

# Week {{date:ww, gggg}}

## 🧹 Tidy up
- [ ] `00_Inbox` is empty
- [ ] Old tasks are done, moved or deleted
- [ ] Every project has a next task

## 📈 My week in numbers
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
    - 'date(note.date) > date(this.date) - "7 days"'
    - 'date(note.date) <= date(this.date)'
views:
  - type: table
    name: Week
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
        direction: ASC
    summaries:
      study_min: Sum
      reading_min: Sum
      pages_read: Sum
      research_min: Sum
      fitness_min: Sum
      formula.slept: Average of filled days
      energy_out_of_5: Average of filled days
```

## 🌟 What went well this week?


## 🔧 What didn't go well, and why?


## 💡 What did I learn?


## ➡️ Next week
**The one thing that matters most:** 

- [ ] 
- [ ] 
- [ ] 
