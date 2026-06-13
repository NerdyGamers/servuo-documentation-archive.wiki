# Utility Class

**Namespace:** `Server` **File:** `Server/Utility.cs` **Class:** `Utility`

The `Utility` class is a static helper class used throughout the ServUO codebase. It provides common random number generation, distance calculations, formatting helpers, and string manipulation tools.

---

## Overview

Rather than using `System.Random` directly, ServUO scripts use `Utility.Random*` methods for game randomness. This ensures all random operations go through a controlled, seeded source.

---

## Random Methods

```csharp
// Random integer [0, max)
int roll = Utility.Random(6); // 0-5

// Random integer in range [min, max]
int damage = Utility.RandomMinMax(10, 20);

// Random double [0.0, 1.0)
double chance = Utility.RandomDouble();

// Random boolean
bool flip = Utility.RandomBool();

// Chance check (0.0 to 1.0 = 0% to 100%)
bool hit = Utility.RandomDouble() < 0.75; // 75% chance
```

---

## List Helpers

```csharp
// Pick a random element from a list
string name = Utility.RandomList("Alice", "Bob", "Carol");

// Shuffle a list in place
Utility.Shuffle(myList);
```

---

## Distance and Location

```csharp
// Get distance between two points
int dist = Utility.Distance(point1, point2);

// Get random point within a rectangle
Point3D p = Utility.RandomList(new Point3D(100, 100, 0), new Point3D(200, 200, 0));
```

---

## String Helpers

```csharp
// Format a number with commas: 1,234,567
string formatted = Utility.FormatNumber(1234567);

// Random string from a list
string title = Utility.RandomList("the Brave", "the Wise", "the Bold");

// Dye color by name
int hue = Utility.RandomDyedHue();
```

---

## Time Helpers

```csharp
// Parse a TimeSpan from a string like "1:30:00"
TimeSpan ts = Utility.ToTimeSpan("1:30:00");
```

---

## Common Constants

| Constant | Value |
|---|---|
| `Utility.RandomBool()` | 50/50 true/false |
| Seed | Based on `DateTime.Now.Ticks` at startup |

---

## See Also

- [[Timer System]]
- [[Event System]]
- [[Item System]]
- [[BaseCreature]]