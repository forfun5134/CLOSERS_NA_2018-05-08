# Closers Game Flow — Login, Connect, State Machine

## 1. Login address (source of truth for server connection)

`LOGIN_ADDRESS.lad` (already redirected to local):

```ini
[LOGIN_SERVER_ADDRESS]
LOGIN_IP=127.0.0.1
LOGIN_PORT=1231
```

In `CW.EXE`, the address is read at startup via:
1. `GetCurrentDirectoryW(0x104u, Buffer)` → `Buffer \ LOGIN_ADDRESS.lad`
2. `FindFirstFileW(Buffer, &FindFileData)` — verify file exists (log 130000 "FIND LOGIN_ADDRESS FILE")
3. `GetPrivateProfileStringW(L"LOGIN_SERVER_ADDRESS", L"LOGIN_IP", …)` → `dword_1D0FD0C` (the IP)
4. `GetPrivateProfileIntW(L"LOGIN_SERVER_ADDRESS", L"LOGIN_PORT", v20[14], Buffer)` → `v21` (the port)
5. Log 30002 "LOGIN_ADDRESS %s %d"
6. `dword_1D2E034` set from `GetPrivateProfileIntW(L"LOGIN_INFO", L"USELOGIN", 0, Buffer)`
7. Web banner read from `L"DEV_CODE_ADDRESS", L"WEB_BANNER"`

## 2. Connect flow

```
main()
  → CNKBLMain CCWCMain ctor (a1+80 = Camera, a1+124 = CCWCCamera, a1+216 = 10.0 ...)
  → sub_7E91D0() (Game master singleton)
  → AuthManager create (sub_4402F0 → sub_43F050)
  → sub_FFF600 / sub_FFF580 / sub_FFF750 (init)
  → PrivateProfileIntW (PATCH VERSION)
  → LOGIN_ADDRESS load (above)
  → GameState init (a1+80..a1+280, a1+80 = 0)
  → CCWCNetLogin connect → ProudNet handshake
```

`CCWCNetLogin::sub_9A8D20` is the connect error handler — on failure, logs `"Failed to connect server! [%s]\n"` (from `sub_15B1290(&v17)`) and returns -1.

`CCWCNetLogin::sub_9A9AA0` (the real connect): calls `sub_15ABF70`, `sub_E8C160()`, `sub_E8C280`, `sub_83D7C0` with the login IP, then polls the connection (`*(this+49)`) looping on `(*(this+24)+52)` and `(*(this+24)+68)` (Connect/isConnected pattern).

Proud internal handshake:
- Client sends **ProudC2S 64001–64019** (19 RMIs) via `Proud::CNetClientImpl::C2SProxy`
- Server responds via **ProudS2C 63001–63019** (19 RMIs)
- Emergency handshake: **EmergencyC2S 701–706** (6 RMIs) → **EmergencyS2C 751** (1 RMI)

## 3. Game state machine

Game state at `*(sub_7E91D0() + 80)` (GAME_STATE_ID). States seen:

- `0` — not connected / init
- `2` — logged in (PCL 9001 handlers check `== 2` → `sub_A82320`)
- `3` — room create / battle (PCL 9002, 9003, 9004 handlers check `== 3`)
- `4` — server select confirmed (PCL 9003 handlers check `== 4`)
- `7` — unit create (PCL 9003, 9004 handlers check `== 7`)
- `9`, `8`, `30`, `32` — valid in PCG 2001 handler (`sub_8307F0`)
- `30`, `32` — also "valid states" for PCG 2001

Valid states checked in `sub_8307F0` (PCG 2001 handler): `7, 4, 9, 8, 30, 32`.

Valid states checked in PCL login handlers:
| handler | states |
|---------|--------|
| `sub_9A81D0` (PCL 9002?) | `2` |
| `sub_9A82E0` (PCL 9003?) | `3` |
| `sub_9A83F0` (PCL 9004?) | `3, 4, 7` |
| `sub_9A8520` (PCL 9005?) | `3, 7` |
| `sub_9A8640` (PCL 904?) | dispatch on return code |

Handler log pattern (seen in CCWCNetLogin/sub_9A81D0):
```
1. sub_403B00(v10, 1000308, &Read)   // log "<name>"
2. if (GAME_STATE_ID == N):
       sub_A82320() / sub_A72FE0() / sub_7E91D0()
       sub_7F82C0 / sub_7EE670 / sub_487830 / sub_487830
       return 1
3. else:
       log 10656 GAME_STATE_ID
       return 0
```

## 4. Game singletons (critically)

| Singleton | Getter | Critical section | Storage |
|-----------|--------|-------------------|----------|
| Game master (CCWCGame) | `sub_7E91D0()` | `dword_1D1EF7C` | `dword_1D1EF80` |
| Net game (CCWCNetGame) | `sub_82FA70()` | `dword_1D1F050` | `dword_1D1F054` |

