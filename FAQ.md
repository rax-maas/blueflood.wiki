# FAQ

Following is a common list of questions usually asked on IRC or blueflood-discuss google groups:

### Does Blueflood have a UI component?
No. Blueflood currently aims to be a timeseries data-store with APIs. We also are trying to integrate with graphite frontend but largely blueflood wants to good at APIs.

### Do you support other methods of queries apart from querying by metric name?
Not currently. We call this tags based querying. It is a work in progress. 

### What is your story for indexing metrics?
We have been playing around with elastic search and looking to use it for our indexing needs. This is an experimental feature at this point. 

### Can blueflood accept metrics from statsd?
Yes. We just added support to accept metrics from statsd. This is also an experimental feature. 

### What kind of rollups do you support?
We support basic rollups (min, max, avg, average) of simple numeric data-points. We also build histograms from these samples. We support statsd rollup types such as SET, TIMER, GAUGE, COUNTER.

### Can you do custom rollups?
There is currently no easy way for us to do this.

### How would I go about storage cost estimation if I want to deploy blueflood?
Storage estimate is a function of the following things:

1. Number of individual metrics
2. Number of datapoints you want to retain per granularity (TTL)
3. Data type of datapoints (Numeric or string or boolean)
4. Rollup type (Basic or histogram or set or timer or gauge)

All numeric metrics use variable length encoding. That means more shorter ints you have the average cost of storage comes down. If all your datapoints are doubles, there is no optimization happening. I'd suggest that you plan for the worst. So each numeric datapoint would be 8 bytes. This is for raw samples. You then multiply this number by number of such points you want to keep. You do that for number of metrics you want to store..  

Basic rollup includes numPoint (int), min (double or int or long), max  (double or int or long), average  (double or int or long)and variance (double). You can do the math to figure out the worst case storage cost for a single rollup. You then multiply this number by number of such points you want to keep. You do that for number of metrics you want to store. You repeat the procedure for every granularity. 

If you keep iterating this procedure for every rollup type, you'd end up with a number. Now you want to split the data into different nodes in Cassandra. Depending on the server type you use and amount of disk you have per node, you'd figure out the size of the cluster. 

At some point, we'd have a tool to compute the storage cost so this would be easier for you.

### I want to contribute. I don't know where to start?
Welcome! We are a friendly bunch of people. Feel free to join #blueflood on freenode or drop an email on google groups. We'll help you find tasks and work with you.
