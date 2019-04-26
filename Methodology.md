## Raw Data Features and Preliminary Feature Engineering

The first set of features we looked at were just the indicators straight from the data set. All but two of the 44 variables were categorical&mdash;the total price of the requested resources and the number of students affected. Using a logistical regression with greedy feature selection we found the following features to be significant for our baseline model:
* if the school is in a urban school district
* poverty level of the school (high or highest poverty)
* subject area
    + positively associated subject areas: sports, music, environmental science
    + negatively associated subject areas: fitness, language, college prep
* resource type (books/supplies)
* number of students impacted
* state
* project cost
* if the teacher indicated their status as a "Teach for America" educator
* the honorific of the teacher making the request (Mrs./Mr.)

From a literature review of a similar project based on Kiva, we identified log(total_price) as a significant variable. The remaining features were subjected to a Chi-squared test to narrow down which variables had the greatest bearing on the outcome of the proposal. In order of descending importance, these were:
* log(total price of the resources)
* if the school is in an urban school district
* the honorific of the teacher making the request (Mrs/Mr)
* if the teacher indicated their status as a "Teach for America" educator
* the month the proposal was submitted
    + June/July/August/September and December/January are the most likely months
* poverty level of the school (high or highest poverty)
* resource type (books/supplies)
* content area (music/environmental science/math/literacy/language)

A logistic regression on our identified feature set gave us an F1 score of ~0.4997. Accuracy could be improved with more complex models, as in the below table, however as we were more concerned with identifying significant features rather than maximizing the accuracy of a model, we used a combination of a simple logistic regression and statistical tests. Should the model be important in the future, the Gradient Boosted Random Forest consistently outperformed the other models. 

![Classifier F1 Scores](https://raw.githubusercontent.com/jonhartm/SI699_Project/master/images/classifierf1scores.png)

## Geospatial Analysis
The data set included a Latitude/Longitude for each school, so we were able to leverage the [GeoPandas](http://geopandas.org/)package to do some geographical analysis. The data is split approximately 60/30/10 Urban/Suburban/Rural, and a quick plot of every data point shows that it more or less follows the population density of the US.

![Projects by State](https://github.com/jonhartm/SI699_Project/blob/master/images/overall_map_cropped.png)

We decided then to look at things regionally and discovered some regional variation within the projects. In the map below, you can see that project completion rates vary state to state. The darker blue colors indicates a lower completion rate and the southern states, such as South Carolina, Georgia, and Alabama have a lower average completion rate when compared to states like Washington or New Hampshire.

![Completion Rate by State](https://github.com/jonhartm/SI699_Project/blob/master/images/compl_rate_overall_map_cropped.png))

There was also regional variation present in the median price of the projects requested. We discovered that while the southern states had a lower rate of completion, the median cost of their projects wasn't as high as the Pacific Northwest (which had a higher completion rate).

![Median Completion Price by State](https://github.com/jonhartm/SI699_Project/blob/master/images/median_price_cropped.png)

We wondered if perhaps this data was skewed by the resources asked and when we plotted the most commonly requested resource by state (below), it was interesting to discover that the majority of country requested supplies (like books or classroom furnishings) compared to California, Mississippi, Georgia, and Alabama requesting technological supplies.

![Most Common Resource by State](https://github.com/jonhartm/SI699_Project/blob/master/images/resource_by_state_cropped.png)

From this we were able to identify the region a school is located in as a fairly significant feature&mdash;specifically projects for schools which were located in the Northeast are more likely to be funded than the average, and projects from schools in the South were less likely to be funded.

## Text Analysis
The data set also contained the text of the essays for the majority (~95%) of the projects. After cleaning and tokenizing the essays, we selected a k of 12 for Latent Dirichlet Analysis based on coherence and perplexity scores. LDA was modeled with the [gensim](https://radimrehurek.com/gensim/) python package. The top 20 most significant terms in these topics are: 

1. kid, famili, commun, go, us, know, life, there, team, parent, just, been, food, program, if, money, wa, over, thing, first
1. scienc, hand, life, understand, interest, explor, novel, magazin, text, studi, around, topic, engag, knowledg, real, own, inform, discuss, anim, unit
1. math, game, hand, fun, center, concept, play, practic, engag, build, manipul, understand, number, kindergarten, while, small, learner, mathemat, explor, develop
1. comput, access, research, program, scienc, tablet, present, laptop, engag, tool, lesson, lab, video, futur, interact, chromebook, projector, share, prepar, internet
1. suppli, paper, pencil, printer, print, success, color, colleg, test, basic, calcul, if, math, complet, board, marker, hard, without, copi, notebook
1. stori, write, pictur, camera, share, listen, own, record, commun, video, digit, hear, author, could, photo, charact, great, parent, word, voic
1. art, creativ, paint, artist, cultur, suppli, color, draw, languag, commun, own, histori, design, express, explor, paper, divers, show, imagin, inspir
1. write, word, organ, kindergarten, letter, center, first, keep, small, place, practic, suppli, dure, own, writer, board, independ, know, learner, us
1. reader, librari, languag, english, listen, interest, literaci, learner, first, comprehens, access, independ, success, vocabulari, struggl, enjoy, text, improv, fluenci, build
1. sit, move, chair, comfort, while, rug, seat, physic, place, carpet, desk, space, dure, ball, play, focu, environ, movement, tabl, room
1. commun, special, disabl, social, academ, success, support, behavior, challeng, posit, autism, bulli, feel, emot, environ, life, sensori, develop, goal, peer
1. music, ipad, instrument, play, app, program, perform, band, comput, song, headphon, sound, there, practic, ipad_mini, sing, access, drum, us, kid

Of these, Topics 2 & 7 were significantly related to successful proposals and Topics 10, 6 & 4 were related to unsuccessful proposals. Relatedly, essays which contained Topic 7 but which had another topic as the dominant were also related to successful proposals, but with less significance. 

## Sentiment Analysis
Using the [VADER Sentiment](https://github.com/cjhutto/vaderSentiment) package, we looked at the positive, negative, neutral, and combined sentiment for each essay as well as the opening sentence. Although most scores were not correlated with either success or failure, the negativity score of the opening sentence of an essay was somewhat relevant to the overall success of the proposal. 