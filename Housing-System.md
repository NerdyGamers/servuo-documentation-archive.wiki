# Housing System

**Namespace:** `Server.Multis` **File:** `Scripts/Multis/BaseHouse.cs` **Base Class:** `BaseHouse`

The Housing System allows players to place, customize, and manage player-owned homes in the game world. Houses are multi-tile structures placed on the landscape and persist between server restarts.

---

## Overview

Player houses in ServUO are instances of `BaseHouse` or its subclasses. Houses occupy a region of land, restrict access through ownership and permissions, and provide storage via locked-down items.

---

## House Types

| House Type | Description |
|---|---|
| Classic Houses | Pre-defined small/medium/large house designs |
| Keep | Larger fortified structure |
| Castle | Largest pre-defined house structure |
| Custom Houses | Player-designed using the custom house tool |

Custom houses allow players to add and remove components on a tile-by-tile basis using `CustomHousePlacement`.

---

## Placing a House

Houses are placed with the House Placement Tool. The server checks:

- No overlap with other houses or blocked terrain
- Player does not already own a house (configurable)
- Location is within a placeable zone (not guarded towns, dungeons, etc.)

---

## House Ownership and Access

| Role | Permissions |
|---|---|
| Owner | Full control, can demolish, customize, co-own |
| Co-owner | Can lock down items, add/remove friends |
| Friend | Can enter, access unlocked containers |
| Public | Can enter if set to public, no container access |
| Banned | Cannot enter the house |

---

## Locking Down Items

Owners lock down items to prevent them from being picked up by others:

- `[LockDown` — locks the item under the cursor
- `[Release` — releases a locked item
- Houses have a maximum lockdown count based on house size

Items can also be secured (locked container accessible by owner/co-owners).

---

## House Region

Each house creates a `HouseRegion` covering its footprint:

- Restricts spellcasting and combat for non-combatants inside
- Defines the security boundary for access checks
- `OnEnter` / `OnExit` callbacks fire for tracking visitors

---

## BaseHouse Key Properties

| Property | Description |
|---|---|
| `Owner` | The PlayerMobile who owns the house |
| `CoOwners` | List of co-owning players |
| `Friends` | List of friend-access players |
| `Banned` | List of banned players |
| `LockDownCount` | Current number of locked items |
| `MaxLockDowns` | Maximum allowed lockdowns |
| `Region` | The HouseRegion instance |
| `Sign` | The house sign item |

---

## House Decay

Houses that are not refreshed decay over time. The decay system:

- Tracks `LastTraded` and `LastRefreshed` timestamps
- Sends warning messages as decay progresses
- Demolishes the house if it fully decays

---

## See Also

- [[Regions Overview]]
- [[Item System]]
- [[Commands Overview]]
- [[Gump System]]