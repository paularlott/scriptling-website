---
description: Class definition, inheritance, super(), dunder methods, __init__, __del__, and property decorators in Scriptling.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/classes/
sources:
    - resource: https://scriptling.dev/reference/classes/
status: stable
tags:
    - reference
    - classes
title: Classes
type: Reference
---
# Classes

Scriptling supports object-oriented programming with classes, single inheritance, the `super()` function, and a rich set of dunder (magic) methods.

**In this section**

- [Dunder Methods](https://scriptling.dev/okf/scriptling-reference/classes/dunder-methods.md): `__str__`, `__len__`, `__eq__`, arithmetic operators, `__enter__`/`__exit__`, `__iter__`, and more.
- [Class Decorators & Properties](https://scriptling.dev/okf/scriptling-reference/classes/decorators.md): `@property`, `@staticmethod`, `@classmethod`, and custom decorators.

## Class Definition

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return "Hello, my name is " + self.name

    def is_adult(self):
        return self.age >= 18
```

## Instantiation and Usage

```python
# Create an instance
p = Person("Alice", 30)

# Access fields
print(p.name)  # "Alice"
print(p.age)   # 30

# Call methods
print(p.greet())       # "Hello, my name is Alice"
print(p.is_adult())    # True

# Modify fields
p.age = 31
```

## The __init__ Method

The `__init__` method is the constructor, called when creating a new instance:

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

rect = Rectangle(10, 5)
print(rect.area())      # 50
print(rect.perimeter()) # 30
```

## The self Parameter

`self` refers to the current instance and must be the first parameter of instance methods:

```python
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1

    def get(self):
        return self.count

c = Counter()
c.increment()
c.increment()
print(c.get())  # 2
```

## Inheritance

Scriptling supports single inheritance. A class can inherit from another class:

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "Generic sound"

    def info(self):
        return "Animal: " + self.name

class Dog(Animal):
    def __init__(self, name, breed):
        # Call parent constructor
        super(Dog, self).__init__(name)
        self.breed = breed

    def speak(self):
        return "Woof!"

class Cat(Animal):
    def __init__(self, name, color):
        super(Cat, self).__init__(name)
        self.color = color

    def speak(self):
        return "Meow!"

# Usage
dog = Dog("Buddy", "Pug")
print(dog.name)    # "Buddy" (inherited field)
print(dog.breed)   # "Pug"
print(dog.speak()) # "Woof!" (overridden method)
print(dog.info())  # "Animal: Buddy" (inherited method)

cat = Cat("Whiskers", "Orange")
print(cat.speak()) # "Meow!"
```

## The super() Function

Call parent class methods from a child class:

### Parameterless super()

```python
class Child(Parent):
    def __init__(self, value):
        super().__init__(value)  # Call parent __init__
```

`super().__init__()` is always safe: when no parent class defines `__init__` it falls back to `object.__init__`, which takes no arguments (passing any raises `TypeError`, as in Python). `super().__repr__()`, `__str__()`, `__eq__()` and `__ne__()` likewise fall back to `object`'s versions.

### Explicit super()

```python
class Child(Parent):
    def __init__(self, value):
        super(Child, self).__init__(value)
```

### Calling Parent Methods

```python
class Animal:
    def speak(self):
        return "Generic sound"

class Dog(Animal):
    def speak(self):
        # Call parent method and extend
        return super(Dog, self).speak() + " and Woof!"

d = Dog()
print(d.speak())  # "Generic sound and Woof!"
```

## Multiple Levels of Inheritance

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Mammal(Animal):
    def __init__(self, name, warm_blooded=True):
        super(Mammal, self).__init__(name)
        self.warm_blooded = warm_blooded

class Dog(Mammal):
    def __init__(self, name, breed):
        super(Dog, self).__init__(name)
        self.breed = breed

    def speak(self):
        return "Woof!"

dog = Dog("Buddy", "Golden Retriever")
print(dog.name)           # "Buddy"
print(dog.warm_blooded)   # True
print(dog.breed)          # "Golden Retriever"
```

## Class and Instance Fields

```python
class Account:
    # Class-level field (shared by all instances)
    bank_name = "First National"

    def __init__(self, owner, balance):
        # Instance fields (unique to each instance)
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

a1 = Account("Alice", 100)
a2 = Account("Bob", 200)

print(a1.bank_name)  # "First National"
print(a2.bank_name)  # "First National"

print(a1.balance)    # 100
print(a2.balance)    # 200
```

A subclass can override a class-level field by assigning the same name in its own body, exactly as it can override a method. The base class keeps its value:

```python
class Animal:
    sound = "..."

class Cat(Animal):
    sound = "meow"

print(Cat.sound, Cat().sound, Animal.sound)   # meow meow ...
```

## Instance Attributes as a Dict (`__dict__`)

`obj.__dict__` (and `vars(obj)`) gives an instance's attributes as a dict, in the order they were first assigned. Writing to it writes through to the object, so the common idioms work:

```python
class Bag:
    def __init__(self, **kw):
        self.__dict__.update(kw)      # set attributes from keyword arguments

b = Bag(x=1, y=2)
print(b.x, b.__dict__)                # 1 {'x': 1, 'y': 2}

b.__dict__["z"] = 3                   # same as b.z = 3
del b.__dict__["x"]                   # same as del b.x
print(vars(b))                        # {'y': 2, 'z': 3}

import json
print(json.dumps(b.__dict__))         # {"y": 2, "z": 3}
```

Like Python, writes through `__dict__` bypass property setters. Two differences: each access returns a fresh view, so a reference you keep (`d = obj.__dict__`) does not show attributes assigned later (its own writes still apply); and assigning a whole new dict (`obj.__dict__ = {...}`) is an `AttributeError` — use `obj.__dict__.clear()` and `update()`, or `setattr()`. Names are not mangled, so `self.__x` appears as `__x` rather than `_Class__x`.

## Nested Classes

Classes can be defined inside functions and inside other classes, and used like any other class:

```python
def make_point(x):
    class Point:
        def __init__(self, x):
            self.x = x
    return Point(x)

class Outer:
    class Inner:
        LIMIT = 2

print(make_point(3).x)      # 3
print(Outer.Inner.LIMIT)    # 2
```

## Subclassing dict and list

A class can derive from `dict` or `list` to add methods to a container or change how it behaves. Its instances are real dicts or lists: `isinstance(x, dict)` is `True`, and they work with `len()`, `in`, iteration, `json.dumps()`, `**` unpacking and anything else that takes a dict or list.

```python
class Config(dict):
    def __getattr__(self, name):
        try:
            return self[name]
        except KeyError:
            raise AttributeError(name)

    def __setitem__(self, key, value):
        super().__setitem__(key.lower(), value)

cfg = Config()
cfg["Host"] = "localhost"
print(cfg.host, len(cfg), isinstance(cfg, dict))   # localhost 1 True

class Stack(list):
    def push(self, item):
        self.append(item)

    def peek(self):
        return self[-1]

s = Stack([1, 2])
s.push(3)
print(s.peek(), sum(s), s)                         # 3 6 [1, 2, 3]
```

As in Python:

- The built-in methods do not call your overrides: `update()` and the constructor do not go through an overridden `__setitem__`, and `append()` does not go through an overridden `insert()`.
- A `dict` subclass can define `__missing__(self, key)` to supply a value for a missing key when indexed with `d[key]`.
- Methods such as `copy()` and slicing return a plain `dict` or `list`, not the subclass.
- Instances can still have attributes of their own (`cfg.source = "file"`).

`OrderedDict`, `defaultdict` and the other `collections` types cannot be subclassed, except `Counter` and `deque`.

## Limitations

### No Multiple Inheritance

Only single inheritance is supported:

```python
# NOT supported
class C(A, B):  # Error: multiple inheritance
    pass
```

The one exception is the enum mixin form: `str`, `int` or `float` before an `Enum` base (also `int` before `Flag`), as in `class Color(str, Enum)` or `class Priority(int, enum.Enum)`. Each member is then also a value of that type, as in Python 3.12 and later:

```python
import json
from enum import Enum

class Color(str, Enum):
    RED = "red"
    GREEN = "green"

Color.RED == "red"            # True; it hashes as "red", so works as a dict key
isinstance(Color.RED, str)    # True
Color.RED.upper()             # 'RED'
Color("red") is Color.RED     # True
json.dumps(Color.RED)         # '"red"'
str(Color.RED)                # 'Color.RED' (f-strings and format() too)
repr(Color.RED)               # "<Color.RED: 'red'>"
```

Values are converted by the mixin type (`N = 1` in a `str` enum has the value `'1'`, and `auto()` gives `'1'`, `'2'`, ...). Unlike `StrEnum` and `IntEnum`, whose `str()` is the value, `str()` of a mixin member is `Color.RED`. Any other pair of bases, including `class X(int, IntEnum)`, is an error.

## Example: Complete Class

```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner
        self.balance = initial_balance
        self.transactions = []

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self.balance += amount
        self.transactions.append(("deposit", amount))

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount
        self.transactions.append(("withdrawal", amount))

    def get_balance(self):
        return self.balance

    def get_statement(self):
        return {
            "owner": self.owner,
            "balance": self.balance,
            "transactions": self.transactions
        }

# Usage
account = BankAccount("Alice", 100)
account.deposit(50)
account.withdraw(30)
print(account.get_balance())  # 120
print(account.get_statement())
```

## See Also

- [Functions](https://scriptling.dev/okf/scriptling-reference/functions.md) - Function definitions
- [Error Handling](https://scriptling.dev/okf/scriptling-reference/error-handling.md) - Using raise in classes
- [Python Differences](https://scriptling.dev/okf/scriptling-reference/python-differences.md) - Class limitations
