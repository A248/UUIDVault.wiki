To start using the API, you need to use Maven or Gradle for dependency management. (You can also just attach the jar, but that is discouraged)

## Build Tools

### Maven

Dependency:

```xml
<dependency>
	<groupId>space.arim.uuidvault</groupId>
	<artifactId>api</artifactId>
	<version>{INSERT_LATEST_VERSION}</version>
</dependency>
```

Remember to replace {INSERT_LATEST_VERSION} with the latest version of UUIDVault. You can find the version in the `pom.xml` file in this repository.

Repository:

```xml
<repository>
	<id>arim-repo</id>
	<url>https://dl.cloudsmith.io/public/anand-beh/arim-repo/maven/</url>
</repository>
```

### Gradle

Follow the procedure for adding a maven dependency and repository with gradle.

## Javadocs

The javadocs are attached to the maven artifact. Most IDEs allow you to easily download the javadocs and use them in your editor with the click of a button.