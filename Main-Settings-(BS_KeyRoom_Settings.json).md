# Config: `BS_KeyRoom_Settings.json`

This file is the control center for the mod's global behavior and serves as a library for global loot pools that can be used by any door.

## Global Parameters

* `"debug_build": 0`
    * **Crucial setting.** When `1`, it activates the in-game Admin Tool (`BS_DoorLocker`) for creating door configs.
    * **IMPORTANT:** Always set this to `0` on a live server to prevent abuse.

* `"admin_log": 0`
    * When `1`, the mod will generate detailed logs in the `BS_KeyRoom/logs/` folder, recording player interactions with keycard doors. This is very useful for debugging.

* `"showDoorTimerText": 1`
    * When `1`, if a player looks at a door that is already open and on cooldown, it will display the time remaining before it closes (e.g., "Door closing in 5m 32s").

* `"enableRandomContainerRespawn": 1` and `"maxRandomContainers": 50`
    * These are legacy or experimental features. It's recommended to leave them at their default values.

## Global Loot Pools (`lootPools`)

The `lootPools` array allows you to define collections of items that can be referenced by any door configuration. This is efficient if you want to reuse the same loot table (e.g., "BasicMedical" or "Tier3_Weapons") across multiple locations.

### Structure of a Loot Pool

```json
{
    "lootPoolName": "Unique_Pool_Name",
    "rewards": [
        // ... array of item definitions ...
    ]
}

- "lootPoolName": A unique name you will use to reference this pool in your door configs.

- "rewards": An array of item objects. See the [Advanced Loot Configuration](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/cjcarw/BS-KeyRoom/wiki/Advanced-Loot-Configuration&authuser=1) page for a detailed breakdown of how to configure items, attachments, and quantities.
Example
```
"lootPools": [
    {
      "lootPoolName": "Military_Default",
      "rewards": [
        {
          "name": "AKM",
          "chanceToSpawn": 1.0,
          "quantityMin": 1,
          "quantityMax": 1,
          "attachments": [
            { "name": "Mag_AKM_30Rnd", "quantity": 1, "attachments": [] }
          ]
        },
        {
          "name": "PlateCarrierVest",
          "chanceToSpawn": 0.5,
          "quantityMin": 1,
          "quantityMax": 1,
          "attachments": []
        }
      ]
    },
    {
      "lootPoolName": "Medical_Default",
      "rewards": [
        {
          "name": "BandageDressing",
          "chanceToSpawn": 1.0,
          "quantityMin": 5,
          "quantityMax": 10,
          "attachments": []
        },
        {
          "name": "Morphine",
          "chanceToSpawn": 0.8,
          "quantityMin": 2,
          "quantityMax": 4,
          "attachments": []
        }
      ]
    }
]
```
In this example, two global loot pools are defined: Military_Default and Medical_Default. Any door can now be configured to spawn items from these pools.

