# Use Docker
## Make sure you can run Docker
## Start Graphite API

See [plugin README](https://github.com/rackerlabs/docker-graphite-api-blueflood-finder/blob/master/README.md) page for instructions.

## Set up Grafana

Install Grafana from here: http://grafana.org/download/

Look for "[Blueflood](https://grafana.net/plugins/rackerlabs-blueflood-datasource)" datasource and follow the instruction to download it.  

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
(to be finished and updated here: https://github.com/rackspace-orchestration-templates/grafana)