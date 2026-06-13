# Stealing

**Namespace:** `Server` **File:** `Scripts/Skills/Stealing.cs` **Class:** `Stealing`

Stealing is a skill used to take items from other players or NPCs without their consent. It is the primary skill for the Thief profession in ServUO.

---

## Overview

Stealing allows:

- **NPC Stealing** — Taking items from NPC backpacks
- **Player Stealing** — Taking items from other players (restricted in Guarded Regions)
- **Container Stealing** — Taking items from ground-based containers
- **Item Weight** — Maximum stealable weight is determined by skill level

---

## Weight Limits

The maximum weight a thief can steal is:

```csharp
double maxWeight = (Caster.Skills[SkillName.Stealing].Value / 10.0);
```

At 100.0 Stealing, a thief can steal items up to 10 stones in weight.

---

## Success and Detection

Success depends on:
1. **Skill Level** — Higher skill allows for heavier items and better success.
2. **Item Weight** — Heavier items are harder to steal.
3. **Guard Zones** — Stealing in a guarded region will result in "Guard Whacking" if detected.
4. **Snooping** — You must successfully `Snoop` a container to see its contents before stealing.

---

## Notoriety Impact

Stealing from a non-aggressive target makes the thief **Criminal**. If the thief is in a guild, stealing from a non-guildmate may have further consequences.

---

## Configuration

| Setting | Description |
|---|---|
| `Stealing.Check` | Core logic for success and detection rolls |
| `Stealing.MaxWeight` | 1/10th of skill value |
| `Stealing.SnoopRequired` | Boolean indicating if container must be snooped first |

---

## See Also

- [[Snooping]]
- [[Hiding]]
- [[Stealth]]
- [[Skill System Overview]]