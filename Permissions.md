## Permissions
|                                        Description |      OP by Default       | Node                             |
|---------------------------------------------------:|:------------------------:|:---------------------------------|
|               Allow the use of the `/home` command | :heavy_multiplication_x: | `GUIHomes.Home`                  |
|    Allow the user to set a limited number of homes |    :heavy_check_mark:    | `GUIHomes.Homes.<Amount>`        |
| Allow the user to set an unlimited number of homes |    :heavy_check_mark:    | `GUIHomes.Homes.unlimited`       |
|            Allow the use of the `/sethome` command | :heavy_multiplication_x: | `GUIHomes.SetHome`               |
|                    Allow the use of certain icons* | :heavy_multiplication_x: | `GUIHomes.Icon.<MaterialName>`   |
|             Allow the use of certain icon groups** | :heavy_multiplication_x: | `GUIHomes.IconGroup.<GroupName>` |

*Individual Icons only need to be assigned via permission when the icon material is part of an existing icon group.

**Icon Groups are specified in the [Languages.yml](Data-Files.md) file.