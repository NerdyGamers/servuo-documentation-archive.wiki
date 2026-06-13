# Spawn System

**File:** `Scripts/Engines/Spawner/Spawner.cs`
**Class:** `Spawner`
**Inherits from:** `Item`

The ServUO Spawn System controls how and where creatures, NPCs, and items appear in the world. Spawners are invisible items placed in the world by server administrators. They periodically create new instances of their configured entries within a defined radius.

---

## Overview

Spawners are the backbone of world population in ServUO. Each spawner holds a list of entity types to spawn, and will create them on a timer within a walk radius. When a spawned entity dies or is deleted, the spawner eventually replaces it.

Key behaviors:
- Spawns creatures/NPCs/items at configurable intervals
- Respects a maximum count of simultaneous spawns
- Supports walk range to scatter spawns
- Can be enabled/disabled at runtime
- Supports multiple spawn types in one spawner (weighted or random)

---

## Spawner Properties

| Property | Type | Description |
|---|---|---|
| `Count` | `int` | Maximum number of entities to maintain |
| `HomeRange` | `int` | Radius in tiles that spawned entities wander from the spawner |
| `WalkingRange` | `int` | Radius in tiles from the spawner where new entities can be placed |
| `MinDelay` | `TimeSpan` | Minimum time between spawn attempts |
| `MaxDelay` | `TimeSpan` | Maximum time between spawn attempts |
| `Running` | `bool` | Whether the spawner is currently active |
| `Group` | `bool` | If true, spawns all entries at once instead of one at a time |
| `Team` | `int` | Combat team assigned to all spawned creatures |
| `SpawnNames` | `List<string>` | List of type names to spawn |

---

## How Spawning Works

1. The spawner's internal timer fires between `MinDelay` and `MaxDelay`.
2. If the current spawn count is below `Count`, the spawner picks a random entry from `SpawnNames`.
3. It attempts to place the entity within `WalkingRange` tiles of the spawner's location.
4. The entity is added to the spawner's tracked list.
5. When a tracked entity is deleted (killed, decayed, etc.), the spawner decrements its count.
6. On the next timer tick, it will attempt to refill.

---

## Placing a Spawner In-Game

Staff with GM access can place spawners using the `[add Spawner` command or the `[spawner` command shortcut.

```
[add Spawner
```

After placing, double-click the spawner gem to open its configuration gump, where you can:
- Add spawn entries by type name
- Set count, delays, and ranges
- Start or stop the spawner
- Trigger a manual spawn or respawn

---

## Spawner Configuration Gump

The spawner gump exposes all key fields directly:

| Field | Description |
|---|---|
| Entries list | Add/remove spawn type names |
| Count | Max simultaneous spawns |
| Min Delay / Max Delay | Respawn timer range |
| Home Range | Wander radius for spawned entities |
| Walk Range | Placement radius for new spawns |
| Running | Toggle spawner on/off |
| Respawn | Immediately fill all spawn slots |
| Total Reset | Delete all current spawns and refill |

---

## Scripting with Spawners

You can create and configure spawners entirely in C# for custom systems:

```csharp
Spawner spawner = new Spawner();
spawner.MoveToWorld(new Point3D(1000, 1000, 0), Map.Felucca);

spawner.SpawnNames.Add("Orc");
spawner.SpawnNames.Add("OrcBrute");
spawner.Count = 5;
spawner.MinDelay = TimeSpan.FromMinutes(2);
spawner.MaxDelay = TimeSpan.FromMinutes(5);
spawner.HomeRange = 10;
spawner.WalkingRange = 5;
spawner.Running = true;
```

---

## XML Spawner

ServUO also includes an extended spawner called **XmlSpawner**, which supports:
- Conditional spawn logic (time of day, player count, etc.)
- Triggering events on spawn
- Attaching attachments to spawned entities
- Region-based spawn groups
- Import/export of spawn data as XML files

XmlSpawner is located in `Scripts/Engines/XMLSpawner/` and has its own separate documentation.

---

## Spawn Entry Format

Spawn entries are plain type names as strings. The spawner resolves them via `ScriptCompiler.FindTypeByName()`:

```
Orc
OrcBrute
Ettin
Gold          <- Can spawn items too
TreasureChest
```

If the type name cannot be resolved at runtime, the spawner will log a warning and skip that entry.

---

## Tips

- Keep `Count` reasonable — high counts in small areas can cause performance issues.
- Use `Group = true` when you want a coordinated group spawn (e.g. an escort party) to appear all at once.
- `HomeRange` controls how far spawned creatures wander, not where they initially appear — use `WalkingRange` for initial placement spread.
- Spawners persist across server saves and restores via serialization.

---

## See Also

- [[BaseCreature]]
- [[XmlSpawner]]
- [[Regions Overview]]
- [[Commands Overview]]