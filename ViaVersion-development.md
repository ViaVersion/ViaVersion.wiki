## Creating a protocol for a new major version
Here's a template to be copied when creating new protocol transformers for the very latest (!) Minecraft version.

### Main protocol class
```java
import com.viaversion.viaversion.api.connection.UserConnection;
import com.viaversion.viaversion.api.data.MappingData;
import com.viaversion.viaversion.api.data.MappingDataBase;
import com.viaversion.viaversion.api.protocol.AbstractProtocol;
import com.viaversion.viaversion.api.rewriter.EntityRewriter;
import com.viaversion.viaversion.api.rewriter.ItemRewriter;
import com.viaversion.viaversion.data.entity.EntityTrackerBase;
import com.viaversion.viaversion.rewriter.SoundRewriter;
import com.viaversion.viaversion.rewriter.StatisticsRewriter;
import com.viaversion.viaversion.rewriter.TagRewriter;

// Replace the package, Protocol1_yTo1_x, ClientboundPacketsOld, ClientboundPacketsNew, ServerboundPacketsOld, ServerboundPacketsNew, Entity1_zTypes, and the mappings versions
// e.g. 1.20 clients on 1.19.1/2 servers = Protocol1_20To1_19_1 with ClientboundPackets1_19_1, ClientboundPackets1_19_1, ServerboundPackets1_19_1, ServerboundPackets1_19_1
public final class Protocol1_yTo1_x extends AbstractProtocol<ClientboundPacketsOld, ClientboundPacketsNew, ServerboundPacketsOld, ServerboundPacketsNew> {

    public static final MappingData MAPPINGS = new MappingDataBase("1.x", "1.y"); // e.g. "1.19", "1.20"
    private final EntityPackets entityRewriter = new EntityPackets(this);
    private final InventoryPackets itemRewriter = new InventoryPackets(this);

    public Protocol1_yTo1_x() {
        // Passing the class types into the super constructor is needed for automatic packet type id remapping, but can otherwise be omitted
        super(ClientboundPacketsOld.class, ClientboundPacketsNew.class, ServerboundPacketsOld.class, ServerboundPacketsNew.class);
    }

    @Override
    protected void registerPackets() {
        super.registerPackets();

        // Add, remove, or rename tags here if needed
        final TagRewriter<ClientboundPacketsOld> tagRewriter = new TagRewriter<>(this);
        tagRewriter.registerGeneric(ClientboundPacketsOld.TAGS); // Registers the renames etc. as well as registry type id changes

        // Registers sound id changes
        final SoundRewriter<ClientboundPacketsOld> soundRewriter = new SoundRewriter<>(this);
        soundRewriter.register1_19_3Sound(ClientboundPacketsOld.SOUND);
        soundRewriter.registerSound(ClientboundPacketsOld.ENTITY_SOUND);

        // Registers registry type id changes as well as stat id changes if also included in the json mappings
        new StatisticsRewriter<>(this).register(ClientboundPacketsOld.STATISTICS);

        // Uncomment if an existing type changed serialization format. Mappings for argument type keys can also be defined in mapping files
        /*final CommandRewriter1_z<ClientboundPacketsOld> commandRewriter = new CommandRewriter1_z<ClientboundPacketsOld>(this) {
            @Override
            public void handleArgument(final PacketWrapper wrapper, final String argumentType) throws Exception {
                if (argumentType.equals("minecraft:abc")) {
                    // New argument
                    wrapper.write(Type.INT, 0);
                } else {
                    super.handleArgument(wrapper, argumentType);
                }
            }
        }.registerDeclareCommands1_19(ClientboundPacketsOld.DECLARE_COMMANDS);*/
    }

    @Override
    protected void onMappingDataLoaded() {
        super.onMappingDataLoaded(); // Calls load methods on rewriters

        // Uncomment this if the entity types enum has been newly added specificly for this Protocol
        // Entity1_zTypes.initialize(this);

        // Uncomment if a new particle was added = ids shifted; requires a new Types_ class copied from the last
        /*Types1_19_4.PARTICLE.filler(this)
                .reader("block", ParticleType.Readers.BLOCK)
                .reader("block_marker", ParticleType.Readers.BLOCK)
                .reader("dust", ParticleType.Readers.DUST)
                .reader("falling_dust", ParticleType.Readers.BLOCK)
                .reader("dust_color_transition", ParticleType.Readers.DUST_TRANSITION)
                .reader("item", ParticleType.Readers.VAR_INT_ITEM)
                .reader("vibration", ParticleType.Readers.VIBRATION)
                .reader("sculk_charge", ParticleType.Readers.SCULK_CHARGE)
                .reader("shriek", ParticleType.Readers.SHRIEK);*/
    }

    @Override
    public void init(final UserConnection user) {
        // Register the entity tracker - used for entity id/metadata rewriting AND for tracking world data sent to the client (then used for chunk data rewriting)
        addEntityTracker(user, new EntityTrackerBase(user, Entity1_zTypes.PLAYER)); // e.g. Entity1_19Types, being the NEW type
    }

    // Overriding these three methods is important as they are relied on various rewriter classes
    @Override
    public MappingData getMappingData() {
        return MAPPINGS;
    }

    @Override
    public EntityPackets getEntityRewriter() {
        return entityRewriter;
    }

    @Override
    public InventoryPackets getItemRewriter() {
        return itemRewriter;
    }

    @Override
    public ServerboundPacketsOld configurationAcknowledgedPacket() {
        return ServerboundPacketsOld.CONFIGURATION_ACKNOWLEDGED;
    }
}
```

