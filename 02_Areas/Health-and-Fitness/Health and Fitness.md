---
type: area
tags: [type/area, area/health]
review-cadence: weekly
---

# 🏃 Health & Fitness

> A tired brain can't study. Sleep before an exam is worth more than one more chapter.

## 🎯 The standard
- Sleep 7 to 9 hours, and get up at about the same time
- Move every day, even a 20-minute walk
- Eat real meals, breakfast too, and drink water
- Tell someone when I feel low for more than two weeks

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🔁 Habits
| Habit | How often | When |
| --- | --- | --- |
| Sleep on time | every day |  |
| Walk, sport or exercise | every day |  |
| Phone away before bed | every day |  |

*With the Yukti plugin, add these as routines: you tick them off and see your days in a row.*

## 📈 My last two weeks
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
      - fitness_min
    sort:
      - property: file.name
        direction: DESC
    limit: 14
    summaries:
      fitness_min: Sum
      formula.slept: Average of filled days
      energy_out_of_5: Average of filled days
```

## 🩺 My health notes
| | |
| --- | --- |
| **Blood group** |  |
| **Allergies** |  |
| **Medicines** |  |
| **Doctor or clinic** |  |
| **Health card or insurance** |  |
| **Last check-up, teeth, eyes** |  |

**Basics:** [[Health Basics]] · [[Food and Cooking Basics]] · [[Emergency Contacts]]

## 🪞 Ask myself
- What limits my energy most: sleep, food, movement or worry?
- What pain or problem am I ignoring?
- Who can I talk to when it gets too much?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/health")'
    - 'file.name != this.file.name'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - file.folder
    sort:
      - property: file.mtime
        direction: DESC
    limit: 20
```
