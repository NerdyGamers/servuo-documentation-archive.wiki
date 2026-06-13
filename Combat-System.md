# Combat System

**Namespace:** `Server` **File:** `Server/Mobile.cs`, `Scripts/Misc/Weapons.cs` **Class:** `Mobile`, `BaseWeapon`

The Combat System governs all aspects of melee and ranged combat in ServUO, including damage calculation, hit chance, swing timers, weapon properties, and death handling.

---

## Overview

Combat in ServUO is turn-based at the engine level. Each mobile has a swing timer that determines attack frequency. On each swing, the server calculates hit chance, damage, and applies effects.

---

## Starting Combat

A mobile enters combat by setting an `Aggressor`/`Combatant`:

```csharp
mobile.Combatant = target; // Begin attacking target
```

The engine then processes attack swings based on weapon speed.

---

## Hit Chance

Hit chance is determined by comparing the attacker's skill to the defender's:

```
Hit Chance = 50% base + (AttackerSkill - DefenderSkill) * 0.5%
```

The relevant skills are:
- Melee: `Swords`, `Macing`, `Fencing`, `Wrestling`
- Ranged: `Archery`
- Defense: `Parry`, `Tactics`

---

## Damage Calculation

Base weapon damage is defined per weapon via `MinDamage` / `MaxDamage`. Final damage is then modified by:

| Factor | Effect |
|---|---|
| `Tactics` skill | Scales damage up to +300% at 120 skill |
| Strength modifier | Adds bonus based on STR |
| `DamageIncrease` property | Item property that boosts damage |
| Armor and resist | Reduces incoming damage by resist % |
| Slayer properties | Doubles damage against specific creature types |

---

## Weapon Properties

`BaseWeapon` exposes numerous properties:

| Property | Description |
|---|---|
| `MinDamage` | Minimum base damage |
| `MaxDamage` | Maximum base damage |
| `Speed` | Swing delay (lower = faster) |
| `WeaponSkill` | Skill used to calculate hit/miss |
| `HitSound` | Sound played on a successful hit |
| `MissSound` | Sound played on a miss |
| `Slayer` | Slayer group that doubles damage |
| `WeaponAttributes` | Collection of weapon-specific modifiers |
| `Attributes` | General magic attribute modifiers |

---

## Swing Timer

Each weapon has a `Speed` value. The swing delay is computed based on weapon speed and the attacker's `Dexterity`:

```
Delay = BaseSpeed - (Dex * SpeedScalar)
```

Dual wielding, special moves, and abilities can alter the swing timing.

---

## Special Moves

Weapons support `WeaponAbility` special moves:

- Each weapon has two assigned abilities (e.g., `ArmorIgnore`, `BleedAttack`)
- Players activate them via the special move UI
- Requires `Mana` and briefly disables the next swing

---

## Death Handling

When a mobile's `Hits` reaches 0:

1. `OnDeath(Corpse corpse)` is called
2. A `Corpse` container is created with the mobile's inventory
3. The mobile enters the death state
4. For players: ghost form; for creatures: deletion on timer

---

## See Also

- [[BaseCreature]]
- [[Skill System]]
- [[Loot System]]
- [[Monster AI]]