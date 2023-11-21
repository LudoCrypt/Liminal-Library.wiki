# Chunk Generators
### What?
You may ask, absolutely theoretical crowd associate.

A chunk generator is what is responsible for actually generating the terrain of your world.
In limlib, they are generally used as maze builders, or placing nbt files with a little more control than what structure generation does.

## Creating a Chunk Generator
To create a chunk generator, it's as easy as making a class which extends `LiminalChunkGenerator`, or if you want to use nbt's, `AbstractNbtChunkGenerator`. Here is an example of an nbt chunk generator.

```java
public class LevelZeroChunkGenerator extends AbstractNbtChunkGenerator {

	public static final Codec<LevelZeroChunkGenerator> CODEC = RecordCodecBuilder.create((instance) -> {
		return instance.group(BiomeSource.CODEC.fieldOf("biome_source").stable().forGetter((chunkGenerator) -> {
			return chunkGenerator.populationSource;
		}), NbtGroup.CODEC.fieldOf("nbt_group").stable().forGetter((chunkGenerator) -> {
			return chunkGenerator.nbtGroup;
		})).apply(instance, instance.stable(LevelZeroChunkGenerator::new));
	});

	public LevelZeroChunkGenerator(BiomeSource biomeSource) {
		super(biomeSource, createGroup());
	}

	public LevelZeroChunkGenerator(BiomeSource biomeSource, NbtGroup group) {
		super(biomeSource, group);
	}

	public static NbtGroup createGroup() {
		return NbtGroup.Builder.create(MyRegistrar.MY_WORLD_ID)
				.with("level_zero_default", 1, 7)
				.with("level_zero_bottom", "level_zero_bottom_a", "level_zero_bottom_b", "level_zero_bottom_extra")
				.with("level_zero_top")
				.build();
	}

	@Override
	protected Codec<? extends ChunkGenerator> getCodec() {
		return CODEC;
	}

	@Override
	public CompletableFuture<Chunk> populateNoise(ChunkRegion region, ChunkStatus targetStatus, Executor executor, ServerWorld world, ChunkGenerator generator, StructureTemplateManager structureTemplateManager, ServerLightingProvider lightingProvider, Function<Chunk, CompletableFuture<Either<Chunk, ChunkHolder.Unloaded>>> fullChunkConverter, List<Chunk> chunks, Chunk chunk) {
		return CompletableFuture.completedFuture(chunk);
	}

	@Override
	public int getChunkDistance() {
		return 1;
	}

	@Override
	public int getWorldHeight() {
		return 384;
	}

	@Override
	public int getSeaLevel() {
		return 0;
	}

	@Override
	public int getMinimumY() {
		return 0;
	}

	@Override
	public void method_40450(List<String> list, RandomState randomState, BlockPos pos) {}

}
```

Now all of this might seem like a lot, but there's only a few things you really need to know! We're going to explain every method here and what it does and how you might need to use it.

`populateNoise` is called on the generation of every chunk, and is responsible for generating the terrain. If you were to boot up the game now, your world would be empty! This is because we're not doing anything to the chunk.

Now let's see what we can do with nbt's! If you don't know, nbt files are minecraft's way of storing structures. You can make these using a structure block, simply build your structure, place a structure block, figure out the right bounds, and click save! These are saved in the world folder, under 'generated' subfolder. If you want to look at the inside of your nbt, See [Nbt Explorer.](https://github.com/jaquadro/NBTExplorer/releases)

Now to actually use these in our code, we first need to look at the `createGroup` method, and what an NbtGroup is. An NbtGroup here is a container for every nbt your chunk generator should want to use, as well as sorting them into categories when applicable. Say you had a few different kinds of pieces, for example in a maze, you'd need 5 different types of pieces. A ╻ piece, A ┏ piece, A ┳ piece, A ━ piece, and A ╋ piece. Every piece in a maze can be made up with these five patterns using rotations if necessary. To have variation, you'd want multiple different builds of this same piece but with slightly different stuff on it! An NbtGroup lets us streamline this! In the NbtGroup builder, using the `with` function lets you add a 'group' with a list of entries. 