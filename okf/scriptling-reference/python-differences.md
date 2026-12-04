---
description: What Scriptling doesn't support from Python (eval and exec, open(), async/await, multiple inheritance, metaclasses, pip packages) and how its behaviour differs.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/python-differences/
sources:
    - resource: https://scriptling.dev/reference/python-differences/
status: stable
tags:
    - reference
    - python
title: 'Differences from Python: What Scriptling Doesn''t Support'
type: Reference
---
# Differences from Python: What Scriptling Doesn't Support

Scriptling uses Python 3 syntax and many of Python's built-ins and standard library modules, but it is its own interpreter written in Go, not CPython. It leaves out features that would get around the host's control of what a script can reach: there is no `eval()` or `exec()`, no `open()` (files go through the `os` and `pathlib` libraries, which the host can confine) and no C extensions. `pip` packages don't work either; Scriptling has [its own package format](https://scriptling.dev/okf/scriptling-docs/cli/packages.md). Some language features are also absent: `async`/`await`, multiple inheritance and metaclasses. Concurrency uses [`runtime.background()`](https://scriptling.dev/okf/scriptling-libraries/runtime/runtime.md) instead.

The rest of this page lists what's not supported, with the alternative for each, and the places where supported features behave differently from Python.

## Python Features NOT Supported

### Language Features

