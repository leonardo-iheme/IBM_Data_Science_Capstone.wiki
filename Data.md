All the data used in this project were obtained from various sources on the internet. While some were ready to use, others had to be wrangled and cleaned. Data manipulation was performed with _Python_, using mostly the _Pandas_ library. The data was collected towards building the attributes of each neighborhood bearing in mind the factors that could affect a coffee experience. It is worth noting that the data may be limited in some cases because I used free tier accounts but it gives a good sense of proportions.
## Population & Demographics Data
Since the region of interest (ROI) has been narrowed down to Beşiktaş and Kadıköy, I could crawl the web and scrape using _beautiful soup_ to obtain such information as: 
* The list of neighborhoods in each district,
* The population of each neighborhood, and
* The average price of residential rent at each neighborhood

## Geographical Data
To locate the neighborhoods, I leveraged on Google Maps API and the [Open Street maps project](https://www.openstreetmap.org). The information obtained from the respective sources are as follows:
* Google maps: coordinates as longitude and latitude pairs
* Open street maps: neighborhood boundaries as polygon coordinates which were then converted to *geojson* files using an API provided by [geojson.io](http://geojson.io/)

## Location Data
The list of coffee shops was obtained by querying [foursquare](https://foursquare.com/) through the API. As I use a free tier account, the results of my queries were limited in some cases.

With the data, properly processed and organized, it will be possible to discover hidden trends, cluster neighborhoods, and of course, decide on where to enjoy a delightful cup of coffee.