### Item and block handling
```java
import com.viaversion.viaversion.api.type.Type;
import com.viaversion.viaversion.rewriter.BlockRewriter;
import com.viaversion.viaversion.rewriter.ItemRewriter;

// Replace the package, Protocol1_yTo1_x, ClientboundPacketsOld, ServerboundPacketsNew, Chunk1_zType, RecipeRewriter1_z
public final class InventoryPackets extends ItemRewriter<ClientboundPacketsOld, ServerboundPacketsNew, Protocol1_yTo1_x> {

    public InventoryPackets(final Protocol1_yTo1_x protocol) {
        super(protocol, Type.ITEM1_20_2, Type.ITEM1_20_2_VAR_INT_ARRAY);
    }

    @Override
    public void registerPackets() {
        // Register block and block state id changes
        // Other places using block state id mappings: Spawn particle, entity metadata, entity spawn (falling blocks)
        // Tags and statistics use block ids
        final BlockRewriter<ClientboundPacketsOld> blockRewriter = new BlockRewriter<>(protocol, Type.POSITION1_14);
        blockRewriter.registerBlockAction(ClientboundPacketsOld.BLOCK_ACTION);
        blockRewriter.registerBlockChange(ClientboundPacketsOld.BLOCK_CHANGE);
        blockRewriter.registerVarLongMultiBlockChange1_20(ClientboundPacketsOld.MULTI_BLOCK_CHANGE);
        blockRewriter.registerEffect(ClientboundPacketsOld.EFFECT, 1010, 2001);
        blockRewriter.registerChunkData1_19(ClientboundPacketsOld.CHUNK_DATA, Chunk1_zType::new); // e.g. Chunk1_18Type
        blockRewriter.registerBlockEntityData(ClientboundPacketsOld.BLOCK_ENTITY_DATA);

        // Registers item id changes
        // Other places using item ids are entity metadata, tags, statistics, effect
        registerSetCooldown(ClientboundPacketsOld.COOLDOWN);
        registerWindowItems1_17_1(ClientboundPacketsOld.WINDOW_ITEMS);
        registerSetSlot1_17_1(ClientboundPacketsOld.SET_SLOT);
        registerAdvancements1_20(ClientboundPacketsOld.ADVANCEMENTS);
        registerEntityEquipmentArray(ClientboundPacketsOld.ENTITY_EQUIPMENT);
        registerClickWindow1_17_1(ServerboundPacketsNew.CLICK_WINDOW);
        registerTradeList1_19(ClientboundPacketsOld.TRADE_LIST);
        registerCreativeInvAction(ServerboundPacketsNew.CREATIVE_INVENTORY_ACTION, Type.FLAT_VAR_INT_ITEM);
        registerWindowPropertyEnchantmentHandler(ClientboundPacketsOld.WINDOW_PROPERTY);
        registerSpawnParticle1_19(ClientboundPacketsOld.SPAWN_PARTICLE);

        // e.g. RecipeRewriter1_20_2, rewrites items
        new RecipeRewriter1_z<>(protocol).register(ClientboundPacketsOld.DECLARE_RECIPES);
        // OR do this if serialization of recipes changed and override the relevant method. Add new serializers to RecipeRewriter, or extend the last one for changes
        // new RecipeRewriter1_z<ClientboundPacketsOld>(this) {}.register(ClientboundPacketsOld.DECLARE_RECIPES);
    }
}
```

