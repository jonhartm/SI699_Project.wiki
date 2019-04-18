## Methodology
### Raw Data Features and Preliminary Feature Engineering

The first set of features we looked at were just the indicators straight from the data set. All but two of the 44 variables were categorical&mdash;the total price of the requested resources and the number of students affected. From a literature review of a similar project based on Kiva, we identified log(total_price) as a significant variable. The remaining features were subjected to a Chi-squared test to narrow down which variables had the greatest bearing on the outcome of the proposal. In order of descending importance, these were:
* log(total price of the resources)
* if the school is in an urban school district
* the honorific of the teacher making the request (Mrs/Mr)
* if the teacher indicated their status as a "Teach for America" educator
* Month the proposal was submitted (June/July/August/September and December/January are the most likely months)
* Poverty level of the school (High/Highest poverty)
* Resource Type (Books/Supplies)
* Content Area (Music/Environmental Science/Math/Literacy/Language)

We also came across many other features&mdash;day of the week, magnet/charter school status, poverty level&mdash;were not significant and didn't work out when attempting to improve our model.

A greedy logistic regression gave us an F1 score of ~0.4997 and so we then tried a few other prediction models including: random classifier, Extra Trees, Random Forest, Linear SVC, Ada Boost, and Gradient Boosted.

![Classifier F1 Scores](https://raw.githubusercontent.com/jonhartm/SI699_Project/master/images/classifierf1scores.png)

### Geospatial Data

### Text Analysis