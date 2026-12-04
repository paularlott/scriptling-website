---
description: Convert between values and packed binary data, compatible with Python's struct module.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/data-formats/struct/
sources:
    - resource: https://scriptling.dev/reference/libraries/data-formats/struct/
status: stable
tags:
    - libraries
    - data-formats
title: struct
type: API Reference
---
# struct

The `struct` library converts between Scriptling values and packed binary data described by a format string, as Python's `struct` module does. Use it to read and write binary file headers, network protocol fields and other fixed-layout records held in `bytes`.

Available in all environments: it only computes on values, with no file, network or process access.

## Available Functions

| Function | Description |
|----------|-------------|
| `pack(format, v1, v2, ...)` | Pack values into `bytes`. |
| `unpack(format, buffer)` | Unpack `bytes` of exactly `calcsize(format)` into a tuple. |
| `unpack_from(format, buffer, offset=0)` | Unpack from a position in a longer buffer. |
| `iter_unpack(format, buffer)` | Iterate over consecutive records in a buffer. |
| `calcsize(format)` | The size in bytes a format describes. |
| `Struct(format)` | A compiled format with the same methods. |
| `error` | The exception raised for bad formats and values. |

## Format Strings

A format starts with an optional byte order character, followed by format codes, each with an optional repeat count (`4h` is the same as `hhhh`; for `s` and `p` the count is a length). Whitespace between codes is ignored.

| Prefix | Byte order | Sizes | Alignment |
|--------|-----------|-------|-----------|
| `@` (default) | native | native | native |
| `=` | native | standard | none |
| `<` | little-endian | standard | none |
| `>` or `!` | big-endian (network) | standard | none |

| Code | Value | Standard size | Notes |
|------|-------|---------------|-------|
| `x` | pad byte | 1 | Takes no value |
| `c` | `bytes` of length 1 | 1 | |
| `b` / `B` | `int` | 1 | signed / unsigned |
| `?` | `bool` | 1 | Packs the truthiness of any value |
| `h` / `H` | `int` | 2 | |
| `i` / `I` | `int` | 4 | |
| `l` / `L` | `int` | 4 | Native size is 8 on 64-bit Linux and macOS |
| `q` / `Q` | `int` | 8 | |
| `n` / `N` | `int` | | `ssize_t` / `size_t`, native mode only |
| `e` | `float` | 2 | IEEE 754 half precision |
| `f` | `float` | 4 | |
| `d` | `float` | 8 | |
| `s` | `bytes` | count | Padded with zeros or truncated to the count |
| `p` | `bytes` | count | Pascal string: a length byte, then the data |
| `P` | `int` | | Pointer-sized unsigned integer, native mode only |

In native mode each code is aligned to its own size, so `calcsize("@bi")` is 8 while `calcsize("<bi")` is 5. A count of zero on a code (`0l`) aligns without adding a value.

## Functions

### `pack(format, v1, v2, ...)`

Packs the values as the format describes.

**Parameters:**
- `format` (`str` or `bytes`): The format string.
- `v1, v2, ...`: One value per item of the format: integers for integer codes (`True` and `False` count as 1 and 0), numbers for `e`, `f` and `d`, `bytes` for `c`, `s` and `p`, anything for `?`.

**Returns:** `bytes`.

**Raises:** `struct.error` for a bad format, the wrong number of values, a value of the wrong type or an integer out of range for its code; `OverflowError` for a float too large for `e` or `f`; `MemoryError` if the result would exceed the value limit.

```python
import struct

header = struct.pack("<4sHI", b"DATA", 2, 1024)
print(header)        # b'DATA\x02\x00\x00\x04\x00\x00'
print(len(header))   # 10

print(struct.pack(">h", -2))   # b'\xff\xfe'
print(struct.pack("!I", 1))    # b'\x00\x00\x00\x01'
print(struct.pack("<?d", [1], 0.5))
```

### `unpack(format, buffer)`

Unpacks a buffer that is exactly `calcsize(format)` bytes long.

**Parameters:**
- `format` (`str` or `bytes`): The format string.
- `buffer` (`bytes`): The data.

**Returns:** `tuple`, one value per format item.

**Raises:** `struct.error` if the buffer is the wrong size or the format is bad; `OverflowError` for an unsigned 64-bit value of 2\*\*63 or more, which does not fit a Scriptling `int`.

```python
import struct

magic, version, length = struct.unpack("<4sHI", b"DATA\x02\x00\x00\x04\x00\x00")
print(magic, version, length)   # b'DATA' 2 1024

print(struct.unpack(">e", b"\x3e\x00"))   # (1.5,)
```

