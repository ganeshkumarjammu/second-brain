---
type: monthly
month: "{{date:YYYY-MM}}"
tasks: false
tags: [journal/monthly]
---

# {{date:MMMM YYYY}}

## 📖 The month in one paragraph


## 🏆 Top 3 accomplishments
1.
2.
3.

## 📉 Top 3 disappointments — and what they taught me
1.
2.
3.

## 🚀 Projects
**Completed:**
**Started:**
**Killed (and why):**
**Stalled (be honest about why):**

## 🧠 Intellectual growth
**Books/courses finished:**
**Best idea I encountered:**
**Belief I changed my mind about:**
**Skill measurably better than last month:**

## 🔗 Permanent notes written
```base
filters:
  and:
    - 'file.inFolder("05_Notes/Permanent")'
    - '!file.name.startsWith("_About")'
    - 'file.ctime > now() - "30 days"'
views:
  - type: table
    name: Notes
    order:
      - file.name
      - area
    sort:
      - property: file.ctime
        direction: DESC
```

## 🩺 Area audit
Which area did I neglect most?
What is the cost of continuing to neglect it?

## 💰 Money
**In / Out / Saved:**
**Biggest waste:**
**Best purchase:**

## 🎯 Next month
**Theme for the month:**
**3 outcomes:**
1.
2.
3.
**One habit to install:**
**One thing to stop doing:**
