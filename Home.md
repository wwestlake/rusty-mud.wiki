# Rusty MUD Wiki!

## Overview

Rusty MUD is a general-purpose MUD Server (Or will become that over time).  The Server will open encrypted listening ports: one for players to connect and another for bots or other Rusty MUD servers.  Additionally, a localhost port will be available for the server admin to gain direct access to the server with additional commands not available via remote.

The concept is basic to MUD in that it will operate on a grid of rooms where each room can have multiple exits to other rooms.  Every room will have an (X, Y, Z) coordinate in the grid.  Rooms will have descriptions, items, NPCs, and other facilities.

The engine will support quests, and stores (both user and admin stores), which can be maintained while the user is offline by an NPC. Other features include:

- Mining for resources
- Farming
- Combat, both PvP, and PvE
- Survival
- Construction of new rooms
- Crafting
- Automated Crafting
- Bots, both player, and admin.
    - Player Bots will have some restrictions
- Stat buffs/debuffs
- Player chat (possibly voice chat)
- Scripting language (not decided yet, possibly python)

