# SST File Format

## Overview

SST (Scene Script Text) files are companion files to SSD files that contain
the text strings referenced by SSD script instructions in Inazuma Eleven games.

---

## File Structure

### Header

Every SST file begins with a 4-byte header:
```
Offset  Size  Type    Field        Description
0x00    4     int32   TotalLength  Total byte length of the file, including this field
```

### String Entries

Following the header, string entries are read sequentially until `position >= TotalLength`.
Each entry has an 8-byte header followed by a variable-length text payload:
```
Offset  Size  Type    Field          Description
0x00    2     int16   instructionId  Matches the id of the referencing SSD RawInstruction
0x02    2     int16   unk1           Unknown
0x04    2     int16   length         Total byte size of this entry (header + text payload)
0x06    2     int16   unk2           Unknown
0x08    *     bytes   text           Raw encoded text; (length − 8) bytes, null-padded
```

> Trailing null bytes (`0x00`) are stripped before decoding.  
> Effective text size = `max(0, length − 8)`, minus any trailing nulls.

---

## String Encoding

Strings use **Scene Script Encoding (SSE)** — a custom single/double-byte encoding
specific to Level 5 script files.

### Single-Byte Characters

The following byte ranges map directly to Unicode characters via a static lookup table:

| Byte range | Characters |
|------------|------------|
| `0x30–0x39` | Digits `0–9` |
| `0x41–0x5A` | Uppercase `A–Z` |
| `0x61–0x7A` | Lowercase `a–z` |
| `0xA1–0xE0` | Extended Latin block (`ÙÚÛÜ…ÿÀÁÃÄ…`) |

Individual single-byte mappings:

| Byte   | Character |
|--------|-----------|
| `0x20` | Space     |
| `0x21` | `!`       |
| `0x27` | `'`       |
| `0x0A` | `\r\n` (line break) |
| `0x2E` | `.`       |
| `0x2C` | `,`       |
| `0x3F` | `?`       |
| `0x5C` | `\`       |
| `0x25` | `%`       |
| `0x3A` | `:`       |
| `0x5F` | `_`       |

### Double-Byte Characters (Shift-JIS)

Bytes in the Shift-JIS lead-byte ranges trigger a two-byte decode via `iconv-lite`:

- `0x81–0x9F`
- `0xE0–0xFC`

The lead byte and its trail byte are decoded together as a Shift-JIS sequence.
A truncated sequence at the end of the buffer produces `?`.

### Unknown Bytes

Any byte not matched by the table or a Shift-JIS lead range is replaced with `?`.

---

## Relationship with SSD Files

SST entries are looked up at runtime using the `instructionId` field, which matches
the `id` of the corresponding `RawInstruction` in the paired SSD file.

- **File pairing**: same base filename (e.g., `battle.ssd` ↔ `battle.sst`)
- **Lookup**: O(1) via a `Map<instructionId, SSTEntry>` built at parse time
- **Fallback**: if no SST entry exists for a given id, the SSD falls back to its
  internal text block

---

## Byte Order

SST files are **little-endian**. All multi-byte integer fields (`int16`, `int32`)
are read in little-endian order.