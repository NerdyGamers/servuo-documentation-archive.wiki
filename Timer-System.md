# Timer System

**Namespace:** `Server` **File:** `Server/Timer.cs` **Class:** `Timer`

The Timer System provides a lightweight, server-side mechanism for scheduling delayed and repeating callbacks. Timers are used throughout ServUO for cooldowns, timed events, spawn delays, and effect sequences.

---

## Overview

Timers run on the server's main thread and fire callbacks after a specified delay. They can be one-shot or repeating with a defined interval. Timers do not run on separate threads — they are processed in sequence during each server pulse.

---

## Creating a Timer

### Inline Timer (DelayCall)

The simplest way to schedule a delayed action:

```csharp
Timer.DelayCall(TimeSpan.FromSeconds(5.0), () =>
{
    mobile.SendMessage("5 seconds have passed.");
});
```

### Timer Subclass

For more control, subclass `Timer` directly:

```csharp
public class MyTimer : Timer
{
    private readonly Mobile _mobile;

    public MyTimer(Mobile mobile) : base(TimeSpan.FromSeconds(3.0))
    {
        _mobile = mobile;
        Priority = TimerPriority.OneSecond;
    }

    protected override void OnTick()
    {
        _mobile.SendMessage("Timer fired!");
    }
}

// Start it:
new MyTimer(mobile).Start();
```

---

## Repeating Timers

Pass a second `TimeSpan` for repeat interval and an optional repeat count:

```csharp
// Repeats every 2 seconds, 5 times
Timer.DelayCall(TimeSpan.FromSeconds(1.0), TimeSpan.FromSeconds(2.0), 5, () =>
{
    mobile.SendMessage("Tick!");
});
```

Pass `0` as the count to repeat indefinitely.

---

## Timer Priority

Priority controls how often the timer resolution is checked:

| Priority | Resolution |
|---|---|
| `TimerPriority.EveryTick` | Every server tick (~100ms) |
| `TimerPriority.TenMS` | Every 10ms |
| `TimerPriority.TwentyFiveMS` | Every 25ms |
| `TimerPriority.FiftyMS` | Every 50ms |
| `TimerPriority.TwoFiftyMS` | Every 250ms |
| `TimerPriority.OneSecond` | Every 1 second |
| `TimerPriority.FiveSeconds` | Every 5 seconds |
| `TimerPriority.OneMinute` | Every 1 minute |

Use lower resolution (higher intervals) for non-critical timers to reduce CPU load.

---

## Stopping a Timer

```csharp
MyTimer t = new MyTimer(mobile);
t.Start();

// Later:
t.Stop();
```

A timer that has fired and is not repeating stops automatically.

---

## Common Use Cases

| Use Case | Pattern |
|---|---|
| Skill cooldown | `Timer.DelayCall` with flag reset |
| Spell effect duration | Subclassed timer with `OnTick` |
| Timed quest events | Repeating timer with countdown |
| NPC action delay | `Timer.DelayCall` inline |
| Spawn respawn | `InternalTimer` in `Spawner` |

---

## See Also

- [[Spawn System]]
- [[Gump System]]
- [[BaseCreature]]
- [[Commands Overview]]