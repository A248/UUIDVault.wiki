To make a resolver implementation, implement the `UUIDResolution` interface. This is very similar to UUIDVault's methods but the specifications are slightly different. **Please take care and read the javadoc for the entire UUIDResolution class, and then for each method.**

After you have implemented the interface, you need to *register your implementation*. Just call UUIDVault#register(UUIDResolution, Class, byte, String). You will need to pass:

1. Your resolver
2. Your main plugin class. (you cannot have more than 1 resolver per plugin)
3. A byte-based default priority for your resolver
4. An optional user friendly name (your plugin's name is recommended)

**NOTICE**: *You should NOT query the Mojang API in your implementation.* If every resolver did this, the server would send several failed requests to the API and incur rate-limiting.

Also, you do not need to lookup the name or uuid from the collection of online players or by using Bukkit.getPlayer – UUIDVault does this automatically.

**Main class**

This is not the instance of your plugin. It is your plugin's class, e.g. `MyPlugin.class`

**Priorities**

In the future, if server admins desire, they will be able to configure the priority of their resolvers. If not configured, the default priority would be used.

*Higher-priority resolvers are called first.* Currently, the default priority is all that matters, and there is no way to change priorities. If you don't know which default priority to use, `UUIDVaultPriority.NORMAL` is fine.

**Optional Display Name**

This may be used in the future when displayed to server admins. It's recommended to use the unique name of your plugin.

**Example for Spigot**

```java
public class MyPlugin extends JavaPlugin {
  public void onEnable() {
    // Notice we use "MyPlugin.class" and NOT "this"
    UUIDVault.get().register(new MyResolver(), MyPlugin.class, UUIDVaultPriority.NORMAL, "MyResolverPlugin");
  }
}

public class MyResolver implements UUIDResolution {
  // implement!
}
```