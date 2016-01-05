There are several required and optional dependencies that Blueflood uses.

### Cassandra (Required)

[Cassandra](http://cassandra.apache.org) is a required dependency for ingestion, rollup and query.
This is where Blueflood stores __ALL__ of its data.

Blueflood works with all recent versions of Cassandra (1.0, 1.1, 1.2, 2.0)

### Elasticsearch (Required [pretty much])

Elasticsearch gives you the ability to discover metrics by running queries on your Elastic Search index.

While you could run without Elasticsearch, your ability to find metrics would be extremely rudimentary and would make most integrations with other tools useless.

### Zookeeper (Optional)

Zookeeper is an optional dependency used only by rollup nodes to coordinate work.

Each rollup node is responsible for managing one or more 'shards.'  It is possible (recommended!) to configure your Blueflood cluster in such a way that multiple rollup nodes are responsible for the same shards.  If a rollup node goes down, another rollup node will pick up the shards assigned to the downed node and roll up the metrics in those shards.

Zookeeper is used by nodes to claim active 'ownership' of a particular shard so that multiple nodes aren't rolling up the same data.

In the absense of Zookeeper (e.g., it is down or disabled by configuration), all nodes that own a particular shard will actively roll up metrics belonging to that shard.


