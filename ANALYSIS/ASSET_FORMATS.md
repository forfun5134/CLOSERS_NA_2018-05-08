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

Structure of the uncompressed `UNC_HEADER.CMF` (verified via Python):
- **Offset 0**: 4-byte int32 LE = **34139** (file count)
- **Offset 4**: 0x68 (104) byte **magic record** — `COMBINE FILE ver. 1.0` (UTF-16LE) + `\xfe` padding. This is the same magic written into every DAT*.CMF.
- **Offset 4+0x68**: variable-length UTF-16LE records

Per-record sub-structure (from `sub_1252320` load loop):
- Read 4 bytes = count (N)
- For each N:
  - Read **0x68 = 104 bytes** header record (`v44`) — magic string `COMBINE FILE ver. 1.0`
  - `sub_1242E40` parses it
  - If count == 0 → finish
  - Else for each sub-record:
    - Read **0x210 = 528** bytes (`v39`) — UTF-16LE filename record
    - `sub_13A6700` / `sub_407500` upper-cases the filename
    - Parse into (filename, CRC32?) table (`v46`/`v47`/`v48`/`v49`/`v50`)
- CRC verification via `sub_1254DE0` — log id 30188 "CRC Changed!! %s" when mismatch

Each 528-byte record holds one filename + 0x210 (528) bytes total. The filename is upper-cased UTF-16LE.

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
