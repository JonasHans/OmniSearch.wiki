# Word clouds
We have implemented word clouds on two different levels. The first is what we call the 'query cloud'. The query cloud describes the terms which contain the most information about the query. The second cloud is the 'result cloud'. The result cloud is a much simpler and straight forward implementation. This groups all terms in the content of an article and creates a word cloud based on this information.

## Query cloud
The query cloud is created using an experimental function of elastic search. This function is called the significant text aggregation. This method uses mutual information to calculate which terms are most significant in relation to your query. An example of a word cloud for the query "oil" is shown below. 

![](./../raw/master/images/cloud1.PNG)

## Result cloud
The result cloud is far more rudimentary and has been implemented more as an extra feature than core component. Each resulit has a button which toggles the word cloud. For each result article, term frequency is counted, stopwords are removed and the frequencies are normalized. The top 15 words are than represented by a word cloud. An example is shown below, the cloud is somewhat problematic because it contains some very low valuable terms. The example was the first result on the query "oil", with title "PALM OIL OUTPUT SEEN DROPPING SHARPLY - OIL WORLD".

![](./../raw/master/images/cloud2.PNG)

## Evaluation / discussion
The query word cloud is very good and gives excellent insight into key terms for the query. Small adjustments can be made to remove terms which are from the same stem. The result word cloud is less reliably and is only really usefull in some cases.