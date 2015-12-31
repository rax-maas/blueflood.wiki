This, quite obviously, is a work in progress... will finish soon!

## Get necessary files
    
    ### Get the latest jar
    curl -s -L https://github.com/rackerlabs/blueflood/releases/latest | egrep -o 'rackerlabs/blueflood/releases/download/rax-release-.*/blueflood-all-.*-jar-with-dependencies.jar' |  xargs -I % curl -C - -L https://github.com/% --create-dirs -o blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar
    
    ### blueflood-start.sh
    curl -s https://raw.githubusercontent.com/rackerlabs/blueflood/master/bin/blueflood-start.sh --create-dirs -o bin/blueflood-start.sh
    
    ### blueflood.conf
    curl -s https://raw.githubusercontent.com/rackerlabs/blueflood/master/demo/local/config/blueflood.conf --create-dirs -o ./demo/local/config/blueflood.conf
    
    ### blueflood-log4j.properties
    curl -s https://raw.githubusercontent.com/rackerlabs/blueflood/master/demo/local/config/blueflood-log4j.properties --create-dirs -o demo/local/config/blueflood-log4j.properties
    
    ### load.script
    curl -s -O https://raw.githubusercontent.com/rackerlabs/blueflood/enums-feature/src/cassandra/cli/load.cdl


## Install ES and Cass

## Make subtle changes

### chmod blueflood-start.sh

### Change elasticaearch cluster name in conf

### Change cassandra.yaml to turn on RPC server

Cassandra changed this to not start the RPC server by default.  Must turn it on now.

## Start blueflood

## Submit Metrics

## Query Metrics

## List Metrics