### `unpack_from(format, buffer, offset=0)`

Unpacks `calcsize(format)` bytes starting at `offset`. The buffer may be longer than that; a negative offset counts from the end.

**Parameters:**
- `format` (`str` or `bytes`): The format string.
- `buffer` (`bytes`): The data.
- `offset` (`int`, optional): Where to start. Default: `0`.

**Returns:** `tuple`.

**Raises:** `struct.error` if fewer than `calcsize(format)` bytes follow the offset, or the offset is out of range.

```python
import struct

packet = b"\x01\x02\x00\x10\x00\x00\x00"
kind = struct.unpack_from("B", packet)[0]
count, size = struct.unpack_from("<HI", packet, offset=1)
print(kind, count, size)                        # 1 2 16
print(struct.unpack_from("<H", packet, -2))     # (0,)
```

### `iter_unpack(format, buffer)`

Returns an iterator yielding one tuple per `calcsize(format)` bytes of the buffer.

**Parameters:**
- `format` (`str` or `bytes`): The format of one record.
- `buffer` (`bytes`): The records; its length must be a multiple of the record size.

**Returns:** an iterator of tuples.

**Raises:** `struct.error` if the buffer is not a whole number of records, or the format has size 0.

```python
import struct

points = struct.pack("<4h", 1, 2, 3, 4)
for x, y in struct.iter_unpack("<hh", points):
    print(x, y)
# 1 2
# 3 4
```

### `calcsize(format)`

Returns the number of bytes the format describes.

**Parameters:**
- `format` (`str` or `bytes`): The format string.

**Returns:** `int`.

**Raises:** `struct.error` for a bad format, or one whose total size is over 2 GiB.

```python
import struct

print(struct.calcsize("<hI"))   # 6
print(struct.calcsize("@hI"))   # 8 (native alignment)
print(struct.calcsize("16s"))   # 16
```

### `Struct(format)`

A compiled format, for packing or unpacking many values with the same layout.

**Parameters:**
- `format` (`str` or `bytes`): The format string.

**Returns:** a `Struct` with attributes `format` (`str`) and `size` (`int`), and methods `pack(v1, ...)`, `unpack(buffer)`, `unpack_from(buffer, offset=0)` and `iter_unpack(buffer)`, which behave as the module functions do.

**Raises:** `struct.error` for a bad format.

```python
import struct

record = struct.Struct("<I8s")
print(record.size, record.format)   # 12 <I8s

data = record.pack(7, b"widget") + record.pack(9, b"gadget")
for ident, name in record.iter_unpack(data):
    print(ident, name.rstrip(b"\x00"))
# 7 b'widget'
# 9 b'gadget'
```

### `error`

The exception class raised for bad formats, wrong value counts and out-of-range values. Catch it as `struct.error`; it is also an `Exception`.

```python
import struct

try:
    struct.pack("B", 300)
except struct.error as e:
    print(e)   # 'B' format requires 0 <= number <= 255
```

## Limits

A format's total size is limited to 2 GiB, and the buffer `pack` builds is checked against the interpreter's value and memory limits before it is allocated, so a large repeat count such as `"2000000000x"` raises `MemoryError` rather than exhausting memory. `iter_unpack` produces its records one at a time.

## Python Compatibility

Supported:

- `pack`, `unpack`, `unpack_from`, `iter_unpack`, `calcsize`, `Struct` and `struct.error`.
- All byte order prefixes and format codes, including `e` (half precision), `n`, `N` and `P` in native mode, repeat counts, and Python's error messages.

Not supported or different:

- `pack_into` and `Struct.pack_into` are not available, because Scriptling has no `bytearray`.
- Buffers must be `bytes`; `bytearray` and `memoryview` do not exist in Scriptling.
- Scriptling integers are 64-bit: `Q` (and `L`, `N`, `P` where they are 8 bytes) pack values up to 2\*\*63-1, and unpacking a larger value raises `OverflowError`.
- `type(e).__name__` of a caught `struct.error` is `struct.error` rather than `error`.
- Values are not converted through `__index__` or `__float__`.

## See Also

- [bytes](https://scriptling.dev/okf/scriptling-libraries/data-formats/bytes.md): The immutable binary data type
- [msgpack](https://scriptling.dev/okf/scriptling-libraries/data-formats/msgpack.md): MessagePack binary serialization
- [base64](https://scriptling.dev/okf/scriptling-libraries/math-numbers/base64.md): Base64 encoding of binary data
