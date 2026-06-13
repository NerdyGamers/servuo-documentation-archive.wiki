# World Generation

**Namespace:** `Server` **File:** `Server/World.cs`, `Scripts/Misc/` **Class:** `World`

World Generation in ServUO refers to the process by which the persistent game world is initialized, saved, and loaded. The `World` class manages the global registry of all `Item` and `Mobile` instances.

---

## Overview

The ServUO world is not procedurally generated at runtime — instead, it loads pre-placed objects from save files (`*.bin`). The initial world state is populated by `Decoration` scripts that stamp items at fixed coordinates, and by `Spawner` objects that create mobiles dynamically.

---

## World Save / Load

The world save system serializes all `Item` and `Mobile` instances to binary files:

| File | Contents |
|---|---|
| `Saves/Items/items.bin` | All Item instances |
| `Saves/Mobiles/mobiles.bin` | All Mobile instances |
| `Saves/Guilds/guilds.bin` | Guild data |
| `Saves/Regions/regions.bin` | Dynamic region data |

Save is triggered:
- Manually via `[Save` command
- Automatically on a configurable timer
- Automatically on server shutdown

---

## World Static Class

The `World` class provides global access to all registered objects:

```csharp
// Get a mobile by serial
Mobile m = World.FindMobile(new Serial(0x00001234));

// Get an item by serial
Item i = World.FindItem(new Serial(0x400A5678));

// Iterate all mobiles
foreach (Mobile mobile in World.Mobiles.Values)
{
    // ...
}
```

---

## World Initialization

On server start, the world loads in this sequence:

1. Core engine initializes
2. All scripts are compiled and loaded
3. `World.Load()` restores all Items and Mobiles from save files
4. `EventSink.WorldLoad` fires
5. Spawners begin generating mobiles
6. Server opens to connections

If no save files exist (first run), the world is empty until decoration scripts are run.

---

## Decoration Scripts

Decoration scripts place static world objects:

```csharp
public class MyDecoration
{
    public static void Configure()
    {
        // Run on server start to place items
        Add(new MyItem(), Map.Felucca, 1496, 1628, 10);
    }

    private static void Add(Item item, Map map, int x, int y, int z)
    {
        item.MoveToWorld(new Point3D(x, y, z), map);
    }
}
```

---

## Maps

ServUO supports multiple named maps:

| Map | Description |
|---|---|
| `Map.Felucca` | Original Ultima Online world |
| `Map.Trammel` | Mirror of Felucca, no PvP |
| `Map.Ilshenar` | Third Dawn expansion map |
| `Map.Malas` | Age of Shadows expansion map |
| `Map.Tokuno` | Samurai Empire expansion map |
| `Map.TerMur` | Stygian Abyss expansion map |
| `Map.Internal` | Server-internal map (housing storage, etc.) |

---

## See Also

- [[Spawn System]]
- [[Regions Overview]]
- [[Housing System]]
- [[Commands Overview]]