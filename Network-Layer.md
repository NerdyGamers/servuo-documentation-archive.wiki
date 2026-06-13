# Network Layer

**Namespace:** `Server.Network` **File:** `Server/Network/` **Key Classes:** `NetState`, `PacketHandlers`, `Packet`

The Network Layer handles all communication between the ServUO server and connected clients. It manages TCP connections, packet parsing, and response sending.

---

## Overview

ServUO listens on a configurable TCP port (default `2593`). When a client connects:

1. A `NetState` object is created to represent the connection
2. Incoming bytes are buffered and parsed as UO packets
3. Packet handlers dispatch actions based on packet ID
4. Outgoing responses are assembled and sent back

---

## NetState

`NetState` represents a single client connection:

```csharp
// Access the NetState of a mobile
NetState ns = mobile.NetState;

// Check if online
bool online = ns != null && ns.IsAlive;

// Send a packet
ns?.Send(new YourPacket());

// Disconnect
ns?.Dispose();
```

---

## Key NetState Properties

| Property | Description |
|---|---|
| `Mobile` | The associated PlayerMobile |
| `Account` | The associated account |
| `Address` | Client IP address |
| `Version` | UO client version |
| `IsAlive` | Whether the connection is active |
| `Sequence` | Packet sequence counter |

---

## PacketHandlers

`PacketHandlers` registers delegate methods for each incoming packet ID:

```csharp
PacketHandlers.Register(0x73, true, new OnPacketReceive(PingReq));

public static void PingReq(NetState state, PacketReader pvSrc)
{
    state.Send(new PingAck(pvSrc.ReadByte()));
}
```

---

## Sending Packets

Custom outgoing packets inherit from `Packet`:

```csharp
public sealed class MyPacket : Packet
{
    public MyPacket(string message) : base(0xAE)
    {
        EnsureCapacity(50);
        m_Stream.WriteAscii(message);
    }
}

// Send it:
mobile.NetState?.Send(new MyPacket("Hello!"));
```

---

## Compression

Outgoing data is compressed using Huffman encoding before transmission. This is handled automatically by the `NetState` send pipeline.

---

## Encryption

ServUO supports optional client encryption. The encryption mode is negotiated during the login handshake. Most modern UO clients use 2.0 encryption or no encryption (depending on server configuration).

---

## See Also

- [[Account System]]
- [[PlayerMobile]]
- [[Gump System]]
- [[Commands Overview]]