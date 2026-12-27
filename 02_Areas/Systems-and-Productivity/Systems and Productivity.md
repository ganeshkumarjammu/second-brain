---
type: area
tags: [type/area, area/systems]
review-cadence: monthly
---

# ⚙️ Systems & Productivity

> A simple plan you follow beats a perfect plan you drop.

## 🎯 The standard
- Every test and last day is written down, not only in my head
- The weekly review happens
- I start early enough to sleep before an exam

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🗓 My normal week
| | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Morning |  |  |  |  |  |  |  |
| Afternoon |  |  |  |  |  |  |  |
| Evening |  |  |  |  |  |  |  |

## 🔁 Every evening, 5 minutes
1. Fill in *End of the day* in the daily note.
2. Tick what is done, and add tomorrow's tasks.
3. Pack the bag and put the phone away.

## ⏱ When it's hard to start
- Do only 5 minutes. You can stop after that, but usually you won't.
- Study 25 to 45 minutes, then take a real break away from the screen.
- Big task? Write only the next small step.
- If it takes less than 2 minutes, do it now.

## 🧱 What annoys me again and again
| What | How often | Fix |
| --- | --- | --- |
|  |  |  |

## 🪞 Ask myself
- Where did my time really go this week?
- What do I do the night before that I could do a week before?
- Is my plan too big for a bad week? Then make it smaller.

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/systems")'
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
