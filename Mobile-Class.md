# Mobile Class

**Namespace:** `Server` **File:** `Server/Mobile.cs` **Class:** `Mobile`

`Mobile` is the base class for all living entities in ServUO — players, NPCs, creatures, and vendors. It defines all core stats, movement, combat, inventory, and event hooks shared by every entity in the game world.

---

## Overview

Every `PlayerMobile`, `BaseCreature`, `BaseVendor`, and custom NPC inherits from `Mobile`. The class manages:

- Hit points, mana, and stamina
- Skills collection
- Equipment and backpack
- Movement and location
- Combat state and aggressor lists
- Speech and emote actions

---

## Core Stats

| Property | Description |
|---|---|
| `Hits` / `HitsMax` | Current and maximum hit points |
| `Mana` / `ManaMax` | Current and maximum mana |
| `Stam` / `StamMax` | Current and maximum stamina |
| `Str` / `Dex` / `Int` | Core attributes |
| `Karma` / `Fame` | Alignment and reputation values |
| `Kills` | Player kill count |

---

## Identity

| Property | Description |
|---|---|
| `Name` | Display name |
| `Serial` | Unique persistent identifier |
| `Body` | Graphical body type |
| `Hue` | Color override |
| `Female` | Gender flag |
| `Race` | Race (Human, Elf, Gargoyle) |

---

## Location

```csharp
// Get current position
Point3D loc = mobile.Location;
Map map = mobile.Map;

// Move mobile
mobile.MoveToWorld(new Point3D(1496, 1628, 10), Map.Felucca);

// Teleport (no animation)
mobile.Location = new Point3D(1496, 1628, 10);
```

---

## Inventory

```csharp
// Access backpack
Container pack = mobile.Backpack;

// Add item to backpack
mobile.AddToBackpack(new Gold(100));

// Check equipped item
Item weapon = mobile.FindItemOnLayer(Layer.OneHanded);
```

---

## Key Mobile Methods

| Method | Description |
|---|---|
| `SendMessage(string)` | Sends a system message to the mobile |
| `Say(string)` | Makes the mobile speak aloud |
| `Emote(string)` | Makes the mobile emote |
| `Damage(int, Mobile)` | Deals damage with a source |
| `Kill()` | Immediately kills the mobile |
| `Delete()` | Removes the mobile from the world |
| `CanSee(Mobile)` | Checks line of sight |
| `InRange(IPoint3D, int)` | Distance check |

---

## Virtual Overrides

Subclasses override these for custom behavior:

| Method | Fires When |
|---|---|
| `OnDoubleClick(Mobile)` | Player double-clicks this mobile |
| `OnSpeech(SpeechEventArgs)` | Mobile receives speech |
| `OnDeath(Container corpse)` | Mobile dies |
| `OnDamage(int, Mobile, bool)` | Mobile takes damage |
| `OnDelete()` | Mobile is about to be deleted |
| `OnLocationChange(Point3D)` | Mobile moves to a new location |

---

## See Also

- [[BaseCreature]]
- [[PlayerMobile]]
- [[Combat System]]
- [[Skill System]]