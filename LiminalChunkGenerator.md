# Chunk Generators
### What?
You may ask, absolutely theoretic crowd associate.

A chunk generator is what is responsible for actually generating the terrain of your world.
In limlib, they are generally used as maze builders, or randomly picking structures from a pool and using them
to build the world.

## Creating a Chunk Generator
To create a chunk generator, it's as easy as making a class which extends AbstractNbtChunkGenerator, which can be done
more or less like so (with a bit of boilerplate):

```java
public class LevelZeroChunkGenerator extends AbstractNbtChunkGenerator {

	public static final Codec<LevelZeroChunkGenerator> CODEC = RecordCodecBuilder.create((instance) -> {
		return instance.group(BiomeSource.CODEC.fieldOf("biome_source").stable().forGetter((chunkGenerator) -> {
			return chunkGenerator.biomeSource;
		})).apply(instance, instance.stable(LevelZeroChunkGenerator::new));
	});

	public LevelZeroChunkGenerator(BiomeSource source) {
		super(source, getNbtGroup());
	}

	public static NbtGroup getNbtGroup() {
		return NbtGroup.Builder.create(BackroomsDimensions.LEVEL_ZERO_ID).build();
	}
	
	@Override
	public CompletableFuture<Chunk> populateNoise(ChunkRegion chunkRegion, ChunkStatus targetStatus, Executor executor,
												  ServerWorld world, ChunkGenerator generator, StructureTemplateManager structureTemplateManager,
												  ServerLightingProvider lightingProvider, Function<Chunk, CompletableFuture<Either<Chunk,
			ChunkHolder.Unloaded>>> fullChunkConverter, List<Chunk> chunks, Chunk chunk) {
		BlockPos start = chunk.getPos().getStartPos();
		
		return CompletableFuture.completedFuture(chunk);
	}

	// Ignore the boilerplate

	@Override
	protected Codec<? extends ChunkGenerator> getCodec() {
		return CODEC;
	}

	@Override
	public int getWorldHeight() {
		return 96;
	}

	@Override
	public int getSeaLevel() {
		return 0;
	}

	@Override
	public int getMinimumY() {
		return 0;
	}

}
```

Has the boilerplate scared you away yet? Don't worry, this is the last time you'll have to endure it (for now).

Right now, the method we're going to focus on is populateNoise. It is called on the generation of every chunk,
and is responsible for generating the terrain. If you were to boot up the game now, your dimension would be working
(assuming you followed the part on registering your dimension), but it'd be empty, *empty void for millions of kilometres on end,* ***a true liminal space***.

But you surely want something more exciting, so lets continue.

## Creating a custom structure and adding it to the world.

### WIP, my hand got tired :(

***
Written by Clomclem