# Please __see [known limitations](https://github.com/hzFishy/StructureCCloner/issues/2)__ before trying any modes

# "Full" Video guide
[Youtube video](https://youtu.be/0eUHVv217yA) for global setup, scanning and building

## Install
Run in terminal `wget run https://raw.githubusercontent.com/hzFishy/StructureCCloner/main/installer.lua` to download the latest version

See [releases](https://github.com/hzFishy/StructureCCloner/releases) for changelogs

## Modes
`StructureCCloner` contains multiple modes, each one has submodes for further customization

| Name | Details |
| --- | --- |
| Scan | Scan a given 3D zone and outputs a `file` that can be uploaded on web|
| Build | Builds the 3D zone from a `scan file output` |


More information for each modes [here](#further-knowledge-for-each-mode).


## Turtle
The program is meant to be used with a **advanced** turtle **with a pickaxe** *(or multiples [when implemented](https://github.com/hzFishy/StructureCCloner/issues/3))*.

---

## Range of action
The player has to be close to the turtle since the turtle stops all program execution if the chunk where the turtle is is unloaded.

The max distance before unloading a chunk depends of your settings if in singleplayer or the server settings if in multiplayer.

*Resuming tasks after program reboot if it got shut down while running [is planned](https://github.com/hzFishy/StructureCCloner/issues/4)*

---

## Required User inputs
### Turtle
**The turtle has to be placed outisde the scan/build zone, aswel as being (if possible) at the same height (bottom layer) and at least one on the left (-1 z). See [example](Scan#example-of-a-setup)**
For each turtle the user has to give in the [config file](Config):
- the position of the turtle *(`x,y,z` coordinates)*
- the facing direction of the turtle *(`x,-x,z,-z`)*

## Scan & build
For each scan or build the user has to give:
- the 2 coordinates points (bottom left & top right) representing the 3D zone *(same as `World Edit` `pos1` and `pos2`)*
<details> 
  <summary>Illustration</summary>

![World Edit pos2 pos2 illustration](https://github.com/hzFishy/StructureCCloner/blob/3af16b8b790dd9166c05cf1520640e00d3b50b95/_wiki/assets/WE_2points3DZone.png)
![World Edit pos1 pos2 illustration 2](https://github.com/hzFishy/StructureCCloner/blob/cdf3db1e50326f14a82a87a4e4894e0306b8bc0b/_wiki/assets/WE_2points3DZone2.png)
</details>

```json
Unexpected behaviour is expected if the inputs are wrong.
The turtle cannot directly get its own coordinates and facing direction
```
*See [known limitations](https://github.com/hzFishy/StructureCCloner/issues/2)*

---

## Miscellaneous
## Logs
At each reboot the turtle removes all previous log files.

Tip: if you don't want to delete a specific log file when rebooting just add `_` at the beginning.

For example if you want to keep `logFileDefault.0.md` rename it to `_logFileDefault.0.md` *(of course you can rename it `_<whatever>`)*

## Discord messages
If you want you can receive messages from the turtle in any Discord channel using Discord Webhooks ! See [details](Dependencies#discordhook-cc)

## Fuel
The accepted fuel items are:
- coal
- charcoal

---

## Global setup
### Turtle default inputs
Be sure to have set the [turtle required parameters](#required-user-inputs)
### Fuel and fuel chests
The turtle needs fuel to move. See `fuelSlots` and `fuelChest` in the [`config file`](Config).
> Note: each mode have its own `fuelSlots` and `fuelChest` config, be sure to set the appropriate ones depending on the mode you choose

> Note 2: It is extremely recommended to place the `fuelChest` close *(not more than a few blocks away)* to the spawn position of the turtle

---

## How-to guide for each mode
- How to [scan](Scan#how-to-scan)
- How to [build](Build#how-to-build)

---

## All knowledge for each mode
- [Scan](Scan) mode
- [Build](Build) mode

---

## Config file
[Here](Config) you can find information on how to use the `config` file.

---

## Dependencies
[Here](Dependencies) you can find extra information concerning what external libraries **StructureCCloner** uses.
