# Closers Asset Formats — DAT / CMF / Lua / Videos

## 1. Asset pack overview

| Path | Bytes | Contents |
|------|-------|----------|
| `DAT/HEADER.CMF` | 1,665,792 | zlib-compressed `UNC_HEADER.CMF` (magic "COMBINE FILE ver. 1.0") |
| `DAT/UNC_HEADER.CMF` | 39,516,372 | **Uncompressed** UNC header — UTF-16LE records + binary (see §3) |
| `DAT/HEADER.CMF` (decompressed) | 39,516,372 | identical to `UNC_HEADER.CMF` |
| `DAT/SCRIPT_PACK.CMF` | 87,022,024 | combined script pack |
| `DAT/SCRIPT_PACK.LUA` | 217,215 B | Lua-coded `CODE_TABLE` with `{hex_crc32}` values |
| `DAT/SCRIPT/` | 5,063 CMFs | per-script .CMF files |
| `DAT/MOVIE/` | 374 files | .AVX drama/guide/tutorial videos |
| `DAT/MUSIC/` | 115 files | background music |
| `DAT/DAT0...DAT75/` | 80 dirs × 500 files | `DAT*.CMF` (sequential, 256 MB max each) |
| `DAT_USA/` | (videos) | MOVIE subdir for US version |
| `CLIENT_CODE.LUA` | 1,591,456 B | **Encrypted/obfuscated Lua** (not plaintext) |
| `version.txt` | — | `5/8/2018 2:59:34 PM / CLIENT_254_180508` |
| `game.version` | 1,350,976 B | (other version file) |
| `GAME_OPTION.lua` | — | graphics options (plain Lua, readable) |

Total DAT dir is **5.7 GB**.

## 2. HEADER.CMF / UNC_HEADER.CMF format

`HEADER.CMF` is a **zlib stream** (header bytes `789c…`). Decompression yields `UNC_HEADER.CMF` (39,516,372 bytes).

Structure of the uncompressed `UNC_HEADER.CMF` (verified via Python + binary analysis):

