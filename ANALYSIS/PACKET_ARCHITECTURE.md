# Closers Packet Architecture — ProudNet Reverse Engineering

## Source
- `CW.EXE` (26,654,848 bytes, PE32, image_base `0x400000`, 5 sections: `.text`/`.rdata`/`.data`/`.tls`/`.rsrc`, size_of_image `0x198a000`)
- `CW.EXE.c` (98,815,862 bytes, 3,884,172 lines, Hex-Rays 9.5.0.261026, MSVC 2-14/net)

The client is a **Proud In Black** game built on the **ProudNet** networking library. There are no literal "opcode" packets. All wire messages are **RMI (Remote Method Invocation) messages** identified by a 16-bit **RMI ID**, wrapped in a custom `CByteBuffer`, and serialized by the library's CMessage writer functions.

---

## 1. The networking stack

```
┌─────────────────────────────────────────────────────────────┐
│  Game logic (CCWCGame etc.)                                  │
├─────────────────────────────────────────────────────────────┤
│  CCWCNetLogin / CCWCNetGame / CCWCNetMessenger /             │
│  CCWCNetRelayRoom   (INetClientEvent + IRmiStub + Proxy)     │
├─────────────────────────────────────────────────────────────┤
│  Proud::CNetCoreImpl / CNetClientImpl (TCP, HLA, P2P)        │
├─────────────────────────────────────────────────────────────┤
│  Proud CFastSocket (Winsock), TLS encryption                │
└─────────────────────────────────────────────────────────────┘
```

- The game connects to the login server at `LOGIN_ADDRESS.lad` → `127.0.0.1:1231` (already redirected to localhost).
- There is **no literal "opcode" in the client**. The wire protocol is the **ProudNet RMI protocol**.
- The library is a **TCP-based, message-based** stack. RMIs go over TCP via `Proud::CFastSocket::IssueSend`; **no magic/outer header is prepended — the CMessage is sent as raw bytes**. The reliable/priority selection is conveyed via the SendOptions struct (≥65-byte byte-typed buffer, priority range 2–3, reliable flag = 1), not via an outer framing byte. The HLA/TCP layer dispatches to the UDP fragmentation path when payload > 50 bytes and a UDP defrag board is attached to the CNetClientImpl (sub_169BAF0); the rest of the time the raw TCP path is used.

---

## 2. The RMI system

### 2.1 RMI identity
Each RMI is a 16-bit integer ID. `sub_863390(buffer, ID)` writes the ID as **int16 little-endian** as the first 2 payload bytes (`sub_841C50((v7+v8), &a2, 2u)`).

### 2.2 Proxy (client→server) vs Stub (server→client)

| Role | Class | Count (contiguous) | Ranges |
|------|-------|-------------------|--------|
| Proxy (client sends) | PCG | 890 | 2001–2890 |
| Proxy | PCM | 33 | 6001–6033 |
| Proxy | PCL | 30 | 9001–9030 |
| Proxy | CWC2CR | 96 | 5001–5096 |
| Proxy | ProudC2S | 19 | 64001–64019 |
| Proxy | ProudC2C | 4 | 65001–65004 |
| Proxy | EmergencyC2S | 6 | 701–706 |
| **Stub (client receives)** | PCG | 893 | 2001–2890 |
| Stub | PCM | 37 | 6001–6033 |
| Stub | PCL | 34 | 9001–9030 |
| Stub | CWC2CR | 100 | 5001–5096 |
| Stub | ProudS2C | 19 | 63001–63019 |
| Stub | ProudC2C | 8 | 65001–65004 |
| Stub | EmergencyS2C | 1 | 751 |

RMI ID ranges are **contiguous, no gaps** (verified via binary PE vftable + table dumps; see `RMI_CATALOG.md`). Proxy has ~2× Stub entries: each RMI ID has **2 Proxy overloads** (unicast + broadcast) and 1 Stub entry.

### 2.3 Send path (client → server)

Every RMI Proxy method follows the exact same code template (verified in `PCG::Proxy::sub_820340`-style methods, e.g. `CWC2CR::Proxy::sub_864130`):

```
sub_15AE120(v9);                 // zero the CByteBuffer descriptor (this[0..5]=0, this[24]=0)
sub_15ADC20(v9);                 // reset/reserve buffer
sub_863390(v9, ID);              // write int16 LE RMI ID (2 bytes)
<writer>(v9, args...);           // serialize payload (see writer primitives)
v7 = (*(*this + 12))(this, &a2, 1, a3, v9, off_XXXX[0], ID);   // IRmiProxy::Send
// cleanup: sub_15AD790(v10) — destroys byte array / release buffer
```

