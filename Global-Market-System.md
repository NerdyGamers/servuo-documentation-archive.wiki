Global Market System

**Namespace:** Server.Engines.Market **File:** GlobalMarket.cs **Class:** GlobalMarket

The Global Market System (also known as the Global Vendor Market) is an advanced shard-wide economy engine that allows players to search for, view, and purchase items from player-owned vendors across all facets without physically visiting the vendor's location.

---

### Key Features

- **Shard-Wide Search**: Aggregates all items currently for sale on player-owned vendors into a single, searchable database.
- **Remote Purchase**: Allows players to buy items directly through the Market Gump, with the item typically being delivered to the buyer's bank box or backpack.
- **Pet Lore Integration**: Provides detailed stat panels (Lore) for tamed and shrunken pets listed on the market.
- **Economic Balancing**: Implements sales taxes and listing fees to serve as a gold sink and manage inflation.

### Core Components

| Component | Description |
| :--- | :--- |
| **Vendor Search** | The primary client-side interface for querying the market database. |
| **Market Gump** | The central UI for browsing categories, reading bag descriptions, and confirming purchases. |
| **Balance Management** | Automated system for paying vendor salaries (typically 2gp/day) and tracking sales revenue. |
| **Decay Logic** | Vendors expire (typically after 45 days of inactivity) to prevent abandoned stalls from cluttering the market. |

### Configuration and Scripting

The Global Market is highly configurable via `Config/Market.cfg`. Admins can adjust:
- **Tax Rates**: The percentage taken from each sale.
- **Search Restrictions**: Limiting search to specific regions or guarding statuses.
- **Listing Limits**: Maximum number of items a single vendor can list globally.

```csharp
// Example: Checking if an item is eligible for the global market
if ( market.IsEligible( item ) )
{
    market.RegisterItem( item, price, description );
}
```

### Usage Workflow

1. **Listing**: A player places an item on their vendor and sets a price. The server automatically indexes the item.
2. **Searching**: A buyer uses the `[VendorSearch` command (or context menu) to find specific items.
3. **Purchasing**: The buyer selects an item and clicks "Purchase". Gold is deducted from the buyer's account, tax is applied, and the remainder is credited to the seller's vendor.
4. **Delivery**: The item is moved from the vendor's inventory to the buyer's bank.

---

## See Also

- [[Vendor Gump]]
- [[Loot System]]
- [[Banking System]]
- [[World Save System]]