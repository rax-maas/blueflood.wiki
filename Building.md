# Dependencies
Blueflood uses Maven as the build system with the following compile dependency

* JDK 1.6
 * [Mac download](http://support.apple.com/kb/DL1572)
 * [Other OS download](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase6-419409.html)

The libraries in lib directory should be installed by Maven automatically. If it does not for some reason, refer to the "Install Local Libraries" at the bottom of this page.

# Before Check-in
Run the unit tests and integration tests before you check in code

```
mvn test integration-test
```

# Build Package
If you need to build a package to deploy blueflood following the [10 Minute Guide](./10MinuteGuide), you should run <code>package</code> by turning on the <code>all-modules</code> profile with the following command. This will generate the uber jar file in <code>blueflood-all/target/blueflood-all-1.0.0-SNAPSHOT-jar-with-dependencies.jar</code>

```
mvn package -P all-modules
```

Run the following command will create a new package jar for the blueflood code.
```
mvn package
```

This goal will run the unit tests, generate reports and latest blueflood snapshot under <code>blueflood-core/target</code> directory.

If you want to skip tests when building the jar, you can turn on the according profile.
```
mvn package -P skip-unit-tests,all-modules
```
# Test
Unit tests:
```
mvn test
```
Integration tests: (Spins up an embedded Cassandra cluster)
```
mvn integration-test
mvn integration-test -P skip-unit-tests # Runs integration tests only and skips unit tests
```

# Code Coverage Report
The code coverage report will be generated at <code>blueflood-core/target/site/cobertura</code> as part of the <code>verify</code>

Please note that the code coverage report will run tests second time with instrumented code by design. For details see here: http://maven.40175.n5.nabble.com/Cobertura-and-Surefire-td3338334.html