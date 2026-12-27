---
type: area
tags: [type/area, area/self]
review-cadence: quarterly
---

# 🕯 Philosophy & Self

> Marks tell you how an exam went. They don't tell you who you are.

## 🎯 The standard
- I know what matters to me, and I can name it
- I don't compare my inside with other people's photos
- I make time to be quiet

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🧭 What matters to me, in order
1. 
2. 
3. 

## 🎭 Who I'm becoming
**I'm the kind of person who:** 

**What I did this month that shows it:** 

## 🧘 What calms me
| What | How often |
| --- | --- |
|  |  |

## 📜 What life taught me
*One line each time you learn something the hard way.*

1. 

## 🪞 Ask myself
- What am I doing only because others expect it?
- What would I try if I weren't afraid of failing?
- What will I be glad I did, five years from now?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/self")'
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
