# Serialization

**Namespace:** `Server` **File:** `Server/Serial.cs`, `Server/BinaryFileWriter.cs` **Classes:** `GenericWriter`, `GenericReader`, `BinaryFileWriter`, `BinaryFileReader`

Serialization in ServUO is the process of converting `Item` and `Mobile` objects to binary data for persistence between server restarts. Every custom class that extends `Item` or `Mobile` must implement `Serialize` and `Deserialize`.

---

## Overview

ServUO uses a custom binary serialization format, not .NET's built-in XML or binary serialization. This is faster and produces compact save files. All save data is written to `/Saves/` folder.

---

## Required Methods

Every saveable class must override:

```csharp
public override void Serialize(GenericWriter writer)
{
    base.Serialize(writer);
    writer.Write(0); // version number
    writer.Write(myString);
    writer.Write(myInt);
    writer.Write(myBool);
    writer.Write(myItem);
    writer.Write(myMobile);
}

public override void Deserialize(GenericReader reader)
{
    base.Deserialize(reader);
    int version = reader.ReadInt();
    myString = reader.ReadString();
    myInt = reader.ReadInt();
    myBool = reader.ReadBool();
    myItem = reader.ReadItem() as MyItemType;
    myMobile = reader.ReadMobile() as MyMobileType;
}
```

---

## GenericWriter Methods

| Method | Writes |
|---|---|
| `Write(int)` | 32-bit integer |
| `Write(long)` | 64-bit integer |
| `Write(bool)` | Boolean |
| `Write(string)` | UTF-8 string |
| `Write(double)` | Double-precision float |
| `Write(DateTime)` | DateTime as ticks |
| `Write(TimeSpan)` | TimeSpan as ticks |
| `Write(Item)` | Item reference (by serial) |
| `Write(Mobile)` | Mobile reference (by serial) |
| `Write(Point3D)` | X, Y, Z integers |
| `WriteEncodedInt(int)` | Variable-length encoded int |

---

## Versioning Pattern

Always use a version integer so old saves can still load when new fields are added:

```csharp
public override void Deserialize(GenericReader reader)
{
    base.Deserialize(reader);
    int version = reader.ReadInt();

    switch (version)
    {
        case 1:
            _newField = reader.ReadString();
            goto case 0;
        case 0:
            _existingField = reader.ReadInt();
            break;
    }
}
```

---

## Serial Class

`Serial` is a unique identifier assigned to every `Item` and `Mobile`. Serials persist across server restarts:

```csharp
Serial s = item.Serial;
Item found = World.FindItem(s);
```

---

## See Also

- [[Item System]]
- [[World Generation]]
- [[BaseCreature]]
- [[Timer System]]