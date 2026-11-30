---
layout:     post
title:      System Design - Twitter Search
date:       2021-12-06
author:     wangby511
header-img: images/background/post-bg-coffee.jpeg
catalog: true
tags:
    - System Design
---

# System Design - Twitter Search

## Functional requirements

Allows searching over all the users' tweets

## Estimations

### DAU

1.5 billion users

800 million daily active users

400 million tweets every day

500 million search every day => 5700 QPS (per second)

### Storage

Tweets 140 characters maximum per tweet (280 bytes), metadata 30 bytes : 400M * (280 + 30) bytes = 124 GB / day

=> 1.43 MB/second

### Bandwidth

35 GB/s

## Basic APIs

search(api_dev_key, search_key_word, sort_pattern, maximum_results_return, next_page_token)

## Basic Flows

### Index Server

User posts a tweet to [**Tweets Server**]. The [**Tweets Server**] will write the data to [**Storage Server**] as well as [**Index Server**].

### Build Index

Assume that we have around 300K English words and 200K nouns, then we will have 500k total words in our index.

average length = 5 characters.

500K * 5 = 2.5 MB

The whole tweets in the past 2 years: 2 *365* 400M = 292 Billion tweets

292B * 5bytes / tweetID = 1460 GB

Then we assume that there are around 15 words in each tweet that need to be indexed.

The whole storage = (1460 * 15) + 2.5MB ~= 21 TB

Assuming a high-end server has 144GB of memory, we would need 152 such servers to hold our index.

## Sharding

### 1 Sharding on words

Cons:

Hot words

Some words can end up storing a lot of TweetIDs compared to others. Unbalanced data.

### 2 Sharding based on tweetId

Sharding based on the tweet object: While storing, we will pass the TweetID to our hash function to find the server and index all the words of the tweet on that server. While querying for a particular word, we have to query all the servers, and each server will return a set of TweetIDs. The results will be aggregated together to return to the user.

Pros:

Balanced data distributed

Cons:

Need to query all storage servers

## Cache

Hot search word

## Fault Tolerance

Primary index server and secondary index server.

## Reference

[1]  https://www.educative.io/courses/grokking-the-system-design-interview/