1. The user shall be able to get what other people feels about a targeted twitter account by typing targeted twitter account as input in the homepage of the app.<br/>
2. What other feels about the targeted twitter account is showed to the user by an indicator.<br/>
3. There are five labels on the indicator, each represents a feeling. The labels are as ascending; hate, dislike, neutral, like, love.<br/>
4. On each level of the indicator there is a number which represents how many tweets includes that level of feeling.<br/>
5. There is also a popularity indicator which has two labels; popular and unpopular.<br/>
6. When the user types the twitter account and clicks the go button, the app finds all the tweets the twitter account mentioned through the Twitter API.
7. The indicator's level shows the user how popular the twitter account is. If the account is mentioned in 1.000.000 or more tweets it means it has maximum popularity.
8. After getting all the tweets the account has mentioned, the app uses sentiment analysis on each tweet.
9. After analyzing each tweet, the result is recorded by adding a plus for hate, dislike, neutral, like or love on a data object.
10. After all the tweets are analyzed, the final result is obtained by 