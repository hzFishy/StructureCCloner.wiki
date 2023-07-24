# Required before building
- **[Look at the config parameters](Config#build)**
- Be sure to have set the [turtle required parameters](Guide#required-user-inputs)
- The turtle needs fuel to perform actions *(such as move & rotate)*.

[See fuel slots](#fuel-slots)

## Building blocks source

The turtle needs to know where to get the needed building blocks.

[See building ressources](#building-ressources)

---

# How to build

---

# Options

*[The following isn't implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329007)*

## Fuel slots
*By default in build mode the `fuel slots` are defined in the [`config file`](Config#Build).*

*All slots that aren't defined as `fuel slots` are considerate as `building blocks slots`.*

## Building ressources
*In the [`config file`](Config#Build) you can add in a list all the chest's locations where the needed building blocks are*

## Ignore blocks
*the user will be able to specify if any blocks in the `scan file` should be ignored.*

*By default the `air` block is in the list.*

## Chunk `priority`
*Use chunk [`priority`](Scan#detailed-explanation)*

## Submode `override`
*[See submode `override`](#override)*

---

# Submodes
## Override
*[The following isn't implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329007)*

*If enable the turtle will destroy any not empty block where a block has to be placed.*