---
layout:     post
title:      New System Design
date:       2021-10-29
author:     wangby511
header-img: img/post-bg-xbly1.jpeg
catalog: true
tags:
    - System Design
---


## CAP Theorem

### Consistency

Consistency means that all clients see the same data at the same time, no matter which node they connect to. For this to happen, whenever data is written to one node, it must be instantly forwarded or replicated to all the other nodes in the system before the write is considered ‘successful.’

### Availability

Availability means that any client making a request for data gets a response, even if one or more nodes are down.

### Partition Tolearance

A partition is a communication break within a distributed system which means a lost or temporarily delayed connection between two nodes. Partition tolerance means that the cluster must continue to work despite any number of communication breakdowns between nodes in the system.

### CP

Like bank system to display the most up-to-date balance info.

### AP

The stale data could be returned.

### Eventual Consistency

Given enough time, all updates are propagated and all replicas are consistent. Like DyanmoDB and Cassandra.

#### E.g. Eventually Consistent Reads in DyanmoDB

When you read data from a DynamoDB table, the response might not reflect the results of a recently completed write operation. The response might include some stale data. If you repeat your read request after a short time, the response should return the latest data.

#### E.g. Strongly Consistent Reads in DyanmoDB

When you request a strongly consistent read, DynamoDB returns a response with the most up-to-date data, reflecting the updates from all prior write operations that were successful. However, this consistency comes with some disadvantages:

A strongly consistent read might not be available if there is a network delay or outage. In this case, DynamoDB may return a server internal error.

Strongly consistent reads may have higher latency than eventually consistent reads.

## Reliability Vs. Availability

If a system is reliable, it is available. However, if it is available, it is not necessarily reliable. E.g. There could be information security incidents.

## Load Balancer (LB)

Load balancer is used to spread out traffic.

1 Between the user and the web server
2 Between web servers and an internal platform layer, like application servers or cache servers
3 Between internal platform layer and database.

Round Robin Method.
Smarter one like Weighted or Including health check.

## NoSQL vs SQL

### Difference

SQL stores data in tables where each row represents an entity and each column represents a data point about that entity. NoSQL databases have different data storage models. The main ones are key-value, document, graph. etc.

Schema: In SQL, each record conforms to a fixed schema, meaning the columns must be decided and chosen before data entry and each row must have data for each column. The schema can be altered later, but it involves modifying the whole database and going offline. In NoSQL, schemas are dynamic. Columns can be added on the way and each ‘row’ does not have to contain data for each ‘column.’

The vast majority of relational databases are ACID(Atomicity, Consistency, Isolation, Durability) compliant. Most of the NoSQL solutions sacrifice ACID compliance for performance and scalability.

### Reasons to choose each

#### SQL

Need ACID.

Data is structured and unchanging in the long term.

#### NoSQL database

Undecided structure/Require making frequent updates to the data structure.

Rapid development.

Need Cloud-based storage / spread across multiple servers to scale up.

## Cache Consistency

### Look-aside

For look-aside cache, client will query cache first before querying the data store. If it's a HIT, it will return the value in cache. If it's a MISS, it will return the value from data store. That's it.

### Demand-fill

Demand-fill means in the case of MISS, client will not only uses the value from data store, but also puts that value into cache.

### Read-through

Read-through cache means for reads, client reads directly from cache. And if it's a MISS, cache is responsible of filling the data from data store and reply to client's query. It doesn't say anything about writes. Clients can do demand-fill writes to cache or write-through.

### Write-through

When data is updated, it is written to both the cache and the back-end storage. This mode is easy for operation but is slow in data writing because data has to be written to both the cache and the storage.

### Write-back

Write-back(or Write-behind): When data is updated, it is written only to the cache. The modified data is written to the back-end storage only when data is removed from the cache. This mode has fast data write speed but data will be lost if a power failure occurs before the updated data is written to the storage.

![](https://blog.the-pans.com/content/images/2018/08/Screen-Shot-2018-08-10-at-3.21.50-PM.png)

If there are many replicas of cache, it becomes a distributed system problem, which a few potential solutions might exist. The most straightforward solution to keep multiple replicas of cache consistent is to have a log of mutations/events and update cache based on that log. This log serves the purpose of single point of serialization. It can be Kafka or even MySQL binlog. As long as mutations are globally total ordered in a way that's easy to replay these events, eventual cache consistency can be maintained. Notice that the reasoning behind this is the same as synchronization in distributed system.
（Copied from https://blog.the-pans.com/different-ways-of-caching-in-distributed-system/)

## Cassandra

### Write in Cassandra

Partitioning Key — each table has a Partitioning Key. It helps with determining which node in the cluster the data should be stored.

Commit Log —the transactional log. It’s used for transactional recovery in case of system failures. It’s an append only file and provides durability.

Memtable — a memory cache to store the in memory copy of the data. Each node has a memtable for each CQL table. The memtable accumulates writes and provides read for data which are not yet stored to disk.

SSTable —the final destination of data in C*. They are actual files on disk and are immutable.

### How is data written in Cassandra?

1 Cassandra appends writes to the commit log on disk. The commit log receives every write made to a Cassandra node and these durable writes survive permanently even if power fails on a node.

2 Cassandra also stores the data in a memory structure called Memtable and to provide configurable durability. The Memtable is a write-back cache of data partitions that Cassandra looks up by key.

3 The Memtable stores writes in a sorted order until reaching a configurable limit and then it is flushed to a a sorted strings table called SSTable. Writes are atomic at row level. Meaning that all columns are written or updated, or none are.

### Reads in Cassandra

Row Cache — a memory cache which stores recently read rows (records). It’s an optional component in C*.

Bloom Filters — helps to point if a partition key may exist in its corresponding SSTable.

### How to read data in Cassandra?

1 Cassandra first checks if the in-memory memtable cache contains the data. Memtable is an in memory read/write cache for each column family.

2 If not found, Cassandra will check Bloom Filters.

3 SSTable returns the result of dataset and returns to the client.

## Unique ID - Twitter Snowflake Approach

1 bit sign bit + 41 bits timestamp + 5 bits datacenter + 5 bits machine id + 12 bits sequence number.

Need clock synchronization. Like 1636231966771 in millis (See https://currentmillis.com/)

(1 0111 1100 1111 0111 0000 0110 0111 0000 0011 0011)2 (41 bits)

(17CF7067033)HEX

### Reference

[1] https://mwhittaker.github.io/blog/an_illustrated_proof_of_the_cap_theorem/

[2] https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/
HowItWorks.ReadConsistency.html

[3] https://www.educative.io/courses/grokking-the-system-design-interview

[4] https://blog.the-pans.com/different-ways-of-caching-in-distributed-system/

[5] https://marikalam.medium.com/study-guide-cassandra-data-consistency-496e5bf9cadb

[6] Book "System Design Interview". Alex Xu. Chapter 6. Design a key-value store

[7] Book "System Design Interview". Alex Xu. Chapter 7. Design a unique id generator in distributed systems
