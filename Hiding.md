# Hiding

**Namespace:** `Server` **File:** `Scripts/Skills/Hiding.cs` **Class:** `Hiding`

Hiding is a utility skill that allows players and creatures to become invisible to others. It is a prerequisite for Stealth and is commonly used by thieves, assassins, and rangers.

---

## Overview

Hiding allows:

- **Invisibility** — Removing the mobile's avatar from the view of others
- **Escaping Combat** — Becoming hidden to break aggression (requires distance)
- **Safe Logout** — Players can logout instantly while hidden in certain conditions

---

## Success Logic

The chance to hide successfully depends on skill level and proximity to other mobiles.

```csharp
double chance = (Caster.Skills[SkillName.Hiding].Value / 100.0);
```

### Proximity Penalty

If a mobile is within 8 tiles of another (unfriendly) mobile, the chance to hide is significantly reduced or blocked entirely.

---

## Breaking Hidden State

A mobile becomes visible if they:
- **Move** (unless they have the Stealth skill)
- **Cast a spell**
- **Attack**
- **Speak** (unless using a whisper)
- **Are revealed** by a `Reveal` spell or `Detect Hidden` skill

---

## Stealth Interaction

Hiding is the first step of the Stealth process. Once hidden, a player with enough Hiding and Stealth skill can attempt to move while remaining invisible.

---

## Configuration

| Setting | Description |
|---|---|
| `Hiding.Range` | Distance required from enemies to attempt hiding |
| `Hiding.Check` | Core logic for success rolls |
| `Hiding.RevealRange` | Radius in which active detection reveals hidden mobiles |

---

## See Also

- [[Stealth]]
- [[Detect Hidden]]
- [[Stealing]]
- [[Skill System Overview]]