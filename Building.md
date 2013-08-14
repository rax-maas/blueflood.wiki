# Dependencies
Blueflood uses Maven as the build system with the following compile dependency

* JDK 1.6
* Make sure that thrift 0.9 available at /usr/bin. Blueflood uses it to build Java binding (**Note**: By default it might install under /usr/local/bin, in which case you would need to create a symlink from /usr/bin)
  * Download (http://thrift.apache.org/download/)
  * Prepare environment (http://thrift.apache.org/docs/install/)
  * Compile and install (http://thrift.apache.org/docs/BuildingFromSource/)

The libraries in lib directory should be installed by Maven automatically. If it does not for some reason, refer to the "Install Local Libraries" at the bottom of this page.

Here is an example of commands used to set up the environment. (Thanks [dajobe](https://gist.github.com/dajobe)!): https://gist.github.com/dajobe/5922470

# Before Check-in
Run the unit tests and integration tests before you checking in code

```
mvn test integration-test -P integration-test
```

# Build Package
Run the following command to create a new executable jar.
```
mvn package
```
This will run the unit tests, generate test report (under target/surefire-reports).and latest blueflood snapshot (under target).

If you want to skip tests when building the jar, run
```
mvn package -Dmaven.skip.tests=true
```
# Test
Unit tests:
```
mvn test
```
Integration tests: (Spins up an embedded Cassandra cluster)
```
mvn integration-test -P integration-test
mvn integration-test -P skip-unit-tests # Runs integration tests only and skips unit tests
```

# Code Coverage Report
To run test and generate the code coverage report. The report will be generated for each module at <module-root>/target/site/cobertura

```
mvn cobertura:cobertura
```

# Continuous Integration
The continuous integration server should run the verify goal with integration-test profile

```
mvn -f pom.xml verify -P integration-test
```

Please note that the code coverage report will run tests second time with instrumented code by design. For details see here: http://maven.40175.n5.nabble.com/Cobertura-and-Surefire-td3338334.html

## Install local libraries
(Just in case you need to do it for some reason)
* Installing metrics statsd to local repository because it is not yet available at Maven Central: (To do that, install the jar in lib directory: studyblue:metrics-statsd:jar:2.1.3.0 with the following command)
```
mvn install:install-file -DgroupId=studyblue -DartifactId=metrics-statsd \
 -Dversion=2.1.3.0 -Dpackaging=jar -Dfile=lib/metrics-statsd-2.1.3.0-fixed.jar
```
* Installing our custom version of `cassandra-maven-plugin` because we use cassandra 1.0.8 in production:
```
mvn install:install-file -DgroupId=org.codehaus.mojo \
 -DartifactId=cassandra-maven-plugin -Dversion=1.0.8-1 -Dpackaging=jar \
 -Dfile=./lib/cassandra-maven-plugin-1.0.8-1.jar \
 -DpomFile=./lib/cassandra-maven-plugin-1.0.8-1.pom
```
If you are getting intermittent failures you can copy the file directly into your local Maven repository
```
mkdir -p ~/.m2/repository/org/codehaus/mojo/cassandra-maven-plugin/1.0.8-1
cp lib/cassandra-maven* ~/.m2/repository/org/codehaus/mojo/cassandra-maven-plugin/1.0.8-1/
```