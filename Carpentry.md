# Carpentry

**Namespace:** `Server` **File:** `Scripts/Skills/Carpentry.cs` **Class:** `Carpentry`

Carpentry is a crafting skill that allows players to create wooden furniture, containers, weapons, and decorative items. It is often paired with Lumberjacking for resource gathering.

---

## Overview

Carpentry involves:

- **Crafting** — Creating items using a carpentry tool (e.g., saw, plane)
- **Wood Types** — Using different woods (Oak, Ash, etc.) to apply bonuses
- **Add-ons** — Creating multi-tile objects like beds and looms for houses

---

## Requirements

To craft items, a player needs:
1. **Skill level** — Minimum Carpentry skill for the desired item
2. **Resources** — Boards or logs in inventory
3. **Tools** — An equipped or targeted carpentry tool
4. **Secondary Skills** — Some items (like instruments) require Music or other skills

---

## Item Categories

| Category | Example Items |
|---|---|
| Furniture | Chairs, Tables, Screens |
| Containers | Chests, Boxes, Barrels |
| Weapons | Quarterstaff, Gnarled Staff |
| Add-ons | Forge, Anvil, Spinning Wheel |
| Misc | Training Dummy, Pickpocket Dip |

---

## Wood Modifiers

When using special woods, the crafted item inherits properties:

| Wood Type | Bonus |
|---|---|
| Oak | Luck, Lower Requirements |
| Ash | Lower Weight, Swing Speed |
| Yew | Health Regeneration |
| Heartwood | Random Property |
| Bloodwood | Life Leech |
| Frostwood | Cold Damage |

---

## Scripting a Carpentry Item

Carpentry items are defined in the `DefCarpentry` system.

```csharp
public class LargeTable : Item
{
    [Constructable]
    public LargeTable() : base( 0xB3F )
    {
        Weight = 1.0;
    }

    public override void Serialize( GenericWriter writer ) { base.Serialize( writer ); }
    public override void Deserialize( GenericReader reader ) { base.Deserialize( reader ); }
}
```

---

## See Also

- [[Craft System]]
- [[Skill System Overview]]
- [[Blacksmithy]]
- [[Tinkering]]