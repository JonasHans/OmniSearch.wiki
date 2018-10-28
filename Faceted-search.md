# Faceted search 
Reuters contains "categories" which include 5 main features. These are respectively: Topic, places, organizations, people and exchanges. The reuters dataset has an external file of categories which was used during indexing to relate articles to categories. The faceted search works as an AND relationship, meaning the more categories you select, the narrower your search becomes.
![](./../raw/master/images/facet.PNG)

# Example
This example show the facets for the query "oil". We have selected as a topic "crude" and this gives us 575 results. 
![](./../raw/master/images/facet1.PNG)

This second example shows the same query only now we have added "usa" as a place. 
![](./../raw/master/images/facet2.PNG)

This third example shows, again, the same query, only now with "crude", "usa" and "uk" which leaves us with only 10 results.
![](./../raw/master/images/facet3.PNG)

# Evaluation
The facets work exactly as intended and perform quite well. The only thing is that we have implemented it via elastic search, meaning that for every facet we add or remove, we have to query the elastic search API again. This is not the most efficient way, but it does provide the best results which is why we choose to implement it this way.
