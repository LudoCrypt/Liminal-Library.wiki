# Dimension Registration
In limlib, registering a dimension has never been easier! First, get familiar with the [Registrar.](https://github.com/LudoCrypt/Liminal-Library/wiki/Registrar#use) Then come back.
## Limlib World
To create a new dimension, you have to register a `LimlibWorld` inside your registrar class. Which might look something like this:
```java
public class MyRegistrar implements LimlibRegistrar {

	public static final LimlibWorld MY_WORLD =
	new LimlibWorld(
	() -> new DimensionType(...),
	(registry) -> 
		new DimensionOptions(
			registry.get(RegistryKeys.DIMENSION_TYPE)
			.getHolder(RegistryKey
				.of(RegistryKeys.DIMENSION_TYPE, new Identifier("modid:myworld")))
			.get(),
		new MyChunkGenerator(
			new FixedBiomeSource(registry
						.get(RegistryKeys.BIOME)
						.getHolder(MyBiomes.MY_BIOME)
						.get())
	)));

	@Override
	public void registerHooks() {
		...
		LimlibWorld.LIMLIB_WORLD.register(
			RegistryKey.of(LimlibWorld.LIMLIB_WORLD_KEY, new Identifier("modid:myworld")),
			MY_WORLD,
			Lifecycle.stable()
		)
	}

}
```
Of course edit these to your own specifications, your own dimension type, biome source, chunk generator etc.