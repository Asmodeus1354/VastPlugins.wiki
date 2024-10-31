# Description
Enhance your Minecraft server with robust teleportation controls and protection settings! This plugin allows you to restrict teleportation in spectator mode and specified worlds while providing customizable permissions and error messages. Effortlessly manage player actions and log teleport attempts for improved server security and player experience.

# Documentation
Configuring restrictions and permissions for teleport actions

`############################################################`
`# +------------------------------------------------------+ #`
`# |                  Teleport Settings                   | #`
`# +------------------------------------------------------+ #`
`############################################################`

`# Spectator Settings`
`spectator:`
  `# Disable teleportation in spectator mode`
  `disable_spectator_teleport: true`
  
  `# Permission to bypass spectator teleport restriction`
  `bypass_permission: "at.bypass.spectator"`
  
  `# Error message shown when teleportation in spectator mode is denied`
  `error_message: "§cYou are not allowed to teleport in spectator mode."`
  
  `# Log each denied spectator teleport attempt to console`
  `log: true`

`# World Teleportation Restrictions`
`worlds:`
  `# List of worlds where teleportation is restricted`
  `disable_teleport_in_worlds:`
  `#- world_name_here`

  `# Permission to bypass world teleport restriction`
  `bypass_permission: "at.bypass.world"`
  
  `# Error message shown when teleportation to restricted world is denied`
  `error_message: "§cYou are not allowed to teleport to this world."`
  
  `# Log each denied world teleport attempt to console`
  `log: true`

`# General Teleport Logging`
`# Logs every teleport event with the player’s previous and new coordinates`
`log_all_teleports: true`
