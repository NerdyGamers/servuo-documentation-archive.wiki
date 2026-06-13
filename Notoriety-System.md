# Notoriety System

**Namespace:** `Server` **File:** `Scripts/Misc/Notoriety.cs` **Class:** `Notoriety`

The Notoriety System determines the color displayed above a mobile's name, representing their moral alignment and criminal or murderer status. It governs whether attacking a mobile is considered criminal or harmful.

---

## Overview

Every mobile has a notoriety value that affects:

- The color of their overhead name label
- Whether guards will attack them
- Whether other players can attack them without penalty
- Karma and fame interactions

---

## Notoriety Values

| Value | Color | Description |
|---|---|---|
| `Innocent` | Blue | Non-aggressive, law-abiding player |
| `Ally` | Green | Member of same guild/ally |
| `CanBeAttacked` | Gray (light) | Can be attacked without going criminal |
| `Criminal` | Gray | Has committed a recent criminal act |
| `Enemy` | Orange | Enemy faction or guild war target |
| `Murderer` | Red | Enough short-term murder counts |
| `Invulnerable` | Yellow | GM/Staff or invulnerable creature |

---

## Computing Notoriety

`Notoriety.Compute(Mobile source, Mobile target)` returns the notoriety integer from source's perspective of target:

```csharp
int noto = Notoriety.Compute(attacker, target);
if (noto == Notoriety.Innocent)
    attacker.Criminal = true; // Attacking innocent flags attacker as criminal
```

---

## Criminal System

A player becomes criminal by:

- Attacking an innocent blue player
- Stealing from another player
- Various other flaggable acts

Criminal status lasts for `CriminalTime` (default 120 seconds). During this time:

- Guards will attack if the player enters a guarded region
- Other players can freely attack without penalty

---

## Murderer System

A player becomes a murderer (`red`) by accumulating enough murder counts:

- Each kill of an innocent player adds 1 short-term murder count
- Default threshold: 5 counts = red status
- Counts decay over time (configurable per server)
- Red players are KOS (kill on sight) in guarded areas

---

## Fame and Karma

Karma and Fame values also influence notoriety:

- High positive Karma → player is treated as more virtuous
- High negative Karma → player may be flagged as Evil target by certain creatures
- Fame is purely cosmetic (title prefix)

---

## See Also

- [[PlayerMobile]]
- [[Combat System]]
- [[Regions Overview]]
- [[Guild System]]