# Banking System

**Namespace:** `Server` **File:** `Scripts/Misc/Banker.cs`, `Scripts/Items/Containers/BankBox.cs` **Class:** `Banker`, `BankBox`

The Banking System provides players with secure, persistent item storage through bank NPCs. Each player has a unique `BankBox` that is not dropped on death and can be accessed at any banker NPC.

---

## Overview

The bank serves two purposes:

1. **Item storage** — A personal container accessible from any bank NPC
2. **Gold management** — Gold can be deposited or withdrawn as physical coins or virtual account balance

---

## BankBox

`BankBox` is a specialized container tied to a specific `PlayerMobile`:

```csharp
// Access a player's bank box
BankBox bank = player.BankBox;

// Add item to bank
bank.AddItem(new Gold(500));

// Check total gold in bank
int gold = Banker.GetBalance(player);
```

---

## Banker NPC Methods

The `Banker` class provides static utility methods for gold operations:

| Method | Description |
|---|---|
| `Banker.GetBalance(Mobile)` | Returns total gold in player's bank |
| `Banker.Deposit(Mobile, int)` | Deposits gold into the bank |
| `Banker.Withdraw(Mobile, int)` | Withdraws gold from the bank |
| `Banker.Withdraw(Mobile, Item)` | Withdraws a specific item from bank |

---

## Bank Access

Players open their bank box by saying `"bank"` to a Banker NPC or using the context menu. The `Banker` class handles the speech event:

```csharp
public class Banker : BaseVendor
{
    public override bool HandlesOnSpeech(Mobile from) => true;

    public override void OnSpeech(SpeechEventArgs e)
    {
        if (e.Speech.ToLower() == "bank")
            e.Mobile.BankBox.Open(e.Mobile);
    }
}
```

---

## Withdrawal Checks

Before withdrawing gold:

- The player must have sufficient balance
- The operation respects the player's weight limit for physical gold
- Virtual gold systems (if enabled) may bypass weight

---

## Check System

For large gold transfers, players can create checks:

- `BankCheck` is an item representing a large denomination
- Created when depositing large amounts via NPC vendors
- Can be redeemed at any banker for physical gold

---

## Bank Box Properties

| Property | Value |
|---|---|
| Max items | 125 (default) |
| Max weight | Unlimited |
| Death safe | Yes — never drops on death |
| Shared | No — unique per player |

---

## See Also

- [[Item System]]
- [[BaseMerchant]]
- [[Commands Overview]]
- [[Gump System]]