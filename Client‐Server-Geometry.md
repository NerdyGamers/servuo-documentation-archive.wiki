Client-Server Geometry

**Namespace:** Server **File:** Server/Map.cs **Class:** Map

Client-Server Geometry refers to the spatial relationship and coordinate mapping between the ServUO server and the Ultima Online game client. ServUO manages facets, altitudes, and line-of-sight (LOS) through a tile-based geometric system.

---

### Coordinate Systems

ServUO uses a standard (X, Y, Z) coordinate system where:
- **X**: Horizontal position (Left to Right).
- **Y**: Vertical position (Top to Bottom).
- **Z**: Altitude (Height).

| Component | Range / Unit | Description |
| :--- | :--- | :--- |
| **X/Y Grid** | 0 to MapWidth/Height | Individual 1x1 tiles. |
| **Z-Axis** | -128 to 127 | Discrete height levels for items and mobiles. |
| **Facets** | Map ID (0-5+) | Independent coordinate planes (Felucca, Trammel, etc.). |

### Facet Mapping

Each facet in ServUO is defined by its dimensions and its relationship to the underlying client data files (`map*.mul` or `map*.uop`).

```csharp
Map felucca = Map.Felucca;
int width = felucca.Width;
int height = felucca.Height;

// Get the top-most Z at a location
int z = felucca.GetAverageZ( x, y );
```

### Line of Sight (LOS)

The server calculates Line of Sight to determine if an entity can "see" or interact with a target. Geometry checks involve:
- **Obstacles**: Static tiles (walls, trees) and dynamic items (doors, furniture).
- **Altitude Delta**: Significant Z-axis differences can block LOS.
- **CanFit**: Checks if a mobile's bounding box (typically 1 tile wide, 16 units high) can occupy a space.

```csharp
bool canSee = mobile.CanSee( target );
bool canFit = map.CanFit( x, y, z, 16 );
```

### Geometry Logic

1. **Tile Access**: Logic for retrieving tile data from the map's `TileMatrix`.
2. **Z-Leveling**: Calculating the effective floor height when multiple items are stacked.
3. **Packet Translation**: Converting server-side coordinates into the 8x8 block-based packets sent to the client.

---

## See Also

- [[Map and Facet System]]
- [[Targeting Logic Deep Dive]]
- [[World Generation]]
- [[Packet Handling Network Layer]]