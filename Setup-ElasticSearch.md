Blueflood indexes all metric names in Elastic Search (ES). This is an optional dependency, however, to get a list of metrics you need to have ES setup. 
 
1. Download for Ubuntu: There are APT (and YUM) based repos for ES. Follow instructions given in the following link to add those repositories and install elasticsearch using your favorite package manager
http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html

2.  After downloading and installing ES, you should see a directory containing ES. In my case, for eg, it is 
elasticsearch-1.4.2

3. To run ES (Start ES in the background): 
```
cd elasticsearch-1.4.2
bin/elasticsearch -d
```

