# Closers RMI Catalog — Complete Reference

Binary-verified via PE vftable dumps (image_base `0x400000`). All ranges contiguous, no gaps.

## Summary

| Family | Proxy (client→server) | Stub (server→client) | Count | Proxy count | Ranges |
|--------|----------------------|----------------------|-------|-------------|--------|
| PCG | 2001–2890 | 2001–2890 | 890 | 890 | 890 (1 ID = 2 overloads except 1) |
| PCM | 6001–6033 | 6001–6033 | 33 | 33 | 33 (one ID has no override) |
| PCL | 9001–9030 | 9001–9030 | 30 | 30 | 30 |
| CWC2CR | 5001–5096 | 5001–5096 | 96 | 96 | 96 |
| ProudC2S | 64001–64019 | — | 19 | 19 | 19 |
| ProudS2C | — | 63001–63019 | 19 | — | 19 |
| ProudC2C | 65001–65004 | 65001–65004 | 4 | 4 | 4 |
| EmergencyC2S | 701–706 | — | 6 | 6 | 6 |
| EmergencyS2C | — | 751 | 1 | — | 1 |

Stub counts (binary-verified): PCG 893, PCM 37, PCL 34, CWC2CR 100, ProudS2C 23, ProudC2C 8, EmergencyS2C 5.
(Stub count > RMI ID count because of Stub-side self-acks / duplicate handlers.)

## Vftable addresses (game connection, CCWCNetGame)

| Component | Vftable VA | Note |
|-----------|-----------|------|
| PCG Stub | `0x1864A0C` | 890 handlers at idx7+ |
| PCG Proxy | `0x1865A34` | 1780 entries (2 per ID) at idx5+ |
| PCM Stub | `0x1865814` | 33 handlers |
| PCM Proxy | `0x1865914` | 66 entries |
| PCL Stub | `0x187643C` | 30 handlers |
| PCL Proxy | `0x18764D4` | 60 entries |
| CWC2CR Stub | `0x1876F74` | 96 handlers |
| CWC2CR Proxy | `0x1877114` | 192 entries |
| CCWCNetGame A | `0x186761C` | PCM overrides (18) |
| CCWCNetGame B | `0x18676C4` | PCG overrides (519) |
| CCWCNetGame C | `0x18684CC` | (INet/INetClientEvent) |
| CCWCNetLogin A | `0x18765DC` | PCL overrides (12) |
| CCWCNetMessenger A | `0x1876D14` | PCM (0) |
| CCWCNetRelayRoom A | `0x187742C` | CWC2CR overrides (70) |

## Stub handler layout (PCG Stub base `0x820370`, step `0x10`)

`PCG::Stub::sub_820370` at handler index 0 corresponds to RMI `2001`. Handler VA = `0x820370 + (RMI ID − 2001) * 0x10`.

## Override map (binary-verified by vftable diff)

- **PCG (Game)**: 519 / 890 handlers overridden. 519 = the per-RMI `CCWCNetGame::sub_*` functions.
- **PCM (Game)**: 18 / 33 handlers overridden — IDs 6002, 6003, 6005, 6007, 6009, 6011, 6013, 6014, 6016, 6018, 6020, 6022, 6024, 6026, 6028, 6030, 6032, 6033
- **PCM (Messenger)**: 0 / 33 handlers overridden (CCWCNetMessenger only has INetClientEvent methods)
- **PCL (Login)**: 12 / 30 handlers overridden
- **CWC2CR (Relay room)**: 70 / 96 handlers overridden

## Proxy Proxy Send template (per RMI)

```
<RMIProxyMethod>(this, a2, a3, ...)
  sub_15AE120(v);          // zero CMessage descriptor
  sub_15ADC20(v);          // reset/reserve
  sub_863390(v, ID);       // write int16 LE RMI ID
  <writer>(v, args...);    // serialize payload
  Send(this, hostIds, count, reliability, payload=v, rmiIds=off_XXXX[0], rmiId=ID)
```

