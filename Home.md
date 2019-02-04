Welcome to the Functional-compactness wiki!

Functional compactness comprises both of travel times from a central point (i.e. the central post office of a ZIP code) and the drop off locations within an area. I therefore employ a combination of publicly available U.S. Census population data and the Google Map Distance Package for R. I calculate the functional compactness as the sum of all travel times to population clusters within a ZIP code from its geographic centroid. The R script works in several stages. First, the Census Block Group (CBG), ZIP Code Tabulation Area (ZCTA), and ZIP Code centroid shapefile data are read in. Next, the CBG centroids are calculated and then overlaid with ZCTA shapefiles. The script then extracts the coordinates from the ZCTA and CBG centroid data and creates a dyadic data set. The dyadic data is then run through a loop that calculates and stores the travel times and distances between a set of coordinates. In total, there are 216,865 travel time requests. At least two requests can be made every second, which leads the total run time for every ZIP code within the U.S. at approximately 30 hours. However, in order to take advantage of the free 20,000 requests attainable per day with the Google API, the script runs calculations by state and up to 20,000 requests. Upon completion, the script weights the travel time between points by the population, and then computes the cumulative travel time per ZIP code by population weighted hours. Therefore, a ZIP code can be considered compact by reducing the population, making use of efficient transportation infrastructure, or both. I ran initial results for Texas given that the state is home to some of America’s largest cities, along with the most populous ZIP code 79936. Additionally, Texas is the second largest by land mass and varies greatly in regards to transportation infrastructure. The results reveal great variance, with ZIP code 75669 in Long Beach, Texas the most compact at effectively zero for cumulative travel time in hours, to approximately 257 for ZIP Code 78521 in Brownsville, Texas. 


An important finding is that there is not a simple linear relationship between ZIP Code population and functional compactness. Rather, while a high population is a necessary condition for a non-functionally compact ZIP code, it is not sufficient. There are eight outlier ZIP codes with cumulative travel times over 100. Therefore, it would appear to be the case that while most ZIP codes make effective use of minimizing population and taking advantage of transportation infrastructure, there are some ZIP Codes that can be considered overburdened and susceptible to mailing inefficiencies, such as delayed or lost packages. 


![example_zip](https://user-images.githubusercontent.com/47302709/52214916-e1b1ad00-2860-11e9-84b7-081d929d3fd0.jpg)


![zip_fxncomp_hist](https://user-images.githubusercontent.com/47302709/52180942-0141ca80-27ba-11e9-856e-d6e5fbd141a6.jpg)


##Texas ZIP Code Functional Compactness
![texas_zips_map](https://user-images.githubusercontent.com/47302709/52180834-00f4ff80-27b9-11e9-84e9-853bf08c3d49.jpg)

##Distribution of ZIP Code Functional Compactness by Logged Population
![zip_pop_by_comp](https://user-images.githubusercontent.com/47302709/52180856-34378e80-27b9-11e9-9949-13f20eb3038d.jpg)