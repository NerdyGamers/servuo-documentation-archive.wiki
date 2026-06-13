# Gump System

**Namespace:** `Server.Gumps`
**Primary Files:** `Scripts/Gumps/` and `Server/Gump.cs`

Gumps are the graphical dialog windows used throughout Ultima Online and ServUO. They are the primary UI layer for vendors, skills, quests, paperdolls, crafting, and any custom game systems. ServUO provides a full server-side gump framework that sends gump packets to the client and handles button/entry responses.

---

## Overview

A gump is a server-defined UI window that is rendered by the client. The server tells the client what elements to draw (backgrounds, labels, buttons, text inputs, checkboxes, etc.) and the client renders them. When the player interacts (clicks a button, types text, checks a box), the client sends a response packet back to the server.

Key concepts:
- Gumps are **stateless from the client's perspective** — every update requires resending the full gump
- The server defines all layout in code
- `Gump.cs` is the base class; all custom gumps subclass it
- Responses are handled in `OnResponse()`

---

## Gump Base Class

```csharp
public class Gump
{
    public int X { get; set; }           // Screen X position
    public int Y { get; set; }           // Screen Y position
    public uint Serial { get; }          // Unique gump serial
    public int TypeID { get; }           // Gump type identifier

    public virtual void OnResponse(NetState sender, RelayInfo info);
    public virtual void OnServerClose(NetState owner);
}
```

---

## Creating a Simple Gump

```csharp
public class MyGump : Gump
{
    public MyGump(Mobile from) : base(100, 100)
    {
        this.Closable = true;
        this.Disposable = true;
        this.Dragable = true;
        this.Resizable = false;

        AddPage(0);

        // Background tile
        AddBackground(0, 0, 300, 200, 9200);

        // Title label
        AddLabel(20, 20, 1153, "My Custom Gump");

        // A button (button ID 1)
        AddButton(20, 60, 4005, 4007, 1, GumpButtonType.Reply, 0);
        AddLabel(55, 62, 0, "Click Me");

        // Close button (button ID 0 = close)
        AddButton(260, 10, 4017, 4019, 0, GumpButtonType.Reply, 0);
    }

    public override void OnResponse(NetState sender, RelayInfo info)
    {
        Mobile from = sender.Mobile;

        switch (info.ButtonID)
        {
            case 0:
                // Closed or cancel
                break;
            case 1:
                from.SendMessage("You clicked the button!");
                break;
        }
    }
}
```

To open the gump for a player:
```csharp
from.SendGump(new MyGump(from));
```

---

## Common Gump Elements

### Backgrounds
```csharp
AddBackground(x, y, width, height, gumpID);
// Common background IDs: 9200, 9270, 2620, 5054, 3500
```

### Labels
```csharp
AddLabel(x, y, hue, text);          // Static label
AddHtml(x, y, width, height, html, background, scrollbar); // HTML label
AddHtmlLocalized(x, y, w, h, cliloc, background, scrollbar); // Localized text
```

### Buttons
```csharp
AddButton(x, y, normalID, pressedID, buttonID, type, param);
// GumpButtonType.Reply = sends response to server
// GumpButtonType.Page = changes gump page
```

### Images
```csharp
AddImage(x, y, gumpID);             // Static image
AddImageTiled(x, y, width, height, gumpID); // Tiled image
AddImageTiledButton(x, y, pressedID, normalID, buttonID, type, param, gumpID, textHue, textX, textY, text);
```

### Input Fields
```csharp
AddTextEntry(x, y, width, height, hue, entryID, initialText);
// Retrieve value in OnResponse:
string value = info.GetTextEntry(entryID).Text;
```

### Checkboxes and Radio Buttons
```csharp
AddCheck(x, y, inactiveID, activeID, initialState, switchID);
AddRadio(x, y, inactiveID, activeID, initialState, switchID);
// Retrieve in OnResponse:
bool isChecked = info.IsSwitched(switchID);
```

### Pages
```csharp
AddPage(pageNum);  // Everything added after this is on this page
// Page 0 = shown on all pages
```

---

## Handling Responses

```csharp
public override void OnResponse(NetState sender, RelayInfo info)
{
    Mobile from = sender.Mobile;
    if (from == null || from.Deleted) return;

    int buttonID = info.ButtonID;

    // Read text entry
    TextRelay tr = info.GetTextEntry(0);
    string input = tr == null ? "" : tr.Text.Trim();

    // Read checkbox
    bool optionChecked = info.IsSwitched(1);

    switch (buttonID)
    {
        case 1:
            from.SendMessage($"You typed: {input}");
            break;
    }
}
```

---

## Gump Hues (Text Colors)

Common hue values for `AddLabel`:

| Hue | Color |
|---|---|
| 0 | Default (white on dark bg) |
| 33 | Yellow |
| 53 | Red |
| 68 | Green |
| 1153 | Light Blue |
| 2049 | Gold |

---

## Common Background IDs

| ID | Style |
|---|---|
| 9200 | Standard stone window |
| 9270 | Darker stone window |
| 2620 | Papyrus / parchment |
| 5054 | Metal frame |
| 3500 | Book style |

---

## See Also

- [[Commands Overview]]
- [[PlayerMobile]]
- [[Craft System]]