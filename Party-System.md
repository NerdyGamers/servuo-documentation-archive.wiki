# Party System

**Namespace:** `Server.Engines.PartySystem` **File:** `Scripts/Engines/Party/Party.cs` **Class:** `Party`

The Party System allows players to group together, share experience and loot notifications, and communicate privately via party chat.

---

## Overview

Parties in ServUO:

- Can have up to 10 members
- Share party chat via the orange channel
- Can track each other on the mini-map
- Have a leader who can invite and kick members

---

## Party Class

```csharp
// Get the party of a mobile
Party party = Party.Get(mobile);

if (party != null)
{
    // Iterate members
    foreach (PartyMemberInfo pmi in party.Members)
    {
        Mobile member = pmi.Mobile;
        member.SendMessage("Hello from party leader!");
    }
}
```

---

## Creating and Joining a Party

1. A player uses the `[Add` targeting cursor or right-click menu to invite another
2. The invitee accepts via a gump prompt
3. A new `Party` is created with the inviter as leader

Alternately:

```csharp
// Force-add a mobile to a party
Party.Invite(inviter, target);
```

---

## Party Properties

| Property | Description |
|---|---|
| `Leader` | The party leader Mobile |
| `Members` | List of PartyMemberInfo |
| `Count` | Number of current members |
| `CanInvite` | Whether invitations are allowed |

---

## Party Chat

Party members communicate using the `/` prefix by default:

```
/Hello party members!
```

This sends a message only visible to party members.

---

## Disbanding

A party is disbanded when:

- The leader leaves or is kicked
- Only one member remains
- The leader manually disbands using the party menu

---

## Experience and Loot Sharing

ServUO does not automatically share experience or loot between party members. Custom scripts must implement sharing logic using the `Party` class to iterate members and apply bonuses.

---

## See Also

- [[PlayerMobile]]
- [[Combat System]]
- [[Gump System]]
- [[Guild System]]