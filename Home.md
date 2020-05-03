How Gentrification is Sweeping Across New York City Boroughs

Skyrocketing rents, racial transformation, greater education rates, increasing numbers of housing units, and rising household incomes. What do all of these characterizing factors have in common? They are all indicators of gentrification. 
Gentrification has already swept over countless New York City neighborhoods, from Williamsburg to the Lower East Side, displacing residents who struggle to afford the higher cost of living and changing the overall demographic of the neighborhood. The term “gentrification” is often thrown around without an understanding of its meaning and implications. The Centers for Disease Control and Prevention defines gentrification as “the transformation of neighborhoods from low value to high value.” In other words, it is what happens as a result of a series of economic and demographic trends overwhelming a particular space.

So, how can you know if your quaint New York City neighborhood will be hit next by an increase in rent or an influx of construction machinery? Or what the next trendy, up and coming neighborhood in New York City is that you will soon be visiting? Or what areas you should avoid in your real estate search if you want to avoid living in a gentrified neighborhood?

Using Big Data, we set out to answer these questions. 

Our Research Question: How can we predict what neighborhoods are likely to experience gentrification in the coming years?

Acquiring the Data
New York University’s Furman Center maintains neighborhood data profiles, broken down by community district, that include local housing and demographic information. Out of the 59 community districts in NYC, we used a random selector online to choose three community districts from each of the five NYC boroughs to include in our analysis. We used random selection to avoid introducing bias when choosing districts and to make our visualizations and conclusions easier for reviewers to digest. Next, we downloaded the Excel files for each of the 15 randomly selected community districts, read in the files, and extracted the information we deemed relevant to our gentrification investigation. This data included racial demographics, median household income, unemployment/poverty rates, and number of units authorized by new residential building permits in each community district in the years 2000, 2006, 2010, 2017, and 2018. The irregularly interspersed years were the only years data was collected and compiled in the Furman Center’s neighborhood data profiles. Using this extracted data, we ran analyses and created our gentrification predictor.

Graphing Trends and Correlations
We decided to use a series of line graphs to see how the different gentrification indicators vary in each community district over time. Line graphs provided clear visualizations so we could compare the districts within New York City overall, as well as within each borough. We investigated the percentage of white residents, median household income, and units authorized by new residential building permits from 2000 to 2018 in each of the 15 community districts randomly selected. BK refers to Brooklyn, BX to the Bronx, MN to Manhattan, QN to Queens, and SI to Staten Island. The numbers following each abbreviation refer to the community district number and have no other significance in our investigations. 

The percentage of white residents has remained pretty steady in each community district from 2000 to 2018, with the greatest decreases visible in BK10, SI01, and SI02. QN01 appears to have the greatest increase in percentage of white residents since 2000. Overall though, fluctuation is expected and this graph did not show anything astonishing.
![](https://ibb.co/Swp0nQD)

These graphs clearly show the diversity within NYC boroughs, specifically within Brooklyn, Manhattan, and Staten Island. In other words, the percentage of white residents in each district within a borough is generally not the same. However, the community districts within the Bronx are similar in the percentage of white residents over time, with the value remaining close to 0%. So while there was not anything of much interest to consider from the graph including all NYC boroughs, these graphs broken down by borough offered some interesting observations.   


Median household income across New York City community districts, like percentage of white residents, has maintained steady. However, there has been a large increase in median household income in MN01 over time, increasing about $40,000 since 2000. This district clearly sticks out from the others included.

Community districts within a borough have similar incomes, with Manhattan remaining an exception. MN12 and MN01 have differed in median income by over $50,000 from the years 2000 to 2018, and in the more recent years, have differed by nearly $100,000. For one borough, this is a significant level of fluctuation and emphasizes the concentration of affluent residents in certain districts. 

There do not appear to be clear trends in units authorized by new residential building permits when comparing community districts, irrespective of borough. There is great fluctuation in units authorized over the years. Of note, almost all community districts experienced a decrease in units authorized in 2010. Maybe this is a delayed result of the 2008 recession and corresponding housing crisis, since the number of permits increased thereafter. 


For the most part, when broken down by borough, the community districts within a given borough follow the same general trend in units authorized by new residential building permits. Staten Island community districts have all significantly decreased in units authorized from 2000 until the present. The remaining four boroughs demonstrate great fluctuation. BX01 is unique in that the number of units authorized increased greatly from 2000 to 2017, but from 2017 to 2018, experienced a large drop in number. The drop was also present in the other two Bronx community districts, but the increase from 2000 to 2017 was not as drastic in these two.

We concluded our visualization of trends by plotting the percentage of white residents vs. median household income by district in the year 2018. We thought that if increasing levels of both were predictive of gentrification, then they should be increasing in a similar, linear fashion themselves. So, we plotted the values, calculated a line of best fit, and determined the.

The value of r, the correlation coefficient, is 0.8339, which indicates a strong, positive correlation between percentage of white residents in a community district and median household income, both measured as of 2018. The value of r2 is 0.6955, meaning that 69.55% of the variability in median income can be explained by the percentage of white residents in a given community district. This confirmed that these indicators vary together and can thus be used side-by-side as predictors of gentrification.

Through the machine learning predictor, we can see the 

Conclusions
There are of course limitations to our analysis. We randomly selected 15 out of a possible 59 NYC community districts to use in our analysis. Including all districts would have been more ideal as it would allow us to be more confident in our conclusions. However, we were interested in overall trends and wanted a solid representation of each borough, which the three randomly selected districts provided. To improve our research and better understand our data set, we could have included more indicators of gentrification and maybe performed sentiment analysis of tweets or legislation from mayors to get a sense of relevant and noteworthy proceedings taking place in each district.

You can check out our code and data sets here. Hopefully you learned something new from us about gentrification and how it is tearing through New York City.

