# Initial Setup & File Structure

After the first server launch, the mod creates a primary folder named `BS_KeyRoom` inside your server's profile directory (`$profile:`). Understanding this structure is key to configuring the mod.

## Folder Structure
$profile/
└── BS_KeyRoom/

├── DoorConfigs/             <-- Individual door configuration files (.json) go here.
│   └── GreenMontainRedKeycard.json (An example file is created automatically)

├── logs/                    <-- Detailed logs for debugging.

├── BS_KeyRoom_Settings.json   <-- Main settings file (global loot pools, debug mode, etc.).

├── BS_KeyRoom_ItemNames.json  <-- Keycard/item names, descriptions, and use counts.

├── BS_KeyRoom_Cooldowns.json  <-- Stores active door cooldowns. (Auto-generated, do not edit).

└── admins.txt               <-- List of Steam64IDs for admins who can use reload commands.


## Initial Configuration Steps

Before creating your custom doors, you should configure these essential files.

### 1. Set Up Admins (`admins.txt`)

This file grants users access to admin-only features, primarily the `!kcreload` chat command.

* Open `admins.txt`.
* Add the **Steam64ID** of each admin on a new line. You can find a player's Steam64ID using services like [steamid.io](https://steamid.io/).

**Example:**
76561198000000001
76561198000000002
### 2. Review Main Settings (`BS_KeyRoom_Settings.json`)

This is the main configuration file. For now, the most important setting is `debug_build`.

* `"debug_build": true` - Enables the in-game admin tool for easily creating door configs.
* `"debug_build": false` - Disables the tool. **This should be set to `false` on a live server for security.**

We will cover the other settings in the [Main Settings File](https://github.com/cjcarw/BS-KeyRoom/wiki/Main-Settings-(BS_KeyRoom_Settings.json)) guide.

### 3. Understand Key Configuration (`BS_KeyRoom_ItemNames.json`)

This file allows you to define which items act as keys, what they are called, and how many uses they have. No changes are required initially, but it's good to know where it is. We cover this in detail in the [Key Configuration](https://github.com/cjcarw/BS-KeyRoom/wiki/Key-Configuration-(BS_KeyRoom_ItemNames.json)) guide.

## Next Steps

Now you're ready to start creating your first custom door event. See the [Door Configuration](https://github.com/cjcarw/BS-KeyRoom/wiki/Door-Configuration) guide.

