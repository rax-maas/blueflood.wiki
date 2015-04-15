Table of Contents

[Deploy](10minuteguide#deploy)
* [Environment Requirements](10minuteguide#environment-requirements)
* [Setting up Blueflood](10minuteguide#setting-up-blueflood)

[Test Blueflood API](10minuteguide#test-blueflood-api)
* [Send Numeric Metrics with Curl](10minuteguide#send-numeric-metrics)
* [Send Aggregated Metrics with Curl](10minuteguide#send-aggregated-metrics)
* [Retrieve Numeric Metrics with Curl](10minuteguide#retrieve-metrics)
* [Send and Retrieve String Metrics](10minuteguide#string-metrics)
* [Test Metrics Rollups with Python Script](10minuteguide#metrics-rollups)
* [Metrics List Query](10minuteguide#metrics-list-query)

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
 * Get the latest version of cassandra from here: http://cassandra.apache.org/download/
 * Create a directory($CASSANDRA_HOME) where all the cassandra files will reside.
 * Edit conf/cassandra.yaml to make the following changes:
   * data_file_directories to ~/$CASSANDRA_HOME/data
   * commitlog_directory to ~/$CASSANDRA_HOME/commitlog
   * saved_caches_directory to ~/$CASSANDRA_HOME/saved_cache
 * Run cassandra:
   * $CASSANDRA_HOME/bin/cassandra
```

* Install ES (Optional Dependency) 

  * [Setup ES](https://github.com/rackerlabs/blueflood/wiki/Setup-ElasticSearch)
 
## Setting up blueflood

### Checkout the latest source code from github 

`git clone git@github.com:rackerlabs/blueflood.git`

### Load blueflood schema in cassandra
Use [cassandra-cli](http://wiki.apache.org/cassandra/CassandraCli) to run the [load script](https://github.com/rackerlabs/blueflood/blob/master/src/cassandra/cli/load.script) to create the keyspace and column families

This can be done on the command line via something like this being run from the blueflood project checkout root with cassandra running on localhost:9160

`$CASSANDRA_HOME/bin/cassandra-cli -f ./src/cassandra/cli/load.script -h 127.0.0.1 -p 9160`

### Create blueflood configuration
You will need a [single configuation file](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/resources/configDefaults/blueflood.properties), <code>blueflood.conf</code> 
that overrides default configuration values.
You can get a good understanding of the defaults and possible settings by examining the defaults stored in the source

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
*  __ZOO\_KEEPER\_CLUSTER__: A comma delimited list of host:port tuples.
                             It is recommended to set to `NONE` until you need Zookeeper to coordinate rollup slaves.
*  __INGEST\_MODE__: Boolean that activates ingestion services.
*  __QUERY\_MODE__: Boolean that activates query services.
*  __ROLLUP\_MODE__: Boolean that activates rollup services.

#### HttpConfig.java
*  __HTTP\_INGESTION\_PORT__: Port where HTTP ingestion will bind.
*  __HTTP\_INGESTION\_HOST__: Address where HTTP ingestion will listen on.
*  __HTTP\_METRIC\_DATA\_QUERY\_PORT__: Port where HTTP query will bind.
*  __HTTP\_METRIC\_DATA\_QUERY\_HOST__: Address where HTTP query will listen on.

### Create Logging Configuration
Create a log4j properties file, <code>blueflood-log4j.properties</code> based on the following template:
```
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %-20.20c{1}:%-3L - %m%n
log4j.logger.com.rackspacecloud.blueflood=INFO # Change to DEBUG for more output from Blueflood
log4j.logger.httpclient.wire.header=WARN
log4j.logger.httpclient.wire.content=WARN
log4j.logger.org.apache.http.client.protocol=INFO
log4j.logger.org.apache.http.wire=INFO
log4j.logger.org.apache.http.impl=INFO
log4j.logger.org.apache.http.headers=INFO
log4j.rootLogger=INFO, console
```

### Packaging the blueflood uber.jar

Create an [uber jar file](http://stackoverflow.com/questions/11947037/what-is-an-uber-jar), <code>blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar</code>, that contains blueflood and its libraries by running `mvn package -P all-modules` from blueflood project root. The uber jar will be found under $PROJECT_HOME/blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar

### Running blueflood
If your file names match those mentioned above, the following command should start your blueflood instance from the blueflood directory where you put the files:

```
#!/bin/bash
/usr/bin/java \
        -Dblueflood.config=file:\\\path\to\blueflood.conf \
        -Dlog4j.configuration=file:\\path\to\blueflood-log4j.properties \
        -Xms1G \
        -Xmx1G \
        -Dcom.sun.management.jmxremote.authenticate=false \
        -Dcom.sun.management.jmxremote.ssl=false \
        -Djava.rmi.server.hostname=localhost \
        -Dcom.sun.management.jmxremote.port=9180 \
        -classpath blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar com.rackspacecloud.blueflood.service.BluefloodServiceStarter 2>&1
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


# Test Blueflood API

## API Version

The current API version is '`2.0`'.
The [deprecated v1.0](v1.0-endpoints) endpoints still work but will be replaced in a future release of Blueflood.

## Send Numeric Metrics
The following is the curl command for Blueflood API. The <code>tenant-id</code> is how Blueflood supports mulch-tenant. Metric names under different tenant-id will always treated as different metrics even if they are identical.
```
curl -i -X POST 'http://localhost:19000/v2.0/tenant-id/ingest' -d \
  '[
      {
        "collectionTime": 1376509892612,
        "ttlInSeconds": 172800,
        "metricValue": 66,
        "metricName": "example.metric.one"
      },
      {
        "collectionTime": 1376509892612,
        "ttlInSeconds": 172800,
        "metricValue": 66,
        "metricName": "example.metric.two"
      },
      {
        "collectionTime": 1376509892612,
        "ttlInSeconds": 172800,
        "metricValue": 66,
        "metricName": "example.metric.three"
      }
    ]'
```

## Send Aggregated Metrics
Blueflood accepts aggregated metrics, such as the ones sent by [statsd].(https://github.com/etsy/statsd/blob/master/docs/metric_types.md)
The following is the curl command for sending aggregated metrics to Blueflood for the tenant with id 123456. 
```
curl -i -XPOST 'http://localhost:19000/v2.0/123456/ingest/aggregated' -d '
  {
  "tenantId": "123456",
  "timestamp": 111111111,
 
  "gauges": [
    { 
      "name": "gauge_name",
      "value": 42
    },
    { 
      "name":"another_gauge",
      "value": 4343
    }
  ],
 
  "counters": [
    {
      "name": "counter_name",
      "value": 32,
      "rate": 2.32
    },
    {
      "name": "another_counter",
      "value": 4424,
      "rate": 52.1
    }
  ],
 
  "timers": [
    {
      "name": "timer_name",
      "count": 32,
      "rate": 2.3,
      "min": 1,
      "max": 5,
      "sum": 21,
      "avg": 2.1,
      "median": 3,
      "std": 1.01,
      "histogram": {
        "bin_50": 0,
        "bin_100": 0,
        "bin_inf": 0
      }
    }
  ],
 
  "sets": [
    {
      "name": "set_name",
      "values": ["foo", "bar", "baz"]
    },
    {
      "name": "another_set",
      "values": ["boo", "far", "zab"]
    }
  ]
}'
```

## Retrieve Metrics
```
curl -i -X GET 'http://localhost:20000/v2.0/tenant-id/views/example.metric.one?from=1376509892611&to=1376509892613&points=200'
```

This will retrieve the metrics data as
```
HTTP/1.1 200 OK
Content-Length: 232

{
  "values": [
    {
      "numPoints": 1,
      "timestamp": 1376509892612,
      "average": 66
    }
  ],
  "metadata": {
    "limit": null,
    "next_href": null,
    "count": 1,
    "marker": null
  }
}
```

You can filter stats displayed by appending a select parameter to the API request like so:
```
curl -i -X GET 'http://localhost:20000/v1.0/tenant-id/experimental/views/metric_data/example.metric.one?from=1376509892611&to=1376509892613&points=200&select=average,min,numPoints'
```

The available fields are: average, variance, min, max, numPoints

## String Metrics
Blueflood automatically detects string metrics and will only store an entry when the value changes. Currently this model works best when the string values are sent in in separate requests.

```
curl -i -XPOST 'http://localhost:19000/v2.0/tenant-id/ingest' -d '
  [{
    "collectionTime": 1406509892614,
    "ttlInSeconds": 172800,
    "metricValue":"FAIL",
    "metricName": "example.metric.string.one"
    }]'
curl -i -XPOST 'http://localhost:19000/v2.0/tenant-id/ingest' -d '
  [{
    "collectionTime": 1406509892614,
    "ttlInSeconds": 172800,
    "metricValue":"FAIL",
    "metricName": "example.metric.string.one"
    }]'
curl -i -XPOST 'http://localhost:19000/v2.0/tenant-id/ingest' -d '
  [{
    "collectionTime": 1406509892615,
    "ttlInSeconds": 172800,
    "metricValue":"FAIL",
    "metricName": "example.metric.string.one"
    }]'
curl -i -XPOST 'http://localhost:19000/v2.0/tenant-id/ingest' -d '
  [{
    "collectionTime": 1406509892616,
    "ttlInSeconds": 172800,
    "metricValue":"PASS",
    "metricName": "example.metric.string.one"
    }]'
```
With the following command, you will see that only the first "FAIL" and the last "PASS" will be restored:
```
curl -i -X GET 'http://localhost:20000/v2.0/tenant-id/views/example.metric.string.one?from=1406509892614&to=1406509892616&points=200'
```
Result:
```
HTTP/1.1 200 OK
Content-Length: 350

{
  "values": [
    {
      "numPoints": 1,
      "timestamp": 1406509892614,
      "unit": "unknown",
      "value": "FAIL"
    },
    {
      "numPoints": 1,
      "timestamp": 1406509892616,
      "value": "PASS"
    }
  ],
  "metadata": {
    "limit": null,
    "next_href": null,
    "count": 2,
    "marker": null
  }
}
```

## Retrieve data for list of metrics
You can also get data for a list of metrics. The maximum number of metrics that can be fetched is set to 100 by default (configurable). Here is the curl command to get two metrics:

```
curl -i -X POST 'http://localhost:20000/v2.0/ac12a36b5c-5313-11e3-ba22-000c29da7d83/views?from=1384975594392&to=1385178594392&points=100' -d \
  '[
      'met.42f287ca-5313-11e3-99ba-000c29da7d83',
      'met.12a3a658-5313-11e3-ba22-000c29da7d83'
  ]'
```

Results:
```
HTTP/1.1 200 OK
Content-Length: 749

{
  "metrics": [
    {
      "unit": "seconds",
      "metric": "met.12a3a658-5313-11e3-ba22-000c29da7d83",
      "data": [
        {
          "numPoints": 97,
          "timestamp": 1385074800000,
          "average": 48
        },
        {
          "numPoints": 3,
          "timestamp": 1385078400000,
          "average": 54
        }
      ],
      "type": "number"
    },
    {
      "unit": "seconds",
      "metric": "met.42f287ca-5313-11e3-99ba-000c29da7d83",
      "data": [
        {
          "numPoints": 94,
          "timestamp": 1385074800000,
          "average": 54
        },
        {
          "numPoints": 6,
          "timestamp": 1385078400000,
          "average": 62
        }
      ],
      "type": "number"
    }
  ]
}
```
## Metrics Rollups
An alternate way to interact with blueflood is to use the [ingest.py] (https://github.com/rackerlabs/blueflood/blob/master/demo/ingest.py) and [retrieve.py] (https://github.com/rackerlabs/blueflood/blob/master/demo/retrieve.py) scripts to ingest data into blueflood and retrieve aggregated metrics.

If you run [ingest.py] (https://github.com/rackerlabs/blueflood/blob/master/demo/ingest.py) against the blueflood instance that you set up, it will generate large number of metric data and push them into Blueflood. The following is an example of output. Yours will have different metric name and tenant id.

<b>NOTE:</b> These scripts currently use the v1.0 endpoints, which are deprecated.

```
> ./ingest.py

[
    {
        "collectionTime": 1378333729069,
        "ttlInSeconds": 172800,
        "metricValue": 98,
        "unit": "seconds",
        "metricName": "met.2211ecf0-15c2-11e3-a505-bc764e10e18e"
    },
    {
        "collectionTime": 1378333759069,
        "ttlInSeconds": 172800,
        "metricValue": 19,
        "unit": "seconds",
        "metricName": "met.2211ecf0-15c2-11e3-a505-bc764e10e18e"
    },
...
    {
        "collectionTime": 1378336699069,
        "ttlInSeconds": 172800,
        "metricValue": 3,
        "unit": "seconds",
        "metricName": "met.2211ecf0-15c2-11e3-a505-bc764e10e18e"
    }
]
http://localhost:19000/v1.0/ac2210dd10-15c2-11e3-a505-bc764e10e18e/experimental/metrics
Writing metrics for tenant: ac2210dd10-15c2-11e3-a505-bc764e10e18e, metric name: met.2211ecf0-15c2-11e3-a505-bc764e10e18e,            start: 1378333729069, end: 1378336729069
Response from server <Response [200]>
To retrive the generated data with retrieve.py script, use the following command (assuming port number 20000):

./retrieve.py --host localhost --port 20000 --metric met.2211ecf0-15c2-11e3-a505-bc764e10e18e --tenant ac2210dd10-15c2-11e3-a505-bc764e10e18e --from 1378233729069 --to 1378436729069 --points 100
```
The output has the information about the metric name and the tenant ID under which the data are generated. It also prints out the command to retrieve the data using the [retrieve.py](https://github.com/rackerlabs/blueflood/blob/master/demo/retrieve.py). You can change the time range to decide see the change on the data being returned.

```
>./retrieve.py --host localhost --port 20000 --metric met.2211ecf0-15c2-11e3-a505-bc764e10e18e --tenant ac2210dd10-15c2-11e3-a505-bc764e10e18e --from 1378233729069 --to 1378436729069 --points 100
http://localhost:20000/v1.0/ac2210dd10-15c2-11e3-a505-bc764e10e18e/experimental/views/metric_data/met.2211ecf0-15c2-11e3-a505-bc764e10e18e?from=1378233729069&to=1378436729069&points=100
{
  "values": [
    {
      "numPoints": 63,
      "timestamp": 1378332000000,
      "average": 51
    },
    {
      "numPoints": 37,
      "timestamp": 1378335600000,
      "average": 36
    }
  ],
  "metadata": {
    "limit": null,
    "next_href": null,
    "count": 2,
    "marker": null
  }
}
```

You can change the number of points and see how you get different granularities of rolled up data. The retrieve script also prints out the URL for the retrieve API. You can use curl and add additional parameters that are not supported by the retrieve metrics.
```
curl -i -X GET 'http://localhost:20000/v2.0/ac2210dd10-15c2-11e3-a505-bc764e10e18e/views/met.2211ecf0-15c2-11e3-a505-bc764e10e18e?from=1378233729069&to=1378436729069&points=100&select=average,variance'
```
```
HTTP/1.1 200 OK
Content-Length: 354

{
  "values": [
    {
      "timestamp": 1378332000000,
      "variance": 858.74,
      "average": 49
    },
    {
      "timestamp": 1378335600000,
      "unit": "seconds",
      "variance": 694.67,
      "average": 36
    }
  ],
  "metadata": {
    "limit": null,
    "next_href": null,
    "count": 2,
    "marker": null
  }
}
```

## Metrics List Query 
You can list all metrics of a given tenant if you have [ElasticSearch set up](https://github.com/rackerlabs/blueflood/wiki/Setup-ElasticSearch). You can also do wildcard searches on metric names. See examples below. 

```
curl -X GET http://localhost:20000/v2.0/tenant-id/metrics/search?query=*
```

Results follow:
```
[
    {
        "metric": "example.metric.one"
    },
    {
        "metric": "example.metric.two"
    },
    {
        "metric": "example.metric.three"
    }
]
```

Few more examples of wildcard searches are:
```
curl -X GET http://localhost:20000/v2.0/tenant-id/metrics/search?query=example.*
curl -X GET http://localhost:20000/v2.0/tenant-id/metrics/search?query=example.metric.*
```