---
description: Pretty-print nested data structures, compatible with Python's pprint module.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/text-processing/pprint/
sources:
    - resource: https://scriptling.dev/reference/libraries/text-processing/pprint/
status: stable
tags:
    - libraries
    - text
title: pprint
type: API Reference
---
# pprint

The `pprint` library formats lists, dicts, tuples, sets and other values as readable text, splitting anything wider than the line width over several lines with nested items indented. Reach for it to inspect API responses, configuration or other nested data, in logs or at the console. Its layout matches Python's `pprint` character for character.

## Available Functions

| Function | Description |
|----------|-------------|
| `pprint(object, stream=None, indent=1, width=80, depth=None, *, compact=False, expand=False, sort_dicts=True, underscore_numbers=False)` | Write the formatted value and a newline to `stream`: standard output when `None`, otherwise any object with a `write()` method, such as `io.StringIO`. |
| `pformat(object, indent=1, width=80, depth=None, *, compact=False, expand=False, sort_dicts=True, underscore_numbers=False)` | Return the formatted value as a string, without a trailing newline. |
| `pp(object, *args, sort_dicts=False, **kwargs)` | `pprint()` with dicts kept in insertion order. |
| `saferepr(object)` | The one-line form: `repr()` with dict keys sorted and a container inside itself shown as `<Recursion on list with id=...>`. |
| `isreadable(object)` | Whether `saferepr(object)` is valid Python source for the value. `False` for recursive values and for values whose repr starts with `<`. |
| `isrecursive(object)` | Whether the value contains itself. |
| `PrettyPrinter(indent=1, width=80, depth=None, stream=None, *, compact=False, expand=False, sort_dicts=True, underscore_numbers=False)` | A printer holding these settings, with `pprint(object)`, `pformat(object)`, `isreadable(object)` and `isrecursive(object)` methods. |

The options:

| Option | Description |
|--------|-------------|
| `indent` | Extra spaces for each nesting level. Default: `1`. |
| `width` | The line width to fit in. A value that does not fit is split, but a single long item can still run past it. Default: `80`. |
| `depth` | How many levels of nesting to show; deeper containers print as `[...]`, `{...}` or `(...)`. Default: `None` (all). |
| `compact` | Pack as many short items onto each line as fit, instead of one per line. Default: `False`. |
| `expand` | Open each split container on its own line and close it on its own line, like `json.dumps(indent=...)`. Cannot be combined with `compact`. Default: `False`. |
| `sort_dicts` | Print dict entries sorted by key; `False` keeps insertion order. Default: `True`. |
| `underscore_numbers` | Group the digits of integers with underscores (`1_000_000`). Default: `False`. |

Long strings and bytes are split into adjacent literals, at spaces where possible, so the output is still valid Python. `OrderedDict`, `defaultdict`, `Counter`, `deque`, dict views and dataclasses split as Python's do; any other value prints as its `repr()`, so a class's own `__repr__` is used.

## Example

```python
import pprint

config = {
    "name": "worker",
    "retries": 3,
    "hosts": ["alpha.example.com", "beta.example.com", "gamma.example.com"],
    "limits": {"cpu": 2, "memory": "512M"},
}
pprint.pprint(config)
# {'hosts': ['alpha.example.com', 'beta.example.com', 'gamma.example.com'],
#  'limits': {'cpu': 2, 'memory': '512M'},
#  'name': 'worker',
#  'retries': 3}

pprint.pprint(config, width=40, sort_dicts=False)
# {'name': 'worker',
#  'retries': 3,
#  'hosts': ['alpha.example.com',
#            'beta.example.com',
#            'gamma.example.com'],
#  'limits': {'cpu': 2, 'memory': '512M'}}

print(pprint.pformat(list(range(30)), compact=True, width=40))
# [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11,
#  12, 13, 14, 15, 16, 17, 18, 19, 20, 21,
#  22, 23, 24, 25, 26, 27, 28, 29]

print(pprint.pformat({"a": [1, [2, [3]]]}, depth=2))   # {'a': [1, [...]]}
pprint.pp({"b": 1, "a": 2})                            # {'b': 1, 'a': 2}
pprint.pprint({"total": 1234567890}, underscore_numbers=True)   # {'total': 1_234_567_890}

pprint.pprint({"note": "a long sentence that will not fit on one line of forty columns"}, width=40)
# {'note': 'a long sentence that will '
#          'not fit on one line of forty '
#          'columns'}

loop = [1, 2]
loop.append(loop)
print(pprint.isrecursive(loop), pprint.isreadable(loop))   # True False
```

## Python Compatibility

Output matches CPython 3.15's `pprint`, including the `expand` option added in 3.15. Differences:

- A set that fits on one line prints as Scriptling's `repr()` shows it, with its items sorted by their repr; Python shows them in hash order. A set split over several lines is sorted by value in both.
- `bytearray`, `mappingproxy`, `SimpleNamespace`, `ChainMap`, the `UserDict`/`UserList`/`UserString` wrappers and template strings are not split over lines; they print as their `repr()`.
- `PrettyPrinter` has no `format()` method to override, and cannot be subclassed to change how values are formatted.
- Formatting stops with a `MemoryError` if the text passes the interpreter's value or memory limit, and with the run's timeout, so a value that is small but nests the same list many times cannot run away.

## See Also

- [textwrap](https://scriptling.dev/okf/scriptling-libraries/text-processing/textwrap.md) - Wrap and fill plain text
- [json](https://scriptling.dev/okf/scriptling-libraries/data-formats/json.md) - `json.dumps(obj, indent=2)` for JSON output
- [io](https://scriptling.dev/okf/scriptling-libraries/text-processing/io.md) - `StringIO`, to capture `pprint()` output as a string
