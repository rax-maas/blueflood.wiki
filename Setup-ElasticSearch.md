Blueflood indexes all metric names in Elastic Search (ES). While this is an optional dependency, to get a list of metrics you will need to have ES set up. 

1. There are APT (and YUM) based repos for ES. Follow instructions given in the following link to add those repositories and install ElasticSearch using your favorite package manager.  

  *  [Ubuntu ES Download Instructions](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html) 

  * Alternatively for OSX, you can use homebrew (http://brew.sh/), an OSX package manager.  
    ```
    brew update

    brew install elasticsearch17

    brew info elasticsearch
    ```  
   
  After downloading and installing ES, you should see a directory containing ES. In my case, for eg, it is 
elasticsearch-1.7.3

2.  (Optional) To configure ES:
  Locate the ```elasticsearch.yaml``` file. This should be in the ```/usr/local/etc/elasticsearch``` directory, if you are using brew. 
  Optionally, you can change your Elastic Search cluster name by changing the ```cluster.name``` property. 

3.  To run ES: 
      ```
      cd elasticsearch-1.7.3
      bin/elasticsearch
      ```  
    Note: When installed thru brew, elastic search is already in the path, so we can just type `elasticsearch` from the command line.
4.  Setting up blueflood to use elasticsearch  

  * Run the health check to verify that the service is started and to retrieve the cluster name.
    ```
    curl -X GET http://localhost:9200/_cluster/health?pretty
    # example output
    {
      "cluster_name" : "elasticsearch_brew",
      "status" : "yellow",
      "timed_out" : false,
      "number_of_nodes" : 1,
      "number_of_data_nodes" : 1,
      "active_primary_shards" : 10,
      "active_shards" : 10,
      "relocating_shards" : 0,
      "initializing_shards" : 0,
      "unassigned_shards" : 10
    }
    ```  

  * Edit your blueflood.conf file and add the following properties.  The cluster name should match the name(cluster_name) from the curl command output above.
    ```
    ELASTICSEARCH_HOSTS=localhost:9300
    ELASTICSEARCH_CLUSTERNAME=<cluster_name>
    ```  

5. Setup index and mapping 
First, ensure the blueflood project is cloned on your system.

      ```
      cd blueflood/blueflood-elasticsearch/src/main/resources
      curl -X POST http://localhost:9200/metric_metadata/ -d@./index_settings.json
      curl –X POST http://localhost:9200/metric_metadata/metrics/_mappings –d@./metrics_mapping_v1.json
      ```  
    * Verify the index and mapping using 
      
      ```
      curl -X GET http://localhost:9200/metric_metadata/_settings?pretty
      curl –X GET http://localhost:9200/metric_metadata/metrics/_mapping?pretty
      ```  