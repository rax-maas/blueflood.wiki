# Dependencies
Blueflood uses Maven as the build system with the following compile dependency

* JDK 1.6
* Make sure that thrift 0.9 available at /usr/bin. Blueflood uses it to build Java binding (**Note**: By default it might install under /usr/local/bin, in which case you would need to create a symlink from /usr/bin)
  * Download (http://thrift.apache.org/download/)
  * Prepare environment (http://thrift.apache.org/docs/install/)
  * Compile and install (http://thrift.apache.org/docs/BuildingFromSource/)
* Installing metrics statsd to local repository because it is not yet available at Maven Central: (To do that, install the jar in lib directory: studyblue:metrics-statsd:jar:2.1.3.0 with the following command)
```
> mvn install:install-file -DgroupId=studyblue -DartifactId=metrics-statsd\
 -Dversion=2.1.3.0 -Dpackaging=jar -Dfile=lib/metrics-statsd-2.1.3.0-fixed.jar
```
* Installing our custom version of `cassandra-maven-plugin` because we use cassandra 1.0.8 in production:
```
> mkdir -p ~/.m2/repository/org/codehaus/mojo/cassandra-maven-plugin/1.0.8-1`
  cp lib/cassandra-maven* ~/.m2/repository/org/codehaus/mojo/cassandra-maven-plugin/1.0.8-1/
```

Here is an example of commands used to set up the environment. Thanks [dajobe](https://gist.github.com/dajobe)!

https://gist.github.com/dajobe/5922470

# Build Package
Run the following command to create a new package

"mvn assembly:assembly"

This will run the unit tests, generate test report (under target/surefire-reports) and code coverage report (under target/site/cobertura), and latest blueflood snapshot (under target).

# Test
Blueflood runs unit tests and skips integration test by default, due to the dependency on the environment like Cassandra. When you have the environment set up (to be documented), you can run the integration test with command

"mvn integration-test -P ele,integration-test"