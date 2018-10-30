1. The user shall be able to get what other people feels about a targeted twitter account by typing targeted twitter account as input in the homepage of the app.<br/>
2. What other feels about the targeted twitter account is showed to the user by a feelings indicator.<br/>
3. There are five labels on the indicator, each represents a feeling. The labels are as ascending; hate, dislike, neutral, like, love.<br/>
4. The feelings indicator shows which feeling is close to how public feels about twitter account.<br/>
5. On each label of the indicator there is a number which represents how many tweets includes that level of feeling.<br/>
6. There is also a popularity indicator which has two labels; popular and unpopular.<br/>
7. When the user types the twitter account and clicks the go button, the app finds all the tweets the twitter account mentioned through the Twitter API.<br/>
8. The indicator's level shows the user how popular the twitter account is. If the account is mentioned in 1.000.000 or more tweets it means it has maximum popularity.<br/>
9. After getting all the tweets the account has mentioned, the app uses sentiment analysis on each tweet.<br/>
10. After analyzing each tweet, the result is recorded by adding a plus for hate, dislike, neutral, like or love on a data object.<br/>
11. After all the tweets are analyzed, the total score of each label is written at the feelings indicator under each label.