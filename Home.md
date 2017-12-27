# Cassandra Cluster Quickstart

Goal:  Set up a pilot cluster on Amazon EC2, to support an exercise in query design, consistency tuning, and runbook creation.

## High-level goals / parameters
* Provide the feature set of [Cassandra 3.0](http://docs.datastax.com/en/cassandra/3.0/cassandra/features.html) (or later), including materialized views and SSL-wrapped nodetool operations.
* Support keyspaces with a variety of [replication strategies](https://docs.datastax.com/en/cassandra/3.0/cassandra/architecture/archDataDistributeReplication.html) and CQL queries with a variety of [consistency levels](http://docs.datastax.com/en/cassandra/3.0/cassandra/dml/dmlConfigConsistency.html).
* Deploy initially in a single AWS Availability Zone, but configured in a way that supports a [smooth scale-up to multiple AZs within a single region](http://highscalability.com/blog/2016/8/1/how-to-setup-a-highly-available-multi-az-cassandra-cluster-o.html).
