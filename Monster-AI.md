# Monster AI

**Namespace:** `Server.Mobiles` **File:** `Scripts/Mobiles/AI/MonsterAI.cs` **AI Type:** `AIType.AI_Melee` / `AIType.AI_Mage`

Monster AI is the primary behavior controller for hostile creatures in ServUO. It drives combat initiation, target acquisition, ability usage, and retreat logic for monsters ranging from simple melee fighters to complex spellcasting bosses.

---

## Overview

Unlike [[Animal AI]], Monster AI is aggro-driven. Creatures using Monster AI will:

- Auto-detect and aggro nearby players within `RangePerception`
- Pursue fleeing targets across large distances
- Use combat abilities, spells, and special moves
- Call for help from nearby allies of the same type
- Respawn at their original spawn point after death

---

## AI Subtypes

ServUO provides several Monster AI variants that extend the base combat logic:

| AI Type | Behavior |
|---|---|
| `AI_Melee` | Charges target, uses melee attacks only |
| `AI_Mage` | Maintains distance, casts spells |
| `AI_Archer` | Maintains range, fires projectiles |
| `AI_Animal` | Non-hostile, flees instead of fighting |
| `AI_Vendor` | Vendor NPC interaction logic |
| `AI_BaseHybrid` | Mixed melee and magic |

The AI type is assigned in the creature constructor:

```csharp
public class Dragon : BaseCreature
{
    public Dragon() : base(AIType.AI_Mage, FightMode.Closest, 10, 1, 0.2, 0.4)
    {
        // ...
    }
}
```

---

## Combat Behavior

### Target Acquisition

Monsters scan for targets each AI tick using `FightMode`, which determines priority:

| FightMode | Target Priority |
|---|---|
| `Closest` | Nearest valid target |
| `Weakest` | Target with lowest HP |
| `Strongest` | Target with highest HP |
| `Aggressor` | Last creature to attack the mobile |
| `Evil` | Targets with Karma < 0 |

### Movement and Pursuit

- Monsters move toward their target each tick
- If a target leaves `RangePerception`, the monster may give up pursuit
- `ActiveSpeed` and `PassiveSpeed` control movement timing

### Special Abilities

Creatures override `OnThink()` or use `WeaponAbility` hooks to trigger special moves during combat. Many boss creatures use timed ability cooldowns checked against `DateTime.Now`.

---

## Flee Behavior

Some monsters are configured to flee at low HP using the `Barding` difficulty system or by overriding `OnGaveMeleeAttack` / `OnGotMeleeAttack`. The base Monster AI does not flee by default — flee logic must be explicitly added per creature.

---

## Summoned Creature Behavior

Summoned monsters (via spells or abilities) share the same AI types but are flagged as temporary:

- Expire after a set duration (`Summoned = true`)
- Attack the summoner's current target
- Do not drop loot

---

## Common Creatures Using Monster AI

| Creature | AI Type | Notes |
|---|---|---|
| Orc | `AI_Melee` | Basic melee aggressor |
| Lich | `AI_Mage` | Spellcasting undead |
| Dragon | `AI_Mage` | Breath + melee hybrid |
| Centaur | `AI_Archer` | Ranged attacker |
| Balron | `AI_Mage` | High-level demon boss |

---

## See Also

- [[Animal AI]]
- [[BaseCreature]]
- [[Spawn System]]
- [[Commands Overview]]