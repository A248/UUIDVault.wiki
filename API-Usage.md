## Getting the instance

To start programming, you need to get the UUIDVault instance. Using the singleton is most convenient.
```java
UUIDVault uuids = UUIDVault.get();
```

If you refuse to use the singleton you can use environment-specific service managers, such as the Bukkit services manager. The registration is under `UUIDVault.class`.

## Using online/offline players to find UUIDs and names

UUIDVault conveniently abstracts environment-specific UUID/name resolution by checking online players, as well as the offline player cache where applicable. Using UUIDVault for such 'native resolution' is optional, but to do so, use the `resolveNatively` methods:

```java
// Player name to UUID
String name = // some player's name
UUID uuid = UUIDVault.get().resolveNatively(name);

// UUID to player name
UUID uuid = // some UUID
String name = UUIDVault.get().resolveNatively(uuid);
```

Note that these 2 methods, unlike other UUIDVault methods, may not be thread safe. They should only be called from an async task if `UUIDVault#mustCallNativeResolutionSync` returns false (true indicates the call must be made *sync*hronously).

## Using resolvers

The main purpose of UUIDVault is to combine the various fragmented UUID/name caches. You will never need to work with an individual resolver – UUIDVault will always pool their results automatically. There are 2 ways to take advantage of this.

### Immediately

First, when you need a mapping right now, there are the `resolveImmediately` methods:

```java
// Player name to UUID
String name = // some player's name
UUID uuid = UUIDVault.get().resolveImmediately(name);

// UUID to player name
UUID uuid = // some UUID
String name = UUIDVault.get().resolveImmediately(uuid);
```

### Advanced

Second, there are the `resolve` methods, *which not only use the results of the `resolveImmediately` methods*, but go further. They perform a complete UUID or name lookup using the full power of resolvers available.

The #resolve(UUID) and #resolve(String) return `CompletableFuture`s. The CompletableFuture is a powerful addition to Java 8 which gives you lots of control over code execution in concurrent environments.

If you are not familiar with CompletableFuture or thread safety, please read [Futures and Thread Safety](https://github.com/A248/UUIDVault/wiki/Futures-and-Thread-Safety).

## Extra Information

### Asynchronous Calls

UUIDVault is completely thread-safe and may be called concurrently. Furthermore, UUIDVault itself will *NEVER* block the calling thread.

However, some environment-specific APIs (e.g., the Bukkit API) are not thread safe. When this is the case, `UUIDVault#mustCallNativeResolutionSync` will be true.

### The Mojang API

UUIDVault does not and never will query the Mojang API.

If a caller desires to use the Mojang API, it should do so itself.