The Proxy vftable is:
- idx 0: `GetRmiID()` → offset `0x820340`
- idx 1: `GetRmiCount()` → `0x820350`
- idx 2: `sub_15A99D0`
- idx 3: **`Send`** → `sub_15A9F00` (called as `(*(*this + 12))(this, ...)`, i.e. vftable slot 3 = byte offset 12)
- idx 4: ctor `sub_82EDC0`
- idx 5+: per-RMI senders

### 2.4 Send signature (`IRmiProxy::sub_15A9F00`)

```
Send(hostIds, count, reliability, payload(ByteBuffer&), rmiIds, rmiId)
```

- `hostIds`: `Proud::HostID` pointer
- `count`: int (1 for unicast; N for broadcast)
- `reliability`: `SendOptions*` (a byte-typed buffer of ≥65 bytes; int32-indexed fields read via sub_15A9910 at indices 8, 12, 16, 24, 28, 32, 36, 40, 48, 49, 56, 64, 68, 72) — **not** a plain enum. The Proxy wrapper passes a `SendOptions*` pointer as the 3rd arg.
- `payload`: `ByteBuffer` descriptor (this[0]=0, this[1]=0, this[2]=0, this[3]=0, this[4]=0, this[5]=0, this[24]=0) behind which writers write
- `rmiIds`: array of int16 (RMI IDs)
- `rmiId`: int16 (the RMI being sent)

From `sub_15A9740(int *this)` (called with the SendOptions pointer): if `*(this+9)==0` (i.e. byte offset 36) then `*(this+8)` (byte offset 32) must be in range **2..4** (engine-level priority is rejected). Else the check is skipped.

`SendOptions` (the byte-typed struct at `CCWCNetGame +88` / `+168`, initialized by `sub_15A9780`):

| Bytes (in `_BYTE*`) | Field | Value (from `sub_15A9780`) |
|--------------------|-------|--------------------------|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | int ptr (dword_1D19430) | dword_1D19430 |
| 4 | int (dword_1D19438) | dword_1D19438 |
| 6 | 0 | 0 |
| 7 | float | 0.0 |
| 8 | 1 | 3 (`*(this+8)=3`) |
| 9 | 1 | 1 (`*(this+9)=1`) |
| 11 | 0 | 0 |
| 17 | (bool-ish) | 0 |
| 18 | (bool-ish) | 0 |
| 40 | 1 | 1 (`*(this+40)=1`) |
| 48 | 1 | 1 (`*(this+48)=1`) |
| 49 | 1 | 1 (`*(this+49)=1`) |
| 64 | 0 | 0 |

Note: `sub_15A97D0` is a modified variant (used for per-message SendOptions): takes (a2,a3,a4,a5) → sets `*(this+8)=a2`, `*(this+9)=a3`, `*(this+40)=1`, `*(this+48)=1`, `*(this+2)=a4`, `*(this+17)=a5`.

### 2.5 SendOptions priority check
`sub_15A9740`: if `*(int*)(this+36)==0`:
- `v1 = *(int*)(this+32)` must be **2 ≤ v1 ≤ 4**, else throw `"RMI messaging cannot have Engine level priority!"`
- `v1` is the RMI "priority" selector. Valid range is **2–4**.

### 2.6 RMI name tables
The `off_XXXX[0]` argument passed to Send is a **category name** (e.g. `"PCG"`, `"PCM"`) — the table element is a pointer to a `__int16*` WCHAR string. There are 1700+ entries per table; the name is not the actual RMI identity (the rmiId int16 in the payload is the real selector).

### 2.7 Stub (server→client) receive path

The client registers Stub handlers per RMI ID. `CCWCNetGame` registers PCG Stub overrides via the `CCWCNetGame::` vftable (binary-verified, 519/890 overrides) and PCM Stub (18/33 overrides). PCL (12/30), CWC2CR (70/96), PCM_Messenger (0/33) — see override map.

| RMI Stub | Overrides (CCWCNetGame) |
|----------|------------------------|
| PCG 2001–2890 | 519 / 890 |
| PCM 6001–6033 | 18 / 33 |
| PCL 9001–9030 | 12 / 30 (CCWCNetLogin) |
| CWC2CR 5001–5096 | 70 / 96 (CCWCNetRelayRoom) |
| PCM (Messenger) 6001–6033 | 0 / 33 |

Handler template (e.g. `CCWCNetGame::sub_8307F0` for PCG 2001):

```
1. CNKBLLogTraceNum::sub_403B00(...)   // log
2. Read payload via Proud::CInPacket / CMessage (sub_15AE3B0/sub_15AE3F0 etc.)
3. Game-state check (e.g. *(sub_7E91D0() + 80) GAME_STATE_ID in {7,4,9,8,30,32})
4. sub_7EA3E0 / sub_7EA2D0 / sub_7ECCA0 / sub_7ED420 — dispatch/forward to game subsystems
5. sub_7E8C90 / CNKBLLogTraceNum::sub_403B00(...)
```

