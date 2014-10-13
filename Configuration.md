For old configuration page definition go [here](https://github.com/SBPrime/AsyncWorldEdit/wiki/Configuration-%28old-up-to-2.0-RC5%29)

[Back to main page](https://github.com/SBPrime/AsyncWorldEdit/wiki)

# Rendering
This section contains parameters for configuring the block placer.
* **interval** - number of ticks to wait between block drawing runs (for current bukkit version 1 tick = 1/20s)
* **talk-interval** - how often the player should be informed of block placing progress (time in ticks = talk-interval * interval)
* **queue-max-size** - maximum number of entries in AWE queue.

# Enabled Operations 
This section contains the list of WorldEdit functions that are handled by AsyncWorldEdit.

# Other
* **version** - current config version, do not change
* **checkVersion** - disable or enable checking if you are running the latest version
* **plotMeFixEnabled** - enable or disable the plotme mask fix
* **physicsFreez** - enable the physics freeze when placing blocks (only in the edited area). Stops blocks from falling and liquids from flowing
* **strings** - the messages file name

# BlocksHub
* **logBlocks** - enable blocks logging using blocks hub
* **checkAccess** - enable blocks access control using blocks hub

#Permission groups
* **permissionGroups** - root node containing all the permission groups. All the groups need to by entered as child nodes of this one.
* **isDefault** - is this group default. If a user does not have any __AWE.Groups.x__ permission node this group is assigned. If a group does not define any of the group configuration parameters the default group entry value will by used.
* **maxJobs** - maximum number of jobs the player can queue
* **cleanOnLogout** - enable or disable auto cancelation of loging out player
* **defaultMode** - the default mode of AWE plugin (_on_ or _off_). If this is set to _off_ AWE will by off for players until he/she executes the **toggle on** command.
## Renderer
* **blocks** - number of blocks placed in each drawing package, use -1 for no limit
* **time** - Maximum number of miliseconds spend on placing blocks, use -1 for no limit
##Queue
* **limit-hard** - maximum number of blocks the player can queue. After this limit is reached the player can't draw blocks (until the queue size drops below **queue-limit-soft**).
* **limit-soft** - the size the queue needs to drop below to allow player to draw blocks after reaching the **queue-limit-hard**.
##Messages
* **progress-bar** - Use the BarAPI to display the progress
* **progress-chat** - Send text progress messages
* **talkative** - enable or disable detailed messages send to the players

# Sample
    awe:
      #Do not change
      version: 2
      rendering:
        #amount of time (in ticks) the server will place a chunk of blocks
        interval: 15
        #how often that a user will get an update on the current que (number of intervals)
        talk-interval: 10
        #maximum size of the blocks queue
        queue-max-size: 10000000
      #check for updates
      checkVersion: true
      #Disable or enable blocks physics freeze when placing blocks
      physicsFreez: true
      #Enable PlotMe Global Mask Fix
      plotMeFixEnabled: true
      #File containing all the messages
      strings: "english.yml"
      #Blocks hub plugin options  
      blocksHub:
        #Enable block chang loggin
        logBlocks: true
        #Enable blocks access control
        checkAccess: false
      #Player permission groups.
      #Permission node: AWE.Groups.<group name>  
      permissionGroups:
        #The group entry (at least one group is required!)
        #If a player has multiple groups, the las one defined in the config
        #is assigned.
        default:
          #Indicates that the group is default.
          #Only one group can by default, if multiple groups are set to default
          #the first one is used asdefault. The default group is used for players
          #that do not have any other permission groups.
          isDefault: true
          #Maximum number of jobs a player can have. -1 --> no job limit
          maxJobs: 1
          #Enable or disable auto job cancelation on player quit
          cleanOnLogout: true
          #Default AWE status for loging in players 
          defaultMode: on
          renderer:
            #blocks to place (per-interval), this determines the max speed of block placing
            #if you experience lag lower this and the next number, use -1 for no limit
            blocks: 10000
            #Maximum number of miliseconds spend on placing blocks, use -1 for no limit
            time: 40
          queue:
            #maximum size of the player block queue
            limit-hard: 500000
            #number of blocks on the player queue when to stop placing blocks
            limit-soft: 250000
          messages:
            #Whether or not to show progress using BarAPI
            progress-bar: true
            #Whether or not to show progress using the chat messages
            progress-chat: true
            #is async world edit talkative 
            talkative: true
        vip:
          #you can remove this, the isDefault is by default set to false
          isDefault: false 
          maxJobs: -1
          cleanOnLogout: false
          #You can omit entries with that are same value as in the default group
          #defaultMode: on
          renderer:
            blocks: 2000
            time: 20
      #AWE will make the following WorldEdit actions async
      enabledOperations:
        - undo
        - redo
        - fillXZ
        - removeAbove
        - removeBelow
        - removeNear
        - setBlocks
        - replaceBlocks
        - makeCuboidFaces
        - makeCuboidWalls
        - overlayCuboidBlocks
        - naturalizeCuboidBlocks
        - stackCuboidRegion
        - moveCuboidRegion
        - drainArea
        - fixLiquid