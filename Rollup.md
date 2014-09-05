# Rollup Tool 
Understanding Rollups is easier once you follow the logic of the rollup operation for a single metric for a single tenant. 

### Rolling up a single metric for a single tenant between start and end times: 
File: [RollupTool.java](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/tools/ops/RollupTool.java)

Inputs expected are:

   * tenant id
   * metric id
   * start timestamp
   * end timestamp
   

Notes on RollupTool.java:

1. For each granularity, the rollups are recomputed from the adjacent lower granularity.

1. RollupTool.java gets 'rollup type' from columnFamily metrics_metadata. Mostly, the 'rollup type' will be BF_BASIC for the simplest case.

   Example:
```
                        key  | column1     | value
-----------------------------+-------------+------------------------
tg_tenant.example.metric.one | rollup_type | 0x040842465f4241534943
tg_tenant.example.metric.one |        type |               0x040149
```

1. For each granularity, RollupTool.java gets the discrete range of time intervals that lie between the specified start and stop times.

1. For each interval, RollupTool.java gets the data to be rolled up from the previous granularity.
   * For example, if the granularity to rollup is 5m then the previous lower granularity is FULL. Therefore, the source data will be from the 'metrics_full' column family and the destination data will be going into metrics_5m

1. The rollup is different depending on whether the rollup is rolling up raw data or rollup data
   * If we are computing the 5m rollups, the previous granularity will be FULL.  In this case, RollupTool.java will use the RollupComputer class 'Rollup.BasicFromRaw.'
   * If we are rolling up the 20m granularity the previous granularity will be 5m which is itself rollup data. Since we are computing a rollup from previously rolled up data RollupTool.java will use the RollupComputer class 'Rollup.BasicFromBasic.' 

   * The difference is demonstrated here: 
```
average.handleFullResMetric(numericMetric.getValue()); ///Rollup from RAW
average.handleRollupMetric(basicRollup); //Rollup from Rollup
```

# Rollup Service

### Important Terms

**Shards**: 
The metrics are partitioned into shards.  ie., each shard is responsible for a set of slots. 

**Slots**: The number of locations to save a metric within a certain time period.  This is equal to the number of times a discrete 'granularity' occurs over a given time range.  For example:

  * Over a 14 day period, the number of 5-minute blocks is 4032.  Hence, the number of 5m slots over a 14-day period is 4032.
     * (14 days * 24 hours * 12 five-minute periods in an hour = 4032)
  * For the 20m granularity over 14 days, the number of slots is 1008.
     * (14 days * 24 hours * 3 twenty-minute periods in an hour = 1008)

If the collectionTime at the 5m granularity falls in the slot 100, after rollups the corresponding collectionTime slot for granularity 20m will be 100/4 = 25. [Granularity Code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/rollup/Granularity.java#L44)

### Setup for Rollups occurring during Ingestion:
During ingestion itself, a shard is assigned to the incoming metric. Following is a snap shot of the Metrics_Locator CF after Ingestion. 

```
 key | column1                             | value
-----+-------------------------------------+-------
  13 | tgtenantrollup.example.metric.three |      
  13 |           tgtest.example.metric.one |      
  96 |   tgtenantrollup.example.metric.two |      
  22 |   tgtenantrollup.example.metric.one |  
```
In this example, the key column contains the Shard, column1 contains the metrics locator. For example, **tgtenantrollup.example.metric.three** has been assigned shard 13, **tgtenantrollup.example.metric.two** has been assigned the shard 96. 

Also during ingestion, the slot for each granularity will also be calculated. In the following example, Shard 96 (_tgtenantrollup.example.metric.two_) is managing Slot 6 for the granularity 1440m (1 day), 
Slot 448 for the 20m granularity and so on. The **A** represents **Active** state ie rollups have not completed for this Shard-Slot-Granularity tuple. This example is from the **Metrics_State** cf.
 
At the end of ingestion, these states of Shard and Slot are updated in the class ShardStateManager. This is in-memory representation is regularly written to the database, namely the Metrics_State cf by ShardStatePusher. 

```
 key | column1           | value
-----+-------------------+---------------
  96 | metrics_1440m,6,A | 1206509892855
  96 | metrics_20m,448,A | 1206509892855
  96 | metrics_240m,37,A | 1206509892855
  96 | metrics_5m,1795,A | 1206509892855
  96 | metrics_60m,149,A | 1206509892855
```

Schedule Context is passed to the BatchWriter during ingestion. [code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-http/src/main/java/com/rackspacecloud/blueflood/inputs/handlers/HttpMetricsIngestionServer.java#L141)
This ScheduleContext (update method) will use the ShardStateManager and SlotState to save which slots need to be rolled up [code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/ScheduleContext.java#L92)
, ie the slots managed that need to be rolled up are marked dirty in ShardStateManager. 
[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/ShardStateManager.java#L186)

### ShardStatePusher 
This is an independent service that is started in the BlueFloodServiceStarter class when Ingestion, Rollup, Query services are started. This service takes the Slots marked dirty in ShardStateManager and pushes their state to Cassandra in the Metrics_State cf. The following means that the slot 6 for granularity metrics_1440m is Active(A). And this slot is managed by shard 13. 
```
 13 | metrics_1440m,6,A | 1206509892814
 13 | metrics_20m,448,A | 1206509892814
```
[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/ShardStatePusher.java)

### ShardStatePuller 
Does the exact inverse of the ShardStatePusher. Reads Metrics_State cf and populates the ShardStateManager data structures. 

[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/ShardStatePuller.java)

### RollupService 
It has 3 thread pools - LocatorFetch, RollupRead, RollupWrite
[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/RollupService.java#L135)

**LocatorFetchRunnable:**
[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/LocatorFetchRunnable.java#L83)

Retrieves all the locators of the metrics that need to be rolled up for a particular shard from metrics_locator column family. 

The ScheduleContext tells the RollupService which SlotKey (combination of shard, granularity and slot) needs to be rolledup. The RollupService passes the shard (that it gets from the SlotKey) to the LocatorFetchRunnable. It then retrieve all metric locators for that particular shard from the database. 

It then creates an ExecutionContext for executing the rollups [code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/LocatorFetchRunnable.java#L145). If any exception occurs while executing the rollups, the ExecutionContext is marked successful or unsuccessful. If it is marked unsuccessful, the ScheduleContext is told to schedule the whole batch of rollups again. 

**RollupRunnable:**
[code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/RollupRunnable.java)

This is the runnable that actually performs the work of doing the rollups. The logic of this runnable is very similar to the RollupTool documented above. 

**SlotStateManager:**
It manages the slots for a particular Shard. It is a part of ShardStateManager.

Quirk for delayed metrics [code](https://github.com/rackerlabs/blueflood/blob/master/blueflood-core/src/main/java/com/rackspacecloud/blueflood/service/ShardStateManager.java#L190):

In createOrUpdateForSlotAndMillisecond(), if a metric is ingested for which data has already been rolled up (X), then the rolled up data is again marked Active (A). So that it gets picked up again for rollups by the ScheduleContext. 


### Total number of Rollups a day:

* 5m rollups = 288
* 20m rollups = 72
* 1h rollups = 24
* 4h rollups = 6
* 1d rollups = 1
* Total = 391