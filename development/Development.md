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
mvn verify -P skip-unit-tests # Runs integration tests only and skips unit tests
```

# Build Package

If you need to build a package to deploy blueflood, it's as simple as

```bash
mvn package
```

You can skip all the tests and just build it with

```bash
mvn package -P skip-unit-tests,skip-integration-tests
```

This will generate the uber jar file in `blueflood-all/target`. Look for a file named `blueflood-all-${VERSION}-jar-with-dependencies.jar`.

# Debugging

Maven supports debugging tests during a normal build by passing it a flag. To debug blueflood itself while running, just set the environment variable `DEBUG=true`, and run the startup script:

```bash
DEBUG=true bin/blueflood-start.sh
```

The JVM will wait for you to attach a debugger to port 5005 before starting up Blueflood.

# Code Coverage Report

The code coverage report will be generated at `blueflood-core/target/site/cobertura` as part of the `verify` phase.

Please note that the code coverage report will run all the tests a second time with instrumented code. For details see here: http://maven.40175.n5.nabble.com/Cobertura-and-Surefire-td3338334.html