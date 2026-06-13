# Animal Taming

**Namespace:** `Server.Skills` **File:** `Scripts/Skills/AnimalTaming.cs` **Skill:** `SkillName.AnimalTaming`

Animal Taming is a skill that allows players to tame wild creatures and make them loyal companions. Tamed animals can follow, guard, and fight alongside their owners in combat.

---

## Overview

The `AnimalTaming` skill governs whether a taming attempt succeeds. Taming requires:

- A minimum skill level relative to the creature's `MinTameSkill`
- The player to be within taming range (typically 2-3 tiles)
- A sustained taming attempt that completes without interruption
- Use of the Animal Taming skill action on the target creature

Successful taming sets the creature's `ControlMaster` to the taming player.

---

## Skill Mechanics

### Minimum Tame Skill

Every tameable creature defines a `MinTameSkill` value in its constructor:

```csharp
public class Horse : BaseCreature
{
    public Horse() : base(AIType.AI_Animal, FightMode.Aggressor, 10, 1, 0.2, 0.4)
    {
        MinTameSkill = 29.1;
        Tamable = true;
        // ...
    }
}
```

The player's effective skill for taming checks also incorporates the `AnimalLore` skill:

- **Effective Skill** = `AnimalTaming` + (`AnimalLore` / 2) for difficulty checks

### Success Chance

| Condition | Effect |
|---|---|
| Skill >= MinTameSkill + 20 | Near-guaranteed success |
| Skill == MinTameSkill | ~50% success |
| Skill < MinTameSkill | Very low to zero chance |

### Taming Duration

Taming takes multiple seconds. If the player moves, is attacked, or cancels, the attempt fails. The creature may become briefly angered and attack.

---

## Slot System

Tamed creatures occupy **follower slots**. The player has a maximum number of follower slots based on their Magery, Necromancy, and Chivalry skills:

- Base max followers: **5 slots**
- Powerful creatures use more slots (e.g., a Greater Dragon costs 3 slots)
- Exceeding slot limit prevents commanding additional pets

---

## Control and Commands

Once tamed, pets respond to the following commands:

| Command | Effect |
|---|---|
| `All follow me` | Pets follow the player |
| `All guard me` | Pets protect the player |
| `All kill` | Pets attack current target |
| `All stop` | Pets halt all action |
| `All stay` | Pets remain in place |
| `All come` | Pets return to player |

Commands require the player to have sufficient `AnimalTaming` and `AnimalLore` skill to maintain control.

---

## Stable System

Pets can be stabled at NPC stablemasters:

- Stabling removes the pet from the world temporarily
- Unstabling retrieves the pet at full health
- Abandoned pets (not retrieved after a set period) may be released or deleted

---

## Tameable Creatures (Examples)

| Creature | MinTameSkill | Slots |
|---|---|---|
| Horse | 29.1 | 1 |
| Ostard | 83.1 | 1 |
| Greater Dragon | 93.9 | 3 |
| Nightmare | 99.2 | 2 |
| White Wyrm | 94.9 | 2 |

---

## See Also

- [[Animal AI]]
- [[BaseCreature]]
- [[Skill System]]
- [[Spawn System]]