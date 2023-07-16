# Full guide Coming soon

---

# Before starting

## Turtle usage
The program is meant to be used with a turtle *(or multiples [when implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33333728))*.

---
## Range of action
The player has to be close to the turtle since the program stops if the chunk is unloaded.
*Resuming tasks after program reboot if it got shut down while running [is planned](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329715)*

---
## User inputs
For each turtle the user has to give:
- the current position of the turtle
- the facing direction of the turtle

For each scan or build the user has to give:
- the 2 points (bottom left & top right) representing the 3D zone *(same as `World Edit` `pos1` and `pos2`)*.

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
        ],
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
The elements inside the inner list represents the blocks *here, `"data"`.

### Detailed explanation
`Chunks`
> All scans are split into chunks, the amount of chunks depends of the size of the 3D Zone
> Here `"chunks"`

`Id`
> Inside the `chunks` list there is the `id`s of the chunks
> Here `"1"`

`Priority`
> By default the priority is the same as the chunk id.
The user can change it by editing the file.
Before building the user can choose to use the priority to control in what order the turtle has to build the chunks
> Here `1`
Layers
Id
Outer list
Inner list