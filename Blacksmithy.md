# Blacksmithy

**Namespace:** `Server` **File:** `Scripts/Skills/Blacksmithy.cs` **Class:** `Blacksmithy`

Blacksmithy is a crafting skill used to create metal armor, shields, and weapons from ingots. It is the core skill for equipment maintenance and production in ServUO.

---

## Overview

Blacksmithy allows:

- **Crafting** — Creating metal items using a hammer or tongs near an anvil and forge
- **Repairing** — Restoring durability to damaged metal equipment
- **Enhancing** — Applying special ore bonuses to existing items
- **Smelting** — Reclaiming ingots from metal items

---

## Ore Types

Blacksmiths can work with various ores, each requiring a minimum skill level:

| Ore Type | Min Skill | Bonuses |
|---|---|---|
| Iron | 0.0 | Base properties |
| Dull Copper | 65.0 | Durability, Lower Req |
| Shadow Iron | 70.0 | Durability, Cold Res |
| Copper | 75.0 | Poison Res, Energy Res |
| Bronze | 80.0 | Fire Res, Physical Res |
| Gold | 85.0 | Luck, Lower Req |
| Agapite | 90.0 | High Resists |
| Verite | 95.0 | High Resists |
| Valorite | 99.0 | Maximum Resists |

---

## Crafting Success

The chance to successfully craft an item depends on the difference between your Blacksmithy skill and the item's minimum requirement.

```csharp
double chance = (Caster.Skills[SkillName.Blacksmithy].Value - itemMinSkill) * 2.0;
```

---

## Repairing

Repairing requires a smithy tool and an anvil. Success is based on skill. Each repair attempt reduces the item's maximum durability by 1 (or 0 with high skill/luck).

---

## Ancient Smithy Hammers

Special hammers (ASHs) can temporarily boost Blacksmithy skill by +10 to +60, allowing players to craft items beyond their base skill level.

---

## See Also

- [[Craft System]]
- [[Skill System Overview]]
- [[Mining]]
- [[Tinkering]]