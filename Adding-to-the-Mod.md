This guide is for 1.16.5

Also while I did write this so that I don't have to google how to add simple things, anyone who wants to contribute to the mod can feel free to do so, as long as it's danmachi-related (probably with a few exceptions).

***

## Making Entities

### 1. Create the entities class
This entails most of what the entity does. For most entities, just create a class under entities named whatever you want it to be called, and then extend one of the different templates, and insert a super filled with all the required parameters (except EntityType and World, which should be grabbed as parameters). The different templates are as follows:

* MonsterBase - This is for any close-combat monsters, similar to things such as zombies and endermen. It has everything needed for biped models, but for more complex ones you'll have to add that in yourself.
* RabbitBase - Any rabbit-type creature.
* GodBase - Used for any gods

For most entities you don't really have to do much after you've extended the class, as everything such as attributes and status increases are handled through config.

### 2. Renderer
Under entities/renderer, for most cases just duplicate the GoblinRenderer class and inside of it change the different references so it fits the form of this:

``` java
@OnlyIn(Dist.CLIENT)
public class [Entity]Renderer extends MobRenderer<[Entity], [ModelClass]>
{
    public [Classname](EntityRendererManager context)
    {
        // Last parameter I think is shadow size?
        super(context, new [ModelClass](0), 1);
    }

    @Override
    public ResourceLocation getTextureLocation([Entity] p_110775_1_)
    {
        return new ResourceLocation(Reference.MODID, "textures/entity/[(snakecase)Entity].png");
    }
}
```

### 3. Registering
Congrats! Now you just have to copy and paste
First go into init/Entities.java and near the start of the class add this:
``` java
public static final RegistryObject<EntityType<[Entity]>> [(In all-caps snakecase)Entity] = createEntity("[(snakecase)Entity]", [Entity]::new, [width], [height], 0x000000, 0xFFFFFF);
```
The final two parameters are for egg colors, but they do nothing at the moment.

After doing this scroll down to the registerEntities method and append this to the end
``` java
EntitySpawnPlacementRegistry.register([(In all-caps snakecase)Entity].get(), EntitySpawnPlacementRegistry.PlacementType.ON_GROUND, Heightmap.Type.WORLD_SURFACE, Soma::checkMobSpawnRules);
```

And as the last thing to do in this class go to the addEntityAttributes method and add this
``` java
event.put([(In all-caps snakecase)Entity].get(), [Entity].createAttributes().build());
```
If you're using the god template however you'll want to put .createGodAttributes().build() instead of .createAttributes().build()

Lastly all you'll need to do is register the renderer by going inside of the ClientEventSubscriber and inside of the onClientSetup method affix this
``` java
RenderingRegistry.registerEntityRenderingHandler(Entities.[(In all-caps snakecase)Entity].get(), [Entity]Renderer::new);
```
And then you're done. Due to the normal spawn-egg-maker-thing not working properly you'll probably want to add a lang key, texture, and model json for "[(snakecase)Entity]_spawn_egg" but that's technically optional.