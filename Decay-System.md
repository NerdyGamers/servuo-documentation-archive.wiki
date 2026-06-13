# Decay System

**Namespace:** `Server` **File:** `Scripts/Misc/Decay.cs`, `Scripts/Multis/BaseHouse.cs` **Class:** `HouseDecay`

The Decay System manages the gradual deterioration of player-owned structures and certain world items that are not refreshed over time. Unclaimed or abandoned houses decay and are eventually demolished.

---

## Overview

Decay affects:

- **Player houses** that are not visited or refreshed
- **Corpses** that decompose after a set time
- **Dropped items** left on the ground outside containers

---

## House Decay

Houses decay through multiple stages before demolition:

| Stage | Description |
|---|---|
| Healthy | Normal state |
| Slightly Worn | Minor visual decay |
| Somewhat Worn | Moderate decay |
| Fairly Worn | Severe decay, warnings sent |
| In Danger | Near demolition |
| Condemned | Will be demolished soon |

Progression through stages is governed by `HouseDecayDelay` (configurable).

---

## Refreshing a House

A house is refreshed when the owner (or a co-owner) logs in and enters the house region:

```csharp
// Manually refresh a house
house.LastRefreshed = DateTime.UtcNow;
```

GM commands can also refresh houses:
- `[RefreshHouse` — resets the decay timer for the targeted house

---

## Item Decay

Items dropped on the ground decay based on their `Decays` property and `DecayTime`:

```csharp
public class MyItem : Item
{
    public override bool Decays => true;
    public override TimeSpan DecayTime => TimeSpan.FromMinutes(15.0);
}
```

Items inside containers or locked down in houses do not decay.

---

## Corpse Decay

Player corpses decay after `Corpse.MonsterDecayTime` (typically 7 minutes for monster corpses, longer for player corpses). After decaying, the corpse is deleted and its contents dropped.

---

## Configuration

| Setting | Description |
|---|---|
| `HouseDecayDelay` | Time before each decay stage advances |
| `CorpseDecayTime` | Time until monster corpses vanish |
| `ItemDecayTime` | Default per-item ground decay time |

---

## See Also

- [[Housing System]]
- [[Item System]]
- [[World Generation]]
- [[Timer System]]