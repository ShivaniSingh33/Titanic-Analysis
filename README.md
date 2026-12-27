# Titanic-Safety-Analysis
A Pandas analysis of 891 Titanic passengers, exploring how class, gender, age and family size related to survival.


# Titanic: Who Got a Seat to Safety?
### Six questions from 1912, turned into a safety playbook for today

![Python](https://img.shields.io/badge/Python-3-blue)
![Pandas](https://img.shields.io/badge/Pandas-Analysis-purple)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-teal)
![Focus](https://img.shields.io/badge/Focus-Passenger%20Safety-orange)

> Most projects ask who survived. This one also asks: what should we do about it?

## The story in four numbers
| 38% | 74% vs 19% | 63% vs 24% | 97% vs 50% |
|:---:|:---:|:---:|:---:|
| Survived overall | Women vs men | First vs third class | First vs third class women |

## Six questions, direct answers

### 1. How many made it out?
**About 38%.** For most people on board in this data, the evacuation failed.


**Do today:** Plan for everyone on board. Check that lifesaving capacity covers all passengers and crew, and record the check before every departure.

### 2. Could a better ticket improve your chances?
**The pattern says yes.** 63% in first class, 47% in second, 24% in third.


**Do today:** Time the walk from every cabin zone to the lifeboats, then fix the slowest route first.

### 3. Was "women first" more than a saying?
**Yes, it shows clearly.** 74% of women survived, against 19% of men.


**Do today:** Give crew a written boarding order based on who needs help, and practise it in drills.

### 4. Did that protection reach every woman equally?
**No.** 97% in first class, but only 50% in third.


**Do today:** Report drill results for each deck separately, so a good average cannot hide a weak area.

### 5. Did age matter?
**Young children did better.** 58% of those aged 12 or under survived, against 37% of others.


**Do today:** Note children and passengers needing assistance at booking, and assign a crew member to their zone.

### 6. Alone or together?
**Small groups did best.** Most larger families fared worse, though there were few of them.


**Do today:** Give each group one meeting point, and scan boarding cards there to find who is missing.

## Where to start
| Step | Action | Success measure |
|---|---|---|
| 1. Count | Check capacity against people on board | 100% covered on every trip |
| 2. Walk | Time every evacuation route | Slowest zone gets faster each drill |
| 3. Track | Scan passengers at assembly points | Fewer people unaccounted for |



## Behind the analysis
- **Data:** [891 passengers, 12 columns](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)
- **Cleaning:** filled 177 missing ages with the median (28), removed 2 rows without a boarding port, dropped Cabin, Name and Ticket
- **New feature:** FamilySize = SibSp + Parch + 1
- **Methods:** grouping, filtering, sorting and visualisation