### Entity handling
```java
import com.viaversion.viaversion.api.minecraft.entities.EntityType;
import com.viaversion.viaversion.api.protocol.remapper.PacketHandlers;
import com.viaversion.viaversion.api.type.Type;
import com.viaversion.viaversion.rewriter.EntityRewriter;

// Replace the package, Protocol1_yTo1_x, ClientboundPacketsOld, Entity1_zTypes, Types1_z
public final class EntityPackets extends EntityRewriter<ClientboundPacketsOld, Protocol1_yTo1_x> {

    public EntityPackets(final Protocol1_yTo1_x protocol) {
        super(protocol);
    }

    @Override
    public void registerPackets() {
        // Tracks entities, applies metadata rewrites registered below, untracks entities
        registerTrackerWithData1_19(ClientboundPacketsOld.SPAWN_ENTITY, Entity1_zTypes.FALLING_BLOCK);
        registerMetadataRewriter(ClientboundPacketsOld.ENTITY_METADATA, /*Types1_old.METADATA_LIST, */Types1_z.METADATA_LIST); // Specify old and new metadata list if changed
        registerRemoveEntities(ClientboundPacketsOld.REMOVE_ENTITIES);

        // TODO Redo join, respawn; add registry data 
        //   Make sure to register registry trackers
        protocol.registerClientbound(ClientboundPacketsOld.JOIN_GAME, new PacketHandlers() {
            @Override
            public void register() {
                map(Type.INT); // Entity id
                map(Type.BOOLEAN); // Hardcore
                map(Type.UNSIGNED_BYTE); // Gamemode
                map(Type.BYTE); // Previous Gamemode
                map(Type.STRING_ARRAY); // World List
                map(Type.NBT); // Dimension registry
                map(Type.STRING); // Dimension key
                map(Type.STRING); // World
                handler(dimensionDataHandler()); // Caches dimensions to access data like height later
                handler(biomeSizeTracker()); // Tracks the amount of biomes sent for chunk data
                handler(worldDataTrackerHandlerByKey()); // Tracks world height and name for chunk data and entity (un)tracking
            }
        });

        protocol.registerClientbound(ClientboundPacketsOld.RESPAWN, new PacketHandlers() {
            @Override
            public void register() {
                map(Type.STRING); // Dimension
                map(Type.STRING); // World
                handler(worldDataTrackerHandlerByKey()); // Tracks world height and name for chunk data and entity (un)tracking
            }
        });
    }

    @Override
    protected void registerRewrites() {
        // Uncomment if metatype classes changed
        /*filter().handler((event, meta) -> {
            int id = meta.metaType().typeId();
            if (id >= SomeAddedIndex) {
                id++;
            }
            meta.setMetaType(Types1_20_2.META_TYPES.byId(id));
        });*/

        // Registers registry type id changes
        registerMetaTypeHandler(Types1_z.META_TYPES.itemType, Types1_z.META_TYPES.blockStateType, Types1_z.META_TYPES.optionalBlockStateType, Types1_z.META_TYPES.particleType);

        // Minecarts are special
        filter().filterFamily(Entity1_19_4Types.MINECART_ABSTRACT).index(11).handler((event, meta) -> {
            final int blockState = meta.value();
            meta.setValue(protocol.getMappingData().getNewBlockStateId(blockState));
        });
    }

    @Override
    public void onMappingDataLoaded() {
        // IF ENTITY TYPES CHANGED: Automatically map entity id changes AFTER entity ids have been loaded
        mapTypes();
    }

    @Override
    public EntityType typeFromId(final int type) {
        return Entity1_zTypes.getTypeFromId(type);
    }
}
```