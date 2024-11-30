# Description
AdvancedCommands is a versatile and powerful Minecraft plugin designed to streamline server management and enhance gameplay with customizable command execution. Whether you're an administrator or a player, this plugin offers unparalleled flexibility and control.
***
# Configuration
The configuration is fully automated and dynamically generated. No manual setup is required, as all actions can be managed directly through in-game commands. This makes it easy to add, edit, or remove scheduled commands and messages without needing to edit configuration files manually.

With just a few commands, you can effortlessly customize and fine-tune the plugin to suit your server's needs. All changes are reflected instantly, ensuring a seamless experience for administrators.

```
players:
  <player-uuid>:
    '<action-id>':
      command: <command-to-execute>
      delay: <delay-in-seconds>
      amount: <number-of-executions>
      executeOnce: <true|false>
      permission: [<required-permission-nodes>]
      message: <custom-message>
      world: [<applicable-worlds>]
      log: <true|false>

```
Field Descriptions

    <player-uuid>: The UUID of the player for whom the actions are defined.
    <action-id>: A unique identifier for the action (typically a numeric index).
    command: The command to execute (e.g., say Welcome to the server!).
    delay: The delay before executing the command, in seconds.
    amount: The number of times the command should execute.
    executeOnce:
        true: The command executes only once per player session.
        false: The command executes repeatedly based on the delay and amount specified.
    permission: A list of permissions required to trigger the command (empty if none required).
    message: A custom message sent to the player (optional).
    world: A list of worlds where the command applies (empty for all worlds).
    log:
        true: Logs the action for debugging or record-keeping.
        false: No logging for this action.


## Example
```
players:
  123e4567-e89b-12d3-a456-426614174000:
    '0':
      command: give %player% diamond 1
      delay: 10
      amount: 3
      executeOnce: true
      permission: [advancedcommands.use]
      message: Here’s a gift for you, %player%!
      world: [world_nether]
      log: true
```

***
# Installation
To successfully install the AdvancedTeleport plugin, follow these steps:

## Step 1: Download the Plugin
- Obtain the latest version of the AdvancedTeleport plugin .jar file from the [releases page](https://www.spigotmc.org/resources/advancedteleport.120417/).

## Step 2: Place the File
- Move the downloaded .jar file into your server's `plugins` folder.  
  - The path typically looks like this: `/container/plugins/`

## Step 3: Restart the Server
- Restart your Minecraft server to load the new plugin. This can usually be done by using the following command in your server console: `restart`
Alternatively, you can stop the server and start it again manually.

## Step 4: Verify Installation
- Check if your server loaded the plugin. Run in your server console: `pl` or `plugins` and check if `AdvancedTeleport` is green.

## Step 5: Configure the Plugin
- Open the `config.yml` in the `AdvancedTeleport` folder within the `plugins` directory. 
  - The path typically looks like this: `/container/plugins/AdvancedTeleport`
- Configure the plugin as desired to tailor the plugin to your server's needs. [Default file](https://github.com/Asmodeus1354/VastPlugins/wiki/AdvancedTeleport#configuration)
***
# FAQ
If you encounter any issues, [join our discord](https://discord.gg/gx2Y79wQk4) and [open a ticket here](https://discord.com/channels/1162779774893174884/1250855040168493067).

