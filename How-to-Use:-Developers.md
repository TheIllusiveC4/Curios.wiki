## Creating a New Curio Type
Registering new curio types will always happen through the _**CuriosRegistry.getOrRegisterType(String)**_ method. The String parameter is a unique identifier for the curio type. Note that duplicate identifiers across multiple mods will be merged together. It is recommended to use identifiers that are as common and generic as possible for your particular use-case to avoid redundancies.

Call the registration during the **FMLCommonSetupEvent** phase. Registering it any later may result in unwanted behavior.

At the same time, you can call any of these methods on the returned curio type to edit its settings:
* **_icon(ResourceLocation)_**: A valid image to be used for the slot backgrounds for this curio type. This ResourceLocation will automatically be stitched into the texture map, so no extra work regarding that is required on the modder's part.
* **_defaultSize(int)_**: The default number of slots for this curio type. Note that the size can only be added, not subtracted. So if multiple mods try to register different amounts for the same curio type, the higher one will always be accepted. In addition, this is only used to determine the default amount. Each individual player has a separate slot count that can be manipulated.
* **_enabled(boolean)_**: Determines if the curio type is enabled by default. Disabling this will still trigger registration, but players will not be given any slots related to this type at the beginning. This does not guarantee that the player cannot enable slots for this type later on.
* **_hide(boolean)_**: Determines if the slots for this curio type will show up in the default Curios GUI.  

## Marking Items with Curio Types
Curio item classification relies on the vanilla tag system. Read more about tags [here](https://minecraft.gamepedia.com/Tag). You just need to add an appropriate json file to your resources folder.
Make sure you are using item tags, and not block tags or any others. 

In addition, make sure you use the **curios** namespace. So your file's path will look like **data/curios/tags/items**. If you use your own mod's namespace, the tag will not be recognized by the curio registry. The tag itself must be the same as the identifier of the curio type you want to classify it to. For instance, **ring.json** if the identifier is **ring**.

## Using the API
In **_api/CuriosAPI.class_**, you'll find several helper methods to manipulate player curio slots in a variety of ways. This includes enabling/disabling types (global and per-player), manipulating curio types, and adding/removing slots for particular types per player.