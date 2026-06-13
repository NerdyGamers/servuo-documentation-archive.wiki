# Targeting Logic Deep Dive

**Namespace:** `Server.Mobiles` **File:** `Scripts/Mobiles/AI/BaseAI.cs`, `Server/Mobile.cs` **Key Method:** `AcquireTarget()`

Targeting logic is the core of combat engagement in ServUO. It determines which mobiles a creature will attack, when it will switch targets, and how it prioritizes threats.

---

## Overview

A mobile's targeting process follows three main steps:
1. **Perception** — Scanning for mobiles within `RangePerception`.
2. **Filtering** — Excluding mobiles based on `FightMode` and `Notoriety`.
3. **Prioritization** — Selecting the "best" target from the valid candidates.

---

## The AcquireTarget Method

The `AcquireTarget()` method is called during each AI tick. It performs a sphere-search around the mobile:

```csharp
public virtual bool AcquireTarget()
{
    // 1. Iterate through nearby mobiles
    // 2. Check if mobile is a valid target (Aggressor, Criminal, etc.)
    // 3. Apply FightMode logic
}
```

---

## FightMode Priority

The `FightMode` property determines the sorting logic for potential targets:

| Mode | Logic | Use Case |
|---|---|---|
| `Closest` | `DistanceTo(m)` | Default for most melee monsters |
| `Strongest` | `m.HitsMax` | Used by bosses to target tanks |
| `Weakest` | `m.Hits` | Used by "smart" AI to finish off low-HP players |
| `Evil` | `m.Karma < 0` | Used by Paladins or "Good" aligned creatures |
| `Aggressor` | `m == Combatant` | Only attacks those already in a duel/fight |

---

## Notoriety and Aggression

Targeting is heavily influenced by the `Notoriety` system. Hostile AI will generally ignore:
- **Innocents** (Blue) if the mobile is not "Evil" or "Aggressive".
- **Guildmates** or **Allies**.
- **Invulnerable** mobiles (Staff).

### Aggro Locks
Once a target is acquired, the AI usually "locks" on. However, if a new mobile deals significant damage, the AI may switch based on the `DamageTaken` table.

---

## Scripting Custom Targeting

You can override `AcquireTarget` to create specialized behavior:

```csharp
public override bool AcquireTarget()
{
    // Custom logic: Only target players wearing metal armor
    // Or: Prioritize casters (Mobile.Mana > 50)
    return base.AcquireTarget();
}
```

---

## See Also

- [[Monster AI]]
- [[Animal AI]]
- [[Combat System]]
- [[Notoriety System]]