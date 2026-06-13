# Faction System

**Namespace:** `Server.Factions` **File:** `Scripts/Engines/Factions/` **Class:** `Faction`, `FactionMember`

The Faction System implements Ultima Online's political/combat alignment system with four competing factions fighting for control of Felucca cities and Sigil stones.

---

## Overview

Factions are large player-vs-player organizations. Four factions compete for control of cities by capturing Sigils:

| Faction | Abbreviation |
|---|---|
| True Britannians | TB |
| Council of Mages | COM |
| Minax | Minax |
| Shadowlords | SL |

Winning the Faction Wars grants control of cities and access to special faction vendors and items.

---

## Joining a Faction

Players join factions by speaking to a faction recruiter NPC. Requirements:

- Character must be at least 30 days old (configurable)
- Cannot be a murderer
- Cannot already be in a faction
- Must be on Felucca

---

## Faction Points

Faction points (silver) are earned by:

- Killing enemy faction members
- Capturing Sigils
- Placing/defending Sigils in the faction stronghold

Points are spent on faction armor, artifacts, and titles.

---

## Sigils

Sigils are capturable stones that spawn at faction strongholds:

1. A faction steals the Sigil from an enemy city
2. The Sigil is placed in the stealing faction's stronghold
3. After a corruption period, the Sigil belongs to the faction
4. Holding all Sigils for a set duration wins the war

---

## Faction Armor

Faction members can purchase faction-inscribed armor from faction vendors using faction silver. Faction armor:

- Cannot be used by non-faction members
- Has reduced durability
- Provides faction affiliation visual markings

---

## Key Classes

| Class | Description |
|---|---|
| `Faction` | Represents a faction definition |
| `FactionMember` | Wraps a PlayerMobile's faction state |
| `FactionState` | Server-wide faction state manager |
| `Sigil` | The capturable item |
| `FactionVendor` | Vendor selling faction goods |
| `FactionWarHorse` | Special mount for faction members |

---

## Checking Faction Membership

```csharp
Faction faction = Faction.Find(mobile);
if (faction != null)
{
    mobile.SendMessage("You are in faction: " + faction.Definition.FriendlyName);
}
```

---

## See Also

- [[PlayerMobile]]
- [[Regions Overview]]
- [[Combat System]]
- [[Commands Overview]]