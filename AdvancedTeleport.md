# Description
Enhance your Minecraft server with robust teleportation controls and protection settings! This plugin allows you to restrict teleportation in spectator mode and specified worlds while providing customizable permissions and error messages. Effortlessly manage player actions and log teleport attempts for improved server security and player experience.

# Documentation
Configuring restrictions and permissions for teleport actions

## Default Settings
Settings to restrict player actions, including teleport limitations in spectator mode and world-specific restrictions.
### Spectator Settings
- **disable_spectator_teleport:** `true`  
  Disables teleportation in spectator mode without the specified bypass permission.
- **bypass_permission:** "at.bypass.spectator"  
  Grants permission to bypass spectator teleport restrictions.
- **error_message:** "§cYou are not allowed to teleport in spectator mode."  
  Displays this message when teleporting in spectator mode is denied.
- **log:** `true`  
  Logs each denied spectator teleport attempt to the console.

### World Teleportation Restrictions
- **disable_teleport_in_worlds:**  
  A list of worlds where teleportation is restricted. Example:  
  - world_name_here
- **bypass_permission:** "at.bypass.world"  
  Grants permission to bypass world teleport restrictions.
- **error_message:** "§cYou are not allowed to teleport to this world."  
  Displays this message when teleporting to restricted worlds is denied.
- **log:** `true`  
  Logs each denied world teleport attempt to the console.

### General Teleport Logging
- **log_all_teleports:** `true`  
  Logs every teleport event, detailing the player’s previous and new coordinates.
