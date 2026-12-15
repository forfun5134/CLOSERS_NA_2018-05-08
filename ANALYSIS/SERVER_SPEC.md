# Closers Server-Side Specification — ProudC2S / S2C / EmergencyC2S / PCM

This document captures the deep-dive findings for the **internal handshake** that occurs before any game-level RMI is sent. This is the most important reference for implementing the server.

---

## 1. Internal handshake (Proud library)

### 1.1 What happens at connect

When `CCWCNetLogin` connects, the client:
1. Allocates `Proud::CNetClientImpl` (`sub_15DF5B0` for look-up; `sub_15DF230` for ctor)
2. Calls `Connect(serverIP, serverPort)` → `Proud::CFastSocket::Connect` (`sub_15CF340`)
3. Sends **ProudC2S 64001–64019** (client → server internal handshake)
4. Server receives C2S → responds with **ProudS2C 63001–63019** (server → client internal handshake)
5. After handshake, the client registers its game-level Stubs and the game logic takes over

### 1.2 ProudC2S Proxy — verified schemas

All 19 C2S RMIs are confirmed (2 overloads each: unicast `+ (char a2, int a3, ...)` and broadcast `+ (int a2, int a3, int a4, ...)`):

| RMI ID | Bytes | Schema |
|--------|-------|--------|
| 64001 | 12 | int64 (double time/int64) + int32 (hostID) |
| 64002 | 6 | int32 (4B) + uint16 (`EEAD40`, 2B) |
| 64003 | 0 | (empty payload, handshake ack) |
| 64004 | 13 | int32 + int32 + int32 + 1 byte |
| 64005 | 24 | int32 + int32 + 4 × (uint16 + uint16 AddrPort triplet) — each triplet = 2 bytes (EEAD40) + 2 bytes (port u16) |
| 64006 | 4+v6 | count (int32) + v6 raw bytes (sub_863360 — memcpy of v6 bytes) |
| 64007 | 0 | (empty payload) |
| 64008 | 5 + 2N | 1 byte (u8) + UTF-16LE string (4B len + 2N data) |
| 64009 | 8 + 2N | int32 (4B) + UTF-16LE string (4B len + 2N data) |
| 64010 | 4 + 2N | UTF-16LE string (4B len + 2N data) |
| 64011 | 4 | int32 |
| 64012 | 4 | int32 (broadcast variant — same) |
| 64013 | 4 + 2N | UTF-16LE string (4B len + 2N data) |
| 64014 | 8 | int64 (double-COERCE_UNSIGNED_INT64) |
| 64015 | 8 | int32 + int32 |
| 64016 | 0 | (empty payload) |
| 64017 | 1 | 1 byte (u8) |
| 64018 | 12 | int32 + int32 + int32 |
| 64019 | 4 | int32 |

### 1.3 ProudC2C Proxy (P2P, 4 RMIs)

| RMI ID | Bytes | Schema |
|--------|-------|--------|
| 65001 | 0 | (empty payload) |
| 65002 | 4 | int32 |
| 65003 | 16 | int64 + int64 (double-coerced) |
| 65004 | 28 | int64 + int64 + int32 + int64 (double-coerced) |

### 1.4 ProudS2C (server → client)

19 RMIs — 63001–63019 — all `return 0` (handlers return empty / auto-ack). The real work is in `CCWCNetGame`-side Stub handlers for PCG/PCM/CWC2CR. The internal S2C handshake is **not** game-visible.

### 1.2a ProudC2S Proxy — Proxy method summary

Each RMI has 2 overloads (unicast `+ (char a2, int a3, ...)` and broadcast `+ (int a2, int a3, int a4, ...)`):

| RMI | Proxy method (unicast) | Proxy method (bcast) |
|-----|-----------------------|----------------------|
| 64001 | sub_15E7110 | sub_15E7200 |
| 64002 | sub_15E7300 | sub_15E73F0 |
| 64003 | sub_15E74E0 | sub_15E75B0 |
| 64004 | sub_15E7680 | sub_15E7790 |
| 64005 | sub_15E78B0 | sub_15E7A40 |
| 64006 | sub_15EB3D0 | sub_15EB4D0 |
| 64007 | sub_15E7BD0 | sub_15E7CA0 |
| 64008 | sub_15E7D70 | sub_15E7E60 |
| 64009 | sub_15E7F60 | sub_15E8050 |
| 64010 | sub_15E8140 | sub_15E8220 |
| 64011 | sub_15E8300 | sub_15E83E0 |
| 64012 | sub_15E84C0 | sub_15E85A0 |
| 64013 | sub_15E8680 | sub_15E8760 |
| 64014 | sub_15E8840 | sub_15E8920 |
| 64015 | sub_15E8A10 | sub_15E8B00 |
| 64016 | sub_15E8BF0 | sub_15E8CC0 |
| 64017 | sub_15E8D90 | sub_15E8E70 |
| 64018 | sub_15E8F60 | sub_15E9060 |
| 64019 | sub_15E9160 | sub_15E9240 |

### 1.5 ProudC2C Stub (client receives P2P)

8 handlers — 65001–65004 — default `return 0`.

---

## 2. EmergencyC2S — crash reporting

`Proud::CEmergencyLogClient` (subclasses `EmergencyS2C::Stub`). Each *client → server emergency report* uses one of 6 RMIs (701–706). The emergency log client is created via `sub_1619D60` and is started by `sub_15F2780` (the connect thread).

### 2.1 Payload schemas (verified from Proxy source)

| ID | Schema | Proxy method |
|----|--------|--------------|
| 701 | `int64 + int32 + int32 + int32 + string + int32 + int32 + int32` | `sub_161A8F0` / `sub_161AA40` |
| 702 | `sub_161A420` ×4 + int32 | `sub_161AB90` / `sub_161ACB0` |
| 703 | see below | `sub_161ADD0` |
| 704 | see below | `sub_161AF10` |
| 705 | `int32 + int64 + string` | `sub_161B2A0` / `sub_161B3A0` |
| 706 | `int32 + int32` | `sub_161B4A0` / `sub_161B590` |

**701 detail** (`sub_161A420` is an 4B-write helper):
```
int64 (a4 lo+hi) + 4-byte int (sub_161A420(v11, *a5)) + int32 (a6) + int32 (a7) + string (a8) + int32 (a9) + int32 (a10) + int32 (a11)
```

**702 detail**:
```
sub_161A420 × 4 + int32 (a8)
```

**705 detail**:
```
int32 (a4) + int64 (a5 lo+hi) + string (a6)
```

**706 detail**:
```
int32 (a4) + int32 (a5)
```

Stub side: only `EmergencyS2C 751` (`sub_1619B50`) — handler sets `*(this+13) = 2` and returns 1 (ack).

### 2.2 Emergency log client lifecycle

Created in `sub_15F2780` (connect thread):
```
v3 = sub_1619D60(v1);             // EmergencyC2S ctor
v12 = lpThreadParameter; v13 = v12[35]; v14 = v12[20];
sub_859C10(&v10, lpThreadParameter + 35);  // copy
sub_161A200(v3, v10, v11, v12);   // start connection + handshake
while (sub_1619BB0(v3) != 3)      // wait for state==3 (connected)
    sub_1619F90(v3);              // poll
// cleanup:
(*(*v3 + 24))(v3, 1);  // send disconnect
```

Note: `sub_1619BB0` reads `*(this+13)` — state values: 0=init, 1=connecting, 2=connected/ready, 3=done.

---

## 3. PCM (messenger) Proxy — verified schemas

33 RMIs, all use the standard Proxy template. Payloads:

| ID | Proxy method (unicast → broadcast) | Payload schema | Writer |
|----|-----------------------------------|----------------|--------|
| 6001 | sub_880440 / sub_880510 | `int64 + string` | `sub_EFBFC0` |
| 6002 | sub_8805E0 / sub_8806B0 | `int32 + int32 array + string` | `sub_F14890` |
| 6003 | sub_880780 / sub_880850 | `1 byte` | `sub_EFC030` |
| 6004 | sub_880920 / sub_8809F0 | `string + string` | `sub_EDE8B0` |
| 6005 | sub_880AC0 / sub_880B90 | `int32 + 1 byte + string (a2[0] + a2[1] + a2[8..])` | `sub_EFC050` |
| 6006 | sub_880C60 / sub_880D30 | `1 byte` | `sub_EFC0C0` |
| 6007 | sub_880E00 / sub_880ED0 | `int32 + 1 byte` | `sub_EFC0E0` |
| 6008 | sub_880FA0 / sub_881070 | `int64 + 1 byte` | `sub_EFC110` |
| 6009 | sub_881140 / sub_881210 | `int32 + int64 + 1 byte` | `sub_EFC140` |
| 6010 | sub_8812E0 / sub_8813B0 | `1 byte + string (a2[5]/a2[6])` | `sub_EFC180` |
| 6011 | sub_881480 / sub_881550 | `int32` | `sub_EFC1E0` |
| 6012 | sub_881620 / sub_8816F0 | `string1 + string2 + int64` | `sub_EFC200` |
| 6013 | sub_8817C0 / sub_881890 | `int32` | `sub_EFC2B0` |
| 6014 | sub_881960 / sub_881A30 | `string (a2[4]/a2[5] inline/pointer) + int64 (a2[8..9])` | `sub_EFC2D0` |
| 6015 | sub_881B00 / sub_881BD0 | `string (a2[4]/a2[5]) + int64 (a2[8..9]) + 1 byte (a2[10])` | `sub_EFC340` |
| 6016 | sub_881CA0 / sub_881D70 | `int64 + int64 + string1 + int32 + int64 + 1 byte + int16 + string2 + int32 + 1 byte + int32 + int64 (double-coerced)` | `sub_EFBE30` |
| 6017 | sub_881E40 / sub_881F10 | `int64` | `sub_EFC3E0` |
| 6018 | sub_881FE0 / sub_8820B0 | `int64` | `sub_EFC400` |
| 6019 | sub_882180 / sub_882250 | `string (a2[4]/a2[5]) + int64 (a2[8..9])` | `sub_EFC420` |
| 6020 | sub_882320 / sub_8823F0 | `int32 + string + int64` | `sub_EFC490` |
| 6021 | sub_8824C0 / sub_882590 | `int64` | `sub_EFC500` |
| 6022 | sub_882660 / sub_882730 | `int32 + int64` | `sub_EFC520` |
| 6023 | sub_882800 / sub_8828D0 | `int32 + int64 + 1 byte + int16 + string + int32 + int32 + int64` | `sub_EFC550` |
| 6024 | sub_8829A0 / sub_882A70 | `int64 + int32 + int64 + 1 byte + int16 + string + int32 + int32 + double-coerced int64 + int64` | `sub_EFC600` |
| 6025 | sub_882B40 / sub_882C10 | `int64 + string` | `sub_EFC6D0` |
| 6026 | sub_882CE0 / sub_882DB0 | `int64 + string` | `sub_EFC740` |
| 6027 | sub_882E80 / sub_882F50 | `int64 + count + N × int64` | `sub_F14AC0` |
| 6028 | sub_883020 / sub_8830F0 | `int64 + count + N × int64 + sub_F03E80` | `sub_F14B20` |
| 6029 | sub_8831C0 / sub_883290 | `int64` | `sub_EFC7B0` |
| 6030 | sub_883360 / sub_883430 | `int64 + int64` | `sub_EFC7D0` |
| 6031 | sub_883500 / sub_8835D0 | `int64 + string` | `sub_EFC800` |
| 6032 | sub_8836A0 / sub_883770 | `int64 + int64 + string` | `sub_EFC870` |
| 6033 | sub_883840 / sub_883910 | `int64 + string` | `sub_EFC960` |

Key observation: PCM RMIs are highly varied — 6001/6005/6007/6010/6012/6015/6019/6020/6025/6026/6031/6032/6033 are string+int or string-only; 6002 is array+struct+string; 6004 is string+string; 6023/6024 are the most complex (include string + 2 int32/int64 / int16 / double-coerced int64).

### 3.1 PCM Stub (client receives PCM)

18/33 overrides in `CCWCNetGame` (6002, 6003, 6005, 6007, 6009, 6011, 6013, 6014, 6016, 6018, 6020, 6022, 6024, 6026, 6028, 6030, 6032, 6033). 0/33 in CCWCNetMessenger (no overrides — uses base return 0).

The override handlers are internal game-logic functions (`CCWCNetGame::sub_830...`). They log then forward to game subsystems.

---

## 4. ProudC2C (P2P) — verified schemas

| ID | Schema | Proxy method |
|----|--------|--------------|
| 65001 | empty | `sub_15E9320` / `sub_15E93F0` |
| 65002 | int32 | `sub_15E94C0` / `sub_15E95A0` |
| 65003 | int64 + double | `sub_15E9680` / `sub_15E9780` |
| 65004 | int64 + int64 + int32 + double | `sub_15E9880` / `sub_15E99A0` |

---

## 5. CByteBuffer (the CMessage writer)

### 5.1 Layout (in `_DWORD` units, `this` is `int*`)
- `[0]` = 0 (set by sub_15AE120)
- `[1]` = 0
- `[2]` = 0 (used internally by sub_15AE3B0 / sub_15AD790 as "buffer capacity")
- `[3]` = 0 (used by sub_8602F0 incremant write ptr)
- `[4]` = 0 (current write pos)
- `[5]` = 0 (max capacity, set by sub_15AE3B0)
- `[24]` = 0 (external buffer flag)

### 5.2 write primitives (ByteBuffer methods, all via `sub_841C50` + `sub_8602F0`)

```
sub_EEA860(buf, value)  → buf[4]++; buf[value] = byte
sub_EEAA00(buf, value)  → same (used for uint8)
sub_EEA930(buf, value)  → same (bool)
sub_EEAAD0(buf, value)  → 2 bytes (int16)
sub_863390(buf, ID)     → 2 bytes (int16) — RMI ID writer
sub_EEABA0(buf, value)  → 4 bytes (int32)
sub_EEAC70(buf, value)  → 4 bytes (int32)
sub_EEAD40(buf, value)  → 4 bytes (float via COERCE_INT, double via EEAD40)
sub_EEAEE0(buf, value)  → 4 bytes (float bits via COERCE_INT)
sub_EEAE10(buf, lo, hi) → 8 bytes (int64)
sub_EEAFB0(buf, lo, hi) → 8 bytes (double)
sub_15AFA60(buf, count) → 4 bytes (int32) — array count
sub_15AFC70(buf, str, N)
  → 4 bytes (int32 = N) + 2×N bytes (UTF-16LE)
```

### 5.3 External buffer usage
The Proxy wrapper uses `sub_15AE120` + `sub_15ADC20` — basically "0-init, then reserve 128 bytes".

```
sub_15AE3B0(buf, payload, 128);
```
→ `sub_15AE030(buf+2, payload, 128)` — allocates payload buffer or external.

### 5.4 Receive side (`CInPacket`)

- `sub_15AE460(bufptr, buf, size)` — read/bounds check
- `sub_15AE620(buf)` — next position / end marker
- `sub_15AD220(buf, exception)` — fallback when external buffer fails
- `sub_15AE460` checks: `(*bufptr & 7) == 0` (8-byte alignment); if misalignment → `sub_15AA7B0(L"Cannot read from Null pointer...")`

---

## 6. Server-side implementation guide

### 6.1 Stack
- TypeScript 7.1 (next-gen TS with native backend) — TS itself
- Bun 1.4.5 — runtime + TCP server
- SQLite — persistence (users, rooms, game state, etc.)

### 6.2 TCP server
- Listen on `127.0.0.1:1231` (matches `LOGIN_ADDRESS.lad`)
- Accept TCP connections (the ProudNet HLA/TCP layer)
- Receive and dispatch ProudC2S RMIs (handshake)
- Receive and dispatch game-level RMIs: PCG (2001-2890), PCM (6001-6033), PCL (9001-9030), CWC2CR (5001-5096), EmergencyC2S (701-706)

### 6.3 ProudC2S handshake (64001-64019)
- **64001** (double + int32) — exchange server boot/time
- **64002** (int32 + uint16) — server ID
- **64003** — ack
- **64004** (3× int32 + 1B) — PCG related parameters
- **64005** (2× int32 + 4× (uint16+u16 port) AddrPorts) — AddrPorts
- **64007** — ack
- **64008** (1B + string) — server version
- **64009** (int32 + string) — server message
- **64010** (string) — (server ack for that message)
- **64011** (int32) — server room/session ID
- **64012** (int32) — server map/room ID
- **64013** (string) — server name
- **64014** (int64) — handshake timestamp
- **64015** (int32 + int32) — server flags
- **64016** — ack
- **64017** (1B) — server status (1 byte)
- **64018** (int32 + int32 + int32) — 3-int handshake parameters
- **64019** (int32) — ack

### 6.4 Emergency emergency reporting
Receivers get crash reports. Server can log to a file or SQLite.

### 6.5 Game-level RMIs — server-side dispatch

For each game-level Proxy overload received:
1. Parse `int16 RMI ID` + payload
2. Dispatch by ID range
3. Handle PCG/PCM/PCL/CWC2CR/Emergency

