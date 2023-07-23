# Required before scanning
The turtle needs fuel to perform actions *(such as move & rotate)*.
By default in scan mode all the slots of the turtle is a `fuel slot`, meaning that it will try to get fuel in those slots.

---

# Submodes
## Scanning methods
| Hollow* | Full Keep* | Full |
| --- | --- | --- |
| Default, doesn't get blocks behind others | Destroy and replace blocks to scan ALL blocks | Destroy ALL blocks, no replacing |

**[Not implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33328824)*

---

# Scan file format
Information about how **StructureCCloner** stores the scan data. 
## File architecture
The scan file result has the following architecture
```lua
{
  chunks = {
    ["1"] = {
      order = 1,
      layers = {
        ["1"] = {
          {nameid, ..., nameid},
          {nameid, ..., nameid},
          ...
          {nameid, ..., nameid}
        },
        ["2"] = {
          {nameid, ..., nameid},
          {nameid, ..., nameid},
          ...
        },
        ...
      }
    },
    ["2"] = {
      ...
    },
    ...
  },
  names = {
    {
      id = "blockid",
      count = 10
    },
    {
      id = "blockid",
      count = 25
    },
    ...
  }
}
```

[Real example (pastebin)](https://pastebin.com/qD0GgJAX) `9Kb, 600l`

With:

![ScanExample_layer1](https://github.com/hzFishy/StructureCCloner/blob/a475c09949048aa17e21c73af72d32517f3d76e8/_wiki/assets/ScanExample_layer1.png)
> Layer 1

![ScanExample_layer2](https://github.com/hzFishy/StructureCCloner/blob/a475c09949048aa17e21c73af72d32517f3d76e8/_wiki/assets/ScanExample_layer2.png)
> Layer 2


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
