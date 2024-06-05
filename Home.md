# What is EEssentials?

EEssentials is a comprehensive Fabric mod for Minecraft 1.20.1 and higher, designed to enhance the gameplay experience for players and provide powerful administration tools for server operators. This mod adds a plethora of features and commands that streamline gameplay, introduce new functionalities, and enable detailed control over the server's operation.

## Features

### Customization
EEssentials allows you to enable or disable any modules you don't require. This ensures EEssentials operates without interfering with other mods that may provide similar commands or functionalities. Tailor the mod to fit your server's unique needs!

### Admin Commands
Server administrators can benefit from a variety of commands tailored for server management, including but not limited to:
- **/invsee**: View and manage other players' inventories.
- **/socialspy**: Monitor private messages between players.
- **/tpoffline**: Teleport to an offline player's last location.
- **/smite**: Summon lightning on a target.
- **/reload**: Reload configuration and language files without restarting the server.

### Player Commands
EEssentials offers a range of commands to improve the player's experience, including:
- **Messaging Aliases**: Easier communication with commands like `/msg`, `/tell`, `/whisper`.
- **Virtual Workstations**: Access utility containers like anvils, crafting tables, ender chests, and more on-the-go.
- **Teleportation Commands**: Simplified player movement with commands like `/tpa`, `/tpahere`, `/home`, and `/warp`.
- **Item Management**: Rename items, edit lore, enchant, and repair with commands like `/itemeditor`, `/enchant`, and `/repair`.

### Advanced Player Interaction
- **/afk**: Mark yourself as away-from-keyboard.
- **/ignore**: Ignore messages from targeted players.
- **/playtime**: Check your or another player's total playtime.
- **/seen**: See when a player was last online.

### Home and Spawn Management
- **/sethome**: Set multiple home locations.
- **/spawn**: Teleport to the server's spawn point.
- **/setspawn**: Set the spawn point for all players.

### Warp and Random Teleport
- **/setwarp**: Create warp points for easy navigation.
- **/warp**: Teleport to pre-set warp points.
- **/rtp**: Randomly teleport to a safe location.

### Utility Commands
- **/clearinventory**: Clear your or another player's inventory.
- **/feed**: Replenish your food bar.
- **/heal**: Replenish your health bar.
- **/fly**: Toggle flight mode.
- **/godmode**: Make yourself invulnerable.
- **/speed**: Adjust your fly or walk speed.
- **/time**: Check the current world time.

## Comprehensive Command List

EEssentials provides a wide range of commands to enhance both player and admin experiences. For a complete guide on all commands, including aliases, descriptions, and syntax, please refer to our [Commands Guide](https://github.com/RoanokeDevelopment/EEssentials/wiki/Commands).

## Compatibility with LuckPerms

To ensure smooth integration with LuckPerms, it's important to understand the behavior of wildcard permissions.

### Default Configuration
With **`apply-sponge-implicit-wildcards`** set to **`true`**, granting a permission like **`eessentials.rtp`** will automatically include sub-permissions such as **`eessentials.rtp.bypasscooldown`**.

### Recommended Action
If you prefer more granular control, set **`apply-sponge-implicit-wildcards`** to **`false`** in your **`luckperms.conf`**.

## License

EEssentials proudly embraces the GNU General Public License v3.0, promoting a community-driven future for mod development. Full license details can be found in the [LICENSE file](https://github.com/RoanokeNetwork/EEssentials/blob/main/LICENSE) in our repository.

