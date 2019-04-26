# **Predicting the Success of DonorsChoose.org Projects**
SI 699-004 // WINTER 2019

Maintained by [Jonathan Hartman](https://github.com/jonhartm) and [Tammy Nguyen](https://github.com/thanhthusongnguyen)

_Last Updated: April 1, 2019_

## What is this?
Our capstone project for the [University of Michigan's Master of Science in Information](https://www.si.umich.edu/content/msi) Program. We decided to analyze a public data set provided by [DonorsChoose.org](https://research.donorschoose.org/t/download-opendata/33) published in 2016 which contains information about all DonarsChoose.org classroom projects. Things like project descriptions, donation information, and resource requests are included in this dataset which spans from 2002 through 2016.

## What are we doing?
We were interested in a general two part analysis of the data:
* A trend analysis to see if we could uncover any interesting patterns regarding educational funding in the United States
    + As DonorsChoose.org classroom projects are the education equivalent of a GoFundMe, we thought that we might be able to identify particular needs in terms of consumables, resources, or basic supplies for given schools or districts.
* To find out if there were any particular features of a DonorsChoose classroom projects that we could identify as having a significant impact on the end result: completed funding or failed and expired. To this end, we analyzed the initial dataset, performed some linguistic analysis of project essays, and expanded the dataset with other data from the National Center for Education Statistics

## Background
### Literature Review
Our project shares many similarities with others involving building a prediction model and performing a feature analysis for such programs/platforms as [Kickstarter](https://www.kickstarter.com/) and [Kiva](https://www.kiva.org/). To get an understanding of where to begin and the type of work that's already been done on similar platforms, we look at the following papers:
* [A Better World for All: Understanding and Promoting Micro-finance Activities in Kiva.org](https://smartech.gatech.edu/bitstream/handle/1853/49182/GT-CSE-2013-03.pdf?sequence=1&isAllowed=y) by Jangel Choo, Changhyun Lee, Daniel Lee, Hongyuan Zha, and Haesun Park
* [Kiva.org: Crowd-Sourced Microfinance & Cooperation in Group Lending](https://dash.harvard.edu/bitstream/handle/1/3757699/Hartley_Kiva_DASH.pdf) by Scott Hartley
* [Understanding pro-social landing: prediction of funding time using loan descriptions on Kiva](https://cs224d.stanford.edu/reports/ShenYin.pdf) by Zi Yin and Yuanyuan Shen

### Data Sets
#### DonorsChoose.org
The data set is composed of two parts: a compressed CSV which contains data spanning from September 2009 to October 2016 and an API which covers all projects. Unfortunately, both parts don't match up entirely; there are some variables in the CSV that aren't in the API and the API contains variables such as image information and more detailed teacher and school information that aren't included in the CSV. Additionally, the data from the [API](https://research.donorschoose.org/t/download-opendata/33) is separated in the following files/categories: project, donation, project resource, project essays, giving page, projects associated with each giving page, and gift card. The primary focus of our project will be on the projects and project essays data.

#### National Center for Education Statistics
The Department of Education has a primary database, [The Common Core of Data](https://nces.ed.gov/ccd/), which contains Public Elementary/Secondary School Universe Survey Data dating back to 1986. These data files include basic information and descriptive statistics&mdash;such as student membership by grade, race/ethnicity, and sex and counts of students eligible for free or reduced-price lunches&mdash;about all public elementary and secondary schools in the US.

We built a data set for the years corresponding with our DonorsChoose.org data set and unfortunately were met with three different file structures which we had to consolidate and match. Prior to 2007, the data files were saved as DAT files and separated by states A-I, K-N, and O-W respectively. From 2007-2014, the files were consolidated into one single data file. Finally, from 2014 onward, the data is separated by geographic data, lunch program eligibility, school characteristics, staff, membership, and directory.

## Data Exploration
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

### Findings and Outcomes
*Features most related to successful proposals*:
* Low Dollar Amounts
* Urban School District
* Honorific (Mrs. or Ms.)
* Identifies as Teach For America Educator
* Month Proposal Is Submitted
  * Aug/Sept - Beginning of School Year
  * Dec/Jan - Holiday Season
* Very High/High Poverty
* Resource Type
  * Books, Musical Instruments, Science Equipment
* Content Area
  * Language, History, Arts

*Features most related to failed proposals*:
* High Dollar Amounts
* Requests for Technology
* Geographic region
  * South

### Recommendations/Conclusion

**Teachers**

While factors like school location or poverty level are uncontrollable, teachers can try to increase the likelihood of project success by making requests around August, September, and December, involving topics surrounding engagement, knowledge, culture, language, and design, and attempting to keep project price low.

**DonorsChoose.org**

As geographic region and urban vs. rural school districts play a role in project success DonorsChoose.org can bolster these projects in their filtering system as donors search through projects in an effort to help project success. Additionally, since high cost projects have a lower likelihood of funding, perhaps DonorsChoose.org can help subsidize
funding to help lower the project cost and increase project completion.

**Government**

Evidently, there is a disparity between education funding provided by the government and need especially in urban and high poverty areas. Most surprising is the funding requested for basic supplies and in the language, history, and art sectors. In the last few years, the focus has been on STEM related education but as evident from the data here, teachers and donors (and therefore citizens) are prioritizing funding for the humanities in the education system.

**Conclusions**

We integrated ethnic breakdown into our analysis and we discovered that schools with a higher proportion of Black, non-Hispanic students had a higher need for projects involving Topic 4 (Figure 4). We would have loved to examine this trend more thoroughly among other ethnicities.
If time permitted, we also would have liked to examine government spending data into our analysis to examine the relationship between federal and state funding levels and project requests.
Donors obviously have preferences and biases when selecting projects to fund as evident by their choice to fund projects in the humanities and within their own community. It would be very enlightening to include persuasion and social influence theories, such as in-group vs. out-group, to predict and impact project success.

### Authors and Acknowledgement
This is a final project presentation of SI 699: Big Data Analytics. We thank Professor Qiaozhu Mei for his guidance and encouragement and our fellow classmates for their feedback and support.