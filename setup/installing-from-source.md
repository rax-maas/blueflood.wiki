* [Environment Requirements](10minuteguide#environment-requirements)
* [Setting up Blueflood](10minuteguide#setting-up-blueflood)


## Environment Requirements

The following needs to be available while running blueflood (Note: These instructions assume you are running an ubuntu based installation; OSX specific installation differences are also mentioned.)

 *    Java 7 

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
```
  For OSX: 
```
download the JDK from the Oracle website: http://www.oracle.com/technetwork/java/javase/downloads/index.html
```

 * Install git

```
sudo apt-get install git
```
  For OSX: 
```
brew install git
```
 
 * Install maven

```
sudo apt-get install maven
```
  For OSX: 
```
brew install maven
```

* Install cassandra

```
 * Get cassandra 2.0 from here: http://cassandra.apache.org/download/
 * Create a directory($CASSANDRA_HOME) where all the cassandra files will reside.
 * Edit conf/cassandra.yaml to make the following changes:
   * data_file_directories to ~/$CASSANDRA_HOME/data
   * commitlog_directory to ~/$CASSANDRA_HOME/commitlog
   * saved_caches_directory to ~/$CASSANDRA_HOME/saved_cache
 * Run cassandra:
   * $CASSANDRA_HOME/bin/cassandra
```
For OSX:

```
brew install cassandra20
```

* Install ES

  * [Setup ES](https://github.com/rackerlabs/blueflood/wiki/Setup-ElasticSearch)
 
## Setting up blueflood

### Checkout the latest source code from github 

`git clone git@github.com:rackerlabs/blueflood.git`

### Load blueflood schema in cassandra
Use [cassandra-cli](http://wiki.apache.org/cassandra/CassandraCli) to run the [load script](https://github.com/rackerlabs/blueflood/blob/master/src/cassandra/cli/load.script) to create the keyspace and column families

This can be done on the command line via something like this being run from the blueflood project checkout root with cassandra running on localhost:9160

`$CASSANDRA_HOME/bin/cassandra-cli -f ./src/cassandra/cli/load.script -h 127.0.0.1 -p 9160`

### Packaging the blueflood uber.jar

Create an [uber jar file](http://stackoverflow.com/questions/11947037/what-is-an-uber-jar), <code>blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar</code>, that contains blueflood and its libraries by running `mvn package -P all-modules` from blueflood project root. The uber jar will be found under $PROJECT_HOME/blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar

### blueflood configuration
A sample <code>blueflood.conf</code> resides at [demo/local/config/blueflood.conf](https://github.com/rackerlabs/blueflood/blob/master/demo/local/config/blueflood.conf).

You can get a good understanding of these settings by examining the defaults stored in the source

*  [CoreConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/CoreConfig.java):
   The most common settings.
*  [ElasticIOConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-elasticsearch/src/main/java/com/rackspacecloud/blueflood/service/ElasticIOConfig.java):
   Settings related to Elastic Search indexing.
*  [HttpConfig.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-http/src/main/java/com/rackspacecloud/blueflood/service/HttpConfig.java):
   Settings related to configuring the HTTP ingest and query endpoints.

The most important settings (the ones you probably want to change from the defaults) are documented below:

#### CoreConfig.java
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

#### HttpConfig.java
*  __HTTP\_INGESTION\_PORT__: Port where HTTP ingestion will bind.
*  __HTTP\_INGESTION\_HOST__: Address where HTTP ingestion will listen on.
*  __HTTP\_METRIC\_DATA\_QUERY\_PORT__: Port where HTTP query will bind.
*  __HTTP\_QUERY\_HOST__: Address where HTTP query will listen on.

### Logging Configuration
A sample log4j properties file, <code>blueflood-log4j.properties</code> is located at [demo/local/config/blueflood-log4j.properties](https://github.com/rackerlabs/blueflood/blob/master/demo/local/config/blueflood-log4j.properties).

### Running blueflood
You can start your blueflood instance from the blueflood directory by running the below command. It uses the config files present under `demo/local/config`

```
sh bin/blueflood-start.sh
```
### Setting up blueflood on Intellij IDEA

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