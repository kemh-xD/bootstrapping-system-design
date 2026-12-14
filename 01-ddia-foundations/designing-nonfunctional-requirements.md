# `CHAPTER 2 - DESIGNING NONFUNCTIONAL REQUIREMENTS`
<i>The Internet was done so well that most people think of it as a natural resource like the
Pacific Ocean, rather than something that was man-made. </br>When was the last time a
technology with a scale like that was so error-free?</i></br>
...Alan Kay, in interview with Dr. Dobb’s Journal (2012)

## `Introduction`
If you're building an application, you will be driven by a list of requirements. At the top of your list is most likely the functionality that the application must offer : waht screens and buttons you need, and what each operation is supposed to do in to fulfill the purpose of your software. These are your `functional requirements`.

In additon, you probably have `nonfunctional requirements`: for example, <i>`the app should be fast, reliable, secure, legally compliant and easy to maintain`</i>. These requirements might not be explicitly written down, because they may seem somewhat obvious, but 
<i>they are just as important as the app's functionality</i>. 

Some nonfunctional requirements we'll follow along:
- Defining and measuring the performance of a system
- What it means for a service to be reliable(contuning to work correctly, even when things go wrong)
- Allowing a system to be scalable by having efficient ways of adding computing capacity as the load on the system grows
- Making it easier to maintain a system in the long term

## `Case Study: Social Network Home Timelines`
We've been given the task of implementing a social network in the style of X (formerly Twitter), where users cas post messages and follow other users.</br>
This will be a huge simplification of how such a service actually works, but it will help illustrate some of the issue that arise in large-scale systems.</br>
Let's assume that users make a total of `500 millions posts per day / 5800 post per second on average`. Occasinally, `the rate can spike to as high as 150,000 posts per second`. Let's also assume that the average user follows `200 people and has 200 followers(although there is a very wide range: most people have only a handful of followers, and a few celebrities, such as Barack Obama, have over 100 million followers)`.

### Representing Users, Posts, and Follows
We keep all the data in a relational database.

![alt text](../images/relational_schema.png)

Let's say the main read operation that our social network must support is the home timeline, <i>which displays recent posts by people the user is foolowing</i> (for simplicity
we will ignore ads, suggested posts from people they are not following, and other
extensions). We could write the following SQL query to get the home timeline for a
particular user:

```sql
    SELECT post.*, users.* FROM posts
        JOIN follows ON post.sender_id = follows.followee_id
        JOIN users ON posts.sender_id = userd.id
        WHERE follows.follows_id = current_user
        ORDER BY post.timestamp DESC
        LIMIT 1000
```
To execute this query, the database will use the <i>follows</i> table to find everybody who <i>current_user</i> is following, look up recent posts by those users, and sort them by timestamp to get the most recent 1,000 posts by any of the followed users.

Posts are supposed to be timely, so let’s assume that after somebody makes a post, we
want their followers to be able to see it within five seconds. One approach is for the
user’s client to repeat the preceding query every five seconds while the user is online
(this is known as `polling`). If we assume that <i>10 million users</i> are online and logged
in at the same time, that would mean running the query <i>2 million times per second</i>.
Even if we were to poll less frequently, this is a lot.

This query is also quite expensive: if a user is following 200 people, the query needs
to fetch a list of recent posts by each of those 200 people and merge those lists.

### Materializing and Updating Timelines

How can we do better !?</br>
First <i>instead of polling, it would be better if the server actively pushed new posts to any followers who are currently online</i>.</br>
Second, <i>we should precompute the results of the query so that a user's request for their home timeline can be served from a cache</i>.

Imagine that for each user, we store a data structure containing their `home timeline`(i.e., the recent posts by people they are following). Every time a user make a post, we look up all their followers and insert that post into the home timeline of each follower(like delivering a message to a mailbox). Nowwhen a user logged in we can give them this precomputed home timeline. Moreover, to receive a notification about any new posts on their timeline, the user’s client simply needs to subscribe to the stream of posts being added to their home timeline.

The downside of this approach is that we need to do more work every time a user make a post, ecause the home timelines are derived data that needs to be updated. 

![alt text](../images/fan_out.png)

When one initial request results in several downstream requests being carried out, we use the term `fan-out` to describe the factor by which the number of requests increases.

This process of precomputing and upadting the results of a query is called `materialization`, and the timeline cache is an example of a `materialized view`. The materialized view speeds up reads, but in return we have to do more work on writes. The cost of write for most users is modest, but a social network also has to consider some extreme cases:
- When a user is following a very large number of accounts
- When a celebrity account with a very large number of followers makes a post

### `Describing performance`

Most discussion of software performance consider two main types of metrics:
- `Response time` : the elapsed time from the moment a user makes a request until they receive the requested answer.
- `Throughput` : The number of requests per second, or the data volume per second, that the system is processing.

In the social network case study, “<i>posts per second</i>” and “<i>timeline writes per second</i>” are throughput metrics, whereas “<i>time it takes to load the home timeline</i>” and “<i>time until a post is delivered to followers</i>” are response time metrics. The service has a low response time when request throughput is low, but response time increases as load increases. This is because of `queueing`: when a request arrives on a highly loaded system, the CPU is likely already in the process of handling an earlier request, and therefore the incoming request needs to wait until the earlier request has been completed.

In terms of performance metrics, the response time is usually what users care about the most, whereas the throughput determines the requires computing resources(e.g., how many servers you need) and hence the cost of serving a particular workload. If throughput is likely to increase beyond the current hardware's capability, the capacity needs to be expanded; a system is said to be `scalable` if its maximum throughput can be significantly increased by adding computing resources.
