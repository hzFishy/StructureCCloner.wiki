# Full guide Coming soon

---

# Before starting

## Turtle usage
The program is meant to be used with a turtle *(or multiples [when implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33333728))*.

---
## Range of action
The player has to be close to the turtle since the turtle stops all program execution if the chunk where the turtle is is unloaded.

The max distance before unloading the chunk depends of your settings if in singleplayer or the server settings if in multiplayer.

*Resuming tasks after program reboot if it got shut down while running [is planned](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329715)*

---
## User inputs
For each turtle the user has to give:
- the current position of the turtle
- the facing direction of the turtle

For each scan or build the user has to give:
- the 2 points (bottom left & top right) representing the 3D zone *(same as `World Edit` `pos1` and `pos2`)*
<details> 
  <summary>Illustration</summary>

![World Edit pos2 pos2 illustration](https://github.com/hzFishy/StructureCCloner/blob/3af16b8b790dd9166c05cf1520640e00d3b50b95/_wiki/assets/WE_2points3DZone.png)
</details>

*[When implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329687) the player will be able to enter data like `the current position and the facing direction of the turtle` in the config file to avoid re-entering the same data over time.*

**Unexpected behaviour is expected if the inputs are wrong**. The turtle cannot directly get its own 
coordinates and facing direction.

---
## Scan file format
Information about how **StructureCCloner** stores the scan data. 
### File architecture
The scan file result has the following architecture
```lua
{
  "chunks": {
    "1": {
      "priority": 1,
      "layers": {
        "1": {
          {"data", "data", "data", ..., "data"},
          {"data", "data", "data", ..., "data"},
          ...
          {"data", "data", "data", ..., "data"}
        },
        "2": {
          {"data", "data", "data", ..., "data"},
          {"data", "data", "data", ..., "data"},
          ...
        },
        ...
      }
    },
    "2": {
      ...
    },
    ...
  }
}

```
### Global explanation
The scan file result is devided into chunks *(or one chunk if smaller than 16x16)*.
Each chunk is split into layers *(y-axis = height)*.

Each layer contains a list of list, the outer list represents the x-axis, and the inner list represents the z-axis.

The elements inside the inner list represents the blocks, here `"data"`.

### Detailed explanation
`Chunks`
> All scans are split into chunks, the amount of chunks depends of the size of the 3D Zone

> Here `"chunks"`

`Chunk Id`
> Inside the `chunks` list there is the `ids` of the chunks

> Here `"1","2",...`

`Chunk Priority`
> By default the priority is the same as the chunk id.
The user can change it by editing the file.
Before building the user can choose to use the priority to control in what order the turtle has to build the chunks

> Here `"priority" : 1`

`Layers`
> It contains a list of dictionaries of `layer ids` *(here `"1","2"2,...`)*, each layer represents a y-level (height).

> Here `"layers"`

`Inside each layers`
> Inside each layers there is a list of list, the `outer list` represents the x-axis, and the `inner list` represents the z-axis.  
The elements inside the `inner list` represents the blocks.

Here the `outer list` is
```lua
{
   inner list,
   inner list,
   ...,
   inner list,
}
```
Here the `inner list` is
```lua
{
   "data",
   "data",
   "data",
   ...,
   "data"
}
```

---
