---
type: weekly
week: "{{date:gggg-[W]ww}}"
tasks: false
tags: [journal/weekly]
---

# Week {{date:ww, gggg}}

## ✅ Clear the decks
- [ ] `00_Inbox` emptied to zero
- [ ] Fleeting notes promoted or deleted
- [ ] **Yukti → Review**: every old task done, dated or deleted
- [ ] **Yukti → Projects**: every project has a next task
- [ ] Calendar for next week reviewed
- [ ] Desktop / downloads / phone photos cleared

## 🏆 Wins this week
-

## ❌ Misses — and the actual cause
| What slipped | Real reason (not "no time") |
|---|---|
|  |  |

## 📚 What I learned
-

## 🔗 Notes created this week
```base
filters:
  and:
    - 'file.inFolder("05_Notes")'
    - '!file.name.startsWith("_About")'
    - 'file.ctime > now() - "7 days"'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - file.folder
    sort:
      - property: file.ctime
        direction: DESC
```

## 📊 Area check-in
Rate 1–5. Anything at 2 or below gets an action next week.

| Area | Score | Note |
|---|---|---|
| Health & Fitness |  |  |
| Mind & Learning |  |  |
| Career & Work |  |  |
| Money & Finance |  |  |
| Relationships |  |  |
| Skills & Craft |  |  |
| Systems & Productivity |  |  |
| Creativity & Output |  |  |
| Philosophy & Self |  |  |
| Home & Environment |  |  |

## 🎯 Next week
**The one thing that would make next week a success:**

**Top 3:**
- [ ]
- [ ]
- [ ]

**One experiment to run:**
