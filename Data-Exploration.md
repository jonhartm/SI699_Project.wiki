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

### Maps
![Projects by State](https://github.com/jonhartm/SI699_Project/blob/master/images/overall_map_cropped.png)
Looking at the number of projects by state in the map above, we can see that there are more teachers on the East Coast, Midwest, and South asking for assistance than on the West Coast. Additionally, on the West Coast, the project requests appear to be coming from Washington and California.

We decided then to look at things regionally and in the map below you can see the project completion rate by state where the darker blue indicates a lower completion rate. The southern states, such as South Carolina, Georgia, and Alabama have a lower completion rate compared to Washington or New Hampshire.

![Completion Rate by State](https://github.com/jonhartm/SI699_Project/blob/master/images/compl_rate_overall_map_cropped.png))

We wondered if perhaps this data was skewed by the resources asked and when we plotted the most commonly requested resource by state (below), it was interesting to discover that the majority of country requested supplies (like books or classroom furnishings) compared to California, Mississippi, Georgia, and Alabama requesting technological supplies.

![Most Common Resource by State](https://github.com/jonhartm/SI699_Project/blob/master/images/resource_by_state_cropped.png)

Additionally, we thought that the amount each project requested might have impact the completion rate so we examined the median completion price by state (below) and discovered that while the southern states had a lower rate of completion, the median cost of their projects wasn't as high as the Pacific Northwest (which had a higher completion rate).

![Median Completion Price by State](https://github.com/jonhartm/SI699_Project/blob/master/images/median_price_cropped.png)
