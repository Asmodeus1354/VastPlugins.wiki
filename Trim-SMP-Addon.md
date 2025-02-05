# Description
The Trim SMP Plugin Addon introduces unique custom swords with powerful abilities and exclusive textures, enhancing gameplay and adding variety to your server!
> This plugin is NOT the real Trim SMP plugin, i made the abilities and textures myself (with a little help). 

***

# Trim Sword Abilities

### **Coast**
- Effect: Grants the player **Speed III** for **10 seconds**.
> Cooldown: **30 seconds**.

### **Eye**
- Effect: Marks a target as **"spotted"**, causing them to **glow for 10 seconds**.
- Additional Effects: Makes the target **jump up, then drop down**.
- Cooldown: **60 seconds**.

### **Host**
- Effect: Launches a **Tornado Blade** that damages nearby mobs.
- Cooldown: **30 seconds**.

### **Dune**
- Effect: Removes **hunger** and applies **Saturation** for **10 seconds**.
- Cooldown: **30 seconds**.

### **Raiser**
- Effect: **Dashes** the player forward.
- Cooldown: **10 seconds**.

### **Rib**
- Effect: Grants **20% increased damage** and **Fire Resistance** for **10 seconds**.
- Cooldown: **60 seconds**.

### **Shaper**
- Effect: Grants **Invisibility** for **10 seconds**.
- Cooldown: **60 seconds**.

### **Vex**
- Effect: **Teleports** the player to their cursor location (max **20 block range**).
- Cooldown: **60 seconds**.

### **Snout**
- Effect: Spawns **two Piglin Brutes**.
- Cooldown: **120 seconds**.

### **Wayfinder**
- Effect: Summons a **lightning bolt** within a **10-block radius**.
- Cooldown: **120 seconds**.

### **Sentry**
- Effect: Reduces **damage taken by 50%** for **10 seconds**.
- Cooldown: **60 seconds**.

### **Silence**
- Effect: Causes the player to **jump**, and upon impact, applies **Darkness** to all players within **20 blocks**.
- Cooldown: **60 seconds**.

### **Wild**
- Effect: Applies **Glow** and **Strength I** for **10 seconds**.
- Cooldown: **60 seconds**.

### **Ward**
- Effect: Grants **Strength I, Speed I, and Glow** for **10 seconds**.
- Cooldown: **60 seconds**.

### **Tide**
- Effect: Causes the player to **jump** and grants **Night Vision II (10s)** and **Dolphin's Grace II (20s)**.
- Cooldown: **60 seconds**.

### **Spire**
- Effect: Launches an **arrow** that flies toward a target, dealing **damage** and applying **burn effects** to nearby mobs.
- Cooldown: Not specified.

