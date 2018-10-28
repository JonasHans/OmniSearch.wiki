# Timeline 
The timeline was implemented by using the time histogram aggregation option in elastic search. This returns a ranking of documents for the hits per days. This means that the time histogram only makes sense if we show some the top N results of our ranking. Through testing we optimalised our minimum score for a document to be relevant. In the end this gives us an overview of the most important days for a specific query. 

# Example
The example below shows the timeline for the query "oil" and the span of the whole date range.
![](./../raw/master/images/time1.PNG)

The example below shows the timeline for the query "oil" and a date range of a month.
![](./../raw/master/images/time2.PNG)

# Evaluation
Our timeline works well, and gives good insight into periods which are of most importance for the query. The only downside is that we have chosen to implement a minimum score to determine what is relevant. In theory, we could also have made a timeline of the ranking, showing actual scores for each day. Unfortantly, we did not have time to implement this feature.