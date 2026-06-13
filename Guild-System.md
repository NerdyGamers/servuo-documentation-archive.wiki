# Guild System

**Namespace:** `Server.Guilds` **File:** `Server/Guilds/Guild.cs` **Class:** `Guild`, `BaseGuild`

The Guild System allows players to form and manage player organizations called guilds. Guilds provide a shared identity, title display, and can declare war on other guilds to enable consensual PvP.

---

## Overview

A guild in ServUO is:

- A named organization with a unique abbreviation
- Led by a Guild Master
- Capable of having officers and regular members
- Able to declare war against other guilds
- Optionally allied with other guilds

---

## Guild Class

```csharp
// Access a player's guild
Guild guild = mobile.Guild as Guild;

if (guild != null)
{
    mobile.SendMessage("Your guild: " + guild.Name);
    mobile.SendMessage("Members: " + guild.Members.Count);
}
```

---

## Guild Properties

| Property | Description |
|---|---|
| `Name` | Full guild name |
| `Abbreviation` | Short tag displayed in brackets |
| `Leader` | The guild master Mobile |
| `Members` | List of all member Mobiles |
| `Allies` | List of allied guilds |
| `Enemies` | List of guilds at war |
| `AllyDeclarations` | Pending alliance requests |
| `WarDeclarations` | Active/pending war declarations |

---

## Creating a Guild

Players create guilds by purchasing a Guild Deed from a provisioner NPC, then double-clicking it. The system:

1. Prompts for a guild name and abbreviation
2. Creates the `Guild` object
3. Sets the player as Guild Master

---

## Guild Wars

Guild wars enable PvP between guild members:

- Both guilds must mutually declare war for it to take effect
- During a war, members can attack each other without going criminal
- Wars can be ended by either guild's guild master

---

## Alliances

Guilds can form alliances to display shared guild titles and coordinate without being at war:

```csharp
bool allied = guild.IsAlly(otherGuild);
bool atWar = guild.IsEnemy(otherGuild);
```

---

## Guild Titles

Members can be assigned titles by the guild master:

- Titles are displayed below the player's name
- The guild abbreviation is always shown in brackets: `[GUILD]`
- Players can toggle display with the `DisplayGuildTitle` flag on `PlayerMobile`

---

## See Also

- [[PlayerMobile]]
- [[Faction System]]
- [[Commands Overview]]
- [[Regions Overview]]