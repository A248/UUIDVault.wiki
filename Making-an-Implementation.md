To make an implementation, implement the `UUIDResolution` interface. This is very similar to UUIDVault's methods but the specifications are slightly different.

**Please take care and read the javadoc for the entire class, and then for each method.**

The `#update(UUID, String, boolean)` method will be called if mutual updating is enabled in the config.yml. It is optional and will always be run asynchronously.

After you have implemented the interface, you need to *register your implementation*. Just call UUIDVault#register(UUIDResolution, JavaPlugin). You will need to provide the instance of your plugin as a parameter.