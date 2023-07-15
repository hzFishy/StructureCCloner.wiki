
# Short description
__StructureCCloner__ is a simple way to `clone` a 3D zone and `rebuild` it _anywhere_ using the Minecraft `ComputerCraft:Tweaked` mod.

# Extra information
It is meant to be used with a turtle *([or multiples when implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33333728))*.

The player has to be close to the turtle since the program stops if the chunk is unloaded.

For each scan or build the player has to enter:
- the current position of the turtle
- the facing direction of the turtle
- the 2 points (bottom left & top right) representing the 3D zone *(same as `World Edit`)*.

[When implemented](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329687) the player will be able to enter `the current position and the facing direction of the turtle` in the config file to avoid re-entering the same data.

**Unexpected behaviour is expected if the inputs are wrong**. The turtle cannot directly get its own coordinates and facing direction.