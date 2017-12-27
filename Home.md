# Cassandra Cluster Quickstart

Goal:  Set up a pilot cluster on Amazon EC2, to support an exercise in query design, consistency tuning, and runbook creation.

## High-level goals / parameters
* Provide the feature set of [Cassandra 3.0](http://docs.datastax.com/en/cassandra/3.0/cassandra/features.html) (or later), including materialized views and SSL-wrapped nodetool operations.
* Support keyspaces with a variety of [replication strategies](https://docs.datastax.com/en/cassandra/3.0/cassandra/architecture/archDataDistributeReplication.html) and CQL queries with a variety of [consistency levels](http://docs.datastax.com/en/cassandra/3.0/cassandra/dml/dmlConfigConsistency.html).
* Deploy initially in a single AWS Availability Zone, but configured in a way that supports a [smooth scale-up to multiple AZs within a single region](http://highscalability.com/blog/2016/8/1/how-to-setup-a-highly-available-multi-az-cassandra-cluster-o.html).
* Deploy using Chef 12.x atop a long-term-supported base platform ([Ubuntu 16.04 with Oracle JDK 8](https://linode.com/docs/development/java/install-java-on-ubuntu-16-04/)).

## Referencing this cookbook
Best practice is to lock to a specific version of this external cookbook by referencing it from the Berksfile of your Chef operations repository:

```cookbook "cassandra-dse", git: "https://github.com/bitpusherllc/cassandra-chef-cookbook.git", ref: "c47618086d2beb9305865d8e5458c47f35d60054"```

Note that there is some Chef 13.x syntax in this cookbook, but it does not interfere with deploying a _tarball-based_ installation using Chef 12.x and [Berkshelf](https://docs.chef.io/berkshelf.html).  We have had good success with [the Chef 12.21.31 client packaged for Ubuntu](https://downloads.chef.io/chef/stable/12.21.31#ubuntu).

## Chef role
This role is pushed to the Chef server using `knife role from file roles/cassandra.rb`.  For simplicity, the cluster name and seed node IPs are embedded in the role.
```name "cassandra"
description "role for cassandra instances"

run_list [
  "recipe[cassandra-dse::default]",
]

override_attributes(
  :cassandra => {
    :config => {
      :cluster_name => 'diag-cassandra-qa',
      :endpoint_snitch => 'Ec2Snitch',
      :trickle_fsync => true
    },
    :install_java => false,
    :install_method => 'tarball',
    :seeds => [
      '10.0.100.50',
      '10.0.100.59',
      '10.0.100.89'
    ],
    :tarball => {
      :url => 'http://archive.apache.org/dist/cassandra/3.11.1/apache-cassandra-3.11.1-bin.tar.gz',
      :sha256sum => '6feed696759e2f3219e0ebde13f4c9080cac0744a77eb3cb43af136ab527f0ed'
    },
    :version => '3.11.1'
  }
)
```

## Per-node setup and deployment
Deployment to an individual cluster node is done via `knife node run_list add <nodename> 'role[cassandra]'`.  Other than assigning a hostname in `/etc/hostname` and `/etc/hosts`, configuring Chef, and the JDK 8 setup linked above, the only manual step is `apt-get install python2.7`.  (This is needed to run `cqlsh`; it needn't be installed before launching Cassandra services).
