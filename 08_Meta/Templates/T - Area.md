---
type: area
created: "{{date:YYYY-MM-DD}}"
tags: [type/area]
review-cadence: monthly
---

# {{title}}

## 🎯 Standard I hold myself to
<!-- Areas don't have deadlines, they have STANDARDS. What does "maintained well" look like here? -->


## 📊 Current state (be honest)
**Score /10:**
**Trending:** up / flat / down
**Last reviewed:**

## 🎯 12-month vision


## 🔁 Habits & routines that serve this area
- 

## 📈 Metrics I track
| Metric | Current | Target |
|---|---|---|
|  |  |  |

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file)'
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

## 📚 Key resources
- [[ ]]

## 🪞 Review prompts
- What's the bottleneck in this area right now?
- What am I doing here out of habit rather than intention?
- What would a 10/10 in this area cost me?
