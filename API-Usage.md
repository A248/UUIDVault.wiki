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

To start programming, you need to get the UUIDVault instance.

### Method 1

Using the static getter. This is the most convenient.
```java
UUIDVault uuids = UUIDVault.get();
```

### Method 2

If you refuse to use the singleton you can use environment-specific service managers. For example, on Spigot:
```java
UUIDVault uuids = getServer().getServicesManager().load(UUIDVault.class);
```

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

### Asynchronously

The #resolve(UUID) and #resolve(String) return `CompletableFuture`s. The CompletableFuture is a powerful addition to Java 8 which gives you lots of control.

If you don't want to learn about CompletableFuture just use this guide:

```java
// Player name to UUID
UUIDVault.get().resolve(name).thenAccept((uuid) -> {
  // do stuff here	
});

// UUID to player name
UUIDVault.get().resolve(uuid).thenAccept((nameOfPlayer) -> {
  // do stuff here
});
```

**NOTE WELL**: Most of the Bukkit API cannot be accessed asynchronously! To access the Bukkit API you must use the main thread! This is because of a concept called "thread safety". To resynchronise, you need to use the Bukkit scheduler, like this:
```java
// assuming you are already async
Bukkit.getScheduler().runTask(plugin, () -> {
	// access Bukkit API in here
});
```

### Complete Example

In this example we have a UUID. We're going to find the player name which corresponds to that UUID and spawn a Zombie named after the player

```java
UUID uuid = // some UUID
UUIDVault.get().resolve(uuid).thenAccept((nameOfPlayer) -> {

	// do some async stuff here if you want to
	// we can't spawn the zombie here because we need to resynchronise first

	Bukkit.getScheduler().runTask(this, () -> { // remember this part – this is resynchronisation
		World world = Bukkit.getWorld("world");
		Entity zombie = world.spawnEntity(new Location(world, 0, 0, 0), EntityType.ZOMBIE);
		zombie.setCustomName(nameOfPlayer);
		zombie.setCustomNameVisible(true);
	});
});
```

