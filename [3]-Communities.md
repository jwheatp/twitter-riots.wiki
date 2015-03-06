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
![](http://i.imgur.com/jVb0UEv.png). The aim is now to detect automatically hashtags communities in the graph. For that purpose the the [community package](http://perso.crans.org/aynaud/communities/) of networkx is used. The result is show below.
![](http://62.210.71.51:8092/lychee/uploads/big/11f6f2c4952cdd766788b20986e42555.png)


![](http://62.210.71.51:8092/lychee/uploads/big/c8355833800b795d3976b71f6bd7d2b1.png)