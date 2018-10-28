## OmniSearch
Search engine using the Reuters dataset. The web app is built using the Vue framework, styling done with the bootstrap 4 framework. Numerous plugins and other small frameworks were used for some aspects of the app, for example the word cloud and timeline are created using these plugins. We will discuss the six points described in the table of contents. In each page you will find the parts which were used to create that feature, with some screenshots showing the end result in the app. Unfortunately, we have not provided an online demo because we did not have a server at our disposal.  

Some general remarks on the implementation we have chosen. We used Vue.js to create the app because this works well for highly responsive use cases like this one. Furthermore, we wanted to use javascript because this runs client side, meaning that it would be a very lightweigt application costing little server room. Secondly, we have used the features of elastic search quite abundantly. This was done because we believe this is the most efficient/optimal approach for searching the provided database. 

## Project Information

### Members
[Jonas van Oenen](https://i.imgur.com/FZ1EJGU.jpg) - 10670947

[Steven van Beek](https://imgur.com/iKMnTpf) - 10292527

### Presentation slides
Can be found [here](./../blob/master/omnisearch-presentatie.pdf)

## Table of Contents
1. [Basic search page](Basic-search-engine)
2. [Advanced search page](Advanced-search-engine)
3. [Word cloud](Word-cloud)
4. [Timeline](Timeline)
5. [Faceted Search](Faceted-search)
6. [Evaluation](Evaluation)

