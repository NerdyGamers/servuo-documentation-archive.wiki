# Commands Overview

**Namespace:** `Server.Commands`
**Primary Files:** `Scripts/Commands/`

ServUO uses a text-based command system triggered by typing in the game client. Commands begin with a configurable prefix (default `[`) followed by the command name and optional arguments. The system is extensible — any script can register new commands at startup.

---

## Command Prefix

The default command prefix is `[`. All examples in this documentation use `[`. This can be changed in `Scripts/Misc/ServerList.cs` or server configuration.

```
[commandname argument1 argument2
```

---

## Access Levels

Every command is gated by an access level. Players attempting a command below their level see no response or a denial message.

| Access Level | Value | Description |
|---|---|---|
| `Player` | 0 | Normal players |
| `Counselor` | 1 | Volunteer staff, limited commands |
| `GameMaster` | 2 | GMs — standard staff tools |
| `Seer` | 3 | Event staff, world editing |
| `Administrator` | 4 | Full access |
| `Owner` | 5 | Server owner, unrestricted |

---

## Registering a Custom Command

To add a new command in a script:

```csharp
public static void Initialize()
{
    CommandSystem.Register("MyCommand", AccessLevel.GameMaster, new CommandEventHandler(MyCommand_OnCommand));
}

[Usage("MyCommand <target>")]
[Description("Does something useful.")]
private static void MyCommand_OnCommand(CommandEventArgs e)
{
    Mobile from = e.Mobile;
    from.SendMessage("You used MyCommand!");
}
```

The `Initialize()` method must be called at server startup. The easiest way is to add it to a class with `[CallPriority(n)]` or to hook it into `EventSink.ServerStarted`.

---

## Common GM Commands

### World Editing

| Command | Description |
|---|---|
| `[add <type>` | Place an item or mobile at your feet or targeted location |
| `[delete` | Delete a targeted object |
| `[move` | Move a targeted object |
| `[nudge` | Fine-move an item by one tile |
| `[teleport` | Teleport yourself to a targeted location |
| `[go <location>` | Go to a named location or coordinates |
| `[where` | Show your current coordinates and map |

### Target and Selection

| Command | Description |
|---|---|
| `[get <prop>` | Get a property value from a targeted object |
| `[set <prop> <value>` | Set a property on a targeted object |
| `[props` | Open property editor gump for a targeted object |
| `[name <name>` | Rename a targeted mobile or item |

### Mobile Management

| Command | Description |
|---|---|
| `[kill` | Kill a targeted mobile |
| `[resurrect` | Resurrect a targeted mobile |
| `[jail` | Send a targeted player to jail |
| `[ban` | Ban a targeted player's account |
| `[kick` | Disconnect a targeted player |
| `[freeze` | Freeze a targeted mobile in place |
| `[unfreeze` | Unfreeze a targeted mobile |
| `[lift` | Lift the targeted mobile to your cursor |
| `[bring` | Bring a targeted player to your location |

### Skill and Stat Management

| Command | Description |
|---|---|
| `[skills` | View/edit all skills on a targeted player |
| `[stat <stat> <value>` | Set a stat on a targeted mobile |
| `[setskill <skill> <value>` | Set a skill value on a targeted mobile |

### Items and Inventory

| Command | Description |
|---|---|
| `[gold <amount>` | Give gold to a targeted player |
| `[item <type>` | Add an item to a targeted container or backpack |
| `[dupe` | Duplicate a targeted item |
| `[wipe` | Delete all items in an area |

### Spawner Commands

| Command | Description |
|---|---|
| `[spawner` | Place a spawner at cursor |
| `[respawn` | Immediately respawn all entities in area |
| `[clearspawns` | Remove all spawners in an area |

### Server Administration

| Command | Description |
|---|---|
| `[save` | Force a world save |
| `[shutdown` | Shut down the server cleanly |
| `[restart` | Restart the server |
| `[broadcast <message>` | Send a message to all online players |
| `[staff` | List all online staff members |
| `[online` | Show count and list of online players |

---

## Command Handlers with Targeting

Many commands require the player to target something after typing the command. ServUO has a built-in targeting system for this:

```csharp
private static void MyCommand_OnCommand(CommandEventArgs e)
{
    e.Mobile.Target = new MyTarget();
    e.Mobile.SendMessage("Target something.");
}

private class MyTarget : Target
{
    public MyTarget() : base(-1, false, TargetFlags.None) { }

    protected override void OnTarget(Mobile from, object targeted)
    {
        if (targeted is Item item)
            from.SendMessage($"You targeted: {item.Name}");
    }
}
```

---

## Command Attributes

Commands support documentation attributes:

```csharp
[Usage("CommandName <args>")]        // Shows usage in [help
[Description("What it does.")]        // Shows description in [help
[Aliases("cmd", "cm")]               // Alternative names
```

---

## See Also

- [[Staff Commands]]
- [[Admin Commands]]
- [[PlayerMobile]]
- [[Gump System]]