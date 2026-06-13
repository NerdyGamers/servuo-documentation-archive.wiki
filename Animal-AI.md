# Animal AI

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/AI/AnimalAI.cs`
**AI Type:** `AIType.AI_Animal`

Animal AI is the behavior controller used by passive and neutral creatures in ServUO. Animals using this AI wander peacefully, flee when attacked, and do not initiate combat unless provoked.

---

## Overview

The `AI_Animal` type is assigned in a creature's constructor and governs how the creature thinks and reacts each AI tick. Creatures using Animal AI:
- Wander randomly within their home range
- Flee from aggressors rather than fighting back
- Do not auto-aggro on players or other mobiles
- Can be tamed if `Tamable` is set to true
- Respond to the taming system's commands when controlled

---

## How to Assign Animal AI

```csharp
public class MyDeer : BaseCreature
{
    [Constructable]
    public MyDeer() : base(AIType.AI_Animal, FightMode.None, 10, 1, 0.2, 0.4)
    {
        Name = "a deer";
        Body = 0xEA;
        BaseSoundID = 0x82;
        Tamable = true;
        MinTameSkill = 35.0;

        SetStr(22, 98);
        SetDex(56, 75);
        SetInt(6, 10);
        SetHits(14, 59);
    }
}
```

---

## AI Tick Behavior

Each AI tick, an animal with `AI_Animal` follows this logic:

1. **Check for threat** — Is there a mobile nearby that has attacked this creature?
2. **If threatened** — Enter flee mode: move away from the aggressor at high speed.
3. **If not threatened** — Wander randomly within `HomeRange` tiles of spawn point.
4. **If tamed and controlled** — Follow orders from `ControlMaster` (follow, stay, attack, etc.).

---

## Flee Behavior

Flee is the defining behavior of Animal AI. When an animal is hit:
- It sets `FightMode` consideration aside and pathfinds away from the attacker.
- It runs at its active speed.
- After a cooldown period without taking damage, it resumes wandering.

Flee distance is controlled by `RangePerception` — the animal stops fleeing once the threat is outside perception range.

---

## Taming Integration

Animals using `AI_Animal` are the primary candidates for the Animal Taming skill. When tamed:
- `Controlled` is set to `true`
- `ControlMaster` is set to the tamer
- AI switches to follow/guard/attack order processing
- The animal responds to the tamer's commands via the pet control gump or speech

---

## Common Creatures Using Animal AI

| Creature | Notes |
|---|---|
| Horses | Tamable, used as mounts |
| Deer | Passive, flee on hit |
| Rabbits | Very fast flee, low stats |
| Cows, Pigs | Passive, farmyard animals |
| Birds | Wander and flee |

---

## See Also

- [[Monster AI]]
- [[BaseCreature]]
- [[Animal Taming]]
- [[Spawn System]]