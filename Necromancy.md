# Necromancy

**Namespace:** `Server` **File:** `Scripts/Skills/Necromancy.cs`, `Scripts/Spells/Necromancy/` **Class:** `Necromancy`

Necromancy is a spellcasting skill that focuses on dark magic, undead summoning, and debilitating curses. It requires Spirit Speak for maximum effectiveness.

---

## Overview

Necromancy provides:

- **Debuffing** — Reducing enemy stats and resistances
- **Summoning** — Creating undead creatures (Vengeful Spirit, Animate Dead)
- **Forms** — Transforming the caster (Vampiric Embrace, Wraith Form, Lich Form)
- **Damage** — Direct damage spells (Wither, Strangle, Pain Spike)

---

## Skill and Spirit Speak

Most Necromancy spells scale with both Necromancy and Spirit Speak skill. Spirit Speak acts as a damage and duration multiplier for many effects.

---

## Spells by Circle (Difficulty)

| Spell | Min Skill | Description |
|---|---|---|
| Animate Dead | 40.0 | Raises corpses as undead servants |
| Blood Oath | 20.0 | Links damage taken back to the attacker |
| Corpse Skin | 20.0 | Lowers Fire/Poison resist, raises Phys/Cold |
| Curse Weapon | 0.0 | Grants life leech to equipped weapon |
| Evil Omen | 5.0 | Increases the damage of the next hit |
| Lich Form | 70.0 | Boosts mana regen and resists, drains HP |
| Strangle | 65.0 | Deals damage over time based on stamina |
| Vampiric Embrace | 99.0 | Grants life leech and poison immunity |
| Wither | 60.0 | Area-of-effect Cold damage |

---

## Reagents

Necromancy uses unique reagents:

- **Bat Wing**
- **Daemon Blood**
- **Grave Dust**
- **Nox Crystal**
- **Pig Iron**

---

## Karma Interaction

Casting Necromancy spells reduces the player's Karma. Some spells (like Vengeful Spirit) are more effective at lower Karma levels.

---

## See Also

- [[Magery]]
- [[Spirit Speak]]
- [[Chivalry]]
- [[Skill System Overview]]