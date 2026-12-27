---
type: area
tags: [type/area, area/career]
review-cadence: monthly
---

# 💼 Career & Work

> You don't need to know your whole career now. Try things, and keep proof of what you did.

## 🎯 The standard
- I try one new thing each semester: a club, a project, an internship
- My CV is one page and always ready
- I write down what I did while I still remember it

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🧭 What I might want to do
| Kind of work | Why it interests me | A small way to try it |
| --- | --- | --- |
|  |  |  |

## 🏆 What I've done
*This becomes your CV. Write numbers when you can: marks, people, money, days.*

| Date | What I did | Result | Proof |
| --- | --- | --- | --- |
|  |  |  |  |

## 📨 Where I applied
| Place | Role | Date | Last day | Answer |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 👥 People I can ask
Seniors, teachers, relatives, people who already do this work. Keep them in `06_People`.

| Person | What they do | How I know them | Last talked |
| --- | --- | --- | --- |
|  |  |  |  |

**How to start:** ask one real question, say thank you, and tell them later what you did with the answer.

## 🪞 Ask myself
- What do I enjoy so much that I forget the time?
- What would someone pay me to do today? In two years?
- Who does the work I want, and have I asked them how they got there?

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
