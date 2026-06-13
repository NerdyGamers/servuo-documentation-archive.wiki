# World Save System

**Namespace:** `Server` **File:** `Scripts/Misc/WorldSave.cs` **Class:** `World`

The World Save System in ServUO is responsible for serializing all dynamic state (Mobiles, Items, Guilds, etc.) into binary files. This process ensures data persistence across server restarts.

---

## Overview

A "World Save" involves:

- **Suspending state** — Temporarily pausing world changes to ensure consistency
- **Serialization** — Converting objects to binary format using `GenericWriter`
- **Output files** — Creating `.bin` files (Items.bin, Mobiles.bin, etc.) in the `Saves/` directory
- **Automatic intervals** — Configurable periodic saving

---

## Save Process

When a save is triggered:
1. All players receive a system message ("The world is saving...").
2. The server begins serializing all registered objects.
3. Once complete, files are moved from temporary `.bak` status to active status.
4. Persistence is confirmed to the console.

---

## Configuration

Settings are found in `Scripts/Misc/WorldSave.cs` or through console commands.

| Setting | Default | Description |
|---|---|---|
| `SaveStrategy` | Standard | How the server handles file writing |
| `SaveInterval` | 60 minutes | Time between automatic saves |
| `BackupCount` | 5 | Number of historical save versions to keep |

---

## Command Reference

| Command | Access | Effect |
|---|---|---|
| `[Save` | Administrator | Triggers an immediate world save |
| `[BackgroundSave` | Administrator | Triggers a save without pausing the world (strategy dependent) |

---

## Serialization Example

All saveable objects must implement `Serialize`.

```csharp
public override void Serialize( GenericWriter writer )
{
    base.Serialize( writer );
    writer.Write( (int) 0 ); // version
    writer.Write( m_MyData );
}
```

---

## See Also

- [[Serialization]]
- [[Server Configuration]]
- [[Timer System]]