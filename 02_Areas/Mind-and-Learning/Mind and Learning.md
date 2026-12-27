---
type: area
tags: [type/area, area/mind]
review-cadence: monthly
---

# 🧠 Mind & Learning

> The compounding asset. One hour a day of real learning, held for ten years, makes you unrecognizable.

## 🎯 The standard
- Read deliberately every day (quantity is not the point — notes are)
- Produce Permanent notes weekly, not just consume
- Learn in public: teach, write, or ship something from what I learn
- Deliberately expose myself to fields outside my own

## 📊 Current state
**Score /10:**
**Trending:**
**Last reviewed:**

## 🎯 12-month vision
**By this time next year I want to genuinely understand:**
- 

## 📖 Current learning stack
| What | Why | Status |
|---|---|---|
|  |  |  |

## 🔁 Habits
*To tick these off and see your days in a row, add them as routines: **Yukti → Today → Add routine**.*
- 30 min reading daily
- 1 Permanent note per day
- Weekly: reread 3 old notes
- Monthly: teach one thing to someone

## 📈 Metrics
| Metric | This month | Target |
|---|---|---|
| Books finished |  | 2 |
| Permanent notes |  | 8+ |
| Topics taught to others |  | 1 |

## 🧠 Knowledge
- [[Knowledge|Knowledge dashboard]]
- [[How to Take Smart Notes]]
- [[Thinking Toolkit]]

## ❓ What I'm actively curious about
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Questions")'
    - '!file.name.startsWith("_About")'
    - 'status == "open"'
views:
  - type: table
    name: Questions
    order:
      - file.name
      - area
    sort:
      - property: file.mtime
        direction: DESC
```

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/mind")'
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

## 🪞 Review prompts
- Am I learning, or just consuming content that feels like learning?
- What did I believe a year ago that I now think is wrong?
- What's the highest-leverage thing I could learn next, and why am I not learning it?
- Where am I an expert? Where do I *think* I'm an expert but am not?
