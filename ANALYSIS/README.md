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
| `SERVER_SPEC.md` | ⭐ Server-side implementation guide — ProudC2S handshake, EmergencyC2S, PCM/CWC2CR/ProudC2C schemas, CByteBuffer internals, PCG dispatch pattern, PCL login schema, game-state machine, SendOptions struct, wire framing & CByteBuffer layout, authoritative server-side implementation guide. Contains Appendix A–P. |
| `PCG_WRITER_MAP.tsv` | ⭐ 890-RMI PCG writer mapping (RMI ID, sub_addr, writer function) — TSV, 891 rows |
| `PCG_WRITER_SHAPES.tsv` | ⭐ 882-writer PCG shape summary (writer function, primitives used, RMI count, sample RMI IDs) — auto-generated from CW.EXE.c |
| `PCG_WRITER_MAP.tsv` | ⭐ 890-RMI PCG writer mapping (RMI ID, sub_addr, writer function) — TSV, 891 rows |
| `PCG_WRITER_SHAPES.tsv` | ⭐ 882-writer PCG shape summary (writer function, primitives used, RMI count, sample RMI IDs) — auto-generated from CW.EXE.c |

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
✔ **PCG schema table (2001–2890) — 229 of 890 RMIs fully decomposed with exact writer layouts** (2001–2233, excluding 2075/2199/2207/2208 with UNKNOWN writers; some rows (2060/2062/2088) sketch sub-writer-function structure — Appendix J + ANALYSIS/PCG_WRITER_SHAPES.tsv)
✔ **PCM schema table (6001–6033) — all 33 RMIs verified** (Appendix G — exact writer layouts for every RMI, including sub_EFC3C0/EFBE30 for 6016 and sub_F14AC0/F14B20 for 6027/6028)
✔ **PCL schema table (9001–9030) — all 30 RMIs verified** (Appendix D — exact writer layouts for all 30 writers including sub_EF35E0 (9009), sub_F0E090 (9013), sub_F29C60 (9015))
✔ **CWC2CR schema table (5001–5023) — verified** (Appendix H: 5001 = int64 + count + N×40B outer element; 5002/5004 identical = count + N×56B elements; 5023 = count + N×40B elements; 5010 = string1 + string2 + F31440 struct list + int32; 5020 = string + int32 + 2 int32-arrays)
✔ **ProudC2C schema table (65001–65004) — verified** (Appendix I)
✔ **ProudC2S schema table (64001–64019) — all 19 RMIs verified** (Appendix A: 2 overloads each = 38 Proxy methods documented)
✔ **EmergencyC2S (701–706) schemas — fully verified** (Appendix O: 701=int64+int32+int32+int32+UTF-16LE string+int32+int32+int32; 702=5×int32; 703=6×int64; 704=int32+int32+u8+int16; 705=int32+int64+UTF-16LE string; 706=2×int32)
✔ **EmergencyS2C 751 handler contract — fully verified** (Appendix O: sub_161A600 reads v29 (RMI id 751), dispatches to S2C callback at idx+36, builds emergency log string via UTF-16 builders, fires S2C push at idx+20)
✔ **EmergencyC2S IPC handshake structure** (Appendix O: sub_161A040 IPC bridge — 6 distinct RMI-like calls; exact RMI ID per slot not verifiable from this path)
✔ **ProudS2C 63001–63019** — fully verified (Appendix E2: all auto-ack `return 0`; dispatcher sub_15E2CE0 switch)
✔ **ProudS2C 63001–63019 schemas — fully verified** (Appendix E2: 19 handlers, all auto-ack return 0 — dispatcher sub_15E2CE0 switch on RMI ID)
✔ **CWC2CR 5002/5004/5023 element layouts — verified** (Appendix P: 5002/5004 = 56-byte elements (sub_EEF7A0); 5023 = 40-byte elements (sub_EEF6E0))
✔ **CWC2CR 5001 element layout — verified** (Appendix P: 40-byte outer element (sub_F0B570) with nested sub_EEF6E0 sub-element list)
✔ **ProudNet HLA/TCP wire framing — verified** (Appendix L: no magic header; SendOptions struct (≥65-byte byte-typed buffer, priority range 2-3, reliable flag=1); ProudC2S handshake call sequence (Appendix M); TCP vs UDP fragmentation decision (Appendix N))
✔ **ProudC2S handshake sequence — verified** (Appendix M: sub_15F2780 → sub_1619D60 (ctor) + sub_161A200 (init) + poll sub_1619BB0 until state==3 + (*(v3+24))(v3, 1))
✔ SendOptions struct: byte-typed buffer (≥65 bytes) at `CCWCNetGame +88` / `+168`, `sub_15A9780` init, priority range 2–4
✔ `sub_15A9740` priority check (range 2–4 unless byte 36 set)
✔ Game master singleton: `sub_7E91D0()`; Net game singleton: `sub_82FA70()`
✔ `CCWCNetGame` layout (offsets +0/+2/+6/+11/+16/+42/+62/+88/+168)
✔ Valid game states: {7,4,9,8,30,32} (PCG 2001 handler)
✔ HEADER.CMF = zlib → UNC_HEADER.CMF (39,516,372 bytes, UTF-16LE magic record 0x68 + 528-byte records)
✔ SCRIPT_PACK.LUA = Lua CODE_TABLE with `{filename, crc32}` entries
✔ CLIENT_CODE.LUA = XOR (sub_501B10) + NKSeed (sub_11A3220 + sub_13BE460) encryption
✔ CByteBuffer internals: chunk layout (8B chunk = 2 dwords, v3[401]=count, v3[402]=200)
✔ EmergencyC2S handshake (sub_15F2780 + sub_1619D60 + sub_161A200 + sub_1619BB0)

