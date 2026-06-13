# Regions Overview

**Namespace:** `Server`
**Primary Files:** `Scripts/Regions/`

Regions in ServUO define geographic areas of the game world with special rules and behaviors. Any tile location can belong to a region, and overlapping regions are resolved by priority. Regions control guard behavior, PvP rules, music, speech events, and more.

---

## Overview

Every tile in the game world can be covered by zero or more regions. When a mobile enters, exits, or acts within a tile, ServUO checks which region applies and calls the relevant virtual methods on it.

Regions support:
- Guard zones (guards attack criminals/murderers)
- No-PvP enforcement
- Custom entry/exit messages
- Skill use restrictions
- Item decay overrides
- Background music
- Custom speech handling
- Dungeon rules (no recalls, no gates)

---

## Region Base Class

**File:** `Server/Region.cs`

```csharp
public class Region
{
    public string Name { get; set; }
    public Map Map { get; }
    public int Priority { get; }
    public Region Parent { get; }

    public virtual bool IsGuarded { get; }
    public virtual bool AllowHousing(Mobile from, Point3D p);
    public virtual bool CanUseStuckMenu(Mobile m);
    public virtual bool OnBeforeDeath(Mobile m);
    public virtual void OnEnter(Mobile m);
    public virtual void OnExit(Mobile m);
    public virtual bool OnSkillUse(Mobile m, int skill);
    public virtual void OnSpeech(SpeechEventArgs args);
    public virtual bool OnDamage(Mobile m, ref int amount);
}
```

---

## Built-in Region Types

### GuardedRegion

**File:** `Scripts/Regions/GuardedRegion.cs`

A region where guards actively protect the area. Criminals and murderers who enter a guarded region are called by guards and, if they do not flee, are killed.

```csharp
public class GuardedRegion : BaseRegion
{
    public virtual bool IsGuarded { get; set; }  // Toggle guards on/off
    public virtual void CallGuards(Point3D p);    // Summon guards at a location
}
```

### DungeonRegion

**File:** `Scripts/Regions/DungeonRegion.cs`

Used for dungeon areas. Overrides:
- Disables recall and gate travel
- Allows looting of player corpses
- No housing allowed
- Custom dungeon-specific rules

### HouseRegion

**File:** `Scripts/Regions/HouseRegion.cs`

Created automatically around player houses. Controls:
- Access lists (who can enter, use, or co-own)
- Item security levels
- Combat restrictions inside the house
- Teleporting in/out

### CustomRegion

**File:** `Scripts/Regions/CustomRegion.cs`

A flexible region configurable entirely through the in-game region editor. Supports all common region options without requiring custom code.

---

## Defining a Custom Region in Code

```csharp
public class MyEventRegion : BaseRegion
{
    public MyEventRegion(Map map) : base("MyEvent", map, 50, new Rectangle2D(1000, 1000, 100, 100))
    {
    }

    public override void OnEnter(Mobile m)
    {
        base.OnEnter(m);
        m.SendMessage("You have entered the event area!");
    }

    public override void OnExit(Mobile m)
    {
        base.OnExit(m);
        m.SendMessage("You have left the event area.");
    }

    public override bool OnSkillUse(Mobile m, int skill)
    {
        // Prevent magery in this region
        if (skill == (int)SkillName.Magery)
        {
            m.SendMessage("Magic does not work here.");
            return false;
        }
        return base.OnSkillUse(m, skill);
    }
}
```

To activate the region:
```csharp
MyEventRegion region = new MyEventRegion(Map.Felucca);
region.Register();
```

To deactivate:
```csharp
region.Unregister();
```

---

## Region Priority

When multiple regions overlap, the one with the **highest priority** takes effect. Default priorities:

| Region Type | Default Priority |
|---|---|
| World default | -1 |
| Guarded towns | 50 |
| Dungeons | 50 |
| Houses | 100 |
| Event regions | Custom (set in constructor) |

Higher priority regions override lower ones for most rule checks.

---

## Regions.xml

Most server regions are defined in `Data/Regions.xml` (or the region definition files). This allows regions to be configured without recompiling:

```xml
<region type="GuardedRegion" name="Britain">
    <rect x="1388" y="1488" width="216" height="178" />
    <music name="Britain1" />
    <guards disabled="false" />
</region>
```

---

## Checking a Mobile's Current Region

```csharp
Region r = mobile.Region;

if (r is GuardedRegion)
    mobile.SendMessage("You are in a guarded zone.");

if (r.IsPartOf("Britain"))
    mobile.SendMessage("Welcome to Britain!");
```

---

## See Also

- [[GuardedRegion]]
- [[DungeonRegion]]
- [[HouseRegion]]
- [[Spawn System]]
- [[Commands Overview]]