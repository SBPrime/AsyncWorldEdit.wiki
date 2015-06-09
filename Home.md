# Description
This plugin has only one function: eliminate the lag caused by the WorldEdit! This is done by replacing the WorldEdits session with an special asynchronous one. All the block drawing is done in packages. The package size and how often the blocks are drawn are configurable in the config. AsyncWorldEdit is not a reimplementation of WorldEdit! It attaches the original WorldEdit API and WorldEdit classes and tries to fix the lags. There fore you have access to all the WorldEdit operations, and all those operations work exactly like in the original WorldEdit. So basically you get the same commands, same permissions and the same experience. In addition to that if WorldEdit team releases a new feature, fixes a bug all you need to do is update WorldEdit and AWE will do its job as usual.

[![AWE Demo](http://img.youtube.com/vi/LgE0cXGIu34/0.jpg)](https://www.youtube.com/watch?v=LgE0cXGIu34)

# Installation
[![Installation tutorial](http://img.youtube.com/vi/mTUIZFfu8uk/0.jpg)](http://www.youtube.com/watch?v=mTUIZFfu8uk)

To install the plugin simply follow those steps:

1. download and install [WorldEdit](http://dev.bukkit.org/server-mods/worldedit/)
1. download the [plugin](https://github.com/SBPrime/AsyncWorldEdit/releases)
 * If you are using WorldEdit 5.x you need to get AsyncWorldEdit 1.x
 * If you are using WorldEdit 6.x (nightly builds) you need to get AsyncWorldEdit 2.x
1. to enable blocks loggin and blocks access control download [BlocksHub](https://github.com/SBPrime/BlocksHub/releases)
1. if you are using PlotMe and want to enable the PlotMeFix put AsyncWorldEdit-PlotMe* in your plugins folder. Use the jar that's for your PlotMe version!
1. restart server
1. edit the config file
1. restart server or do **/AWE reload**

# Installation - Forge
To install the plugin simply follow those steps:

1. download **[WorldEdit](http://dev.bukkit.org/server-mods/worldedit/)** and **[WorldEdit Forge](http://minecraft.curseforge.com/mc-mods/225608-worldedit)**
 1. install **WorldEdit** into plugins folder
 1. install **WorldEdit forge** into mods folder
1. download **[AsyncWorldEdit](https://github.com/SBPrime/AsyncWorldEdit/releases)**
 1. install **AsyncWorldEditInjector** into mods folder (do not put it into the plugins folder!)
 1. install **AsyncWorldEdit** into plugins folder (do not put it into the mods folder!)
1. to enable blocks loggin and blocks access control download [BlocksHub](https://github.com/SBPrime/BlocksHub/releases)
1. if you are using PlotMe and want to enable the PlotMeFix put AsyncWorldEdit-PlotMe* in your plugins folder. Use the jar that's for your PlotMe version!
1. restart server
1. edit the config file
1. restart server or do **/AWE reload**


# Download
Check the [release](https://github.com/SBPrime/AsyncWorldEdit/releases) page.

# Auto updates

This plugin does not provide auto update feature it only nags the server owner's when there's an update. To disable this feature set **checkVersion** to _false_ in the config. Alternatively you can remove the **AWE.admin.version** permission node if you don't want to receive update information.

# I'm still experiencing lag!
[Read](https://github.com/SBPrime/AsyncWorldEdit/wiki/Lag/)

# Block loggers & Block access control
The enables logging of blocks placed by WorldEdit and can enforce block access. This is done using a special plugin called [BlocksHub](https://github.com/SBPrime/BlocksHub/wiki). To enable block logging (or block access control) you need to enable it in AWE config. This feature requires you to download, install and configure [BlocksHub](https://github.com/SBPrime/BlocksHub/wiki) and then install any of the supported block loggers (access controllers).  

New loggers and new access control plugins are going to by added directly to BlocksHub plugin.

#How many blocks can I queue?
All tests ware done in a controlled environment. Using the official spigot, only AWE and WE ware installed and there was 1 player on the server. The AWE config was not changed.

On a minimum server (512m) free memory ~200m I managed to queue up to 1 000 000 blocks. But after the queue reached 500 000 blocks TPS started to dropped drastically because of the garbage collector. Therefore I do not recommend to queue more then 500 000 blocks on a server that has 200m free ram.

On a server that had 1g ram, approximately ~700m free, I managed to queue up to 2 500 000 blocks. After the queue reached 2 000 000 blocks the TPS started dropping because of the garbage collector.

Adding additional ram resulted in increase of the maximum number of queued blocks approximately by 1 500 000 blocks for each 500m of additional free ram. When I disabled the blocks freeze function I managed to queue additional 20% blocks, (1 800 000 for each additional 500m of free ram).


# AsyncWorldEdit 2.x has lower BPS then in 1.x. Whats wrong?
In AsyncWorldEdit 2.x I added a maximum time limit for blocks placing. This was introduced to optimize the plugin for low end machines. You need to remember that AsyncWorldEdit aims to limit the TPS drop not to make perform the operations as fast as possible. Therefore the default config is optimized to limit the TPS usage not the BPS. If you have a beefy machine or you can live with a small TPS drop you should optimize the config for your specs. If you want to have a steady BPS, like in version 1.x you should disable the time limit in the config file.

# Plugin X stopped working after installing AWE
My plugin hooks into WorldEdit's session factory, many other plugins do the same (mainly block loggers). The difference between my and other plugins is that my plugin makes sure its attached to WorldEdit's session factory. Since WorldEdit allows only one plugin to provide a session factory plugins that ust this feature of WorldEdit are in conflict and (probably) wont work properly. If you have a plugin that stopped working after installing AsyncWorldEdit and the plugin uses WorldEdit in some way send me a PM with the plugin name and version, I'll try to add a workaround into my plugin.

# Plugin API
Full API is on my todo list. For now you can send me feature requests and suggestions in this [github issue](https://github.com/SBPrime/AsyncWorldEdit/issues/29).

# Commands
[Commands page](https://github.com/SBPrime/AsyncWorldEdit/wiki/Commands)

# Permissions
[Permissions page](https://github.com/SBPrime/AsyncWorldEdit/wiki/Permissions)

[Old permissions page](https://github.com/SBPrime/AsyncWorldEdit/wiki/Permissions-%28old-up-to-AWE-2.0-RC5%29)

# Configuration
[Configuration page](https://github.com/SBPrime/AsyncWorldEdit/wiki/Configuration)

[Old configuration page](https://github.com/SBPrime/AsyncWorldEdit/wiki/Configuration-%28old-up-to-2.0-RC5%29)

# Dependencies
This plugin depends on:
* **[WorldEdit](http://dev.bukkit.org/server-mods/worldedit/)**

BlocksHub - block login and blocks access
* **[BlocksHub](https://github.com/SBPrime/BlocksHub/wiki)**

Other optional dependencies:
* **[PlotMe](http://dev.bukkit.org/bukkit-plugins/plotme/)**
* **[BarAPI](http://dev.bukkit.org/bukkit-plugins/bar-api/)**

# MCStats
This plugin uses MCStats to gather statistics. It gathers only the standard stats gathered for most of MCStat's enabled plugins (for example: OS, Java version, CPU, country, plugin and server version). For details what exactly is gathered click on the graph below. To disable the stats you need to disable stats gathering for MCStats (set opt-out to true in plugins/PluginMetrics/config.yml). This disables all the stats gathering for all plugins that use the default MCStats.

Thank you for using this plugin.

[![Thank you!](http://api.mcstats.org/plugin-preview/AsyncWorldedit.png)](http://mcstats.org/plugin/AsyncWorldedit)

# Project staff
**Project author/Developer:** SBPrime

**Tester:** PsychoNavigator

**Former developer:** EDawg878

**Former tester:** RulingKyle1496, Lukeer31

**Former wiki author:** Phudster, Magic


# Thank you
Finally I would like to thank all the people that helped me with the plugin:

* First of all I would like to thank **EDawg878** that took care of the plugin during my longer then expected absence...
* Secondly I would like to thank **RulingKyle1496** for asking if I could extract the package rendering system from [MCPainter](http://dev.bukkit.org/server-mods/mcpainter/) to a new plugin what prompted me to make AWE...
* Also I would like to thank **Lukeer31** and **RulingKyle1496**  for throwing ideas for new features and testing the plugin...
* Finall I would like to thank **Phudster** and **Magic** for checking the project documentation
* I would also like to thank many other people that send me feedback on the plugin

#Donate
**Programmer:** "an organism that turns caffeine and pizza into software". 

If you like you can buy me a pizza ;)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?business=SB_Prime%40poczta.onet.pl&cmd=_donations&lc=US&item_name=AsyncWorldEdit&bn=PP-DonationsBF%3Abtn_donateCC_LG.gif%3ANonHosted&rm=1&no_shipping=1&currency_code=USD)