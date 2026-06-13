# BaseVendor

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/Vendors/BaseVendor.cs`
**Inherits from:** `Mobile`

`BaseVendor` is the abstract base class for all NPC vendors in ServUO. It provides the inventory system, buy/sell gumps, restocking logic, and gold handling that all vendor types build upon.

---

## Overview

Vendors are non-player characters that buy and sell items with players. `BaseVendor` manages:
- A buy list of items the vendor sells
- A sell list of item types the vendor will purchase from players
- Automatic restocking on a timer
- Gold generation and payment handling
- The buy/sell gump interaction flow

---

## Key Properties

```csharp
public virtual bool IsActiveVendor { get; }      // Whether vendor is currently trading
public virtual bool IsActiveSeller { get; }      // Sells items to players
public virtual bool IsActiveBuyer { get; }       // Buys items from players
public virtual bool IsValidBuyer(Mobile from);   // Can this player trade?
public VendorShoeType ShoeType { get; set; }     // Visual shoe type
```

---

## Inventory Methods

```csharp
public abstract void InitSBInfo();               // Called at creation to populate sell/buy lists
protected void AddSBInfo(SBInfo info);           // Register a buy/sell list
```

Each vendor subclass implements `InitSBInfo()` and calls `AddSBInfo()` with one or more `SBInfo` objects that define what the vendor stocks.

### SBInfo

`SBInfo` holds a `BuyInfo` list (items the vendor sells) and a `SellInfo` list (items the vendor buys).

```csharp
public class SBMyVendor : SBInfo
{
    private List<GenericBuyInfo> m_BuyInfo = new InternalBuyInfo();
    private IShopSellInfo m_SellInfo = new InternalSellInfo();

    public override List<GenericBuyInfo> BuyInfo => m_BuyInfo;
    public override IShopSellInfo SellInfo => m_SellInfo;

    public class InternalBuyInfo : List<GenericBuyInfo>
    {
        public InternalBuyInfo()
        {
            Add(new GenericBuyInfo(typeof(Bandage), 5, 20, 0xE21, 0));
            // type, price, amount, itemID, hue
        }
    }

    public class InternalSellInfo : GenericSellInfo
    {
        public InternalSellInfo()
        {
            Add(typeof(Bandage), 3); // type, sell price
        }
    }
}
```

---

## Creating a Custom Vendor

```csharp
public class MyHerbalist : BaseVendor
{
    private List<SBInfo> m_SBInfos = new List<SBInfo>();

    protected override List<SBInfo> SBInfos => m_SBInfos;

    [Constructable]
    public MyHerbalist() : base("the herbalist")
    {
        SetSkill(SkillName.ItemID, 64.0, 100.0);
    }

    public override void InitSBInfo()
    {
        m_SBInfos.Add(new SBMyHerbalist());
    }

    public MyHerbalist(Serial serial) : base(serial) { }

    public override void Serialize(GenericWriter writer)
    {
        base.Serialize(writer);
        writer.Write(0);
    }

    public override void Deserialize(GenericReader reader)
    {
        base.Deserialize(reader);
        int version = reader.ReadInt();
    }
}
```

---

## Restocking

Vendors automatically restock their inventories on a timer (default every 1 hour). The restock system refills items in the buy list back to their maximum quantity. You can override the restock interval:

```csharp
public override TimeSpan RestockDelay => TimeSpan.FromMinutes(30);
```

---

## Gold Handling

Vendors keep gold internally rather than in a physical container. When a player buys from a vendor, gold is transferred from the player's backpack or bank. When selling to a vendor, gold is added directly to the player's backpack.

---

## See Also

- [[BaseCreature]]
- [[BaseMerchant]]
- [[BaseHealer]]
- [[Vendor Gump]]
- [[Gump System]]