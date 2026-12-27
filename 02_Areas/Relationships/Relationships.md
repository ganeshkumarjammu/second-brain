---
type: area
tags: [type/area, area/relationships]
review-cadence: monthly
---

# ❤️ Relationships

> Friends, family and teachers carry you through the hard weeks. Stay in touch before you need them.

## 🎯 The standard
- I call home, and not only when I need something
- I have two or three friends I can be honest with
- I help others, and I ask for help

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 👥 People close to me
| Person | Last talked | Next time |
| --- | --- | --- |
|  |  |  |

## 🎓 Teachers and seniors who can guide me
| Person | Subject or topic | What to ask |
| --- | --- | --- |
|  |  |  |

## 🏠 My family
| Person | What matters to them now | What I can do for them |
| --- | --- | --- |
|  |  |  |

## 🎁 Birthdays
| Person | Date | Idea |
| --- | --- | --- |
|  |  |  |

## 👤 Everyone
```base
filters:
  and:
    - 'file.inFolder("06_People")'
    - 'type == "person"'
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

**Useful:** [[Emergency Contacts]] · [[Writing to Teachers and Offices]]

## 🪞 Ask myself
- Who have I not talked to for a month and miss?
- Who makes me better, and who only drains me?
- Who could I introduce to someone who can help them?
- When did I last listen without giving advice?
- Am I saying yes because I want to, or because everyone does?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/relationships")'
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
