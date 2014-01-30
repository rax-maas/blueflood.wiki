## Deployment Dependencies

There are several required and optional dependencies that Blueflood uses.

### Cassandra (Required)

[Cassandra](http://cassandra.apache.org) is a required dependency for ingestion, rollup and query.
This is where Blueflood stores __ALL__ of its data.

Blueflood works with all recent versions of Cassandra (1.0, 1.1, 1.2), except 2.x.

#### Cassandra 2.x

Blueflood uses the [Astyanax](https://github.com/Netflix/astyanax) library to access Cassandra data.
Astyanax does not currently support Cassandra 2.x.

Options for supporting Cassandra 2.x are:

1. Wait for Astyanax to support it.
2. Create Reader/Writer implementations that utilize the [Datastax java driver](https://github.com/datastax/java-driver).

### Zookeeper (Optional)

Zookeeper is an optional dependency used only by rollup nodes to coordinate work.

Each rollup node is responsible for managing one or more 'shards.'  It is possible (recommended!) to configure your Blueflood cluster in such a way that multiple rollup nodes are responsible for the same shards.
That way, if a node goes down, some other node that is assigned will pick up those shards and roll them up.

Zookeeper is used by nodes to claim active 'ownership' of a particular shard so that multiple nodes aren't rolling up the same data.

In the absense of Zookeeper (e.g., it is down or disabled by configuration), all nodes that own a particular shard will actively roll up metrics belonging to that shard.

### Elastic Search (Optional)

When fully integrated, Elastic Search will give you the ability to discover metrics by running queries on your Elastic Search index.

There currently is no support for this in the Blueflood API, but it is planned.

