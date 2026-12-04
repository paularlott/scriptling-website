---
description: Safely turn text holding a Python literal into a value with literal_eval.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/data-formats/ast/
sources:
    - resource: https://scriptling.dev/reference/libraries/data-formats/ast/
status: stable
tags:
    - libraries
    - data-formats
title: ast
type: API Reference
---
# ast

The `ast` library provides `literal_eval`, Python's safe way to turn text such as `"{'retries': 3, 'hosts': ['a', 'b']}"` back into the value it spells. It is the right tool for reading `repr()` output, simple config values or data written by a Python program, where `json` would reject single quotes, tuples, sets or `None`.

The text is parsed with Scriptling's own parser and only literal syntax is converted: nothing in it is ever looked up, called or executed. Of Python's `ast` module only `literal_eval` is provided; there are no syntax tree classes, `parse()` or `dump()`.

Available in all environments: it needs no file, network or process access.

## Available Functions

| Function | Description |
|----------|-------------|
| `literal_eval(node_or_string)` | Return the value a literal written as text spells. |

## Functions

### `literal_eval(node_or_string)`

Parses the text as a single expression and returns its value, provided the expression is made only of:

- `str` and `bytes` literals (adjacent string literals are joined, as in Python)
- `int` and `float` literals, with an optional unary `+` or `-` directly in front
- `True`, `False` and `None`
- tuples, lists, dicts and sets of the above, nested to any reasonable depth
- `set()` for an empty set

Anything else is refused: names, calls (other than `set()`), attribute access, subscripts, binary and comparison operators, `not`, comprehensions, lambdas, f-strings, conditional expressions and `**` unpacking all raise `ValueError`. Leading whitespace (spaces, tabs and blank lines) is ignored, as in Python.

**Parameters:**
- `node_or_string` (`str` or `bytes`): The text to convert. Bytes must be UTF-8.

**Returns:** the value: a `str`, `bytes`, `int`, `float`, `bool`, `None`, `tuple`, `list`, `dict` or `set`.

**Raises:**
- `ValueError`: the text is valid syntax but not a literal. The message is `malformed node or string: <ast.Name object>`, naming the kind of syntax found (`Name`, `Call`, `BinOp`, `Attribute`, ...).
- `SyntaxError`: the text does not parse, or holds more than one expression or a statement.
- `TypeError`: a dict key or set member is unhashable (for example a list), or the argument is not `str` or `bytes`.
- `MemoryError`: the result would exceed the interpreter's value or memory limit.

```python
import ast

config = ast.literal_eval("{'retries': 3, 'hosts': ('a', 'b'), 'debug': False, 'ratio': -0.5}")
print(config["hosts"][1], config["retries"] + 1)   # b 4

print(ast.literal_eval("  [1, 2.5, None, b'raw']"))  # [1, 2.5, None, b'raw']
print(ast.literal_eval("{1, 2, 2}"))                  # {1, 2}
print(ast.literal_eval("set()"))                      # set()

# Round-trip a value through repr()
data = {"name": "Ada", "tags": ["x", "y"]}
print(ast.literal_eval(repr(data)) == data)           # True

# Code is refused, never run
for text in ["__import__('os')", "1 + 2", "x"]:
    try:
        ast.literal_eval(text)
    except ValueError as e:
        print(e)
# malformed node or string: <ast.Call object>
# malformed node or string: <ast.BinOp object>
# malformed node or string: <ast.Name object>
```

## Limits

Nesting is bounded: the parser refuses more than 200 nested brackets with a `SyntaxError`, and conversion stops past 1,000 levels in any case. The containers built are checked against the interpreter's value and memory limits as they are made, and a long conversion stops when the script is cancelled or times out.

## Python Compatibility

Supported:

- All the literal forms listed above, including nested containers, `set()`, unary `+`/`-` on numbers, hexadecimal, octal and binary integers and `_` digit separators.
- `str` and `bytes` arguments.

Not supported or different:

- Only `literal_eval` exists; `ast.parse`, `ast.dump`, `ast.walk`, the node classes and passing an AST node instead of text are not available.
- Complex numbers (`1+2j`) are not literals in Scriptling, so they raise `ValueError`.
- Integers are 64-bit: a literal outside the `int64` range is a `SyntaxError`, where Python returns a big integer.
- Error messages name the node kind (`<ast.Call object>`) rather than Python's full node dump, and do not include a line number.
- Adjacent bytes literals (`b'a' b'b'`) are not joined, since Scriptling's parser does not support that form.

## See Also

- [json](https://scriptling.dev/okf/scriptling-libraries/data-formats/json.md): Parse and generate JSON
- [toml](https://scriptling.dev/okf/scriptling-libraries/data-formats/toml.md): TOML parsing and generation
- [struct](https://scriptling.dev/okf/scriptling-libraries/data-formats/struct.md): Pack and unpack binary data
