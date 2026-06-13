# BaseCreature

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/BaseCreature.cs`
**Inherits from:** `Mobile`

`BaseCreature` is the foundational class for all non-player creatures in ServUO. Every NPC, monster, animal, and summon in the game ultimately derives from this class. It provides the full AI, combat, loot, taming, and behavior framework that creature scripts build on top of.

---

## Overview

When you create a new creature in ServUO, you subclass `BaseCreature` and override its properties and methods to define behavior, stats, loot, and AI. `BaseCreature` handles:

- Combat resolution and damage
- AI state machines (wandering, attacking, fleeing)
- Taming and loyalty systems
- Loot generation
- Speech and emote handling
- Fame and karma awards on death
- Corpse generation
- Pack instinct and grouping

---

## Constructor

```csharp
public BaseCreature(
    AIType ai,
    FightMode mode,
    int iRangePerception,
    int iRangeFight,
    double dActiveSpeed,
    double dPassiveSpeed
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `ai` | `AIType` | The AI controller to use (e.g. `AIType.AI_Melee`, `AIType.AI_Mage`) |
| `mode` | `FightMode` | Determines target selection behavior |
| `iRangePerception` | `int` | Range in tiles at which the creature notices potential targets |
| `iRangeFight` | `int` | Range in tiles at which the creature will engage in combat |
| `dActiveSpeed` | `double` | Movement speed when actively engaged |
| `dPassiveSpeed` | `double` | Movement speed when wandering passively |

---

## Common Properties

### Stats

```csharp
public override int InitMinHits { get; }   // Minimum starting hits
public override int InitMaxHits { get; }   // Maximum starting hits
public override int Hides { get; }         // Number of hides dropped on death
public override HideType HideType { get; } // Type of hide (Regular, Spined, etc.)
```

### AI and Combat

```csharp
public AIType AI { get; set; }
public FightMode FightMode { get; set; }
public int RangePerception { get; set; }
public int RangeFight { get; set; }
public bool Controlled { get; set; }        // True if tamed/summoned
public Mobile ControlMaster { get; set; }  // Owner if controlled
public OrderType ControlOrder { get; set; } // Current command order
```

### Taming

```csharp
public virtual bool Tamable { get; }           // Can be tamed
public virtual double MinTameSkill { get; }    // Minimum taming skill required
public virtual int MaxLoyalty { get; }         // Maximum loyalty value
public int Loyalty { get; set; }               // Current loyalty
```

### Loot and Rewards

```csharp
public virtual int TreasureMapLevel { get; }  // Level of treasure map dropped (0 = none)
public virtual bool AutoDispel { get; }        // Auto-dispels summoned creatures nearby
public virtual int Meat { get; }               // Raw meat dropped
public virtual int Feathers { get; }           // Feathers dropped
public virtual int Wool { get; }               // Wool dropped
```

---

## Important Methods

### OnDeath

```csharp
public override void OnDeath(Container c)
```
Called when the creature dies. The container `c` is the corpse. Override to add custom loot or death effects.

### GenerateLoot

```csharp
public virtual void GenerateLoot()
```
Called during death to populate the corpse with loot. Use the helper methods inside:

```csharp
AddLoot(LootPack.Rich);
AddLoot(LootPack.Gems, 2);
AddItem(new Gold(100, 200));
```

### OnGaveMeleeAttack / OnGotMeleeAttack

```csharp
public virtual void OnGaveMeleeAttack(Mobile defender)
public virtual void OnGotMeleeAttack(Mobile attacker)
```
Hooks for custom behavior when the creature deals or receives a melee hit.

### OnThink

```csharp
public override void OnThink()
```
The AI tick. Called periodically by the AI system. Override with care — the base handles AI state transitions.

---

## AI Types

| AIType | Behavior |
|---|---|
| `AI_Melee` | Charges target and attacks in melee |
| `AI_Animal` | Passive wandering, flees when attacked |
| `AI_Mage` | Casts spells, maintains distance |
| `AI_Archer` | Ranged attacks, keeps range from target |
| `AI_Healer` | Heals allies |
| `AI_Vendor` | NPC vendor behavior |
| `AI_Berserk` | Attacks everything including allies |
| `AI_NecroMage` | Necromancer spell AI |

---

## Fight Modes

| FightMode | Target Selection |
|---|---|
| `Aggressor` | Attacks whoever attacked it |
| `Strongest` | Targets highest HP |
| `Weakest` | Targets lowest HP |
| `Closest` | Targets nearest enemy |
| `Evil` | Targets players with negative karma |
| `Good` | Targets players with positive karma |
| `None` | Does not auto-attack |

---

## Minimal Example

```csharp
public class ExampleOrc : BaseCreature
{
    [Constructable]
    public ExampleOrc() : base(AIType.AI_Melee, FightMode.Closest, 10, 1, 0.2, 0.4)
    {
        Name = "an orc";
        Body = 17;
        BaseSoundID = 0x45A;

        SetStr(96, 115);
        SetDex(86, 105);
        SetInt(36, 60);

        SetHits(58, 69);

        SetDamage(5, 7);

        SetResistance(ResistanceType.Physical, 25, 30);

        SetSkill(SkillName.MagicResist, 55.1, 70.0);
        SetSkill(SkillName.Tactics, 60.1, 70.0);
        SetSkill(SkillName.Wrestling, 60.1, 70.0);

        Fame = 1500;
        Karma = -1500;

        VirtualArmor = 28;
    }

    public override void GenerateLoot()
    {
        AddLoot(LootPack.Meager);
        AddLoot(LootPack.Gems);
    }

    public ExampleOrc(Serial serial) : base(serial) { }

    public override void Serialize(GenericWriter writer)
    {
        base.Serialize(writer);
        writer.Write(0);
    }

    public override void Deserialize(GenericReader reader)
    {
        base.Deserialize(reader);
        int version = reader.ReadInt();
    }
}
```

---

## See Also

- [[PlayerMobile]]
- [[BaseVendor]]
- [[Animal AI]]
- [[Monster AI]]
- [[Loot System]]
- [[Spawn System]]