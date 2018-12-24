The Twitter API lets you do anything that you can do using twitter. It is used as a searching tool in this project. TweetFeels searches for the tweets that includes the inputted query through the Twitter API. TweePy, a python library is used while using the Twitter API for easier authentication and searching. The Twitter API sends a tweet object as a respond to a search call.

### Tweet object

An example of a tweet object is showed below.

```
{
 "created_at":"Thu Apr 06 15:24:15 +0000 2017",
 "id": 850006245121695744,
 "id_str": "850006245121695744",
 "text": "1/ Today we’re sharing our vision for the future of the Twitter API platform!nhttps://t.co/XweGngmxlP",
 "user": {},  
 "entities": {}
}
```