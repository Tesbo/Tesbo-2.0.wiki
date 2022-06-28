We have runner class which we can trigger from the pom.xml

```
mvn test-compile exec:java -Dexec.mainClass="Runner.Runner"  -Dexec.classpathScope="test" -Dexec.args="--config nevvon_test_api"
```