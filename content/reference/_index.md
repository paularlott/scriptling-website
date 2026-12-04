---
title: Reference
linkTitle: Reference
description: Reference for the Scriptling language - syntax, data types, operators, control flow, functions, classes, and built-in functions.
tags: [reference]
weight: 4
---

Scriptling is a dynamically-typed, interpreted language with Python-inspired syntax designed for embedding in Go applications.

## Choose a reference path

- **Coming from Python:** Skim [Python Differences](python-differences/) first; everything not listed there works as in Python 3.
- **Looking up an API:** Go directly to [Built-in Functions](builtins/) or the [A–Z library list](libraries/#all-libraries-az).
- **Using a runtime or host feature:** See the [CLI Guide](/docs/cli/), [Go Integration](/docs/go-integration/), or [Plugins](/docs/plugins/) rather than treating it as language syntax.

## Quick Reference

### Variables and Types

```python
# Variables
x = 10
name = "Alice"
price = 3.14

# Booleans and None
flag = True
done = False
result = None

# Lists and Dictionaries
nums = [1, 2, 3]
data = {"key": "value"}
first = nums[0]
val = data["key"]

# Sets
numbers = set([1, 2, 3])
unique = set([1, 2, 2, 3])  # {1, 2, 3}
```

### Operators

```python
# Arithmetic
+, -, *, /, //, %, **

# Comparison
==, !=, <, >, <=, >=

# Boolean/Logical
and, or, not

# Bitwise
&, |, ^, ~, <<, >>

# Augmented Assignment
+=, -=, *=, /=, //=, %=, &=, |=, ^=, <<=, >>=

# Chained comparisons
1 < x < 10        # Equivalent to: 1 < x and x < 10
```

### Control Flow

```python
# If/Elif/Else
if x > 10:
    print("large")
elif x > 5:
    print("medium")
else:
    print("small")

# While Loop
while x > 0:
    x -= 1

# For Loop
for item in [1, 2, 3]:
    if item == 2:
        continue  # Skip 2
    print(item)

# Match statement (pattern matching)
match status:
    case 200:
        print("Success")
    case 404:
        print("Not found")
    case _:
        print("Other")
```

### Functions

```python
# Definition
def add(a, b):
    return a + b

# Default parameters
def greet(name, greeting="Hello"):
    return greeting + ", " + name

# Variadic arguments (*args)
def sum_all(*args):
    total = 0
    for num in args:
        total += num
    return total

# Keyword arguments collection (**kwargs)
def test_kwargs(**kwargs):
    return kwargs

result = test_kwargs(a=1, b=2)  # {"a": 1, "b": 2}

# Keyword-only parameters
def resize(image, *, width, height=100):
    return image + ": " + str(width) + "x" + str(height)

# Lambda
square = lambda x: x * 2
sorted(["ccc", "a", "bb"], key=lambda s: len(s))
```

### Error Handling

```python
# Try/Except/Finally
try:
    result = risky_operation()
except:
    result = None
finally:
    cleanup()

# Raise errors
if x < 0:
    raise ValueError("Invalid value")

# Assert
assert x > 0, "x must be positive"
```

### Modules and `__name__`

```python
# __name__ is "__main__" when run directly, module name when imported
if __name__ == "__main__":
    print("Running as main script")
```

## Detailed Topics

{{< cards >}}
{{< card link="syntax" title="Syntax Rules" description="Indentation, comments, case sensitivity, multiline syntax" >}}
{{< card link="types" title="Data Types" description="Integers, floats, strings, booleans, lists, dicts, sets" >}}
{{< card link="operators" title="Operators" description="Arithmetic, comparison, boolean, bitwise, precedence" >}}
{{< card link="control-flow" title="Control Flow" description="Conditionals, loops, match statements, break/continue" >}}
{{< card link="functions" title="Functions" description="Definition, parameters, *args, **kwargs, lambdas" >}}
{{< card link="error-handling" title="Error Handling" description="try/except/finally, raise, assert, exception types" >}}
{{< card link="decorators" title="Decorators" description="Wrapping functions and classes, factories with arguments, stacking" >}}
{{< card link="classes" title="Classes" description="Class definition, inheritance, super()" >}}
{{< card link="builtins" title="Built-in Functions" description="Type conversions, math, string, list, dict functions" >}}
{{< card link="slicing" title="Indexing & Slicing" description="Single index, slice notation, slice() builtin" >}}
{{< card link="libraries/" title="Libraries" description="Standard, Scriptling, and extension library reference" >}}
{{< card link="python-differences" title="Python Differences" description="What's NOT supported, key differences from Python" >}}
{{< card link="performance" title="Performance Guide" description="String concatenation, recursion vs iteration, benchmarking" >}}
{{< /cards >}}

## Key Differences from Python

- No multiple inheritance (other than a `str`, `int` or `float` mixin on an `Enum`), metaclasses, or `async`/`await`
- A library can be imported only if the host has registered it

See [Python Differences](python-differences/) for the full list.

## See Also

- [Quick Start](/docs/quick-start/) - Get started with CLI or embedding
- [Go Integration](/docs/go-integration/) - Embedding Scriptling in Go
- [CLI Guide](/docs/cli/) - Command-line interface documentation
- [Security Guide](/docs/security/) - Security best practices
