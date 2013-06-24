Blueflood uses Maven as the build system. To create a 

Blueflood does not run integration test by default due to the dependency on the environment like Cassandra. When you have the environment set up (to be documented), you can run the integration test with command

"mvn integration-test -P ele,integration-test"