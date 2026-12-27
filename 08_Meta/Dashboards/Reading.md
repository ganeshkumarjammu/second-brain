---
type: dashboard
tags: [meta/dashboard]
---

# 📚 Reading

> Books outside your college subjects. What you read for a class is on [[Study Hub]].

## 📈 Pages and research, last 14 days
*From `reading_min`, `pages_read` and `research_min` at the top of your daily notes.*

```base
filters:
  and:
    - 'file.inFolder("01_Journal/Daily")'
    - 'type == "daily"'
views:
  - type: table
    name: Reading days
    order:
      - file.name
      - reading_min
      - pages_read
      - research_min
    sort:
      - property: file.name
        direction: DESC
    limit: 14
    summaries:
      reading_min: Sum
      pages_read: Sum
      research_min: Sum
```

## 📖 Reading now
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

## 🏁 Finished
```base
filters:
  and:
    - 'file.inFolder("04_Resources/Books")'
    - 'status == "finished"'
views:
  - type: table
    name: Books
    order:
      - file.name
      - author
      - finished
      - rating
```

## 📚 To read
```base
filters:
  and:
    - 'file.inFolder("04_Resources/Books")'
    - 'status == "to-read"'
views:
  - type: table
    name: Books
    order:
      - file.name
      - author
      - kind
```

## 🎬 Articles, videos and courses
```base
filters:
  and:
    - 'file.inFolder("04_Resources/Articles") || file.inFolder("04_Resources/Videos-and-Podcasts") || file.inFolder("04_Resources/Courses")'
    - '!file.name.startsWith("_About")'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - author
      - file.folder
    sort:
      - property: file.ctime
        direction: DESC
    limit: 25
```

---

## 📏 Rules that make reading actually pay off

1. **No note, no read.** If a book doesn't produce at least one Literature note, you didn't read it — you looked at it.
2. **Quit books.** 50 pages in, if it isn't worth your time, stop. Sunk cost is not a reading strategy.
3. **Every finished book owes you one action.** Write it in the "What I will actually DO" section.
4. **Re-read the greats.** One re-read of a great book beats three new mediocre ones.
5. **Read across areas.** All your best ideas will come from colliding two fields.
