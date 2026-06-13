# Skill System Overview

**Namespace:** `Server` **File:** `Server/Skills.cs`, `Scripts/Skills/` **Class:** `Skill`, `Skills`

The Skill System is a fundamental component of ServUO, governing player capabilities, character progression, and the success/failure logic for nearly all game actions.

---

## Overview

The system manages:

- **Skill Values** — Tracking a player's current (real) and modified (cap-adjusted) skill levels.
- **Skill Caps** — Enforcing individual skill limits (usually 100.0 or 120.0) and total skill caps (usually 700.0 or 720.0).
- **Skill Gains** — Calculating the probability of a skill increasing based on current level and action difficulty.
- **Skill Locks** — Allowing players to lock, raise, or lower specific skills.

---

## Core Components

### The Skill Class

Represents an individual skill for a mobile. It contains:
- `Base`: The "real" skill value without modifiers.
- `Value`: The "active" skill value including stat/item modifiers.
- `Cap`: The maximum value this skill can reach.
- `Lock`: The current state of the skill (Up, Down, Locked).

### The Skills Collection

A collection held by every `Mobile` that maps `SkillName` enums to `Skill` objects.

```csharp
Mobile m = ...;
Skill magery = m.Skills[SkillName.Magery];
double val = magery.Value;
```

---

## Skill Success Formula

Checking for success typically involves comparing the actor's skill against a minimum and maximum difficulty.

```csharp
if ( m.CheckSkill( SkillName.Magery, 0.0, 100.0 ) )
{
    // Success!
}
```

---

## Skill Gains

Skill gains are handled automatically by `CheckSkill`. The chance to gain depends on:
1. **Difficulty** — Actions too easy or too hard provide lower gain chances.
2. **Current Value** — Higher skills are harder to gain.
3. **Stat Interaction** — Stats (Str, Dex, Int) may also gain alongside skills.

---

## Categories of Skills

| Category | Examples |
|---|---|
| Combat | Swordsmanship, Tactics, Anatomy |
| Casting | Magery, Necromancy, Chivalry |
| Crafting | Blacksmithy, Tailoring, Tinkering |
| Utility | Hiding, Stealth, Tracking |
| Miscellaneous | Begging, Forensic Evaluation |

---

## See Also

- [[Magery]]
- [[Craft System]]
- [[Combat System]]
- [[Serialization]]