## 1.Getting User Input<br/>

### Functional Requirements<br/>
1.1 User shall be able to get sentiment analysis of a target query in form of a bar chart.<br/>
1.2 User shall be able to type the target query as input.<br/>

## 2.Searching Tweets<br/>

2.1 The API shall find the tweets that is contain the target query.<br/>
2.1 The tweets shall be fetched from the twitter API.<br/>

## 3.Analysing Tweets<br/>

3.1 Each tweet that has fetched from the twitter API shall be analysed using sentiment analysis.<br/>
3.2 Each tweet analysis result shall be one point to add to the related sentiment's score.<br/>
3.3 A sentiment score shall be the number of tweets that is related to that sentiment.<br/>
3.4 The Sentiment data array shall be an array which contains 3 different sentiment's score; liked, neutral or disliked.<br/>

## 5.Displaying Results to User<br/>

5.1 The results shall be displayed to user in form of a bar chart after all or the maximum number of tweets that target account has mentioned are analysed.<br/>
5.2 The bar chart shall be consisted of 3 labels, each represents a sentiment.<br/>
5.3 Each label shall be able to display it's tweet count and the percentage of the it's tweet count to the total tweet count.<br/>
5.4 If the number of tweets are below the minimum number of tweets, there shall be an error message displayed on the screen saying "There are not enough tweets to get accurate results from the analysis for this query.".<br/>
5.5 The maximum number of tweets that can be fetched shall be 1000.<br/>
5.6 The minimum number of tweets that must be fetched shall be 5000.<br/>
5.7 If the user tries to go to the results page by typing it's url to the adress bar, there shall be an error message displayed on the screen saying, "You did not type a query. Please type a query in the homepage.".<br/>