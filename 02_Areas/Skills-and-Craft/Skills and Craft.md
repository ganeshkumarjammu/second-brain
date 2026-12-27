---
type: area
tags: [type/area, area/skills]
review-cadence: monthly
---

# 🛠 Skills & Craft

> Marks open the first door. What you can do opens the others.

## 🎯 The standard
- I practise one skill outside my course at a time
- I make something with it, not only watch videos
- I can show my work to someone

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🎯 My skills
| Skill | Level | What I made with it |
| --- | --- | --- |
|  |  |  |

**Useful for every student:** clear writing, speaking in front of people, spreadsheets, typing, one more language, basic coding, cooking.

## 📚 Skill logs
*Make one with the template `T - Skill Learning Log`.*

```base
filters:
  and:
    - 'type == "skill"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Skills
    order:
      - file.name
      - level
    sort:
      - property: file.mtime
        direction: DESC
```

## 🧪 How to practise
1. Do what is a little too hard for you.
2. Ask someone to look at it soon.
3. Work on the weakest part first.
4. Finish small things often.

## 🪞 Ask myself
- Which one skill would make everything else easier?
- Am I making things, or only saving tutorials?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/skills")'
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
