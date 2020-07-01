If you are a developer using UUIDVault, in most cases you will want users to install UUIDVault as another plugin on the server. When your plugin starts,

## Dependency Checking

UUIDVault does not necessarily need to be installed as a plugin. That means, on Bukkit and Bungee, `depend: [UUIDVault]` is *INSUFFICIENT*. The same is true for @Dependency and whatnot on Sponge and Velocity.

A Class.forName("space.arim.uuidvault.api.UUIDVault") should always be used instead:

```java
boolean findUUIDVault() {
  try {
    Class.forName("space.arim.uuidvault.api.UUIDVault");
    return true;
  } catch (ClassNotFoundException ignored) {
    return false;
  }
```

## Runtime Dependency Downloading

Some plugins download all required dependencies on first run and add them to the classpath as necessary. If this is your plugin, you *may* do the same for UUIDVault. You will need to construct a UUIDVault implementation depending on which platform you're using, and call `setInstance` on it:

```java
UUIDVaultSpigot spigot = new UUIDVaultSpigot(JavaPlugin);
spigot.setInstance();

UUIDVaultBungee bungee = new UUIDVaultBungee(JavaPlugin);
bungee.setInstance();

UUIDVaultSponge sponge = new UUIDVaultSponge(PluginContainer);
sponge.setInstance();

UUIDVaultVelocity velocity = new UUIDVaultVelocity(ProxyServer, Logger);
velocity.setInstance();
```
These classes are outside of the `api` artifact. You will need to add `space.arim.uuidvault:<platform>` as a dependency. Other classes pulled from these artifacts (outside the space.arim.uuidvault.api package) should be considered off-limits. Only the above constructors and `setInstance` methods should be used.