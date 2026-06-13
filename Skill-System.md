# Skill System

**Namespace:** `Server` **File:** `Scripts/Misc/SkillInfo.cs`, `Scripts/Skills/` **Class:** `Skill`, `Skills`, `SkillName`

The Skill System in ServUO manages all player skill definitions, gain mechanics, caps, and callbacks. Skills govern every action from combat to crafting to magic.

---

## Overview

ServUO includes 58 core skills defined in the `SkillName` enum. Each skill has:

- A `SkillInfo` entry defining its name, callbacks, and stat gain info
- A value stored per player in the `Skills` collection on `Mobile`
- A configurable cap (default 100.0, with server-wide max of 720.0 total)

Skill values are stored as `double` and displayed as a decimal (e.g., `85.3`).

---

## SkillName Enum

All skills are referenced via `SkillName`:

```csharp
SkillName.Swords
SkillName.Magery
SkillName.AnimalTaming
SkillName.Carpentry
// ... 54 more
```

---

## Accessing Skills on a Mobile

```csharp
// Get skill value
double swords = mobile.Skills[SkillName.Swords].Value;

// Set skill value
mobile.Skills[SkillName.Magery].Base = 100.0;

// Check skill cap
double cap = mobile.Skills[SkillName.Archery].Cap;
```

---

## Skill Gain

Skill gain is checked on use via `CheckSkill` and related methods:

```csharp
// Returns true if the action succeeded at this difficulty
bool success = mobile.CheckSkill(SkillName.Swords, 0.0, 100.0);

// Returns true and allows gain up the difficulty curve
bool success = mobile.CheckTargetSkill(SkillName.Magery, target, minSkill, maxSkill);
```

Gain is gated by:
- Random chance weighted by distance from skill value to difficulty
- The server's `SkillGainChance` multiplier config
- Whether the skill is at its cap

---

## Skill Caps

| Property | Description |
|---|---|
| `Skill.Cap` | Per-skill cap (default 100.0) |
| `Mobile.SkillsTotal` | Sum of all skill values |
| Server skill cap | Configurable via `SkillsConfig` (typically 720.0) |

When `SkillsTotal` reaches the server cap, no further gain is possible without dropping another skill.

---

## Skill Callbacks

Each skill in `SkillInfo` can define:

| Callback | Purpose |
|---|---|
| `UseSkill` | Called when the player activates the skill |
| `Primary` | Primary stat that gains from this skill |
| `Secondary` | Secondary stat that gains from this skill |

Example from `SkillInfo.cs`:

```csharp
new SkillInfo(6, "Magery", 1.0, 0.5, 0.5, "Magery", SkillUseCallback.Magery, StatType.Int, StatType.Str)
```

---

## Skill Specialization (PublishConfig)

Some server configurations enable PowerScrolls or Skill Masteries that allow individual skills to exceed 100.0, up to 120.0 or 130.0.

---

## See Also

- [[Animal Taming]]
- [[Craft System]]
- [[BaseCreature]]
- [[Commands Overview]]