`CCWCNetGame` (created by `sub_8303A0`, allocated 0x100 bytes):
- Layout (offsets in `_DWORD` units):
  - +0 INetClientEvent vftable (`&CCWCNetGame::vftable`, 4 bytes)
  - +2 PCG Stub vftable (`&CCWCNetGame::vftable`)
  - +6 PCM Stub vftable (`&CCWCNetGame::vftable`)
  - +11 PCG Proxy (`&PCG::Proxy::vftable`)
  - +16 PCM Proxy (`&PCM::Proxy::vftable`)
  - +42 (reserved)
  - +62 (reserved)
  - +88 (SendOptions #1) — 80 bytes (`sub_15A9780`)
  - +168 (SendOptions #2) — 80 bytes (`sub_15A9780`)

Per-caller `qmemcpy` 80 bytes from `sub_82FA70() + 88` into a temp buffer for `SendOptions` — this is the documented SendOptions struct used when calling Proxy methods.

## 5. Client network event handlers (INetClientEvent)

`CCWCNetGame` implements `Proud::INetClientEvent` + `Proud::INetCoreEvent`:

- `sub_82FC60` — receive data (called with (a1, a2, Src) → sub_11361F0() may forward)
- `sub_82FCE0` — receive room (called with (a1, a2, a5) → sub_9B05D0() room event)
- `sub_81FE10` / `sub_81FE20` — default `return 1`
- `sub_8303A0` — creator

## 6. Game-side log ids (key)

| ID | Message |
|----|---------|
| 10656 | GAME_STATE_ID |
| 1000113 | %s (CCWCNetGame generic) |
| 1000197 | (CCWCNetGame room) |
| 1000303 | Login Connect |
| 1000304 | Failed to connect server! [%s] |
| 1000305 | (Connect ok) |
| 1000306 | NetloginConnected |
| 1000307 | NetLogin |
| 1000308 | (login state) |
| 1000310/1000311/1000312 | (login state) |
| 1000309 | (PCL dispatch) |
| 1040006 | (PCL return) |
| 10676/10677 | (PCL event) |
| 30156/30157/1000314 | Login state (sub_1259110 GAME_STATE_ID) |
| 30163/1080019/1080020 | (PCG selection) |
| 1080020 | SelectUnit |
| 1050043 | Unit launch |
| 1030014/1030015 | Game event |

## 7. PCM (messenger) sub-flow

`PCM 6001–6033` handled by `CCWCNetGame` + `CCWCNetMessenger`:

PCM handlers in `CCWCNetGame` (18 overrides, 6002..6003..6005..6007..6009, 6011, 6013, 6014, 6016, 6018, 6020, 6022, 6024, 6026, 6028, 6030, 6032, 6033) — each dispatches on game state and forwards via `sub_15B08B0`/`sub_15A9D00`/`sub_15A9780`.

PCM handlers in `CCWCNetMessenger`: 0 overrides (only INetClientEvent methods).

## 8. Relay room flow (CWC2CR 5001–5096)

`CCWCNetRelayRoom` — registered with `CWC2CR::Stub::sub_9AAD70` and `CWC2CR::Proxy`.
70/96 overrides binary-verified. Relay rooms are P2P-like sessions using ProudC2C (65001–65004).

## 9. EmergencyC2S (crash reporting)

`Proud::CEmergencyLogClient` — subclasses `EmergencyS2C::Stub`. Used by crash reporters. Payload format (from `sub_161A8F0`/`sub_161AA40`):

```
// 701 (broadcast + unicast)
int64 (a4) + int32 (a5) + int32 (a6) + int32 (a7) + string (a8) + int32 (a9) + int32 (a10) + int32 (a11)
// 702
int32 + int32 + int32 + int32 + int32   (via 4× sub_161A420 + sub_EEAC70)
// 703
int64 + int64 + int64 + int64 + int64 + int64   (via 6× sub_161A4F0)
// 704
int32 + int32 + u8 + int16   (via 2× sub_EEAC70 + sub_EEAA00 + sub_863390)
// 705
int32 + int64 + string
// 706
int32 + int32
```

Stub side only `EmergencyS2C 751` with handler `sub_1619B50` (returns 0/false).

## 10. Connect order (logical)

1. Read `LOGIN_ADDRESS.lad` → `LOGIN_IP` + `LOGIN_PORT`
2. Setup CNKBLMain + CCWCCamera
3. Initialize AuthManager
4. `CCWCNetLogin` — `Proud::CNetClientImpl` ctor → `Connect` → `ProudC2S 64001–64019` handshake
5. Server replies — `ProudS2C 63001–63019` handshake completes
6. `CCWCNetLogin` handlers run — `PCL 9001–9030` (12 overridden)
7. `CCWCNetGame` — `PCG 2001–2890` (519 overrides), `PCM 6001–6033` (18 overrides)
8. `CCWCNetMessenger` — `PCM 6001–6033` (0 overrides — empty stubs)
9. `CCWCNetRelayRoom` — `CWC2CR 5001–5096` (70 overrides)
10. Emergency reporting loop — `EmergencyC2S 701–706`
