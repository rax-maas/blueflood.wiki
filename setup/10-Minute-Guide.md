# Get Started with Blueflood

Here is a quick set of steps that will get Blueflood set up and running.

## Install the Blueflood Demo

There are a couple different ways that you can get started with Blueflood:

### Method 1: Docker

```
git clone -b goru97/docker --single-branch https://github.com/rackerlabs/blueflood.git
cd blueflood/contrib/blueflood-docker/
docker-compose up &
```
* this will be in the master branch as soon as [PR 558](https://github.com/rackerlabs/blueflood/pull/558) gets merged

### Method 2: Vagrant

```
mkdir blueflood_demo; cd blueflood_demo
vagrant init blueflood/blueflood
vagrant up
```

## Test the Blueflood Demo

### Send a couple metrics

```
curl -i -X POST 'http://localhost:19000/v2.0/100/ingest' -d   '[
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
curl -i -X GET 'http://localhost:20000/v2.0/100/views/example.metric.one?from=1376933843000&to=1376933903000&resolution=full'
curl -i -X GET 'http://localhost:20000/v2.0/100/views/example.metric.two?from=1376933843000&to=1376933903000&resolution=full'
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
      "timestamp": 1376933843000,
      "average": 1337
    },
    {
      "numPoints": 1,
      "timestamp": 1376933903000,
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
1. Start sending metrics to Blueflood from your existing infastructure.
2. Set up a local Blueflood development environment.  Check out the [Installing from Source](installing-from-source) page.
3. Set up robust Blueflood environment.  Something with Cassandra and Elasticsearch clusters, perhaps, so you can run this thing at scale.
