# Dependencies
Blueflood uses Maven as the build system with the following compile dependency

* JDK 1.6
 * [Mac download](http://support.apple.com/kb/DL1572)
 * [Other OS download](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase6-419409.html)

The libraries in lib directory should be installed by Maven automatically. If it does not for some reason, refer to the "Install Local Libraries" at the bottom of this page.

# Before Check-in
Run the unit tests and integration tests before you check in code

```
mvn test integration-test -P integration-test
```

# Build Package
Run the following command to create a new executable jar.
```
mvn package
```
This will run the unit tests, generate reports and latest blueflood snapshot under <code>blueflood-core/target</code> directory of each module.

If you want to skip tests when building the jar, run
```
mvn package -P skip-unit-tests 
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