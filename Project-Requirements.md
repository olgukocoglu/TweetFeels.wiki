### 1.Getting User Input<br/>
1.1 User shall be able to get what public feels about a targeted account in form of a bar chart by giving targeted account name as input.<br/>
### 2.Searching Tweets<br/>
2.1 The tweets that targeted account has mentioned shall be fetched from the twitter API.<br/>
### 3.Analysing Tweets<br/>
3.1 Each tweet that fetched from the twitter API shall be analysed using sentiment analysis.<br/>
3.2 Each analysis result shall be a string representing a feeling; hate, dislike, neutral, like, love.<br/>
### 4.Keeping Analysis Scores<br/>
4.1 Analysis scores shall be saved in a data object called feeling data object.<br/>
4.2 Feeling data object shall be consists of five feeling columns that are named; hate, dislike, neutral, like and love.<br/>
4.3 Each analysis result shall be saved by adding a point to a column in the feeling data object according to the result.<br/>
### 5.Displaying Results to User<br/>
5.1 The results shall be displayed to user in form of a bar chart after all of the tweets or maximum number of tweets that targeted account has mentioned are analysed and the results are saved.<br/>
5.2 The maximum number of tweets that can be fetched shall be 1.000.000.
5.3 If the amount of tweets the account is mentioned does not exceed 1000, the analysis for the account will be aborted and a message saying "There isn't enough tweets the account is mentioned to show healthy results." will be displayed on the screen.
5.4 The bar chart shall be consists of five labels on the indicator, each represents a feeling.<br/>
5.5 The feelings indicator shows which feeling is close to how public feels about twitter account.<br/>
5.6 Each label shall be able to display how many tweets that contains the feeling the label is representing has tweeted.<br/>