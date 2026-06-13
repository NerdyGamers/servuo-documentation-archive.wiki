# Magic System

**Namespace:** `Server.Spells` **File:** `Scripts/Spells/` **Base Class:** `Spell`

The Magic System in ServUO handles spellcasting mechanics including reagent consumption, casting delays, spell effects, and multiple magic schools. The system is built on the `Spell` base class with each spell as its own subclass.

---

## Overview

Spells are cast by mobiles using the `Magery` (or other magic skills). A spell requires:

- Sufficient skill in the relevant magic school
- Reagents consumed on cast (for most spells)
- Available mana
- A valid casting sequence without interruption

---

## Magic Schools

| School | Skill | Circles |
|---|---|---|
| Magery | `SkillName.Magery` | 8 circles (64 spells) |
| Necromancy | `SkillName.Necromancy` | Custom spell list |
| Chivalry | `SkillName.Chivalry` | Paladin prayers |
| Bushido | `SkillName.Bushido` | Samurai combat arts |
| Ninjitsu | `SkillName.Ninjitsu` | Stealth/ninja skills |
| Spellweaving | `SkillName.Spellweaving` | Arcanist spells |
| Mysticism | `SkillName.Mysticism` | Support/combat hybrid |

---

## Spell Base Class

All spells inherit from `Spell`:

```csharp
public class FireballSpell : MagerySpell
{
    private static readonly SpellInfo m_Info = new SpellInfo(
        "Fireball", "Val Ort Flam",
        230, 9041,
        Reagent.BlackPearl
    );

    public FireballSpell(Mobile caster, Item scroll) : base(caster, scroll, m_Info) { }

    public override SpellCircle Circle => SpellCircle.Fourth;

    public override void OnCast()
    {
        if (CheckSequence())
        {
            // Apply spell effect
        }
        FinishSequence();
    }
}
```

---

## Casting Sequence

1. Player uses the spell (via spellbook, scroll, or macro)
2. `BeginCast()` is called — begins the casting animation and delay
3. During the delay, interruptions can cancel the cast
4. `OnCast()` fires when the delay completes
5. Reagents are consumed and effects applied
6. `FinishSequence()` ends the sequence

---

## Reagents

Magery spells consume physical reagents from the caster's backpack:

| Reagent | Common Use |
|---|---|
| `BlackPearl` | Offensive projectile spells |
| `Bloodmoss` | Movement and speed spells |
| `Garlic` | Curse protection and wards |
| `Ginseng` | Healing and buff spells |
| `MandrakeRoot` | Powerful offensive spells |
| `Nightshade` | Poison and death spells |
| `SpidersSilk` | Summon spells |
| `SulfurousAsh` | Fire and lightning spells |

---

## Spell Interruption

Casting is interrupted when the caster:
- Takes damage above a threshold (based on `Magery` skill)
- Moves during the casting delay
- Equips/unequips certain items

---

## Creating a Custom Spell

```csharp
public class MySpell : MagerySpell
{
    private static readonly SpellInfo m_Info = new SpellInfo(
        "My Spell", "Ort Corp",
        218, 9031,
        Reagent.MandrakeRoot,
        Reagent.SulfurousAsh
    );

    public MySpell(Mobile caster, Item scroll) : base(caster, scroll, m_Info) { }
    public override SpellCircle Circle => SpellCircle.Sixth;

    public override void OnCast()
    {
        if (CheckSequence())
        {
            Caster.SendMessage("Your custom spell fires!");
        }
        FinishSequence();
    }
}
```

---

## See Also

- [[Skill System]]
- [[Combat System]]
- [[BaseCreature]]
- [[Gump System]]