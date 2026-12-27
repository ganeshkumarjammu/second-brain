---
type: dashboard
tags: [meta/dashboard]
---

# 🧠 Knowledge

`Capture → Fleeting → Literature → Permanent → Use it`

## ⚡ Fleeting: decide within a week
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Fleeting")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - file.ctime
    sort:
      - property: file.ctime
        direction: ASC
```

## 📚 Literature: notes about a source
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Literature")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - author
      - area
    sort:
      - property: file.mtime
        direction: DESC
    limit: 20
```

## 💎 Permanent: ideas in my own words
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Permanent")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - area
      - confidence
    sort:
      - property: file.mtime
        direction: DESC
```

## ❓ Open questions
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Questions")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - area
      - status
    sort:
      - property: status
        direction: DESC
```

## 🧠 Mental models
```base
filters:
  and:
    - 'file.inFolder("04_Resources/Mental-Models")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
    sort:
      - property: file.name
        direction: ASC
```

---

> Once a week, open an old permanent note and link it to a new one. That's how you notice that two ideas you learned months apart are the same idea.
