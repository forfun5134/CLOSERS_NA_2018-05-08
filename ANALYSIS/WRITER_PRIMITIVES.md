# Closers Writer Primitives — Byte-Level Schemas

All writers output to the `ByteBuffer` (the `sub_15AE120`-initialized descriptor) via `sub_841C50(buf, value, size)` + `sub_8602F0(this)`. `sub_8602F0` advances the write position in the descriptor and, when descriptor exhausted, throws / resizes.

## Primitive writers (verified source)

| Function | Size | Writes | Used for |
|----------|------|--------|----------|
| `sub_EEA860` | 1 | `buf[offset++] = int8` | bool/int8 |
| `sub_EEAA00` | 1 | 1 byte | `uint8` |
| `sub_EEA930` | 1 | 1 byte (used for bool) | `bool` |
| `sub_EEAAD0` | 2 | int16 LE | short/char |
| `sub_863390` | 2 | int16 LE (special: RMI ID writer) | RMI ID |
| `sub_EEABA0` | 4 | int32 LE | uint32/string length counter |
| `sub_EEAC70` | 4 | int32 LE (`sub_841C50(buf, &a2, 4u)`) | int32 |
| `sub_EEAD40` | 4 | uint32 LE | float bits (`COERCE_INT`) |
| `sub_EEAEE0` | 4 | float bits (`COERCE_INT(value)`) | `float` |
| `sub_EEAE10` | 8 | int64 LE (low 4 + high 4) | int64 |
| `sub_EEAFB0` | 8 | double (8 bytes) | double |
| `sub_15AFA60` | 4 | int32 LE (array count) | `CMessage.WriteArrayCount` |
| `sub_15AFC70` | 4 + 2·N | string: int32 count + N× 2-byte WCHAR | UTF-16LE string |
| `sub_863360` | 2·N | copies N × WCHAR bytes (UTF-16LE) | backing of string write |
| `sub_EEF7A0` | 56 | see §2 | 56-byte struct (PCG 2001 / CWC2CR 5004) |
| `sub_EEF850` | 44 | see §3 | 44-byte struct (other PCG/CWC2CR) |
| `sub_EF2660` | 20 | int64 + 3× int32 | PCG 2002 (and 5005) |
| `sub_EF2860` | 6 | int32 + int16 (RMI-ID-style writer) | PCG 2012 |
| `sub_EF2820` / `sub_EF2840` | 1 | int8/uint8 | PCG 2008 |
| `sub_F0DE30` | 4 + 56·N | count + array of `EEF7A0` | PCG 2001 |
| `sub_F0DE80` | 4 + 56·N | count + array of `EEF7A0` | CWC2CR 5004 / 5005 |
| `sub_F0DED0` | 4 + 40·N | count + array of `EEF6E0` (40B structs) | other RMI |
| `sub_F2B100` | (dynamic) | float array + int32 map + int64/int32 | PCG 2004 |
| `sub_F0E000` | (dynamic) | int32 array + string | other RMI |
| `sub_F0E090` | (dynamic) | map of string → int32 | other RMI |

## 1. 56-byte struct (`sub_EEF7A0`) — used for PCG 2001, CWC2CR 5004

```
offset 0:  int64  (lo + hi — Two 4-byte writes: sub_EEAE10(buf, *a2, *(a2+4)))
offset 8:  int16  (sub_EEAAD0(buf, *(a2+8)))
offset 10: uint8  (sub_EEAA00(buf, *(a2+10)))
offset 12: float  (sub_EEAEE0(buf, COERCE_INT(*(a2+12))))       → offset 12..15
offset 16: float  (*(a2+16))                                      → offset 16..19
offset 20: float  (*(a2+20))                                      → offset 20..23
offset 24: float  (*(a2+24))                                      → offset 24..27
offset 28: float  (*(a2+28))                                      → offset 28..31
offset 32: float  (*(a2+32))                                      → offset 32..35
offset 36: int64  (*(a2+40) lo, *(a2+44) hi)                       → offset 36..43
offset 44: uint8  (*(a2+48))                                      → offset 44
offset 45–55 (padded to 56)
```

## 2. 44-byte struct (`sub_EEF850`) — other PCG/CWC2CR RMIs

```
offset 0:  int64
offset 8:  int32
offset 12: int32
offset 16: int32
offset 20: int16 (RMI-ID-style writer `sub_863390`)
offset 24: float
offset 28: float
offset 32: float
offset 36: float
offset 40: float
offset 44: float  → 44 bytes total
```

## 3. int64 + int32 + int16 (`sub_EF2860`) — PCG 2012

```
offset 0:  int32   (sub_EEABA0)
offset 4:  int16   (RMI-ID-style writer — used here for a field, not the RMI ID)
```

## 4. int64 + 3× int32 (`sub_EF2660`) — PCG 2002 / CWC2CR 5005

```
offset 0:  int64  (lo + hi)
offset 8:  float (int32)
offset 12: float (int32)
offset 16: float (int32)
```

## 5. float array + map + int64/int32 (`sub_F2B100`) — PCG 2004

```
offset 0:  int32 (count) + N × float (COERCE_INT(float))
           → then int32 (map count) + map (string→int32)
           → then uint32 (sub_EEAD40) + uint32 (sub_EEABA0)
```

Detailed: `sub_15AFA60` (count) → float array (`sub_EEAEE0`) → `sub_15AFA60` (map count) → map of entries `{int32, string, int32}` → `sub_EEAD40` + `sub_EEABA0`.

## 6. int32 array + string (`sub_F0E000`)

```
offset 0:  int32 (count)
           count × int32 (sub_EEABA0)
           string (int32 count + UTF-16LE bytes)
```

## 7. int64 + int16 + 1 byte + 5× int32 + int64 + 1 byte (56-byte struct `EEF7A0`)

Used in `sub_F0DE30` — array of 56-byte structs with a count prefix.

## 8. Unicast vs broadcast Proxy overloads

Each RMI ID has 2 Proxy overloads. Per the Proxy code pattern:

```
// unicast (1 recipient) — signature:
(this, char a2, int a3, int *a4)
  Send(this, &a2, 1, a3, payload, name, ID)

// broadcast (N recipients) — signature:
(this, int a2, int a3, int a4, int *a5)
  Send(this, hostIds=a2, count=a3, a4, payload, name, ID)
```

The third argument `a3` is a `SendOptions*` pointer (80-byte struct) that the SendOptions priority check (`sub_15A9740`) validates (range 2..4 unless byte 36 is set, which skips the check).
