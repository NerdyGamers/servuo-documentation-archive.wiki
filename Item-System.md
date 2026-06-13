# Item System

**Namespace:** `Server` **File:** `Scripts/Items/` **Base Class:** `Item`

The Item System defines all physical objects in the ServUO world. Items include equipment, consumables, containers, decorations, and quest objects. Every world item inherits from the `Item` base class.

---

## Overview

`Item` is the root class for all non-mobile world objects. Items are placed in the world, stored in containers, or equipped by mobiles. Key properties include a serial number for persistence, a position in the world or parent container, and a graphic tile ID.

---

## Item Base Class

```csharp
public class MyItem : Item
{
    [Constructable]
    public MyItem() : base(0x1F14) // ItemID (graphic)
    {
        Name = "My Item";
        Weight = 1.0;
        Stackable = false;
    }

    public MyItem(Serial serial) : base(serial) { }

    public override void Serialize(GenericWriter writer)
    {
        base.Serialize(writer);
        writer.Write(0); // version
    }

    public override void Deserialize(GenericReader reader)
    {
        base.Deserialize(reader);
        int version = reader.ReadInt();
    }
}
```

---

## Key Item Properties

| Property | Type | Description |
|---|---|---|
| `ItemID` | `int` | Graphic tile ID used by the client |
| `Name` | `string` | Display name |
| `Weight` | `double` | Weight in stones |
| `Amount` | `int` | Stack count (if Stackable) |
| `Stackable` | `bool` | Whether items can stack |
| `Movable` | `bool` | Whether players can pick it up |
| `Hue` | `int` | Color hue override |
| `LootType` | `LootType` | Blessed, Cursed, or Regular |
| `Parent` | `object` | Container, mobile, or null (world) |
| `Map` | `Map` | Current map |
| `Location` | `Point3D` | Current world position |

---

## Item Categories

| Category | Base Class | Description |
|---|---|---|
| Weapons | `BaseWeapon` | Melee and ranged weapons |
| Armor | `BaseArmor` | Body protection pieces |
| Clothing | `BaseClothing` | Wearable cosmetic items |
| Containers | `Container` | Holds other items |
| Food | `Food` | Consumable nourishment |
| Reagents | `Reagent` | Used in spellcasting |
| Tools | `BaseTool` | Used for crafting actions |
| Scrolls | `SpellScroll` | Castable spells on paper |

---

## Lifecycle Methods

| Method | Trigger |
|---|---|
| `OnAdded(object parent)` | Item placed into a container or equipped |
| `OnRemoved(object parent)` | Item removed from parent |
| `OnDoubleClick(Mobile from)` | Player double-clicks the item |
| `OnSingleClick(Mobile from)` | Player single-clicks (displays label) |
| `OnDelete()` | Item is about to be deleted |
| `GetChildProperties(...)` | Adds tooltip properties |

---

## Serialization

All items must implement `Serialize` and `Deserialize` to persist between server restarts. Use versioned reading for forward compatibility:

```csharp
public override void Serialize(GenericWriter writer)
{
    base.Serialize(writer);
    writer.Write(1); // version
    writer.Write(_myValue);
}

public override void Deserialize(GenericReader reader)
{
    base.Deserialize(reader);
    int version = reader.ReadInt();
    if (version >= 1)
        _myValue = reader.ReadInt();
}
```

---

## See Also

- [[Craft System]]
- [[Gump System]]
- [[BaseCreature]]
- [[Spawn System]]