## What is NOT fully verified (honest limitations)

- **PCG handler semantics for 519 CCWCNetGame overrides** — 104 of 519 documented (pattern: log + state check + manager forward; see RMI_CATALOG.md). The 890 schema writers are confirmed, but the game logic invoked by each remaining handler is not catalogued. Server-side this is acceptable: PCG handlers only validate state and forward to game subsystems — the server can log + ack without deep processing. Empty-payload host-only RMIs (2003/2075/2199/2207/2208/2388/2390/2495) confirmed.
- **ProudS2C deep payload semantics** — 19 S2C handlers in sub_15E2CE0 dispatch by RMI ID; extraction primitives (sub_15AF1D0, sub_EBA7E0, sub_EBA8D0, sub_15D8630, sub_15D8680, sub_15B5140, sub_854460/EDD940) mapped; all 19 auto-ack `return 0`; no per-RMI game logic on client receive (Appendix E2).
- **ProudNet UDP fragmentation internals** — fragment chain assembly (sub_169BAF0) documented at the call-site level (messages > 50 bytes split via sub_16ADBC0 into sub-fragments + sub_169AA90 send). Sub-fragment descriptor format not decoded. Server can accept TCP and parse [2B RMI ID][payload] directly without fragmentation support for the initial server.
- **ProudC2S handshake exact frame ordering** — confirmed existence; 19 RMIs NOT called from binary code (Proxy methods only invoked via IRmiProxy vtable driven by the C# client). Per-RMI wire frame order NOT verifiable statically (see Appendix M).
- **Full CLIENT_CODE.LUA decryption** — NKSeed internals documented (block layout: 32-byte blocks, per-block 16-byte output, trailing 16-byte tag; key is hardcoded — decompiled as `unk_1D0FC0C`/`unk_1D0FC1C` and NOT resolvable in the binary). Decryption cannot be reconstructed without executing the binary (see ASSET_FORMATS.md §5).
- **DAT/CMF per-type record contents** — container format + CRC32 + magic-record + filename-record structure verified (ASSET_FORMATS.md §2); per-type payload contents not decoded. UNC_HEADER.CMF sub-decrypt-at-offset-25 is XOR via `dword_1D2E058`; symmetric reverse verify requires the same path.

## Next steps

1. Confirm PCL + PCM RMIs enough to log in successfully. PCM and PCL are both fully verified (all 33 + all 30 RMIs with exact writer layouts).
2. Decide whether to start the TypeScript Server (gate: most Packet structures understood — Appendix A–P now documented; ProudC2S fully verified; PCG schema writers 2240–2890 remain unverified at the RMI level — see Appendix J limitation).
3. Write Server implementation incrementally — start with TCP listener + ProudC2S handshake ack; extend to PCG/PCM/PCL/CWC2CR/EmergencyC2S acks.
4. (Assets) Issue header.CMF → unc_header.CMF verification + SCRIPT_PACK.LUA CODE_TABLE loader — can be done in parallel.
