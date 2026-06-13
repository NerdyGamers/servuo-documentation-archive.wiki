# Magery

**Namespace:** `Server` **File:** `Scripts/Skills/Magery.cs`, `Scripts/Spells/` **Class:** `MagerySkill`

Magery is the primary spellcasting skill in ServUO, governing a player's ability to cast spells from the eight circles of magic. Higher Magery skill unlocks more powerful spells and improves cast success rates.

---

## Overview

Magery controls:

- **Spell access** — Circles 1–8, each unlocked at skill thresholds
- **Cast success** — Calculated per spell based on skill and reagent availability
- **Fizzle chance** — Spells fail if skill is insufficient
- **Mana cost** — Fixed per spell, unaffected by skill level

---

## Skill Thresholds by Circle

| Circle | Min Skill | Example Spells |
|---|---|---|
| 1st | 0.0 | Clumsy, Feeblemind, Weaken |
| 2nd | 10.0 | Agility, Cunning, Strength |
| 3rd | 25.0 | Fireball, Lightning, Magic Arrow |
| 4th | 40.0 | Curse, Fire Field, Greater Heal |
| 5th | 55.0 | Blade Spirits, Summon Creature |
| 6th | 70.0 | Energy Bolt, Explosion, Summon Daemon |
| 7th | 80.0 | Chain Lightning, Energy Field, Gate Travel |
| 8th | 90.0 | Earthquake, Meteor Swarm, Resurrection |

---

## Cast Success Formula

```csharp
double chance = (Caster.Skills[SkillName.Magery].Value - (spell.Circle * 10.0) + 20.0) / 100.0;
```

At 100.0 Magery, all spells up to the 8th circle have a near-100% success rate.

---

## Reagents

| Reagent | Common Use |
|---|---|
| Black Pearl | Travel and force spells |
| Bloodmoss | Speed and field spells |
| Mandrake Root | High-circle spells |
| Nightshade | Poison and death spells |
| Garlic | Protection spells |
| Ginseng | Healing spells |
| Spider's Silk | Summoning spells |
| Sulfurous Ash | Fire and explosion spells |

---

## Scripting a Custom Spell

```csharp
public class MySpell : MagerySpell
{
    private static SpellInfo m_Info = new SpellInfo(
        "My Spell", "Rel Por",
        SpellCircle.Third, 239, 9031,
        Reagent.BlackPearl, Reagent.Bloodmoss
    );

    public MySpell( Mobile caster, Item scroll ) : base( caster, scroll, m_Info ) { }

    public override void OnCast()
    {
        if ( CheckSequence() )
        {
            // Spell effect here
        }
        FinishSequence();
    }
}
```

---

## See Also

- [[Spellbook]]
- [[Necromancy]]
- [[Chivalry]]
- [[Skill System Overview]]