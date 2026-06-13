# BaseHealer

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/Vendors/BaseHealer.cs`
**Inherits from:** `BaseVendor`

`BaseHealer` is the base class for NPC healers in ServUO. Healers resurrect dead players, cure poison, and heal wounds for a fee or for free depending on the server configuration.

---

## Overview

Healers are a staple NPC type found in towns and near dangerous areas. They provide a last-resort recovery option for players who have died nearby or are suffering from ailments. `BaseHealer` handles:
- Resurrecting ghost players
- Curing poison
- Healing hit points
- Charging gold for services (configurable)

---

## Key Properties

```csharp
public virtual bool IsActive { get; }         // Whether healer will treat players
public virtual bool ChargesFee { get; }       // Whether services cost gold
public virtual int ResurrectFee { get; }      // Gold cost to resurrect
public virtual int HealFee { get; }           // Gold cost to heal
public virtual int CureFee { get; }           // Gold cost to cure poison
```

---

## Interaction Flow

When a player single-clicks or says "Help" near a healer:
1. The healer checks if the player is a ghost, poisoned, or injured.
2. If conditions are met, the healer offers the appropriate service.
3. If `ChargesFee` is true, gold is deducted from the player's backpack.
4. The service is applied and a confirmation message is sent.

---

## Creating a Custom Healer

```csharp
public class MyFreeHealer : BaseHealer
{
    public override bool ChargesFee => false;

    [Constructable]
    public MyFreeHealer()
    {
        Name = "Brother Thomas";
        Title = "the healer";
    }

    public override void InitSBInfo() { }

    public MyFreeHealer(Serial serial) : base(serial) { }

    public override void Serialize(GenericWriter writer)
    {
        base.Serialize(writer);
        writer.Write(0);
    }

    public override void Deserialize(GenericReader reader)
    {
        base.Deserialize(reader);
        reader.ReadInt();
    }
}
```

---

## Built-in Healer Types

| Class | Description |
|---|---|
| `Healer` | Standard town healer, charges a small fee |
| `EvilHealer` | Found in dungeons, serves negative-karma players |
| `Alchemist` | Sells potions, may offer healing services |

---

## See Also

- [[BaseVendor]]
- [[BaseMerchant]]
- [[PlayerMobile]]
- [[Commands Overview]]