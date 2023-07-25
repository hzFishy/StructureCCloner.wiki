# Submodes
## Scanning methods
| Hollow* | Full Keep* | Full |
| --- | --- | --- |
| Default, doesn't get blocks behind others | Destroy and replace blocks to scan ALL blocks | Destroy ALL blocks, no replacing |

**[Not implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33328824)*

---

# Required before scanning

- **[Look at the `scan` config parameters](Config#scan)**
- Be sure to have set the [turtle required parameters](Guide#required-user-inputs)
- The turtle needs fuel to perform actions *(such as move & rotate)*.
By default in scan mode not all of the slots of the turtle is a `fuel slot`, meaning that it will try to get fuel in those slots only. You can change this in the `config file`.

---

# How to scan

---

# Scan file format
Information about how **StructureCCloner** stores the scan data.
## File name
The file name is composed of:
- `scanResult_<scanfilepreffix>_<date (format: "%Y-%m-%d_%H-%M-%S")>_<random integer to 9999>`
## File architecture
The scan file result has the following architecture
```lua
{
  chunks = {
    {
      order = 1,
      layers = {
        {
          {nameid, ..., nameid},
          {nameid, ..., nameid},
          ...
          {nameid, ..., nameid}
        },
        {
          {nameid, ..., nameid},
          {nameid, ..., nameid},
          ...
        },
        ...
      }
    },
    {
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

> The scan result is saved as a lua object (table) for better performance, this is why you can see *unusual* stuff like `=` instead of `:` *(json format)*

## Global explanation
The scan file result is devided into chunks *(or one chunk if both `x,z` axes are not exceeding `16` blocks)*.
Each chunk is split into layers *(y-axis = height)*.

Each layer contains a list of list, the outer list represents the x-axis, and the inner list represents the z-axis.

The elements inside the inner list represents the blocks, here `"nameid"`.

## Detailed explanation
## Names
`Block names`
> To save space, each new scanned block data is added in the `names` table, its index represents its "number" *or "id"*

> Here `names`

`For each item data`
> For each scanned block data we store its `id` and how much it is used (`count`)

> __Note:__ the first index will always be the `placeholderBlockIfEmpty` *([see config](Config))*, even if none exists in the scanned volume (its count will be 0)

> __Note 2:__ for the `id`, the default namespace is `minecraft:`, so all minecraft vanilla blocks will not have this prefix *(example: `minecraft:smooth_quartz` turns into `smooth_quartz`)*, other modded blocks will have the fullname *(`modname:blockname`)*

> Here `id` and `count`

### Chunks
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

> Here `order`

`Layers`
> It contains a list of table of `layer ids` *(here `["1"],["2"],...`)*, each layer represents a y-level (height).

> Here `layers`

`Inside each layers`
> Inside each layers there is a list of list, the `outer list` represents the x-axis, and the `inner list` represents the z-axis.  
The elements inside the `inner list` represents the blocks id.

Here the `outer list` is
```lua
{
  {nameid, ..., nameid}, -- inner list
  {nameid, ..., nameid}, -- inner list
   ...                   -- inner list
  {nameid, ..., nameid}  -- inner list
}
```
Here the `inner list` is
```lua
{nameid, ..., nameid}
```
---

## Examples
### Basic

The turtle scanned the following volume (`16x16x2`)

![ScanExample_layer1](https://github.com/hzFishy/StructureCCloner/blob/a475c09949048aa17e21c73af72d32517f3d76e8/_wiki/assets/ScanExample_layer1.png)
> Layer 1

![ScanExample_layer2](https://github.com/hzFishy/StructureCCloner/blob/a475c09949048aa17e21c73af72d32517f3d76e8/_wiki/assets/ScanExample_layer2.png)
> Layer 2

[Result](https://pastebin.com/qD0GgJAX) `9Kb, 600l` *(pastebin)*
> Note: [`showIndexs`](Config#scan) was set to `true`

> Note 2: the `names` table isn't representative of the [actual file architecture](Scan#file-architecture), `count` doesn't show because it wasn't implemented when the test was run

### Multiple chunks
The turtle scanned the following volume (`1x17x1`)

![scanExample_2chunksnotfilled](https://github.com/hzFishy/StructureCCloner/blob/7b29ca04c7df5e38bddd4c1de0269bdd1321950b/_wiki/assets/scanExample_2chunksnotfilled.png)

> The green zone represents the scanned zone

Since one of the `x,z` axes are exceeding `16` blocks, the `1x17x1` volume is splited into 2 sub-volumes, here called `chunks`

> - The 2 yellow blocks represents the start and end points of the `first` chunk
> - The 2 redblocks represents the start and end points of the `second` chunk

[Result](https://pastebin.com/P0FjJ4q3) `1Kb, 76` *(pastebin)*
> Note: [`showIndexs`](Config#scan) was set to `false`
