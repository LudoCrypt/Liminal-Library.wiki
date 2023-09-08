# Registrar
The registrar allows you to manually add and edit datapack registries before Minecraft loads them.
## Use
To get started, find your quilt.mod.json and add the following to your entrypoints block:
```json
"entrypoints": {
	"limlib:registrar": "net.myname.modid.MyRegistrar"
}
```
Of course, replace the entry with the actual path to your class.

At that class, it should look something like this:
```java
public class MyRegistrar implements LimlibRegistrar {

	@Override
	public void registerHooks() {
	}

}
```

Register _hooks?!_ What's a hook?! Good question hypothetical audience member. In this method, you can add a 'hook' to modify a registry. For example, if you had some biomes you wanted to register outside of using json, heres what that might look like.
```java
public class MyRegistrar implements LimlibRegistrar {

	@Override
	public void registerHooks() {
		LimlibRegistryHooks.hook(RegistryKeys.BIOME, (infoLookup, registryKey, registry) -> {
			HolderProvider<PlacedFeature> features = infoLookup.lookup(RegistryKeys.PLACED_FEATURE).get().getter();
			HolderProvider<ConfiguredCarver<?>> carvers = infoLookup.lookup(RegistryKeys.CONFIGURED_CARVER).get().getter();

			registry.register(MyBiomes.MY_BIOME, MyBiome.create(features, carvers), Lifecycle.stable());
		});
	}

}
```
The `LimlibRegistryHooks#hook` method takes in two parameters: The registry key of the registry you want to modify; then The actual hook. This hook has three parameters: first The registry lookup of everything vanilla's registered in code; The registry key you're hooking into; and The actual registry itself. Note that this is called _before_ that registry is filled up.