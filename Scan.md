# Submodes
## Scanning methods
| Hollow* | Full Keep* | Full |
| --- | --- | --- |
| Default, doesn't get blocks behind others | Destroy and replace blocks to scan ALL blocks | Destroy ALL blocks, no replacing |

**[Not implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33328824)*

---

# Setup
**Before going any further you must have followed the [global setup](Guide#global-setup)**
> Extra note: You can enable `DiscordHook` so you will be notified of what is happening in game inside Discord ! [See config](Config#discordhook)

- See [Global setup](Guide#global-setup)
- **[Look at the `scan` config parameters](Config#scan)**

---
## Example of a setup
![image](https://github.com/hzFishy/StructureCCloner/assets/84443782/06bd1600-c244-4f35-ae14-9611927d5ef1)
- `blue` the fuel chest (the small square represents the fuel chest coords that were given in the config file)
- `red` the drop off chest (the small square represents the drop off chest coords that were given in the config file)
- `green` the zone where the scan will be
- `yellow` the turtle
---
# How to scan
1. **See [known limitations](https://github.com/hzFishy/StructureCCloner/issues/2) ⚠️**
1. **Do [setup](#setup)**
1. **Start the turtle**
2. **Select `scan` mode**
3. **Enter the required inputs**
   > Start & End vector points *([How to choose](Guide#turtle) , [Examples](#basic))*
4. **Select a submode**
   > See [Submodes](#submodes)
5. **Let the scan run and finish**
6. At the end *(if [`autoupload`](Config#scan) is false)* a [prompt](Demos-&-Screens#finish) will appear asking if you want to upload your scan file result file to the StrcutureCCloner web storage or pastebin.

---

# Examples
## Basic

The turtle scanned the following volume (`4x3x2`) (`x*y*z`)
- **Layers:** 1,2 & 3

![Example_Basic_l1](https://github.com/hzFishy/StructureCCloner/blob/e18d4b48d3fa9b76c3a4b28dc43a9f0813913179/_wiki/assets/Examples/Example_Basic_l1.png)
![Example_Basic_l2](https://github.com/hzFishy/StructureCCloner/blob/e18d4b48d3fa9b76c3a4b28dc43a9f0813913179/_wiki/assets/Examples/Example_Basic_l2.png)
![Example_Basic_l3](https://github.com/hzFishy/StructureCCloner/blob/e18d4b48d3fa9b76c3a4b28dc43a9f0813913179/_wiki/assets/Examples/Example_Basic_l3.png)

- **Axis:** `x`: red, `y`: green & `z`: blue 

![Example_Basic_axes](https://github.com/hzFishy/StructureCCloner/blob/6844967362c4af7648a514431a81379446fa9919/_wiki/assets/Examples/Example_Basic_axes.png)

- **Given inputs :** start & end

![Example_Basic_pos1](https://github.com/hzFishy/StructureCCloner/blob/ade9e91f3eed623972f4ec45ff509e6f852206b7/_wiki/assets/Examples/Example_Basic_pos1.png)
![Example_Basic_pos2](https://github.com/hzFishy/StructureCCloner/blob/ade9e91f3eed623972f4ec45ff509e6f852206b7/_wiki/assets/Examples/Example_Basic_pos2.png)

[Result *(pastebin)*](https://pastebin.com/YXR8YAH4) `1.06 Kb, 80l` 
> Note: [`showIndexs`](Config#scan) was set to `false`

## Small house

**Screens**

![Example_maison1_build_1](https://github.com/hzFishy/StructureCCloner/blob/main/_wiki/assets/Examples/Example_maison1_build_1.png)
![Example_maison1_build_2](https://github.com/hzFishy/StructureCCloner/blob/main/_wiki/assets/Examples/Example_maison1_build_2.png)

[Result *(pastebin)*](https://pastebin.com/CR0xTeSd) `4.72 Kb, 322l` 
> Note: [`showIndexs`](Config#scan) was set to `false`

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
**Chunks**
> The 3D Zone (or volume) in where the turtle is going to scan all blocks

> Here `chunks`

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