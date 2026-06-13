House Construction Mechanics

**Namespace:** Server.Multis **Files:** `BaseHouse.cs`, `HouseFoundation.cs`, `HousePlacement.cs`

House Construction Mechanics govern the placement, design, and structural integrity of player-owned structures in ServUO. This includes both pre-built "classic" houses and the dynamic Custom Housing System introduced in the Age of Shadows (AOS) expansion.

---

### Foundation and Multi-Tiles

All houses in ServUO are "Multis"—special items that consist of multiple individual tiles (walls, floors, doors) packaged as a single entity.

| Component | Class | Description |
| :--- | :--- | :--- |
| **Foundation** | `HouseFoundation` | The base plot (e.g., 18x18) that defines the building area. |
| **Multi Data** | `MultiComponentList` | The binary definition of where each tile is placed within the house. |
| **Sign** | `HouseSign` | The interaction point for security, renaming, and customization. |

### Placement Logic

The `HousePlacement` class handles the validation rules for putting a house in the world:
- **Terrain Flatness**: The foundation must be placed on relatively flat ground.
- **Obstacle Check**: Cannot overlap with existing statics, mobiles, or other multis.
- **Distance Rules**: Houses typically require a 5-tile gap from other houses and a 1-tile gap from certain terrain features.

```csharp
// Example placement validation
HousePlacementResult result = HousePlacement.Check( from, houseID, location, out house );
if ( result == HousePlacementResult.Valid )
{
    house.MoveToWorld( location, map );
}
```

### Customization System

The Custom Housing System allows players to enter an "Edit Mode" where they can place individual components:
1. **Edit Mode**: The player becomes invisible to others, and the house plot is cleared for the local client.
2. **Synchronization**: As the player builds, the client sends "packets" containing tile IDs and coordinates.
3. **Validation**: The server checks `CouldFit` logic for every wall or floor piece to ensure it doesn't violate height or boundary rules.
4. **Commit**: Once the design is finished, the server updates the `HouseFoundation` state and deducts gold.

### House Security

- **Access Levels**: Owner, Co-Owner, Friend, and Banned.
- **Lockdowns**: Items placed inside a house must be "locked down" to prevent decay and theft.
- **Secure Containers**: Specialized containers with configurable access levels.

---

## See Also

- [[Housing System]]
- [[Map and Facet System]]
- [[Serialization]]
- [[BaseVendor]]