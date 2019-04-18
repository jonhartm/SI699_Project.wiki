## Methodology
### Feature Exploration/Selection
A greedy logistic regression gave us an F1 score of ~0.4997 and so we then tried a few other prediction models including: random classifier, Extra Trees, Random Forest, Linear SVC, Ada Boost, and Gradient Boosted.

![Classifier F1 Scores](https://raw.githubusercontent.com/jonhartm/SI699_Project/master/images/classifierf1scores.png)

From our original list, we discovered a few other features that were significant to our model such as the month in which the project was submitted, the log of the total price of the project, and the log value of the number of students reached. We also came across many other features&mdash;day of the week, magnet/charter school status, poverty level&mdash;were not significant and didn't work out when attempting to improve our model.

From our list of features determined by logistic regression greedy feature selection, we ran chi square tests on features and ranked them to determine the top 10:
* Teach for America status
* Rural
* Urban
* Mrs.
* Ms.
* April
* May
* September
* High Poverty
* Highest Poverty

### Geospatial Data

### Text Analysis