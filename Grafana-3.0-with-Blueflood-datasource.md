# Use Docker
## Make sure you can run Docker
## Start Graphite API

```
export RAX_APIKEY=

 docker run \
        -d -p 8888:8888 \
        -e GRAFANA_URLS=http://localhost:3000,http://127.0.0.1:3000 \
        -e BLUEFLOOD_QUERY_URL=https://global.metrics.api.rackspacecloud.com \
        -e TENANT_ID=<tenant id> \
        -e RAX_USERNAME=<user name> \
        -e RAX_APIKEY=`echo $RAX_APIKEY` \
        rackerlabs/graphite-api-blueflood-finder
```
To test: 

    curl -i -XGET 'http://localhost:8888/metrics/find?query=*'

## Start Grafana

Install Grafana

Install Plugin

```
grafana-server --config=/usr/local/etc/grafana/grafana.ini --homepath /usr/local/share/grafana cfg:default.paths.logs=/usr/local/var/log/grafana cfg:default.paths.data=/usr/local/var/lib/grafana cfg:default.paths.plugins=/usr/local/var/lib/grafana/plugins
```

# Use Heat Template
(to be finished)