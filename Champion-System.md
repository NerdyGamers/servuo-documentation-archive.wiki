# Champion System

**Namespace:** `Server.Engines.CannedEvil` **File:** `Scripts/Engines/CannedEvil/ChampionSpawn.cs` **Class:** `ChampionSpawn`

The Champion System (Canned Evil) is a high-end PvM engine that manages wave-based monster spawns, altar progression, and ultimate boss encounters (Champions). It is the primary source for Power Scrolls and high-level artifacts.

---

## Overview

A Champion Spawn consists of:
- **The Altar** — The central hub where red and white candles track progression.
- **The Waves** — Four stages of monsters, increasing in difficulty.
- **The Champion** — A unique boss mobile that spawns once 16 red candles are lit.
- **The Rewards** — Power Scrolls and gold distributed to top damagers and contributors.

---

## Progression Logic

Progression is tracked via `White Candles` (percentage to next red candle) and `Red Candles` (overall stage).

```csharp
public virtual void AdvanceLevel()
{
    // 1. Check if enough monsters have been killed
    // 2. Add Red Candle
    // 3. Update Spawn Level (1-4)
}
```

### Spawn Stages
| Stage | Monster Difficulty | Red Candles |
|---|---|---|
| 1 | Low (e.g., Slimes, Snakes) | 1-4 |
| 2 | Medium (e.g., Orcs, Gargoyles) | 5-8 |
| 3 | High (e.g., Drakes, Liches) | 9-12 |
| 4 | Elite (e.g., Dragons, Daemons) | 13-16 |

---

## Distribution of Rewards

Upon the Champion's death, the server calculates the contribution of all nearby players.

| Reward Type | Distribution |
|---|---|
| **Power Scrolls** | Randomly assigned to top damagers/healers in the region |
| **Gold** | Scattered on the ground around the altar |
| **Artifacts** | Dropped directly into player backpacks |

---

## Configuration

| Property | Default | Description |
|---|---|---|
| `SpawnMod` | 1.0 | Multiplier for monster density |
| `Active` | true | Whether the spawn is currently running |
| `RestartDelay` | 10-60m | Time before the spawn can be restarted |

---

## See Also

- [[Spawn System]]
- [[Loot System]]
- [[Monster AI]]
- [[Regions Overview]]