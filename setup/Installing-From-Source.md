## Environment Requirements

Blueflood has several key requirements to run. We have a couple pages to install these requirements.

  * Installing Java, Cassandra, git and maven are explained here:
    * [[Blueflood Dependencies|Deployment-Dependencies]]
  * While installing Elasticsearch for Blueflood is explained here:
    * [[Install Elasticsearch for Blueflood|Setup-ElasticSearch]]
    
Once these dependencies are installed, we can move on to installing and compiling Blueflood:
 
## Setting up Blueflood

### Checkout the latest source code from github 

`git clone git@github.com:rackerlabs/blueflood.git`

### Packaging the Blueflood [uber jar file](http://stackoverflow.com/questions/11947037/what-is-an-uber-jar)

Create a <code>blueflood-all-<version>.jar</code>, that contains blueflood and its libraries by running:

```
cd blueflood
mvn package -P all-modules
``` 

The uber jar will be found here:

```
blueflood/blueflood-all/target/blueflood-all-<version>.jar
```

Note: '`<version>`' will look something like '`2.0.0-SNAPSHOT-jar-with-dependencies`'

### Running Blueflood

You can start your Blueflood instance from the blueflood directory by running the below command. It uses the config files present under `demo/local/config` which is discussed below.

```
bin/blueflood-start.sh
```

Blueflood should now be available to send metrics to. Check out the [[10-minute guide for some examples|https://github.com/rackerlabs/blueflood/wiki/10-Minute-Guide#send-a-couple-metrics]].

## Blueflood Configuration
Some configuration options con be controlled via a blueflood.conf file.  

A sample <code>blueflood.conf</code> resides at [demo/local/config/blueflood.conf](https://github.com/rackerlabs/blueflood/blob/master/demo/local/config/blueflood.conf).  The file `bin/blueflood-start.sh` is set to read this blueflood.conf file by default.

You can get a good understanding of these settings by examining the defaults stored in the source

*  [CoreConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/CoreConfig.java):
   The most common settings.
*  [ElasticIOConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-elasticsearch/src/main/java/com/rackspacecloud/blueflood/service/ElasticIOConfig.java):
   Settings related to Elastic Search indexing.
*  [HttpConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-http/src/main/java/com/rackspacecloud/blueflood/service/HttpConfig.java):
   Settings related to configuring the HTTP ingest and query endpoints.

The most important settings (the ones you probably want to change from the defaults) are documented below:

### CoreConfig.java
*  __CASSANDRA\_HOSTS__: A comma delimited list of host:port tuples. These are the primary hosts that blueflood will communicate with.
*  __DEFAULT\_CASSANDRA\_PORT__: This should be the same port included in `CASSANDRA_HOSTS`.
*  __ROLLUP\_KEYSPACE__: The cassandra keyspace to connect to.
*  __INGESTION\_MODULES__: A comma-delimited list of fully qualified class names indicating which ingestion modules you wish to activate.
                           You probably should start out with `com.rackspacecloud.blueflood.service.HttpIngestionService`.
*  __QUERY\_MODULES__: Same as above but for query modules. Start with `com.rackspacecloud.blueflood.service.HttpQueryService`.
*  __ZOOKEEPER\_CLUSTER__: A comma delimited list of host:port tuples.
                             It is recommended to set to `NONE` until you need Zookeeper to coordinate rollup slaves.
*  __INGEST\_MODE__: Boolean that activates ingestion services.
*  __QUERY\_MODE__: Boolean that activates query services.
*  __ROLLUP\_MODE__: Boolean that activates rollup services.

### HttpConfig.java
*  __HTTP\_INGESTION\_PORT__: Port where HTTP ingestion will bind.
*  __HTTP\_INGESTION\_HOST__: Address where HTTP ingestion will listen on.
*  __HTTP\_METRIC\_DATA\_QUERY\_PORT__: Port where HTTP query will bind.
*  __HTTP\_QUERY\_HOST__: Address where HTTP query will listen on.

## Logging Configuration
A sample log4j properties file, <code>blueflood-log4j.properties</code> is located at [demo/local/config/blueflood-log4j.properties](https://github.com/rackerlabs/blueflood/blob/master/demo/local/config/blueflood-log4j.properties).


## Setting up blueflood on Intellij IDEA

 * Run `mvn idea:idea` from the root of your project checkout to create IDEA project files
 * Create run configurations for each mode you want to run blueflood in, for example in order to run blueflood in only ingest mode with query and rollup off, specify like `INGEST_MODE=true`, `ROLLUP_MODE=false` and `QUERY_MODE=false` in your blueflood.conf and then supply as it as a VM argument in the run configuration 
i.e `-Dblueflood.config=file://path/to/blueflood.conf`
 * Other configurations you might want to supply in VM arguments are 
```
  -Dlog4j.configuration=file:\\path\to\blueflood-log4j.properties
  -Dcom.sun.management.jmxremote.authenticate=false
  -Dcom.sun.management.jmxremote.ssl=false
  -Djava.rmi.server.hostname=localhost
  -Dcom.sun.management.jmxremote.port=9180
```
 * Supply the main class as `com.rackspacecloud.blueflood.service.BluefloodServiceStarter` for all the run configurations 