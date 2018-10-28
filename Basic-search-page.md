# Basic search page

The default view of our app shows the basic search page.
![](./../raw/master/images/basic.PNG)

## General indexing
Before we discuss the basic search page we need to adress some of the work which has been done to accomodate the search. The reuters database which we used for the search contains about 40.000 articles. Each article in our set has a number of tags(title, date etc.). We created a mapping JSON file which contains the tags which we wanted to make searchable in our app. This mapping is used in the elastic search index to read in all the articles. To index our dataset we converted all the articles to a JSON format, doing some text analyses and categorising based on external lists which were also provided in the data set. This JSON is than sent, in bulk, to the elastic search API which reads in all 40.000 documents in about 30 seconds. Now that all our data has been indexed, we can begin to query it via our app. 

## Basic searching
The basic search uses the 'simple string query' provided by elastic search. This method searches through all the fields which elastic search recognizes as text and calculates a score and rank based on this. This means that there is no distinction between words which may be in the 'title' value or the 'body' value (contain the body of text of an article). It also does not implement any weighing, meaning that the title is not more important than the body of text. This does not necessarily accomplish optimal results, since - generally - the title of a newspaper article will contain the most significant terms relating to the contents of the article.

## Examples
As can be seen below. The basic search returns a list of articles, which have a title and quick summary of the article. We can also see some other things like wordclouds and facets but we will discuss these later. As we can see in the examples, the results are good and adding more words narrows the scope of your search.

Example 1
![](./../raw/master/images/basicResult.PNG)

Example 2
![](./../raw/master/images/basicResult2.PNG)

## Evaluation / discussion
The basic search works very well, and is quite flexible in how it handles input. The only downside to our approach is we didn't use extensive text analysing, meaning that we didn't implement stemming for example. On the other hand, we do take stop words into account and use elastic search to filter these out. Furthermore, the search is very efficient and takes almost no time.
