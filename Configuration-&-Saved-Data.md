**Global Config** (`config/chestsorter.json`)

* Controls default settings for all newly created receiver chests.

   **`filterSlots`** _(Default: 9)_: The initial number of filter slots assigned to a receiver chest when first configured.

***

**World Data** (`<world_folder>/data/chestsorter/chest_sorter.dat`)
* Contains all active network links and individual receiver configurations for your save.

Per-Chest Slot Overrides: Change the slot_count value for a specific chest coordinate to expand or shrink its grid. The GUI dynamically resizes in-game.
Manual Network Editing: View and modify sender coordinates (nodes) and linked output locations (receivers).

Example `chest_sorter.dat`:

    "": {
       data: {
           // Sender Nodes: Stores connections between input chests and output chests
           nodes: [
                   {
                       owner: "UUID", // Player UUID who created the connection
                       position: ints(-40, -60, 12),              // Sender (Input) chest coordinates [X, Y, Z]
                       receivers: [                                 // List of connected Receiver chest coordinates
                           ints(-44, -60, 7),
                           ints(-40, -60, 9),
                           ints(-43, -60, 12)
                    ]
                },
            ],
            // Receiver Configs: Stores custom slot counts and item filter rules for specific chests
            receiver_configs: [
                {
                    position: ints(-34, -60, 0),                 // Receiver chest coordinates [X, Y, Z]
                    slot_count: 9,                              // Overrides default slot count (GUI resizes to fit)
                    filters: [
                        {
                            slot: 0,                             // Filter slot index (0 = first slot)
                            filter: {
                                item: "minecraft:spruce_log",    // Filter item ID
                                max_count: 64                    // Configured item limit limit
                            }
                        }
                    ]
                }
            ]
        }
    }


**Note:** Always close the game or stop the server before editing `.dat` files manually.