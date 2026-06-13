# BaseMerchant

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/Vendors/BaseMerchant.cs`
**Inherits from:** `BaseVendor`

`BaseMerchant` is a base class for general goods merchants in ServUO. It extends `BaseVendor` with merchant-specific behavior and serves as the parent for many town shopkeeper types.

---

## Overview

Merchants are vendors that sell general supplies, reagents, tools, and miscellaneous goods. They differ from specialized vendors (healers, smiths, etc.) in that they stock a broad variety of items. `BaseMerchant` provides sensible defaults for NPC merchants that do not require specialized logic.

---

## Key Behavior

- Stocks items defined in `InitSBInfo()` like all vendors
- Default body/clothing reflects a generic shopkeeper appearance
- Responds to speech triggers like `"buy"`, `"sell"`, and `"vendor buy"`
- Will call town guards if attacked in a guarded region

---

## Example Subclass

```csharp
public class MyGeneralStore : BaseMerchant
{
    private List<SBInfo> m_SBInfos = new List<SBInfo>();
    protected override List<SBInfo> SBInfos => m_SBInfos;

    [Constructable]
    public MyGeneralStore() : base("the shopkeeper")
    {
        SetSkill(SkillName.ItemID, 60.0, 83.0);
    }

    public override void InitSBInfo()
    {
        m_SBInfos.Add(new SBMyGeneralStore());
    }

    public MyGeneralStore(Serial serial) : base(serial) { }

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

## Common Merchant Subclasses

| Class | Sells |
|---|---|
| `Provisioner` | Food, tools, backpacks |
| `MageShop` | Reagents, scrolls, spellbooks |
| `ArmsDealer` | Weapons and armor |
| `Carpenter` | Wood, boards, furniture |
| `Tailor` | Cloth, thread, clothing |
| `Jeweler` | Gems, jewelry |

---

## See Also

- [[BaseVendor]]
- [[BaseHealer]]
- [[Craft System]]
- [[Gump System]]