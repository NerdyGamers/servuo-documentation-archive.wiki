# Event System

**Namespace:** `Server` **File:** `Server/EventSink.cs` **Class:** `EventSink`

The Event System in ServUO provides a publish/subscribe mechanism for reacting to server-wide events. Scripts can attach handlers to events raised by the core engine without modifying core files.

---

## Overview

`EventSink` is a static class that exposes C# events for all major server lifecycle points. Custom scripts register delegates on these events to run code when players log in, creatures die, items are crafted, and more.

---

## Registering an Event Handler

```csharp
public class MyEventHandler
{
    public static void Initialize()
    {
        EventSink.Login += OnLogin;
        EventSink.Death += OnDeath;
    }

    private static void OnLogin(LoginEventArgs e)
    {
        e.Mobile.SendMessage("Welcome back, " + e.Mobile.Name + "!");
    }

    private static void OnDeath(DeathEventArgs e)
    {
        Console.WriteLine(e.Mobile.Name + " has died.");
    }
}
```

The `Initialize()` method is called automatically by the server if the class is registered in `Scripts/Custom/` or a similar auto-loaded location.

---

## Common EventSink Events

| Event | Args Class | Fires When |
|---|---|---|
| `Login` | `LoginEventArgs` | A player successfully logs in |
| `Logout` | `LogoutEventArgs` | A player logs out |
| `Death` | `DeathEventArgs` | A mobile dies |
| `Speech` | `SpeechEventArgs` | A mobile speaks |
| `CharacterCreated` | `CharacterCreatedEventArgs` | A new character is made |
| `ItemCreated` | `ItemCreatedEventArgs` | An item is instantiated |
| `MobileCreated` | `MobileCreatedEventArgs` | A mobile is instantiated |
| `WorldSave` | `WorldSaveEventArgs` | World save begins |
| `WorldLoad` | `WorldLoadEventArgs` | World finishes loading |
| `ServerStarted` | (none) | Server fully starts |
| `Crashed` | `CrashedEventArgs` | Server crash detected |

---

## EventArgs Pattern

Each event passes an args object with context:

```csharp
public class LoginEventArgs : EventArgs
{
    public Mobile Mobile { get; }
    public LoginEventArgs(Mobile mobile) { Mobile = mobile; }
}
```

Some args classes include writable properties that affect behavior (e.g., blocking an action by setting a flag).

---

## Best Practices

- Always unsubscribe handlers if the object owning them can be destroyed
- Keep handler logic lightweight; long operations block the server tick
- Use `Timer.DelayCall` inside handlers for deferred actions
- Avoid modifying collections mid-event (clone if needed)

---

## See Also

- [[Timer System]]
- [[Commands Overview]]
- [[Gump System]]
- [[Spawn System]]