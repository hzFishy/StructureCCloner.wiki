# Required before scanning
The turtle needs fuel to perform actions *(such as move & rotate)*.
By default in scan mode all the slots of the turtle is a `fuel slot`, meaning that it will try to get fuel in those slots.

---

# Submodes
*[The following isn't implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33328824)*
## Scanning methods
| Hollow | Full Keep | Full |
| --- | --- | --- |
| Default, doesn't get blocks behind others | Destroy and replace blocks to scan ALL blocks | Destroy ALL blocks, no replacing |

---

# Scan file format
Information about how **StructureCCloner** stores the scan data. 
## File architecture
The scan file result has the following architecture
<details> 
  <summary>Example</summary>

```lua
{
  chunks = {
    ["1"] = {
      order = 1,
      layers = {
        ["1"] = {
          {"data", "data", "data", ..., "data"},
          {"data", "data", "data", ..., "data"},
          ...
          {"data", "data", "data", ..., "data"}
        },
        ["2"] = {
          {"data", "data", "data", ..., "data"},
          {"data", "data", "data", ..., "data"},
          ...
        },
        ...
      }
    },
    ["2"] = {
      ...
    },
    ...
  }
}
```
</details>
<details> 
  <summary>Real example</summary>

```lua
{
  chunks = {
    [ "1" ] = {
      order = 1,
      layers = {
        [ "1" ] = {
          {
            "minecraft:yellow_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:air",
            "minecraft:air",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:blue_wool",
            "minecraft:yellow_wool",
          },
          {
            "minecraft:yellow_wool",
            "minecraft:air",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:air",
            "minecraft:air",
            "minecraft:air",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:grass_block",
            "minecraft:yellow_wool",
          },
        },
      },
    },
  },
}
```
</details>

> The scan result is saved as a lua object (list) for better performance, this is why you can see *unusual* stuff like `[ "1" ]` or `=` instead of `:`

## Global explanation
The scan file result is devided into chunks *(or one chunk if smaller than 16x16)*.
Each chunk is split into layers *(y-axis = height)*.

Each layer contains a list of list, the outer list represents the x-axis, and the inner list represents the z-axis.

The elements inside the inner list represents the blocks, here `"data"`.

## Detailed explanation
`Chunks`
> All scans are split into chunks, the amount of chunks depends of the size of the 3D Zone

> Here `chunks`

`Chunk Id`
> Inside the `chunks` list there is the `ids` of the chunks

> Here `["1"],["2"],...`

`Chunk Order`
> By default the order is the same as the chunk id.
The user can change it by editing the file.
Before building the user can choose to use the order to control in what order the turtle has to build the chunks

> Here `order = 1`

`Layers`
> It contains a list of dictionaries of `layer ids` *(here `["1"],["2"],...`)*, each layer represents a y-level (height).

> Here `layers`

`Inside each layers`
> Inside each layers there is a list of list, the `outer list` represents the x-axis, and the `inner list` represents the z-axis.  
The elements inside the `inner list` represents the blocks id.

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
{"data", "data", "data", ...,"data"}
```
