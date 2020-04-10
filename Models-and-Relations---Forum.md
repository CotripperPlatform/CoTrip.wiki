# Forum App
 The Forum will be a community forum that will allow registered users the ability to 
 create Posts, and interact with one another by commenting on those posts.

* **Post Model**: This will create a forum post that other users can interact with by
commenting. The post will contain a post type, title, time, body, likes, and author.
This is related to the comments and displays comments as users add to the post. If this post is deleted it will also delete the profile associated with it as the author for that instance.
```
parent (ManyToMany) self
post_type
tittle
time
body
likes
author
```
***
[Models and Relations - Trip](https://github.com/CotripperPlatform/CoTrip/wiki/Models-and-Relations---Trip/)