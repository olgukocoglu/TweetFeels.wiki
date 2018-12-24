## 1.Getting User Input<br/>

### Functional Requirements<br/>
1.1 User shall be able to get sentiment analysis of a target query in form of a bar chart.<br/>
1.2 User shall be able to type the target query as input.<br/>

## 2.Searching Tweets<br/>

### Functional Requirements<br/>
2.1 The API shall find the tweets that is contain the target query.<br/>
2.1 The tweets shall be fetched from the Twitter API.<br/>

## 3.Analysing Tweets<br/>

### Functional Requirements<br/>
3.1 Each tweet that has fetched from the Twitter API shall be analysed using sentiment analysis.<br/>
3.2 Each tweet analysis result shall be one point to add to the related sentiment's score.<br/>
3.3 A sentiment score shall be the number of tweets that is related to that sentiment.<br/>

### Non-Functional Requirements<br/>
3.4 The Sentiment data array shall be an array which contains 3 different sentiment's score; "Liked", "Neutral" or "Disliked".<br/>

## 4.Displaying Results to User<br/>

### Functional Requirements<br/>
4.1 The results shall be displayed to user in form of a bar chart after all or the maximum number of tweets that target account has mentioned are analysed.<br/>
4.2 Each label shall be able to display it's tweet count and it's tweet count percentage to the total tweet count.<br/>
4.3 If the number of tweets are below the minimum number of tweets, there shall be minimum number of tweets error displayed on the screen.<br/>
4.4 If the user tries to go to the results page by typing it's url to the adress bar, there shall be you don't have access error displayed on the screen.<br/>

### Non-Functional Requirements<br/>
4.5 The bar chart shall be consisted of 3 labels, each represents a sentiment.<br/>
4.6 Minimum number of tweets error shall say "There are not enough tweets to get accurate results from the analysis for this query.".<br/>
4.7 You don't have access error message shall say "You did not type a query. Please type a query in the homepage.".<br/>
4.8 The maximum number of tweets that can be fetched shall be 1000.<br/>
4.9 The minimum number of tweets that must be fetched shall be 500.<br/>