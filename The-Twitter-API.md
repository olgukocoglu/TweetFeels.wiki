The Twitter Developer Platform provides the tools you need to build products with Twitter data, create advertising campaigns on Twitter, and build Twitter into your products. Its data products, Ads API, and publisher tools make it easier to get the most out of Twitter.

## With Twitter API, You Can

### Search Tweets

Use the Search API to find historical Tweets.

### Filter realtime Tweets

Get only the Tweets you need by using advanced filtering tools with the realtime streaming API.

### Account Activity API

Have 15+ account activities delivered to you in realtime via a webhook connection.

### Direct Message API

Build personalized customer experiences with our Direct Message platform.

### Twitter for websites

Embed Tweets, Timelines, and more within your website.

### Ads API

Programmatically create and manage your ad campaigns.

## Twitter Data objects

The data provided by Twitter APIs are made up of data objects and their attributes rendered in JavaScript Object Notation (JSON).

### Tweet object

Tweets are the basic atomic building block of all things Twitter. Here is an example of the tweet data object;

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

### User object

The user object contains public Twitter account metadata and describes the author of the Tweet. Here is an example of the user data object;

```
"user": {
    "id": 2244994945,
    "name": "Twitter Dev",
    "screen_name": "TwitterDev",
    "location": "Internet",
    "url": "https:\/\/dev.twitter.com\/",
    "description": "Your official source for Twitter Platform news, updates & events.
  }
```

### Twitter entities and extended entities

Both the entities and extended entities objects encompass common Tweet elements such as media (photo, video, GIF), hashtags, URLs, mentions, and even polls. Here is an example of the entities data object;

```
"entities": {
    "hashtags": [
    ],
    "urls": [
    ],
    "user_mentions": [
    ],
    "symbols": [
    ]
  }
```

### Geospatial objects

When posting Tweets, users have the option to geotag their Tweet with an exact location or a Twitter Place. User accounts can also have geospatial metadata associated with them. Here is an example of the geospatial data object;

```
{
  "geo": {
    "type": "Point",
    "coordinates": [
      40.74118764,
      -73.9998279
    ]
  },
  "coordinates": {
    "type": "Point",
    "coordinates": [
      -73.9998279,
      40.74118764
    ]
  },
  "place": {
    "id": "01a9a39529b27f36",
    "url": "https://api.twitter.com/1.1/geo/id/01a9a39529b27f36.json",
    "place_type": "city",
    "name": "Manhattan",
    "full_name": "Manhattan, NY",
    "country_code": "US",
    "country": "United States",
    "bounding_box": {
      "type": "Polygon",
      "coordinates": [
        [
          [
            -74.026675,
            40.683935
          ],
          [
            -74.026675,
            40.877483
          ],
          [
            -73.910408,
            40.877483
          ],
          [
            -73.910408,
            40.683935
          ]
        ]
      ]
    },
    "attributes": {
      
    }
  }
}
```