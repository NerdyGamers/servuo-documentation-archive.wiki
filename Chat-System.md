# Chat System

**Namespace:** `Server.Engines.Chat` **File:** `Scripts/Engines/Chat/` **Class:** `ChatSystem`, `Channel`, `ChatUser`

The Chat System provides an optional in-game channel-based chat engine. Players can create and join named channels, separate from standard speech and party chat.

---

## Overview

The Chat System is a legacy feature from early Ultima Online. It provides:

- Global and custom named chat channels
- Per-channel moderation (moderator controls)
- Channel passwords
- Player-created channels

It is enabled/disabled in `ServerSettings.cfg` or via configuration.

---

## Key Classes

| Class | Description |
|---|---|
| `ChatSystem` | Static entry point for chat operations |
| `Channel` | A named chat room |
| `ChatUser` | A player enrolled in the chat system |

---

## Default Channels

ServUO creates several default channels on startup in `ChatSystem.cs`:

- `General` — Available to all
- `Trade` — For item trading discussion
- `Help` — For player assistance requests

Additional channels can be added in the script.

---

## Channel Operations

```csharp
// Get or create a channel
Channel ch = Channel.AddChannel("MyChannel");

// Add a user to a channel
ChatUser user = ChatUser.GetChatUser(mobile);
if (user != null)
    ch.AddUser(user);

// Send a message to all channel members
ch.SendMessage(0, "Welcome to MyChannel!");
```

---

## ChatUser Operations

```csharp
// Enroll a player in the chat system
ChatUser user = ChatUser.AddChatUser(mobile);

// Check current channel
Channel current = user.CurrentChannel;

// Remove player from chat
ChatUser.RemoveChatUser(user);
```

---

## Moderation

Channels can have a designated moderator:

- Moderators can add/remove users
- Moderators can set the channel voice mode (all speak vs moderator only)
- Moderators can grant voice to individual users

---

## Channel Properties

| Property | Description |
|---|---|
| `Name` | Channel name |
| `Password` | Optional password for access |
| `Moderator` | The ChatUser with mod permissions |
| `Users` | List of ChatUsers in the channel |
| `Banned` | List of banned ChatUsers |

---

## See Also

- [[Commands Overview]]
- [[PlayerMobile]]
- [[Guild System]]
- [[Gump System]]