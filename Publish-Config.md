# Publish Config

**Namespace:** `Server` **File:** `Scripts/Misc/PublishInfo.cs`, `Server/Configuration/` **Class:** `PublishInfo`, `ServerConfiguration`

Publish Config in ServUO controls which expansion features, systems, and content are active on the server. It acts as a centralized switch for enabling or disabling publish-level game mechanics.

---

## Overview

ServUO is designed to support multiple Ultima Online "publishes" — the historical game update versions. `PublishInfo` and related configuration classes allow server operators to tune which systems are enabled to match a target era.

---

## Key Configuration Files

| File | Description |
|---|---|
| `ServerSettings.cfg` | Main server settings (port, name, etc.) |
| `Scripts/Misc/PublishInfo.cs` | Publish-level feature switches |
| `Scripts/Misc/SkillsConfig.cs` | Skill cap and gain settings |
| `Scripts/Misc/RegionConfig.cs` | Region configuration defaults |

---

## PublishInfo Settings

`PublishInfo` contains static properties that gate features:

```csharp
public static class PublishInfo
{
    public static bool AOS => true;  // Age of Shadows mechanics
    public static bool SE  => true;  // Samurai Empire
    public static bool ML  => true;  // Mondain's Legacy
    public static bool SA  => true;  // Stygian Abyss
    public static bool HS  => true;  // High Seas
    public static bool TOL => true;  // Time of Legends
}
```

---

## SkillsConfig Settings

```csharp
public static class SkillsConfig
{
    public static double TotalSkillCap => 720.0;   // Max total skills
    public static double IndividualSkillCap => 100.0; // Per-skill cap
    public static double MaxMobileStats => 225.0;   // Max STR+DEX+INT
    public static double StatCap => 125.0;         // Individual stat cap
}
```

---

## ServerSettings.cfg

The main configuration file uses key=value pairs:

```
ServerName = My ServUO Shard
Port = 2593
AutoDetectAddress = True
PublicPort = 2593
MaxAccountsPerIP = 2
AutoSave = True
AutoSaveFrequency = 300
```

---

## Feature Flags

Common server customization points:

| Setting | Description |
|---|---|
| `AccountGoldStorageEnabled` | Virtual gold system on/off |
| `UseInsuranceSystem` | Item insurance mechanic |
| `UsePowerScrolls` | Allow skills above 100 via scrolls |
| `EnableSkillMasteries` | Allow skill mastery quests |
| `EnableExpandedStorage` | Allow house storage increases |

---

## See Also

- [[Skill System]]
- [[World Generation]]
- [[Account System]]
- [[Commands Overview]]