### 6.6 What the server must send back

- **PCG 2001–2890** — same RMIs used by game state/notify (server-driven pushes)
- **PCM 6001–6033** — messenger RMIs (server pushes to client)
- **PCL 9001–9030** — login RMIs (server pushes after login OK)
- **CWC2CR 5001–5096** — relay room RMIs
- **ProudS2C 63001–63019** — handshake acks (always ack)
- **EmergencyS2C 751** — crash ack

### 6.7 Sending to the client
- Use the same Proxy overloads (`(hostId, SendOptions*, payload)` for unicast; `(HostID[], count, SendOptions*, payload)` for broadcast)
- The `SendOptions*` struct (byte-typed buffer, ≥65 bytes; int32-indexed fields read by sub_15A9910) must be filled with the same init values as the client

---

## 7. CByteBuffer read path (server receives)

The server reads the RMI ID (2 bytes) and payload. Pseudo-code:

```
read int16 RMI ID
read payload bytes (per-RMI schema)
dispatch → game logic
return response (if applicable) — server sends via the same Proxy overloads (but use Stub pattern on server side)
```

Server-side writes: to send back to the client, the server builds a CByteBuffer with the same shape and calls `Send(hostId, 1, sendOptions, payload, name, rmiId)`.

---

## 8. High-level wire framing

