---
type: area
tags: [type/area, area/money]
review-cadence: monthly
---

# 💰 Money & Finance

> You don't need much money to learn how to handle it. Learn it now, while mistakes are small.

## 🎯 The standard
- I know what came in and what went out this month
- I put a little aside first, then spend the rest
- Fees and dues are paid before the last day
- I never share an OTP, PIN or password with anyone

## 📊 Where I am now
**Score /10:** 
**Getting better or worse:** 
**Last looked at:** 

## 📅 My months
Every month, make a note in this folder with the template `T - Money Month`. Write what you spend there, once every few days.

```base
filters:
  and:
    - 'type == "money"'
    - '!file.inFolder("08_Meta")'
views:
  - type: table
    name: Months
    order:
      - file.name
      - month
    sort:
      - property: month
        direction: DESC
    limit: 12
```

## 🎯 What I'm saving for
| What | Amount | By when | So far |
| --- | --- | --- | --- |
| For a bad day: one month of basic costs |  |  |  |
|  |  |  |  |

## 🎓 Fees, scholarships and loans
| What | Amount | Last day | Papers needed | Done |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 🔁 What I pay every month
| What | Amount | Do I still use it? |
| --- | --- | --- |
|  |  |  |

**Basics:** [[Money Basics]]. Never write card numbers, PINs or passwords in this vault.

## 🪞 Ask myself
- What did I buy this month that I don't even remember?
- Which app or plan do I pay for and not use?
- If no money came next month, how many days could I manage?
- Whom do I owe, and who owes me?

## 📝 Notes and projects in this area
```base
filters:
  and:
    - 'file.hasLink(this.file) || file.hasTag("area/money")'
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