# Configuration
To modify the configuration of a trim, please refer to the [ExecutableItems wiki](https://docs.ssomar.com/executableitems/information-ei). Alternatively, you can join our [Discord server](https://discord.gg/gx2Y79wQk4) for assistance, and our team will be happy to help you.

***

# Installation
To successfully install the Trim SMP add-on, follow these steps:
> WARNING: This will not work on [Aternos Servers](https://aternos.org)

## Step 1: **Download the Addons:**
   - Download the Trim SMP Addon from the following link: [Bliss SMP Plugin](https://www.spigotmc.org/resources/bliss-smp-plugin-spigot-paper.113775/).
   - Download the Executable Items Plugin from this link: [Executable Items Plugin](https://www.spigotmc.org/resources/⚔%EF%B8%8F-executableitems-⭐-custom-tools-weapons-armor-set-potions-mmo-items-vouchers-cosmetics-⭐.83070/). Make sure to use Version 4.4.

## Step 2: **Place the Executable Items Plugin:**
   - Move the Executable Items .jar file into your server's `plugins` folder.

## Step 3: **Start Your Server:**
   - Launch your server to load the plugins.

## Step 4: **Verify Plugin Installation:**
   - Check if Executable Items is loaded correctly by using the command `/pl`. Ensure that ExecutableItems is displayed in green. If it is not, visit the [Executable Items support page](https://docs.ssomar.com/executableitems/information-ei) for assistance.

## Step 5: **Prepare the Executable Items Folder:**
   - Navigate to the generated Executable Items folder.

## Step 6: **Extract the Trim SMP Addon:**
   - Extract the [Trim-Plugin-Addon 1.X] from the downloaded zip file. For guidance on extraction, refer to the following links:  
     - [Click here for Windows](https://support.microsoft.com/en-us/windows/zip-and-unzip-files-f6dde0a7-0fec-8294-e1d3-703ed85e7ebc)  
     - [Click here for Linux](https://linuxize.com/post/how-to-unzip-files-in-linux/)  
     - [Click here for Mac](https://www.parallels.com/blogs/zip-mac/)

## Step 7: **Place the Extracted Files:**
   - Move the extracted files into the `ExecutableItems/Items` directory.

## Step 8: **Restart Your Server:**
   - Restart your server to complete the installation process.

Following these steps will ensure that both the Bliss SMP Addon and the Executable Items Plugin are correctly installed and configured on your server.

***

# FAQ
## How can everyone use the trims?
Please follow these instructions to give everyone the permission to use the gems:
1. You need to add [LuckPerms](https://luckperms.net/) to your server.
2. Restart your server.
3. Check if LuckPerms is installed by running `/pl` and make sure `LuckPerms` is green.
4. Use the command `/lp group default permission set ei.item.* true` to give everyone the permission to use the gems

## How do I get the trims?
1. Run the command `/ei editor`
2. Check the renamed chests for the directory `Trim SMP`
3. Click on it, and just `shift right click` to give to yourself!
Or run the command `/ei editor give @p [Trim NAME]` (e.g: Ward)
For example: `ei editor give @p Ward`

## What are the recipes for each trim?
The plugin does not include recipes! Consider downloading [CustomCrafting](https://www.spigotmc.org/resources/customcrafting-advanced-custom-recipe-plugin-1-17-1-1-20-6-free.55883/) and add it to your server! Please don't ask us for help and join there support if you need help! [Their discord server](https://discord.com/invite/qGhDTSr)

## The trims are just random items!
### Single Player
Following these steps will successfully install and apply your new resource pack in Minecraft!
1. **Open Minecraft.**
2. **Access the Game Menu:**
   - If you are currently in a Minecraft world, press 'Escape' to pause the game. If you are at the main menu, you can skip this step.
3. **Navigate to Resource Packs:**
   - Click the "Resource Packs" button. (If you do not see this option, go to "Options" first.)
4. **Open the Resource Pack Folder:**
   - Click the "Open Resource Pack Folder" button. This action will open the folder where Minecraft stores all texture packs. 
   - If nothing happens, you may need to locate the folder manually. Depending on your operating system, the folder is located at:
      - Windows: `%appdata%\.minecraft\resourcepacks`
      - GNU/Linux: `~/.minecraft/resourcepacks` (This folder may be hidden in the Home directory)
      - macOS: `~/Library/Application Support/minecraft/resourcepacks` (This folder may be hidden)
5. **Place the Resource Pack:**
   - You do not need to close Minecraft to place the resource pack in the open folder.
6. **Select the Resource Pack:**
   - After a few seconds, the resource pack will appear in Minecraft. Select it and click "Done."
7. **Apply and Enjoy:**
   - The resource pack is now applied. You can load your world and see the difference. If Minecraft did not update the resource pack, simply exit and reopen the resource packs screen.

### Multiplayer
Following these steps will successfully install and apply your new resource pack on your Minecraft Server using [MCPacks](https://mc-packs.net/)!
1. Visit the [MCPacks Website](https://mc-packs.net/).
2. Press `Choose File`, then select your resource pack file.
![Picture](https://cdn.apexminecrafthosting.com/img/uploads/2022/06/30203627/ResourcePacks-Upload.png)
3. Use the `Upload` button to process the pack.
4. When complete, make note of the `Download URL` and `SHA-1 Hash`.
![Picture](https://cdn.apexminecrafthosting.com/img/uploads/2022/06/30203638/ResourcePacks-Results.png)
5. Install ForcePack [from Spigot](https://www.spigotmc.org/resources/forcepack.45439/) _(free)_
6. Use [ForcePack Wiki](https://fortitude.islandearth.net/forcepack/installation) to install it correctly on your server
  - If you want to install it on a Spiot/Paper server use the [ForcePack Wiki (Spigot/Paper)](https://fortitude.islandearth.net/forcepack/configuration#configuring-the-resource-pack-on-spigotpaper) to install it.
  - If you want to install it on a Proxy use the [ForcePack Wiki (Proxy)](https://fortitude.islandearth.net/forcepack/configuration#configuring-the-resource-pack-on-a-proxy) to install it.
7. Restart your server

## The plugin doesn't work! I have an [Aternos Server](https://aternos.org)
The plugin does **not** work on [Aternos Server](https://aternos.org). Please try **another** server host.
> WHY?
> Aternos does not allow uploading files.
> Read more in their Wiki [Uploading files and FTP access](https://support.aternos.org/hc/en-us/articles/360027235831-Uploading-files-and-FTP-access)

## Another Question?
If you encounter any issues, [join our discord](https://discord.gg/gx2Y79wQk4) and [open a ticket here](https://discord.com/channels/1162779774893174884/1250855040168493067).