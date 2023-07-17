# Full guide Coming soon

---

# Before starting
## Modes
`StructureCCloner` contains multiple modes, each one has submodes for further customization

| Name | Details |
| --- | --- |
| Scan | Scan a given 3D zone and outputs a `file` |
| Build | Builds the 3D zone from a `scan file output` |

More information for each modes [here](#specific-information-for-each-mode).


## Turtle usage
The program is meant to be used with a turtle *(or multiples [when implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33333728))*.

---

## Range of action
The player has to be close to the turtle since the turtle stops all program execution if the chunk where the turtle is is unloaded.

The max distance before unloading a chunk depends of your settings if in singleplayer or the server settings if in multiplayer.

*Resuming tasks after program reboot if it got shut down while running [is planned](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329715)*

---
## User inputs
For each turtle the user has to give:
- the position of the turtle *(`x,y,z` coordinates)*
- the facing direction of the turtle *(`x,-x,z,-z`)*

For each scan or build the user has to give:
- the 2 coordinates points (bottom left & top right) representing the 3D zone *(same as `World Edit` `pos1` and `pos2`)*
<details> 
  <summary>Illustration</summary>

![World Edit pos2 pos2 illustration](https://github.com/hzFishy/StructureCCloner/blob/3af16b8b790dd9166c05cf1520640e00d3b50b95/_wiki/assets/WE_2points3DZone.png)
</details>

*[When implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329687) the player will be able to enter data like `the position and the facing direction of the turtle` in the [`config file`](Config) to avoid re-entering the same data over time.*

**Unexpected behaviour is expected if the inputs are wrong**. The turtle cannot directly get its own 
coordinates and facing direction.

---

## Specific information for each mode
- [Scan](Scan) mode
- [Build](Build) mode

---

## Required actions & knowledge for each mode
What is required before:
- [scanning](Scan#required-before-scanning)
- [building](Build#required-before-building)

---
## Config file
[Here](Config) you can find information on how to use the `config` file.

---

## Dependencies
[Here](Dependencies) you can find extra information concerning what external libraries **StructureCCloner** uses.
