Custom Animation Integration

**Namespace:** Server **Files:** `bodyconv.def`, `mobtypes.txt`, `body.def`

Custom Animation Integration involves adding new sprite sheets or frame sequences to the Ultima Online client and configuring the ServUO server to recognize and display these animations on mobiles or items.

---

### Key Configuration Files

Integration requires modifying specific definition files in the client's data folder (or server-side data overrides):

| File | Purpose |
| :--- | :--- |
| **mobtypes.txt** | Categorizes Body IDs (e.g., HUMAN, ANIMAL, MONSTER, SEA, HELM). |
| **bodyconv.def** | Maps New Body IDs to specific animation file slots (anim2.mul to anim5.mul). |
| **body.def** | Redirects one Body ID to another, often used for hued variants or replacements. |
| **corpse.def** | Ensures the correct corpse animation is used when a custom mobile dies. |

### Integration Workflow

1. **Asset Preparation**: Convert frames (e.g., from `.gif` or `.bmp`) into a compatible format (`.vd` or `.uop`) using tools like UOFiddler or MulPatcher.
2. **Client Injection**: Import the animation into a specific slot in an animation file (e.g., `anim5.mul`).
3. **Mapping**: Update `bodyconv.def` to tell the engine where the animation resides.
   ```text
   # Format: NewID  anim2  anim3  anim4  anim5
   1937 -1 -1 637 -1  # Maps Body 1937 to anim4 slot 637
   ```
4. **Classification**: Add the Body ID to `mobtypes.txt` to ensure correct movement and sound logic.
   ```text
   1937 ANIMAL 0
   ```

### Server-Side Implementation

Once the client supports the animation, use the `Body` property in C# scripts to apply it to a mobile.

```csharp
public class CustomDragon : BaseCreature
{
    public CustomDragon() : base( AIType.AI_Mage, FightMode.Closest, 10, 1, 0.2, 0.4 )
    {
        Body = 1937; // Use the custom Body ID defined in client files
        Name = "a mystical drake";
    }
}
```

### Common Issues

- **Invisible Mobiles**: Usually caused by a missing entry in `mobtypes.txt` or an incorrect mapping in `bodyconv.def`.
- **Hue Stripping**: If an animation is redirected via `body.def`, the original hue might be lost unless specified.
- **Corpse Mismatch**: If `corpse.def` isn't updated, the mobile may transform into a different creature upon death.

---

## See Also

- [[BaseCreature]]
- [[Monster AI]]
- [[Item System]]
- [[Gump System]]