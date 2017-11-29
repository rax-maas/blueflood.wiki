There are a couple different ways that you can get started with Blueflood:

### Method 1: Docker

Use the instructions for running blueflood, graphite-api & Grafana using the docker image outlined on https://github.com/rackerlabs/blueflood-grafana/

Alternatively you can run the sample Dockerfile:
```
git clone https://github.com/rackerlabs/blueflood.git
cd blueflood/contrib/blueflood-docker-compose/
docker-compose up -d
```

### Method 2: Vagrant

```
mkdir blueflood_demo; cd blueflood_demo
vagrant init blueflood/blueflood
vagrant up
```

## Test the Blueflood Demo

### Send a couple metrics

```
curl -i -H 'Content-Type: application/json' -X POST \
           'http://localhost:19000/v2.0/100/ingest' -d   '[
      {
        "collectionTime": 1450830038000,
        "ttlInSeconds": 172800,
        "metricValue": 66,
        "metricName": "example.metric.one"
      },
      {
        "collectionTime": 1450830048000,
        "ttlInSeconds": 172800,
        "metricValue": 69,
        "metricName": "example.metric.one"
      }
    ]'
```

### Query your metrics

Query the metrics you just ingested like this:

```
curl -i -X GET 'http://localhost:20000/v2.0/100/views/example.metric.one?from=1450830038000&to=1450830049000&resolution=full'
curl -i -X GET 'http://localhost:20000/v2.0/100/views/example.metric.two?from=1450830038000&to=1450830049000&resolution=full'
```
You should see some json returned with the values for the metrics you sent to the ingestion endpoint.  the curl for ```example.metric.one``` should retrn this, for example:

```
HTTP/1.1 200 OK
Content-Length: 321

{
  "unit": "unknown",
  "values": [
    {
      "numPoints": 1,
      "timestamp": 1450830038000,
      "average": 1337
    },
    {
      "numPoints": 1,
      "timestamp": 1450830048000,
      "average": 1338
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
### List your metrics

```
curl -X GET http://localhost:20000/v2.0/100/metrics/search?query=*
```
This should return the list of all the metrics you ingested.  There should be two so far: ```example.metric.one``` and ```example.metric.two```:

```
[{"metric":"example.metric.one"},{"metric":"example.metric.two"}]
```

## Well done!

You've just sent a microscopically small amount of metrics to Blueflood!  This is good, but the reason you are here is because you want more.

## What Next?

There are a couple different paths you could take now:

1. Play around with more and different requests to the server.  You can find more information on our [Query and Ingest In Depth](query-and-ingest-in-depth) page.
2. Start sending metrics to Blueflood from your existing infastructure.
3. Set up [Grafana](https://github.com/rackerlabs/blueflood/wiki/Grafana-3.0-with-Blueflood-datasource) to visualize your metrics.
4. Set up a local Blueflood development environment.  Check out the [Installing from Source](installing-from-source) page.
5. Set up multi-server Blueflood environment.  Something with Cassandra and Elasticsearch clusters, perhaps, so you can run this thing at scale.
6. [Debug blueflood using intelliJ](../wiki/blueflood-debug-using-intellij)
