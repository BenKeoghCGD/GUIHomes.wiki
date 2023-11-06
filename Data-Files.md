## Data Files
### Contents
1. [Plugin Configuration (Config.yml)](#Config.yml)
2. [Homes Configuration (Homes.yml)](#Homes.yml)
3. [Message Configuration (Language.yml)](#Language.yml)

### Config.yml
| Configuration Section | Description                                                                                                                                |  Value  |                          Example                          |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------|:-------:|:---------------------------------------------------------:|
| `defaults`            | This section defines what behaviour is applied to non-permission users; AKA the default functionality of the plugin.                       |         |                                                           |
| `defaults.maxHomes`   | This variable defines how many homes players can set without any extra permissions.                                                        | Integer |                             2                             |
| `Icons`               | This section defines the materials the plugin will utilise for GUI icons.                                                                  |         |                                                           |
| `Icons.Materials`     | This is a list of [Material Names](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) that can be used by groups and icons |  List   | `- GRASS_BLOCK` <br/> `- IRON_BLOCK` <br/> `- GOLD_BLOCK` |
| `Icons.Groups`        | This is a list of "groups". Groups are lists of icons from the `Icons.Materials` section, which are to be permission-locked.               |  List   |   `Owner:` <br/> `- ...` <br/> `- ...` <br/> `VIP: []`    |

### Homes.yml
Its honestly best you leave this file to do its thing, and only utilise this documentation when ABSOLUTELY necessary.

So somethings gone wrong? At the top of the YAML file, you'll locate an example of how a home is saved;
```yaml
homes:
  exampleUUID-someothernumbers-nstuff:
  - name;world:x:y:z:pitch:yaw:MATERIAL
  - example;world:0:0:0:-90:33:GRASS_BLOCK
```
Provided your homes are all formatted as such, your homes should all work as anticipated (and, yes, i know! such beautiful formatting. The format will be changed one day - that day isn't today)

### Language.yml
I honestly don't anticipate any support being needed here, but heres the key points:
- Color codes work using '&' followed by the color code
- Color codes DO NOT WORK inside home names
- Placeholders that work:
  - %PLAYER% - Only in `Commands.Home.Other` and `GUI.Homes.Title.Other`
  - %HOME% - Only in `Teleport`, `GUI.Homes.Icons.Name` and `GUI.Edit.Title`
  - %HOME_X% - Only in `GUI.Homes.Icons.Lore`
  - %HOME_Y% - Only in `GUI.Homes.Icons.Lore`
  - %HOME_Z% - Only in `GUI.Homes.Icons.Lore`
- Gradients work using LEGACY FORMAT ONLY