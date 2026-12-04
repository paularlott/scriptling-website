---
description: IANA time zones (Europe/London, America/New_York, ...) for datetime, compatible with Python's zoneinfo module.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/time-system/zoneinfo/
sources:
    - resource: https://scriptling.dev/reference/libraries/time-system/zoneinfo/
status: stable
tags:
    - libraries
    - time
title: zoneinfo
type: API Reference
---
# zoneinfo

The `zoneinfo` library provides `ZoneInfo`, an IANA time zone such as `"Europe/London"` or `"America/New_York"`, for use as the `tzinfo` of a [datetime](https://scriptling.dev/okf/scriptling-libraries/time-system/datetime.md). Unlike the fixed-offset `datetime.timezone`, a `ZoneInfo` follows the zone's rules: the UTC offset, abbreviation and daylight saving time all change with the date.

Zone data comes from the host's time zone database, read through Go's `time.LoadLocation`: the `ZONEINFO` environment variable, the system database (such as `/usr/share/zoneinfo` on Linux and macOS) or Go's own `zoneinfo.zip`. Scriptling does not embed a copy of the database, which would add about 450 KB to every program that embeds it. On a host with no database (Windows without Go installed, or a minimal container image) every key raises `ZoneInfoNotFoundError`; an embedding Go program can fix that by importing `time/tzdata`.

A key can only ever name a zone in the database: keys that look like file paths (absolute, containing `..` or `.` components, backslashes or NUL bytes) are rejected with `ValueError` before anything is loaded.

## Available Functions

| Name | Description |
|------|-------------|
| `ZoneInfo(key)` | The time zone with the given IANA key. |
| `ZoneInfoNotFoundError` | Raised when no zone has the key; a subclass of `KeyError`. |

## Classes

### `ZoneInfo(key)`

Returns the time zone with the given key, for use wherever `datetime` takes a `tzinfo`: `datetime(..., tzinfo=zone)`, `datetime.now(zone)`, `datetime.fromtimestamp(ts, zone)`, `dt.astimezone(zone)`, `dt.replace(tzinfo=zone)` and `datetime.combine(d, t, tzinfo=zone)`.

**Parameters:**
- `key` (`str`): An IANA zone name such as `"Europe/London"`, `"Asia/Tokyo"` or `"UTC"`.

**Returns:** a `ZoneInfo` with:
- `key`: the key, also what `str(zone)` returns. `repr(zone)` is `zoneinfo.ZoneInfo(key='Europe/London')`.
- `utcoffset(dt)`, `dst(dt)`, `tzname(dt)`: the offset (`timedelta`), daylight saving adjustment (`timedelta`) and abbreviation (`str`) in force at the wall time of `dt`; `None` when `dt` is `None`.
- `fromutc(dt)`: the aware datetime in this zone of the instant whose UTC wall time `dt` holds.

Two `ZoneInfo` objects with the same key are equal and hash alike.

**Raises:**
- `ZoneInfoNotFoundError`: no zone has the key (or the host has no time zone database).
- `ValueError`: the key is not a valid zone name (empty, an absolute path, containing `..`, `.` or empty components, backslashes, NUL or other characters zone names do not use).
- `TypeError`: the key is not a `str`.

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

london = ZoneInfo("Europe/London")
print(london, london.key)   # Europe/London Europe/London

summer = datetime(2026, 7, 1, 12, tzinfo=london)
winter = datetime(2026, 1, 1, 12, tzinfo=london)
print(summer)                                      # 2026-07-01 12:00:00+01:00
print(winter.isoformat())                          # 2026-01-01T12:00:00+00:00
print(summer.tzname(), winter.tzname())            # BST GMT
print(summer.utcoffset(), summer.dst())            # 1:00:00 1:00:00
print(summer.strftime("%Y-%m-%d %H:%M %Z (%z)"))   # 2026-07-01 12:00 BST (+0100)

# Convert between zones
new_york = summer.astimezone(ZoneInfo("America/New_York"))
print(new_york, new_york.tzname())                 # 2026-07-01 07:00:00-04:00 EDT
print(new_york == summer)                          # True: the same instant
print(summer.astimezone(timezone.utc))             # 2026-07-01 11:00:00+00:00

# The current time somewhere else
tokyo_now = datetime.now(ZoneInfo("Asia/Tokyo"))
print(tokyo_now.utcoffset())                       # 9:00:00
```

### `ZoneInfoNotFoundError`

Raised by `ZoneInfo()` when the database has no zone with the key. It is a subclass of `KeyError`, so `except KeyError` (or `LookupError`) also catches it.

```python
from zoneinfo import ZoneInfo, ZoneInfoNotFoundError

for key in ["Europe/Paris", "Mars/Olympus_Mons"]:
    try:
        print(ZoneInfo(key).key)
    except ZoneInfoNotFoundError as e:
        print("unknown zone:", key)
# Europe/Paris
# unknown zone: Mars/Olympus_Mons

try:
    ZoneInfo("../../etc/passwd")
except ValueError as e:
    print(e)   # ZoneInfo keys must be normalized relative paths, got: ../../etc/passwd
```

## Arithmetic and Daylight Saving

As in Python, adding a `timedelta` to an aware datetime works on its wall clock and keeps its zone, so adding a day across a daylight saving change gives the same time the next day. Two datetimes in the same zone also subtract on the wall clock; datetimes in different zones subtract (and compare) as instants.

A wall time that occurs twice (when clocks go back) is resolved to the first occurrence, as Python does with `fold=0`.

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

london = ZoneInfo("Europe/London")
before = datetime(2026, 3, 28, 12, tzinfo=london)   # the day before clocks go forward
after = before + timedelta(days=1)
print(after)            # 2026-03-29 12:00:00+01:00
print(after - before)   # 1 day, 0:00:00
print(after.astimezone(timezone.utc) - before.astimezone(timezone.utc))   # 23:00:00

# 01:30 happens twice on 25 October 2026; the first is BST
print(datetime(2026, 10, 25, 1, 30, tzinfo=london))   # 2026-10-25 01:30:00+01:00
```

## Python Compatibility

Supported:

- `ZoneInfo(key)` with `key`, `str()`, `repr()`, equality, hashing, `utcoffset()`, `dst()`, `tzname()` and `fromutc()`.
- `ZoneInfoNotFoundError` as a subclass of `KeyError`.
- Aware datetimes in a `ZoneInfo` zone: construction, `now()`, `fromtimestamp()`, `astimezone()`, `replace()`, `combine()`, `utcoffset()`, `tzname()`, `dst()`, `timetuple()` (with `tm_isdst`), `str()`, `isoformat()`, `strftime()` (`%Z`, `%z`), comparison and arithmetic, including between zones.

Not supported or different:

- `available_timezones()`, `TZPATH` and `reset_tzpath()` are not provided: Go's time package cannot list the zones in the database without reading its directories.
- `ZoneInfo.from_file()`, `ZoneInfo.no_cache()` and `ZoneInfo.clear_cache()` are not provided (`from_file` would need file access).
- `fold` is not supported: a repeated wall time is always the first occurrence. A wall time skipped when clocks go forward (01:30 in London on the last Sunday of March) is the instant Python gives it with `fold=0`, but it is shown on the clock after the change (`02:30+01:00`) where Python shows `01:30+00:00`.
- `ZoneInfo(key) is ZoneInfo(key)` is `False` (they are equal, though); Python returns the same cached object.
- A `time` with a `ZoneInfo` tzinfo has no offset, as in Python, so `str()` shows no offset for it.
- Zone data is whatever the host's database holds, so results for future dates can differ between hosts with different database versions, as they do in Python.

## See Also

- [datetime](https://scriptling.dev/okf/scriptling-libraries/time-system/datetime.md): Dates, times, `timedelta` and fixed-offset `timezone`
- [time](https://scriptling.dev/okf/scriptling-libraries/time-system/time.md): Time access and conversions
