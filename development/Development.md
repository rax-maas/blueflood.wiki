# Development Dependencies

Blueflood is written in [Java](http://www.oracle.com/technetwork/java/index.html)
and uses [Maven 2](http://maven.apache.org) for building.

If you develop on a mac, [this knowledge base article](http://support.apple.com/kb/DL1572) may help you with Java.

If it isn't obvious, the Blueflood devs welcome bug reports and pull requests from outside contributors!

# Testing
Run the unit tests and integration tests before you check in code:

```
mvn verify -Pcassandra-1.2
```
Just the unit tests:
```
mvn test
```
Integration tests: (Spins up an embedded Cassandra cluster)
```
mvn integration-test
mvn integration-test -P skip-unit-tests # Runs integration tests only and skips unit tests
```

# Build Package
If you need to build a package to deploy blueflood following the [10 Minute Guide](./10MinuteGuide), you should run <code>package</code> by turning on the <code>all-modules</code> profile with the following command. This will generate the uber jar file in <code>blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar</code>
```
mvn package -Pall-modules
```

If you want to skip tests when building the jar, you can turn on the according profile:
```
mvn package -P skip-unit-tests,all-modules
```

# Code Coverage Report
The code coverage report will be generated at <code>blueflood-core/target/site/cobertura</code> as part of the <code>verify</code>

Please note that the code coverage report will run tests second time with instrumented code by design. For details see here: http://maven.40175.n5.nabble.com/Cobertura-and-Surefire-td3338334.html