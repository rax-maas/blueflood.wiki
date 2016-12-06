Metric Types:
==================

Blueflood supports additional metric types along with the untyped numeric metrics explained here in [Ingest](https://github.com/rackerlabs/blueflood/wiki/v2.0-endpoints#post-v20tenantidingest)

The motive behind supporting additional metric types is to obtain additional context for rolling up and providing richer attributes for metrics depending on that context. 

The metric types are all ingested using the aggregated endpoint of the v2.0 API - 

**POST /v2.0/:tenantId/ingest/aggregated**

