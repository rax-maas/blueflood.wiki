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

Look for "Blueflood" datasource and follow the instruction to download it.  

(Note, for Mac you need to use the --pluginsDir path to install it correctly)

```
$ grafana-cli --pluginsDir /usr/local/var/lib/grafana/plugins plugins install  rackerlabs-blueflood-datasource
installing rackerlabs-blueflood-datasource @ 0.0.2
from url: https://grafana.net/api/plugins/rackerlabs-blueflood-datasource/versions/0.0.2/download
into: /usr/local/var/lib/grafana/plugins

Failed downloading. Will retry once.
✔ Installed rackerlabs-blueflood-datasource successfully
```

Start Grafana

The following command is for Mac:

```
grafana-server --config=/usr/local/etc/grafana/grafana.ini --homepath /usr/local/share/grafana cfg:default.paths.logs=/usr/local/var/log/grafana cfg:default.paths.data=/usr/local/var/lib/grafana cfg:default.paths.plugins=/usr/local/var/lib/grafana/plugins
```

# Use Heat Template
(to be finished)