**Top-level layout:**
- **Offset 0**: 4-byte int32 LE = **34139** (Buffer count — total file count across all DAT*.CMF)
- **Offset 4**: variable sequence of **Buffer records**, each:
  - 104 bytes (0x68) **magic record** — UTF-16LE `COMBINE FILE ver. 1.0` (46 bytes) + padding (`\xfe\xfe\xfe...`) + 4-byte sub-magic at offset 25
  - **N × 528-byte filename records** (N = count from sub_1242E40 decrypt — typically 1-3 per buffer):
    - `0x210` (528) byte block (`v39`) — UTF-16LE filename record (upper-cased by sub_13A6700)
    - Sub-records 0x210 bytes are filled with filename + CRC32 bytes interleaved
  - 4-byte int32 = **v49** (first count? — magic-record's sub-decrypted count)
  - 4-byte int32 = **v50** (second count? — passed to sub_124E5B0 as the second record)
  - `sub_124E5B0(v37, &v50, v44)` constructs a 132-byte new record from v44 + v50:
    - `*a1 = *a2` (4 bytes — count)
    - `qmemcpy(a1 + 4, a3, 104)` (104 bytes — magic record)
    - `sub_1248FC0(a1 + 108, a3 + 104)` (16 bytes — sub-record parser)
    - `*(a1 + 124) = *(a3 + 120)` (4 bytes)
    - `*(a1 + 128) = *(a3 + 124)` (4 bytes)
- `sub_124ED50` wraps the new record into a 0x94-byte (148) entry with v3[1]=thisv[1], v3[2]=thisv[1], v5[...] (see `sub_1248FC0`)
- `sub_1251740` registers the entry into the asset table (`a1 + 100`)

Per-Buffer sub-structure detail (from `sub_1252320` load loop):
- Read 4 bytes (Buffer count) — **34139** (1 buffer per DAT*.CMF, with multiple filename records inside)
- For each buffer:
  - Read 104-byte magic record → `sub_1242E40` decrypts at offset 25 (XOR via `sub_501B10` key `dword_1D2E058`) → returns N (count of sub-records in this buffer)
  - If N == 0 → finish that buffer
  - For each sub-record:
    - Read 528 bytes → `sub_13A6700` upper-cases the filename
    - Filename stored into (filename → CRC32) table (`v46`/`v47`/`v48`/`v49`/`v50`)
  - Read 4 bytes (v49) + 4 bytes (v50) → `sub_124E5B0` constructs new record
  - `sub_124ED50` wraps + `sub_1251740` registers

DAT*.CMF (`DAT/DAT0/DAT0.CMF` etc.) — each is a self-contained 132-byte header + N×528-byte sub-records:
- Magic record = same `COMBINE FILE ver. 1.0` (UTF-16LE, 104 bytes) — DAT0.CMF starts at offset 0 (not offset 4 like UNC_HEADER.CMF)
- 1 record per file entry: each record is **528 bytes** (0x210) — filename + CRC32
- DAT0.CMF size = 34,562 bytes (34046 bytes of filename records + 104-byte magic + 12 bytes — close to 65 * 528 + 132 = 34,473; actual 34,562 suggests 65-66 sub-records)

CRC verification via `sub_1254DE0` — log id 30188 "CRC Changed!! %s" when mismatch.

## 3. SCRIPT_PACK.LUA format

`SCRIPT_PACK.LUA` is a **plain Lua 5.1** file (readable ASCII, UTF-8/ASCII). It is the **CODE_TABLE** that tells the game which DAT files to load and their CRC32 checksums:

```lua
CODE_TABLE = {
  {"DAT25517.CMF", 3683445330},
  {"DAT25518.CMF", 3967338677},
  {"DAT25519.CMF", 793770049},
  {"DAT25520.CMF", 3069256959},
  ...
}
```

Each entry = `{filename, crc32}` (a numeric CRC32, decimal).

Example entries from the file:
- `{"DAT25517.CMF", 3683445330}`
- `{"DAT25518.CMF", 3967338677}`
- `{"DAT25519.CMF", 793770049}`
- `{"DAT25520.CMF", 3069256959}`
- `{"DAT25521.CMF", 537679207}`
- `{"DAT25522.CMF", 3064341099}`
- `{"DAT25523.CMF", 266462026}`
- `{"DAT25524.CMF", 2063540266}`
- `{"DAT25525.CMF", …}`

## 4. DAT*.CMF file format (DAT0–DAT75)

`DAT0.CMF` and all `DAT*.CMF` files share the same structure:

```
0x00: 26-byte magic "COMBINE FILE ver. 1.0" (UTF-16LE)
       padded with \xfe (0xfe) until 0x68 (104 bytes)
0x68: binary payload (compressed image/asset data)
```

The header (0x68 bytes) is read by `sub_1252320` (`fread(v44, 0x68u, 1u, Stream)`).

The payload inside each DAT*.CMF is the packed asset data. **No direct decompression was done** — see §7 for how the game decompresses the script pack.

```
Total DAT file count: 80 directories × 500 = 40,000 files
Each file: up to 0xA00000000 (256 MB) — see "LoadCMF" path
```

## 5. CLIENT_CODE.LUA encryption

`CLIENT_CODE.LUA` is **encrypted/obfuscated** — not readable Lua. Two-stage encryption (from `CNKBLCombineFileManager::LuaFileEncryption` / `LuaFileDecryption`):

1. **XOR encryption** (`sub_501B10`): `XORDecrypt`
   - Input buffer → XOR with a repeating 4-byte key (from `dword_1D2E048` / `dword_1D2E058`)
   - XOR in 4-byte groups; `a4==1` = swap bytes (reversed order), `a4==0` = in-place
   - Thread-local cache: `NtCurrentTeb()->ThreadLocalStoragePointer + TlsIndex`, field at +56 (buffer), +64 (size)
2. **NKSeed encryption** (`sub_11A3220`): `NKSeedEncrypt` / decryption (`sub_13BE460`)
   - Uses `sub_13BC8B0(v37, 1, a1, a2)` to init state with a 4-byte seed
   - Processes 32-byte blocks; each block encrypted via `sub_13BD3C0(v37, v11, 0x20u, v31, &Size)`
   - Output: `v26 = sub_13BC860(v31, Size)` (payload) + `v28 = sub_13BC860(v31, v33)` (checksum/auth tag)
   - Decryption path: `sub_13BD3C0` with `mode=0`, `sub_13BD560` for tag verification
   - 4-byte int seed for XOR key, 32-byte block cipher for NKSeed

Out-of-band: `sub_11A3220` and `sub_13BE460` require the input length to be multiple of 4 (NKSeed) / any (XOR).

**NKSeed internals (verified via sub_13BE460 / sub_13BD3C0 / sub_13BD560 / sub_13BE820 / sub_7E5F20):**
- `sub_13BC8B0(a1, mode, key, seed)` — initializes a 0xBC (188-byte) state buffer:
  - Sets `a1[41]=0`, `a1[46]=0`, `a1[1]=1926015529`, `a1[4]=-491089627`, `a1[2]=714309066`, `a1[3]=610345521`, `a1[5..]`
  - `a1[0] = mode` (1=encrypt, 0=decrypt)
  - `a1[1..] = sub_1A0DB60[...] ^ sub_1A0DF60[...] ^ sub_1A0E360[...] ^ sub_1A0E760[...]` — derived from fixed seeded rvalues
  - Uses `mode=1` (encrypt) / `mode=0` (decrypt); `sub_13BD3C0` switches behavior via `v9 = *a1 == 1`
- `sub_13BD3C0(a1, Src, Size, a4, a5)` — per-32-byte block cipher:
  - For `mode==1`: `v10 = a1+1; ... sub_13BAA50(v7, v7, a1 + 5); v7 = v10; ...` — expands each 16-byte word-pair into 4×32-bit words
  - For `mode==0`: decrypt path — reverse of the same (sub_13BB930)
  - Output size = `4 * (a3/4 + 1)` bytes + trailing 16 bytes (v16 = 16 * ((a3>>4)+1) — i.e., pads to multiple of 16)
  - `*a5 = v16 - 16` (total cipher-text length minus padding)
- `sub_13BD560(a1, a2, a3)` — tag/checksum computation:
  - `mode==1`: `sub_13BAA50((a1 + 148), a2, (a1 + 20))` — 16-byte message block → 16-byte tag; 4-byte ints at offsets 148/152/156/160 are XORed with other state
  - `mode==0`: validates — checks `v8 - 1 > 0xF` (i.e., tags > 16 bytes = invalid)
- `sub_13BC860(a1, Size)` — converts 4-byte-word buffer to bytes (little-endian byte dump via malloc)
- `sub_13BE820(a1, a2, a3, a4, a5, a6)` — alternative ("faster") ECB-mode variant — same shape but `sub_13BE820` instead of `sub_13BE460`; key/seed pulled from `unk_1D0FC0C`/`unk_1D0FC1C` (decompiler-generated symbols — NOT resolvable from binary; no readable data section resolves these addresses)
- Encryption caller `sub_11A3220(a1, a2, a3, a4)` (and `sub_7E5F20`):
  - Used by `CNKBLCombineFileManager::LuaFileEncryption` and `LuaFileDecryption`
  - `a4 == 1` means "free the cached buffer, don't allocate" (decrypt path)
  - The output `a3` is the trailing PKCS7-ish authentication tag (16 bytes)

**Hardcoded key note:** the decompiled source refers to the keys as `&unk_1D0FC0C` / `&unk_1D0FC1C` — these are NOT resolvable addresses in the binary (they fall outside every section: the binary's ImageBase is 0x1000; the .data section spans 0x18FD000–0x1939424; the .rdata section spans 0x1417000–0x1907348). The keys are either dynamically synthesized at runtime or hidden behind the decompiler's symbolic scheme. They cannot be read statically; a binary execute with a debug monitor is needed to dump them.

**Verifiable side effect:** the `b'`-literal `"@a1a1"` appears in the decompiled source near the NKSeed block — without executing the binary, both the seed and the cipher substitution tables are opaque. Treat the decryption as "structural semantics: XOR (sub_501B10) + NKSeed (sub_13BE460)" — verified at the call-site level, not at the byte-level cipher level.

Decryption path is used by `LoadCMF` (`sub_125E140` in `LoadCMF`):
- `LuaFileDecryption` — decrypts loaded Lua file from SCRIPT_PACK.LUA

## 6. Asset loading pipeline (from `LoadCMF`)

1. **Check SCRIPT_PACK.CMF** — verify it exists (`sub_124E7A0`)
2. **Load CODE_TABLE** — parse the Lua CODE_TABLE from SCRIPT_PACK.LUA
3. **For each entry** `{filename, crc32}`:
   - Read file from `./DAT/HEADER.CMF` — verify CRC32 (via `sub_1254DE0`)
   - If CRC mismatch → log 30188 "CRC Changed!! %s" and flag `sub_126E670()+1052=1` (retry)
   - Otherwise load and decompress
4. **Store** — the files land as: `./DAT/HEADER.CMF`, `./DAT/UNC_HEADER.CMF`, `./DAT/SCRIPT_PACK.LUA`, etc.

## 7. Asset path search order

- `./DAT/HEADER.CMF` (compressed header)
- `./DAT/UNC_HEADER.CMF` (uncompressed fallback)
- `./DAT/SCRIPT_PACK.CMF` (script pack, 87 MB)
- `./DAT/SCRIPT/%s` (individual script CMF)
- `./DAT/MOVIE/%s` (movies)
- `./DAT/MUSIC/%s` (music)
- `./DAT_USA/MOVIE/%s` (US movies)

## 8. MOVIE / MUSIC

- `DAT/MOVIE/` and `DAT/MOVIE_USA/` contain `.AVX` files (Drama/Guide/Tutorial videos)
- Allocated filenames: `AREA2`, `AREA3`, `AREA4`, `AREA5`, `UNIT_CREAT`, plus 9 playable-unit tutorial/guide files
- `DAT/MOVIE/` 5,063 subdirs, 374 files; `DAT/MOVIE.USER/` and `DAT_USA/MOVIE/` variants

## 9. Version + OPTION files

- `version.txt`: `5/8/2018 2:59:34 PM / CLIENT_254_180508`
- `GAME_OPTION.lua`: graphics options (window mode, etc.) — plain Lua, readable
- `game.version`: 1,350,976 B binary version info

## 10. Summary table

| Format | Bytes | Encoding | Purpose |
|--------|-------|----------|---------|
| `HEADER.CMF` | 1.67M | zlib + UNC header | Asset index (zlib-compressed) |
| `UNC_HEADER.CMF` | 39.5M | UTF-16LE + binary | Asset index (uncompressed) |
| `SCRIPT_PACK.CMF` | 87.02M | (CMF-wrapped) | Combined Lua scripts |
| `SCRIPT_PACK.LUA` | 217KB | ASCII Lua | CRC32 table for scripts |
| `DAT*.CMF` | 80×500 | COMBINE FILE ver. 1.0 + payload | Packed assets (40,000 files) |
| `CLIENT_CODE.LUA` | 1.59M | XOR + NKSeed-encrypted Lua | Encrypted script code |
| `MOVIE/*.AVX` | — | — | Video playback |
| `MUSIC/*` | — | — | Background music |
