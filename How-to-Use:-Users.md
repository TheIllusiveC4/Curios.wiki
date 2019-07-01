## Creating a New Curio Type
Mods should be registering their own curio types, but sometimes you may want to register your own.

Go into the config folder and open the `curios-common.toml` file. Edit the `createCurios` value by adding _unique_ identifiers for each curio type you want to create (e.g. "ring"). When Minecraft loads, the identifiers listed here will automatically generate curio types with default settings. At the moment, there is no way to adjust the default settings through this method.

### Language Keys

The default Curio GUI has hovered tooltips that identify the slots using lang file entries. The key format is `curios.identifier.<name>`. If you are not using one of the common curio identifiers included in Curios, you will likely want to make sure that you create a resource pack with the appropriate language key entry in order to format the tooltip correctly.

## Marking Items with Curio Types
Curio item classification relies on the vanilla tag system, customizable by users with data packs. Read more about tags [here](https://minecraft.gamepedia.com/Tag) and data packs [here](https://minecraft.gamepedia.com/Data_pack).
Make sure you are using item tags, and not block tags or any others. In addition, make sure you use the `curios` namespace. So your file's path will look like `data/curios/tags/items`. The tag itself must be the same as the identifier of the curio type you want to classify it to. For instance, `ring.json` if the identifier is **ring**.