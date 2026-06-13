# Gump Construction Patterns

**Namespace:** `Server.Gumps` **File:** `Server/Gumps.cs` **Class:** `Gump`

Gump construction involves building procedural UI layouts using a coordinate-based system. Understanding these patterns allows for responsive, interactive, and aesthetically pleasing in-game menus.

---

## Overview

A gump is constructed by adding elements (backgrounds, buttons, text) to a list. The order of addition determines the layering (z-order).

### Basic Structure

```csharp
public class MyGump : Gump
{
    public MyGump() : base( 50, 50 ) // initial x, y
    {
        Closable = true;
        Disposable = true;
        Dragable = true;
        Resizable = false;

        AddPage( 0 ); // The base page

        AddBackground( 0, 0, 300, 300, 9270 ); // A common stone background
        AddAlphaRegion( 10, 10, 280, 280 ); // Semi-transparent overlay
    }
}
```

---

## Common Layout Patterns

### Headers and Labels
Using `AddHtmlLocalized` for localized strings or `AddLabel` for plain text.

```csharp
AddLabel( 20, 20, 1152, "System Menu" ); // x, y, hue, text
```

### Responsive Buttons
Buttons trigger the `OnResponse` method with a specific `RelayInfo` ID.

```csharp
AddButton( 20, 250, 4005, 4006, 1, GumpButtonType.Reply, 0 ); // buttonID 1
```

### Text Inputs
Capturing player data via text entries.

```csharp
AddImageTiled( 20, 50, 260, 20, 9354 ); // Input background
AddTextEntry( 25, 50, 250, 20, 0, 1, "Enter Name" ); // entryID 1
```

---

## Advanced Element Reference

| Element | Description | Pattern |
|---|---|---|
| `AddImageTiled` | Repeats an image to fill an area | Good for dynamic backgrounds |
| `AddHtml` | Supports color and basic formatting | Best for long descriptions |
| `AddAlphaRegion` | Makes an area semi-transparent | Professional "modern" look |
| `AddPage` | Creates a new screen within the gump | Multi-tab/multi-page interfaces |

---

## Handling Responses

The `OnResponse` method is the logic handler for button clicks.

```csharp
public override void OnResponse( NetState state, RelayInfo info )
{
    Mobile from = state.Mobile;
    if ( info.ButtonID == 1 )
    {
        // Handle "Submit" button logic
    }
}
```

---

## See Also

- [[Gump System]]
- [[BaseGump]]
- [[Vendor Gump]]
- [[Paperdoll Gump]]