[Back to main page](https://github.com/SBPrime/AsyncWorldEdit/wiki)
## AsyncWorldEdit 2.x
* 2.2.2
 * Fixed the injector accessing private classes
* 2.2.1
 * Fixed task dispatcher freeze
* 2.2.0
 * New version of strings provider
 * Fixed job cancel
 * API extracted to package
 * Added support for pause
 * Progress display extracted to external bridge plugins
* 2.1.5
 * Project refactoring for API
 * Extracted PlotMe fix to external plugins
* 2.1.4.
 * Added synchronization for optimistic world operations
 * Fixed handling of changing regions
 * Fixed concurrent changes modification from API
 * Fixed typos
 * Updated to new PlotMe-Core
* 2.1.3.
 * Fixed dispatcher process condition
* 2.1.2.
 * Fixed entity creation handling
 * Fixed error handling during job processing
 * Added configuration options for force flush blocks number
 * Added dispatcher configuration validation
* 2.1.1.
 * Added missing WorldEdit operations to default config
 * Changed ClassScanner filters
 * Fixed class scanning of operations even if the first (top most parent) parent was detected as "not async"
* 2.1.0.
 * Added forge/cauldron support (injector only!)
 * Better exception logging
 * Added support for PlotMe-Core
 * Added schematic async saving
 * Added CraftScripts async mode
 * Added disable/enable async mode for for schematic save/load and craftscripts
 * Added special debug output mode
 * Added support for entities in undo
 * Fixed undo not removing every block
 * Minor changes to default configuration
* 2.0.2.
 * Added maximum time the dispatcher can perform each run
 * Class scanner optimization
 * Minor changes to the default configuration
 * Added async schematic loading
* 2.0.1.
 * Fixed bug in class scanner
* 2.0.0.
 * New license ([please read!](https://github.com/SBPrime/AsyncWorldEdit/wiki/License))
 * Upgraded injector and wrapper classed to WorldEdit 6.0 build 3289-d8622fb (tested up to 3308-a564792)
 * Fixed region selections not working from commands
 * Fixed code permissions and documentation inconsistency 
 * Fixed cancel job command not working
 * Added permission groups
 * Added 3 variants of configuration reload: all, configuration, permission groups (needed when player perms are changed!)
 * Added per permission group job limit
 * Added support for PlotMe 0.13g
 * Extracted all messages to external file (added support for translations!)
 * Use internal player representation instead of UUIDS
 * Removed metrics opt out from main configuration file (uses global opt out instead)
 * Changed how configuration reload works (it no longer clears all the queued jobs).
 * Some code cleanup

## AsyncWorldEdit 2.0-RC
* 2.0-RC5
 * Updated to WorldEdit 3289-d8622fb 
 * Use new Operations-Extent API instead of asyncing EditSession operations
 * Added few operations that ware not asynced
 * Updated the enabled operations list in the config file
* 2.0-RC4
 * Updated to WorldEdit 3205-765d987 (tested on WorldEdit up to 3221-91d3292)
 * Use local player list instead of the server list
 * Code cleanup and refactoring
 * Changed how progress bar works
 * Added ThreadSafeEditSession (obtainable from AsyncEditSessionFactory)
 * Added "PerformAsAsyncJob" function to BlockPlacer
* 2.0-RC3
 * Mask handling refactoring, removed code that is not required in WorldEdit 6.0
 * Fixed brushes ignoring masks
* 2.0-RC2
 * Added dynamic block placing speed
 * Added maximum time for placing speed
 * Added filtering blocks before placing (do not place same blocks)
 * Added special injector for Clipboard commands
 * Added asynced copy command (automatically adds cut)
 * Added special wait for mutex to AsyncEditSession, it is required to allow 2 or more stage operations (for example: cut = copy + set(0))
 * Fixed tree/forest crashing the server
 * Fixed injected blocks placed in async thread
 * Fixed paste not saving to undo
 * Fixed world regenerate not working in async
 * Fixed clipboard operations ignoring toggle and disable from config
* 2.0-RC1
 * Moved to new WorldEdit API.
 * Added support for UUIDS

## AsyncWorldEdit 1.x
* 1.5
 * Fixed blocks get task not stopping correctly
 * Fixed clipboard operations ignoring async off state.
* 1.4
 * Fixed tree/forest generation crashing the server
* 1.3
 * Changed how asynchronous block get works, fixes the invalid chunk state problem
* 1.2
 * Fixed mask bug
 * Added configuration option for disabling outputting BarAPI messages
* 1.1 
 * Updated wrapper classes to WorldEdit 5.6
 * Changed how the message about the AWE global queue limit reached is displayed
* 1.0
 * New better synced blocks get
 * Added async regen command
 * Fixed cuboid clipboard size set
 * Fixed version checking
 * Changed worldedit hook 

## AsyncWorldEdit 1.0-RC
* 1.0 RC7a
 * Migrated to GitHub API for version checking
* 1.0 RC7
 * Added talkative switch in configuration
 * Fixed clipboard properties not updating
 * Fixed undo commands cancel
 * Fixed mask handling for undo commands
* 1.0 RC6
 * Fixed undo freeze
 * Add added jobs progress and job state changing events to API
 * Fixed mask handling for the latest WorldEdit
 * Fixed mask handling for redo command
 * Added configuration option for player queue cleanup
 * Fixed AWE state handling
* 1.0 RC5
 * Fixed block fetching (slow block placing speed after some time)
 * Fixed undo command handling
 * Allow commands from console
 * Added enable/disable option for plotme fix
 * Added paged version of jobs command
* 1.0 RC4
 * Add added queue clean after player quits
 * New (more precise) block placing speed
 * Added async block get (fixes "Asynchronous entity world add" bug)
 * Added auto flush on stage 1
 * Added progress bar
* 1.0 RC3 - broken do not use
 * **Added async for all stage 1 (block preparation) operations in EditSession** (Tested ~50 000 000 block changes without lag!)
 * Less talkative config
 * Added jobs
 * Fixed purge command
 * Code cleanup and refacroting
 * Changed block placing speed calculation
 * Added plotMe mask bug workaround (In special build)
* 1.0 RC2
 * Added physics freeze when editing blocks
 * Changed version checker to curse API
 * Fixed double blocks handling when performing undo operation
 * Extracted blocks loggers and block access control to [blocksHub](http://dev.bukkit.org/bukkit-plugins/blockshub/)
* 1.0 RC1
 * Fixed connection timeout handling when unable to check AWE version

## AsyncWorldEdit beta 0.x
* beta 0.5
 * Fixed world edit mask handling
 * Added plotme bug workaround
 * Added world guard integration
 * Added automatic message showing: how many blocks are in the queue, how large is the queue, block placing speed, estimated time of operation finish
* beta 0.4
 * Added logging worlds
 * Added VIP queue
 * Added max queue size
 * Added async configuration for WE operations
 * Fixed block logging when AWE is disabled
 * Fixed CoreProtect soft dependency spelling
 * Fixed logging errors
* beta 0.3
 * Added HawkEye support
 * Added AsyncWorldEdit toggle on/off
 * Added AsyncWorldEdit default mode
* beta 0.2
 * Added Prism support
 * Added per player max queue size
 * Added queue max size bypass permissions
* beta 0.1
 * First revision