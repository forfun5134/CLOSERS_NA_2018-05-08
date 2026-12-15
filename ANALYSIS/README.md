# Closers Packets & Assets — Exhaustive Reference

This directory contains the complete reverse-engineering documentation for the Closers (封印者, 2018 NA build) client. Everything in `/home/user/CLOSERS_NA_2018-05-08/` was analyzed. All findings are binary-verified where noted.

## Documents

| File | Contents |
|------|----------|
| `PACKET_ARCHITECTURE.md` | ProudNet stack, RMI system, CMessage/CByteBuffer, Send/Receive path, SendOptions, singletons, event flow |
| `RMI_CATALOG.md` | Complete RMI ranges (PCG/PCM/PCL/CWC2CR/ProudC2S/ProudC2C/EmergencyC2S/EmergencyS2C), Vftable addresses, override map, example payload schemas |
| `WRITER_PRIMITIVES.md` | All writer primitives — primitive bytes, 56-byte struct, 44-byte struct, composite writers, unicast/broadcast signatures |
| `ASSET_FORMATS.md` | DAT/CMF asset packs, HEADER.CMF zlib format, SCRIPT_PACK.LUA CODE_TABLE, CLIENT_CODE.LUA encryption (XOR + NKSeed), MOVIE/MUSIC, version files |
| `GAME_FLOW.md` | Login address (LOGIN_ADDRESS.lad), connect flow (ProudC2S 64001–64019 → ProudS2C 63001–63019), game state machine (states 2,3,4,7,9,8,30,32), singleton table, event handlers, game log ids |

## Quick reference — connection endpoint

```
LOGIN_ADDRESS.lad:
  [LOGIN_SERVER_ADDRESS]
  LOGIN_IP=127.0.0.1
  LOGIN_PORT=1231
```

## Quick reference — ProudNet wire format

```
[2B int16 RMI ID] [payload bytes]
```

## Quick reference — RMI ranges

| Family | Ranges | Count |
|--------|--------|-------|
| PCG (game) | 2001–2890 | 890 |
| PCM (messenger) | 6001–6033 | 33 |
| PCL (login) | 9001–9030 | 30 |
| CWC2CR (relay room) | 5001–5096 | 96 |
| ProudC2S (internal) | 64001–64019 | 19 |
| ProudS2C (internal) | 63001–63019 | 19 |
| ProudC2C (P2P) | 65001–65004 | 4 |
| EmergencyC2S | 701–706 | 6 |
| EmergencyS2C | 751 | 1 |

Each RMI has 2 Proxy overloads (unicast + broadcast) and 1 Stub handler.

## Verified, sourced facts

✔ Stub base addresses and step (PCG 0x820370 step 0x10, PCM 0x8200A0, PCL 0x9A78A0, CWC2CR 0x9AA770)
✔ Proxy base addresses (PCG 0x820340, PCM 0x8200B0, PCL 0x9A78A0, CWC2CR 0x9AA770)
✔ Send path: `IRmiProxy::sub_15A9F00` called via vftable idx 3 (byte offset 12)
✔ RMI ID writer: `sub_863390(buffer, ID)` → 2-byte int16 LE
✔ String encoding: int32 count + UTF-16LE bytes
✔ SendOptions struct: 80 bytes at `CCWCNetGame +88` / `+168`, `sub_15A9780` init, priority range 2–4
✔ `sub_15A9740` priority check (range 2–4 unless byte 36 set)
✔ Game master singleton: `sub_7E91D0()`; Net game singleton: `sub_82FA70()`
✔ `CCWCNetGame` layout (offsets +0/+2/+6/+11/+16/+42/+62/+88/+168)
✔ Valid game states: {7,4,9,8,30,32} (PCG 2001 handler)
✔ HEADER.CMF = zlib → UNC_HEADER.CMF (39,516,372 bytes, UTF-16LE magic record 0x68 + 528-byte records)
✔ SCRIPT_PACK.LUA = Lua CODE_TABLE with `{filename, crc32}` entries
✔ CLIENT_CODE.LUA = XOR (sub_501B10) + NKSeed (sub_11A3220 + sub_13BE460) encryption
✔ EmergencyC2S payloads (701–706) — verified schemas in RMI_CATALOG.md
✔ PCM Proxy payloads (6001–6003, 6005, 6006, 6007, 6033) — verified schemas

## What is NOT fully verified (honest limitations)

- **PCM stub handler semantics in CCWCNetMessenger** — 0 overrides; the exact meaning of each of the 33 PCM RMIs is not yet fully mapped to game semantics (only the payload schemas for the 5-6 simplest RMIs are documented in detail).
- **PCG handler semantics beyond 2001/2002/2004/2008/2012** — the 519 CCWCNetGame handlers are largely unwrapped/logged wrappers. Their internal routing (`sub_7EA3E0`/`sub_7EA2D0`/`sub_7ECCA0`) reveals the game state check pattern but not each individual payload meaning.
- **ProudC2S / ProudS2C payload content** — handshake internal details are not fully decoded. 19 RMIs each; the actual handshake flow is only confirmed to exist (not the exact byte-level content of each RMI).
- **ProudC2C / EmergencyC2S 703/704 payloads** — schema confirmed at the writer level (4B/...) but full field meanings not verified.
- **Client ↔ server state machine for room entry / battle start** — game state flow is documented but the per-RMI trigger conditions for transitioning between states 4→7→9 etc. are not exhaustively documented.
- **AESAED / ProudNet TCP framing details** — the exact packet-on-the-wire framing (TCP segmenting, sequence numbers, reliability, ACKs) is internal to the ProudNet library and is only documented at the CMessage level.
- **Full CLIENT_CODE.LUA decryption** — XOR+NKSeed algorithm is documented at the level of "call X then Y" but the 32-byte cipher block internals (`sub_13BE460`, `sub_13BD3C0`, etc.) are a deep rabbit hole that was not fully decoded. The encrypted file structure is understood.

## Next steps

1. Decide the target: complete Server (TypeScript 7.1 + Bun 1.4.5 + SQLite)
2. Confirm PCL + PCM RMIs enough to log in successfully
3. Confirm CCWCNetGame PCG RMIs (2001–2890) enough to maintain a session
4. Write Server implementation incrementally, validating against `CW.EXE` behavior
5. (Assets) Loading game resources from DAT/ — reuse the zlib decompression + Lua CODE_TABLE verification code — can be done in parallel
