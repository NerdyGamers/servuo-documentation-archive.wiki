# Chivalry

**Namespace:** `Server` **File:** `Scripts/Skills/Chivalry.cs`, `Scripts/Spells/Chivalry/` **Class:** `Chivalry`

Chivalry is a spellcasting skill designed for melee combatants (Paladins). It uses Tithing Points instead of reagents and its power scales with the player's Karma.

---

## Overview

Chivalry provides:

- **Buffing** — Increasing damage and resists (Divine Fury, Consecrate Weapon)
- **Healing** — Restoring HP and curing poison (Close Wounds, Cleanse by Fire)
- **Combat Utility** — Removing curses and teleporting (Remove Curse, Sacred Journey)
- **Direct Damage** — Holy Light and Enemy of One (conditional bonus)

---

## Tithing Points

Chivalry spells consume **Tithing Points**, which are gained by donating gold at a Shrine.
- **Max Tithing Points:** 100,000
- **Cost per Spell:** Ranges from 10 to 50 points.

---

## Karma Scaling

The effectiveness (duration, damage, healing amount) of Chivalry spells is directly tied to the player's Karma level. High positive Karma is essential for a Paladin.

```csharp
double bonus = (Caster.Karma / 1000.0); // Example scaling factor
```

---

## Spells

| Spell | Min Skill | Description |
|---|---|---|
| Cleanse by Fire | 5.0 | Cures poison (chance based on Karma) |
| Close Wounds | 0.0 | Heals small amount of HP (scales with Karma) |
| Consecrate Weapon | 15.0 | Weapon deals damage based on target's lowest resist |
| Divine Fury | 25.0 | Boosts SSI, DI, and HCI but lowers DCI |
| Enemy of One | 45.0 | Boosts damage against one type; doubles damage taken from others |
| Holy Light | 65.0 | Area-of-effect Energy damage |
| Noble Sacrifice | 65.0 | Heals and resurrects nearby allies at cost of HP/Mana/Stam |
| Remove Curse | 5.0 | Removes negative stat/resist effects |
| Sacred Journey | 15.0 | Travel via Recall or Gate to a marked Rune |

---

## Configuration

| Setting | Description |
|---|---|
| `Chivalry.TithingCost` | Points deducted on success |
| `Chivalry.KarmaMultiplier` | Impact of Karma on spell power |
| `Chivalry.ManaCost` | Fixed mana cost per spell |

---

## See Also

- [[Magery]]
- [[Necromancy]]
- [[Skill System Overview]]
- [[Combat System]]