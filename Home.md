# **Predicting the Success of DonorsChoose.org Projects**
SI 699-004 // WINTER 2019

Maintained by [Jonathan Hartman](https://github.com/jonhartm) and [Tammy Nguyen](https://github.com/thanhthusongnguyen)

_Last Updated: April 1, 2019_

## What is this?
Our capstone project for the [University of Michigan's Master of Science in Information](https://www.si.umich.edu/content/msi) Program. We decided to analyze a public data set provided by [DonorChoose.org](https://research.donorschoose.org/t/download-opendata/33) published in 2016 which contains information about all DonarChoose classroom projects. Things like project descriptions, donation information, and resource requests are included in this dataset which spans from 2002 through 2016.

## What are we doing?
We were interested in a general two part analysis of the data:
* A trend analysis to see if we could uncover any interesting patterns regarding educational funding in the United States
    + As DonorsChoose classroom projects are the education equivalent of a GoFundMe, we thought that we might be able to identify particular needs in terms of consumables, resources, or basic supplies for given schools or districts.
* To find out if there were any particular features of a DonorsChoose classroom projects that we could identify as having a significant impact on the end result: completed funding or failed and expired. To this end, we analyzed the initial dataset, performed some linguistic analysis of project essays, and expanded the dataset with other data from the US Census Bureau and the National Center for Education Statistics

## Background
### Literature Review
Our project shares many similarities with others involving building a prediction model and performing a feature analysis for such programs/platforms as [Kickstarter](https://www.kickstarter.com/) and [Kiva](https://www.kiva.org/). To get an understanding of where to begin and the type of work that's already been done on similar platforms, we look at the following papers:
* [A Better World for All: Understanding and Promoting Micro-finance Activities in Kiva.org](https://smartech.gatech.edu/bitstream/handle/1853/49182/GT-CSE-2013-03.pdf?sequence=1&isAllowed=y) by Jangel Choo, Changhyun Lee, Daniel Lee, Hongyuan Zha, and Haesun Park
* [Kiva.org: Crowd-Sourced Microfinance & Cooperation in Group Lending](https://dash.harvard.edu/bitstream/handle/1/3757699/Hartley_Kiva_DASH.pdf) by Scott Hartley
* [Understanding pro-social landing: prediction of funding time using loan descriptions on Kiva](https://cs224d.stanford.edu/reports/ShenYin.pdf) by Zi Yin and Yuanyuan Shen

### Data Sets
#### DonorsChoose
The data set is composed of two parts: a compressed CSV which contains data spanning from September 2009 to October 2016 and an API which covers all projects. Unfortunately, both parts don't match up entirely; there are some variables in the CSV that aren't in the API and the API contains variables such as image information and more detailed teacher and school information that aren't included in the CSV. Additionally, the data from the [API](https://research.donorschoose.org/t/download-opendata/33) is separated in the following files/categories: project, donation, project resource, project essays, giving page, projects associated with each giving page, and gift card. The primary focus of our project will be on the projects and project essays data.

#### National Center for Education Statistics
The Department of Education has a primary database, [The Common Core of Data](https://nces.ed.gov/ccd/), which contains Public Elementary/Secondary School Universe Survey Data dating back to 1986. These data files include basic information and descriptive statistics&mdash;such as student membership by grade, race/ethnicity, and sex and counts of students eligible for free or reduced-price lunches&mdash;about all public elementary and secondary schools in the US.

We built a data set for the years corresponding with our DonorsChoose.org data set and unfortunately were met with three different file structures which we had to consolidate and match. Prior to 2007, the data files were saved as DAT files and separated by states A-I, K-N, and O-W respectively. From 2007-2014, the files were consolidated into one single data file. Finally, from 2014 onward, the data is separated by geographic data, lunch program eligibility, school characteristics, staff, membership, and directory.

### Data Exploration
After downloading and importing the data, we had to do some data cleaning which primarily involved recasting some categorical and Boolean columns. Our initial exploration of the data allowed us to see that:
* There are 1.2 million project records
    + About 70.5% of projects are funded
    + 45% of projects are funded within the first 30 days of it's posting date
    + The median asking price for projects is $425
    + There is approximately 1-6 donors per project
* There are 6.5 million donations made
    + The median donation amount is $85
    + The most common donation amount is $25

![DonorsChoose Funds by Grade Level](https://raw.githubusercontent.com/jonhartm/SI699_Project/master/images/fundsbygrade.PNG)

Above is a bar chart that represents the funding status of all projects as separated by grade level.

## Maps
![Projects by State](https://github.com/jonhartm/SI699_Project/blob/master/images/overall_map_cropped.png)
Looking at the number of projects by state in the map above, we can see that there are more teachers on the East Coast, Midwest, and South asking for assistance than on the West Coast. Additionally, on the West Coast, the project requests appear to be coming from Washington and California.

We decided then to look at things regionally and in the map below you can see the project completion rate by state where the darker blue indicates a lower completion rate. The southern states, such as South Carolina, Georgia, and Alabama have a lower completion rate compared to Washington or New Hampshire.

![Completion Rate by State](https://github.com/jonhartm/SI699_Project/blob/master/images/compl_rate_overall_map_cropped.png))

We wondered if perhaps this data was skewed by the resources asked and when we plotted the most commonly requested resource by state (below), it was interesting to discover that the majority of country requested supplies (like books or classroom furnishings) compared to California, Mississippi, Georgia, and Alabama requesting technological supplies.

![Most Common Resource by State](https://github.com/jonhartm/SI699_Project/blob/master/images/resource_by_state_cropped.png)

Additionally, we thought that the amount each project requested might have impact the completion rate so we examined the median completion price by state (below) and discovered that while the southern states had a lower rate of completion, the median cost of their projects wasn't as high as the Pacific Northwest (which had a higher completion rate).

![Median Completion Price by State](https://github.com/jonhartm/SI699_Project/blob/master/images/median_price_cropped.png)

### Baseline Classifier/Evaluation
To determine a baseline for evaluation against our future prediction models, we ran a greedy logistic regression and found the following features to be most significant in determining project success:
* rural vs. urban
* poverty level
* subject area
    + positively associated subject areas: sports, music, environmental science
    + negatively associated subject areas: fitness, language, college prep
* resource type
* number of students impact
* state
* project cost
* Teaching for America status
* Honorific

What was most surprising about the above features was the importance of a teacher's Teacher for America status and their honorific. A teacher who is a part of the Teach for America program or who had the title of "Mrs." or "Ms." was more likely to have their projects fully funded. 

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

### Findings and Outcomes

### Discussion

### Limitations

### Authors and Acknowledgement

### Project Status