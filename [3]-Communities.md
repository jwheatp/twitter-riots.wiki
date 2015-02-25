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

