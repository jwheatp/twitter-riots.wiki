# Detecting communities

## First approach : Hashtags

**Idea** : Show the most used hashtags combinaisons.

**Algorithm** :
```
input : tweets
output : graph
G = new graph()
for each tweet
    list = new list()
    for each hashtag
        add hashtag to list
        if the node 'hashtag' does not exist in G
            add hashtag node to G
    for each couple in 2-permutations of list elements
        if edge 'couple' does not exist in G
            add couple edge to G
        else
            increase weight of the couple edge in G      

```
**Visualization** : 
Hashtag graph for the August 13. In our example only the top 100 weighted edges are shown.
![](http://i.imgur.com/jVb0UEv.png)

### How to detect automatically communities in the graph ?
For that purpose the [community package](http://perso.crans.org/aynaud/communities/) of networkx is used. The result is show below.
![](http://62.210.71.51:8092/lychee/uploads/big/11f6f2c4952cdd766788b20986e42555.png)

### How users contribute to these communities ?
We can wonder how users actually contribute to these hashtags communities. Do users frequently tweet with hastags of a same community or tweet in several hashtags communities ? For this purpose, we take the 100 users who tweeted the most in a community and we see if they tweeted in others communities. A big red dot represent a community with a given number, a small dot represent a user. A edge, in blue, links a user and a community. The opacity of the edge represents the proportion of the users tweets. The more the edge is dark blue, the more the user contributed to that community.
![](http://62.210.71.51:8092/lychee/uploads/big/c8355833800b795d3976b71f6bd7d2b1.png)
One can notice that users mainly tweet in only one hashtag community. Only few posted tweets in several ones. Hashtags communities induces users communities.