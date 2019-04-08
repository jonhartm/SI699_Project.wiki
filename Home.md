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
Our project shares many similarities with others involving building a prediction model and performing a feature analysis for such programs/platforms as [Kickstarter](https://www.kickstarter.com/) and [Kiva](https://www.kiva.org/). To get an understanding of where to begin and the type of work that's already been done on similar platforms, we 