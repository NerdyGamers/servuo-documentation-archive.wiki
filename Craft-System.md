# Craft System

**Namespace:** `Server.Engines.Craft`
**Primary Files:** `Scripts/Engines/Craft/Core/`

The ServUO Craft System is the unified framework that powers all player crafting skills: Blacksmithy, Carpentry, Tailoring, Tinkering, Fletching, Alchemy, Cooking, Inscription, and more. Each crafting skill has its own `CraftSystem` subclass that defines what can be made and from what materials.

---

## Architecture Overview

The craft system is built from three core components:

| Class | Role |
|---|---|
| `CraftSystem` | Abstract base class for each skill's crafting definition |
| `CraftItem` | Represents one craftable recipe (what it makes, what it costs) |
| `CraftResource` | Defines material types (iron, wood, leather, etc.) |

Each crafting skill (e.g. `DefBlacksmithy`) subclasses `CraftSystem` and registers all its recipes in `InitCraftList()`.

---

## CraftSystem

**File:** `Scripts/Engines/Craft/Core/CraftSystem.cs`

The abstract base for all craft definitions. Key members:

```csharp
public abstract class CraftSystem
{
    public abstract SkillName MainSkill { get; }   // Skill used for this system
    public abstract TextDefinition GumpTitle { get; } // Title shown in craft gump
    public abstract double MinCraftEffect { get; } // Minimum skill for any attempt
    public abstract double MaxCraftEffect { get; } // Skill for guaranteed success
    public abstract double Delay { get; }          // Crafting animation delay
    public abstract bool CanCraft(Mobile from, BaseTool tool, Type itemType);
    public abstract void PlayCraftEffect(Mobile from);
    public abstract CraftECA ECA { get; }          // Exceptional Craft Algorithm
}
```

### Registering a Recipe

Recipes are added in `InitCraftList()`:

```csharp
int index = AddCraft(typeof(Dagger), "Blades", "Dagger", 10.0, 40.0, typeof(IronIngot), 1002011, 3, 1044253);
AddSkill(index, SkillName.Tactics, 0.0, 0.0);
SetUse(index, false);
```

`AddCraft` parameters:
1. Item type to create
2. Group name in the gump
3. Display name
4. Minimum skill
5. Maximum skill (for guaranteed success)
6. Primary material type
7. Material name cliloc
8. Material amount required
9. "Not enough material" cliloc

---

## CraftItem

**File:** `Scripts/Engines/Craft/Core/CraftItem.cs`

Represents a single craftable recipe. Handles:
- Material requirements (primary + additional resources)
- Skill requirements
- Exceptional item chance calculation
- Crafting the actual item on success
- Repairing items

### Key Methods

```csharp
// Called to attempt crafting this item
public int Craft(Mobile from, CraftSystem craftSystem, Type typeRes, BaseTool tool);

// Checks if the crafter has materials
public bool ConsumeRes(Mobile from, Type typeRes, CraftSystem craftSystem,
    ref object message, ref Type resType, bool isFailure, CraftItem craftItem);
```

---

## CraftResource System

**File:** `Scripts/Engines/Craft/Core/CraftResource.cs`

Defines material tiers for each crafting type. For example, smithing metals:

```csharp
public enum CraftResource
{
    None = 0,

    // Metals
    Iron,
    DullCopper,
    ShadowIron,
    Copper,
    Bronze,
    Gold,
    Agapite,
    Verite,
    Valorite,

    // Wood
    RegularWood,
    OakWood,
    AshWood,
    YewWood,
    Heartwood,
    Bloodwood,
    Frostwood,

    // Leather
    RegularLeather,
    SpinedLeather,
    HornedLeather,
    BarbedLeather,
    // ...
}
```

Each resource has a `CraftResourceInfo` entry that defines its name, hue, and required skill level to use.

---

## Craft Gump

When a player uses a crafting tool (e.g. smith's hammer), the game opens a `CraftGump` that:
- Lists all craftable items grouped by category
- Shows material requirements
- Shows skill requirement and current chance of success
- Allows selection of resource type (e.g. iron vs valorite)
- Has a "Make Last" button to repeat the last craft
- Has a "Make Number" option for bulk crafting

---

## Exceptional Items

When a player crafts successfully and their skill is high enough, they have a chance to produce an **exceptional** item. Exceptional items:
- Have bonus durability
- Get the crafter's name in their item properties
- May have stat bonuses depending on item type
- Are worth significantly more to players

The chance is calculated by the `CraftECA` (Exceptional Craft Algorithm) attached to the `CraftSystem`.

---

## Adding a Custom Craftable Item

To add a new item to an existing craft system:

1. Create your item class (subclassing the appropriate base, e.g. `BaseWeapon`).
2. Open the relevant craft definition file (e.g. `Scripts/Engines/Craft/DefBlacksmithy.cs`).
3. Add an `AddCraft` call in `InitCraftList()`:

```csharp
AddCraft(
    typeof(MyCustomSword),    // item type
    "Blades",                 // gump group
    "Custom Sword",           // display name
    65.0,                     // min skill
    115.0,                    // max skill (can exceed 100 for rare items)
    typeof(IronIngot),        // primary resource type
    1044036,                  // resource name cliloc ("iron ingot")
    14,                       // amount required
    1044237                   // not enough resource cliloc
);
```

---

## Craft Skill Files

| Skill | Definition File |
|---|---|
| Blacksmithy | `DefBlacksmithy.cs` |
| Carpentry | `DefCarpentry.cs` |
| Tailoring | `DefTailoring.cs` |
| Tinkering | `DefTinkering.cs` |
| Fletching | `DefFletching.cs` |
| Alchemy | `DefAlchemy.cs` |
| Cooking | `DefCooking.cs` |
| Inscription | `DefInscription.cs` |
| Masonry | `DefMasonry.cs` |
| Glassblowing | `DefGlassblowing.cs` |

---

## See Also

- [[Skill System Overview]]
- [[BaseWeapon]]
- [[BaseArmor]]
- [[PlayerMobile]]