---
type: dashboard
tags: [meta/dashboard]
---

# 🔁 Review Hub

| How often | Time | Do |
| --- | --- | --- |
| Every morning | 1 min | *Start of the day* and *Tasks today* in the daily note |
| Every evening | 2 min | Fill in the numbers and *End of the day* in the daily note |
| When you want to write more | 5 min | One set from [[Extra Questions]] |
| Every week | 30 min | A weekly note from `T - Weekly Review` |
| Every month | 45 min | A monthly note from `T - Monthly Review`, and the money page `T - Money Month` |
| Every semester | 1 hour | A plan from `T - Semester Plan`, and the checklist below |
| Every year | Half a day | A yearly note from `T - Yearly Review` |

## 🔁 My reviews
```base
filters:
  and:
    - 'file.inFolder("01_Journal/Weekly") || file.inFolder("01_Journal/Monthly") || file.inFolder("01_Journal/Semester") || file.inFolder("01_Journal/Yearly")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Reviews
    order:
      - file.name
      - file.folder
    sort:
      - property: file.name
        direction: DESC
    limit: 12
```

> **With the Yukti plugin:** *Plan tomorrow* helps every evening, *Review* lists your old tasks, and `Ctrl+P` → *Routines this year* shows every routine.

## 🎓 End of semester checklist
- [ ] Read the monthly reviews again. What keeps repeating?
- [ ] Give each area a score. Choose the 2 weakest for next semester
- [ ] Move finished projects and old subjects to `07_Archive`
- [ ] Turn the best class notes into permanent notes
- [ ] Update the CV and *What I've done* in [[Career and Work]]
- [ ] Put mark sheets and receipts in the folder, and scan them: [[Important Papers]]
- [ ] Make the plan for the next semester

## 🩺 Is this vault still helping?
| Sign | Good |
| --- | --- |
| Daily notes a week | 5 or more |
| Things in the inbox on Sunday | 0 |
| Projects I'm working on | 2 to 4 |
| Class notes waiting to be revised | fewer than 10 |

Two or more are bad? You're not lazy, the plan is too big. Make it smaller.
