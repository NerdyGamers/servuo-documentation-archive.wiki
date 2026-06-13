# PlayerMobile

**Namespace:** `Server.Mobiles`
**File:** `Scripts/Mobiles/PlayerMobile.cs`
**Inherits from:** `Mobile`

`PlayerMobile` is the class that represents a human player character in ServUO. Every player account creates a `PlayerMobile` instance when a character is made. It extends the base `Mobile` class with player-specific systems including skill management, stat caps, murder counts, housing, quests, and much more.

---

## Overview

While `BaseCreature` handles NPCs and monsters, `PlayerMobile` handles everything unique to a player-controlled character:

- Skill gain and loss
- Stat cap enforcement
- Murder and criminal systems
- Bank box and secure containers
- Paperdoll and equipment
- Quest and achievement tracking
- Party system integration
- Virtue system
- Housing ownership
- Buff/debuff icons
- Client-side packet handling

---

## Key Properties

### Identity and Account

```csharp
public Account Account { get; }           // The account this character belongs to
public bool Young { get; set; }           // Is this character in "young" new-player status
public bool DisplayChampionTitle { get; set; } // Show champion title in paperdoll
```

### Murder System

```csharp
public int Kills { get; set; }            // Total player kills (short-term)
public int ShortTermMurders { get; set; } // Short-term murder count (decays over time)
public bool Murderer { get; }             // True if kills >= Account.MaxKills threshold
public bool Criminal { get; set; }        // Currently flagged as criminal
```

### Skills and Stats

```csharp
public Skills Skills { get; }             // Full skill set
public int StatCap { get; set; }          // Maximum total stat points
public int SkillsCap { get; set; }        // Maximum total skill points (in tenths)
```

### Bank and Storage

```csharp
public BankBox BankBox { get; }           // Player's bank box
public int BankBalance { get; }           // Gold in bank (computed)
```

### Virtues

```csharp
public VirtueInfo Virtues { get; }        // All virtue data (Honor, Valor, etc.)
```

---

## Skill System Integration

`PlayerMobile` hooks into the skill gain system through `OnSkillInvalidated` and the skill check pipeline. Skills are stored in the `Skills` property as a `Skills` object containing individual `Skill` entries.

```csharp
// Checking a player's skill value
double magery = player.Skills[SkillName.Magery].Value;

// Directly setting a skill (GM command use)
player.Skills[SkillName.Swords].Base = 100.0;
```

---

## Murder and Criminal Flags

The murder system tracks kills on a short-term and long-term basis:

- **Short-term murders** decay over time (default 40 hours per count).
- When `ShortTermMurders` exceeds the server threshold (default 5), the player is flagged as a `Murderer` and gets a red hue.
- **Criminal** flag is set separately for recent hostile actions and expires after a timeout.
- Guards will attack murderers and criminals in guarded regions.

```csharp
// Manually flag as criminal
player.Criminal = true;

// Check murderer status
if (player.Murderer)
    player.SendMessage("You are a murderer!");
```

---

## Young Player System

New characters can be placed in "Young" status which grants:
- Protection from PvP damage
- Access to New Player Dungeon
- Special NPC assistance
- Automatic removal when skill/stat thresholds are reached

```csharp
if (player.Young)
    player.SendMessage("Welcome, young adventurer!");
```

---

## Important Overrides

### OnLogin

```csharp
public override void OnLogin()
```
Fired when the player logs in. Commonly overridden in custom systems to send welcome messages, check timers, or apply login effects.

### OnLogout

```csharp
public override void OnLogout()
```
Fired when the player logs out. Used to handle combat logout penalties, save state, etc.

### OnDeath

```csharp
public override void OnDeath(Container c)
```
Fired when the player dies. `c` is the player's corpse. Override to add death penalties, stat loss, or custom loot behavior.

### OnSkillSuccess / OnSkillFail

```csharp
public override void OnSkillSuccess(Skill skill, bool gained)
public override void OnSkillFail(Skill skill)
```
Hooks for reacting to skill checks.

---

## Accessing PlayerMobile from Elsewhere

When you have a `Mobile` reference and need `PlayerMobile`-specific features, cast it:

```csharp
if (mobile is PlayerMobile pm)
{
    pm.SendMessage("Hello, player!");
    int kills = pm.Kills;
}
```

---

## Player Flags

ServUO uses bitfield enums to track player state efficiently:

```csharp
[Flags]
public enum PlayerFlag
{
    None            = 0x00000000,
    Glassblowing    = 0x00000001,
    Masonry         = 0x00000002,
    SandMining      = 0x00000004,
    StoneMining     = 0x00000008,
    ToggleMiningStone = 0x00000010,
    KarmaLocked     = 0x00000020,
    AutoRenewInsurance = 0x00000040,
    // ... and many more
}
```

Check and set flags:

```csharp
bool hasFlag = player.GetFlag(PlayerFlag.KarmaLocked);
player.SetFlag(PlayerFlag.KarmaLocked, true);
```

---

## See Also

- [[BaseCreature]]
- [[Skill System Overview]]
- [[Commands Overview]]
- [[Regions Overview]]
- [[Gump System]]