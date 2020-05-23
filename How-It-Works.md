### Explanation for Server Owners

When a plugin requests a UUID for a name, UUIDVault will attempt to search, however it can, to find a UUID for the specified name. If at any point it finds a UUID, it will stop and hand that UUID to the plugin. UUIDVault will check in this order:

1. Check online players. If an online player has the requested name, the player's UUID is given to the plugin.
2. Check offline players. If an offline player in the server's cache has the requested name, the player's UUID is given to the plugin. This step is skipped on proxy servers (BungeeCord, Velocity) because they have no such cache.
3. Check all resolver implementations for fast in-memory mappings. If one has a mapping, it is given to the plugin.
4. Conduct a full lookup using the resolver implementations. This step is skipped if the plugin does not request it.

### Explanation for Developers

It is important to distinguish between the methods of UUIDVault and the methods of the individual resolvers. Broadly, when you call a UUIDVault method, it will initiate a search using the resolvers' corresponding methods.

When you call a `resolveImmediately` method from UUIDVault, it proceeds as folllows:

1. Check online players to see if any player has the specified name or UUID.
2. Check offline players to see if any offline player has the specified name or UUID. Not applicable on proxy servers.
3. Check all resolvers' `resolveImmediately` methods. If any of these find a name or UUID, UUIDVault will immediately return the result to you.

When you call a `resolve` method which returns a CompletableFuture, UUIDVault first conducts steps 1-3. If it finds a name or UUID, you will receive a completed future. Otherwise, there is an additional step:

4. Check and combine the results of resolvers' `resolve` methods which return `CompletableFuture`s. The compound product of these resolvers is returned to you as a single CompletableFuture. The resolvers are free to use IO operations to find a mapping. The resolvers are checked sequentially to save resources; they are not queried in parallel (Otherwise, a call to UUIDVault would trigger a burst of thread creation from multiple resolvers). Thus, once a mapping is found by one resolver, further resolvers are not called.

This process may be simplified accordingly:

```
Your plugin => UUIDVault => {Multiple Resolvers}
```

Note: If UUIDVault is not called from the main thread, and the environment does not support thread-safe access, steps #1 and #2 will simply be skipped.
