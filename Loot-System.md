# Loot System

**Namespace:** `Server` **File:** `Scripts/Misc/LootPack.cs`, `Scripts/Mobiles/` **Class:** `LootPack`, `LootPackEntry`

The Loot System controls what items creatures drop when they die. ServUO uses `LootPack` definitions to assign randomized loot tables to creatures, which are evaluated on death.

---

## Overview

When a creature dies, the server calls `GenerateLoot()` on the creature. This method adds items to the creature's corpse container using predefined `LootPack` entries. Each pack contains weighted item entries that are rolled to determine what drops.

---

## LootPack Class

A `LootPack` holds an array of `LootPackEntry` items. When evaluated, it rolls each entry and adds resulting items to the corpse:

```csharp
public static readonly LootPack Rich = new LootPack(new LootPackEntry[]
{
    new LootPackEntry(true, LootPackEntry.Gold, 1.00, "250-400"),
    new LootPackEntry(false, Gems, 0.30, 1)
});
```

The first parameter indicates whether the entry is "always" included (`true`) or chance-based (`false`).

---

## Adding Loot to a Creature

Override `GenerateLoot()` in a creature class:

```csharp
public override void GenerateLoot()
{
    AddLoot(LootPack.Rich);
    AddLoot(LootPack.Gems);
    AddItem(new Gold(Utility.RandomMinMax(100, 200)));
}
```

You can combine multiple `LootPack` references and add specific items directly.

---

## Built-in LootPack Definitions

| LootPack | Description |
|---|---|
| `LootPack.Poor` | Small gold amount, basic drops |
| `LootPack.Meager` | Low gold, occasional magic item |
| `LootPack.Average` | Moderate gold, some magic |
| `LootPack.Rich` | Good gold, frequent magic items |
| `LootPack.FilthyRich` | High gold, strong magic items |
| `LootPack.UltraRich` | Top-tier gold and items |
| `LootPack.Gems` | Random gems |
| `LootPack.LowScrolls` | Level 1-3 spell scrolls |
| `LootPack.MedScrolls` | Level 4-6 spell scrolls |
| `LootPack.HighScrolls` | Level 7-8 spell scrolls |

---

## LootPackEntry Parameters

```csharp
new LootPackEntry(bool always, LootPackItem[] items, double chance, string amountStr)
```

| Parameter | Description |
|---|---|
| `always` | If true, always drops; otherwise uses chance |
| `items` | Array of possible items to pick from |
| `chance` | Probability of this entry firing (0.0–1.0) |
| `amountStr` | Amount range like `"50-100"` or fixed int |

---

## Magic Item Properties

Magic item intensity in loot packs is controlled by `BaseRunicTool` and `RunicReforging` systems. Items generated through loot packs can receive random magical properties based on the creature's `DifficultyLevel` or explicit intensity ranges defined per pack.

---

## See Also

- [[Item System]]
- [[Spawn System]]
- [[BaseCreature]]
- [[Craft System]]