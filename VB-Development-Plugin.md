The Visual Bukkit Development Plugin can be added to a localhost server and will connect to the Visual Bukkit App. The plugin provides various features to assist you when developing plugins with Visual Bukkit.

## Installation
1. Download the Visual Bukkit plugin jar
2. Add the plugin to a localhost server
3. The plugin will automatically connect to the Visual Bukkit app when the server starts (if the app is running). The connection can be re-established at any time with the command `/vb connect`.

## Deploying Plugin To Server
1. Make sure the server to which you want to deploy the plugin is connected to the app.
2. Click the 'Build Plugin' button.
3. Click the 'Deploy to Localhost' button.
4. The plugin jar will be copied into the plugin update folder (this is "plugins/update" unless you changed it in bukkit.yml).
5. If there is a jar with the same name in the plugins folder it will be replaced by the jar in the update folder when you restart the server. Otherwise, you need to manually move the jar from the update folder to the plugins folder before restarting the server.

## Commands

| Command | Description |
| ---------| ------ |
| /vb connect | connects to the app |
| /vb export item | exports held item |
| /vb export inv | exports target chest inventory |
| /vb export loc | exports current location |
| /vb export block-loc | exports target block location |
| /vb export error | exports last error (requires debug build mode) |
| /vb name <string> | sets name of held item |
| /vb lore <string> | sets lore of held item (line separator: '\|') |

The permission to use Visual Bukkit commands is `vb.command` (defaults to ops).