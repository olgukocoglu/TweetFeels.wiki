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
### 5.Displaying Analysis Results<br/>
2. What other people feels about the targeted twitter account is showed to the user by a feelings indicator.<br/>
3. There are five labels on the indicator, each represents a feeling. The labels are as ascending; hate, dislike, neutral, like, love.<br/>
4. The feelings indicator shows which feeling is close to how public feels about twitter account.<br/>
5. On each label of the indicator there is a number which represents how many tweets includes that feeling label.<br/>
6. There is also a popularity indicator which has two labels; popular and unpopular.<br/>
8. The indicator's level shows the user how popular the twitter account is. If the account is mentioned in 1.000.000 or more tweets it means it has maximum popularity.<br/>
9. If the amount of tweets the account is mentioned does not exceed 1000, the analysis for the account will be aborted and a message saying "There isn't enough tweets the account is mentioned to show healthy results." will be displayed on the screen.