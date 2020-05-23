## Introduction

The main idea of a Future is that it represents an in-progress calculation. The future is *complete* once the value becomes available.

CompletableFuture is a little bit beyond that. In addition to being a Future, it lets you listen to its completion; that is, you may run code once the progress completes.

## Basic Usage

A basic example, in the UUIDVault API, is as follows:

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

Here, the code execution continues once the CompletableFuture is complete. Note that the code inside *may run asynchronously*.

Some APIs should not be accessed asynchronously. If your plugin runs asynchronous tasks, you are responsible for determining thread safety.

If you do not know enough about thread safety, or you need to access an API which is not thread safe (such as the Bukkit API), then you need to *resynchronise* onto your server's main thread. This usually involves using some sort of scheduler.

## Example - Bukkit

In this example we have a UUID. We're going to find the player name which corresponds to that UUID and *then* spawn a Zombie named after the player.

```java
UUID uuid = // some UUID
UUIDVault.get().resolve(uuid).thenAccept((nameOfPlayer) -> {
	// we can't spawn the zombie here because we need to resynchronise first

	Bukkit.getScheduler().runTask(this, () -> { // this is resynchronisation and is very important
		World world = Bukkit.getWorld("world");
		Entity zombie = world.spawnEntity(new Location(world, 0, 0, 0), EntityType.ZOMBIE);
		zombie.setCustomName(nameOfPlayer);
		zombie.setCustomNameVisible(true);
	});
});
```

