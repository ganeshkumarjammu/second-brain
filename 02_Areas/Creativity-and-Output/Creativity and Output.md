---
type: area
tags: [type/area, area/creativity]
review-cadence: monthly
---

# 🎨 Creativity & Output

> Make something of your own: a drawing, a video, a song, a small app, a story.

## 🎯 The standard
- I finish one small thing a month
- I share it with at least one person

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 💡 Ideas
| Idea | Kind | How much I want it, 1 to 5 |
| --- | --- | --- |
|  |  |  |

## 📤 What I made
| Date | What | Who saw it | What they said |
| --- | --- | --- | --- |
|  |  |  |  |

## 🎯 Good to remember
- Many small tries teach more than one perfect one.
- Make first, then scroll.
- Being bored is useful. That's when ideas come.

## 🪞 Ask myself
- What did I make this month that didn't exist before?
- Which idea have I been "planning" instead of starting?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/creativity")'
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