| Feature | Notes |
|---------|-------|
| `async`/`await` | Not supported; use [`runtime.background()`](https://scriptling.dev/okf/scriptling-libraries/runtime/runtime.md) for concurrency |
| `yield` inside an expression | Generators support `yield`, `yield from`, `x = yield`, `send()`, `throw()` and `close()`, including inside `try`, `with` and `match`; a `yield` nested in a larger expression (`print((yield))`, `1 + (yield)`) is not supported |
| Multiple inheritance | Only single inheritance, plus a `str`, `int` or `float` mixin before `Enum` (`class Color(str, Enum)`) or `int` before `Flag` |
| Metaclasses | Custom metaclasses are not supported |
| Descriptors | The descriptor protocol is not implemented: `__get__` and `__set_name__` are never invoked, and attribute access returns the object itself. `@property` (with setters) works |
| Type parameter syntax (Python 3.12+) | `class Box[T]:`, `def first[T](items):` and `type Num = int \| float` are not supported; use `TypeVar` and `Generic[T]`, which work |
| Regex backreferences (`\1`, `\2`) | RE2 engine used; no backreferences, lookaheads, or lookbehinds: see [regex docs](https://scriptling.dev/okf/scriptling-libraries/text-processing/regex.md) |

### Built-in Functions NOT Supported

| Function | Alternative |
|----------|-------------|
| `input()` | Only registered when a stdin reader is attached (CLI scripts); absent in embedded and server evaluators — see [sys](https://scriptling.dev/okf/scriptling-libraries/time-system/sys.md) |
| `open()` | Use `os.read_file()` and `os.write_file()` |
| `compile()`, `eval()`, `exec()` | Dynamic code execution not supported |
| `globals()`, `locals()` | Return a snapshot: assigning into the dict does not change the variables |
| `vars()` | `vars(obj)` works like `obj.__dict__`; `vars()` with no argument returns the module-level bindings |
| `__import__()` | Use `import` statement |
| `memoryview()` | Not supported; use `bytes` or [`bytearray`](https://scriptling.dev/okf/scriptling-libraries/data-formats/bytes.md#bytearray) |
| `complex()` | Complex numbers not implemented |

### Standard Library NOT Included

| Module | Notes |
|--------|-------|
| `asyncio` | Use [`concurrent.futures`](https://scriptling.dev/okf/scriptling-libraries/runtime/concurrent.futures.md) or [`runtime.background()`](https://scriptling.dev/okf/scriptling-libraries/runtime/runtime.md) for concurrency |
| `threading`, `multiprocessing` | Use [`concurrent.futures.ThreadPoolExecutor`](https://scriptling.dev/okf/scriptling-libraries/runtime/concurrent.futures.md) or `runtime.background` (`shared=True` for shared-env threads, default for isolated parallel workers); `ProcessPoolExecutor` is not available |
| `socket` | Low-level networking; use `requests` for HTTP |
| `pickle`, `marshal` | Use `json` for serialization |
| `array` | Typed arrays |
| `fractions` | Not available; use [`decimal`](https://scriptling.dev/okf/scriptling-libraries/math-numbers/decimal.md) for exact decimal arithmetic |
| `ctypes`, `cffi` | Foreign function interfaces |
| `xml.dom`, `xml.sax` | Use [`xml.etree.ElementTree`](https://scriptling.dev/okf/scriptling-libraries/utilities/xml.etree.elementtree.md), or [`xml`](https://scriptling.dev/okf/scriptling-libraries/utilities/xml.md) for XML as dicts |
| `email`, `smtplib` | Email handling |
| `argparse`, `optparse` | Command-line parsing |
| `unittest`, `doctest` | Use `assert` statements |
| `pdb` | Debugger |
| `profile`, `cProfile` | Profiling tools |

### Exception Handling Differences

| Feature | Notes |
|---------|-------|
| Exception hierarchy | Built-in types group as in Python: `BaseException`, `LookupError` and `ArithmeticError` are catchable parents, and the `OSError` family (`FileNotFoundError`, `FileExistsError`, ...) derives from `OSError` |
| Exception groups (Python 3.11+) | Not supported |
| Exception notes (Python 3.11+) | `add_note()` and `__notes__` are not supported |
| `except*` syntax | Not supported |
| `raise X from Y` | Works as in Python: `__cause__` and `__context__` are set, and [`traceback`](https://scriptling.dev/okf/scriptling-libraries/time-system/traceback.md) prints the chain |
| Tracebacks | An exception records only where it was raised (file, line and function), not the calls it passed through: [`traceback`](https://scriptling.dev/okf/scriptling-libraries/time-system/traceback.md) prints that one `File ... line N, in f` line per exception, and `__traceback__` is `None` |
| Custom exception classes | Can inherit from a built-in exception type (`class MyError(Exception)`) and from other user exception classes; multiple inheritance does not apply |

### Other Differences

| Feature | Notes |
|---------|-------|
| Module `__all__` | Used only by `from module import *` |
| `__future__` imports | Not applicable |
| `__next__` returning a `StopIteration()` *value* | Ends iteration without yielding it — only *raising* `StopIteration` signals end-of-iteration |
| Type annotations | Parsed and ignored, including `def f(a: int) -> str`, `x: int = 5`, and `self.n: int = 0`; there is no `__annotations__` and no runtime checking, and comma subscripts parse as tuple indexes (`dict[str, int]`) |
| Subclassing built-in containers | `class C(dict)` and `class C(list)` work ([see Classes](https://scriptling.dev/okf/scriptling-reference/classes.md#subclassing-dict-and-list)), as do `Counter` and `deque`; `OrderedDict`, `defaultdict`, `str`, `int`, `tuple` and `set` cannot be subclassed |
| `OrderedDict` | An ordinary insertion-ordered dict: `move_to_end()` and `popitem(last=False)` work, but they are also accepted on plain dicts, and it prints like a plain dict |
| `obj.__dict__` | A fresh dict view per access that writes through to the object; `obj.__dict__ = {...}` is an `AttributeError`, names are not mangled (`__x` stays `__x`), and `SomeClass.__dict__` is not available |
| Dicts from other formats | Dicts built from YAML, TOML, MessagePack and plugin results have their keys in sorted order (those formats give no key order); `json.loads()`, `requests` `.json()` and literals keep document/insertion order |
| `type(x)` | Returns the type as in Python, but a compiled regex's type is `Regex` rather than `re.Pattern` |
| Generator expressions | `(x for x in a)` is a lazy generator, as in Python. As the only argument of `sum`, `min`, `max`, `sorted`, `list`, `tuple`, `set`, `frozenset`, `dict` or `.join()` it is built as a list first, which is faster and gives the same result; over an endless iterator such as `itertools.count()` those calls raise an error instead of hanging |
| Integer size | Integers are 64-bit: a result outside −2⁶³ to 2⁶³−1 raises `OverflowError` instead of growing (`2**64` is an `OverflowError`), and an integer literal outside that range is a syntax error. Use [`decimal`](https://scriptling.dev/okf/scriptling-libraries/math-numbers/decimal.md) for bigger exact values |
| Number methods | `bit_length()`, `bit_count()`, `is_integer()`, `hex()`, `fromhex()` and `as_integer_ratio()` work ([see Built-in Functions](https://scriptling.dev/okf/scriptling-reference/builtins.md#number-methods)), as do `x.real`, `x.imag`, `to_bytes()` and `int.from_bytes()`. There are no complex numbers (`1+2j`) |

Everything not listed on this page behaves as in Python 3; see the [Language Guide](https://scriptling.dev/okf/scriptling-reference/scriptling-reference.md).

## Key Behavioral Differences

### Library Import

Imports work as in Python, but a library is only importable if the host has made it available. The CLI provides the standard and extension libraries; an embedding Go program registers the ones it wants.

`from module import *` works, honouring `__all__`, but only reaches libraries the host has registered. Python 3.15's `lazy import` is accepted but imports immediately. See [Imports](https://scriptling.dev/okf/scriptling-reference/syntax.md#imports).

### Default Timeout

`requests` calls time out after 5 seconds by default (Python's `requests` waits indefinitely). Pass `timeout=` in seconds for slower endpoints, a float for fractions, or `timeout=None` to wait without a limit as Python does:

```python
response = requests.get("https://slow-api.com", timeout=30)
response = requests.get("https://fast-api.com", timeout=0.5)
response = requests.get("https://report.example.com", timeout=None)
```

Under a network policy with `client_timeout`, that limit applies to every request whatever `timeout` says. Every other library takes timeouts the same way: seconds as an int or a float, and `None` where waiting without a limit makes sense.

### TLS Verification

`requests` takes `verify` as Python's does: `False` accepts any certificate, and a path names a PEM bundle of CA certificates to trust. The bundle must be a file, not a directory of certificates; Python's `REQUESTS_CA_BUNDLE` and `CURL_CA_BUNDLE` environment variables are not read; and the path is held to `--allowed-paths`.

```python
response = requests.get("https://dev.example.local/", verify="dev-ca.pem")
```

### File System Access

There is no built-in `open()`; files are read and written through libraries such as `os` (`os.read_file()`, `os.write_file()`) and `pathlib`. Whether those libraries exist, and what they can reach, depends on the host: a bare embedded interpreter has no filesystem libraries unless the Go host registers them with allowed paths, while the `scriptling` CLI registers them with full filesystem access unless `--allowed-paths` restricts it. See the [Security Guide](https://scriptling.dev/okf/scriptling-docs/security.md#file-system-security).

```python
import os
content = os.read_file("data.txt")   # instead of open("data.txt").read()
```

### Errors and Exceptions Are Catchable, Except SystemExit

`try`/`except` catches interpreter errors (with the exception type inferred from the message, so `except NameError:` works) and explicitly raised exceptions. `SystemExit` (from `sys.exit()`) is different from Python: no `except` clause can catch it; `finally` blocks run and the exit returns to the Go host. See [Error Handling](https://scriptling.dev/okf/scriptling-reference/error-handling.md#systemexit-exception).

## See Also

- [Syntax Rules](https://scriptling.dev/okf/scriptling-reference/syntax.md) - Scriptling syntax
- [Functions](https://scriptling.dev/okf/scriptling-reference/functions.md) - Function parameters
- [Error Handling](https://scriptling.dev/okf/scriptling-reference/error-handling.md) - try/except, raise, and SystemExit
- [Classes](https://scriptling.dev/okf/scriptling-reference/classes.md) - Class limitations
