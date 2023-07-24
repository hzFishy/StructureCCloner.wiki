# Global
## Logging
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `noLogging` | `boolean` | Choose if you want to log the performed actions, mostly for debugging, if you want to save space and optimize the speed set it to `false` | `true` |
| `detailedLogging` | `boolean` | Only work if `noLogging` is set to `true`, choose if you want to log more details (increase around 2 times the log amount) | `false` |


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
| `removeMCNamespace` | `boolean` | Decide if we remove the default `minecraft:` namespace for vanilla blocks. If set to `true` the scan file will be a little bit bigger | `true` |


# Build


# Dependencies
## DiscordHook
| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `enable` | `boolean` | Decide if DiscordHook is loaded | `false` |
| `webhook` | `string` | The webhook linkw **Required** if `enable` set to `true` | `""` |