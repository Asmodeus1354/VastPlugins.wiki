# Description
Need a simple way to disable crafting recipes on your server? This lightweight plugin lets you easily block crafting recipes, helping you maintain control over what items players can create.
***
# Configuration
Configuring restrictions and permissions for crafting actions
```
# If you want to disable all crafting recipes
disable_all: false

# Disable a specific crafting recipes
# without # in front!
disable_recipe:
  #- carrot_on_a_stick
```
***
# Installation
To successfully install the DisableCraftingRecipe plugin, follow these steps:

## Step 1: Download the Plugin
- Obtain the latest version of the DisableCraftingRecipe plugin .jar file from the [releases page](https://www.spigotmc.org/resources/disablecraftingrecipe.119563/).

## Step 2: Place the File
- Move the downloaded .jar file into your server's `plugins` folder.  
  - The path typically looks like this: `/container/plugins/`

## Step 3: Restart the Server
- Restart your Minecraft server to load the new plugin. This can usually be done by using the following command in your server console: `restart`
Alternatively, you can stop the server and start it again manually.

## Step 4: Verify Installation
- Check if your server loaded the plugin. Run in your server console: `pl` or `plugins` and check if `DisableCraftingRecipe` is green.

## Step 5: Configure the Plugin
- Open the `config.yml` in the `DisableCraftingRecipe` folder within the `plugins` directory. 
  - The path typically looks like this: `/container/plugins/DisableCraftingRecipe`
- Configure the plugin as desired to tailor the plugin to your server's needs. [Default file](https://github.com/Asmodeus1354/OdysseyPlugins/wiki/DisableCraftingRecipe#configuration)
***
# FAQ
If you encounter any issues, [join our discord](https://discord.gg/gx2Y79wQk4) and [open a ticket here](https://discord.com/channels/1162779774893174884/1250855040168493067).
