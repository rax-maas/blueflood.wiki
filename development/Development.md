# Blueflood Development

Glad that you're interested in Blueflood development.  If it isn't obvious, the Blueflood devs welcome bug reports and pull requests from outside contributors!
 
To get you set up with the necessary requirements, please check this link:

  * [[Blueflood Requirements|Deployment-Dependencies]]
  * [[Blueflood Development Setup|Installing-From-Source]]
  * [[Blueflood on OSX|Blueflood-on-OSX]]

Once you're done installing, you can get to the fun of testing, coding and compiling.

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
If you need to build a package to deploy blueflood following the [[10-Minute Guide|10-Minute-Guide]], you should run <code>package</code> by turning on the <code>all-modules</code> profile with the following command. This will generate the uber jar file in <code>blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar</code>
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