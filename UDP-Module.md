# Summary
`blueflood-udp` module is a demonstration for anyone who wants to learn how to implement new ingestion service for Blueflood.

Even though not needed for ingestion, you probably should still have blueflood running for query the data sent in.

When you build the jars, you will see two jar files also generated in the target under `blueflood-udp/target`
 * `blueflood-udp-1.0.4-SNAPSHOT.jar` - this can be used to start UDP ingestion node
 * `blueflood-udp-1.0.4-SNAPSHOT-tests.jar` - this can be used as the client

# Start UDF Ingestor
You need the following jar files for the ingestion node to work
 * `blueflood-udp-1.0.4-SNAPSHOT.jar` - the jar for the udp module
 * `blueflood-all-1.0.4-SNAPSHOT-jar-with-dependencies.jar` - the uber jar
 * `netty-all-4.0.8.Final.jar` - the library that the `blueflood-udp` module depends on

Here is a script that you can use to start the node
```
#!/bin/bash
/usr/bin/java \
	-Dlog4j.configuration=file:blueflood-log4j.properties \
	-Dblueflood.config=file:blueflood.conf \
	-Xms1G \
	-Xmx1G \
	-Dcom.sun.management.jmxremote.authenticate=false \
	-Dcom.sun.management.jmxremote.ssl=false \
	-Djava.rmi.server.hostname=localhost \
	-Dcom.sun.management.jmxremote.port=9181 \
	-classpath blueflood-udp-1.0.4-SNAPSHOT.jar:blueflood-all-1.0.4-SNAPSHOT-jar-with-dependencies.jar:netty-all-4.0.8.Final.jar com.rackspacecloud.blueflood.service.udp.MainIngestor 2>&1
```

# Run the Client for UDP Ingestion
You need the following jars to broadcast the message that the UDP node can understand (test jar from udp module plus the jars for udp ingestion node)
 * `blueflood-udp-1.0.4-SNAPSHOT-tests.jar` - the test jar from the `blueflood-udp` module
 * `blueflood-udp-1.0.4-SNAPSHOT.jar` - the main jar from the `blueflood-udp` module
 * `blueflood-all-1.0.4-SNAPSHOT-jar-with-dependencies.jar` - the uber jar
 * `netty-all-4.0.8.Final.jar` - the library that the `blueflood-udp` module depends on

Here is the script to run the client

```
#!/bin/bash
/usr/bin/java \
	-DUDP_BIND_HOST=127.0.0.1 \
	-DUDP_BIND_PORT=8888 \
	-Dlog4j.configuration=file:blueflood-log4j.properties \
	-classpath blueflood-udp-1.0.4-SNAPSHOT-tests.jar:blueflood-udp-1.0.4-SNAPSHOT.jar:blueflood-all-1.0.4-SNAPSHOT-jar-with-dependencies.jar:netty-all-4.0.8.Final.jar com.rackspacecloud.blueflood.service.udp.Broadcaster 2>&1
```