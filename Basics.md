![](https://i.imgur.com/5qFPURS.png)

## Editor Components
### Menu Bar (top bar)
* File - actions related to file management (rename, delete, export projects)
* Edit - editing actions (undo and redo)
* Plugin - actions related to plugin development
* Extensions - extension management
* Settings - general settings for Visual Bukkit
* Support - links to where you can get help

### Block Selector (left panel)
The block selector contains all the blocks that you can drag into the canvas area in the middle. The block selector is divided into several categories; for example, `Entity` contains blocks related to entities.

### Element Inspector (top right panel)
The element inspector displays information about the block that is currently selected (left-click a block to select it).

### Plugin Information (bottom right panel)
* Name - the name of the plugin
* Version - the version of the plugin
* Author - the author of the plugin
* Description - Description for the plugin
* Dependencies - other plugins that are required by your plugin (Bukkit will not load your plugin if dependencies are missing)
* Soft Depend - other plugins that are optionally used by your plugin

Plugin development buttons:
* Add Canvas - adds another canvas to the project
* Resource Files - opens the project resource files folder (files in this folder will be copied into the plugin data folder when it is run on a server)
* Build Plugin - compiles the plugin into a jar

## Shortcuts
| Shortcut | Action |
| ---------| ------ |
| ctrl + s | save |
| ctrl + z | undo |
| ctrl + shift + z | redo |
| ctrl + c | copy selected block |
| ctrl + x | cut selected block |
| ctrl + v | paste block at cursor
| ctrl + scroll up/down | zoom in/out |
| ctrl + `-` | zoom out
| ctrl + `+` | zoom in
| delete | delete selected block |