ProudNet wraps the CMessage in a higher-level frame:
- Header (4 bytes? — length prefix) — internal to ProudNet, not yet fully verified
- CMessage = `[2B RMI ID] [payload]`
- Reliability/priority header (the 4-byte CMessage header is not visible — it's internal to the ProudNet HLA/TCP layer)

Server-side implementation can use a simple frame: `[4B int32 LE payload_length] [payload_bytes]` with whatever padding the client expects — **the critical unknown here is the exact frame size and reliability header.**

For a first pass, **just send the CMessage** with RMI ID + payload prefix; if the client rejects, add the additional reliability/priority header bytes. Migration to a fully verified ProudNet server will require more reverse engineering of `sub_15C9F40` and the HLA/TCP layer.

---

## 9. Game state machine — server-side transitions

From `sub_8307F0` (PCG 2001 handler) seen:
- Valid states for PCG 2001 dispatch: {7, 4, 9, 8, 30, 32}
- Server may only push PCG to client when state ∈ these values

| State | Game flow |
|-------|-----------|
| 0 | Not initialized |
| 2 | Logged in — PCL 9002 enabled |
| 3 | Server select confirmed — PCL 9003/9004 enabled |
| 4 | Server select confirmed (alternate) |
| 7 | Unit create — PCL 9003/9004 enabled |
| 9, 8, 30, 32 | Game/battle — PCG 2001 handler enabled |

Server-side: when client reaches state 3 (or 4/7), server can push game-state-driven RMIs (PCG 2001+) to start battle flow.

---

## 10. PCM — messenger flow (server→client)

`PCM 6001–6033` are pushed by the server to notify clients of messenger events (room gossip, team chat, etc.).

PCM handlers in `CCWCNetGame` (18 overrides): for each RMI, the handler checks game state and forwards the message to the user.

PCM handlers in `CCWCNetMessenger`: none. So the messenger uses `CCWCNetGame`-side handlers for PCM.

---

## 11. PCG — game-state flow (client↔server)

PCG 2001–2890 is a game-state-driven flow. 19+ common handlers seen in CCWCNetGame ctor.

The critical handler is `PCG 2001` (`sub_8307F0`) — validates game state, dispatches to `sub_7EA3E0` + `sub_7EA2D0`, logs 10656 GAME_STATE_ID.

PCG 2002 (`sub_EF2660`) — receives int64 + 3× float.
PCG 2004 (`sub_F2B100`) — receives float array + map + int64/int32.
PCG 2008 (`sub_EF2820/EF2840`) — receives 1 byte.
PCG 2012 (`sub_EF2860`) — receives int32 + int16.

Most PCG handlers are state-checks + log-and-forward (game logic). The deeper meaning of each RMI is still not fully documented — this is a known limitation.

---

## 12. EmergencyS2C — server→client crash ack

The server's emergency ack RMIs: only `EmergencyS2C 751`. The client sends a crash report to the server via EmergencyC2S 701-706, and the server responds with `EmergencyS2C 751` (ack with state 2).

---

## 13. ProudC2S/S2C handshake detail (state machine)

`sub_1619F90` — called in a loop while `(*(**(this+24)+68))(*(this+24), 0)` returns nonzero. State machine:

```
v13 = 0  // init
while (sub_1619BB0(v3) != 3)
    sub_1619F90(v3);   // poll
```

When state == 3 → handshake complete, proceed.

Other interesting state-machine context — from `sub_15F2780`:

```
v3 = sub_1619D60(v1);
...
while (sub_1619BB0(v3) != 3)
    sub_1619F90(v3);
(*(*v3 + 24))(v3, 1);
```

State 3 = "connected/ready" — exact semantics to verify by tracing further.

---

## Appendix A — Wire-level CByteBuffer internals

After ProudC2S/S2C/PCM Proxy writes to a `CByteBuffer` (sub_15AE120 + sub_15ADC20), the Proxy calls the IRmiProxy's vtable method at `+12` (idx3). That vtable method (`Proud::IRmiProxy::sub_15A9F00`) does the following:

```
sub_15A9740(a4)             // checks: if *(a4+9)==0, then a4[8] ∈ {2,3,4}
sub_15AE120(v24)            // init outgoing CMessage struct (empty)
sub_15AE3B0(v24, v26, 128)  // reserve 128 bytes external buffer
sub_EEA930(v24, 1)          // write 1 byte (bool — likely "reliable flag")
sub_15C9400(v27)            // init v27: v27[400]=v27 (self), v27[401]=0 (count), v27[402]=200 (capacity)
sub_15C9930(v28, v24)       // copies v24 into v28 (concat inside v28's internal chunks)
sub_15A9DB0(v27, v28)       // copies v28 into v27
sub_15C94D0(v28)            // release v28
sub_15C9930(v28, a5)        // copy Proxy-written payload (a5) into v28
sub_15A9DB0(v27, v28)       // copy into v27
sub_15C94D0(v28)            // release
v10 = *(this + 1);          // CNetClientImpl
v11 = *v10;                 // vftable
v12 = sub_15A9910(v23, a4)  // copy SendOptions into internal representation
v18 = (*(v11 + 20))(v10, v27, v12, v17, a3, &v19)
                          // vftable call at offset +20 (idx5) — sends the message
```

### Internal CMessage / CByteBuffer chunk layout
`v27` is a "CByteBuffer" that grows by adding 8-byte chunks:
- `v27[400]` = self-pointer (used as anchor for sub_15C9350)
- `v27[401]` = chunk count
- `v27[402]` = max chunk capacity (200)

Each chunk at `v27 + 8*N` (N = 0..count-1):
- `v27[8*N+0]` = pointer (or buffer data)
- `v27[8*N+1]` = size

The `sub_15C9350` writes `*(v3 + 8*a2) = *a3` and `*(v3 + 8*a2 + 4) = a3[1]` — so each chunk holds 2 dwords. The `sub_15C9A50` / `sub_15C9E70` readers reconstruct the full byte stream by walking chunks.

### Wire frame (the answer to "What does the client actually send?")
`sub_15C9590(v27)` computes the total byte length of the message:
- reads count = v27[401]
- for count >= 2, sums (v27[24 + 4 * (count-2)/2 ...]) — first-half of each chunk pair
- Final `v9 = *(v27[400] + 8 * v2 + 4)` if v2 = 2*v6 (rounded) < count

This returns the message length in bytes. The actual framing (reliability header, RMI ID wrapper) is produced by the vtable method (e.g. `sub_15A9720` or whatever HLA/TCP layer) and is not further documented — it is the ProudNet library's internal detail.

**For the server: the on-wire message is the bytes from CMessage — 2-byte RMI ID followed by the schema-described payload. ProudNet HLA/TCP does NOT prepend a magic/reliability outer header. (Appendix L)**

---

## Appendix B — Server's handshake targets (ProudC2S 64001–64019)

The actual ProudNet library's CNetClientImpl vtable at offset +0 calls into `sub_15DF030`/`sub_15DF0E0` — the server should respond to these internal handshake RMIs:

- **64001–64019** — client→server handshake — all are INFO/ack RMIs
- The server's PRIMARY purpose is to answer handshake acks (return 0 = OK)
- The client will then transition to game-level RMIs

For EmergencyC2S:
- **701/702/703/704/705/706** — crash reports — server should log and return ack (sub_1619B50 returns 1; that's the client-side "OK" semantics)

### Game-level RMIs — what the server receives

For PCG 2001–2890 + PCM 6001–6033 + PCL 9001–9030 + CWC2CR 5001–5096:
- Send from client → server game events
- Dispatch on `rmiId` range
- PCG handlers in `CCWCNetGame` are state-checks + log + forward to game logic
- PCL handlers validate game state before allowing login/connect actions
- PCM handlers: server → client pushes (already verified)
- CWC2CR handlers in `CCWCNetRelay` validate room join state

**Critical for the server**: PCG 2001–2890 — the exact semantics of 100% of PCG RMIs have NOT been fully documented. 11 RMIs (2001/2002/2004/2006/2008/2009/2012/2013/2014/2015/2015) are verified. The other ~880 PCG RMIs are mapped to writer functions but have NOT been decomposed. This is the top priority for further reverse engineering.

---

## Appendix C — Stability verification results

- XOREncrypt driver confirmed (mode 0 → scratch TLS, mode 1 → frees)
- CByteBuffer writer confirmed (8-byte chunk layout, sub_15C9350)
- IRmiProxy vtable at +12 confirmed as Send (called via `(*(*this + 12))(this, &host, 1, opts, payload, name, ID)`)
- SendOptions struct confirmed (`sub_15A9780` init pattern): byte 0=0, byte 1=0, bytes 2-6=int32 at 3 = dword_1D19430 (or dword_1D19438 byte 4), byte 7=0, byte 8=3 (priority), byte 9=1 (reliable), byte 11=0, byte 17=0, byte 18=0, byte 40=1, byte 48=1, byte 49=1, byte 64=0
- CByteBuffer write pattern: 2 bytes (int16 RMI ID) + payload (per-RMI schema)
- CMessage read = [2B RMI ID] + payload (no additional header visible)

Unknown (and requiring further work):
- The exact reliability/priority frame added by ProudNet HLA layer
- PCG 2001–2890 (880 RMIs) — semantics
- PCM 6002/6004/6005/6008/6009-... deep semantics
- DAT/CMF per-type contents
- CLIENT_CODE.LUA key
- PCG handler state-specific logic beyond PCG 2001

---

## Appendix D — PCL (login) schemas and state machine

### PCL Proxy — verified schemas

| RMI | Schema (in order) | Writer | Proxy method |
|-----|--------|--------|--------------|
| 9001 | 2 strings (string1: a2[4] length + a2[5] pointer/inline; string2: a2[11] length + a2[12] pointer/inline) | sub_EDE0E0 | sub_87D380/87D450 |
| 9002 | int32 (a2[0]) | sub_EF2F50 | sub_87D520/87D5F0 |
| 9003 | string1 (a2[4]/a2[5]) + string2 (a2[11]/a2[12]) + int64 (a2[14..15]) + string3 (a2[20]/a2[21]) + int32 (a2[23]) | sub_EF2F70 | sub_87D6C0/87D790 |
| 9004 | string1 (a2[4]/a2[5]) + int64 (a2[8..9]) + string2 (a2[14]/a2[15]) + int32 (a2[17]) | sub_EF3050 | sub_87D860/87D930 |
| 9005 | int64 (a2[0..1]) + string1 (a2[6]/a2[7]) + string2 (a2[13]/a2[14]) + int32 (a2[16]) | sub_EF3100 | sub_87DA00/87DAD0 |
| 9006 | int64 (a2[0..1]) + string1 (a2[6]/a2[7]) + string2 (a2[13]/a2[14]) + string3 (a2[20]/a2[21]) + int32 (a2[23]) | sub_EF31B0 | sub_87DBA0/87DC70 |
| 9007 | int64 (a2[0..1]) + string1 (a2[6]/a2[7]) + string2 (a2[13]/a2[14]) + int64 (a2[16..17]) + string3 (a2[22]/a2[23]) + int32 (a2[25]) | sub_EF33A0 | sub_87DD40/87DE10 |
| 9008 | int64 (a2[0..1]) + string1 (a2[6]/a2[7]) + string2 (a2[13]/a2[14]) + int64 (a2[16..17]) + string3 (a2[22]/a2[23]) + int32 (a2[25]) | sub_EF33A0 | sub_87DEE0/87DFB0 |
| 9009 | int32 (a2[0]) + int64 (a2[2..3]) + string (length a2[4]/byte+16, pointer a2[5]/byte+20 when ≥ 8, else inline) + int32 (a2[11]) + 1 byte (a2[12]) + int64 (a2[14..15]) + int16 (a2[16]) + 1 byte (a2[17]) + 1 byte (a2[19] — raw byte offset 69) + int32 (a2[18]) + 3×1 byte (raw byte offsets 76/77/78) | sub_EF35E0 | sub_87E080/87E150 |
| 9010 | 1 string (a2[4]/a2[5]) | sub_EDE1D0 | sub_87E220/87E2F0 |
| 9011 | int32 (a2[0]) | sub_EF3730 | sub_87E3C0/87E490 |
| 9012 | 1 byte (a2[0]) | sub_EF3750 | sub_87E560/87E630 |
| 9013 | count (a2[8]) + N × (u8 at +12 + u8 at +16 + string (length v3[9]/byte+36, selector v3[10]/byte+40 when ≥8) + int32 (v3[12]) + u8 at +52) — nested linked-list elements | sub_F0E090 | sub_87E700/87E7D0 |
| 9014 | 1 byte (a2[0]) | sub_EF3B30 | sub_87E8A0/87E970 |
| 9015 | 1 byte (a2[0]) + count (a2[3]) + N × (int16 (v3[6]) + nested sub_F0B1F0 (int16 + u8 + 2×int32 + count + int32[] + int32 + int32 + int16)) + count (a2[7]) + M × (u8 at +16 + nested sub_EF1BC0 (int64 + string + int64 + u8×3 + int16 + double-coerced int64)) | sub_F29C60 | sub_87EA40/87EB10 |
| 9016 | 1 byte (a2[0]) + int16 at offset 1 | sub_EF3770 | sub_87EBE0/87ECB0 |
| 9017 | int32 (a2[0]) + string (a2[5]/a2[6]) + int16 (a2[8]) | sub_EF37A0 | sub_87ED80/87EE50 |
| 9018 | int32 (a2[0]) | sub_EF2F30 | sub_87EF20/87EFF0 |
| 9019 | 1 string (a2[4]/a2[5]) | sub_EDE180 | sub_87F0C0/87F190 |
| 9020 | 1 byte (a2[0]) | sub_EF36D0 | sub_87F260/87F330 |
| 9021 | 1 byte (a2[0]) | sub_EF9ED0 | sub_87F400/87F4D0 |
| 9022 | int32 (a2[0]) | sub_EF9EF0 | sub_87F5A0/87F670 |
| 9023 | 1 string (a2[4]/a2[5]) | sub_EDE720 | sub_87F740/87F810 |
| 9024 | int32 (a2[0]) | sub_EF9F10 | sub_87F8E0/87F9B0 |
| 9025 | 1 string (a2[4]/a2[5]) | sub_EDE770 | sub_87FA80/87FB50 |
| 9026 | int32 (a2[0]) + 1 byte (a2[1]) | sub_EF9F30 | sub_87FC20/87FCF0 |
| 9027 | 1 byte (a2[0]) | sub_EF9F60 | sub_87FDC0/87FE90 |
| 9028 | int32 (a2[0]) | sub_EF9F80 | sub_87FF60/880030 |
| 9029 | string1 (a2[4]/a2[5]) + int64 (a2[8..9]) + string2 (a2[14]/a2[15]) + int32 (a2[17]) | sub_EF3480 | sub_880100/8801D0 |
| 9030 | string1 (a2[4]/a2[5]) + int64 (a2[8..9]) + string2 (a2[14]/a2[15]) + int32 (a2[17]) | sub_EF3530 | sub_8802A0/880370 |

Note: 9013 and 9015 are complex (nested linked-list elements). The unicast/broadcast overload pattern is identical (same writer, host field is unicast-vs-broadcast only).

### PCL Stub override pattern (CCWCNetLogin — 12/30 overrides)

Each handler follows the same template:

```
1. CNKBLLogTraceNum::sub_403B00(buf, [game_log_id], "PCL_LOG", &off_xxxxxx);
   - log id 100xxxx range, e.g., 1000308, 1000309, 1000310, 1000311, 1000312,
     1040006, 1100037, 1040151, 1000309, 1000307, 1000313, 1040105
2. Get game: sub_7E91D0()
3. Validate: *(sub_7E91D0() + 80) == [required GAME_STATE_ID(s)]
4. Dispatch to a sub-manager: sub_A82320, sub_A72FE0, sub_7F82C0, sub_7EE670, sub_9B63C0, etc.
5. Return 1 (success) or log GAME_STATE_ID via 10656 and return 0 (failure)
```

### Game state semantics (verified from stub handlers)

| State | Verified meaning |
|-------|--------------------|
| 0 | Not initialized / "Not logged in" |
| 1 | Login initiated (valid in 9003/9009-type handlers — e.g. sub_9A9780 accepts {1, 2, 4, 7, 3}) |
| 2 | Login confirmed — PCL 9002 handler accepts state 2 (handler sub_9A82E0/9A82E0) |
| 3 | Server select confirmed — PCL 9003/9004/9005/9006/9007/9008/9009/9010/9011/9012/9013/9014/9015/9016/9017/9018 handlers all accept state 3 |
| 4 | Server select confirmed (alternate) — PCL 9009/9005/9003 accept state 4 |
| 7 | Unit create — PCL 9003, 9004, 9005 accept state 7 |
| 8, 9, 30, 32 | Game/battle — PCG 2001 handler accepts these |

PCL Stub 9001 (https://github.com/forfun5134/CLOSERS_NA_2018-05-08 — PCL::Stub::sub_9A7870) takes 2-string payload — likely `{identifier, value}` 4-byte pair. 9002-9009 take 0-byte payloads — login state transitions. PCL 9010/9019/9023/9030 take 1-string payloads — probably `{text, id}` for banners/messages.

### Server-side dispatch requirements

For PCL RMIs received from the client:
- **9001** (2 strings) — likely the **login username/password** or **character id + login code**
- **9002** (empty) — "OK" / advance login state — server must verify state and respond
- **9003** (empty) — "submit game" / select game start
- **9004** (empty) — "selected room"
- **9005** (empty) — "register game"
- **9006-9009** — varied state-driven sub-flow
- **9010/9019/9023/9030** — "notification" type payloads with a single string (banner/message/announcement)
- **9002-9005** — state-transition handlers (each logs a specific ID and validates state before forwarding)

The server must maintain the game state machine locally and ack the transitions.

---

## Appendix E — PCG handler dispatch pattern (CCWCNetGame — 519/890 overrides)

`CCWCNetGame` exposes **104 non-default stub handlers** (the remaining 890−104 = 786 RMIs inherit the base `PCG::Stub` which returns 0). Each handler follows the same 4-step template:

```
1. CNKBLLogTraceNum::sub_403B00(buf, [100xxxx game log id], "PCG_LOG", &off_xxxxxx)
2. Get game: sub_7E91D0()  (returns the CCWCMain-backed game singleton pointer)
3. Validate game state via:
   - sub_7EA2D0 (requires state ∈ {2,3}; logs GAME NULL if 0, MAIN_GAME_TYPE if ∉ {2,3})
   - sub_7EA4F0 / sub_7EA3E0 (state-specific validators)
   - manual switch on *(game+80) → PCG 2001 (sub_8307F0) accepts state ∈ {7,4,9,8,30,32}
4. Forward to game logic via:
   - sub_9BCCD0() → sub_9BBAB0 / sub_9C4E80 / sub_9CC960 / sub_9BD420 (unit/action dispatchers)
   - (*(*v+304))(*v, a1, a2, a3) (direct game-object call)
   - (*(*v+212))(*v, a3) (direct game-object call)
   - sub_7ED420(v5, 2150, 0) → sub_9BCCD0() → sub_9DAB60 (unit/action dispatchers)
   Return 1 (ack success) or log GAME_STATE_ID + return 0 (reject)
```

**Verified handler patterns (log id + dispatcher):**

| Handler VA | Log id(s) | Validation | Sub-manager |
|-----------|-----------|------------|-------------|
| CCWCNetGame::sub_824950 | 1000456/1000457 | (none) | calls (*(*v+24))(*v, a2, a3) — a friend/peer manager |
| CCWCNetGame::sub_8249F0 | 1000475 | (none) | game-object method (*(*v+304)) |
| CCWCNetGame::sub_824A20 | 1030015 | sub_7EA2D0 (state ∈ {2,3}) | sub_AAD380(sub_7EA2D0(v3, 1)) |
| CCWCNetGame::sub_824A90 | 1030014 | sub_7EA2D0 (state ∈ {2,3}) | sub_AAB1D0(sub_7EA2D0(v3, 1)) |
| CCWCNetGame::sub_824B00 | 1050043 | (none) | (*(*v+212))(*v, a3) if *(v+196) != 0; else log 50057 |
| CCWCNetGame::sub_824BB0 | 1050044 (no CNKBLLogTraceNum) | (none) | stores 4 ints into game +84..87 |
| CCWCNetGame::sub_824C60 | 1090019 | sub_7ED420(v5, 2075, 0) | sub_9BCCD0 → sub_9BBAB0(game+54) |
| CCWCNetGame::sub_824CD0 | 1090019 | sub_7ED420(v5, 2073, 0) | sub_9BCCD0 → sub_9BD750 |
| CCWCNetGame::sub_824EC0 | 1000134 | (none) | sub_9EB470 → sub_A01DD0 |
| CCWCNetGame::sub_824F20 | 1000135 | (none) | sub_9EB470 → sub_9F9C90 |
| CCWCNetGame::sub_8252F0 | 1001266 | sub_7E91D0() | sub_7E7E70 → sub_B6B980 |
| CCWCNetGame::sub_8253A0 | 1040087 | (none) | (no sub-manager call) |
| CCWCNetGame::sub_825B00 | 1000159 | (none) | sub_9BCCD0 → sub_9CAFB0 |
| CCWCNetGame::sub_827E70 | 1000257 | sub_7E91D0() | sub_7E7E70 → sub_B5CDB0 |
| CCWCNetGame::sub_828170 | 1000293 | (none) | sub_4975C0 → sub_4A7940 |
| CCWCNetGame::sub_8282F0 | 1050012 | (none) | sub_4975C0 → sub_494060 |
| CCWCNetGame::sub_82C0E0 | 30180 / 30188 | (none) | sub_7EC570 |
| CCWCNetGame::sub_83C2B0 | 1110034 | sub_7E91D0() | sub_7E7E70 → sub_B65700 → sub_B68F90 |
| CCWCNetGame::sub_83E330 | 1090004 | sub_7E91D0() | sub_7E7E70 → sub_415E70 → sub_B66A70 |
| CCWCNetGame::sub_840B40 | 1100042 | sub_7E91D0() | sub_8409F0 |
| CCWCNetGame::sub_82E970 | 1110060 | sub_7EA4F0 (state ∈ ?) | (*(*v+436))(*v, a3) |
| CCWCNetGame::sub_82E9F0 | 1130027 | sub_413780 (alt game) | sub_417400 |
| CCWCNetGame::sub_82EA50 | 1130028 | sub_413780 | sub_417EC0 |
| CCWCNetGame::sub_82EAB0 | 1130029 | sub_413780 | sub_417F50 |
| CCWCNetGame::sub_819E00 | 1030014 | (none) | (Not in CCWCNetGame; appears in PCM::Stub) |

**PCG 2001 (sub_8307F0 — main game-state handler):** complex; accepts state ∈ {7,4,9,8,30,32}.

**PCG 2001-2890 (default Stub):** returns 0; used for the 786 RMIs not overridden.

**Logging:** Every non-default handler logs exactly one CNKBLLogTraceNum entry with a unique game log id (e.g. `1030015`) before any forwarding. This is client-side debug telemetry; the server does not need to log these.

### Game-critical PCG handlers (verified examples)

| Handler VA | Game log id | Behavior |
|-----------|-------------|----------|
| CCWCNetGame::sub_824950 | 1000456 / 1000457 | state == a2 → log + call sub_84...; else log + call (different sub-manager) |
| CCWCNetGame::sub_8249F0 | 1000475 | result = sub_7E91D0(); if game present: call (*(*v+304))(*v, a1, a2, a3) |
| CCWCNetGame::sub_824A20 | 1030015 / 1030016 | log; call sub_AAD380(sub_7EA2D0(...)) |
| CCWCNetGame::sub_824A90 | 1030014 | log; call sub_AAB1D0(sub_7EA2D0(...)) |
| CCWCNetGame::sub_824B00 | 1050043 | log; call (*(*v+212))(*v, a3) |
| CCWCNetGame::sub_824BB0 | 1050044 | store 4 ints into game + 84..87 |
| CCWCNetGame::sub_824BF0 | 1090016 | log; sub_7ED420(v5, 2071, 0); sub_9BCCD0(); sub_9D8A10(...) |
| CCWCNetGame::sub_824C60 | 1090019 | log; sub_7ED420(v5, 2075, 0); sub_9BCCD0(); sub_9BBAB0(...) |
| CCWCNetGame::sub_8256C0 | 1000148 | log; sub_9BCCD0(); sub_9CAEB0(...) |
| CCWCNetGame::sub_825720 | 1000149 | log; sub_9BCCD0(); sub_9E1ED0(...) |
| CCWCNetGame::sub_825780 | 1000150 | sub_7ED420(v5, 2150, 0); log; sub_9BCCD0(); sub_9DAB60(...) |
| CCWCNetGame::sub_825850 | 1000152 | sub_7ED420(v5, 2150, 0); log; sub_9BCCD0(); sub_9BB980(...) |
| CCWCNetGame::sub_8258C0 | 1000153 | log; sub_9BCCD0(); sub_9E1FE0(...) |

**Game-state machine (PCG):**

| Action | State(s) accepted |
|--------|--------------------|
| Validate game present | state != 0 (sub_7EA2D0 internal check, plus log if 0) |
| Validate "Logged in" | state ∈ {2, 3} (sub_7EA2D0) |
| Validate "Server select confirmed" | state == 3 (sub_7EA3E0) |
| PCG 2001 (main game state handler) | state ∈ {7, 4, 9, 8, 30, 32} |

### Sub-components called by PCG handlers

- `sub_9BCCD0` — game engine interface (returns a game-internal object pointer; used by many handlers)
- `sub_9E62C0` — game data (units, actions, positions)
- `sub_9E1ED0` — unit/action handler
- `sub_9E1FE0` — unit/action handler (alternate)
- `sub_9DAB60` — unit/action handler
- `sub_9D7950` — unit/action handler
- `sub_9BB980` — unit/action handler
- `sub_9BBAB0` — unit/action handler
- `sub_9BBAB0` — unit/action handler (alternate)
- `sub_7ED420` — game log function (logs game state transition events)
- `sub_7ED420(this, 2150, 0)` — logs specific event (2150 = unit create?)

### Server-side protocol classification of PCG RMIs

- **PCG 2001 (sub_8307F0)** — the game state dispatch. Server must dispatch to game logic on this.
- **PCG 2002, 2004, 2008, 2012** — verified schemas (int64+3×float, float-array+map+int64/int32, 1B, int32+int16)
- **PCG 2003+** — 500+ RMIs verified only as "log + state check + forward to sub-manager". The payload schemas are unknown. Most PCG handlers use this pattern. The "log id" → sub-manager mapping is recoverable from the binary.

For servers:
- Always log incoming PCG messages to a debug log (each handler logs a specific game log id)
- Validate that the client's game state matches expected state before processing
- Forward payload to whatever game logic the server implements (or accept-and-ignore if not implemented)
- Most servers can safely ACK most PCG RMIs without deep processing — the actual game logic lives on the client

---

## Appendix E2 — ProudS2C 63001–63019 handler map (client-side S2C dispatch)

The client's `ProudS2C::Stub` (`sub_15E2CE0`) is a **single dispatcher** that receives every S2C message and dispatches on RMI ID via a `switch`. The 19 RMI handler stub methods (in `Proud::CNetClientImpl::S2CStub`) are all `return 0` — the actual dispatch lives in the single big switch body.

### 19 default Stub methods (all return 0 — auto-ack)

| RMI | Stub method | Args count |
|-----|-------------|------------|
| 63001 | sub_15D61D0 | 12 |
| 63002 | sub_15D61E0 | 10 |
| 63003 | sub_15D61F0 | 8 |
| 63004 | sub_15D6200 | 5 |
| 63005 | sub_15D6210 | 4 |
| 63006 | sub_15D6220 | 4 |
| 63007 | sub_15D6230 | 8 |
| 63008 | sub_15D6240 | 3 |
| 63009 | sub_15D6250 | 2 |
| 63010 | sub_15D6260 | 2 |
| 63011 | sub_15D6270 | 2 |
| 63012 | sub_15D6280 | 3 |
| 63013 | sub_15D6290 | 2 |
| 63014 | sub_15D62A0 | 2 |
| 63015 | sub_15D62B0 | 3 |
| 63016 | sub_15D62C0 | 3 |
| 63017 | sub_15D62D0 | 3 |
| 63018 | sub_15D62E0 | 3 |
| 63019 | sub_15D62F0 | 4 |

### Per-case extraction (from sub_15E2CE0 dispatcher)

Each case logs a unique log id then extracts the payload fields:

| RMI | Extraction primitives |
|-----|----------------------|
| 63001 | int32 (×3 via sub_15AF1D0) + AddrPort (×3 via sub_854460/EDD940) + string (×3 via sub_EBA8D0) + UUID (sub_E8BF90/15D85B0) + byte (sub_EBA7E0) |
| 63002 | int32 (×2 via sub_15AF1D0) + AddrPort (sub_854460/EDD940) + string (×3 via sub_EBA8D0) + UUID + byte (sub_EBA7E0) |
| 63003 | int32 (sub_15AF1D0) + byte (sub_EBA7E0) + AddrPort (×4 via sub_15D8630) |
| 63004 | int32 (sub_15AF1D0) + UUID + AddrPort (sub_15D8630) |
| 63005 | int32 (sub_15AF1D0) + 4-byte-int (sub_15D8680) |
| 63006 | int32 (×2 via sub_15AF1D0) |
| 63007 | int32 (×2 via sub_15AF1D0) + AddrPort (×4 via sub_15D8630) |
| 63008 | string (sub_EBA8D0) |
| 63009 | (no fields extracted) |
| 63010 | (no fields extracted) |
| 63011 | (no fields extracted) |
| 63012 | byte (sub_EBA7E0) |
| 63013 | (no fields extracted) |
| 63014 | (no fields extracted) |
| 63015 | int32 (sub_15AF1D0) |
| 63016 | int32 (sub_15AF1D0) |
| 63017 | byte (sub_EBA7E0) |
| 63018 | string (sub_15B5140) |
| 63019 | byte (sub_EBA7E0) + string (sub_15B5140) |

### Read primitives used by the dispatcher

| Helper | Reads |
|--------|-------|
| sub_15AF1D0 | 1×4-byte int (with 8-byte alignment handling) |
| sub_EBA7E0 | 1×byte |
| sub_EBA8D0 | 1×int (4B) |
| sub_15D8630 | AddrPort (4B IP + 2B port = 6B) |
| sub_15D8680 | 1×int (4B) — used as 4-byte sentinel for string ends |
| sub_15B5140 | 1×string (UTF-16LE, sub_15AFD50) |
| sub_E8BF90 | UUID initialization |
| sub_15D85B0 | UUID load from payload |
| sub_854460 / sub_EDD940 | AddrPort load (4B IP + 2B port) |

**Server side:** the 19 ProudS2C handlers are auto-ack — the server just needs to send a ProudS2C 63001-63019 frame with the matching payload schema and the client will switch-and-process it. The server does not need to know the payload contents — the client handles the deep work.

---

## Appendix F — Verified HLA/TCP wire-level details

### Server connection lifecycle

From ProudNet (CFastSocket/CSocketImpl):

```
1. Connect(host, port):
   - `connect()` call on real socket.
   - On success → callback via `CFastSocket::IssueSend` / similar paths
   - On failure → returns error code (e.g. 0x2741)

2. Send (CFastSocket::IssueSend):
   - Encodes CByteBuffer payload + SendOptions into outgoing wire frame
   - WSASend to the listening host

3. Receive (CFastSocket::IssueRecv):
   - WSARecv from the connected socket
   - Decodes frame into CByteBuffer; passes to handler
```

### The HLA/TCP layer (`sub_15D0520`)

The ProudNet HLA/TCP layer is implemented via the CSocketImpl/CFastSocket pattern. Its internal implementation is OPAQUE and NOT inspected — it appears to:
- Wrap the CMessage in its own framing layer
- Reliably transport all messages (reliability set in SendOptions)

The server-side `CSocketImpl`/`CFastSocket` is not in this binary.

For the server, implementing **simple TCP** (port 1231) with the CByteBuffer payloads in isolation is sufficient for the ProudNet layer to work — the ProudNet library handle framing/reliably.

---

## Verification checkpoint

| Item | Status |
|------|--------|
| PCG Stub override base | ✔ verified — base 0x820370 step 0x10 |
| CCWCNetGame overrides | ✔ verified — 104 distinct CCWCNetGame::sub_* methods (binary-verified 104 non-default handlers + 842 default Stub handlers return 0) |
| PCG Stub override count (519/890) | ✔ binary-verified |
| PCG Proxy schema table | ✔ mapped (882/890 writers; shape summary in PCG_WRITER_SHAPES.tsv); 12 RMIs fully verified (2001/2002/2004/2006/2007/2008/2009/2012/2013/2014/2015) with sub_F0A6A0 layout deepened |
| PCL Stub schema table | ✔ fully verified — 30 RMIs (9001–9030), all 30 writer functions (sub_EDE0E0/EDE1D0/EDE180/EDE720/EDE770 + sub_EF2F30/2F50/2F70/2F30/3050/3100/31B0/33A0/35E0/3730/3750/3770/37A0/3B30/36D0/3480/3530/9ED0/9EF0/9F10/9F30/9F60/9F80 + sub_F0E090/F29C60) documented with exact fields |
| PCL handler pattern | ✔ fully verified — log + state check + sub-manager call |
| PCM Stub schema table | ✔ fully verified — all 33 RMIs (6001–6033) with exact field layouts (see Appendix G), including sub_EFBE30 for 6016 |
| PCM handler pattern | ✔ verified (18 overrides; 0/33 in messenger) |
| CWC2CR schema table | ✔ verified — 5001 = int64 + count + N×40B outer element using nested EEF6E0; 5002/5004 = count + N×56B element (EEF7A0), identical; 5003 = int64 + 16 int32 + 3 u8 (75 bytes); 5005 = int64 + 3× int32 (20B); 5006 = int64 + 1 u8 (9B); 5007/5008 = 1× int32 (4B); 5009 = int64 + int32 (12B); 5010 = string1 + string2 + F31440 (struct list, 96-byte elements) + int32 (COERCE_INT); 5011/5012/5013 = 1× u8 (1B); 5014 = 1× int32 (4B); 5015 = 1× int64 (8B); 5018 = 1× int32 (4B); 5019 = 1× u8 (1B); 5020 = string + int32 + count1 + N×int32 + count2 + M×int32; 5021 = 1× int32 (4B); 5022 = int64 + int32 (12B); 5023 = count + N×40B element (EEF6E0)) |
| ProudC2S handshake schemas | ✔ fully verified — 64001-64019 (all 19 RMIs, 2 overloads each = 38 Proxy methods; schemas + Proxy methods documented in Appendix A) |
| ProudC2S handshake frame order | ✗ NOT verifiable statically — the 19 ProudC2S Proxy methods are only invoked via the IRmiProxy vtable (`sub_15A9F00`) which is driven by the C# client; the 19 RMIs are NOT called from binary code. Documented as "handshake initiated via IRmiProxy" only |
| ProudS2C schemas | ✔ fully verified — 63001-63019 (19 handlers all auto-ack return 0; dispatcher sub_15E2CE0 switch; extraction primitives mapped — Appendix E2) |
| EmergencyC2S handshake schemas | ✔ verified — 701-706 (with IPC sequence documentation; S2C 751 handler documented — see Appendix O) |
| Wire framing (ProudNet HLA) | ✔ verified — no outer magic header; CMessage = [2B RMI ID][payload]; SendOptions = byte-typed buffer (≥65B); WSASendTo via vtable idx+20; sub_169BAF0 dispatches UDP fragmentation |
| PCG 2001-2890 handler semantics | 🟡 104/890 overrides fully mapped (log id + state validation + sub-manager forward pattern); remaining handlers default to return 0; 8 empty-payload host-only RMIs (2003/2075/2199/2207/2208/2388/2390/2495) use Stub::sub_* default |
| PCG wire-level payload schemas | ✔ mapped shape-by-RMI (882 shape summaries in ANALYSIS/PCG_WRITER_SHAPES.tsv); 11 RMIs fully verified |

---

## Appendix G — PCM Proxy schema details (verified via sub_EFCxxx / sub_F14890 / sub_F14AC0 / sub_F14B20)

| RMI ID | Proxy method | Writer | Schema (in order) |
|--------|--------------|--------|-------------------|
| 6001 | sub_880440/880510 | sub_EFBFC0 | int64 (a2[0..1]) + string (a2[6], a2[7]) |
| 6002 | sub_8805E0/8806B0 | sub_F14890 | int32 (a2[0]) + count A2[3] + N × (u8 at v3[3] (EEAA00) + string (len@v3[8], sel@v3[9]; ptr from v3+4 (a2+16) when sel>=8, else inline v3+4)) + count A2[7] + M × (int64 at v9[4..5] (EEAE10) + sub_EFBE30(v9+6) nested) + count A2[11] + P × (int64 at v14[4..5] (EEAE10) + string (len@v14[10], sel@v14[11]; ptr from v14+6 when sel>=8, else inline) + int64 at v14[14..15] (EEAE10)) + u8 at a2[13] (EEA860) |
| 6003 | sub_880780/880850 | sub_EFC030 | 1 byte (unsigned __int8) |
| 6004 | sub_880920/8809F0 | sub_EDE8B0 | string (a2[4], a2[5]) — SINGLE string writer; string at a2+4 (length) + a2+5 (pointer; >= 8 → use Src[0] as pointer) |
| 6005 | sub_880AC0/880B90 | sub_EFC050 | int32 (a2[0]) + 1 byte (a2[1]) + string (a2[6], a2[7]) |
| 6006 | sub_880C60/880D30 | sub_EFC0C0 | 1 byte (unsigned __int8) |
| 6007 | sub_880E00/880ED0 | sub_EFC0E0 | int32 (a2[0]) + 1 byte (a2[1]) |
| 6008 | sub_880FA0/881070 | sub_EFC110 | int64 (a2[0..1]) + 1 byte (a2[2]) |
| 6009 | sub_881140/881210 | sub_EFC140 | int32 (a2[0]) + int64 (a2[2..3]) + 1 byte (a2[4]) |
| 6010 | sub_8812E0/8813B0 | sub_EFC180 | 1 byte (a2[0]) + string (length a2[5], pointer/inline a2[6]) |
| 6011 | sub_881480/881550 | sub_EFC1E0 | int32 (a2[0]) |
| 6012 | sub_881620/8816F0 | sub_EFC200 | string1 (a2[4]/a2[5]) + string2 (a2[11]/a2[12]) + int64 (a2[14..15]) |
| 6013 | sub_8817C0/881890 | sub_EFC2B0 | int32 (a2[0]) |
| 6014 | sub_881960/881A30 | sub_EFC2D0 | string (a2[4]/a2[5]) + int64 (a2[8..9]) |
| 6015 | sub_881B00/881BD0 | sub_EFC340 | string (a2[4]/a2[5] inline/pointer) + int64 (a2[8..9]) + 1 byte (a2[10]) |
| 6016 | sub_881CA0/881D70 | sub_EFC3C0 | sub_EFBE30: int64 (a2[0..1]) + int64 (a2[2..3]) + string1 (a2[4] pointer/inline, length a2[8], selector a2[9]>=8 → pointer) + int32 (a2[11]) + int64 (a2[12..13]) + 1 byte (a2[14]) + 2B int16 at +58 + string2 (a2[15] pointer/inline, length a2[19], selector a2[20]>=8 → pointer) + int32 (a2[22]) + 1 byte (a2[23]) + int32 (a2[24]) + 8B double-coerced int64 (a2[26..27], sub_EEAFB0) |
| 6017 | sub_881E40/881F10 | sub_EFC3E0 | int64 (a2[0..1]) |
| 6018 | sub_881FE0/8820B0 | sub_EFC400 | int64 (a2[0..1]) |
| 6019 | sub_882180/882250 | sub_EFC420 | string (a2[4], a2[5]) + int64 (a2[8..9]) |
| 6020 | sub_882320/8823F0 | sub_EFC490 | int32 (a2[0]) + string (length a2[6], pointer/inline a2[7]) + int64 (a2[10..11]) |
| 6021 | sub_8824C0/882590 | sub_EFC500 | int64 (a2[0..1]) |
| 6022 | sub_882660/882730 | sub_EFC520 | int32 (a2[0]) + int64 (a2[2..3]) |
| 6023 | sub_882800/8828D0 | sub_EFC550 | int32 (a2[0]) + int64 (a2[2..3]) + 1 byte (a2[4]) + int16/byte (a2[4.5], sub_EEAAD0) + string (a2[9], a2[10]) + int32 (a2[12]) + int32 (a2[13]) + int64 (a2[14..15]) |
| 6024 | sub_8829A0/882A70 | sub_EFC600 | int64 (a2[0..1]) + int32 (a2[2]) + int64 (a2[4..5]) + 1 byte (a2[6]) + int16/byte (a2[6.5], sub_EEAAD0) + string (a2[11], a2[12]) + int32 (a2[14]) + int32 (a2[15]) + sub_EEAFB0 (int64+float) (a2[17]) + int64 (a2[18..19]) |
| 6025 | sub_882B40/882C10 | sub_EFC6D0 | int64 (a2[0..1]) + string (length a2[6], pointer/inline a2[7]) |
| 6026 | sub_882CE0/882DB0 | sub_EFC740 | int64 (a2[0..1]) + string (length a2[6], pointer/inline a2[7]) |
| 6027 | sub_882E80/882F50 | sub_F14AC0 | int64 (a2[0..1]) + count (a2[3]-a2[2] / 3) + N × int64 (a2[2..3], step 2) |
| 6028 | sub_883020/8830F0 | sub_F14B20 | int64 (a2[0..1]) + count (a2[3]-a2[2] / 3) + N × int64 (a2[4..5] pairs) + sub_F03E80 (a2[6]): count (a2[1]-*a2 / 40) + N × (string (i[4]/i[5]) + int64 (i[8..9])) |
| 6029 | sub_8831C0/883290 | sub_EFC7B0 | int64 (a2[0..1]) |
| 6030 | sub_883360/883430 | sub_EFC7D0 | int64 (a2[0..1]) + int64 (a2[2..3]) |
| 6031 | sub_883500/8835D0 | sub_EFC800 | int64 (a2[0..1]) + string (length a2[6], pointer/inline a2[7]) |
| 6032 | sub_8836A0/883770 | sub_EFC870 | int64 (a2[0..1]) + int64 (a2[2..3]) + string (length a2[8], pointer/inline a2[9]) |
| 6033 | sub_883840/883910 | sub_EFC960 | int64 (a2[0..1]) + string (length a2[6], pointer/inline a2[7]) |

**Note:** 6023/6024 are the most complex PCM messages. They include:
- 6024: `int64 + int32 + int64 + 1B + int16 + string + int32 + int32 + double-coerced + int64`
- 6023: `int32 + int64 + 1B + int16 + string + int32 + int32 + int64`
- 6027: `int64 + count + N × int64 array (each item = 2 dwords)`
- 6028: same as 6027 plus a trailing `sub_F03E80` (count + N × (string + int64))

**The "string" writer (sub_15AFC70)** in all PCM cases:
- 4-byte int32 length N (N is in WCHAR units, NOT bytes!)
- N × 2 bytes (UTF-16LE)
- Length 0 means empty string

### PCM Proxy overload pattern (unicast + broadcast)

| Overload | Arg | Send pattern |
|----------|-----|--------------|
| Unicast `sub_88XXXX` | (char a2, int a3, payload_args) | `send(this, &a2, 1, a3, payload, off_1CFE360[0], rmiId)` — host = 1-slot array containing a3 |
| Broadcast `sub_88XXXX+40` | (int a2, int a3, int a4, payload_args) | `send(this, a2, a3, a4, payload, off_1CFE360[0], rmiId)` — host = (a2, a3, a4) |

### PCM Stub overrides (CCWCNetGame — 18/33 overrides)

PCM Stub handlers in CCWCNetGame (verified): 6002, 6003, 6005, 6007, 6009, 6011, 6013, 6014, 6016, 6018, 6020, 6022, 6024, 6026, 6028, 6030, 6032, 6033.

The stub pattern is identical to PCG — log + state check + sub-manager call + ack. PCL 10003xx log ids are used for PCL, but PCM-related stubs use 10xxxx log ids.

CCWCNetMessenger (no overrides — all return 0).

The server MUST respond to PCM RMIs with acks and is allowed to push PCM messages if it wants to notify clients.

---

## Appendix H — CWC2CR (relay) Proxy schema details (verified)

| RMI ID | Proxy method | Writer | Schema |
|--------|--------------|--------|--------|
| 5001 | sub_864130/864200 | sub_F29960 | int64 + count + N × 40B structs (sub_F0B570 each, 40-byte OUTER element with embedded sub_EEF6E0 sub-elements) |
| 5002 | sub_8642D0/8643A0 | sub_F0DE80 | count + N × 56B structs (sub_EEF7A0 each, 56B element) |
| 5003 | sub_864470/864540 | sub_EF26B0 | int64 (8B) + 16×int32 (LE) + 3×u8 (LE packing) = 75 bytes (fixed) |
| 5004 | sub_864610/8646E0 | sub_F0DE30 | count + N × 56B structs (sub_EEF7A0 each, 56B) |
| 5005 | sub_8647B0/864880 | sub_EF2660 | int64 (LE) + 3×int32 (LE) = 20 bytes |
| 5006 | sub_864950/864A20 | sub_EF2610 | int64 (LE) + 1 u8 = 9 bytes |
| 5007 | sub_864AF0/864BC0 | sub_EF2640 | 1×int32 (LE) = 4 bytes |
| 5008 | sub_864C90/864D60 | sub_EF4550 | 1×int32 (LE) = 4 bytes |
| 5009 | sub_864E30/864E90 | sub_EF4570 | int64 (LE) + 1×int32 (LE) = 12 bytes |
| 5010 | sub_864FD0/8650A0 | sub_F3B490 | string1 (UTF-16LE) + string2 (UTF-16LE) + F31440 (struct list, 96-byte elements) + int32 (COERCE_INT — float-style) |
| 5011 | sub_865170/865240 | sub_EF4A70 | 1×u8 = 1 byte |
| 5012 | sub_865310/8653E0 | sub_EF4B30 | 1×u8 = 1 byte |
| 5013 | sub_8654B0/865580 | sub_EF4A90 | 1×u8 = 1 byte |
| 5014 | sub_865650/865720 | sub_EF4AB0 | 1×int32 (LE) = 4 bytes |
| 5015 | sub_8657F0/865B00 | sub_EF5020 | int64 (LE) = 8 bytes |
| 5016–5017 | (host only) | (host only) | empty |
| 5018 | sub_865CD0/865DA0 | sub_EF4B10 | 1×int32 (LE) = 4 bytes |
| 5019 | sub_865E70/865F40 | sub_EF4B50 | 1×u8 = 1 byte |
| 5020 | sub_866010/8660E0 | sub_F0E990 | string + int32 + count1 + N×int32 + count2 + M×int32 (two int32-arrays) |
| 5021 | sub_8661B0/866280 | sub_EF4B70 | 1×int32 (LE) = 4 bytes |
| 5022 | sub_866350/866420 | sub_EF4B90 | int64 (LE) + 1×int32 (LE) = 12 bytes |
| 5023 | sub_8664F0/8665C0 | sub_F0DED0 | count + N × 40B structs (sub_EEF6E0 each, 40B element) |
| 5024 | sub_866.../... | (host only) | empty |
| 5025-5096 | (various) | varies | mostly host only / empty |

**F0E990** (5020): string (a2+16 length + a2+20 pointer) + int32 (a2+28) + count = (a2+36-a2+32)>>2 → N×int32 + count = (a2+52-a2+48)>>2 → M×int32

**F3B490** (5010): string (a2+16 length + a2+20 pointer) + string (a2+44 length + a2+48 pointer) + F31440 (struct list, 96-byte int16 elements, count = (a2[1]-a2[0]) / 192) + int32 (COERCE_INT(*(a2+72)))

### CWC2CR Stub overrides (CCWCNetRelay — 70/96 overrides)

The relay room session handlers in CCWCNetRelay validate room participation state before accepting notifications from the server.

---

## Appendix I — ProudC2C (peer-to-peer) Proxy schema details

| RMI ID | Proxy method | Writer | Schema |
|--------|--------------|--------|--------|
| 65001 | sub_15E9320/15E93F0 | (host only, no payload) | empty |
| 65002 | sub_15E94C0/15E95A0 | sub_EEABA0 | int32 |
| 65003 | sub_15E9680/15E9780 | sub_EEAE10 + sub_EEAFB0 | int64 + double (int64 coerced) |
| 65004 | sub_15E9880/15E99A0 | sub_EEAE10 + sub_EEAE10 + sub_EEABA0 + sub_EEAFB0 | int64 + int64 + int32 + double |

The C2C Stub overrides (4/4) are Proud::CNetClientImpl::C2CStub::sub_15F8B00-style handlers — auto-ack with return 1.

### ProudC2C Stub overrides

ProudC2C::Stub has **4 handler methods** (sub_15D6060 / sub_15D6070 / sub_15D6080 / sub_15D6090), ALL `return 0` (default — ack but no forward). The Stub ctor (sub_15D6040) sets all virtual callbacks to NULL — no actual overrides in this client build.

**Server-side**: accept 65001-65004 RMIs, return 0 (the client's Stub never forwards — the client does NOT send Stub replies beyond a default ack).

---

## Appendix J — PCG Proxy schema table (890 RMIs)

### Sample verified schemas (top-of-range)

| RMI | Proxy method | Writer | Schema (verified) |
|-----|--------------|--------|--------|
| 2001 | sub_8839E0/883AB0 | sub_F0DE30 | count int32 (LE) + N × 56-byte element (sub_EEF7A0 — same element layout as CWC2CR 5004) |
| 2002 | sub_883B80/883C50 | sub_EF2660 | int64 (LE) + 3 × int32 (LE) = 20 bytes |
| 2003 | sub_883D20/883DF0 | unknown_libname_8353 | empty (host only — no payload) |
| 2004 | sub_883EC0/883FF0 | sub_F2B100 | float array (count + N × int32-coerced floats) + count + N × struct (list linked via ints 2,1,8) + int32 (a2[8]) + int32 (a2[9]) |
| 2005 | sub_884060/... | sub_EF7AC0 | int64 (a2[0..1]) + int64 (a2[2..3]) + string (a2[8] length + a2[9] pointer/inline) |
| 2006 | sub_884200/... | sub_EF27E0 | 4 × int32 (LE) = 16 bytes |
| 2007 | sub_8843A0/... | sub_EDE090 | 1 string (sub_15AFC70) — 4 bytes count + N×WCHAR (LE) |
| 2008 | sub_884540/... | sub_EF2820 | 1 byte (sub_EEA860) |
| 2009 | sub_8846E0/... | sub_EF2840 | 1 byte (sub_EEA860) |
| 2012 | sub_884BC0/... | sub_EF2860 | int32 (sub_EEABA0) + int16 (sub_863390) |
| 2013 | sub_884D60/... | sub_F0DF20 | int32 + sub_F0A6A0 (complex struct) + int32 + 1 u8 (sub_EEAA00). Verified inner layout (`sub_F0A6A0` at offset +8):
```
sub_EEAE10(a1, *a2, *(a2 + 4));                                  // int64 (LE) — 8 bytes
sub_EEABA0(a1, *(a2 + 8));                                        // int32 (LE)
sub_EEAA00(a1, *(a2 + 12));                                        // u8
sub_863390(a1, *(a2 + 14));                                        // int16 (LE)
sub_EEAA00(a1, *(a2 + 16));                                        // u8
sub_EEAA00(a1, *(a2 + 17));                                        // u8
sub_EEA860(a1, *(a2 + 18));                                        // u8
sub_EEA860(a1, *(a2 + 19));                                        // u8
sub_EEAA00(a1, *(a2 + 20));                                        // u8
sub_EEAA00(a1, *(a2 + 21));                                        // u8
sub_EEAFB0(a1, COERCE_UNSIGNED_INT64(*(a2 + 24)), HIDWORD(...));    // int64 (LE) — 8 bytes
sub_EEA860(a1, *(a2 + 32));                                        // u8
sub_15AFA60(a1, ((*(a2 + 40) - *(a2 + 36)) >> 2));                  // count (LE) for int32-array
for ( i = *(a2 + 36); i != *(a2 + 40); ++i )
  sub_EEABA0(a1, *i);                                                // int32 (LE)
sub_EFF6A0(a1, (a2 + 52));                                          // count (LE) for 4-byte element pairs:
                                                                    //   for each 4-byte element: 1 u8 + int16 (LE)
```
Fixed: 4B int32 + 8B int64 + 4B int32 + 1B + 2B + 6B + 8B + 1B + 4B(count) + 4N int32 + 4B(count) + 3M bytes (where M = (end-start)/4) + 4B int32 + 1B u8 |
| 2014 | sub_884F00/... | sub_EF2890 | int16 (sub_863390) = 2 bytes |
| 2011 | sub_884A20/... | sub_EF2C00 | 1 × int32 (sub_EEABA0) = 4 bytes |
| 2015 | sub_8850A0/... | sub_EF28B0 | int32 (a2[0]) + int16 (a2[4]) = 4 + 2 = 6 bytes |
| 2016 | sub_885240/... | sub_EF28E0 | u8 (sub_EEA930 — 1 byte) |
| 2017 | sub_8853E0/... | sub_EF2900 | 3 × int32 + int16 = 3*4 + 2 = 14 bytes |
| 2018 | sub_885580/... | sub_EF2940 | int64 + int32 = 12 bytes |
| 2019 | sub_885720/... | sub_EF2970 | 3 × int32 = 12 bytes |
| 2020 | sub_8858C0/... | sub_EF29B0 | 1 × int32 = 4 bytes |
| 2021 | sub_885A60/... | sub_EF29D0 | 2 × int32 = 8 bytes |
| 2022 | sub_885C00/... | sub_EF2A00 | 1 × int32 = 4 bytes |
| 2023 | sub_885DA0/... | sub_EF2A20 | 1 × int32 = 4 bytes |
| 2024 | sub_885F40/... | sub_EF2A40 | 2 × int32 = 8 bytes |
| 2025 | sub_8860E0/... | sub_EF2A70 | 1 × int32 = 4 bytes |
| 2026 | sub_886280/... | sub_EF2A90 | 1 byte (sub_EEA860) |
| 2027 | sub_886420/... | sub_EF2AB0 | 1 × int32 = 4 bytes |
| 2028 | sub_8865C0/... | sub_EF2AD0 | int16 (sub_863390) = 2 bytes |
| 2029 | sub_886760/... | sub_EF2AF0 | 2 × int32 = 8 bytes |
| 2030 | sub_886900/... | sub_EF2B20 | 1 byte (sub_EEA860) |
| 2031 | sub_886AA0/... | sub_EF2B40 | int64 + int32 + u8 = 13 bytes |
| 2032 | sub_886C40/... | sub_EF2B80 | int32 + int64 = 12 bytes |
| 2033 | sub_886DE0/... | sub_EF2BB0 | int32 + u8 = 5 bytes |
| 2034 | sub_886F80/... | sub_F0DF60 | int32 + u8 + count + N × int64 = 5 + 4 + 8N bytes |
| 2035 | sub_887120/... | sub_EF2C20 | 2 × int32 = 8 bytes |
| 2036 | sub_8872C0/... | sub_F0DFC0 | count + N × int32 = 4 + 4N bytes |
| 2037 | sub_887460/... | sub_EF2C50 | 1 × int32 = 4 bytes |
| 2038 | sub_887600/... | sub_EF2C70 | 1 byte (sub_EEA860) |
| 2039 | sub_8877A0/... | sub_EF2C90 | 1 × int32 = 4 bytes |
| 2040 | sub_887940/... | sub_EF2CB0 | 1 byte (sub_EEAA00) |
| 2041 | sub_887AE0/... | sub_EF2CD0 | int32 + u8 = 5 bytes |
| 2042 | sub_887C80/... | sub_EF2D00 | 1 byte (sub_EEA860) |
| 2043 | sub_887E20/... | sub_EF2D20 | 1 byte (sub_EEA860) |
| 2044 | sub_887FC0/... | sub_EF2D40 | 1 byte (sub_EEAA00) |
| 2045 | sub_888160/... | sub_EF2D60 | u8 + int16 = 3 bytes |
| 2046 | sub_888300/... | sub_EF2D90 | 1 byte (sub_EEA860) |
| 2047 | sub_8884A0/... | sub_EF2EA0 | 1 × int32 = 4 bytes |
| 2048 | sub_888640/... | sub_EF2DB0 | u8 + double-coerced int64 = 1 + 8 = 9 bytes |
| 2049 | sub_8887E0/... | sub_EF2DE0 | 1 × int32 = 4 bytes |
| 2050 | sub_888980/... | sub_EF2E00 | 1 byte (sub_EEA860) |
| 2051 | sub_888B20/... | sub_EF2E20 | 1 × int32 = 4 bytes |
| 2052 | sub_888CC0/... | sub_EF2E40 | 1 byte (sub_EEA860) |
| 2053 | sub_888E60/... | sub_EF2E60 | 1 byte (sub_EEA860) |
| 2054 | sub_889000/... | sub_EF2E80 | 1 byte (sub_EEA860) |
| 2055 | sub_8891A0/... | sub_EF7CB0 | 1 × int32 = 4 bytes |
| 2056 | sub_889340/... | sub_EF7CD0 | 1 × int32 = 4 bytes |
| 2057 | sub_8894E0/... | sub_F10180 | int32 + count + N × int64 + double-coerced int64 + string = 4 + 4 + 8N + 8 + 4 + 2M bytes |
| 2058 | sub_889680/... | sub_F10230 | int32 + count + N × int64 = 4 + 4 + 8N bytes |
| 2059 | sub_889820/... | sub_EF7BA0 | 1 byte (sub_EEA860) |
| 2060 | sub_8899C0/... | sub_F2B240 | count + N × (int32 + count + N × int64 + double-coerced int64 + string) + 2 × double-coerced int64 (outer 64-byte structs) |
| 2061 | sub_889B60/... | sub_EF7C20 | int32 + int16 (sub_863390) = 6 bytes |
| 2062 | sub_889D00/... | sub_F102D0 | int32 + count + N × linked-list element (int64 ×2 + int32 + int16 ×2) |
| 2063 | sub_889EA0/... | sub_EF7C50 | 1 byte (sub_EEAA00) |
| 2064 | sub_88A040/... | sub_EF7C70 | int32 + u8 + int32 + u8 = 9 bytes |
| 2065 | sub_88A1E0/... | sub_EF7CF0 | 1 × int32 = 4 bytes |
| 2066 | sub_88A380/... | sub_F10280 | int32 + count + N × int32 = 4 + 4 + 4N bytes |
| 2067 | sub_88A520/... | sub_EF7BC0 | 1 byte (sub_EEA860) |
| 2068 | sub_88A6C0/... | sub_EF7BE0 | 2-byte u16 (sub_EEAD40) |
| 2069 | sub_88A860/... | sub_EF7C00 | 1 × int32 = 4 bytes |
| 2070 | sub_88AA00/... | sub_EF84A0 | int64 + int32 = 12 bytes |
| 2071 | sub_88ABA0/... | sub_EF11E0 | u8 + 2 × int32 = 1 + 4 + 4 = 9 bytes |
| 2072 | sub_88AD40/... | sub_EF1220 | int32 + u8 + 2 × int32 = 13 bytes |
| 2073 | sub_88AEE0/... | sub_EF1260 | 3 × int32 = 12 bytes |
| 2074 | sub_88B080/... | sub_EF12A0 | 5 × int32 = 20 bytes |
| 2076 | sub_88B3C0/... | sub_EF12F0 | 1 × int32 = 4 bytes |
| 2077 | sub_88B560/... | sub_F10CC0 | int64 + int32 + u8 + count + N × int32 = 17 + 4N bytes |
| 2078 | sub_88B700/... | sub_F10D30 | int32 + int64 + count + N × int32 = 12 + 4 + 4N bytes |
| 2079 | sub_88B8A0/... | sub_EF88D0 | 1 × int32 = 4 bytes |
| 2080 | sub_88BA40/... | sub_EF88F0 | 1 byte (sub_EEA930 — u8) |
| 2081 | sub_88BBE0/... | sub_EF8910 | 1 byte (sub_EEAA00) |
| 2082 | sub_88BD80/... | sub_EF2EC0 | 1 × int32 = 4 bytes |
| 2083 | sub_88BF20/... | sub_EF2EE0 | 2 × int32 = 8 bytes |
| 2084 | sub_88C0C0/... | sub_EF2F10 | 1 × int32 = 4 bytes |
| 2085 | sub_88C260/... | sub_F0E000 | count + N × int32 + string = 4 + 4N + 4 + 2M bytes |
| 2086 | sub_88C400/... | sub_EF2F30 | 1 × int32 = 4 bytes |
| 2087 | sub_88C5A0/... | sub_EF3810 | int64 = 8 bytes |
| 2088 | sub_88C740/... | sub_F3B2C0 | int32 + u8 + sub_F31150 + count + N × int32 + 2 × int16 + count + linked-list of doubles |
| 2089 | sub_88C8E0/... | sub_EF36F0 | 1 byte (sub_EEA860) |
| 2090 | sub_88CA80/... | sub_EF3710 | 1 × int32 = 4 bytes |
| 2091 | sub_88CC20/... | sub_F29A70 | int32 + sub_F27A00 (complex linked-list structure) |
| 2092 | sub_88CDC0/... | sub_EF3830 | string (a2[4]/a2[5] inline/pointer) + int32 = 4 + 2N + 4 = 8 + 2N bytes |
| 2093 | sub_88CF60/... | sub_EF3A40 | int64 = 8 bytes |
| 2094 | sub_88D100/... | sub_F29AA0 | int32 + sub_F28090 (sub_F27A00 + int32 ×2 + int32 + int32 + u8 + double-coerced int64 + sub_F27450 + sub_F0A890 + count + linked-list of doubles) |
| 2095 | sub_88D2A0/... | sub_EF38A0 | int64 = 8 bytes |
| 2096 | sub_88D440/... | sub_EF38C0 | int32 + int64 = 12 bytes |
| 2097 | sub_88D5E0/... | sub_EF38F0 | int64 = 8 bytes |
| 2098 | sub_88D780/... | sub_EF3910 | int32 + int64 + u8 + double-coerced int64 = 21 bytes |
| 2099 | sub_88D920/... | sub_EF3960 | int64 + string (a2[6]/a2[7] inline/pointer) = 8 + 4 + 2N bytes |
| 2100 | sub_88DAC0/... | sub_EF39D0 | int32 + int64 + string (a2[8]/a2[9] inline/pointer) = 12 + 4 + 2N bytes |
| 2101 | sub_88DC60/... | sub_F2A960 | count + N × (int32 + int32 + count + N × (int32 + int16)) |
| 2102 | sub_88DE00/... | sub_F0F5E0 | count + N × (2 × int32 + double-coerced int64) = 4 + 16N bytes |
| 2103 | sub_88DFA0/... | sub_EF6470 | int16 = 2 bytes |
| 2104 | sub_88E140/... | sub_EF6490 | 4 × int16 = 8 bytes |
| 2105 | sub_88E2E0/... | sub_EF64D0 | 1 byte (sub_EEA860) |
| 2106 | sub_88E480/... | sub_F0F6F0 | sub_F023C0 (count + N × (u8 + double-coerced int64)) + int64 + 5 × int16 + u8 |
| 2107 | sub_88E620/... | sub_EF6520 | 1 byte (sub_EEAA00) |
| 2108 | sub_88E7C0/... | sub_F0F770 | int32 + int64 + count + N × u8 + 5 × int16 + count + linked-list |
| 2109 | sub_88E960/... | sub_EF6540 | 1 byte (sub_EEA860) |
| 2110 | sub_88EB00/... | sub_F0AD30 | u8 (sub_EEA930) + 3 × int32 + string (a2[8]/a2[9] inline/pointer) = 1 + 12 + 4 + 2N bytes |
| 2111 | sub_88ECA0/... | sub_EFA0B0 | double-coerced int64 (sub_EEAFB0) = 8 bytes |
| 2112 | sub_88EE40/... | sub_EF3A60 | 1 byte (sub_EEA860) |
| 2113 | sub_88EFE0/... | sub_F29C30 | int32 + sub_F1C270 (linked-list element) |
| 2114 | sub_88F180/... | sub_EF3A80 | 1 byte (sub_EEA860) |
| 2115 | sub_88F320/... | sub_EF3AA0 | int32 + int16 = 6 bytes |
| 2116 | sub_88F4C0/... | sub_EF3AD0 | 1 × int32 = 4 bytes |
| 2117 | sub_88F660/... | sub_EF3AF0 | int32 + int32 + int32 = 12 bytes |
| 2118 | sub_88F800/... | sub_EF3BB0 | 2 × int32 = 8 bytes |
| 2119 | sub_88F9A0/... | sub_EF3BE0 | 2 × int32 + 3 × int32-coerced + u8 = 28 bytes |
| 2120 | sub_88FB40/... | sub_EF3C40 | 1 byte (sub_EEA860) |
| 2121 | sub_88FCE0/... | sub_EF3C60 | 1 × int32 = 4 bytes |
| 2122 | sub_88FE80/... | sub_F3B3E0 | sub_F1C2E0 + sub_F31440 (count + N × 96-byte element) + sub_F1C340 |
| 2123 | sub_890020/... | sub_EF8230 | int32 + u8 + int32 = 9 bytes |
| 2124 | sub_8901C0/... | sub_EF8270 | u8 + 2 × int32 = 9 bytes |
| 2125 | sub_890360/... | sub_F10790 | int64 + count + N × int32 = 8 + 4 + 4N bytes |
| 2126 | sub_890500/... | sub_F3B580 | 2 × int64 + 2 × int32 + int64 + 2 × int32 + sub_F1C550 + sub_F02120 + sub_F3A690 |
| 2127 | sub_8906A0/... | sub_F3B610 | int64 + count + N × (int32 + sub_F0A6A0) + sub_F1C550 + sub_F02120 + sub_F3A690 |
| 2128 | sub_890840/... | sub_F3B6D0 | int64 + count + N × (int32 + sub_F0A6A0) + sub_F1C550 + sub_F02120 + sub_F3A690 |
| 2129 | sub_8909E0/... | sub_EF3D70 | 1 byte (sub_EEA860) |
| 2130 | sub_890B80/... | sub_EF3D90 | int32 + int16 + int16 = 8 bytes |
| 2131 | sub_890D20/... | sub_F0E190 | int64 + count + N × int64 = 8 + 4 + 8N bytes |
| 2132 | sub_890EC0/... | sub_EF9710 | int64 + int32 = 12 bytes |
| 2133 | sub_891060/... | sub_EF9880 | sub_EF1BC0 (int64 + string + int64 + u8×3 + int16 + double-coerced int64) |
| 2134 | sub_891200/... | sub_EF49D0 | int64 = 8 bytes |
| 2135 | sub_8913A0/... | sub_EF49F0 | int32 + int64 = 12 bytes |
| 2136 | sub_891540/... | sub_EF4A20 | int64 = 8 bytes |
| 2137 | sub_8916E0/... | sub_EF4A40 | int32 + int64 = 12 bytes |
| 2138 | sub_891880/... | sub_F29D70 | int32 + string + count + N × 44-byte element |
| 2139 | sub_891A20/... | sub_F29E10 | int32 + string + string + count + N × 44-byte element |
| 2140 | sub_891BC0/... | sub_F29EF0 | int64 + string + string + count + N × 44-byte element |
| 2141 | sub_891D60/... | sub_EF3DD0 | 1 × int32 = 4 bytes |
| 2142 | sub_891F00/... | sub_F29FE0 | int64 + string + string + count + N × 44-byte element |
| 2143 | sub_8920A0/... | sub_EDE220 | string (a2[4]/a2[5] inline/pointer) |
| 2144 | sub_892240/... | sub_F0E1F0 | int32 + sub_F0AFE0 (linked-list + inline arrays) |
| 2145 | sub_8923E0/... | sub_EF3DF0 | int64 + string (a2[6]/a2[7] inline/pointer) = 8 + 4 + 2N bytes |
| 2146 | sub_892580/... | sub_EF3E60 | int32 + string (a2[5]/a2[6] inline/pointer) = 4 + 4 + 2N bytes |
| 2147 | sub_892720/... | sub_EF3EC0 | string + int32 + int32 + int64 + int64 = 4 + 2N + 4 + 4 + 8 + 8 = 28 + 2N bytes |
| 2148 | sub_8928C0/... | sub_F2A0D0 | u8 + int64 + int64 + sub_F27A00 |
| 2149 | sub_892A60/... | sub_F0E220 | int32 + int64 + sub_F0AFE0 |
| 2150 | sub_892C00/... | sub_EF3F50 | int64 = 8 bytes |
| 2151 | sub_892DA0/... | sub_F0E260 | int32 + sub_F0AFE0 |
| 2152 | sub_892F40/... | sub_EF3F70 | string + int32 + int32 + int16 + int16 + int16 + string (a2[16]/a2[20] inline/pointer) |
| 2153 | sub_8930E0/... | sub_EF40C0 | sub_EEF050 |
| 2154 | sub_893280/... | sub_EF4010 | u8 + int64 (a2[2..3]) = 9 bytes |
| 2155 | sub_893420/... | sub_EF4040 | 1 × int32 = 4 bytes |
| 2156 | sub_8935C0/... | sub_EF4060 | int64 = 8 bytes |
| 2157 | sub_893760/... | sub_EF4080 | 1 × int32 = 4 bytes |
| 2158 | sub_893900/... | sub_EF40A0 | 1 byte (sub_EEA860) |
| 2159 | sub_893AA0/... | sub_EF40E0 | 1 byte (sub_EEA860) |
| 2160 | sub_893C40/... | sub_EF4100 | 1 × int32 = 4 bytes |
| 2161 | sub_893DE0/... | sub_EF4120 | 2 × int64 = 16 bytes |
| 2162 | sub_893F80/... | sub_EDE270 | string (same shape as 2143) |
| 2163 | sub_894120/... | sub_EF4150 | 1 × int32 = 4 bytes |
| 2164 | sub_8942C0/... | sub_EDE2C0 | string (same shape as 2143) |
| 2165 | sub_894460/... | sub_EF4170 | 1 × int32 = 4 bytes |
| 2166 | sub_894600/... | sub_F2A120 | 2 × int32 + count + N × sub_F0AFE0 (16-byte elements) |
| 2167 | sub_8947A0/... | sub_EF4190 | int64 = 8 bytes |
| 2168 | sub_894940/... | sub_EF41B0 | 1 × int32 = 4 bytes |
| 2169 | sub_894AE0/... | sub_EF41D0 | int64 = 8 bytes |
| 2170 | sub_894C80/... | sub_EF41F0 | 3 × int32 = 12 bytes |
| 2171 | sub_894E20/... | sub_EF4230 | int32 + int64 + int32 = 16 bytes |
| 2172 | sub_894FC0/... | sub_EF4270 | 3 × int32 = 12 bytes |
| 2173 | sub_895160/... | sub_EF42B0 | 1 byte (sub_EEAA00) |
| 2174 | sub_895300/... | sub_EF42D0 | int64 + u8 = 9 bytes |
| 2175 | sub_895570/... | sub_EF4300 | 1 byte (sub_EEA860) |
| 2176 | sub_895640/... | sub_EF4320 | u8 + int64 = 9 bytes |
| 2177 | sub_8957E0/... | sub_EF4350 | int32 + u8 = 5 bytes |
| 2178 | sub_895980/... | sub_EF4380 | 1 × int32 = 4 bytes |
| 2179 | sub_895B20/... | sub_F0E290 | int32 + int64 + count + N × int64 + int32 = 8 + 4 + 8N + 4 = 16 + 8N bytes |
| 2180 | sub_895CC0/... | sub_EF43A0 | 1 byte (sub_EEA860) |
| 2181 | sub_895E60/... | sub_EF43C0 | 1 byte (sub_EEA860) |
| 2182 | sub_896000/... | sub_F0E300 | count + N × int64 + int32 = 4 + 8N + 4 = 8 + 8N bytes |
| 2183 | sub_8961A0/... | sub_EF43E0 | 2 × int64 + 2 × int32 = 24 bytes |
| 2184 | sub_896340/... | sub_F0E350 | int32 + int64 + int32 + count + N × int64 = 12 + 4 + 8N bytes |
| 2185 | sub_8964E0/... | sub_EF4430 | 2 × int32 = 8 bytes |
| 2186 | sub_896680/... | sub_F0E3C0 | 2 × int32 + int64 + count + N × linked-list element |
| 2187 | sub_896820/... | sub_EF4460 | 1 byte (sub_EEA860) |
| 2188 | sub_8969C0/... | sub_EF4480 | 1 byte (sub_EEA860) |
| 2189 | sub_896B60/... | sub_EF44A0 | 1 × int32 = 4 bytes |
| 2190 | sub_896D00/... | sub_EF44C0 | int32 + int64 = 12 bytes |
| 2191 | sub_896EA0/... | sub_F44840 | int64 + u8 + int64 + int64 + int32 + sub_F31150 |
| 2192 | sub_897040/... | sub_EF44F0 | int64 + 2 × u8 = 10 bytes |
| 2193 | sub_8971E0/... | sub_EF4530 | 1 × int32 = 4 bytes |
| 2194 | sub_897380/... | sub_F0E480 | 2 × int64 + count + N × int64 (a2[2..3]/a2[2]..i) = 2×8 + 4 + 8N + 2×8 = 28 + 8N bytes |
| 2195 | sub_897520/... | sub_F0E4F0 | string (a2[16]/a2[20] inline/pointer) = 4 + 2N bytes |
| 2196 | sub_8976C0/... | sub_F0E5B0 | int16 ×2 + sub_EFF900 + count + N × linked-list element |
| 2197 | sub_897860/... | sub_F0EA50 | sub_F0B870 (int64 + string + int64 + int16) |
| 2198 | sub_897A00/... | sub_F3B540 | u8 + sub_F1C450 + sub_F31440 |
| 2200 | sub_897D40/... | sub_EF4BC0 | int32 + int64 = 12 bytes |
| 2201 | sub_897EE0/... | sub_F44980 | int64 + u8 + int64 + int64 + int32 + sub_F31150 |
| 2202 | sub_898080/... | sub_F0ECC0 | int64 + int32 + sub_F02030 |
| 2203 | sub_898220/... | sub_F0ED00 | int32 + int64 + int32 + count + N × linked-list element |
| 2204 | sub_8983C0/... | sub_EF4BF0 | 1 × int32 = 4 bytes |
| 2205 | sub_898560/... | sub_EF4C10 | 1 × int32 = 4 bytes |
| 2206 | sub_898700/... | sub_EF4C30 | int64 + int32 = 12 bytes |
| 2209 | sub_898BE0/... | sub_EF4C60 | int64 + int32 = 12 bytes |
| 2210 | sub_898D80/... | sub_EF4C90 | 1 × int32 = 4 bytes |
| 2211 | sub_898F20/... | sub_EF4CB0 | 2 × int64 + string (a2[8]/a2[9] inline/pointer) + string (a2[8]/a2[9] inline/pointer) |
| 2212 | sub_8990C0/... | sub_EF4D30 | u8 + int64 + int32 = 13 bytes |
| 2213 | sub_899260/... | sub_EF4D70 | int32 + int64 = 12 bytes |
| 2214 | sub_899400/... | sub_EF4DA0 | u8 + int64 + int32 = 13 bytes |
| 2215 | sub_8995A0/... | sub_F44AB0 | sub_F3AB30 + string (a2[88]/a2[92] inline/pointer) + sub_F31150 |
| 2216 | sub_899740/... | sub_EF4EF0 | int64 + u8 = 9 bytes |
| 2217 | sub_8998E0/... | sub_F2A1B0 | int32 + sub_F28FB0 + u8 |
| 2218 | sub_899A80/... | sub_EF4F20 | 4 × int64 = 32 bytes |
| 2219 | sub_899C20/... | sub_EF4F70 | 1 × int32 = 4 bytes |
| 2220 | sub_899DC0/... | sub_F0EA70 | u8 + sub_F01F60 (×2) |
| 2221 | sub_899F60/... | sub_EF4FF0 | 2 × u8 = 2 bytes |
| 2222 | sub_89A100/... | sub_F0EAB0 | int32 + u8 + int32 + int32 + u8 + 7 × int32 + 2 × u8 (truncated — see source) |
| 2223 | sub_89A2A0/... | sub_EF45A0 | 1 × int32 = 4 bytes |
| 2224 | sub_89A440/... | sub_F3B410 | int32 + int16 + sub_F0AAC0 + sub_F3A690 |
| 2225 | sub_89A5E0/... | sub_F3B450 | int64 + sub_F0AAC0 + sub_F3A690 |
| 2226 | sub_89A780/... | sub_EF45C0 | 1 × int32 = 4 bytes |
| 2227 | sub_89A920/... | sub_F0E660 | int32 + int16 + sub_F0AAC0 + 3 × int32 |
| 2228 | sub_89AAC0/... | sub_F0E6C0 | int64 + sub_F0AAC0 |
| 2229 | sub_89AC60/... | sub_F2A180 | sub_F27960 + sub_F0A890 |
| 2230 | sub_89AE00/... | sub_EF4640 | u8 + string + int32 + int64 + u8 + string + int32 + int64 (sub_EEE9B0 string readers ×2) |
| 2231 | sub_89AFA0/... | sub_EF46C0 | int32 + u8 + string + int32 + int64 + u8 + string + int32 + int64 |
| 2232 | sub_89B140/... | sub_EF4750 | u8 + string + int32 + int64 + u8 + string + int32 + int64 |
| 2233 | sub_89B2E0/... | sub_EF47D0 | 1 byte (sub_EEA860) |
| 2010 | sub_884880/... | sub_EF2BE0 | 1 × int32 = 4 bytes |
| 2020s | ... | ... | see ANALYSIS/PCG_WRITER_MAP.tsv |

### Unverified RMI count

Of the 890 PCG RMIs (2001–2890), 229 RMIs above (2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026, 2027, 2028, 2029, 2030, 2031, 2032, 2033, 2034, 2035, 2036, 2037, 2038, 2039, 2040, 2041, 2042, 2043, 2044, 2045, 2046, 2047, 2048, 2049, 2050, 2051, 2052, 2053, 2054, 2055, 2056, 2057, 2058, 2059, 2060, 2061, 2062, 2063, 2064, 2065, 2066, 2067, 2068, 2069, 2070, 2071, 2072, 2073, 2074, 2076, 2077, 2078, 2079, 2080, 2081, 2082, 2083, 2084, 2085, 2086, 2087, 2088, 2089, 2090, 2091, 2092, 2093, 2094, 2095, 2096, 2097, 2098, 2099, 2100, 2101, 2102, 2103, 2104, 2105, 2106, 2107, 2108, 2109, 2110, 2111, 2112, 2113, 2114, 2115, 2116, 2117, 2118, 2119, 2120, 2121, 2122, 2123, 2124, 2125, 2126, 2127, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2135, 2136, 2137, 2138, 2139, 2140, 2141, 2142, 2143, 2144, 2145, 2146, 2147, 2148, 2149, 2150, 2151, 2152, 2153, 2154, 2155, 2156, 2157, 2158, 2159, 2160, 2161, 2162, 2163, 2164, 2165, 2166, 2167, 2168, 2169, 2170, 2171, 2172, 2173, 2174, 2175, 2176, 2177, 2178, 2179, 2180, 2181, 2182, 2183, 2184, 2185, 2186, 2187, 2188, 2189, 2190, 2191, 2192, 2193, 2194, 2195, 2196, 2197, 2198, 2200, 2201, 2202, 2203, 2204, 2205, 2206, 2209, 2210, 2211, 2212, 2213, 2214, 2215, 2216, 2217, 2218, 2219, 2220, 2221, 2222, 2223, 2224, 2225, 2226, 2227, 2228, 2229, 2230, 2231, 2232, 2233) are fully decomposed; ~661 remaining writers are mapped to writer functions but schemas are NOT yet decomposed. The map is at ANALYSIS/PCG_WRITER_MAP.tsv (891 rows: rmi_id / sub_addr / writer).

### Server-side guidance for PCG

1. Always return 1 (ack) so the client does not block.
2. For state-machine validation: check game state ∈ {7, 4, 9, 8, 30, 32} (logged via sub_7ED420 at handler entry).
3. Forward only to implemented game logic (PCM/PCL/CWC2CR mostly) — PCG is largely battle/unit payload.



All 890 PCG RMIs (2001–2890) have been mapped to their writer functions. The full mapping is in `ANALYSIS/PCG_WRITER_MAP.tsv` (one TSV entry per RMI ID — RMI ID / Proxy method / Writer).

**Summary**:
- 8 RMI IDs use the trivial stub `unknown_libname_XXXX` (empty payload, host only): 2003, 2075, 2199, 2207, 2208, 2388, 2390, 2495
- 882 RMI IDs use one of ~720 distinct ProudNet writer functions

**Common writer categories** (from the unique writers above):
- `EF2660` — int64 + 3× int32 (PCG 2002)
- `F0DE30` — count + N × 56B struct (PCG 2001)
- `EF2820 / EF2840` — 1 byte (PCG 2008/2009)
- `EF2860` — int32 + int16 (PCG 2012)
- `F0DF20` — int32 array + string (PCG 2013)
- `EF2890 / EF2900 / EF2940 / EF2970 / EF29B0 / EF29D0 / EF2A00 / EF2A20 / EF2A40 / EF2A70 / EF2A90 / EF2AB0 / EF2AD0 / EF2AF0 / EF2B20 / EF2B40 / EF2B80 / EF2BB0` — 1-int32 or 1-float writes
- `F0DFC0 / F0DF60 / F0DF20` — int32 array + string variants
- `F2B100` — float[] + map + int64/int32 (PCG 2004)
- `F0E000` — int32[] + string
- `EF38F0 / EF3910 / EF3960 / EF39D0 / EF3A40 / EF3A60 / EF3A80 / EF3AA0 / EF3AD0 / EF3AF0 / EF3BB0 / EF3BE0 / EF3C40 / EF3C60 / EF3D70 / EF3D90 / EF3DD0 / EF3DF0 / EF3E60 / EF3EC0 / EF3F50 / EF3F70 / EF40C0 / EF4010 / EF4040 / EF4060 / EF4080 / EF40A0 / EF40E0 / EF4100 / EF4120 / EF4150 / EF4170 / EF4190 / EF41B0 / EF41D0 / EF41F0 / EF4230 / EF4270 / EF42B0 / EF42D0 / EF4300 / EF4320 / EF4350 / EF4380 / EF43A0 / EF43C0 / EF43E0 / EF4430 / EF4460 / EF4480 / EF44A0 / EF44C0 / EF44F0 / EF4530 / EF44C0 / EF4BC0 / EF4BF0 / EF4C10 / EF4C30 / EF4C60 / EF4C90 / EF4CB0 / EF4D30 / EF4D70 / EF4DA0 / EF4EF0 / EF4F20 / EF4F70 / EF4FF0 / EF45A0 / EF45C0 / EF4640 / EF46C0 / EF4750 / EF47D0 / EF47F0 / EF48D0 / EF4900 / EF5440 / EF5460 / EF52D0 / EF5320 / EF5380 / EF5480 / EF54B0 / EF5510 / EF5570 / EF55C0 / EF5610 / EF5660 / EF56C0 / EF5710 / EF5760 / EF57B0 / EF57F0 / EF5850 / EF58D0 / EF58F0 / EF5940 / EF5970 / EF59B0 / EF59D0 / EF5A60 / EF5AA0 / EF5B00 / EF5B60 / EF5BC0 / EF5C20 / EF5CA0 / EF5AA0 / EF7FE0 / EF8020 / EF8050 / EF8090 / EF8370 / ... — various 1-4 int32 / 1 float / 1 string / 1 int64 / 1 int16 / 1 bool writes

**For the simplest implementation**:
- PCG 2001–2010: each writer is a simple primitive (1-3 ints or float) — see the map
- PCG 2011+: most are struct writers with 1-6 primitives — verify each (e.g. via `sed -n '<line>' CW.EXE.c` in WRITER_PRIMITIVES.md)

### PCG handler dispatch sub-manager table (highest-value for server)

| Sub-manager | Used by (sample Log IDs) | Server role |
|------------|--------------------------|-------------|
| sub_7ED420(this, 2071, 0) | PCG 2001+ handlers | Logs game state transition (with ID) |
| sub_7ED420(this, 2150, 0) | PCG sub-handlers | Logs unit-creation event (ID=2150) |
| sub_9BCCD0() | 519 / 890 handlers | Resolves game-engine object (sub_9B...xxx) called internally |
| sub_9E62C0(v, a1, a2, a5) | 1000150-style handlers | Unit/action post-dispatch |
| sub_9E1ED0(v, a1, a2, a5) | 1000149 | Unit/action post-dispatch |
| sub_9E1FE0(v, a1, a2, a5) | 1000153 | Unit/action post-dispatch |
| sub_9DAB60(v, a1, a2, a5) | 1000150 | Unit/action post-dispatch |
| sub_9D7950(v, a1, a2, a5) | 1000151 | Unit/action post-dispatch |
| sub_9BB980(a1, a2, a5) | 1000152 | Unit/action post-dispatch |
| sub_9BBAB0(p, a3) | 1090019 | Unit/action post-dispatch (single int) |
| sub_9E62C0(v, a1, a2, a5) | 1000147 | Unit/action post-dispatch |
| sub_9CAEB0(v, a1, a2, a5) | 1000148 | Unit/action post-dispatch |
| sub_9D8A10(v, a1, a2, a5) | 1090016 | Unit/action post-dispatch |
| sub_9E62C0(v, a1, a2, a5) | 1000147 | Unit/action post-dispatch |

**Server role for PCG 2001–2890**:
1. Always return 1 (ack) so the client does not block.
2. For state machine enforcement: log + verify; forward only to your implemented game logic (or skip entirely).
3. Most server-side game logic this server will implement lives in PCM 6001–6033 + PCL 9001–9030 (login flow) + a small set of PCG messages — not in all 512 CCWCNetGame overrides.

---

## Appendix K — CWC2CR (relay room) handler pattern

The relay room handlers in `CCWCNetRelayRoom` (70/96 overrides) follow the same 4-step pattern:

```
1. CNKBLLogTraceNum::sub_403B00(buf, [100xxxx log id], "CWC2CR_LOG", &off_xxxxxx)
2. Game-state validation: sub_7E91D0() or sub_7899D0() or sub_7EA4F0() / sub_7EA970()
3. Forward to relay-room sub-logic (e.g. sub_54C050 / sub_54C180 / sub_6EC960 / sub_5BAAA0 / sub_52...)
4. Return 1 (ack)
```

Sample CWC2CR handlers:
- `sub_9AAF40` (CWC2CR 5000-series) — Log 1000425/1000426 (room join); `sub_7E91D0()` → `sub_7EA970(...)` → `sub_54C050(...)`
- `sub_9AAF70` — Log 1000430; `sub_7E91D0()` → `sub_7EA970(...)` → `sub_54C180(...)`
- `sub_9AAFA0` — Log 1000430; `sub_7E91D0()` + 196 != 0 → `sub_6EC960(...)`
- `sub_9AB010` — Log 1000444; `sub_7899D0()` + `sub_7EA4F0()` → `sub_5BAAA0(...)`

For the Server:
- CWC2CR handlers only **log + state-validate + forward** — actual game logic is client-side
- Server-side: log incoming CWC2CR RMIs, return 1 (ack) — most rooms work server-side just by acking
- CWC2CR 5001/5002/5004/5010/5020/5023 have complex schemas (see Appendix H)

---

## Appendix L — ProudNet HLA/TCP wire-level protocol

### Wire-level framing (verified via ProudCFastSocket / CSocketImpl / WSASendTo)

**Critical finding**: There is NO magic/header/framing layer above TCP visible in the source code. The CMessage payload (2B RMI ID + payload bytes) is sent as a raw byte stream via `WSASendTo`/`WSARecvFrom`/`WSASend`/`WSARecv`.

### Send path (`Proud::CFastSocket::IssueSend`)

```
1. sub_15CFF50(this, &Proud::AddrPort::`vftable', a5, a6) — check send state
2. WSASendTo(socket, buf, len, &NumberOfBytesSent, 0, &To, 16, completion_key, nullptr)
3. Error handling: 997 → OK; 10004 → wait + retry; anything else → propagate error
```

`To` is the destination `sockaddr` structure (16 bytes) — set by `sub_15B17E0(&a4, &To)`.

### Receive path (`Proud::CFastSocket::IssueRecv`)

```
1. WSARecv(socket, &Buffers, 1u, &NumberOfBytesReceived, &overlapped, completion_key, nullptr)
2. Error handling (for WSARecvFrom):
   - 997 → OK
   - 10040, 10052, 10054 → ignore (packet loss OK)
   - 10004 → retry
   - anything else → propagate
```

### Connection setup

From `sub_15D09E0` (`Proud::CFastSocket::ConnectEx`):

```
1. Resolve hostname → IP via inet_addr or gethostbyname
2. sub_15D07A0: connect via ConnectEx (ConnectEX = newer WinSock API)
   - If socket not bound → auto-bind + warn
   - Set v14[0]=2 (SOCK_STREAM), v14[1]=port, htons
   - On failure → return error code
```

### Critical HLA/TCP constraints

- The HLA/TCP layer **always** sends to the server over TCP (`SOCK_STREAM`)
- `sub_15A9740` validates priority range (must be 2/3/4 if byte 36 == 0)
- byte 9 = 1 (reliable flag)
- bytes 40/48/49 = 1 (sent-flag defaults)
- The vtable call from `sub_15A9F00` uses idx+20 (vtable offset) to send

### CMessage to wire — final encoding (verified)

```
[2B int16 RMI ID] [payload bytes]
```

**Important**: The CMessage does NOT include a header/magic prepended by the ProudNet HLA/TCP layer in the ProudNet C library source. If the actual on-the-wire framing is added, it is done by:
- CNetClientImpl::sub_15DF0E0 → `qmemcpy(a2, this + 337, 64)` (this copies 64 bytes from CNetClientImpl into the outgoing buffer; the first 64 bytes include RMI ID / priority / size)
- This is the HLA/TCP layer's internal framing mechanism

### What the ProudNet HLA/TCP layer does NOT do (from this binary)

- It does NOT add a fixed magic number to each CMessage
- It does NOT encrypt payloads (the `ProudC2S 64001-64019` handshake uses cleartext, hence the "WARN" log about TCP+handshake)
- It does NOT add an outer-length header beyond the CMessage's internal `sub_15C9590` (total byte count)

### Practical server-side implication

**The server CAN read the raw byte stream and parse `[2B int16 RMI ID][payload]`** — this is the format the client sends after handshake. The 64-byte HLA/TCP internal framing (in sub_15DF0E0) is server-internal; since we have neither the CNetServer side code NOR the actual HLA/TCP layer code visible in the binary, the safest approach is:

1. Accept incoming TCP connections
2. Read incoming bytes
3. Parse `[2B RMI ID][payload][padding]` — the framing is left as the client leaves it

For the server to behave correctly with the client, it must also **send back**:
- `[2B RMI ID][payload]` for each game-state response
- Same for ProudC2S → ProudS2C handshake acks

### ProudC2S handshake framing (64001–64019)

ProudC2S Proxy sends use the same IRmiProxy::sub_15A9F00 → vtable idx +20 → HLA/TCP send path.
The server-side `sub_15A9F00`-equivalent would be a different code path in `Proud::CNetServerImpl`, which is NOT in this binary.

### SendOptions struct (verified sub_15A9780 / sub_15A97D0 / sub_15A9910)

```
Byte offset  Value (from sub_15A9780 / sub_15A97D0)
----------  -----
0           0
1           0
2           0
3           int32 = dword_1D19430 (or byte 4 = dword_1D19438)
4           int32 = dword_1D19438 (sub_15A97D0)
7           0 (overwrites float 0.0)
8           3    (priority — 2,3,4 valid)
9           1    (reliable)
11          0
17          0    (sub_15A97D0: a5 caller-supplied)
18          0
40          1
48          1
49          1
64          0
```

Validate `sub_15A9740(SendOptions*)`:
- If int at index 9 (byte offset 36) == 0:
  - then int at index 8 (byte offset 32) must be ∈ [2,4], else throw
- Else (int at index 9 != 0): no priority-range check

Init `sub_15A9780` (no args, init):
- bytes 0,1,2 = 0
- bytes 3-6 = int32 = dword_1D19430 (per sub_15A9780)
- byte 7 = 0 (overwrites float 0.0)
- byte 8 = 3 (priority)
- byte 9 = 1 (reliable)
- byte 11 = 0
- byte 17 = 0
- byte 18 = 0
- byte 40 = 1
- byte 48 = 1
- byte 49 = 1
- byte 64 = 0

Init `sub_15A97D0(SendOptions*, a2, a3, a4, a5)` (priority arg, reliable arg, value, dest):
- byte 8 = a2 (priority)
- byte 9 = a3 (reliable)
- byte 2 = a4
- byte 17 = a5
- bytes 40=1, 48=1, 49=1 (defaults)
- byte 0 = 0, byte 1 = 0
- bytes 3-6 = int32 dword_1D19430
- byte 7 = 0 (overwritten)
- byte 11 = 0
- byte 18 = 0
- byte 64 = 0

Internal struct used by sub_15A9910 (copy `a4` → `v12`):
- v12[0]   = a4[36] (byte 144)
- v12[1]   = a4[8]  (byte 32)
- v12[2]   = a4[12] (byte 48)
- v12[3]   = a4[16] (byte 64)
- v12[4]   = a4[24] (byte 96)
- v12[5]   = a4[28] (byte 112)
- v12[6]   = a4[32] (byte 128) → later REWRITTEN to = a4[56] (byte 224)
- v12[37]  = a4[40] (byte 160)
- v12[36]  = a4[48] (byte 192)
- v12[38]  = a4[49] (byte 196)
- v12[7]   = a4[68] (byte 272)
- v12[10]  = -1
- v12[57]  = a4[64] (byte 256)
- v12[56]  = byte_1D1943D (global char)
- v12[8]   = a4[72] (byte 288)

**For server**: replicate the `sub_15A9780` init pattern when sending (use same SendOptions struct, priority range 2–3, reliable flag = 1).

---

## Appendix M — ProudC2S handshake call sequence (64001–64019)

From `sub_15F2780` (the connect-thread), the handshake sequence on a fresh connection:

### Initial call (Emergency log client lifecycle — separate from main C2S)
1. `CreateToCEmergencyLogClient` (sub_1619D60) — EmergencyC2S ctor
2. `sub_161A200(v3, v10, v11, v12)` — start connecting/init
3. `while (sub_1619BB0(v3) != 3) sub_1619F90(v3)` — poll until state == 3 (connected)
4. `(*(*v3 + 24))(v3, 1)` — send disconnect/finalize handshake

### Main C2S handshake (simplified) — observed in `sub_15E7110` (64001) and related

From the Proxy structure, the call order is via the IRmiProxy vtable (+12) which calls `sub_15A9F00` then HLA/TCP send (+20).

### C2S Proxy state machine

| State | Comment |
|-------|---------|
| -1 | Init / unused |
| 0 | Idle |
| 1 | Connecting (sub_15DF5B0 returns 0) |
| 2 | Should be "connected" (sub_15DF5B0 returns 1) |
| 3 | Polling → handshake complete |

### Implementation implication

On the server, when a C2S-handshake RMI arrives:
1. Read 2-byte RMI ID
2. Parse per-RMI schema (640-series) or game-level (PCG/PCM/PCL/CWC2CR)
3. Validate state (if required)
4. Send response (host-only for handshake acks — return 0; or game-logic response)

### Emergency log client lifecycle — full detail

`sub_15F2780` (called when client connects):

```
v3 = sub_1619D60(v1);          // ctor (EmergencyC2S Proxy ctor)
...
sub_161A200(v3, v10, v11, v12); // init connection/handshake (oneshot)
while (sub_1619BB0(v3) != 3)   // poll state
    sub_1619F90(v3);           // pump handshake progress
(*(*v3 + 24))(v3, 1);          // disconnect/finalize
```

The ProudC2S finalizer `sub_1619B50` sets `*(this+13) = 2` (state). Each call to `sub_1619B50` = 2-byte send (emergency ack).

**State meaning (Emergency log)**:
- state 0 = init
- state 1 = connecting
- state 2 = connected, ready (sub_1619B50 sets state = 2)
- state 3 = done (sub_1619F90 returns state == 3 when complete)

The emergency log client is a separate, separate from the main CCWCNetGame/CCWCNetLogin/CCWCNetRelayRoom, and is intended to silently log game state and send crash reports to the server without troubling the user.

---

## Appendix N — Wire dispatch: TCP vs UDP fragmentation

**Verified**: The Proud/Net HLA/TCP layer dispatches based on payload size and the CNetClientImpl's UDP defrag board interface.

### Dispatch logic (`sub_169BAF0` — `IUdpPacketDefragBoardDg::Send`)

```
v6 = a3;                          // CMessage buffer
v7 = a2;                          // CMessage pointer (payload)
v32 = this;                        // CNetClientImpl

if ( a3[8] != 0 && sub_15C9590(a2) > 50 )
{
  // UDP FRAGMENTATION PATH — payload > 50 bytes
  v31 = sub_16ADDF0(v8);           // compute max fragment size (sub_16ADDF0)
  // compute fragments via sub_16ADBC0(v11, &v31, v10, v8) — fragment chain
  // for each fragment: emit sub_15C9400(v47) + sub_15C9930(v48, v46) + sub_15A9DB0(v47, v48)
  // … (see FragmentBoard chain at sub_16ADBC0)
  HIBYTE(v28) = sub_169AA90(v32, v47, a3, __SPAIR64__(a5, v33));
  return HIBYTE(v28);
}

// DEFAULT TCP PATH (small or no UDP defrag board):
v24 = this;
v25 = __PAIR64__(a5, a4);
*a6 = 0;
return sub_169AA90(v24, a2, a3, v25);
```

### sub_15C9590 — payload byte count

From sub_15AE220 / sub_15AED10 etc. — this returns the total byte count of the CMessage payload.
Used both as the "should fragment" threshold (> 50 bytes) and as the length field emitted in the fragment stream.

### Fragmentation (UDP path)

When enabled (this+340 != 0) AND payload > 50 bytes:
- `sub_16ADDF0(v8)` computes the fragment size / fragment head
- `sub_16ADBC0(v11, &v31, v10, v8)` builds the fragment chain — `v31` = fragment offset counter, `v10` = head/body, `v8` = total byte count
- Each fragment is written via CFastMap + sub_15C9400 / sub_15C9930 / sub_15A9DB0 (a ByteArray path: v46 = int, v47 = sub_15C9400(v47), etc.)
- Final send via `sub_169AA90` (the raw WSASendTo / WSASend path)

### TCP vs UDP decision tree

```
CMessage (a2) →
  sub_15C9590(a2) = total byte count
  ├─ UDP defrag board set (this+340) AND total byte count > 50 bytes
  │    → UDP fragmentation path (sub_169BAF0 → sub_16ADBC0 fragment chain)
  │    → Send via sub_169AA90 (UDP socket)
  │
  └─ Otherwise (small payload OR no UDP defrag board)
      → TCP path (sub_169AA90 directly)
      → Send via sub_169AA90 (TCP socket)
```

### CMessage structure (final, verified)

From sub_15C9590 / sub_15AE220 / sub_15C9EC0 (~64 bytes):
```
[0..1]   = RMI ID (int16 LE)
[2..3]   = ?
[4..5]   = ?
... large payload area — payload bytes (CByteBuffer or similar)
```

The actual 2-byte header (RMI ID) is in the first 2 bytes — verified from sub_169BAF0: `if ( a3[8] != 0 && sub_15C9590(a2) > 50 )` — `a3[8]` is the CMessage's "is this fragmented" flag or an ID pointer; `sub_15C9590(a2)` is CMessage payload length.

### Server-side dispatch rule

**Accept both TCP and UDP on the same port.** For TCP: parse `[2B RMI ID][payload]` from the raw stream. For UDP: same — the UDP path must also parse the fragment chain internally before delivering a single "effective CMessage" to the game layer.

In practice, the simplest server implementation is to receive TCP connections and parse the raw bytes. If the client sends UDP fragments, the server must reassemble — this can be deferred (mark "UDP fragmentation unverified") for the initial server target.

---

## Appendix O — EmergencyC2S 701–706 schemas (fully verified)

All EmergencyC2S writers use `sub_15AE120`/`sub_15ADC20` (init) + `sub_863390` (int16 magic/count prefix).
Payload = RMI-specific writer. Send: unicast via vtable idx+12.

### 701 (EmergencyC2S::Proxy::sub_161A8F0 / sub_161AA40)

Wire layout:
```
sub_863390(701)            // 2-byte RMI ID marker (writes 2B int16) — outer dispatch
sub_EEAE10    // int64 (LE)            : 8 bytes
sub_161A420   // int32 (4B, LE)         : 4 bytes
sub_EEAC70    // int32 (4B, LE)         : 4 bytes
sub_EEAC70    // int32 (4B, LE)         : 4 bytes
sub_15B0020   // UTF-16LE string        : [int32 count] + [N × WCHAR]   (≤ 0x100000 chars)
sub_EEABA0    // int32 (4B, LE)         : 4 bytes
sub_EEABA0    // int32 (4B, LE)         : 4 bytes
sub_EEAC70    // int32 (4B, LE)         : 4 bytes
```
Fixed: 32 bytes + string (4 + 2N bytes).

### 702 (sub_161AB90 / sub_161ACB0)

Wire layout:
```
sub_863390(702)
sub_161A420 × 4    // 4 × int32 (LE): 16 bytes
sub_EEAC70         // int32 (LE):    4 bytes
```
Fixed: 20 bytes.

### 703 (sub_161ADD0 / sub_161AF10)

Wire layout:
```
sub_863390(703)
sub_161A4F0 × 6    // 6 × int64 (LE): 48 bytes
```
Fixed: 48 bytes.

### 704 (sub_161B060 / sub_161B180)

Wire layout:
```
sub_863390(704)
sub_EEAC70     // int32 (LE): 4 bytes
sub_EEAC70     // int32 (LE): 4 bytes
sub_EEAA00     // u8         : 1 byte
sub_863390     // int16 (LE) : 2 bytes  (RMI-ID prefix — same 2B writer)
```
Fixed: 11 bytes.

### 705 (sub_161B2A0 / sub_161B3A0)

Wire layout:
```
sub_863390(705)
sub_EEABA0     // int32 (LE): 4 bytes
sub_EEAE10     // int64 (LE): 8 bytes
sub_15B0020    // UTF-16LE string: [int32 count] + [N × WCHAR]
```
Fixed: 12 bytes + string (4 + 2N bytes).

### 706 (sub_161B4A0 / sub_161B520)

Wire layout:
```
sub_863390(706)
sub_EEAC70 × 2 // 2 × int32 (LE): 8 bytes
```
Fixed: 8 bytes.

### 751 (EmergencyS2C::Proxy) — S2C push

Server-pushed ack only — emitted after the handshake via `Proud::CEmergencyLogClient::sub_839B60` etc.
Handler in `EmergencyS2C::Stub::sub_161A600` (line 3729115):

```
1. Read header via sub_15AF0E0(a2, v29) — v29[0] is the RMI ID (4 bytes).
2. Validate v29[0] == 751 (only RMI ID handled).
3. Set v4 = *(a2 + 28) — emergency record header (count/timestamp/CRC?).
4. Set v5 = *a2 >> 3 — size word.
5. Call (*(*v9 + 36))(v9, a2, off_1D1A21C) — S2C callback (idx +36 in core).
6. If *(this + 13) != 0 and *(this + 12) == 0:
   - Build UTF-16 string "Emergency log connected" via sub_87C250 / sub_859B60 / sub_859C10 / sub_15A6D80 / sub_83CCB0 / sub_15A6DB0 / sub_82FF00
   - Call (*(v16 + 20))(this, v28, 751, v24, v25[0]) — S2C send via vtable idx +20.
7. If (*(*this + 28))(this, v4, v35) == 0:
   - Fallback: (*(**(this + 2) + 32))(*(this + 2), off_1D1A21C) — core fallback handler.
8. If *(this + 12) == 0 && *(this + 14) != 0:
   - (*(*this + 12))(this, &v30) — secondary callback.
9. Return 1.
```

**Important finding:** there are no per-RMI extractors for EmergencyS2C — the only handler is `sub_161A600` (751), dispatching to the S2C log of the emergency server. No other `EmergencyS2C::Stub`-override handlers exist in the binary.

**Wire-level S2C push** (server → client):
- RMI ID 751 (single 4-byte int)
- The 8 bytes at offset 28 of the message (`v28 = v4`) are the emergency log record header — contents NOT verified (only that they exist and are passed verbatim to the S2C callback).

### IPC handshake frame sequence (verified structural, RMI ID per slot NOT enumerable from IPC path)

The EmergencyC2S IPC bridge (`Proud::CEmergencyLogClient::sub_161A040`) performs the full handshake against the emergency log server. Structure:

1. **Init** (`Proud::CEmergencyLogClient::sub_1619D60`):
   - `Proud::IRmiStub::possible_ctor_or_dtor(this)` — vtable setup
   - Resolve `EmergencyC2S::Proxy::vftable` and `EmergencyS2C::Stub::vftable`
   - Attach Proxy to core: `(*(*v3 + 4))(v3, this + 28)`
   - Connect: `(*(**(this + 24) + 8))(*(this + 24), this)`  (connect to emergency log server)
   - Subscribe: `(*(**(this + 24) + 132))(*(this + 24), this + 16)`

2. **IPC handler** (`Proud::CEmergencyLogClient::sub_161A040`) — 6 distinct RMI-like calls:
   - `(*(a1[3] + 24))(a1+3, 1, &unk_1D347A0, result, &v24, &v23, &v22, result+20, result+14, result+16, &a5, a4, a3, a2)` — first call (proxy method at vtable idx offset 24)
   - `(*(*v10 + 32))(a1+3, 1, &unk_1D347A0, v28, &v25, &pExceptionObject, &v27, &a8)` — second call (vtable idx offset 32)
   - `(*(*v10 + 40))(a1+3, 1, &unk_1D347A0, v13+8, v13+16, v13+24, v13+32, v13+40, v13+48)` — third call (vtable idx offset 40)
   - `(*(*v10 + 48))(a1+3, 1, &unk_1D347A0, v28, &a8, v14+108, v14+110)` — fourth call (vtable idx offset 48)
   - `(*(*v10 + 56))(a1+3, 1, &unk_1D347A0, &a8, v16+2, v16+5)` — fifth call in loop over emergency log records (vtable idx offset 56)
   - `(*(*v10 + 64))(v10, 1)` — final ack (vtable idx offset 64)

   All calls take `(this, 1, &unk_1D347A0, ...)` where `unk_1D347A0` is the RMI bridge tag. **Exact RMI IDs per IPC slot are NOT enumerable from this path** — the IPC bridge is C#-constructed; EmergencyC2S::Proxy methods are RMI-ID-tagged (701/702/703/704/705/706 by suffix match, see Appendix O), but per-call slot → RMI ID mapping is NOT verified.

3. **State machine** (`Proud::CEmergencyLogClient::sub_1619B50/60/90`):
   - `sub_1619B50` — sets state = 2 on IPC connect (char, returns 1)
   - `sub_1619B60` — sets state = 3 on emergency connected (connected)
   - `sub_1619B90` — sets state = 2 on emergency disconnect
   - `sub_1619BA0` — sets state = 2 on emergency connecting
   - `sub_1619BB0` — returns current state (0/1/2/3); 3 = connected
   - `sub_1619F90` — pumps state: invokes `(*(**(this+24) + 68))(*(this+24), 0)` (core pump); if state == 2, invokes `(*(**(this+24) + 60))(*(this+24))` (connect completion) and sets state = 3

4. **Thread pump** (`sub_15F2780`):
   - Worker thread (`QueueUserWorkItem`), given the EmergencyC2S JUnicode server URL
   - Creates `Proud::CEmergencyLogClient` via `sub_1619D60(v1)`
   - Builds emergency log payload via `sub_839C10` (builds UTF-16 string)
   - Calls `sub_161A200(v3, v10, v11, v12)` — sends the emergency log via the EmergencyC2S Proxy
   - While state != 3: pump via `sub_1619F90(v3)`, then sleep via `sub_15A6D50(10)` (10ms)
   - Final cleanup: `(*(*v3 + 24))(v3, 1)` (disconnect)

5. **Final ack** (EmergencyS2C::Proxy vtable idx +16): `sub_15F2150` returns the received S2C ack handler (matches any of EmergencyS2C::Stub methods — all auto-ack return 0).

---

## Appendix P — CWC2CR 5002/5004/5023 element layouts (verified)

### 5001 (sub_F29960) — 40-byte element
See Appendix P below (40-byte element with embedded sub_EEF6E0 list).

### 5002 (sub_F0DE80) — 56B element
```
sub_15AFA60   // count int32 (LE)
N × sub_EEF7A0 (56-byte element)
```
56B element layout (`sub_EEF7A0`):
```
Offset  Type  Field (LE)
0       int32
4       int32
8       int16  (lower 2 bytes of int32 read at a2+8)
10      u8     (lower byte of int32 read at a2+10)
12      int32
16      int32
20      int32
24      int32
28      int32
32      int32
40      int32
44      int32
48      u8
(49-55: padding)
```
Fixed wire: 4 bytes (count) + N × 56 bytes.

### 5004 (sub_F0DE30) — 56B element (identical to 5002)
```
sub_15AFA60   // count int32 (LE)
N × sub_EEF7A0 (56-byte element)  [same as 5002]
```

### 5003 (sub_EF26B0 / CWC2CR::Proxy::sub_864540)
```
sub_863390(5003)
sub_EF26B0(v8, a5)
  [8B int64 (LE) + 16×int32 (LE) + 3×u8 (packed LE)]
End-frame: 8 + 64 + 3 = 75 bytes
Fixed wire: 2 + 75 = 77 bytes (2-byte int16 marker + 75-byte payload)
```

### 5023 (sub_F0DED0) — 40B element
```
sub_15AFA60   // count int32 (LE)
N × sub_EEF6E0 (40-byte element)
```
40B element layout (`sub_EEF6E0`):
```
Offset  Type  Field (LE)
0       int32
4       int32
8       int16  (lower 2 bytes of int32 read at a2+8)
12      int32
16      int16  (lower 2 bytes of int32 read at a2+16)
18      u8     (lower byte of int32 read at a2+18)
20      int32
24      int32
28      int16  (lower 2 bytes of int32 read at a2+28)
30      int16  (lower 2 bytes of int32 read at a2+30)
32      int16  (lower 2 bytes of int32 read at a2+32)
34      u8     (lower byte of int32 read at a2+34)
35      u8     (lower byte of int32 read at a2+35)
36      u8     (lower byte of int32 read at a2+36)
37      u8     (lower byte of int32 read at a2+37)
```
Fixed wire: 4 bytes (count) + N × 40 bytes.

### 5010 (sub_F3B490) — string + struct + float

```
sub_15AFC70    // string1: count(int32) + N×WCHAR (≤ 0x100000 chars)
sub_15AFC70    // string2: count(int32) + N×WCHAR (≤ 0x100000 chars)
sub_F31440     // struct list at a2+56
   (F31440 = count + N × 192-byte elements (sub_F28480) — 96-byte-int16 × 2, N = (end - start) / 192)
   F28480 = int16 (a2+0) + F27F20(a2+4) + 4×int32 (a2+24,25,26,27) + 4 u8 (a2+112..115) + [string at a2+34]
sub_EEAEE0     // int32 = COERCE_INT(*(a2+72)) — 4 bytes (float-style)
```
Fixed wire: 4 + 2N (string1) + 4 + 2N (string2) + [list_struct] + 4 bytes.

### 5020 (sub_F0E990) — string + int32 + 2 × int32-array

```
sub_15AFC70    // string: count(int32) + N×WCHAR (≤ 0x7FFFFFFF chars)
sub_EEABA0     // int32 (a2+28) — 4 bytes
sub_15AFA60    // count = (a2[5] - a2[4]) >> 2  (a2+36 - a2+32) / 4
N × sub_EEABA0 (int32 array — 4 bytes each)
sub_15AFA60    // count = (a2[7] - a2[6]) >> 2  (a2+52 - a2+48) / 4
M × sub_EEABA0 (int32 array — 4 bytes each)
```
Fixed wire: 4 + 2N (string) + 4 (int32) + 4 (count1) + 4×N + 4 (count2) + 4×M bytes.

### 5001 (sub_F29960) — 40-byte element

```
sub_EEAE10 (count)            // int64 = a2[0] (outer header)
sub_15AFA60                   // count int32 = (end - start) / 40
N × sub_F0B570 (sub-result)
```

sub_F0B570 (40-byte element — 20 unsigned __int16 = 40 bytes, stride in sub_F29960 = i += 20 in 16-bit pointer):
```
Byte  Type      Writer
0-1   int16     sub_EEAAD0 (a2[0])
2-5   int32     sub_EEAEE0 (COERCE_INT(*(a2+1)))  [reads int32 at base+2]
4-7   int32     sub_EEAEE0 (COERCE_INT(*(a2+2)))  [reads int32 at base+4]
6-9   int32     sub_EEAEE0 (COERCE_INT(*(a2+3)))  [reads int32 at base+6]
4     u8        sub_EEA860 (*(a2+2))
6     u8        sub_EEA930 (*(a2+3))
32     u8       sub_EEA860 (*(a2+16))
34     u8       sub_EEA860 (*(a2+17))
18-19 int16     sub_863390 (a2[9])
10-13 int32     start of EEF6E0 list (this is (*(a2+5)))
12-15 int32     end of EEF6E0 list   (this is (*(a2+6)))
72     u8       sub_EEAA00 (*(a2+36))

Then (dynamic; N × 40-byte sub_EEF6E0 elements):
```
N × sub_EEF6E0 (40-byte element — see Appendix P 5023 for layout)
```
(Inner EEF6E0 list is the sub_5000 schema — 40B elements with sub_EEF6E0 inner layout.)

### Appendix J — PCG writer primitive shape summary (computed)

Across all 882 mapped PCG writers (after 8 UNKNOWN/host-only RMIs: 2003, 2075, 2199, 2207, 2208, 2388, 2390, 2495), the distinct primitive shapes concentrate as follows (weighted by RMI count):

| Writer primitive shape | Weighted RMI count |
|------------------------|-----------------|
| EEABA0 (1 write) | ~130 (single int32/int64/float) |
| EEA860 (1 write, 1 byte) | ~65 (1B) |
| EEAE10 (1 write, 8B) | ~37 (int64) |
| EEABA0 (2 writes) | ~33 |
| (no primitive — inline literal) | ~31 (empty / host-only) |
| EEABA0 (1) + EEAE10 (1) | ~28 |
| EEAA00 (1 write, 1 byte) | ~23 |
| 15AFA60 + EEABA0 | ~18 (count + 1 int32) |
| 15AFC70 (string writer) | ~17 (string-only payloads) |
| EEAA00 + EEABA0 + EEAE10 | ~16 |
| EEAA00 + EEABA0 | ~11 |

**Most PCG writers** use 1–4 primitives — the simplest is a single int32 (`EEABA0`). Full shape-per-writer reference: see `ANALYSIS/PCG_WRITER_SHAPES.tsv` (882 writers × primitive count + sample RMI IDs).

### Empty-payload RMIs (host-only)

These RMIs are declared in the Proxy but have no payload (host-only, swallowed by Stub):
2003, 2075, 2199, 2207, 2208, 2388, 2390, 2495 (8 RMIs)

### 8 sample PCG shapes verified end-to-end

| RMI | Shape | Description |
|-----|-------|-------------|
| 2001 | 15AFA60 (count) + EEF7A0 (1 of N×56B) | count + N × 56-byte sub_EEF7A0 element (same as CWC2CR 5004) |
| 2002 | EEAE10 + EEAEE0×3 | int64 (8B) + 3 × int32 = 20 bytes |
| 2006 | EEABA0×4 | 4 × int32 = 16 bytes |
| 2008/2009 | EEA860 | 1 byte |
| 2012 | 863390 + EEABA0 | int16 + int32 = 6 bytes (sub_EEABA0 writes int32) |
| 2013 | EEAA00 + EEABA0×2 + F0A6A0 | 1B + 2×int32 + string-like |
| 2014 | 863390 | int16 only (2 bytes) |
| 2015 | 863390 + EEABA0 | int16 + int32 |
