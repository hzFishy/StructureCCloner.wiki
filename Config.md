More customisation is planned, see the [project backlog](https://github.com/users/hzFishy/projects/8)

# Global
## Logging
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `noLogging` | `boolean` | Choose if you want to log the performed actions, mostly for debugging, if you want to save space and optimize the speed set it to `true` | `true` |
| `detailedLogging` | `boolean` | Only work if `noLogging` is set to `false`, choose if you want to log more details (increase around 2 times the log amount) | `false` |


# Turtle
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `initposition` | `vector` *(must be integer values)* | The position of the turtle at idle state. Only edit the inside of `vector.new()`, the 3 values represents *(from top to bottom)* the `x`,`y` and `z` coordinates | `0,0,0` |
| `initfacing` | `string`: *(must be one of the following `x`,`-x`,`z` or `-z`)* | The facing direction of the turtle at idle state | `"x"` |


# Scan
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `placeholderBlockIfEmpty` | `string` | The exact `id` (with namespace) of the block to enter in the scan process if the block is "empty" (air) | `"minecraft:air"` |
| `scanfilepreffix` | `string` | The prefix to use in the name of your file | `"GuestUser"` |
| `autoupload` | `boolean` | Decide if the scan file result is automaticly upload to web | `false` |
| `removeMCNamespace` | `boolean` | Decide if we remove the default `minecraft:` namespace for vanilla blocks. If set to `false` the scan file will be a little bit bigger | `true` |
| `showIndexs` | `boolean` | Decide if the index of the `chunks` and `layers` should be *humanly readable* in the scan file. This is useful if you want to find more easily a specific "line/id" to look/edit it | `false` |
| `fuelSlots` | `table` *(the values must be between `1` and `16`)* | A list of one or more integers that define what slots the turtle can use for storing [fuel](Guide#fuel) while scanning. All the slots that isn't a `fuelSlot`  will turn into a `storage block` slot | `{1,2,3}` |
| `fuelChest` | `vector` | The coordinates of the fuel chest with 1 added for the y axis *(if your chest is located at `10,4,20`, enter `10,5,20`)*| `0,0,0` |
| `dropoff` | `boolean` | Define if the turtle has to empty the block slots if all slots are taken (when inventory full) | `false` |
| `dropoffChest` | `vector` | Required if `dropoff` is true. The coordinates of the dropoff chest with 1 added for the y axis (like `fuelChest`). | `0,0,0`|
| `replace_patterns` | `table` *(Format: `{<blockToReplace>, <newBlock>}`)* | Write here all the blocks you want to replace with another. For e.g: if you want to replace dirt with cobblestione, add a new line `{"minecraft:dirt","minecraft:cobblestone"}`| `{}` |
| `ignored_blocks` | `table` | A list of blocks ids, all the blocks inside will be counted as an air block if scanned. `ignored_blocks` bypasses `replace_patterns` | `{}` |


# Build
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `fuelSlots` | `table` *(the values must be between `1` and `16`)* | A list of one or more integers that define what slots the turtle can use for storing [fuel](Guide#fuel) while building. All the slots that isn't a `fuelSlot` will turn into a `storage block` slot | `{1,2,3}` |
| `fuelChest` | `vector` | The coordinates of the fuel chest with 1 added for the y axis *(if your chest is located at `10,4,20`, enter `10,5,20`)*| `0,0,0` |
| `ressourceChestModem` | `vector` | The coordinates of the ressource chest modem with 1 added for the y axis (like `fuelChest`). The modem has to be on (red) and connected to a chest | `0,0,0`|
| `ressourceChestType` | `string` *(The `id` of the block, e.g: `minecraft:dirt`)* | The `id` of the chest where the ressources for building are. If the type/id is incorrect the turtle will not be able to get anything | `minecraft:chest` |
| `replace_patterns` | `table` *(Format: `{<blockToReplace>, <newBlock>}`)* | Write here all the blocks you want to replace with another. For e.g: if you want to replace dirt with cobblestione, add a new line `{"minecraft:dirt","minecraft:cobblestone"}`| `{}` |
| `ignored_blocks` | `table` | A list of blocks ids, all the blocks inside will be counted as an air block if scanned. `ignored_blocks` bypasses `replace_patterns` | `{}` |


# Dependencies
## DiscordHook
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `enable` | `boolean` | Decide if DiscordHook is loaded | `false` |
| `webhook` | `string` | The webhook link **Required** if `enable` set to `true` | `""` |