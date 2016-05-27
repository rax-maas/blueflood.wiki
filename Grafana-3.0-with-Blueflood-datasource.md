# Setting up Grafana 3.0 with Blueflood.

## Prerequisites
* Running Blueflood (also Cassandra and Elasticsearch).
* Running Graphite-API with Blueflood Finder

note: If you find it difficult to drive stick shift, go to [10 minute guide](https://github.com/rackerlabs/blueflood/wiki/10-Minute-Guide) and satiate the above requirements using Method 1 (docker-compose).

## Steps involved
* Install [Grafana 3.0](http://docs.grafana.org/installation/)
* Go to plugins directory (generally /var/lib/grafana/plugins/)
* ```git clone https://github.com/rackerlabs/blueflood-grafana-graphite_api-plugin```
* Restart Grafana.

## Next Steps
* Go to URL of your Grafana server.
* Sign Up!
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/01_SignUp.png)

* Verify Blueflood datasource plugin is installed.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/02_Installed.png)

* Add new Organization.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/03_Organization.png)

* Add Blueflood as a Datasource (Give your Graphite-API URL) and test if it is working.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/04_AddDatasource.png)

* Add new Dashboard.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/05_NewDashboard.png)

* Select Blueflood datasource from dropdown. (BF can also be used for Annotations)
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/06_SelecetBFDatasource.png)

* Start playing with Metrics.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/07_PlayMetrics1.png)

![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/08_PlayMetrics2.png)