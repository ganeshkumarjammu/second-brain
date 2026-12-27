---
type: dashboard
tags: [meta/dashboard]
---

# 🎓 Study Hub

## 📚 My subjects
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

## 🔁 Class notes to revise
```base
filters:
  and:
    - 'type == "class-note"'
    - 'revised == false'
    - '!created.isEmpty()'
    - 'date(created) < today() - "3 days"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: To revise
    order:
      - file.name
      - subject
    sort:
      - property: created
        direction: ASC
    limit: 15
```

## 📝 Newest class notes
```base
filters:
  and:
    - 'type == "class-note"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Class notes
    order:
      - file.name
      - subject
      - revised
    sort:
      - property: file.ctime
        direction: DESC
    limit: 15
```

## 📅 Exams coming up
```base
filters:
  and:
    - 'type == "subject"'
    - 'exam_date >= today()'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Exams
    order:
      - file.name
      - exam_date
      - teacher
    sort:
      - property: exam_date
        direction: ASC
```

---

## 🗓️ Four weeks before an exam
| When | Do |
| --- | --- |
| 4 weeks | List the topics. Mark each one: know it, partly, not yet |
| 3 weeks | Work on "not yet", starting with the topics worth the most marks |
| 2 weeks | Past papers, with a timer. Write down every mistake |
| 1 week | Only mistakes and formulas. One last full paper |
| The night before | Pack the bag: hall ticket, ID, pens, water. Sleep |

## ✍️ In the exam
1. Read the whole paper first.
2. Start with what you know. Leave hard ones for later.
3. Watch the clock: minutes ÷ marks tells you how long each mark may take.
4. Keep 10 minutes to check.
