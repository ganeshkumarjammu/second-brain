---
type: area
tags: [type/area, area/home]
review-cadence: monthly
---

# 🏡 Home & Environment

> Your room decides half your habits. Make the good ones easy.

## 🎯 The standard
- My desk is clear when I start to study
- My papers are where I can find them in 2 minutes
- I do my share at home, in the hostel or in the flat

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 🪑 My study place
| What I want | What makes it easier |
| --- | --- |
| Study without the phone | the phone stays in another room or in the bag |
| Start fast | tomorrow's book is open on the desk tonight |
|  |  |

## 🧹 Room jobs
| Job | How often | Last done |
| --- | --- | --- |
| Clothes | every week |  |
| Clean the room | every week |  |
| Copy of notes, photos and files | every month |  |

## 📄 Where my papers are
| Paper | Original | Copy |
| --- | --- | --- |
| ID card |  |  |
| Mark sheets and certificates |  |  |
| Fee receipts |  |  |

**Basics:** [[Room and Laundry Basics]] · [[Important Papers]] · [[Staying Safe]]

## 🪞 Ask myself
- What in my room makes it easy to waste time?
- Is something broken that I've got used to?
- What does someone else always do at home that I could take over?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/home")'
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
