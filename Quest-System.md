# Quest System

**Namespace:** `Server.Engines.Quests` **File:** `Scripts/Engines/Quests/` **Base Class:** `BaseQuest`

The Quest System in ServUO provides a framework for creating structured, multi-step quests with objectives, rewards, and conversation trees. Quests are assigned to players through NPC interactions.

---

## Overview

Quests use a modular design:

- A `BaseQuest` subclass defines the quest structure
- `QuestObjective` subclasses define individual goals
- `QuestConversation` subclasses handle NPC dialogue
- Players track active quests in their `QuestSystem` collection

---

## Creating a Quest

```csharp
public class MyQuest : BaseQuest
{
    public override object Title => "The Missing Shipment";
    public override object Description => "Find the stolen goods and return them.";
    public override object Refuse => "Very well. Return when you are ready.";
    public override object Uncomplete => "You have not yet completed the task.";
    public override object Complete => "Excellent work! Here is your reward.";

    public MyQuest() : base()
    {
        AddObjective(new SlayObjective(typeof(Orc), "orcs", 10));
        AddReward(new BaseReward(typeof(Gold), 500));
    }
}
```

---

## Quest Objectives

ServUO includes several built-in objective types:

| Objective Class | Purpose |
|---|---|
| `SlayObjective` | Kill a number of a specific creature type |
| `ObtainObjective` | Collect a specific item |
| `DeliverObjective` | Deliver an item to an NPC |
| `EscortObjective` | Escort an NPC to a destination |

Custom objectives can be created by subclassing `QuestObjective`:

```csharp
public class MyObjective : QuestObjective
{
    public override object Message => "Gather 5 iron ingots.";
    public override int MaxProgress => 5;

    public override void RenderProgress(BaseGump gump)
    {
        gump.AddHtml(...);
    }
}
```

---

## Quest NPCs

Quests are offered through NPC quest givers that subclass `BaseQuester`:

```csharp
public class MyQuestGiver : BaseQuester
{
    public override void OnTalk(PlayerMobile player, bool contextMenu)
    {
        if (!player.Quest is MyQuest)
            new MyQuest().SendOffer(player);
    }
}
```

---

## Quest State

| State | Description |
|---|---|
| Not started | Player has not accepted the quest |
| In progress | Player has accepted and objectives are being tracked |
| Completed | All objectives finished, reward pending collection |
| Finished | Quest fully closed and removed |

Players can hold multiple quests simultaneously unless restricted by quest logic.

---

## Rewards

Rewards are defined as `BaseReward` entries or custom reward logic in `GiveRewards()`:

```csharp
public override void GiveRewards()
{
    Owner.AddToBackpack(new Gold(500));
    Owner.SendMessage("You have completed the quest!");
    base.GiveRewards();
}
```

---

## See Also

- [[Gump System]]
- [[BaseCreature]]
- [[Timer System]]
- [[Event System]]