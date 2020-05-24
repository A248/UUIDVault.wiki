To start using the API, you need to use Maven or Gradle for dependency management. (You can also just attach the jar, but that is discouraged)

# Build Tools

## Maven

### Dependency

```xml
<dependency>
	<groupId>space.arim.uuidvault</groupId>
	<artifactId>api</artifactId>
	<version>{INSERT_LATEST_VERSION}</version>
</dependency>
```

Remember to replace {INSERT_LATEST_VERSION} with the latest version of UUIDVault. You can find the version in the `pom.xml` file in this repository.

### Repository

```xml
<repository>
	<id>arim-repo</id>
	<url>https://dl.cloudsmith.io/public/anand-beh/arim-repo/maven/</url>
</repository>
```

## Gradle

Follow the procedure for adding a maven dependency and repository with gradle.

# Javadocs

The javadocs are attached to the maven artifact. Most IDEs allow you to easily download the javadocs and use them in your editor with the click of a button.

# The API, simply explained

## Getting the instance

To start programming, you need to get the UUIDVault instance. Using the singleton is most convenient.
```java
UUIDVault uuids = UUIDVault.get();
```

If you refuse to use the singleton you can use environment-specific service managers, such as the Bukkit services manager. The registration is under `UUIDVault.class`.

## Finding mappings

### Using online/offline players

UUIDVault conveniently abstracts environment-specific UUID/name resolution by checking online players, as well as the offline player cache where applicable. Using UUIDVault for such 'native resolution' is optional, but to do so, use the `resolveNatively` methods:

```java
// Player name to UUID
String name = // some player's name
UUID uuid = UUIDVault.get().resolveNatively(name);

// UUID to player name
UUID uuid = // some UUID
String name = UUIDVault.get().resolveNatively(uuid);
```

### Using resolvers

The main purpose of UUIDVault is to combine the various fragmented UUID/name caches. There are 2 ways to take advantage of this.

First, when you need a mapping right now, there are the `resolveImmediately` methods:

```java
// Player name to UUID
String name = // some player's name
UUID uuid = UUIDVault.get().resolveImmediately(name);

// UUID to player name
UUID uuid = // some UUID
String name = UUIDVault.get().resolveImmediately(uuid);
```

Second, there are the `resolve` methods, which not only use the results of the `resolveImmediately` methods, but go further. They perform a complete UUID or name lookup using the full power of resolvers available.

The #resolve(UUID) and #resolve(String) return `CompletableFuture`s. The CompletableFuture is a powerful addition to Java 8 which gives you lots of control over code execution in concurrent environments.

If you are not familiar with CompletableFuture or thread safety, please read [Futures and Thread Safety](https://github.com/A248/UUIDVault/wiki/Futures-and-Thread-Safety).

### Asynchronous Calls

UUIDVault is completely thread-safe and may be called concurrently. Furthermore, UUIDVault itself will *NEVER* block the calling thread.

However, some environment-specific APIs (e.g., the Bukkit API) are not thread safe. When this is the case, UUIDVault will skip checking online players and the offline player cache *IF* the call is made asynchronously. It is assumed that asynchronous callers will take it upon themselves to check these resources, at the calling code's discretion, on the main thread.

### The Mojang API

UUIDVault does not and never will query the Mojang API.

If a caller desires to use the Mojang API, it should do so itself.