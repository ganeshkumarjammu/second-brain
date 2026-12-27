---
type: dashboard
tags: [meta/dashboard]
---

# 🔁 Review Hub

| How often | Time | Do |
| --- | --- | --- |
| Every evening | 5 min | Fill in *Tonight* in the daily note |
| Every week | 30 min | A weekly note from `T - Weekly Review` |
| Every month | 60 min | A monthly note from `T - Monthly Review` |
| Every 3 months | 2 hours | The checklist below |
| Every year | Half a day | A yearly note from `T - Yearly Review` |

## My reviews
```base
filters:
  and:
    - 'file.inFolder("01_Journal/Weekly") || file.inFolder("01_Journal/Monthly") || file.inFolder("01_Journal/Yearly")'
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

## 🧾 Quarterly review checklist
- [ ] Read the last 3 monthly reviews back to back — what pattern repeats?
- [ ] Score all 10 Areas; pick the 2 weakest to focus on
- [ ] Kill every project that hasn't moved in 6 weeks (be ruthless, archive don't delete)
- [ ] Reread all Permanent notes created this quarter — merge duplicates, prune weak ones
- [ ] Review [[Knowledge|Knowledge]] orphans and link them
- [ ] Check decision logs whose "check back on" date has passed — was my reasoning good?
- [ ] Update the 12-month vision in each Area note
- [ ] Ask: *what am I still pretending not to know?*

## 📉 Health-of-system check
| Signal | Healthy | Mine |
|---|---|---|
| Inbox at end of week | 0 items |  |
| Permanent notes / month | 8+ |  |
| Fleeting notes >7 days old | 0 |  |
| Active projects | 3–5 |  |
| Areas scored ≤2 | 0 |  |
| Daily notes written / week | 5+ |  |

If more than two rows are unhealthy, the problem isn't discipline — it's that the system is too heavy. Cut something.
