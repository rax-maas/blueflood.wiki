Metric Types:
==================

Blueflood supports additional metric types along with the untyped numeric metrics explained here in [Ingest](https://github.com/rackerlabs/blueflood/wiki/v2.0-endpoints#post-v20tenantidingest)

The motive behind supporting additional metric types is to obtain additional context for rolling up and providing richer attributes for metrics depending on that context. 

The metric types are all ingested using the aggregated endpoint of the v2.0 API - 

**POST /v2.0/:tenantId/ingest/aggregated**

Enums: 
--------

Enums are metrics that can have a range of string values. Enum metrics are perfect for metrics that have enumerations as values. 

**Examples:**

**database_master_states** : **running**, **error**, **ok**

**xyz_api_response** : **200_OK**, **500_ERROR**, **400_BADREQUEST**, **401_UNAUTHORIZED**

**Ingest Enums example:**

In this example, tenant 540561 is sending an enum 'xyz_api_response' with 3 different values. 

```
curl -i -XPOST 'http://localhost:19000/v2.0/540561/ingest/aggregated' -d '
  {
    "tenantId": "540561",
    "timestamp": 1449620608001,

    "enums": [
      { 
        "name": "xyz_api_response",
        "value": "200_OK"
      }
    ] 
  }'

curl -i -XPOST 'http://localhost:19000/v2.0/540561/ingest/aggregated' -d '
  {
    "tenantId": "540561",
    "timestamp": 1449620609001,

    "enums": [
      { 
        "name": "xyz_api_response",
        "value": "500_ERROR"
      }
    ] 
  }'

curl -i -XPOST 'http://localhost:19000/v2.0/540561/ingest/aggregated' -d '
  {
    "tenantId": "540561",
    "timestamp": 1449620610001,

    "enums": [
      { 
        "name": "xyz_api_response",
        "value": "200_OK"
      }
    ] 
  }'
```

**Query Enums Example:**
The response contains a sum of the counts of the occurrences of each of the enum values and the timestamp of the last value seen. 

```
curl -i -X GET 'http://localhost:20000/v2.0/540561/views/xyz_api_response?from=1449620600000&to=1449620800000&resolution=full' 

{
  "unit": "unknown",
  "values": [
    {
      "numPoints": 1,
      "timestamp": 1452115989001,
      "enum_values": {
        "200_OK": 2,
        "500_ERROR": 1
      },
      "type": "enum"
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