---

## 3. CMessage / CByteBuffer

### 3.1 `sub_15AE120(buffer)` — zero the descriptor
Writes 0 to `this[0..5]` and `this[24]` (all zero). Effectively initialises an empty CMessage.

### 3.2 `sub_15ADC20(buffer)` — reserve/reset
Called right after `sub_15AE120`. From the proxy code, it is the "begin" step.

### 3.3 Writer primitives (all write to the ByteBuffer via `sub_841C50` + `sub_8602F0`)

| Function | Size | Type | Notes |
|----------|------|------|-------|
| `sub_EEA860` / `sub_EEAA00` / `sub_EEA930` | 1 | int8 / uint8 / bool | via `sub_841C50(buf+offset, &value, 1u)` |
| `sub_EEAAD0` / `sub_863390` | 2 | int16 / uint16 | `sub_863390` is the special **RMI ID writer** |
| `sub_EEABA0` / `sub_EEAC70` / `sub_EEAD40` / `sub_EEAEE0` | 4 | int32 / uint32 / float (bits) | `sub_EEAC70` also used for time/uint |
| `sub_EEAE10` / `sub_EEAFB0` | 8 | int64 / double | lo + hi (2× 4-byte writes) |
| `sub_15AFA60` | 4 | int32 count | used with arrays; writes int32 count |
| `sub_15AFC70` | `4 + 2*N` | string (UTF-16LE) | writes int32 count + `N` × WCHAR (UTF-16LE) |

Key composite writers:

| Function | Payload | Notes |
|----------|----------|-------|
| `sub_EF2660` | 8B + 4× 4B | used for PCG 2002 |
| `sub_EF27E0` | 4× int32 | used for some PCG |
| `sub_EF2820` / `sub_EF2840` | 1B | used for PCG 2008 |
| `sub_EF2860` | int32 + int16 | |
| `sub_F0DE30` | array of 56B structs | used for PCG 2001 — each struct = 56 bytes (0x38) |
| `sub_F2B100` | float[N] + map/struct + int64/int32 | used for PCG 2004 |
| `sub_F0E000` | int32 array + string | |
| `sub_F0E090` | map of (string, int32) | |

### 3.4 String encoding
Strings are encoded as: **int32 (count of UTF-16 code units)** then **N × WCHAR (UTF-16LE)**. Max length enforced: 0x100000 (1,048,576 chars). The writer is `sub_15AFC70`; the reader is the matching `sub_15AE120`-family.

### 3.5 `sub_863360` — string bytes writer
Used by the string writer; copies the UTF-16 buffer with the 2× factor (`2 * ArgList`).

---

## 4. RMI → Game mapping (server-side expectations)

The server must implement the following, based on the Proxy call sites and handler dispatch:

### PCG (game connection, 890 RMIs)
- Receives from the client: any of `PCG 2001–2890` (via `CCWCNetGame::sub_7EA...` dispatch).
- Sends to the client via the same ID space: e.g. `PCG 2001` (game-state notification, handler `sub_8307F0`), `PCG 2008`, `PCG 2002`, `PCG 2004`, …
- Game state stored at `CCWCNetGame+80` (`GAME_STATE_ID`). Valid states: `7, 4, 9, 8, 30, 32`.
- Singleton: `sub_7E91D0()` (game master) + `sub_82FA70()` (net game). `dword_1D1EF80` / `dword_1D1F054` are the singleton pointers protected by critical sections `dword_1D1EF7C` / `dword_1D1F050`.

### PCM (messenger connection, 33 RMIs)
- `PCM 6001–6033`; mostly used for server→client (messenger) with few client-initiated messages.
- Client-side `CCWCNetGame` registers PCM Stub overrides for 18/33 (e.g. 6002, 6003, 6005, 6007, 6009, 6011, … 6033). PCM_Messenger (Messenger singleton `sub_7E91D0`) registers 0/33.

### PCL (login, 30 RMIs)
- `PCL 9001–9030`; registered via `CCWCNetLogin` (12/30 overrides).
- Sub-flow in `CCWCNetLogin::sub_9A9AA0`/`sub_9A8D20` — login flow, logs `"Failed to connect server!"` via `sub_15ABF70`/`sub_15B1290`.

### CWC2CR (relay room, 96 RMIs)
- `CWC2CR 5001–5096`; registered via `CCWCNetRelayRoom` (70/96 overrides). Stub vftable = `CWC2CR::Stub::sub_9AAD70`.

