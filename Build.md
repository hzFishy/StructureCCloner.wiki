# Submodes
## Building methods
| Default | Override* | ? |
| --- | --- | --- |
| Do nothing special, can be stuck if there is blocks inside the build volume/zone | Destroy blocks on the way if needed | ? |

**[Not implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329007)*

# Setup
**Before going any further you must have followed the [global setup](Guide#global-setup)**
> Extra note: You can enable `DiscordHook` so you will be notified of what is happening in game inside Discord ! [See config](Config#discordhook)

- **[Look at the `build` config parameters](Config#build)**
---
## Example of a setup
![image](https://github.com/hzFishy/StructureCCloner/assets/84443782/dea92858-0f03-4d24-896f-a80b5c46e3ec)
- `blue` the fuel chest (the small square represents the fuel chest coords that were given in the config file)
- `red` the ressource modem (the small square represents the ressource modem coords that were given in the config file)
- `green` the zone where the scan will be
- `yellow` the turtle
---
# How to build
1. **See [known limitations](https://github.com/hzFishy/StructureCCloner/issues/2) ⚠️**
1. **Do [setup](#setup)**
1. **Start the turtle**
2. **Select `build` mode**
3. **Select the file you want to use, you have the choice between the following methods:**
   - Using a file from local storage inside the turtle
   - Downloading and using a drag and droped file
   - Downloading and using a file hosted on:
     - StructureCCloner storage
     - pastebin
     - a custom web service (e.g: Github)
4. **A summary of all the needed blocks will apear** *(Discord & InGame)*
   > Note: this same summary can be found in the scan file inside the `names` table
5. **A check will be performed to see if any blocks and counts are missing inside the ressource chest**
   > If blocks are missing you cannot perform the build mode and you will get a list of the missing blocks and counts *(Discord & InGame)*
6. **Let the build run and finish**
---

# Submodes
## Override
*[The following isn't implemented yet](https://github.com/users/hzFishy/projects/8/views/1?pane=issue&itemId=33329007)*

*If enable the turtle will destroy any not empty block where a block has to be placed.*