Send call: `(*(*this + 12))(this, &a2, 1, a3, v, off_XXXX[0], ID)` where (a2, a3) is the
unicast (HostID, SendOptions*) pair, and broadcast overloads take
`(HostID* a2, int a3, SendOptions* a4, ...)`.

## PCG Proxy senders — example signatures

### PCG 2001 (e.g. `sub_F0DE30`) — handler `CCWCNetGame::sub_8307F0`
- Client handler: checks `*(sub_7E91D0() + 80)` GAME_STATE_ID ∈ {7,4,9,8,30,32},
  then calls `sub_7EA3E0`/`sub_7EA2D0`, then logs 10656 via CNKBLLogTraceNum.
- Proxy (client→server): `sub_F0DE30` payload = array of 56-byte structs.

### PCG 2002 (e.g. `sub_EF2660`)
- Proxy payload: 8B + 4 × 4B.

### PCG 2004 (e.g. `sub_F2B100`)
- Proxy payload: float array + map + int64/int32.

### PCG 2008 (e.g. `sub_EF2820`)
- Proxy payload: 1 byte.

### EmergencyC2S 701 (sub_161A8F0 / sub_161AA40)
- Proxy payload: int64 (a4) + int32 (a5) + int32 (a6) + int32 (a7) + UTF-16LE string (a8 — count + N×WCHAR, ≤ 0x100000) + int32 (a9) + int32 (a10) + int32 (a11)
- Fixed wire: 32 bytes + string bytes (4 + 2N bytes)

### EmergencyC2S 702 (sub_161AB90 / sub_161ACB0)
- Proxy payload: 4 × int32 (a4-a7) + int32 (a8)
- Fixed wire: 20 bytes

### EmergencyC2S 703 (sub_161ADD0 / sub_161AF10)
- Proxy payload: 6 × int64 (a4-a9, each pair (a4[1], a4))
- Fixed wire: 48 bytes

### EmergencyC2S 704 (sub_161B060 / sub_161B180)
- Proxy payload: int32 (a5) + int32 (a6) + u8 (a7) + int16 (a8)
- Fixed wire: 11 bytes

### EmergencyC2S 705 (sub_161B2A0 / sub_161B3A0)
- Proxy payload: int32 (a5) + int64 (a6) + UTF-16LE string (a7)
- Fixed wire: 12 bytes + string bytes (4 + 2N bytes)

### EmergencyC2S 706 (sub_161B4A0 / sub_161B590)
- Proxy payload: int32 (a5) + int32 (a6)
- Fixed wire: 8 bytes

## Wire framing

```
[2B int16 RMI ID] [payload bytes]   // inside CMessage
```

The CMessage is then sent as raw bytes via `WSASendTo` (TCP). No magic/outer header is prepended. The HLA/TCP layer dispatches to a UDP fragmentation path when payload > 50 bytes AND a UDP defrag board is attached to the CNetClientImpl (see Appendix N in SERVER_SPEC.md).
See `PACKET_ARCHITECTURE.md § 2.4–2.5` for the SendOptions struct and the priority check.

## Server-side dispatch (what the Server must implement)

The Server receives client RMIs through the **Stub** path (the reverse of the client's Proxy sends).

| Server | Method | Notes |
|--------|--------|-------|
| PCG 2001–2890 | 890 RMIs | payload = CMessage (ID + payload) |
| PCM 6001–6033 | 33 RMIs | messenger |
| PCL 9001–9030 | 30 RMIs | login |
| CWC2CR 5001–5096 | 96 RMIs | relay room |
| ProudC2S 64001–64019 | 19 RMIs | ProudNet internal handshake |
| ProudC2C 65001–65004 | 4 RMIs | P2P |
| EmergencyC2S 701–706 | 6 RMIs | crash/error reporting |

The server also **sends** (via the equivalent Stub-side RPCs) to clients: PCG 2001–2890 (890),
PCM 6001–6033 (33), PCL 9001–9030 (30), CWC2CR 5001–5096 (96), ProudS2C 63001–63019 (19),
ProudC2C 65001–65004 (4), EmergencyS2C 751 (1).
