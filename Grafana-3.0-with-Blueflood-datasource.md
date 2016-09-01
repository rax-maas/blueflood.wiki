# Use Docker
## Make sure you can run Docker
## Start Graphite API

Create a graphite.env file
```
GRAFANA_URLS=http://localhost:3000,http://127.0.0.1:3000
BLUEFLOOD_QUERY_URL=https://global.metrics.api.rackspacecloud.com
TENANT_ID=<tenant id>
RAX_USERNAME=<username>
RAX_APIKEY=<api key>
```

Use docker to create graphite API instance:

    docker run -d -p 8888:8888 --env-file graphite.env  rackerlabs/graphite-api-blueflood-finder

To test: 

    curl -i -XGET 'http://localhost:8888/metrics/find?query=*'

## Set up Grafana

Install Grafana from here: http://grafana.org/download/

Inside Grafana plugin directory, download plugin

    git clone https://github.com/rackerlabs/blueflood-grafana-plugin.git

Start Grafana

The following command is for Mac:

```
grafana-server --config=/usr/local/etc/grafana/grafana.ini --homepath /usr/local/share/grafana cfg:default.paths.logs=/usr/local/var/log/grafana cfg:default.paths.data=/usr/local/var/lib/grafana cfg:default.paths.plugins=/usr/local/var/lib/grafana/plugins
```

# Use Heat Template
(to be finished)