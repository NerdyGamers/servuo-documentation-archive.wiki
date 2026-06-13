# Tinkering

**Namespace:** `Server` **File:** `Scripts/Skills/Tinkering.cs` **Class:** `Tinkering`

Tinkering is a versatile crafting skill used to create tools, gadgets, traps, and jewelry. It is a fundamental support skill for other crafters, as tinkers make the tools used in other professions.

---

## Overview

Tinkering involves:

- **Tool Making** — Creating hammers, saws, sewing kits, and mortar and pestles
- **Utility Items** — Making lanterns, keys, and clocks
- **Traps** — Crafting dart, poison, and explosion traps for containers
- **Jewelry** — Crafting rings and bracelets from ingots and gems
- **Golems** — Constructing mechanical combat pets

---

## Crafting Success

Success is calculated based on skill level versus the item's complexity.

```csharp
double chance = (Caster.Skills[SkillName.Tinkering].Value - itemMinSkill) * 2.0;
```

---

## Trapping Containers

Tinkers can add traps to lockable containers using a tinkering tool and specific components (e.g., gears, ingots, potions).

1. Select "Traps" in the Tinkering menu
2. Select trap type
3. Target a closed, lockable container
4. Success is determined by Tinkering skill

---

## Golems

With high Tinkering (80.0+) and specific materials (Gears, Power Crystal, Clockwork Assembly), tinkers can build a Golem. Golems are powerful mechanical pets that require tinkering skill to repair.

---

## Configuration

| Item | Skill Required | Key Materials |
|---|---|---|
| Tinker's Tool | 0.0 | Ingots |
| Lockpick | 45.0 | Ingots |
| Golem | 80.0 | Gears, Ingots, Power Crystal |
| Clock | 25.0 | Axle, Gears |

---

## See Also

- [[Craft System]]
- [[Skill System Overview]]
- [[Blacksmithy]]
- [[Carpentry]]