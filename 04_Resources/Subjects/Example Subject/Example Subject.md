---
type: subject
status: active
teacher:
exam_date:
area: "[[Mind and Learning]]"
tags: [type/subject]
---

# Example Subject

> An example. Rename the folder and this note to your subject, or delete them.

**Teacher and room:** 
**What I want to score:** 
**How the marks are split:** 

## 📋 Topics
| Topic | Understood | Practised | Marks in past papers |
| --- | --- | --- | --- |
| Percentages | yes | 10 problems | 5 |
| Probability | partly | not yet | 8 |

## 📝 My notes for this subject
```base
filters:
  and:
    - 'file.inFolder(this.file.folder)'
    - 'file.name != this.file.name'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - created
      - revised
    sort:
      - property: created
        direction: DESC
```

## 🔧 Mistakes
<!-- topic - what I missed - the rule. Solve each one again after 3 days. -->
- Percentages - used the new price as the base - the base is always the old value

## 📄 Past papers
| Paper | Date | Score | Weakest topic |
| --- | --- | --- | --- |
|  |  |  |  |

## 🔗 Links and files
- 
