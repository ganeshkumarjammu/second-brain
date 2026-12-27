---
type: area
tags: [type/area, area/relationships]
review-cadence: monthly
---

# ❤️ Relationships

> The single strongest predictor of a good life. Also the easiest area to let quietly decay while you're "busy".

## 🎯 The standard
- The people who matter hear from me without needing to chase
- I'm present when I'm with people — phone away
- I give more than I take, and I ask when I need help
- I actively make new connections, not just maintain old ones

## 📊 Current state
**Score /10:**
**Trending:**
**Last reviewed:**

## 👥 Inner circle — reach out monthly
| Person | Last contact | Next touch |
|---|---|---|
|  |  |  |

## 🤝 Keep warm — reach out quarterly
| Person | Last contact |
|---|---|
|  |  |

## 🌱 Want to know better
- 

## 🎁 Gift & occasion tracker
| Person | Date | Idea |
|---|---|---|
|  |  |  |

## 👤 All people notes
```base
filters:
  and:
    - 'file.inFolder("06_People")'
    - '!file.name.startsWith("_About")'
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

## 🪞 Review prompts
- Who have I not spoken to in 3+ months that I'd be sad to lose?
- Who has been giving more than receiving in our relationship lately?
- Who drains me, and why do I keep saying yes?
- When did I last reach out to someone with no agenda?
- Am I a person others would want in *their* inner circle?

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
