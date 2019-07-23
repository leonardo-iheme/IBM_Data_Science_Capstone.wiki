All the data used in this project were obtained from various sources on the internet. While some were ready to use, others had to be wrangled and cleaned. Data manipulation was performed with _Python_, using mostly the _Pandas_ library. The data was collected towards building the attributes of each neighborhood bearing in mind the factors that could affect a coffee experience. It is worth noting that the data may be limited in some cases because I used free tier accounts but it gives a good sense of proportions.
## 2.1 Population & Demographics Data
Since the region of interest (ROI) has been narrowed down to Beşiktaş and Kadıköy, I could crawl the web and scrape using _beautiful soup_ to obtain such information as: 
* The list of neighborhoods in each district,
* The population of each neighborhood, and
* The average price of residential rent at each neighborhood

## 2.2 Geographical Data
To locate the neighborhoods, I leveraged on Google Maps API and the [Open Street maps project](https://www.openstreetmap.org). The information obtained from the respective sources are as follows:
* Google maps: coordinates as longitude and latitude pairs
* Open street maps: neighborhood boundaries as polygon coordinates which were then converted to *geojson* files using an API provided by [geojson.io](http://geojson.io/)

## 2.3 Location Data
The list of coffee shops was obtained by querying [foursquare](https://foursquare.com/) through the API. As I use a free tier account, the results of my queries were limited in some cases.
***
The features which will be extracted from the data include the **number of coffee shops per neighborhood, the average distance from the center of the neighborhood to the seaside, the estimated number of people served by a coffee shop in each neighborhood, and the socioeconomic status of each neighborhood**. With the extracted features, exploratory as well as inferential data analysis will be carried out. Finally, the neighborhoods will be clustered using machine learning.