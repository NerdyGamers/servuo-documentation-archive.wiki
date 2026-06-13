# Effects System

**Namespace:** `Server` **File:** `Server/Effects.cs` **Class:** `Effects`

The Effects System provides methods for triggering visual and audio effects on the client — particle effects, animations, sounds, and moving graphics. These are purely client-side presentations driven by server-sent packets.

---

## Overview

Effects are used to:

- Play animation sequences on mobiles
- Send particle effects at world locations
- Play sound effects
- Create moving projectile graphics between two points

All effect methods are static on the `Effects` class.

---

## Sound Effects

```csharp
// Play a sound at a world location
Effects.PlaySound(location, map, soundID);

// Play a sound heard only by a mobile
mobile.PlaySound(soundID);

// Common sound IDs
// 0x29 = sword swing
// 0x1DD = thunder
// 0x307 = spell cast
```

---

## Animations

```csharp
// Play an animation on a mobile
mobile.Animate(action, frameCount, repeatCount, forward, repeat, delay);

// Example: casting animation
mobile.Animate(263, 7, 1, true, false, 0);
```

---

## Particle Effects

Particle effects can be sent at a location or attached to a mobile:

```csharp
// Explosion at location
Effects.SendLocationParticles(
    EffectItem.Create(location, map, EffectItem.DefaultDuration),
    0x36BD, 20, 10, 5044
);

// Particle effect on a mobile
Effects.SendTargetParticles(
    mobile, 0x374A, 10, 30, 5013, EffectLayer.Waist
);
```

---

## Moving Effects

Projectile visuals travel from source to target:

```csharp
// Fireball moving from attacker to target
Effects.SendMovingEffect(
    attacker, target,
    0xF6D,  // graphic ID
    7,      // speed
    0,      // duration
    false,  // fixedDirection
    false,  // explodes
    0       // hue
);
```

---

## EffectLayer

Determines where on the mobile's body a particle effect appears:

| EffectLayer | Location |
|---|---|
| `Head` | Head |
| `Neck` | Neck |
| `Waist` | Waist/torso |
| `LeftHand` | Left hand |
| `RightHand` | Right hand |
| `Legs` | Legs |

---

## See Also

- [[Magic System]]
- [[Combat System]]
- [[Timer System]]
- [[Gump System]]