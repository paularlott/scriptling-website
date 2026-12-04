---
description: Format and print exceptions, compatible with Python's traceback module.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/time-system/traceback/
sources:
    - resource: https://scriptling.dev/reference/libraries/time-system/traceback/
status: stable
tags:
    - libraries
    - errors
title: traceback
type: API Reference
---
# traceback

The `traceback` library turns exceptions into text: the exception being handled in an `except` block, or any exception value, including the exceptions it was raised from. Reach for it to log or report a failure without stopping the script.

## Available Functions

| Function | Description |
|----------|-------------|
| `format_exc(limit=None, chain=True)` | The exception being handled, as a string. Outside an `except` block, `"NoneType: None\n"`. |
| `print_exc(limit=None, file=None, chain=True)` | Write `format_exc()` to `file`: standard error when `None`, otherwise any object with a `write()` method, such as `io.StringIO` or `sys.stderr`. |
| `format_exception(exc, /, value=None, tb=None, limit=None, chain=True)` | Format an exception as a list of strings, each ending in a newline. Takes the exception itself, or Python's older `(type, value, tb)` triple. |
| `format_exception_only(exc, /, value=None)` | Just the exception's own line, `"Type: message\n"`, in a list. |
| `print_exception(exc, /, value=None, tb=None, limit=None, file=None, chain=True)` | Write `format_exception()` to `file` (standard error when `None`). |
| `extract_tb(tb, limit=None)` | The frames of a traceback object. Always `[]`: see below. |
| `format_tb(tb, limit=None)` | The formatted frames of a traceback. Always `[]`. |
| `print_tb(tb, limit=None, file=None)` | Print a traceback's frames. Prints nothing. |

An exception that was raised prints the place it was raised, under a `Traceback (most recent call last):` header, then `Type: message`, or just `Type` when the message is empty, with a class's module in front unless it is the main script. With `chain=True` (the default) the exceptions it came from print first: its `__cause__`, set by `raise ... from err`, then the line *The above exception was the direct cause of the following exception:*; or else its `__context__`, the exception being handled when it was raised, then *During handling of the above exception, another exception occurred:*. `raise ... from None` hides the context. `limit` is accepted for compatibility and has no effect.

## Example

```python
import traceback, io

def load(text):
    try:
        return int(text)
    except ValueError as e:
        raise RuntimeError("bad config value") from e

try:
    load("abc")
except RuntimeError as e:
    print(traceback.format_exc())
    # Traceback (most recent call last):
    #   File "app.py", line 5, in load
    # ValueError: invalid literal for int() with base 10: 'abc'
    #
    # The above exception was the direct cause of the following exception:
    #
    # Traceback (most recent call last):
    #   File "app.py", line 7, in load
    # RuntimeError: bad config value

    print(traceback.format_exception_only(e))   # ['RuntimeError: bad config value\n']

    buf = io.StringIO()
    traceback.print_exc(file=buf)               # the same text as format_exc(), into buf

print(repr(traceback.format_exc()))             # 'NoneType: None\n'
```

## Python Compatibility

A Scriptling exception records the one place it was raised: the file, the line and the function. It does not record the calls it passed through on the way out, so `e.__traceback__` is always `None`:

- Each exception shows a single `File "...", line N, in f` line: the place it was raised, which is the last line CPython shows for it. CPython also shows the calls leading there and the source line itself. The exception lines, the order of a chain and the separator lines between them match CPython 3.15 exactly.
- The file is the script's file name as the host gave it, or `<string>` when the host gave none. Code from a library names the library. An exception raised outside any function is `in <module>`.
- An exception built but never raised, such as `traceback.format_exception(ValueError("x"))`, has no place, so it prints without the `Traceback` section, as in CPython.
- `extract_tb()`, `format_tb()` and `print_tb()` accept only `None` and give nothing back. `extract_stack()`, `format_stack()`, `print_stack()`, `walk_tb()`, `walk_stack()`, `format_list()`, `print_last()`, and the `TracebackException`, `StackSummary` and `FrameSummary` classes are not available.
- `format_exc()` and `print_exc()` see the exception of the `except` block they are written in. A function called from an `except` block sees it only when the block is at the top level of the script or the function is defined inside the block; otherwise they report `NoneType: None`. Pass the exception to such a helper and use `format_exception(e)` there.
- Exception groups and `__notes__` are not shown.

## See Also

- [logging](https://scriptling.dev/okf/scriptling-libraries/time-system/logging.md) - `logging.exception()` logs the handled exception with a message
- [sys](https://scriptling.dev/okf/scriptling-libraries/time-system/sys.md) - `sys.stderr`, the default output of `print_exc()`
- [Error Handling](https://scriptling.dev/okf/scriptling-reference/error-handling.md) - Exceptions, `try`/`except` and `raise ... from`
