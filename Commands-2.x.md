[Back to main page](https://github.com/SBPrime/AsyncWorldEdit/wiki)

All commands should be in this format: **/awe <command> <arg1> <arg2> ...**. If no command name is given the help will be displayed (**/awe**).

## **Help**
Display help for the plugin.

**Usage:** Help [commandName]
* _commandName_ - The name of the command to display detailed informations

**Sample:**

_/awe help jobs_ - Display help for _jobs_ command.

## **Reload**
Reload the plugin configuration.

**Permissions used by the command:** 
* AWE.admin.reload

**Usage:** Reload

**Sample:**

_/awe reload_ - Reload plugin configuration.

**Since 2.0.0:**

**Usage:** Reload [all|config|groups]
* config - reload AsyncWorldEdit configuration, and message strings
* groups - update he permission groups assigned to logged players (required if you changed _AWE.Groups.x_ permission node)
* all - reloads the configuration and updates the permission groups

**Sample:**

_/awe reload config_ - Reload plugin configuration.

## **Jobs** 
This command displays number of block queued on the player job list, the size of the queue, how fast are the block placed and how long it will take to place all queued blocks. If no parameter is given it displays information for current user.

**Permissions used by the command:** 
* AWE.user.jobs
* AWE.admin.jobs
* AWE.admin.jobs.all

**Usage:** Jobs [u:<userName>|all]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Jobs u:herobrine_ - Display the number of queued blocks for user herobrine.

_/awe Jobs all_ - Display the number of queued blocks for all users.

## **Purge**
Clear the block queue for specified used (or all). If no parameter is used it clears the queue for calling user.

**Permissions used by the command:** 
* AWE.user.purge
* AWE.admin.purge
* AWE.admin.purge.all

**Usage:** Purge [u:<userName>|all]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Purge u:herobrine_ - Clear the block queue for user herobrine.

_/awe Purge all_ - Clear the block queue for all users


## **Cancel**
Cancel a specified job for used. If no user name is used it cancels the job for calling user.

**Permissions used by the command:** 
* AWE.user.cancel
* AWE.admin.cancel

**Usage:** Cancel [u:<userName>] <job id>
* _u:userName_ - the name of the player.

**Sample:**

_/awe Purge u:herobrine_ 1 - Cancel job #1 for user herobrine.



## **Toggle** 
Toggle AsyncWorldEdit operations on or off for calling player (specified player)

**Permissions used by the command:** 
* AWE.user.mode.change
* AWE.user.admin.change

**Usage:** Toggle [u:<userName>] [on|off]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Toggle u:herobrine_ - Change AWE mode for user herobrine

_/awe Toggle on_ - Toggle AWE mode on for the calling player
