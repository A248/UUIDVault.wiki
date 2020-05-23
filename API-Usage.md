Using the API is very simple. To start, you need to use Maven or Gradle for dependency management. (You can also just attach the jar, but that is discouraged)

## Setup

### Maven Dependency

```xml
<dependency>
	<groupId>space.arim.uuidvault</groupId>
	<artifactId>api</artifactId>
	<version>{INSERT_LATEST_VERSION}</version>
</dependency>
```

Remember to replace {INSERT_LATEST_VERSION} with the latest version of UUIDVault. You can find the version in the `pom.xml` file in this repository.

### Maven Repository

```xml
<repository>
	<id>arim-repo</id>
	<url>https://dl.cloudsmith.io/public/anand-beh/arim-repo/maven/</url>
</repository>
```

### Gradle

Follow the procedure for adding a maven dependency with gradle.

## Javadocs

The javadocs are attached to the maven artifact.

## Getting the instance

To start programming, you need to get the UUIDVault instance. Using is the most convenient.
```java
UUIDVault uuids = UUIDVault.get();
```

If you refuse to use the singleton you can use environment-specific service managers, such as the Bukkit services manager. The registration is under `UUIDVault.class`.

## Finding mappings

### Immediately

When you need a mapping right now:

```java
// Player name to UUID
String name = // some player's name
UUID uuid = UUIDVault.get().resolveImmediately(name);

// UUID to player name
UUID uuid = // some UUID
String name = UUIDVault.get().resolveImmediately(uuid);
```

### In the Future

The #resolve(UUID) and #resolve(String) return `CompletableFuture`s. The CompletableFuture is a powerful addition to Java 8 which gives you lots of control over code execution in concurrent environments.

If you are not familiar with CompletableFuture or thread safety, please read [Futures and Thread Safety](https://github.com/A248/UUIDVault/wiki/Futures-and-Thread-Safety).

### Asynchronous Calls

UUIDVault is completely thread-safe and may be called concurrently. Furthermore, UUIDVault itself will *NEVER* block the calling thread.

However, some environment-specific APIs (e.g., the Bukkit API) are not thread safe. When this is the case, UUIDVault will skip checking online players and the offline player cache *IF* the call is made asynchronously. It is assumed that asynchronous callers will take it upon themselves to check these resources, at the calling code's discretion, on the main thread.

### The Mojang API

UUIDVault does not and never will query the Mojang API.

If a caller desires to use the Mojang API, it should do so itself.