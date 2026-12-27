---
type: weekly
week: "{{date:gggg-[W]ww}}"
date: "{{date:YYYY-MM-DD}}"
tasks: false
tags: [journal/weekly]
---

# Week {{date:ww, gggg}}

## 🧹 Clear the decks
- [ ] `00_Inbox` is empty
- [ ] Every old task is done, dated or deleted
- [ ] Every project has a next task
- [ ] Looked at next week's classes, tests and last days
- [ ] Phone photos of the board or notes saved in the right subject
- [ ] Bag, clothes and room ready for Monday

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

## 📚 Subjects
| Subject | Missed a class? | Behind? | Next step |
| --- | --- | --- | --- |
|  |  |  |  |

## 🌟 What went well this week
- 

## 🔧 What slipped, and the real reason
| What | Real reason (not "no time") |
| --- | --- |
|  |  |

## 💡 What I learned
- 

## 🚀 Moving forward
*Two honest answers are enough.*

- **What is stuck, and the first small step:** 
- **What I did without being asked:** 
- **What someone told me to improve, and what I'll try:** 
- **Who I helped, met or called, and time with family:** 
- **An idea from a book or my own research that I used:** 
- **One step for my future work:** 

## 🧭 Area check-in
Rate 1 to 5. Anything at 2 or below gets one action next week.

| Area | Score | Note |
| --- | --- | --- |
| Mind & Learning |  |  |
| Health & Fitness |  |  |
| Money & Finance |  |  |
| Relationships |  |  |
| Career & Work |  |  |
| Skills & Craft |  |  |
| Home & Environment |  |  |
| Systems & Productivity |  |  |
| Creativity & Output |  |  |
| Philosophy & Self |  |  |

## ➡️ Next week
**The one thing that would make next week a success:** 

**Top 3:**
- [ ] 
- [ ] 
- [ ] 
