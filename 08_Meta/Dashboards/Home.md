---
type: dashboard
tags: [meta/dashboard]
---

# 🏠 Home

> [!tip] Keep this page open: right-click its tab → **Pin**.

## Today
| I want to… | Do this |
| --- | --- |
| Choose what to do | *Top 3 today* in the daily note, from the tasks below |
| Write down what I did | `Ctrl+Alt+L` |
| Time something | `Ctrl+Alt+F` |
| Open today's note | The calendar icon on the left, or `Ctrl+P` → *Open today's daily note* |
| Save a thought for later | [[Inbox]] |

*With the Yukti plugin: the board icon on the left opens Today, your projects and your routines.*

## Projects
```base
filters:
  and:
    - 'file.inFolder("03_Projects")'
    - 'type == "project"'
views:
  - type: table
    name: Projects
    order:
      - file.name
      - area
      - deadline
      - status
    sort:
      - property: deadline
        direction: ASC
```

## Open tasks
```query
task-todo:/[^\s\[\]*-]/ -path:08_Meta -path:07_Archive -file:README
```

## Ideas
```query
tag:#idea -path:08_Meta -file:Inbox
```

## Areas of life
```base
filters:
  and:
    - 'file.inFolder("02_Areas")'
    - 'type == "area"'
views:
  - type: table
    name: Areas
    order:
      - file.name
      - review-cadence
    sort:
      - property: file.name
        direction: ASC
```

## Reading now
```base
filters:
  and:
    - 'file.inFolder("04_Resources/Books")'
    - 'status == "reading"'
views:
  - type: table
    name: Books
    order:
      - file.name
      - author
      - started
```

---

**Go to:** [[START-HERE]] · [[FAQ]] · [[Review Hub]] · [[Knowledge]] · [[Reading]] · [[Master MOC]]
