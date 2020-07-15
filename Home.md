## Welcome to the VisualBukkit wiki!

#### Quick Links
* [Download](https://github.com/OfficialDonut/VisualBukkit/releases)
* [Discord](https://discord.gg/ugkvGpu)

#### Documentation
* Syntax
  * [Basics](https://github.com/OfficialDonut/VisualBukkit/wiki/Basics)
  * [Variables](https://github.com/OfficialDonut/VisualBukkit/wiki/Variables)
  * [If Statements](https://github.com/OfficialDonut/VisualBukkit/wiki/If-Statements)
  * [Loops](https://github.com/OfficialDonut/VisualBukkit/wiki/Loops)
* Plugin Components
  * [Events](https://github.com/OfficialDonut/VisualBukkit/wiki/Events)
  * [Commands](https://github.com/OfficialDonut/VisualBukkit/wiki/Commands)
  * [Procedures & Functions](https://github.com/OfficialDonut/VisualBukkit/wiki/Procedures-&-Functions)
  * [Plugin Config](https://github.com/OfficialDonut/VisualBukkit/wiki/Plugin-Config)
* Miscellaneous
  * [Databases](https://github.com/OfficialDonut/VisualBukkit/wiki/Databases)
  * [Video Examples](https://github.com/OfficialDonut/VisualBukkit/wiki/Video-Examples)

## Getting Started
![](https://i.imgur.com/YnLLdf2.png)

**1.** This section is where you will find all blocks, hovering over a block with your cursor will display information about that block. There are two types of blocks: statements and expressions. Statement blocks such as the broadcast block can be dragged and dropped into the block area in the section to the right. Expression blocks such as the string block must be placed in parameter slots of a compatible type e.g. you can only place the string block in a string parameter.

**2.** This section allows you to filter which blocks are shown in the list. The first choice box filters blocks by their category, the second choice box filters for blocks that are related to an event, and the last choice box filters expressions based on what type of value they return. Use the check boxes to toggle whether statements, expressions, or both are shown. The search bar will search for blocks based on their name. Blocks you have pinned will be displayed under the pinned blocks section (right click a block and select 'pin' to pin it).

**3.** This section displays information about the current project. You can create commands, events, procedures, and functions by using the respective buttons and they will be shown in the respective dropdown list.

**4.** This section is where you define information about the plugin you are creating. You can specify the plugin's name, version, author, and description. The 'Output dir' field is the directory in which the plugin will be built, click the text field to change it (by default it is in the project directory). When you are ready to build the plugin, click the build plugin button at the bottom and you will find the plugin jar and a src folder in the output directory. Use the test plugin button to do limited testing of your plugin before deploying it on your server.