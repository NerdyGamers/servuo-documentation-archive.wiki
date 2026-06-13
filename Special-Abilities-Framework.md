# Special Abilities Framework

**Namespace:** `Server` **File:** `Scripts/Mobiles/AI/BaseAI.cs`, `Server/Mobile.cs` **Key Classes:** `BaseAbility`

The Special Abilities Framework allows developers to create unique combat behaviors, timed effects, and reactive triggers for mobiles in ServUO. It extends standard combat beyond simple swings and spells.

---

## Overview

Special abilities are typically triggered by:
1. **Timed Intervals** — Logic within `OnThink` or a separate `Timer`.
2. **Combat Events** — Overriding `OnGaveMeleeAttack`, `OnDamaged`, or `OnTarget`.
3. **Aggro Triggers** — Reacting when a new mobile enters perception range.

---

## Implementing BaseAbility

While many abilities are scripted directly into a creature, using a dedicated class ensures reusability.

```csharp
public class FireBreathAbility : BaseAbility
{
    public override void OnCast(Mobile caster, Mobile target)
    {
        // Logic for dragon breath
        target.Damage( 50, caster );
        target.FixedParticles( 0x36D4, 10, 30, 2732, 0, 0, EffectLayer.Head );
    }
}
```

---

## Common Ability Patterns

### Timed Cooldowns
Preventing spam by checking the last time an ability was used.

```csharp
private DateTime m_NextAbilityTime;
public virtual void CheckSpecialAbility()
{
    if ( DateTime.UtcNow >= m_NextAbilityTime )
    {
        // Execute ability
        m_NextAbilityTime = DateTime.UtcNow + TimeSpan.FromSeconds( 30 );
    }
}
```

### Reactive Defensive Abilities
Triggered when the mobile takes damage.

```csharp
public override void OnDamaged( Mobile from, int amount )
{
    if ( Hits < (HitsMax / 2) )
    {
        // Trigger "Enrage" or "Teleport Away"
    }
    base.OnDamaged( from, amount );
}
```

---

## Configuration

| Ability Type | Trigger | Example |
|---|---|---|
| Offensive | AI Tick / Cooldown | Dragon Breath, Area Poison |
| Defensive | Damage Taken | Reflect Damage, Stone Form |
| Utility | Movement | Teleport to Target, Summon Allies |

---

## See Also

- [[Monster AI]]
- [[Targeting Logic Deep Dive]]
- [[Effects System]]
- [[Timer System]]