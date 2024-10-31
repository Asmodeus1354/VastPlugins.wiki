# Description
Enhance your Minecraft server with robust teleportation controls and protection settings! This plugin allows you to restrict teleportation in spectator mode and specified worlds while providing customizable permissions and error messages. Effortlessly manage player actions and log teleport attempts for improved server security and player experience.
***
# Configuration
Configuring restrictions and permissions for teleport actions

```
# If you need help with the config file, join my discord server https://discord.com/invite/8nE5HX5ecY

############################################################
# +------------------------------------------------------+ #
# |                  Error Messages                      | #
# +------------------------------------------------------+ #
############################################################

messages:
  consume: "§4[ERROR] §cYou can't consume that!"
  shoot: "§4[ERROR] §cYou are not allowed to shoot that!"
  splash: "§4[ERROR] §cYou are not allowed to throw that!"
  splash_player: "§4[ERROR] §cYou are not allowed to throw that on players!"

############################################################
# +------------------------------------------------------+ #
# |                  General Settings                    | #
# +------------------------------------------------------+ #
############################################################

# Return the potion if an error occurs. Default is true.
return_potion_on_error: true

# Permissions to bypass restrictions use this format:
  # disableEffects.bypass.<effect_name>
  # Example for speed:
  # disableEffects.bypass.speed

############################################################
# +------------------------------------------------------+ #
# |                  Effect Settings                     | #
# +------------------------------------------------------+ #
############################################################

# For each effect, you can enable or disable different methods:
# - splash: Allow or deny using splash potions (PLAYER)
# - arrow: Allow or deny shooting tipped arrows (PLAYER)
# - dispenser: Allow or deny using dispensers for potions or arrows (DISPENSER)
# - drink: Allow or deny drinking potions (PLAYER)
# Optional settings:
# - apply_cmd: Allow or deny effects from commands
# - apply_all: Allow or deny effects from any source
# - apply_plugin: Allow or deny effects from plugins
# - on_entity: Allow or deny effects on entities with splash potions (NOT A PLAYER). TRUE to allow.

# Default for these optional settings is false if not specified.

effects:
  # Increases movement speed.
  SPEED:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Decreases movement speed.
  SLOWNESS:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases dig speed.
  HASTE:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Decreases dig speed.
  MINING_FATIGUE:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases damage dealt.
  STRENGTH:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Heals an entity.
  INSTANT_HEALTH:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Hurts an entity.
  INSTANT_DAMAGE:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases jump height.
  JUMP_BOOST:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Warps vision on the client.
  NAUSEA:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Regenerates health.
  REGENERATION:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Decreases damage dealt to an entity.
  RESISTANCE:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Stops fire damage.
  FIRE_RESISTANCE:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Allows breathing underwater.
  WATER_BREATHING:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Grants invisibility.
  INVISIBILITY:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Blinds an entity.
  BLINDNESS:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Allows an entity to see in the dark.
  NIGHT_VISION:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases hunger.
  HUNGER:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Decreases damage dealt by an entity.
  WEAKNESS:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    on_entity: true

  # Deals damage to an entity over time.
  POISON:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Deals damage to an entity over time.
  WITHER:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases the maximum health of an entity.
  HEALTH_BOOST:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases the maximum health of an entity with health that cannot be regenerated, but is refilled every 30 seconds.
  ABSORPTION:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Increases the food level of an entity each tick.
  SATURATION:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Outlines the entity so that it can be seen from afar.
  GLOWING:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Causes the entity to float into the air.
  LEVITATION:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Loot table luck.
  LUCK:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Loot table unluck.
  UNLUCK:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Slows entity fall rate.
  SLOW_FALLING:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Effects granted by a nearby conduit. Includes enhanced underwater abilities.
  CONDUIT_POWER:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    apply: false # Disable applying from conduit

  # Increases underwater movement speed.
  DOLPHINS_GRACE:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    apply: false # Disable applying from dolphins

  # Triggers an ominous event when the player enters a village or trial chambers.
  BAD_OMEN:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Reduces the cost of villager trades.
  HERO_OF_THE_VILLAGE:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    apply: false # Disable applying from victory in village

  # Causes the player's vision to dim occasionally.
  DARKNESS:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    apply: false # Disable applying from mobs

  # Causes trial spawners to become ominous.
  TRIAL_OMEN:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Triggers a raid when a player enters a village.
  RAID_OMEN:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Emits a wind burst upon death.
  WIND_CHARGED:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Creates cobwebs upon death.
  WEAVING:
    splash: true
    arrow: true
    dispenser: true
    drink: true

  # Causes slimes to spawn upon death.
  OOZING:
    splash: true
    arrow: true
    dispenser: true
    drink: true
    on_entity: true

  # Chance of spawning silverfish when hurt.
  INFESTED:
    splash: true
    arrow: true
    dispenser: true
    drink: true
```
***
# Installation
To successfully install the DisableEffects plugin, follow these steps:

## Step 1: Download the Plugin
- Obtain the latest version of the DisableEffects plugin .jar file from the [releases page](https://www.spigotmc.org/resources/disable-effects.119017/).

## Step 2: Place the File
- Move the downloaded .jar file into your server's `plugins` folder.  
  - The path typically looks like this: `/container/plugins/`

## Step 3: Restart the Server
- Restart your Minecraft server to load the new plugin. This can usually be done by using the following command in your server console: `restart`
Alternatively, you can stop the server and start it again manually.

## Step 4: Verify Installation
- Check if your server loaded the plugin. Run in your server console: `pl` or `plugins` and check if `DisableEffects` is green.

## Step 5: Configure the Plugin
- Open the `config.yml` in the `DisableEffects` folder within the `plugins` directory. 
  - The path typically looks like this: `/container/plugins/DisableEffects`
- Configure the plugin as desired to tailor the plugin to your server's needs. [Default file](https://github.com/Asmodeus1354/OdysseyPlugins/wiki/DisableEffects#configuration)
***
# FAQ
If you encounter any issues, [join our discord](https://discord.gg/gx2Y79wQk4) and [open a ticket here](https://discord.com/channels/1162779774893174884/1250855040168493067).

