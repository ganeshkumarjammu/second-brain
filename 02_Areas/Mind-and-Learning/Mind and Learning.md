---
type: area
tags: [type/area, area/mind]
review-cadence: weekly
---

# 🧠 Mind & Learning

> Reading a page again feels like learning. Answering a question without looking is learning.

## 🎯 The standard
- I go to class, and look at my notes again the same day
- I test myself instead of only reading
- I ask when something isn't clear, within a week

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 📖 My subjects
```base
filters:
  and:
    - 'type == "subject"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Subjects
    order:
      - file.name
      - teacher
      - exam_date
    sort:
      - property: exam_date
        direction: ASC
```

## 🔁 How I study
1. **Same day:** 10 minutes on today's class notes.
2. **After 3 days:** answer my own questions without looking.
3. **Every week:** solve problems or past papers in each subject.
4. **Every mistake:** one line in the subject's *Mistakes* list. Solve it again after 3 days.

*With the Yukti plugin, add these as routines: you tick them off and see your days in a row.*

## ❓ What I want to find out
*My personal research. Give a big question its own note with the template `T - Question`.*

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

**Help with notes:** [[How to Take Smart Notes]] · [[Thinking Toolkit]] · [[Knowledge]]

## 🪞 Ask myself
- Which subject am I avoiding, and what is the first small step?
- Could I explain this week's hardest topic to a friend?
- Am I studying, or only sitting with a book open?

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
