# Dataset

## Twitter

According to the Twitter policy, one cannot distribute full tweets archives. However, it is possible to share tweets IDs. Then, to obtain the full dataset, one has to hydrate through the Twitter API and the _lookup_ operation.

The IDs are taken from the following [blog](http://inkdroid.org/journal/2014/08/30/a-ferguson-twitter-archive/). They have been obtained using the Twitter Stream API, getting in real time ~1% of all tweets.

## Content

The dataset gathers ~27 millions tweets from the 2014 Ferguson riots, which happen in two waves. A first part of the dataset is for the August events, and the other part the November events.

The following information is extracted :
* id, date, author id, text
* if it is a reply, the recipient tweet and user
* retweet count
* favorite count
* if it is a retweet or not
* language of the tweet
* source (device used)
* if geolocated, latitude and longitude

,is_reply,in_reply_to,in_reply_to_u,retweet_count,favorite_count,ht,url_l,medias_l,lang,source,geo,lon,la
t