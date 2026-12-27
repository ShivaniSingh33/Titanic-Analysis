# Titanic-Safety-Analysis
A Pandas analysis of 891 Titanic passengers, exploring how class, gender, age and family size related to survival.


# Titanic: Who Got a Seat to Safety?

![Python](https://img.shields.io/badge/Python-3-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-purple)
![Focus](https://img.shields.io/badge/Focus-Passenger%20Safety-orange)

This project reads the Titanic data as a safety review. Instead of stopping at "who survived", it asks what a ship operator could do differently with that knowledge.

## What makes this version different
Each finding is turned into an action, with a way to carry it out and a way to check whether it works.

## Dataset
[Titanic dataset](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv): 891 passengers, 12 columns.

## Data preparation
| Issue | Decision | Reason |
|---|---|---|
| Age missing in 177 rows | Filled with the median (28) | Keeps the passengers; the median resists extreme values |
| Embarked missing in 2 rows | Removed those rows | Very little data is lost |
| Cabin missing in 687 rows | Dropped the column | Too incomplete to use here |
| Name, Ticket | Dropped | Not used in this analysis |

A new column, FamilySize (SibSp + Parch + 1), records group size. The final data has 889 passengers.

## Questions and answers

### 1. Did the price of the journey affect the chance of surviving it?
Yes, strongly. Survival was 63% in first class, 47% in second and 24% in third.

### 2. Was "women first" visible in the numbers?
74% of women survived compared with 19% of men. Class still mattered: 97% of first class women survived, against 50% in third class.

### 3. Were children better protected?
Partly. Passengers aged 12 or under survived at 58%, others at 37%. Missing ages were filled with 28, so treat this as an estimate.

### 4. Was it safer to travel alone or with family?
Small families did best. Survival was 30% for solo travellers, 55% to 72% for groups of two to four, and mostly much lower for larger groups, which were few in number.

## From findings to action
These are proposals suggested by the data. They have not been tested.

| Concern | Action | How to carry it out | How to measure it |
|---|---|---|---|
| Lower survival in third class | Equal access to lifeboats from every deck | Map the walking route from each cabin zone, remove locked or confusing points, assign crew to each zone | Evacuation drill time per zone |
| Large groups fared poorly | Plan for families as one unit | Record group size at booking, place groups near assembly points, name a meeting spot on the boarding pass | Time taken for each group to assemble complete |
| Solo travellers fared poorly | Make sure nobody is missed | Scan boarding cards at assembly points and send crew to check unscanned cabins | Passengers unaccounted for after a fixed time |
