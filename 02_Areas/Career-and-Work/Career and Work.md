---
type: area
tags: [type/area, area/career]
review-cadence: monthly
---

# 💼 Career & Work

## 🎯 The standard
- Doing work that is visibly valuable, not just busy
- Growing in skill and reputation each quarter
- Not the smartest person in the room
- Compensation reflects value delivered

## 📊 Current state
**Role:**
**Score /10:**
**Trending:**
**Last reviewed:**

## 🎯 12-month vision
**Title / scope:**
**Skills I'll have:**
**Proof I'll be able to point to:**

## 🏆 Wins log — keep this current, you'll need it
| Date | What I did | Impact (numbers if possible) |
|---|---|---|
|  |  |  |

## 🎯 Goals this quarter
- [ ] 

## 👥 Key people
```base
filters:
  and:
    - 'file.inFolder("06_People")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: People
    order:
      - file.name
      - relationship
      - last-contact
    sort:
      - property: last-contact
        direction: ASC
```

## 🧭 Career questions to revisit quarterly
- Am I building leverage, or just trading hours?
- Would I hire current-me for the job I want in 2 years? What's missing?
- Who is one level ahead of me, and what do they do that I don't?
- If I lost this job tomorrow, what would I actually have — skills, network, proof?
- Is my work compounding, or resetting every year?

## 💬 Feedback received
| Date | From | What they said | What I did about it |
|---|---|---|---|
|  |  |  |  |

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/career")'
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