### ProudC2S (internal handshake, 19 RMIs)
- `ProudC2S 64001–64019`; registered via `Proud::CNetClientImpl::C2SProxy`.
- `ProudC2S::Proxy::sub_15D5A60` returns the ID table (`unk_1D1CD58`), `sub_15D5A70` returns count (`dword_1D1CDA4` = 19).

### ProudC2C (P2P, 4 RMIs)
- `ProudC2C 65001–65004`.

### EmergencyC2S (6 RMIs, 701–706) — crash/error reporting
- `EmergencyC2S 701–706`; proxy methods `sub_161A8F0` (701, unicast) / `sub_161AA40` (701), `sub_161AB90` (702) / `sub_161ACB0` (702), `sub_161ADD0` (703) / `sub_161AF10` (703), `sub_161B060` (704) / `sub_161B180` (704), `sub_161B2A0` (705) / `sub_161B3A0` (705), `sub_161B4A0` (706) / `sub_161B590` (706).
- Client sends emergency reports via `Proud::CEmergencyLogClient` (inherits `EmergencyS2C::Stub`).
- Payload schema (701): `int64 a4` + `sub_161A420` (4B int) + int32(a6) + int32(a7) + string(a8) + int32(a9) + int32(a10) + int32(a11)
- Payload schema (702): `sub_161A420` ×4 + int32(a8)
- Payload schema (703): 6 × int64 (sub_161A4F0 each, 8 bytes; 48 bytes total)
- Payload schema (704): int32 + int32 + u8 (1 byte) + int16 (sub_863390, 2 bytes) = 11 bytes
- Payload schema (705): int32(a4) + int64(a5) + string(a6)
- Payload schema (706): int32(a4) + int32(a5)
- Stub side: only `EmergencyS2C 751` (1 RMI) with `sub_1619B50` handler; returns 0 (default).

---

## 5. Emergency/logged messages (log trace IDs seen)

| Log ID | Text |
|--------|------|
| 130000 | FIND LOGIN_ADDRESS FILE |
| 30002 | LOGIN_ADDRESS %s %d |
| 30179 | AuthManager Create Instance Failed!! |
| 30178 | %s |
| 1000303–1000307 | CCWCNetLogin Co/On/Connect/… events |
| 1000113 | %s |
| 1000197 | (CCWCNetGame room) |
| 1000306 | (login) NetloginConnected |
| 1000305 | (login) ConnectServer |
| 1000304 | Failed to connect server! [%s] |
| 10656 | GAME_STATE_ID |
| 30176 | ConnectRelay Failed!! |
| 20095 | CODE_TABLE_LOAD_FAIL |
| 30188 | CRC Changed!! %s |
| 30190 | CODE_TABLE_LOAD_FAIL |

---

## 6. Game singletons

| Singleton | Getter | Critical section | Storage |
|-----------|--------|-------------------|----------|
| Game master (CCWCGame) | `sub_7E91D0()` | `dword_1D1EF7C` | `dword_1D1EF80` |
| Net game (CCWCNetGame) | `sub_82FA70()` | `dword_1D1F050` | `dword_1D1F054` |
| Relay room | (in CCWCNetRelayRoom) | — | — |

`CCWCNetGame` (`sub_82FB10` layout, in `_DWORD` units):
- +0 INetClientEvent vftable
- +2 PCG Stub
- +6 PCM Stub
- +11 PCG Proxy
- +16 PCM Proxy
- +42 (reserved)
- +62 (reserved)
- +88 (SendOptions #1) — byte-typed buffer, ≥65 bytes
- +168 (SendOptions #2) — byte-typed buffer, ≥65 bytes

The game master (`sub_7E91D0()`) has `+80` = GAME_STATE_ID (used in `sub_8307F0` → valid states 7,4,9,8,30,32).

---

## 7. Proud TCP layer

- `Proud::CFastSocket` — TCP socket wrapper. Methods: `Connect`, `IssueRecv`, `IssueSend`, `Listen`, `AcceptEx`, `IssueSendTo`, `Bind`, `ConnectEx`, `EnableBroadcastOption`.
- `Proud::CNetClientImpl` — implements `IRmiHost`, `INetCoreEvent`, etc.; owns the `ServerAsSendDest` (`sub_15D89C0`).
- `Proud::CNetCoreImpl` — base of `CNetClientImpl`.
- `Proud::CEmergencyLogClient` — implements EmergencyS2C + INetClientEvent + INetCoreEvent.

The TCP/HLA handshake (ProudC2S) is handled internally — the client sends a 19-RMI internal handshake (64001–64019) and the server responds via ProudS2C (63001–63019). These RMIs are not user-visible; their payloads are internal to ProudNet.
