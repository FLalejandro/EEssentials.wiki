# Commands Guide

This guide provides a comprehensive list of commands available in our mod, including their aliases, descriptions, and syntax. 

Note:
- For some commands, the `[player]` is optional; if omitted, the command applies to you.
- Square brackets `[]` denote optional parameters, while angle brackets `<>` denote required parameters.

## Player Interaction Commands

| Command | Aliases | Description | Syntax |
| ------- | ------- | ----------- | ------ |
| /afk | None | Marks you as away-from-keyboard. | `/afk` |
| /ignore | None | Ignore messages from targeted players. | `/ignore <player>` |
| /message | /msg, /whisper, /w, /tell | Send a private message to a player. | `/msg <player> <message>` |
| /near | None | Lists all the players near a player | `/near`|
| /reply | /r | Sends a private reply back to the last person to message the player. | `/reply <message>` |
| /playtime | None | Shows the playtime of a player. | `/playtime [player]` |
| /seen | None | Shows the last logout time of a player. | `/seen <player>` |
| /socialspy | None | Enables the monitoring of private messages. | `/socialspy` |
| /tpa | None | Sends a teleport request to a player. | `/tpa <player>` |
| /tpaccept | /tpyes | Accepts a teleport request. | `/tpaccept` |
| /tpahere | None | Requests a player to teleport to you. | `/tpahere <player>` |
| /tpdeny| /tpno | Denies a teleport request. | `/tpdeny` |
| /tphere | None | Teleports a player to you. | `/tphere <player>` |
| /tpoffline | None | Teleports to an offline player's last location. | `/tpoffline <player>` |

## Home and Spawn Commands

| Command | Aliases | Description | Syntax |
| ------- | ------- | ----------- | ------ |
| /back | None | Returns you to your last location before teleport. | `/back` |
| /delhome | None | Deletes your specified home. | `/delhome [name]` |
| /home | None | Teleports you to your home. | `/home [name]` |
| /sethome | None | Sets your home at your current location. | `/sethome [name]` |
| /setspawn | None | Sets the spawn point at your current location. | `/setspawn` |
| /spawn | None | Teleports you to the spawn point. | `/spawn` |

## Warp and RTP Commands

| Command | Aliases | Description | Syntax |
| ------- | ------- | ----------- | ------ |
| /delwarp | None | Deletes the specified warp. | `/delwarp <name>` |
| /setwarp | None | Sets a warp at your current location. | `/setwarp <name>` |
| /warp | None | Teleports you to a warp point. | `/warp <name>` |
| /warps | None | Lists all available warp points. | `/warps` |
| /randomteleport | /rtp | Randomly teleports the player. | `/randomteleport [dimension]` |
| /biomertp | /brtp | Randomly teleports the player to the specified biome. | `/biomertp <biome>` |

## Utility Commands

| Command | Aliases | Description | Syntax |
| ------- | ------- | ----------- | ------ |
| /ascend | /asc | Moves you up one level. | `/ascend` |
| /anvil | None | Opens a virtual anvil. | `/anvil` |
| /cartography | None | Opens up a virtual Cartography Table | `/cartography` |
| /clearinventory | /ci | Clears your inventory. | `/clearinventory [player]` |
| /descend | /desc | Moves you down one level. | `/descend` |
| /disposal | None | Opens a virtual trash can. | `/disposal` |
| /enchant | None | Enchants the item in your main hand | `/enchant [enchantment] [level]` |
| /enderchest | /ec | Opens your ender chest. | `/enderchest [player]` |
| /feed | None | Replenishes your food bar. | `/feed [player]` |
| /fly | None | Toggles flight mode. | `/fly [player]` |
| /gma | None | Sets game mode to Adventure. | `/gma [player]` |
| /gmc | None | Sets game mode to Creative. | `/gmc [player]` |
| /gms | None | Sets game mode to Survival. | `/gms [player]` |
| /gmsp | None | Sets game mode to Spectator. | `/gmsp [player]` |
| /godmode | None | Makes the player invulnerable to all forms of damage | `/godmode [player]` |
| /grindstone | None | Opens a virtual grindstone | `/grindstone` |
| /hat | None | Equips the item in hand into a player's helmet slot | `/hat` |
| /heal | None | Replenishes your health bar. | `/heal [player]` |
| /invsee | None | Open up a player's inventory | `/invsee <player>` |
| /itemeditor | None | Edits the Name or Lore of the item in your main hand | `/itemeditor <lore/name/reset>` |
| /loom | None | Opens up a virtual Loom | `/loom` |
| /reload | None | Reloads config and lang. | `/reload` |
| /repair | None | Repairs the item in your main hand | `/repair` |
| /speed | None | Adjusts your fly/walk speed. | `/speed <speed> [player]` |
| /smite | None | Summons lightning on the target. | `/smite [player]` |
| /smithing | None | Opens a virtual smithing table | `/smithing` |
| /stonecutter | None | Opens a virtual stonecutter | `/stonecutter` |
| /time | None | Checks the current world time. | `/time` |
| /top | None | Teleports you to the highest block at your current position. | `/top` |
| /unalive | None | Kills the player who runs the command | `/unalive` |
| /unenchant | None | Removes an enchantment from the item in your main hand. |`/unenchant <enchantment> |
| /workbench | /craft | Opens a virtual workbench. | `/workbench` |