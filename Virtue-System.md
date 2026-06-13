# Virtue System

**Namespace:** `Server.Engines.Virtues` **File:** `Scripts/Engines/Virtues/` **Class:** `VirtueHelper`

The Virtue System tracks a player's devotion to the eight Ultima virtues. Virtue progress unlocks special abilities and allows access to Virtue-related mechanics like Sacrifice and Valor powers.

---

## Overview

The eight virtues correspond to Ultima Online's ethical framework:

| Virtue | Power |
|---|---|
| Honesty | None (passive alignment) |
| Compassion | Sacrifice HP to heal others |
| Valor | Gain power for killing strong monsters |
| Justice | Gain power for turning in murderers |
| Sacrifice | Give HP to others willingly |
| Honor | Honorable fighting for power |
| Spirituality | Passive virtue accumulation |
| Humility | No direct power; alignment-based |

---

## VirtueHelper Class

```csharp
// Get current virtue level
int level = VirtueHelper.GetLevel(mobile, VirtueName.Valor);

// Increase virtue points
VirtueHelper.Award(mobile, VirtueName.Valor, 50);

// Check if a virtue path is available
bool canUse = VirtueHelper.IsHighEnough(mobile, VirtueName.Compassion, VirtueLevel.Seeker);
```

---

## Virtue Levels

| Level | Threshold |
|---|---|
| `Seeker` | 200 points |
| `Follower` | 10,400 points |
| `Knight` | 19,500 points |

---

## Virtue Points

Virtue points are stored per-character and tracked in the `VirtueInfo` struct on `PlayerMobile`:

```csharp
VirtueInfo info = mobile.Virtues;
int valorPoints = info.GetValue((int)VirtueName.Valor);
```

---

## Using a Virtue

Players activate virtue abilities from the Virtue Gump (accessible by double-clicking the ankh icon):

- Each virtue has a cooldown once used
- Using a virtue costs points at some levels
- The Honor virtue triggers a special solo combat mode

---

## Shrine System

Virtue shrines appear in Ilshenar and Trammel:

- Players can pray at shrines to increase virtue alignment
- Kneeling requires good standing with the shrine's associated virtue

---

## See Also

- [[PlayerMobile]]
- [[Combat System]]
- [[Regions Overview]]
- [[Gump System]]