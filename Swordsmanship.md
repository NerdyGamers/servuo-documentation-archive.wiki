# Swordsmanship

**Namespace:** `Server` **File:** `Scripts/Skills/Swords.cs` **Class:** `Swords`

Swordsmanship governs the ability to use sword-class weapons in melee combat. It affects hit chance, special move activation, and damage output with bladed weapons.

---

## Overview

Swordsmanship is a combat skill used with:

- **Swords** (Longsword, Katana, Broadsword)
- **Axes** when classified as swords type
- **Fencing** weapons with blade classification

It determines attack success rolls when a swords-type weapon is equipped.

---

## Hit Chance

Hit chance in ServUO is determined by comparing attacker skill against defender's weapon skill and Tactics:

```csharp
double attackSkill = attacker.Skills[SkillName.Swords].Value + attacker.Skills[SkillName.Tactics].Value;
double defenseSkill = defender.Skills[defender.Weapon.Skill].Value + defender.Skills[SkillName.Tactics].Value;
double chance = (attackSkill + 20.0) / ((defenseSkill * 2.0) + 5.0);
```

---

## Gaining Swordsmanship

The skill gains on each successful hit attempt. Gain rate decreases as skill approaches 100.0. Using higher-difficulty opponents accelerates gains.

---

## Special Moves

Many sword weapons have associated special moves requiring minimum Swordsmanship levels:

| Move | Skill Requirement | Weapon Example |
|---|---|---|
| Armor Ignore | 70.0 | Katana |
| Bleed Attack | 60.0 | Longsword |
| Mortal Strike | 80.0 | Broadsword |
| Double Strike | 70.0 | Viking Sword |

---

## Configuration

| Setting | Description |
|---|---|
| `Weapon.Skill` | Set to `SkillName.Swords` on swords-type weapons |
| `Weapon.MinDamage` / `MaxDamage` | Damage range independent of Swordsmanship |
| `Weapon.Speed` | Swing speed (lower = faster) |

---

## See Also

- [[BaseCreature]]
- [[Skill System Overview]]
- [[Combat System]]