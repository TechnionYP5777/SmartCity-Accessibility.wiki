## What are test categories

Test categories are a JUnit functionality that allows splitting tests into different types.

This in turn allows for better logical test split (unit tests separate from integration tests), order for tests (running faster tests before slower ones to allow better certainty and shorter test times) and easy ignoring of irrelevant tests (ignoring a test that requires user input in a CI environment).

## How to set up test categories with maven

Add the Surefire plugin to maven
```
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-surefire-plugin</artifactId>
	<version>2.19.1</version>
</plugin>
```

Every category should be created as an interface, for example 
```
public interface UnitTests {

}
```

A test can be set to be under a category using `@Category(UnitTests.class)` annotation.

##  Running tests

Tests under some category can be run using 
`mvn test -Dgroups="com.pkg.UnitTests"`

In this example all tests under `UnitTests` category will be run.