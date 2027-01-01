# Alex's Python Reference

> A terse, code-first reference for the quirky Pythonic syntax of things you already know how to do in C++, Haskell, or TypeScript.

---

## Contents

**Types & data structures** — [Lists](#lists) · [Tuples](#tuples) · [Dictionaries](#dictionaries) · [Sets](#sets) · [Strings](#strings) · [Bytes & buffers](#bytes--binary-buffers) · [Numbers](#numbers) · [Dates & time](#dates--time) · [Copying / cloning](#copying--cloning) · [Complexity traps](#complexity-traps)

**Language** — [Comparisons](#comparisons) · [Control flow](#control-flow-quirks) · [Functions](#functions) · [Comprehensions](#comprehensions) · [Iteration helpers](#iteration-helpers) · [Generators](#generators-yield) · [Enums](#enums) · [Classes](#classes) · [Dataclasses](#dataclasses) · [Exceptions](#exception-handling) · [Context managers](#context-managers-with) · [Type hints](#type-hints) · [Sum types](#sum-types-algebraic-data-types) · [Protocols & abstract base classes](#protocols--abstract-base-classes) · [Dependency injection](#dependency-injection-constructor-injection) · [Imports](#imports)

**Standard library** — [Pathlib](#pathlib-use-this-not-ospath) · [collections](#collections-module) · [heapq](#heapq-priority-queue) · [bisect](#bisect-binary-search-on-a-sorted-list) · [itertools](#itertools-highlights) · [functools](#functools-highlights) · [Regex](#regex-re) · [URLs](#urls-urllibparse) · [Randomness](#randomness-random-secrets)

**Concurrency** — [threading](#concurrency-threading) · [thread/process pools](#concurrency-threadprocess-pools) · [asyncio](#concurrency-asyncio)

**I/O & serialization** — [Files & sockets (streaming I/O)](#files--sockets-streaming-io) · [JSON](#json) · [Pickling](#pickling-serialize-python-objects-to-disk) · [Gzip](#gzip-compression)

**Other** — [Debugging (CoderPad / no IDE)](#debugging-coderpad--no-ide) · [Misc Pythonisms](#misc-pythonisms-alex-keeps-forgetting)

---

## Lists

Python lists are dynamic arrays (think `Vec<T>` / `ArrayList`), not linked lists. Inline costs describe CPython time as inputs grow. By default, n and m are input lengths, element operations take constant time, and hash-table costs assume ordinary hashes. Loop costs exclude the body. I/O costs count data processed and exclude waiting.

```python
lst = [1, 2, 3]       # O(n) to build
lst.append(4)         # O(1) amortized — NOT push — adds one element at end
lst.extend([5, 6])    # O(k) amortized for k added — append ALL elements of an iterable
lst += [7, 8]         # O(k) amortized for k added — equivalent to extend
lst.insert(0, 0)      # O(n) — insert at index (shifts the rest)
lst.pop()             # O(1) amortized — remove + return last (IndexError if list is empty)
lst.pop(0)            # O(n) — remove + return at index (IndexError if out of range)
lst.remove(3)         # O(n) — remove FIRST occurrence by value (ValueError if missing)
del lst[1]            # O(n) — delete by index, IndexError if out of range
del lst[-1]           # O(1) amortized — discard the last item
lst.clear()           # O(n) — empty in place
```

### Indexing & slicing

`lst[start:stop:step]` — stop is **exclusive**. All parts are optional.

```python
lst[-1]               # O(1) — last element
lst[-2]               # O(1) — second to last
lst[2:5]              # O(k) for k copied — elements 2, 3, 4
lst[:3]               # O(k) for k copied — first 3
lst[-3:]              # O(k) for k copied — last 3        — ⚠️ negative start, empty stop (NOT lst[:-3])
lst[:-3]              # O(n) — all BUT the last 3
lst[3:]               # O(n) — from index 3 to end
lst[::2]              # O(n) — every other element
lst[::-1]             # O(n) — reversed (new list)
lst[:]                # O(n) — shallow copy
lst[1:4] = [10, 20]   # O(n + k) for k replacements — slice assignment — replaces that range (can shrink/grow)
del lst[1:4]          # O(n) — delete a range

lst[99]               # O(1) — ⚠️ IndexError if out of range — but a SLICE never raises:
lst[99:200]           # O(k) for k copied — → [] (out-of-range slice bounds are silently clamped)
```

### Sorting & reversing

```python
sorted(lst)                                # O(n log n) worst — returns NEW list
sorted(lst, reverse=True)                  # O(n log n) worst
sorted(lst, key=lambda x: x.name)          # O(n log n) worst — sort by computed key
sorted(lst, key=lambda x: (x.age, x.name)) # O(n log n) worst — tuple = multi-key sort

lst.sort()             # O(n log n) worst — in place — returns None (!!), don't `x = lst.sort()`
lst.reverse()          # O(n) — in place — also returns None

reversed(lst)          # O(1) — returns ITERATOR, not a list
list(reversed(lst))    # O(n) — if you want a list
```

### Other handy list ops

```python
lst.index(value)              # O(n) — first index — ValueError if missing
lst.count(value)              # O(n) — how many times value appears
len(lst)                      # O(1)
value in lst                  # O(n) membership check
min(lst), max(lst), sum(lst)  # O(n)
any(lst), all(lst)            # O(n) — truthiness over elements
```

---

## Tuples

Immutable, fixed-shape. Often used like records / product types.

```python
t = (1, 2, 3)          # O(1)
t = 1, 2, 3            # O(1) — parens optional
single = (1,)          # O(1) — trailing comma REQUIRED — (1) is just int 1
empty = ()             # O(1)

a, b, c = t            # O(1) — unpack — ⚠️ ValueError unless t has EXACTLY 3 elements
a, *rest = t           # O(n) — rest = [2, 3]  (always a list, even from a tuple)
a, _, c = t            # O(1) — _ is the throwaway convention
```

---

## Dictionaries

Ordered (insertion order, guaranteed since 3.7). Hash map under the hood.

```python
d = {"a": 1, "b": 2}  # O(n) to build
d = dict(a=1, b=2)  # O(n) to build
d = dict([("a", 1), ("b", 2)])  # O(n) to build

d["c"] = 3            # O(1) avg — insert a new key at the end
d["a"] = 10           # O(1) avg — update the value, keep the key in place

# Lookup — the one Alex forgets the most
d["a"]                # O(1) avg — KeyError if missing
d.get("a")            # O(1) avg — None if missing
d.get("a", 0)         # O(1) avg — default if missing
d.setdefault("a", 0)  # O(1) avg — set + return if missing, else return existing

# Removal
del d["b"]            # O(1) avg — delete the entry, KeyError if missing
d.pop("a")            # O(1) avg — remove and return the value, KeyError if missing
d.pop("a", None)      # O(1) avg — default if missing
d.popitem()           # O(1) amortized on average — remove + return last (key, value) pair (KeyError if empty)

# Membership / merging
"a" in d              # O(1) avg — checks KEYS
d.update(other)       # O(m) avg for m incoming entries — merge in place
d | other             # O(n + m) avg — NEW merged dict (3.9+)
d |= other            # O(m) avg for m incoming entries — in-place merge (3.9+)

# Views — these are LIVE (reflect changes to d)
d.keys(), d.values(), d.items()  # O(1) per view

# Iteration
for k in d: ...                     # O(n) avg — iterates keys
for k, v in d.items(): ...          # O(n) avg
# ⚠️ Passing a dict anywhere an iterable is expected (list(d), "_".join(d), for x in d)
#    iterates KEYS ONLY and silently ignores values — use d.items() for (key, value) pairs.

# Comprehensions
{k: v * 2 for k, v in d.items()}    # O(n) avg
{v: k for k, v in d.items()}        # O(n) avg — invert
```

---

## Sets

```python
s = {1, 2, 3}         # O(n) to build
s = {"abc"}           # O(1) — singleton set literal: {'abc'}
s = set()             # O(1) — ⚠️ {} is an empty DICT, not an empty set
# ⚠️ set("abc") iterates the string → {'a', 'b', 'c'}! Use {"abc"} for a single string element.

s.add(1)              # O(1) avg — NOT append/push
s.update([4, 5, 6])   # O(k) amortized for k added — add many

s.remove(1)           # O(1) avg — KeyError if missing
s.discard(1)          # O(1) avg — no error if missing
s.pop()               # O(1) avg on dense sets, O(table size) worst — remove arbitrary element (KeyError if empty)

# Set algebra
a | b                 # O(n + m) avg — union
a & b                 # O(min(n, m)) avg — intersection
a - b                 # O(n) avg, n = len(a) — difference
a ^ b                 # O(n + m) avg — symmetric difference (in one, not both)
a <= b                # O(n) avg, n = len(a) — subset
a < b                 # O(n) avg, n = len(a) — proper subset

frozenset([1, 2])     # O(n) to build — immutable, hashable — usable as dict key / set element
```

---

## Copying / cloning

```python
# Assignment NEVER copies — both names point to the SAME object
a = [1, 2, 3]                # O(n) to build
b = a                        # O(1)
b.append(4)                  # O(1) amortized — a is now [1, 2, 3, 4] too

# Shallow copy — new outer container, SAME inner references
b = a.copy()                 # O(n) — works on list / dict / set
b = a[:]                     # O(n) — list slice — equivalent for lists
b = list(a)                  # O(n) — constructor copy (works for any iterable)
b = {**d}                    # O(n) — dict via unpacking
b = dict(d)                  # O(n)
b = set(s)                   # O(n)

# ⚠️ Shallow doesn't help with nested structures — inner objects are shared
grid = [[0, 0, 0], [0, 0, 0]]  # O(rows × columns) to build
clone = grid.copy()          # O(n)
clone[0][0] = 9              # O(1) — grid[0][0] is ALSO 9 — inner lists shared
clone.append([7, 7, 7])      # O(1) amortized — fine — outer list IS independent

# Deep copy — recursively clones everything
import copy
b = copy.deepcopy(a)         # O(objects + references) for nested lists/dicts — safe for nested structures (slower; handles cycles)
b = copy.copy(a)             # O(n) — explicit shallow copy — same as a.copy()

# ⚠️ Classic trap: list multiplication creates SHARED references
matrix = [[0] * 3] * 3       # O(rows + columns) — WRONG — outer list holds 3 refs to the SAME inner list
matrix[0][0] = 9             # O(1) — → all three rows now start with 9

matrix = [[0] * 3 for _ in range(3)]   # O(rows × columns) — RIGHT — each row is a fresh list

# Dataclasses: "copy with changes" (Haskell record-update vibes)
from dataclasses import replace
p2 = replace(p, x=10)        # O(number of fields) — new Point with x=10, other fields unchanged

# Tuples, frozensets, strings, numbers are immutable — no copy needed.
# copy.copy() on them just returns the same object.
```

---

## Strings

```python
# Converting to string
str(42)                              # O(output length) — "42" (human-readable; calls __str__)
str([1, 2])                          # O(output length) — "[1, 2]"
repr("hi")                           # O(output length) — "'hi'" (unambiguous/debug; keeps quotes, escapes \n)
repr(42)                             # O(output length) — "42" (calls __repr__)
# ⚠️ str("42") and str(42) are both "42"; repr("42") is "'42'" while repr(42) is "42".

# Formatting (f-strings call str() by default, !r calls repr())
name, n = "Alex", 3
f"Hello {name}, count={n}"           # O(output length) — f-strings
f"{n:04d}"                           # O(1) for fixed-size operands — zero-pad width 4 → "0003"
f"{3.14159:.2f}"                     # O(1) for fixed-size operands — 2 decimals → "3.14"
f"{n:>10}"                           # O(1) for fixed-size operands — right-align in width 10
f"{name!r}"                          # O(output length) — use repr() in f-string
f"{n=}"                              # O(1) for fixed-size operands — → "n=3"  — debug helper (3.8+)

# Splitting / joining — note: join is a method on the SEPARATOR
",".join(["a", "b", "c"])            # O(parts + output length) — "a,b,c"
# ⚠️ join() requires ALL items to be str (unlike JS — ints raise TypeError).
",".join(map(str, [1, 2, 3]))        # O(parts + output length) — "1,2,3"
s.split(",")                         # O(n) — default: split on whitespace runs
s.splitlines()                       # O(n) — by line, handles \r\n etc.

# Case (strings are immutable — all return a NEW string)
s.lower(), s.upper()                 # O(n) — lower / upper case
s.casefold()                         # O(n) — aggressive lower for case-insensitive compare ("ß" → "ss")
s.capitalize(), s.title()            # O(n) — "hello world" → "Hello world" / "Hello World"

s.strip(), s.lstrip(), s.rstrip()    # O(n) — whitespace by default; pass chars (as a SET) to strip those
s.removeprefix("pre"), s.removesuffix(".py")  # O(n) — 3.9+, removes exact affix (unlike strip)
s.replace("a", "b")                  # O(n) — ALL occurrences
s.startswith("pre"), s.endswith(".py")  # O(prefix/suffix length)
s.startswith(("a", "b"))             # O(total prefix lengths) — tuple → any of these
"abc" in s                           # O(n) — substring check
s.find("abc")                        # O(n) — first index or -1 (s.index("abc") raises ValueError)
s.count("a")                         # O(n) — non-overlapping occurrences
s.isdigit(), s.isalpha(), s.isalnum(), s.isspace()  # O(n) — char checks (False on "")

r"raw\nstring"                       # O(1) to load literal — backslash-literal; no escapes
b"bytes"                             # O(1) to load literal — bytes literal — different type! (see Bytes & buffers)
"""triple
quoted"""                            # O(1) to load literal — multiline, keeps newlines
```

---

## Bytes & binary buffers

`bytes` is to binary what `str` is to text — and they DON'T mix (no implicit conversion).

```python
# bytes — IMMUTABLE sequence of ints 0–255
b = b"hi"                            # O(1) — literal
bytes([104, 105])                    # O(n) — from ints → b"hi"
b[0]                                 # O(1) — ⚠️ an INT (104), NOT b"h"
b[0:1]                               # O(k) for k copied — but a SLICE is bytes → b"h"
b.hex(), bytes.fromhex("6869")       # O(n) — to/from hex string

# str <-> bytes — always an EXPLICIT encoding (utf-8 by default)
"café".encode()                      # O(n) — str → bytes → b"caf\xc3\xa9"
b"caf\xc3\xa9".decode()              # O(n) — bytes → str → "café"  (⚠️ UnicodeDecodeError on invalid bytes; .decode(errors="replace") to be lenient)
# ⚠️ "abc" == b"abc" is False, and you can't concatenate str + bytes

# bytearray — MUTABLE bytes; build/patch buffers in place (used in the socket examples)
ba = bytearray(b"abc")               # O(n)
ba[0] = 65                           # O(1) — in-place edit → bytearray(b"Abc")
ba.append(33); ba.extend(b"!!")      # O(1) append, O(k) extend, amortized — grow like a list of bytes
del ba[1]                            # O(n) — delete one byte by index
del ba[1:3]                          # O(n) — delete a range of bytes
bytes(ba)                            # O(n) — freeze back to immutable bytes

# memoryview — zero-copy WINDOW into a bytes-like buffer; slice without copying
mv = memoryview(big_buffer)          # O(1)
chunk = mv[1024:2048]                # O(1) — no copy — just a view (cheap on huge data)
mv[0:2] = b"\x00\x00"                # O(k) for k bytes written — writes THROUGH to the underlying bytearray

# io.BytesIO — in-memory binary file object (file-like, but no disk)
import io
buf = io.BytesIO()                   # O(1)
buf.write(b"data")                   # O(k) amortized for k bytes — pass anywhere a file handle is expected
buf.getvalue()                       # O(1) if shared, O(n) if copied — → all bytes written so far
buf.seek(0); buf.read()              # O(1) seek, O(n) read — rewind + read like a real file
# io.StringIO is the TEXT analog (in-memory text file)

# Common use: serialize to memory instead of disk
import pickle
buf = io.BytesIO()                   # O(1)
pickle.dump(obj, buf)                # O(n) for ordinary data of serialized size n — the "file" is really RAM
```

---

## Numbers

```python
1 / 2          # O(1) for fixed-size operands — 0.5 — float division ALWAYS
1 // 2         # O(1) for fixed-size operands — 0 — floor division (works on floats too: 3.7 // 2 == 1.0)
2 ** 10        # O(log exponent) multiplications for positive exponents — 1024 — power (NOT ^)
1 ^ 2          # O(1) for fixed-size operands — XOR (bitwise) — ^ is NOT power in Python
10 % 3         # O(1) for fixed-size operands — modulo
divmod(10, 3)  # O(1) for fixed-size operands — (3, 1) — quotient and remainder together
1 / 0          # O(1) for fixed-size operands — ⚠️ ZeroDivisionError — also //, %, divmod; even 1.0/0.0 raises (no inf, unlike C)

# int has arbitrary precision — no overflow
10 ** 100      # O(log exponent) multiplications as integers grow — works fine

# Conversion
int("42"), float("3.14"), str(42)    # Cost grows with digit count for numeric strings — ⚠️ ValueError if the string isn't a valid number
int("ff", 16), int("1010", 2)        # O(digits) — bases (⚠️ ValueError if digits don't fit the base)
hex(255), bin(10), oct(8)            # O(digits) — → "0xff", "0b1010", "0o10"

# Math
import math
math.floor, math.ceil, math.sqrt, math.log, math.log2, math.log10  # O(1) for fixed-size operands
math.inf, -math.inf, math.nan, math.isnan(x), math.isfinite(x)  # O(1) for fixed-size operands

# Exact decimal math (money etc.)
from decimal import Decimal
Decimal("0.1") + Decimal("0.2")      # O(1) for fixed-size operands — exactly Decimal("0.3")

# Rationals
from fractions import Fraction
Fraction(1, 3) + Fraction(1, 6)      # O(1) for fixed-size operands — Fraction(1, 2)
```

---

## Dates & time

```python
from datetime import datetime, date, time, timedelta, timezone

# Getting "now"
datetime.now()                       # O(1) — ⚠️ NAIVE local time (no tz attached)
datetime.now(timezone.utc)           # O(1) — aware UTC — prefer this for anything stored/compared
date.today()                         # O(1) — just the date

# ⚠️ datetime.utcnow() is deprecated (3.12) AND returns a naive value — don't use it.

# Aware vs naive: a datetime with .tzinfo set is "aware", without is "naive".
# ⚠️ You CANNOT compare or subtract a naive and an aware datetime — TypeError.
dt.replace(tzinfo=timezone.utc)      # O(1) — attach a tz to a naive dt (doesn't convert!)
aware.astimezone(timezone.utc)       # O(1) for fixed offsets — CONVERT an aware dt to another tz

# Components
dt.year, dt.month, dt.day, dt.hour, dt.minute, dt.second, dt.weekday()  # O(1) — Mon=0

# Datetime arithmetic — a difference is a duration
dt1 = datetime(2026, 5, 25, 12, 0)   # O(1) — datetime at noon
dt2 = dt1 + timedelta(days=1, seconds=2, milliseconds=500)  # O(1) — datetime, May 26 at 12:00:02.500
dt1 < dt2                            # O(1) — bool → True
delta = dt2 - dt1                    # O(1) — timedelta → 1 day, 0:00:02.500000
dt2 - delta                          # O(1) — datetime → dt1
dt2.date() - dt1.date()              # O(1) — timedelta → 1 day (dates ignore time of day)

# Total duration vs. individual components
delta.total_seconds()                # O(1) — float → 86402.5 seconds
delta.total_seconds() * 1_000        # O(1) — float → 86402500.0 milliseconds
delta.days                           # O(1) — int → 1 day
delta.seconds                        # O(1) — ⚠️ int → 2 whole seconds left after days
delta.microseconds                   # O(1) — int → 500000 microseconds left after whole seconds

# timedelta arithmetic
delta + timedelta(milliseconds=500)  # O(1) — timedelta → 1 day, 0:00:03
delta - timedelta(days=1)            # O(1) — timedelta → 0:00:02.500000
timedelta(weeks=2) > timedelta(days=10)  # O(1) — bool → True

# Parse / format
datetime.fromisoformat("2026-05-25T14:30:00+00:00")   # O(input length) for this format — ISO string → datetime  (⚠️ ValueError if malformed)
dt.isoformat()                                         # O(output length) for this format — → "2026-05-25T14:30:00+00:00"
datetime.strptime("25/05/2026", "%d/%m/%Y")            # O(input length) for this format — parse custom format (⚠️ ValueError if it doesn't match)
dt.strftime("%Y-%m-%d %H:%M")                          # O(output length) for this format — format custom
# codes: %Y year %m month %d day %H hour(24) %M min %S sec %z offset %A weekday

# Unix timestamps (seconds since epoch, UTC)
ts = aware.timestamp()               # O(1) — float seconds since 1970-01-01 00:00 UTC
datetime.fromtimestamp(ts, tz=timezone.utc)  # O(1) — seconds in → aware UTC datetime out

# ⚠️ Wall clocks can jump. Use the same monotonic clock for both readings.
import time
t0 = time.monotonic()                # O(1) — float seconds from an unspecified origin
do_work()
elapsed = time.monotonic() - t0      # O(1) — float seconds, e.g. 0.125
elapsed_ms = elapsed * 1_000         # O(1) — float milliseconds, e.g. 125.0
time.perf_counter()                  # O(1) — float seconds, subtract readings for benchmarks
time.monotonic_ns()                  # O(1) — int nanoseconds, differences also in nanoseconds
time.perf_counter_ns()               # O(1) — int nanoseconds, differences also in nanoseconds
time.sleep(1.5)                      # takes seconds (1.5 s = 1500 ms), returns None
```

---

## Comparisons

```python
a = [1, 2]          # = assigns, == compares
b = [1, 2]          # same contents, separate list
c = a               # O(1) - another name for the same list

a == b              # O(n) - True: lists compare elements in order
a != b              # O(n) - False: unequal values?
a is b              # O(1) - False: same object?
a is not b          # O(1) - True: distinct objects
a is c              # O(1) - True: changing c also changes a

x = 2
x is None           # O(1) - False: use is for None and other sentinels
x is not None       # O(1) - True: 0, False and "" also pass this check
not x               # O(1) - False: negates truthiness (Python uses not, not !)
x not in a          # O(n) - False: negated membership
0 < x <= 10         # O(1) - True: equivalent to 0 < x and x <= 10
```

Use `==` for strings and numbers. Custom classes define equality with `__eq__`. By default, two separate instances of a plain class compare unequal even if their attributes match.

---

## Control flow quirks

```python
# No C-style for. Always for-each.
for i in range(10): ...              # O(n) for n iterations — 0..9
for i in range(2, 10): ...           # O(n) for n iterations — 2..9
for i in range(0, 10, 2): ...        # O(n) for n iterations — 0, 2, 4, 6, 8
for i in range(10, 0, -1): ...       # O(n) for n iterations — 10..1 — stop is exclusive

# Ternary
value = "yes" if cond else "no"  # O(1)

# Truthiness — these are FALSY:
# None, False, 0, 0.0, "", [], {}, set(), ()
# Everything else is truthy.

# for/while else — runs only if loop completes WITHOUT break
for x in items:                      # O(n)
    if x == target:                  # O(1) per check
        break
else:
    print("not found")               # only runs if no break

# Walrus operator — assign-and-use
if (n := len(data)) > 10:  # O(1)
    print(f"too long: {n}")

while (chunk := f.read(8192)):  # O(k) per k-byte chunk
    process(chunk)

# Match statement (3.10+) — structural pattern matching, not just switch
match point:
    case (0, 0):                print("origin")
    case (x, 0):                print(f"on x-axis at {x}")
    case (x, y) if x == y:      print("on diagonal")           # guard
    case Point(x=0, y=y):       print(f"on y-axis at {y}")     # class pattern
    case [first, *rest]:        print(f"list starting {first}")  # O(n) to capture rest, plus formatting
    case {"name": name}:        print(f"dict with name={name}")
    case _:                     print("other")                  # default
```

---

## Functions

### `*args` and `**kwargs` (packing in `def`, unpacking in calls)

Same symbols, opposite directions depending on where they appear:
- **In a `def` signature (packing):** `*args` collects extra positional arguments into a **`tuple`**; `**kwargs` collects extra keyword arguments into a **`dict[str, Any]`**.
- **In a call expression (unpacking):** `*seq` unpacks a sequence into positional arguments; `**mapping` unpacks a dict into keyword arguments.

```python
# 1. Packing in def + unpacking to forward unchanged
def wrapper(fn, *args, **kwargs):
    # wrapper(add, 2, 3)              → args=(2, 3),  kwargs={}
    # wrapper(add, a=2, b=3)          → args=(),      kwargs={"a": 2, "b": 3}
    # wrapper(f, 1, "hi", flag=True)  → args=(1, "hi"), kwargs={"flag": True}
    # wrapper(ping)                   → args=(),      kwargs={}
    return fn(*args, **kwargs)        # O(k) to unpack k arguments back into the call

# Unpacking mixed with explicit args at a call site
f(1, 2, *more, key="x", **extras)     # O(k) to unpack k arguments

# ⚠️ Common gotchas inside the function:
# - args holds the raw values (ints, dicts, etc.), NOT strings → "_".join(args) raises TypeError on ints.
# - kwargs is a dict → iterating kwargs (e.g. "_".join(kwargs)) visits ONLY keys, dropping values.
#   Use kwargs.items() to inspect both keys and values.

# 2. Mixing regular params, *args, keyword-only params, and **kwargs
def f(
    x,              # required; positional or keyword
    y=10,           # optional (default 10); positional or keyword
    *args,          # O(k) to pack k extra positional args into a tuple
    key=None,       # keyword-only (anything after *args is keyword-only)
    **kwargs,       # O(k) to pack k extra keyword args into a dict
):
    ...

# Different ways to call it — note how the args partition
f(1)                              # x=1
f(1, 2)                           # x=1, y=2
f(x=1, y=2)                       # same, by name
f(1, 2, 3, 4, 5)                  # x=1, y=2, args=(3, 4, 5)
f(1, 2, 3, 4, key="z")            # x=1, y=2, args=(3, 4), key="z"
f(1, y=2, key="z", extra="hi")    # x=1, y=2, args=(), key="z", kwargs={"extra": "hi"}
```

### Other function syntax & traps

```python
# Positional-only (before /), keyword-only (after *)
def g(pos_only, /, normal, *, kw_only):
    ...
g(1, 2, kw_only=3)        # ✅ pos by position, normal either way, kw_only by name
g(1, normal=2, kw_only=3) # ✅ normal can go either way
g(pos_only=1, ...)        # ❌ pos_only can't be passed by name
g(1, 2, 3)                # ❌ kw_only must be passed by name

# Type hints (NOT enforced at runtime — purely for tooling)
def greet(name: str, count: int = 1) -> str:
    return f"hi {name}" * count  # O(len(name) + output length)

# ⚠️ Mutable default trap — default is evaluated ONCE at def time
def bad(items=[]):           # DON'T — list is shared across calls
    items.append(1)          # O(1) amortized
    return items

def good(items=None):        # DO this instead
    if items is None:        # O(1) per check
        items = []           # O(1)
    ...

# Lambda — single expression only, no statements
add = lambda a, b: a + b
```

---

## Comprehensions

```python
[x*2 for x in lst]                            # O(n) — list
[x*2 for x in lst if x > 0]                   # O(n) — with filter
[x*y for x in xs for y in ys]                 # O(len(xs) × len(ys)) — nested (xs is outer)
[[x*y for x in xs] for y in ys]               # O(len(xs) × len(ys)) — 2D

{x for x in lst}                              # O(n) avg — set
{k: v for k, v in pairs}                      # O(n) avg — dict
(x*2 for x in lst)                            # O(1) setup, O(n) to exhaust — generator expr — LAZY, not a tuple!

# Ternary INSIDE the expression (different position than filter)
[x if x > 0 else 0 for x in lst]              # O(n) — transform
[x for x in lst if x > 0]                     # O(n) — filter
```

---

## Iteration helpers

```python
for i, x in enumerate(lst): ...  # O(n)
for i, x in enumerate(lst, start=1): ...  # O(n)

for a, b in zip(xs, ys): ...                  # O(min(n, m)) to exhaust — stops at SHORTEST
zip(xs, ys, strict=True)                      # O(1) setup, O(min(n, m) + 1) to exhaust or raise — 3.10+ — raises if lengths differ

# Transpose / unzip
nums, letters = zip(*[(1, "a"), (2, "b")])  # O(n) for n input pairs
matrix_T = list(zip(*matrix))  # O(rows × columns) for a rectangular matrix
```

---

## Generators (yield)

A function containing `yield` becomes a generator: calling it returns a lazy iterator instead of running the body.

```python
# iter() gets an iterator from any iterable. Reuse it to pull one item at a time.
it = iter([10, 20])
next(it)                    # 10
next(it)                    # 20
next(it, None)              # None (exhausted)

def count_up_to(n):
    i = 0
    while i < n:
        yield i             # O(1) — pauses here; resumes on next next() call
        i += 1

g = count_up_to(3)          # O(1) — ⚠️ NOTHING has run yet — just returns a generator object
next(g)                     # O(1) — 0   — runs until first yield
next(g)                     # O(1) — 1
next(g, "done")             # O(1) — 2 here. The default is used only after exhaustion.
g.close()                   # raises GeneratorExit at the paused yield, running any enclosing finally
next(g, "done")             # "done" — bare next(g) would raise StopIteration
list(count_up_to(3))        # O(n) — [0, 1, 2]
for x in count_up_to(3):    # O(n) yields — the usual way to consume
    process(x)
```

Why bother: O(1) memory for arbitrarily long sequences, infinite streams, and clean pipelines.

```python
# Infinite stream — safe because consumers can stop early
def naturals():
    n = 0
    while True:
        yield n  # O(1) per yield
        n += 1

from itertools import islice
list(islice(naturals(), 5))     # O(k) for first k items — [0, 1, 2, 3, 4]

# Pipeline of generators — each stage is lazy, processes one item at a time
def read_lines(path):
    # Always pass encoding="utf-8" for text files — without it, Python uses the OS locale
    # default (e.g. cp1252 on Windows or ASCII in minimal Linux containers), causing
    # UnicodeDecodeError or corrupted characters across environments.
    with open(path, encoding="utf-8") as f:
        for line in f:  # O(line length)
            yield line.rstrip()  # O(line length)

def non_empty(lines):
    for line in lines:  # O(n) checks for n lines
        if line:  # O(1) per check
            yield line  # O(1) per yield

for line in non_empty(read_lines("data.txt")):  # O(total characters) before processing
    process(line)
```

### yield from — delegate to another iterable

```python
def chain(*iterables):
    for it in iterables:
        yield from it       # O(n) for n items from this iterable — equivalent to: for x in it: yield x

def flatten(nested):
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)    # recursion via yield from
        else:
            yield item                  # O(1) per yield

list(flatten([1, [2, [3, 4], 5], 6]))   # O(nodes + sum of leaf depths) — [1, 2, 3, 4, 5, 6]
```

(Generator expressions like `(x*2 for x in lst)` are covered in [Comprehensions](#comprehensions) — same laziness, inline syntax.)

---

## Enums

```python
from enum import Enum, auto, IntEnum, StrEnum   # StrEnum is 3.11+

class Color(Enum):
    RED = auto()
    GREEN = auto()
    BLUE = auto()

Color.RED                # O(1) — <Color.RED: 1>
Color.RED.name           # O(1) — "RED"
Color.RED.value          # O(1) — 1
Color(1)                 # O(1) avg — lookup by VALUE → Color.RED
Color["RED"]             # O(1) avg — lookup by NAME → Color.RED

for c in Color: ...      # O(n) — iterate members

# StrEnum — members ARE strings, useful for APIs/serialization
class Status(StrEnum):
    OK = "ok"
    FAIL = "fail"
# Status.OK == "ok"  → True
# json.dumps({"s": Status.OK}) works directly
```

---

## Classes

```python
class Dog:
    species = "Canis familiaris"     # CLASS variable — shared by ALL instances

    def __init__(self, name, age):   # constructor; self = the instance being built
        self.name = name             # O(1) avg — INSTANCE variables — unique per object
        self.age = age               # O(1) avg

    def bark(self):                  # instance method — self is passed automatically
        return f"{self.name} says woof"  # O(output length)

d = Dog("Rex", 3)                    # O(1) — calls __init__ (you never call it directly)
d.bark()                             # O(output length) — → "Rex says woof"  (d passed as self)
d.name                               # O(1) avg — "Rex"
Dog.species                          # O(1) avg — access class var via the class

# ⚠️ Mutable CLASS variable is shared across instances — classic trap
class Bad:
    tricks = []                      # ONE list for the whole class
    def add(self, t): self.tricks.append(t)  # O(1) amortized
# fix: assign mutable state to self in __init__ instead (self.tricks = [])

# Method types
class C:
    def instance_method(self): ...       # operates on the instance (self)

    @classmethod
    def from_string(cls, s):             # gets the CLASS (cls), not an instance
        return cls(...)                  # common for "alternative constructors"

    @staticmethod
    def helper(x):                       # no self/cls — just a function namespaced on C
        return x * 2

# @property — computed attribute that LOOKS like a plain field (no parens to call)
class Circle:
    def __init__(self, r): self.r = r
    @property
    def area(self):                      # access as c.area, not c.area()
        return 3.14159 * self.r ** 2     # O(1)
    @area.setter                         # optional — makes c.area = ... work
    def area(self, value): ...

# __repr__ / __str__ — control how the object prints
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __repr__(self):                  # for devs/debug; aim to be unambiguous
        return f"Point({self.x}, {self.y})"  # O(output length)
    def __str__(self):                   # for users/print(); falls back to __repr__

# Naming conventions (Python has no real "private" — enforced by convention)
self._internal                          # O(1) avg — single _ : "internal, don't touch" (just a hint)
self.__mangled                          # O(1) avg — double _ : name-mangled to _Class__mangled
                                        #            (avoids subclass clashes, NOT security)

# Inheritance + super()
class Animal:
    def __init__(self, name): self.name = name
    def speak(self): return "..."

class Cat(Animal):
    def __init__(self, name, indoor):
        super().__init__(name)           # call parent __init__ — don't skip this
        self.indoor = indoor
    def speak(self): return "meow"       # override

isinstance(c, Animal)                    # O(inheritance depth) for this single-inheritance chain — True — Cat IS-A Animal
issubclass(Cat, Animal)                  # O(inheritance depth) for this single-inheritance chain — True
```

### Forward references

```python
from dataclasses import dataclass

@dataclass
class Task:
    priority: int
    depends_on: list["Task"]  # Quote Task because the class is still being defined.

# On Python 3.9–3.13, use list[Task] without quotes by putting
# from __future__ import annotations at the top of the file, before other imports.
# Python 3.14+ defers annotations by default, so list[Task] works as written.
```

---

## Dataclasses

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: float
    y: float
    label: str = "origin"
    tags: list[str] = field(default_factory=list)   # mutable default — MUST use field
    # ⚠️ dataclass only rejects list/dict/set defaults; custom objects like
    # threading.Event(), Lock(), deque(), or another dataclass are SILENTLY
    # shared across all instances unless wrapped in field(default_factory=...)!

p = Point(1.0, 2.0)                  # O(number of fields)
p == Point(1.0, 2.0, "origin", [])   # O(fields inspected) plus field comparisons — auto __eq__, __repr__, __init__

@dataclass(frozen=True)              # immutable + hashable (usable in sets/dict keys)
class Vec:
    x: float
    y: float

@dataclass(slots=True)               # 3.10+ — less memory, faster attribute access
class Compact:
    x: int

@dataclass(order=True)               # adds <, <=, >, >= (lexicographic on fields)
class Score:
    points: int
    name: str

# Computed / derived fields
@dataclass
class Box:
    w: int
    h: int
    def __post_init__(self):
        self.area = self.w * self.h  # O(1)
```

---

## Exception handling

```python
try:
    risky()
except (ValueError, TypeError) as e:        # tuple = catch any of these
    handle(e)
except Exception as e:
    log(e)
    raise                                    # re-raise the current exception
except Exception as e:
    raise RuntimeError("wrap") from e        # chained — preserves __cause__
else:
    # runs only if NO exception was raised
    ...
finally:
    cleanup()                                # always runs

# Common built-ins
# ValueError, TypeError, KeyError, IndexError, AttributeError,
# RuntimeError, NotImplementedError, StopIteration, FileNotFoundError, OSError

# Custom
class MyError(Exception):
    pass

# ExceptionGroup + except* (3.11+) — for handling multiple errors at once
try:
    ...
except* ValueError as eg:                    # handle just the ValueErrors
    for e in eg.exceptions: ...              # O(n) for n matching children
```

---

## Context managers (with)

```python
with open("file.txt", encoding="utf-8") as f:
    data = f.read()  # O(n)
# file auto-closed here

# Multiple
with open("a", encoding="utf-8") as a, open("b", encoding="utf-8") as b:
    ...

# Custom — class-based
class Timer:
    def __enter__(self):
        self.t0 = time.monotonic()  # O(1) — float seconds
        return self
    def __exit__(self, exc_type, exc, tb):
        print(time.monotonic() - self.t0)  # elapsed seconds (float)

# Custom — generator-based (simpler)
from contextlib import contextmanager

@contextmanager
def timer():
    t0 = time.monotonic()  # O(1) — float seconds
    try:
        yield
    finally:
        print(time.monotonic() - t0)  # elapsed seconds (float)

with timer():
    do_work()

# Useful contextlib helpers
from contextlib import suppress, redirect_stdout, nullcontext
with suppress(FileNotFoundError):
    os.remove("maybe.txt")  # O(1) filesystem calls
```

---

## Pathlib (use this, not os.path)

```python
from pathlib import Path

p = Path("data") / "file.txt"        # O(path length) — / operator builds paths
p.exists(), p.is_file(), p.is_dir()  # O(1) stat calls per check
p.read_text(encoding="utf-8"), p.write_text("...", encoding="utf-8")  # O(n) — ⚠️ read_* → FileNotFoundError if missing
p.read_bytes(), p.write_bytes(b"...")  # O(n)

p.name           # O(path length) worst case — "file.txt"
p.stem           # O(path length) worst case — "file"
p.suffix         # O(path length) worst case — ".txt"
p.parent         # O(path length) worst case — Path("data")
p.parts          # O(path length) worst case — ("data", "file.txt")
p.absolute(), p.resolve()
p.with_suffix(".bak")  # O(path length)
p.with_name("other.txt")  # O(path length)

p.iterdir()                          # O(entries scanned) for fixed-size names — immediate children
p.glob("*.py")                       # O(entries scanned) for fixed-size names — pattern
p.rglob("*.py")                      # O(entries visited) for fixed-size paths — recursive

p.mkdir(parents=True, exist_ok=True)  # O(path depth) filesystem calls
p.unlink(missing_ok=True)            # O(1) filesystem calls — remove file
p.rename(new)                        # O(1) filesystem calls

Path.home(), Path.cwd()
```

---

## collections module

```python
from collections import defaultdict, Counter, deque, namedtuple, ChainMap

# defaultdict — for a missing key, d[key] calls the factory with no arguments,
# stores the result under that key and returns it. d.get(key) skips the factory.
counts = defaultdict(int)            # O(1) — int() returns 0
counts["x"] += 1                     # O(1) avg — starts at 0, then increments to 1
del counts["x"]                      # O(1) avg — missing key raises KeyError even with a factory

groups = defaultdict(list)           # O(1) — list() returns a fresh [] for each missing key
groups["a"].append(1)                # O(1) avg, amortized append — groups["a"] is now [1]

# Choose a custom factory or change it later. Existing values stay put.
scores = defaultdict(lambda: 10)     # O(1)
scores["a"]                          # O(1) avg — 10
scores.default_factory = lambda: 20  # O(1)
scores["a"], scores["b"]             # O(1) avg — (10, 20)

# Counter — multiset
c = Counter("abracadabra")           # O(n) to build — {'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1}
c.most_common(2)                     # O(u) for top 2 of u distinct keys — [('a', 5), ('b', 2)]

# Increment / decrement a single key — missing keys read as 0 (no KeyError)
c["x"] += 1                          # O(1) avg — increment; the += is what inserts the key
c["x"] -= 1                          # O(1) avg — decrement; counts CAN go to 0 or negative
c.update(["x", "y", "x"])            # O(m) avg for m incoming entries — +1 per occurrence
c.update({"x": 5})                   # O(m) avg for m incoming entries — ⚠️ ADDS 5 (NOT dict.update, which REPLACES)
c.subtract({"x": 3})                 # O(m) avg for m incoming entries — subtract counts (can go negative)
del c["x"]                           # O(1) avg — remove the key entirely, missing keys are OK

c1 + c2                              # O(n + m) avg — adds counts
c1 - c2                              # O(n + m) avg — subtract, clamped at 0
c1 & c2                              # O(n) avg for &, O(n + m) avg for | — min, c1 | c2  → max

# deque — O(1) at BOTH ends (lists are O(n) at the left)
# ⚠️ A fast CONTAINER, not a thread channel. To pass work between threads with
#    blocking/backpressure, use queue.Queue (see Concurrency: threading), not deque.
d = deque([1, 2, 3])                 # O(n) to build, O(1) end indexing, O(n) middle indexing or value search/removal — d[i]: O(1) at either end, O(n) in the middle; membership/remove by value: O(n)
d.append(4); d.appendleft(0)         # O(1)
d.pop(); d.popleft()                 # O(1)
d.extend([5, 6])                     # O(k) amortized for k added
d.extendleft([2, 1])                 # O(k) amortized for k added — ⚠️ extends in REVERSE order: result is [1, 2, ...rest]
d.rotate(1)                          # O(1) — rightward: last element → front
d.rotate(-1)                         # O(1) — leftward: first element → back
del d[1]                             # O(1) near either end, O(n) in the middle — single index only
d = deque(maxlen=100)                # O(1) — bounded — drops oldest when full

# OrderedDict — od[key], key in od and del od[key] take O(1) avg. Value search takes O(n).
# ⚠️ Regular dict preserves insertion order since 3.7, so plain dict covers most needs.
# To reach position i, walk i + 1 keys in O(i + 1). The brackets in od[i] look up the key i.
from collections import OrderedDict

od = OrderedDict([("a", 1), ("b", 2), ("c", 3)])  # O(n) to build
od.move_to_end("a")                  # O(1) avg — keys now b, c, a
next(iter(od))                       # O(1) — "b", first key without removing it
next(reversed(od))                   # O(1) — "a", last key without removing it
od.move_to_end("a", last=False)      # O(1) avg — keys now a, b, c
od.popitem()                         # O(1) avg — last (LIFO) — same as dict
od.popitem(last=False)               # O(1) avg — first (FIFO) — plain dict can't do this
del od["b"]                          # O(1) avg — delete by key, preserve remaining order

# Equality is order-sensitive (dict's isn't)
OrderedDict([("a",1),("b",2)]) == OrderedDict([("b",2),("a",1)])   # O(n) avg — False
{"a":1, "b":2} == {"b":2, "a":1}                                    # O(n) avg — True

# ChainMap — search multiple dicts in order (good for configs/scopes)
cfg = ChainMap(overrides, defaults)  # O(m) for m maps, lookup O(m) avg, write O(1) avg
del cfg["theme"]                    # O(1) avg — deletes from overrides only, KeyError if absent there
```

---

## heapq (priority queue)

It's a **min-heap on a regular list**. There's no separate Heap class — `heapq` is a set of functions that operate on lists.

```python
import heapq

h = []                               # O(1)
heapq.heappush(h, 3)                 # O(log n)
heapq.heappush(h, 1)                 # O(log n)
heapq.heappush(h, 2)                 # O(log n)
heapq.heappop(h)                     # O(log n) — 1 — always returns SMALLEST (IndexError if empty)
h[0]                                 # O(1) — peek at smallest without popping

# ⚠️ A heap is NOT a sorted list. Only h[0] (the min) is meaningful — h[1], h[2]…
# are in NO guaranteed order. You can't binary-search it or index "the 2nd smallest".
# Need a fully-ordered list with random access / search? That's bisect, not heapq.

# Heapify an existing list in place — O(n)
nums = [5, 1, 3, 8, 2]               # O(n) to build
heapq.heapify(nums)                  # O(n) — nums is now a valid heap

# Combined ops — more efficient than separate push + pop
heapq.heappushpop(h, x)              # O(log n) — push then pop (smaller of new and existing min)
heapq.heapreplace(h, x)              # O(log n) — pop then push (assumes h non-empty)

# Top-N without sorting the whole list — O(n log k)
heapq.nlargest(3, nums)  # O(n) for top 3, O(n log k) for 2 ≤ k ≤ n
heapq.nsmallest(3, nums)  # O(n) for top 3, O(n log k) for 2 ≤ k ≤ n
heapq.nlargest(3, items, key=lambda x: x.score)  # O(n) for top 3, O(n log k) for 2 ≤ k ≤ n

# ⚠️ No built-in max-heap. Workaround: negate the values.
heapq.heappush(h, -x)  # O(log n)
biggest = -heapq.heappop(h)  # O(log n)

# Priority queue with tuples: (priority, item)
# Tuples compare LEXICOGRAPHICALLY — item by item, left to right: (1, "z") < (2, "a")
# because 1 < 2 (the rest is never even looked at). That's WHY priority goes FIRST.
heapq.heappush(pq, (3, "task A"))    # O(log n)
heapq.heappush(pq, (1, "task B"))    # O(log n)
heapq.heappop(pq)                    # O(log n) — (1, "task B") — smallest first element wins

# ⚠️ BEST PRACTICE for ties: either keep priorities unique, OR add a counter tiebreaker.
# On a tie, tuple compare falls through to the item — crashes if items aren't comparable.
# Counter also gives FIFO order among equal priorities (a nice bonus).
import itertools
counter = itertools.count()                           # O(1)
heapq.heappush(pq, (priority, next(counter), item))   # O(log n) — (priority, tiebreaker, item)
```

**Three priority queues — same heap underneath, pick by context:**

| Tool | Best for | Gives you |
|---|---|---|
| `heapq` | local, single-threaded algorithms | raw functions on a list — efficient priority ordering, no locking |
| `queue.PriorityQueue` | threaded workers | heap + locks + **blocking** `get`/`put` + `join` |
| `asyncio.PriorityQueue` | async tasks | heap + **awaitable** `get`/`put` + `join` |

All three order by `(priority, item)` tuples — same lexicographic-comparison + tiebreaker caveats as above.

---

## bisect (binary search on a sorted list)

Like `heapq`, it's functions over a plain list — but the list must be **fully sorted**, and it's for *searching*, not for repeatedly popping the min (that's `heapq`).

```python
import bisect

a = [1, 3, 4, 4, 7]                  # O(n) to build — ⚠️ MUST be sorted ascending

# Insertion point — where x WOULD go to keep a sorted. The two variants differ on TIES:
bisect.bisect_left(a, 4)             # O(log n) — 2 — leftmost spot (before existing 4s)
bisect.bisect_right(a, 4)            # O(log n) — 4 — rightmost spot (after existing 4s); alias: bisect()

# Insert while staying sorted — ⚠️ search is O(log n) but the shift makes it O(n) overall
bisect.insort(a, 5)                  # O(n) — a → [1, 3, 4, 4, 5, 7]

# Binary search "does x exist": bisect_left, then check the slot
i = bisect.bisect_left(a, 4)  # O(log n)
found = i < len(a) and a[i] == 4  # O(1)

# Count occurrences of x in O(log n)
bisect.bisect_right(a, 4) - bisect.bisect_left(a, 4)   # O(log n) — 2

# Range query: how many elements in [lo, hi)
bisect.bisect_left(a, hi) - bisect.bisect_left(a, lo)  # O(log n)

# Classic: map a value into a bucket (grades, tiers)
grades = "FDCBA"
breaks = [60, 70, 80, 90]                 # O(n) to build
grades[bisect.bisect(breaks, score)]      # O(log n) — score=85 → "B"

# key= (3.10+) — search by a computed field, no separate key-list needed
bisect.bisect_left(rows, target_id, key=lambda r: r.id)  # O(log n)
```

---

## Complexity traps

- ⚠️ **Draining a list from the front.** Each `lst.pop(0)` shifts the remaining items. Draining n items takes **O(n²)**. A deque drains in **O(n)** with `popleft()`.
- ⚠️ **Testing list membership in a loop.** Checking `x in lst` for n queries against an n-item list can take **O(n²)**. For hashable items, build `seen = set(lst)` once and check `x in seen` for **O(n)** total on average.
- ⚠️ **Indexing through a deque.** Access near the middle takes **O(n)**, so reading every `d[i]` in index order takes **O(n²)**. Direct iteration with `for x in d` takes **O(n)**.
- ⚠️ **Inserting into a sorted list.** `bisect.insort(a, x)` finds the position in **O(log n)**, then shifts up to n items. One insertion costs **O(n)** in the worst case.
- ⚠️ **Building a heap one push at a time.** Pushing n existing items individually can take **O(n log n)**. If they're already in a list, `heapq.heapify(items)` builds the heap in place in **O(n)**.
- ⚠️ **Growing a string in a loop.** Repeated `s += part` can copy the accumulated prefix each time and take **O(n²)** for n short pieces. `"".join(parts)` takes **O(number of parts + output length)**.

---

## itertools highlights

```python
import itertools as it

it.chain([1,2], [3,4])               # O(n + m) to exhaust — 1,2,3,4 — flatten one level
it.chain.from_iterable(list_of_lists)  # O(iterables + items) to exhaust
it.product([1,2], [3,4])             # O(n + m) setup, O(n × m) pairs — cartesian: (1,3),(1,4),(2,3),(2,4)
it.combinations([1,2,3], 2)          # O(n) setup, O(n²) pairs here — (1,2),(1,3),(2,3)
it.permutations([1,2,3], 2)          # O(n) setup, O(n²) pairs here — all 2-orderings
it.groupby(sorted_lst, key=fn)       # O(n) key calls to exhaust — ⚠️ requires SORTED input
it.accumulate([1,2,3,4])             # O(1) per result — 1,3,6,10 — running sum (or any binop)
it.accumulate([3,1,4,1,5], max)      # O(1) per result — 3,3,4,4,5
it.takewhile(pred, iterable)         # O(k + 1) checks for k yielded — take while true, stop at first false
it.dropwhile(pred, iterable)         # O(k + 1) to skip k, then O(1) per item — drop while true, then take rest
it.islice(iterable, 5, 10)           # O(stop) input steps to exhaust — slicing for ANY iterable
it.count(start=0, step=1)            # O(1) per item — infinite counter
it.cycle(iterable)                   # O(1) per item — infinite cycle
it.repeat(x, n)                      # O(1) per item
it.pairwise([1,2,3,4])               # O(1) per result — (1,2),(2,3),(3,4) — 3.10+
```

---

## functools highlights

```python
from functools import partial, reduce, cache, lru_cache, wraps

add5 = partial(lambda x, y: x + y, 5)   # O(k) to bind k arguments — pre-bind args

reduce(lambda a, b: a + b, [1, 2, 3], 0)  # O(n) — 6 — fold-left

@cache                                   # O(1) avg hit, miss adds function cost — unbounded memoization (3.9+)
def fib(n): return n if n < 2 else fib(n-1) + fib(n-2)  # O(n) additions on a cold cache, O(n²) bit work

@lru_cache(maxsize=128)                  # O(1) avg hit, miss adds function cost — bounded LRU memoization
def slow(x): ...

@wraps(original)                         # preserve name/doc in decorators
def wrapper(*args, **kwargs): ...
```

---

## Regex (re)

For fixed substrings, plain `str` methods (`.replace`, `.split`, `in`) are faster and clearer — reach for `re` only when you actually need *patterns*.

```python
import re

# Compile once, reuse — or use the module-level fns (they compile + cache internally,
# so re.search(pat, s) is fine for one-offs; compile for hot loops / readability).
pat = re.compile(r"\d+")             # O(1) for this fixed pattern — ⚠️ ALWAYS raw strings — otherwise \d \w \b are escapes

# search vs match vs fullmatch — the classic gotcha
re.search(r"\d+", "abc123")          # O(n) — finds ANYWHERE → match for "123"
re.match(r"\d+", "abc123")           # O(n) — ⚠️ anchors at START only → None here
re.fullmatch(r"\d+", "123")          # O(n) — whole string must match → ok; "12a" → None
# match/fullmatch anchor for you — no need for a leading ^

# Match objects are truthy on success, None on failure — CHECK before using
m = re.search(r"(\d+)-(\d+)", "12-34")  # O(n²) worst, e.g. digits without a dash
if m:                                # O(1) per check — ⚠️ None is falsy; never .group() without checking
    m.group(0)                       # O(k) for k captured characters here — "12-34" — the WHOLE match
    m.group(1), m.group(2)           # O(k) for k captured characters here — "12", "34" — captured groups (1-indexed!)
    m.groups()                       # O(k) for k captured characters here — ("12", "34") — all groups as a tuple
    m.start(), m.end(), m.span()     # O(1) — positions in the original string

# Named groups — (?P<name>...)
m = re.search(r"(?P<y>\d{4})-(?P<mo>\d{2})", "2026-05")  # O(n)
m.group("y"), m.group("mo")          # O(k) for k captured characters here — "2026", "05"
m.groupdict()                        # O(k) for k captured characters here — {"y": "2026", "mo": "05"}

# Find all matches
re.findall(r"\d+", "a1b22c333")      # O(n) — ['1', '22', '333'] — list of STRINGS
re.findall(r"(\w)(\d)", "a1b2")      # O(n) — [('a','1'), ('b','2')] — ⚠️ list of TUPLES when >1 group
re.finditer(r"\d+", "a1b22")         # O(1) setup, O(n) total here — iterator of Match objects — use when you want .span() etc.

# Substitute
re.sub(r"\s+", " ", messy)           # O(n) — collapse whitespace runs → single space
re.sub(r"(\d+)", r"[\1]", "x42")     # O(n) — \1 = backref to group 1 in replacement → "x[42]"
re.sub(r"\d+", lambda m: str(int(m.group()) * 2), "a3")  # O(n) scan + numeric conversions — replacement can be a FUNCTION → "a6"
re.subn(r"\d", "#", "a1b2")          # O(n) — like sub but returns (new_string, num_replacements)

# Split — delimiters dropped; a CAPTURE group in the pattern keeps them in the result
re.split(r"[,;]\s*", "a, b;c")       # O(n) — ['a', 'b', 'c']

# Flags (pass as last arg; combine with |):
#   re.IGNORECASE / re.I   case-insensitive
#   re.MULTILINE  / re.M   ^ and $ match at every line, not just string start/end
#   re.DOTALL     / re.S   . also matches newline (normally it does NOT)
#   re.VERBOSE    / re.X   ignore whitespace + allow # comments in the pattern
re.search(r"abc", s, re.I | re.M)  # O(n)

# Token cheat: \d digit  \w word char  \s whitespace  \b word boundary  . any (not \n)
#   quantifiers * + ? {m,n}   [...] char class   (?:...) non-capturing group
#   greedy by default; add ? for LAZY (fewest): \d+? vs \d+
```

⚠️ Nested quantifiers on overlapping patterns (e.g. `(a+)+$`) can cause **catastrophic backtracking** — exponential time on a non-matching input. Keep patterns specific; this is a real DoS vector on user input.

---

## URLs (urllib.parse)

Prefer `urlsplit` over `urlparse` (faster and follows RFC 3986 without legacy `;params` splitting).

```python
from urllib.parse import urlsplit, urlunsplit, urljoin, parse_qs, urlencode

u = urlsplit("https://user:pw@Example.COM:8080/a/b?k=1&k=2#top")  # O(n)
u.scheme     # "https"
u.netloc     # "user:pw@Example.COM:8080"  (raw authority: userinfo + host + port)
u.hostname   # "example.com"               (lowercased host only, or None)
u.port       # 8080                        (int or None; ⚠️ raises ValueError on invalid port)
u.path       # "/a/b"
u.query      # "k=1&k=2"
u.fragment   # "top"

# ⚠️ Missing scheme trap: without "https://" or "//", host goes into .path, NOT .hostname
urlsplit("example.com/a").hostname    # None  (.path == "example.com/a")
urlsplit("//example.com/a").hostname  # "example.com"

# Modify & rebuild (SplitResult is a namedtuple)
u._replace(query="", fragment="").geturl()               # O(n) — strip query & fragment
urlunsplit(("https", "example.com", "/a", "k=1", ""))    # O(n) — "https://example.com/a?k=1"

# Query strings <-> dict (values are LISTS because keys can repeat)
parse_qs(u.query)                                        # O(n) — {"k": ["1", "2"]}
urlencode({"a": 1, "b": "hi there"})                     # O(n) — "a=1&b=hi+there"
urlencode({"k": ["1", "2"]}, doseq=True)                 # O(n) — "k=1&k=2"

# Resolve relative URL against a base
urljoin("https://example.com/a/b.html", "../c")          # O(n) — "https://example.com/c"
```

---

## Randomness (random, secrets)

`random` is a fast Mersenne Twister PRNG (good for simulations, tests, shuffling — **NOT** cryptographically secure). Use `secrets` for passwords, tokens, session IDs, and API keys.

```python
import random

# Numbers
random.randint(1, 6)                  # O(1) — ⚠️ BOTH ends inclusive: 1 <= x <= 6 (unlike range/slicing!)
random.randrange(0, 10)               # O(1) — half-open [0, 10), just like range()
random.randrange(0, 10, 2)            # O(1) — even int from 0, 2, 4, 6, 8
random.random()                       # O(1) — float in [0.0, 1.0)
random.uniform(1.5, 5.5)              # O(1) — float in [1.5, 5.5]
random.gauss(mu=0.0, sigma=1.0)       # O(1) — normal distribution
random.getrandbits(32)                # O(1) — 32-bit random int
random.randbytes(16)                  # O(n) — 16 raw random bytes (3.9+)

# Choosing, sampling & shuffling
random.choice(seq)                    # O(1) — 1 element (⚠️ IndexError on empty; needs a sequence, not a set)
random.choices(pop, k=5)              # O(k) — k items WITH replacement → list
random.choices(["a", "b"], weights=[9, 1], k=5)  # O(n + k log n) — weighted with replacement (90% "a", 10% "b")
random.sample(pop, k=3)               # O(k) — k UNIQUE items WITHOUT replacement → list
# ⚠️ sample() raises ValueError if k > len(pop), and TypeError on sets (3.11+) — use sorted(s) or list(s)

random.shuffle(lst)                   # O(n) — shuffles IN PLACE, returns None (⚠️ don't `x = random.shuffle(lst)`)
shuffled = random.sample(lst, len(lst))  # O(n) — new shuffled list without mutating lst

# Reproducibility: prefer an isolated Random instance over mutating global state
random.seed(42)                       # ⚠️ seeds the GLOBAL RNG (other code/tests can perturb it)
rng = random.Random(42)               # isolated RNG with the exact same API: rng.randint(), rng.choices(), rng.shuffle()
```

### Random strings & character constraints

Combine `string` constants (or your own alphabet) with `random.choices` / `secrets.choice`.

```python
import random, string

# Built-in character sets in `string`
string.ascii_lowercase                # "abcdefghijklmnopqrstuvwxyz"
string.ascii_uppercase                # "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
string.ascii_letters                  # lowercase + uppercase
string.digits                         # "0123456789"
string.hexdigits                      # "0123456789abcdefABCDEF"
string.punctuation                    # "!\"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~"

# Basic random string of length n (characters can repeat)
alphabet = string.ascii_letters + string.digits
"".join(random.choices(alphabet, k=12))  # O(k) — e.g. "aB9kQ2mZ0xLp"

# Custom / restricted alphabets
"".join(random.choices("ACGT", k=10))                              # O(k) — exact custom charset
no_ambiguous = "".join(c for c in alphabet if c not in "0O1lI")    # exclude look-alike chars
"".join(random.choices(no_ambiguous, k=8))                         # O(k) — human-friendly code

# Unique characters only (no repeats — requires k <= len(alphabet))
"".join(random.sample(string.ascii_uppercase, k=6))                # O(k) — e.g. "QMWXZA"

# Fixed pattern / segmented strings
f"{''.join(random.choices(string.ascii_uppercase, k=3))}-{random.randint(0, 9999):04d}"  # "KPT-0482"
"-".join("".join(random.choices(no_ambiguous, k=4)) for _ in range(3))                   # "A7bK-9mPx-qR4t"

# Required character-class constraints (e.g. >= 1 lower, >= 1 upper, >= 1 digit, >= 1 symbol)
def constrained_random_str(n: int, pools: list[str], rng=random) -> str:
    if n < len(pools):
        raise ValueError(f"length {n} < number of required classes ({len(pools)})")
    all_chars = "".join(pools)
    chars = [rng.choice(p) for p in pools] + [rng.choice(all_chars) for _ in range(n - len(pools))]
    rng.shuffle(chars)                # ⚠️ MUST shuffle — otherwise the first len(pools) positions are predictable
    return "".join(chars)

pools = [string.ascii_lowercase, string.ascii_uppercase, string.digits, "!@#$%"]
constrained_random_str(12, pools, rng=random.Random(42))  # deterministic for tests
# For passwords/keys, pass a CSPRNG: constrained_random_str(16, pools, rng=secrets.SystemRandom())
```

### Cryptographic randomness (secrets) & UUIDs

⚠️ **Never** use `random` for security — Mersenne Twister's internal state can be recovered after observing 624 32-bit outputs.

```python
import secrets, string, uuid

# Ready-made tokens (default: 32 random bytes = 256 bits of entropy)
secrets.token_hex(32)                 # O(n) — 64-char hex string (API keys, reset tokens)
secrets.token_urlsafe(32)             # O(n) — ~43-char URL-safe base64 string (session/OAuth tokens)
secrets.token_bytes(32)               # O(n) — 32 raw bytes

# Primitives
secrets.randbelow(100)                # O(1) — secure int in [0, 100)
secrets.choice(string.ascii_letters)  # O(1) — secure single element
"".join(secrets.choice(string.ascii_letters + string.digits) for _ in range(20))  # O(k) — secure custom string

# Full random.Random API backed by OS CSPRNG (adds .randint, .choices, .sample, .shuffle)
csprng = secrets.SystemRandom()
csprng.randint(100_000, 999_999)      # O(1) — secure 6-digit code
csprng.shuffle(deck)                  # O(n) — cryptographically unbiased shuffle in place

# Constant-time equality for tokens / HMACs (prevents timing side-channel leaks)
secrets.compare_digest(provided_token, expected_token)  # O(n) — ⚠️ don't use == on secrets

# Random UUIDs (v4 uses OS CSPRNG under the hood)
u = uuid.uuid4()                      # O(1) — UUID object
str(u)                                # "550e8400-e29b-41d4-a716-446655440000"
u.hex                                 # "550e8400e29b41d4a716446655440000" (no hyphens)
```

---

## Type hints

```python
from typing import Optional, Union, Any, Callable, Iterable, Iterator, TypeVar

# Built-ins ARE generics (3.9+) — no need for List, Dict, Tuple
xs: list[int]
m: dict[str, list[int]]
t: tuple[int, str, float]            # fixed shape
t: tuple[int, ...]                   # variable length, all int

# Optional / union — 3.10+ pipe syntax
x: int | None
x: int | str
# older equivalent: Optional[int] / Union[int, str]

# Callable
fn: Callable[[int, str], bool]
fn: Callable[..., bool]              # any args

# Type aliases
type UserId = int                    # 3.12+
UserId = int                         # older

# Generics
T = TypeVar("T")
def first(xs: list[T]) -> T:
    return xs[0]  # O(1)

# 3.12+ generic syntax (cleaner)
def first[T](xs: list[T]) -> T:
    return xs[0]  # O(1)
```

---

## Sum types (algebraic data types)

Python has no native `data` / tagged-union syntax (like Haskell or Rust). Model a closed set of cases with `Literal` or `Enum` when variants are just tags, or a union of `@dataclass(frozen=True)` classes when variants carry different payloads.

### Tag-only variants

```python
from enum import StrEnum
from typing import Literal

# Purely static (TypeScript string-literal union vibe) — plain str at runtime
type OpTag = Literal["create", "update", "delete"]  # 3.12+

# Static + runtime — closed set of real values (see Enums)
class Op(StrEnum):
    CREATE = "create"
    UPDATE = "update"
    DELETE = "delete"

Op("create")    # O(1) avg — Op.CREATE (raises ValueError on unknown string)
```

### Variants with payloads

```python
from dataclasses import dataclass
from typing import assert_never  # 3.11+

@dataclass(frozen=True)
class Create:
    data: dict[str, object]

@dataclass(frozen=True)
class Update:
    id: int
    changes: dict[str, object]

@dataclass(frozen=True)
class Delete:
    id: int

type Operation = Create | Update | Delete  # 3.12+ (older: Operation = Create | Update | Delete)

def apply(op: Operation) -> None:
    match op:
        case Create(data=data):
            ...
        case Update(id=id, changes=changes):
            ...
        case Delete(id=id):
            ...
        case _:
            assert_never(op)  # static error if a variant is missed; AssertionError at runtime
```

With dataclasses, `match` discriminates by class (`isinstance`), so you don't need an explicit `kind` tag field unless you're serializing to/from JSON (where a `kind: Literal["create"] = "create"` field or a `TypedDict` union works like TypeScript). `match` + `assert_never` gives exhaustiveness checking for `Literal`, `Enum`, and dataclass unions alike.

⚠️ Static vs. runtime: `Literal`, `|`, `type`, and `assert_never` are checked by static type checkers (`mypy`, `pyright`), not enforced by CPython at runtime. `Literal` does no runtime checking at all; `Enum`/`StrEnum` rejects unknown values when constructed via `Op(raw)`; dataclass unions give real runtime types (`isinstance`/`match`) and `assert_never` raises `AssertionError` on an unexpected variant, while full runtime validation of untrusted input requires explicit checks or a library like Pydantic.

---

## Protocols & abstract base classes

### Protocol

```python
from typing import Protocol

class Mailer(Protocol):
    def send(self, to: str, body: str) -> None: ...  # type the three dots literally

class ConsoleMailer:                 # matching send() is enough, no inheritance needed
    def send(self, to: str, body: str) -> None:
        print(to, body)              # O(output length)

def welcome(mailer: Mailer, email: str) -> None:
    mailer.send(email, "welcome")

welcome(ConsoleMailer(), "a@b.com")  # prints a@b.com welcome
```

### ABC — explicit inheritance

Use an abstract base class when related classes share behavior and Python should prevent instantiation until subclasses implement the required members. Think C++ pure virtual methods.

```python
from abc import ABC, abstractmethod

class BaseMailer(ABC):
    @property
    @abstractmethod                  # innermost decorator, below @property
    def sender(self) -> str: ...

    @abstractmethod
    def send(self, to: str, body: str) -> None:
        print(self.sender, "→", to)  # O(output length) — shared logging

    def welcome(self, to: str) -> None:
        self.send(to, "welcome")     # concrete method inherited as-is

class DebugMailer(BaseMailer):
    @property
    def sender(self) -> str:
        return "debug@example.com"

    def send(self, to: str, body: str) -> None:
        super().send(to, body)       # reuse the abstract method's implementation
        print(body)                  # O(output length)

# BaseMailer()                       # TypeError — sender and send are abstract
DebugMailer().welcome("a@b.com")     # logs sender → recipient, then prints welcome
```

⚠️ An abstract method can have a body. Subclasses still have to override it to become concrete. Python checks for the override at instantiation, leaving signature compatibility to type checkers.

---

## Dependency injection (constructor injection)

No framework needed — it's just "pass dependencies IN via `__init__` instead of building them inside." Makes code testable: swap real deps for fakes without monkeypatching.

Any object with a compatible `send(to, body)` works here. For static checking, annotate the constructor parameter as `mailer: Mailer` using the [Mailer protocol](#protocol).

```python
class SignupService:
    def __init__(self, mailer):              # ← injected here, not constructed inside
        self.mailer = mailer                 # O(1) avg — store it; the service doesn't pick the impl

    def register(self, email):
        self.mailer.send(email, "welcome")

# Production: wire the real deps once, at the entry point ("composition root")
class SmtpMailer:
    def send(self, to, body): ...            # real implementation
service = SignupService(SmtpMailer())

# Tests: inject a fake — no mock/patch needed, just any object with a .send()
class FakeMailer:
    def __init__(self): self.sent = []
    def send(self, to, body): self.sent.append((to, body))  # O(1) amortized

fake = FakeMailer()  # O(1)
SignupService(fake).register("a@b.com")
assert fake.sent == [("a@b.com", "welcome")]  # O(n) for n compared items

# ⚠️ Anti-pattern: building the dependency inside hardwires it & blocks testing
class Bad:
    def __init__(self):
        self.mailer = SmtpMailer()           # now you can't substitute it
```

---

## Concurrency: threading

```python
import threading, time

def worker(name, delay):
    time.sleep(delay)
    print(f"done {name}")  # O(output length)

t = threading.Thread(target=worker, args=("a", 1))
t.start()
t.join()                             # waits for completion and returns None
```

⚠️ `Thread` discards the worker's return value. To get it back, [use `ThreadPoolExecutor` and call `Future.result()`](#threadpoolexecutor).

```python
# Multiple
threads = [threading.Thread(target=worker, args=(n, 1)) for n in "abc"]  # O(n) thread operations
for t in threads: t.start()  # O(n) thread operations
for t in threads: t.join()  # O(n) thread operations

request = threading.local()          # Shared instance, separate attributes per thread
request.tag = "request-123"          # Sets this thread's tag only
getattr(request, "tag", None)        # None if unset in this thread
del request.tag                      # Clear before a pool worker handles another request

# Synchronization primitives — all support `with` (acquire/release) where it makes sense

# Lock — mutual exclusion; one holder at a time. The default choice.
# ⚠️ NOT guaranteed FIFO (OS mutex — waiters can wake in arbitrary order).
lock = threading.Lock()              # O(1)
with lock:
    shared_state += 1
lock.acquire(timeout=5)              # non-with form; returns False if it times out

# RLock — reentrant: the SAME thread can acquire it multiple times without deadlocking
rlock = threading.RLock()            # O(1) — use when a locked method calls another locked method

# Semaphore — allow up to N concurrent holders (e.g. cap to 10 in-flight requests)
sem = threading.Semaphore(10)  # O(1)
with sem: ...
# BoundedSemaphore — same, but raises if released more times than acquired (catches bugs)

# Event — one-shot/broadcast flag; any number of waiters wake when it's set
ready = threading.Event()            # O(1)
ready.wait()                         # block until set (optional timeout=)
ready.set(); ready.clear(); ready.is_set()  # O(w) to signal w waiters

# Condition — use when the question is "is this ARBITRARY PREDICATE over shared mutable
# state true right now?" (vs Event = one-shot boolean "did X happen?"). Waiter re-checks
# the predicate on each wake; whoever mutates the state calls notify() to prompt a re-check.
# ⚠️ A Condition IS a lock — every thread touching that state must use THIS same lock (via
#    `with cond:`), never a separate Lock alongside it, or there's no mutual exclusion.
cond = threading.Condition()              # O(1) — creates its own internal lock
cond = threading.Condition(existing_lock) # O(1) — OR wrap a lock you already have: adds wait/notify
                                          # to it without introducing a second lock
with cond:                                # acquires the lock (same one `with existing_lock` takes)
    # Neither raises TimeoutError; both release the lock while waiting and reacquire it on return:
    ok = cond.wait_for(lambda: queue_has_items, timeout=5)  # truthy (predicate's last value) if met, falsy on timeout
    ok = cond.wait(timeout=5)             # True if notified, False on timeout
with cond:                                # mutator side MUST also hold the lock
    queue.append(x); cond.notify()        # notify()/notify_all() — wake waiter(s) to re-check

# Barrier — N threads block until all N have arrived, then all proceed together
barrier = threading.Barrier(3)       # O(1)
barrier.wait()                       # returns once the 3rd thread arrives

# queue.Queue — thread-safe producer/consumer channel (NOT the same as collections.deque,
# which is just a fast container with no blocking/backpressure). This is how threads hand
# work to each other. (asyncio.Queue is the async-task analog — see asyncio section.)
import queue
# FIFO — get() returns items in the order they were put into the queue.
q = queue.Queue(maxsize=100)         # O(1) — 0 = unbounded; maxsize gives backpressure
# put() increments both counts. get() reduces queued items, task_done() reduces unfinished tasks.
# An empty queue can still have work in progress, so join() may still block.
q.put(item)                          # O(1) queue work per item, plus waiting — blocks if full (timeout= optional)
item = q.get()                       # O(1) queue work per item, plus waiting — blocks until an item is available
q.task_done()                        # O(1) count update, O(w) if waking w joiners — mark the just-gotten item as processed
q.join()                             # block until every put item has been task_done'd
# Python 3.13+: q.shutdown() wakes blocked producers and rejects new puts with queue.ShutDown.
# If the only writer fails, use q.shutdown(immediate=True) to discard queued work too.
# variants: queue.LifoQueue (stack), queue.PriorityQueue (min-heap of (priority, item))

# Stopping consumers: send a SENTINEL ("poison pill") — a unique marker meaning "no more work".
# Each consumer that sees it puts it back (for the others) and exits. One per worker also works.
STOP = object()                      # O(1) — unique sentinel; `is` comparison, never collides with data
def consumer(q):
    while (item := q.get()) is not STOP:  # O(1) queue work per item, plus waiting
        process(item)
    q.put(STOP)                      # O(1) queue work per item, plus waiting — re-queue so sibling consumers also see it, then return
# producer: after all real items, put STOP once per consumer (or once + re-queue as above)

# Daemon — dies with main program (won't keep process alive)
t = threading.Thread(target=worker, daemon=True)

# ⚠️ Threads CANNOT be cancelled from outside. threading.Thread has no .cancel().
# Cooperative stop: share an Event; the worker polls it and exits on its own.
stop = threading.Event()             # O(1)
def worker():
    while not stop.is_set():         # O(1) — check the flag each iteration
        do_a_chunk_of_work()
        stop.wait(1.0)               # nicer than time.sleep — wakes early when set
# main thread, to stop it:
stop.set(); t.join()                 # O(w) to signal w waiters, then waits for worker — signal, then wait for the worker to finish
# (There's a ctypes hack to inject an exception — don't.)

# ⚠️ GIL: Python threads do NOT parallelize CPU-bound work.
# Good for I/O (file, network, sleep), bad for math/parsing/etc.
# For CPU-bound work, use multiprocessing or ProcessPoolExecutor.
```

---

## Concurrency: thread/process pools

### Future API

A `concurrent.futures.Future` represents the eventual outcome of one operation. Both `ThreadPoolExecutor.submit()` and `ProcessPoolExecutor.submit()` return one. You can pass it around and read its result even after the pool shuts down.

```python
from concurrent.futures import Future

# For tests, create a Future without a pool and supply the result yourself.
fut = Future()
fut.done()                           # O(1) — False
fut.set_result(49)                   # marks it complete (normally the executor does this)
fut.result()                         # 49
```

Both pools use the same future states and methods.

```python
# PENDING (start) -----> RUNNING -----> FINISHED (returned or raised)
#     |
#     +-- cancel() succeeds ----------> CANCELLED

# For a nonblocking status check, start with done(). If False, use running() to distinguish running from queued.
# If True, check cancelled() first. Otherwise, exception() is None on success and returns the error on failure.
fut.done()                           # O(1) — True if finished or cancelled
fut.running()                        # O(1) — False while PENDING, True only while RUNNING
fut.cancel()                         # False if already running or finished
fut.cancelled()                      # O(1) — True if successfully cancelled
fut.result(timeout=5)                # waits up to 5 seconds, returns the value or raises the worker's error
fut.exception()                      # waits, then returns the exception or None on success

import functools

cb = functools.partial(print, "Job 7")  # cb(fut) calls print("Job 7", fut)
fut.add_done_callback(cb)            # calls cb(fut) on completion, immediately if already done

from concurrent.futures import wait, as_completed, ALL_COMPLETED, FIRST_COMPLETED, FIRST_EXCEPTION

# wait() returns two sets. ALL_COMPLETED (default) shares one timeout across the batch.
# FIRST_COMPLETED returns on any finish. FIRST_EXCEPTION waits for a failure or all jobs to finish.
done, pending = wait(futures, timeout=5, return_when=ALL_COMPLETED)

# Alternatively, stream futures as they finish. Already-finished futures come first in any order.
# ⚠️ as_completed() tracks a fixed batch. Futures appended inside the loop are ignored.
# For a changing set, call wait(..., return_when=FIRST_COMPLETED) again after each refill.
for fut in as_completed(futures):
    print(fut.result())
```

⚠️ Both `result()` and `exception()` raise `CancelledError` on cancellation and `TimeoutError` if their timeout expires. A timeout leaves the task running or pending.

### ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor, as_completed, wait
from pathlib import Path

def size(path):
    return path.stat().st_size

paths = list(Path(".").glob("*.md"))

# Blocking I/O — reuse up to 8 threads, queue the rest
with ThreadPoolExecutor(max_workers=8, thread_name_prefix="files") as ex:
    fut = ex.submit(size, Path("python.md"))  # returns a Future immediately
    nbytes = fut.result()                     # waits for the value or re-raises the error

    # Input order — a slow first file holds up later results
    sizes = list(ex.map(size, paths))         # O(n) submissions up front
    # ex.map(size, paths, buffersize=32)      # 3.14+ — limit how far submission runs ahead

    # Completion order — submit the whole batch before waiting
    by_future = {ex.submit(size, p): p for p in paths}  # O(n) — keep the input for each result
    for fut in as_completed(by_future):
        print(by_future[fut], fut.result())   # catch OSError here to continue after a failure
# Exiting 'with' calls shutdown() and waits, even after a timeout.
# Shutdown doesn't re-raise worker errors. Read results to see them.

# Manual shutdown — pick ONE variant in finally
ex = ThreadPoolExecutor(max_workers=8)
try:
    futures = [ex.submit(size, p) for p in paths]
    # wait(futures)                           # wait for a batch without closing the pool
    total = sum(f.result() for f in as_completed(futures))
finally:
    ex.shutdown()                             # run queued work and wait
    # ex.shutdown(wait=False)                 # run queued work and return immediately
    # ex.shutdown(cancel_futures=True)        # 3.9+ — cancel queued work, wait for running calls
    # ex.shutdown(wait=False, cancel_futures=True)  # cancel queued work and return immediately

# ⚠️ Running calls continue even with wait=False. Python waits for them at exit.
# ⚠️ Once shutdown starts, submit() and map() raise RuntimeError, even from workers.
# For nested work, submit children from the caller before leaving with.
# Waiting on children inside the same pool can deadlock if all workers are busy.

# CPU-bound — same API, picklable functions, arguments and results
# from concurrent.futures import ProcessPoolExecutor
# if __name__ == "__main__":
#     with ProcessPoolExecutor() as ex:
#         results = list(ex.map(heavy_calc, inputs))
```

---

## Concurrency: asyncio

| I want to… | Reach for |
|---|---|
| [Tell a coroutine, Task and Future apart](#coroutines-tasks-and-futures) | `await coro` runs it in this task. `create_task(coro)` gives it its own task. |
| [Run one coroutine and get its result](#call-a-coroutine-then-await-it) | `result = await fetch(url)` |
| [Schedule work now and await it later](#schedule-a-task-then-wait-for-its-result) | `task = asyncio.create_task(fetch(url))` |
| [Wait for one task's result](#schedule-a-task-then-wait-for-its-result) | `await task` raises the task's error on failure. |
| [Read a finished task's result](#awaitable-callbacks-and-future-results) | `task.result()` raises the task's error on failure. It never waits. |
| [Give other ready tasks a turn](#when-does-the-event-loop-get-a-turn) | `await asyncio.sleep(0)` |
| [Keep blocking I/O off the event loop](#when-does-the-event-loop-get-a-turn) | `await asyncio.to_thread(fn, arg)` |
| [Collect results in input order](#asynciogather) | `await asyncio.gather(*tasks)` raises the first child error. |
| [Collect errors as values](#asynciogather) | `await asyncio.gather(*tasks, return_exceptions=True)` returns child errors in the list. |
| [Process results in completion order](#asyncioas_completed) | `asyncio.as_completed(tasks)` |
| [Wait for the first completion](#asynciowait) | `await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)` leaves child errors on the tasks. |
| [Cancel siblings if one task fails](#taskgroup--finish-together-or-cancel-siblings-311) | `async with asyncio.TaskGroup() as group:` |
| [Share a time limit across several awaits](#timeouts) | `async with asyncio.timeout(seconds):` |
| [Limit simultaneous operations](#locks-events-and-concurrency-limits) | `asyncio.Semaphore(limit)` |
| [Bound the backlog of waiting items](#queues--backpressure-and-shutdown) | `asyncio.Queue(maxsize=limit)` |

### Coroutines, Tasks and Futures

**Where does the first task come from?** In the example below, `asyncio.run(main())` creates a task to run `main`. When `main` does `await fetch("a")`, that same task runs `fetch`. Only one task is involved.

| What you have | Example | What it does |
|---|---|---|
| Coroutine function | `fetch` | Call it to create a coroutine object. You can pass the function itself as a callback. |
| Coroutine object | `coro = fetch("a")` | One call, ready to run. Its body starts when you await it directly or a task runs it. |
| Task | `task = asyncio.create_task(coro)` | The event loop schedules the coroutine to run independently. You can await the task later for its result. |
| Plain Future | `fut = loop.create_future()` | Holds an eventual result or exception. It runs no code itself. A callback can supply the result with `fut.set_result(42)`. |

An **awaitable** is anything you can use with `await`. The last three rows qualify. A coroutine object is single-use. You can await a Task or Future repeatedly without repeating the work.

### Call a coroutine, then await it

```python
import asyncio

async def fetch(url: str, delay: float = 0.01) -> str:
    await asyncio.sleep(delay)       # stand-in for network I/O
    return f"data from {url}"        # O(output length)

async def main():
    coro = fetch("a")                # creates a coroutine object. No code in fetch has run yet.
    a = await coro                   # run it in this task until it returns or raises
    b = await fetch("b")             # sequential — b starts after a finishes
    print(a, b)

if __name__ == "__main__":           # run only when launched as a script
    asyncio.run(main())              # creates the event loop, runs main(), then closes the loop

# Already inside async code? Use await main(). A nested asyncio.run() raises RuntimeError.
# ⚠️ Forget to await or schedule a coroutine and its body never runs (RuntimeWarning).
# Awaiting the same coroutine object twice raises RuntimeError. Call fetch() again for fresh work.
```

Each snippet below assumes you're inside `async def main()` with `asyncio` and `fetch()` available. Run alternatives separately.

### Schedule a task, then wait for its result

```python
# Which task runs the same function in each case?
async def who_am_i():
    return asyncio.current_task()

caller = asyncio.current_task()
direct = await who_am_i()
child = asyncio.create_task(who_am_i())
# Raises the child's error on failure or CancelledError if the child was cancelled.
scheduled = await child

print(direct is caller)              # True — direct await stays in the caller
print(scheduled is caller)           # False — create_task gave the second call its own task
print(scheduled is child)            # True — that's the task we just awaited
```

```python
slow = asyncio.create_task(fetch("a", delay=0.1))  # like executor.submit(), no .start()
fast = asyncio.create_task(fetch("b"))             # both are scheduled before we wait

a = await slow                       # only this caller waits. The fast task can finish meanwhile.
b = await fast                       # returns immediately if fast already finished

# asyncio.create_task(coro) requires a coroutine. Prefer it when you have one.
# asyncio.ensure_future(aw) accepts any awaitable, e.g. a callback's Awaitable[int] result.
# It returns an existing asyncio Task or Future unchanged and schedules other awaitables as Tasks.

# Default scheduling, one event loop thread. Only one task runs Python at a time.
# caller   schedule both ── await slow ─────────────────────► await fast ── return
# slow                      start ── waiting for I/O ── done
# fast                         start ── I/O ── done
#
# ⚠️ Scheduled doesn't mean started. By default the loop gets a turn when the caller suspends.
# If one job needs another to reach a specific point first, signal it explicitly (see Event below).
# Keep a reference to each task until it's finished and retrieve its result or exception.
```

### When does the event loop get a turn?

```python
# An await can finish without suspending, e.g. awaiting a task that's already done.
# sleep(0) always suspends this task so other ready work can run, with no timed delay.
loop = asyncio.get_running_loop()
loop.call_soon(print, "second")      # schedule a callback for the next loop turn
print("first")
await asyncio.sleep(0)               # the ready callback runs while this task is suspended
print("third")

# ⚠️ A slow synchronous call still blocks the loop until it returns, even inside async def.
# For blocking I/O (file reads, requests.get, time.sleep), keep the loop free during the call.
from pathlib import Path
text = await asyncio.to_thread(Path(path).read_text, encoding="utf-8")

# Cancelling the await won't stop an already-running thread. Keep thread boundaries explicit.
```

### Awaitable callbacks and Future results

```python
from collections.abc import Awaitable, Callable

# Read each callback's return type to decide what to await.
# job: Callable[[], Awaitable[int]]  → await job() gives an int
# visit: Callable[[int], None]       → visit(value) runs synchronously
value = await job()                  # a coroutine, Task or Future can all be awaited
visit(value)                         # ⚠️ await visit(value) would try to await None

# A Task is a kind of Future. Its coroutine supplies the result.
# Here a callback supplies the result of a plain Future instead.
loop = asyncio.get_running_loop()
fut = loop.create_future()

def on_ready():
    if not fut.done():
        fut.set_result(42)

loop.call_soon(on_ready)             # schedule the callback on this loop
value = await fut                    # 42

# Task / asyncio.Future inspection. You can await the same one repeatedly.
# task.done()        finished, failed or cancelled
# task.cancelled()   finished by propagating CancelledError
# task.result()      raises the stored error on failure, returns the value on success
# task.exception()   returns the stored error on failure, returns None on success
# Both raise InvalidStateError while pending and CancelledError if cancelled.
# Neither waits. Use await task to wait and get the value or raise the error.
# ⚠️ A concurrent.futures.Future from a thread pool can block on result().
```

### Running things concurrently — gather, as_completed and wait

For examples that take `tasks`, start with `tasks = [asyncio.create_task(fetch(u)) for u in urls]`.

#### asyncio.gather

```python
# Schedule coroutines together and collect results in INPUT order. O(n) bookkeeping.
coros = [fetch(url) for url in urls]
# Raises the first child error by default. A cancelled child raises CancelledError.
# Unfinished siblings can keep running.
results = await asyncio.gather(*coros)
# ⚠️ Unpack a list with *. gather(coros) passes one list and raises TypeError.
# ⚠️ [await fetch(url) for url in urls] runs one request at a time.

urls = list(urls)                    # preserve a one-shot iterator for zip()
# Does not raise child errors. Waits for all children and returns errors as list items.
# e.g. ['data from a', ValueError('bad URL'), CancelledError('')]
results = await asyncio.gather(*(fetch(u) for u in urls), return_exceptions=True)
for url, result in zip(urls, results):
    if isinstance(result, BaseException):  # includes a cancelled child
        print(url, "failed", result)
    else:
        print(url, result)

# ⚠️ With either setting, cancelling gather itself still cancels unfinished children.
```

#### asyncio.as_completed

```python
# Process results in COMPLETION order. O(n) bookkeeping.
# Plain for can hand you a coroutine before ANY task has finished.
for next_completion in asyncio.as_completed(tasks):
    # Raises the next completed task's error if it failed.
    result = await next_completion   # wait here only if no completion is queued
    print(result)

# Python 3.13+ alternative — async for waits before entering the loop body.
async for task in asyncio.as_completed(tasks):
    print(task.result())             # original task, already done. Returns its value or raises its error.

# ⚠️ Exit either loop early and remaining tasks keep running. See the finally block below.
```

#### asyncio.wait

```python
# Pass ONE collection. Get two SETS of the original Tasks or Futures. O(n) bookkeeping.
# Does not raise child errors, even with FIRST_EXCEPTION. Inspect each task in done.
done, pending = await asyncio.wait(tasks, timeout=5, return_when=asyncio.FIRST_COMPLETED)
# FIRST_COMPLETED — success, error or cancellation. Several may finish together.
# FIRST_EXCEPTION — first exception, otherwise wait for all. ALL_COMPLETED is the default.
# A timeout can leave done empty. Pending tasks keep running.
# ⚠️ Bare coroutines are rejected in 3.11+. await asyncio.wait([]) raises ValueError.
# With empty input, await asyncio.gather(*[]) returns [].
for task in done:
    print(task.result())             # read each value or re-raise its error

# Alternative — keep only the first completion and clean up the whole batch.
if not tasks:
    return None
try:
    done, pending = await asyncio.wait(tasks, timeout=5, return_when=asyncio.FIRST_COMPLETED)
    if not done:
        raise TimeoutError
    return done.pop().result()       # arbitrary winner on a tie
finally:
    for task in tasks:
        task.cancel()                # harmless for finished tasks
    # Wait for cleanup, then discard the list, including any CancelledError objects.
    await asyncio.gather(*tasks, return_exceptions=True)
```

### Async iteration & generators

```python
from collections.abc import AsyncIterable, AsyncIterator

# async def WITH yield creates an async generator. Calling it gives an iterator.
async def uppercase(strings: AsyncIterable[str]) -> AsyncIterator[str]:
    async for text in strings:       # wait for the next item as needed
        yield text.upper()           # return ONE item. Resume here on the next request.

# yield hands a value to the consumer. sleep(0) hands control to the event loop.
# ⚠️ Consume uppercase(strings) with async for. Plain for, await and enumerate won't work on it.
# __aiter__ returns the iterator. __anext__ returns an awaitable. StopAsyncIteration ends it.
# An empty string or b"" can be a perfectly valid item.

async def fetch_pages(url, get):
    while url:
        page = await get(url)
        yield page                   # lazy — one page at a time
        url = page.next_url

pages = fetch_pages(start, get)
first = await anext(pages, None)  # one page, or None if exhausted (3.10+)
# Async list comprehensions (3.6+) collect the remaining results in memory.
kept = [p async for p in pages if await keep(p)]  # O(n) iterations
```

```python
# Closing a suspended generator raises GeneratorExit right at the yield.
# ⚠️ It inherits from BaseException, so except Exception won't catch it.
from contextlib import aclosing

async def letters():
    try:
        yield "a"
        yield "b"
    except GeneratorExit:            # optional — only if you need to detect closure
        print("closed early")
        raise                        # aclose() handles GeneratorExit for the caller
    finally:
        print("cleanup")             # runs on exhaustion, close or error. You can await here.

stream = letters()
print(await anext(stream))       # a — paused at the first yield
await stream.aclose()            # prints "closed early", then "cleanup"

# ⚠️ break alone doesn't guarantee prompt cleanup. aclosing (3.10+) awaits
# stream.aclose() on block exit, even if the consumer raises an exception.
async with aclosing(letters()) as stream:
    async for letter in stream:
        break                    # same two messages when the async with block exits

both = [letter async for letter in letters()]  # normal exhaustion prints only "cleanup"
assert both == ["a", "b"]
```

### Async context managers

```python
# 1. Consume an existing async context manager.
# AsyncContextManager[Connection] tells you that conn will be a Connection.
async with manager as conn:          # Python binds the result of await manager.__aenter__() to conn
    rows = await conn.execute(sql)   # you await the work inside the block
# Once entry succeeds, Python awaits manager.__aexit__() on the way out,
# even if the block returns early, raises an exception or gets cancelled.

# 2. Create a manager like the one above with @asynccontextmanager.
from contextlib import asynccontextmanager

# connect is an async function that takes a DSN and returns an open database connection.
# dsn (data source name) is a string identifying the database, e.g. "postgresql://localhost/app".
@asynccontextmanager
async def connection(connect, dsn):
    conn = await connect(dsn)        # entry runs the code up to yield
    try:
        yield conn                   # yield once to supply the "as" value, then pause during the block
    finally:
        await conn.close()           # exit runs cleanup, including on errors and cancellation

manager = connection(connect, dsn)   # creates the manager. The connection opens on entry.
```

### Cancellation

```python
# In the caller, cancel() requests cancellation at the task's next opportunity.
# Directly awaiting a cancelled task raises CancelledError in the waiter too.
task.cancel()                    # False if already done. True doesn't guarantee cancellation.
await asyncio.wait({task})       # waits for completion without raising the worker's error or cancellation
if not task.cancelled():
    task.result()                # raises the worker's error on failure. Discard the value on success.

# Inside the task, cancellation is cooperative. A CPU loop with no suspension can delay it indefinitely.
# ⚠️ A task cancelled before it starts may never enter its try/finally.
# CancelledError inherits from BaseException (3.8+), so except Exception misses it.
try:
    await work()
except asyncio.CancelledError:
    print("stopping")            # only catch it if you need cancellation-specific handling
    raise                        # swallowing it can break TaskGroup and timeouts
finally:
    await cleanup()              # also runs on success or an ordinary exception

# asyncio.shield — finish saving a draft before passing cancellation on.
# Assume save_draft() succeeds and the caller is cancelled at most once.
save = asyncio.create_task(save_draft())
try:
    # Raises the save's own exception if it fails.
    await asyncio.shield(save)   # cancelling this caller leaves the save running
except asyncio.CancelledError:
    await save                   # wait for the SAME save, even if it already finished
    raise                        # now the caller's cancellation can propagate

# ⚠️ shield protects the save. The caller still gets CancelledError immediately.
# A direct save.cancel() or a second cancellation during plain await save can stop it.
```

### Timeouts

```python
# asyncio.timeout() (Python 3.11+)
# When the deadline expires, asyncio.timeout() requests cancellation of the CURRENT task.
# Cancellation can propagate through whatever that task is awaiting at the time.
#
# await a                       → cancels a
# await asyncio.gather(a, b)    → cancels each unfinished task in the batch
# await asyncio.wait({a, b})    → a and b keep running
# await asyncio.shield(a)       → a keeps running
#
# ⚠️ Creating a task inside the block doesn't tie it to the deadline.
# If you create a, b and c but await only asyncio.gather(a, b), c keeps running.
#
# Inside the block, the current task sees CancelledError at the interrupted await.
# Tasks cancelled through that await also receive CancelledError.
# If the timeout's CancelledError exits the block, the context manager converts it
# to TimeoutError for the current task only. Catch TimeoutError outside.

try:
    async with asyncio.timeout(2):      # one shared budget for both awaits
        a = await fetch("a")
        b = await fetch("b")
        pair = (a, b)
except TimeoutError:
    pair = None

# wait_for() applies a deadline to ONE awaitable and cancels it on timeout.
try:
    # Raises fetch's own exception if it fails before the deadline.
    result = await asyncio.wait_for(fetch(url), timeout=2)
except TimeoutError:                    # asyncio.TimeoutError before 3.11
    result = None                         # cancellation cleanup can take extra time

# Stop waiting without cancelling work shared with another caller.
try:
    result = await asyncio.wait_for(asyncio.shield(task), timeout=2)
except TimeoutError:
    result = None                         # the owner still holds and awaits task
```

### TaskGroup — finish together or cancel siblings (3.11+)

```python
# Prefer a group when the work belongs together and one failure should stop the rest.
async with asyncio.TaskGroup() as group:
    a = group.create_task(fetch("a"))
    b = group.create_task(fetch("b"))
results = a.result(), b.result()            # normal exit waits for every group member

# An ordinary child failure cancels unfinished siblings. The group waits for cleanup,
# then raises an ExceptionGroup containing failures, excluding sibling cancellations.
# A child cancellation alone doesn't trigger this. Use except* to handle grouped errors.
# A running member can add children to the same active group, even while the group
# is waiting to exit. Unlike a pool in shutdown, the group accepts them until the last
# task finishes (unless the group is aborting). Use group.create_task() to enroll them.
```

### Locks, events and concurrency limits

```python
# Use these within one event loop. They aren't thread-safe.
# Lock — keep each pair of writes together.
# Guaranteed FIFO (deque of waiter Futures, no barging, cancellation-safe) — unlike threading.Lock.
lock = asyncio.Lock()                   # create once so all writers share it

async def write_pair(first, second):
    async with lock:
        await write(first)              # other tasks can run, but the lock stays held
        await write(second)             # ⚠️ slow I/O here delays every waiter on this lock

await asyncio.gather(write_pair("a", "b"), write_pair("c", "d"))

# Event — start a client as soon as the server is listening, while it keeps serving.
ready = asyncio.Event()                 # initially clear

async def serve():
    await server.listen()
    ready.set()                         # O(w) — wake all w waiters. clear() resets the flag.
    await server.handle_one_request()

async with asyncio.TaskGroup() as group:
    group.create_task(serve())
    await ready.wait()                  # returns immediately if already set
    await request()

# Semaphore — cap simultaneous requests. TaskGroup has no max_workers.
slots = asyncio.Semaphore(limit)        # O(1) setup, use a positive limit

async def one(url):
    async with slots:                   # release on return, error or cancellation
        return await fetch(url)

async with asyncio.TaskGroup() as group:
    tasks = [group.create_task(one(u)) for u in urls]
results = [task.result() for task in tasks]

# ⚠️ Still O(n) tasks. For a large stream, bound the backlog AND the worker count.
```

### Queues — backpressure and shutdown

```python
# FIFO like queue.Queue. Operations suspend the caller when they need to wait.
# q = asyncio.Queue(maxsize=100)     O(1) setup. Zero (the default) is unbounded.
# await q.put(item)                  wait for space. q.put_nowait(item) raises asyncio.QueueFull.
# item = await q.get()               wait for data. q.get_nowait() raises asyncio.QueueEmpty.
# q.qsize(), q.empty(), q.full()     O(1). FIFO put/get are O(1) apart from waiting and wakeups.
# asyncio.PriorityQueue()            O(log n) put/get, smallest first. Use a tie-breaker for equal priorities.
# asyncio.LifoQueue()                O(1) amortized, newest first.

# Each put adds one unfinished item. get removes it from the queue, task_done marks it handled.
# ⚠️ An empty queue can have busy workers. join waits for the unfinished count to reach zero.
if workers < 1:
    raise ValueError("need at least one worker")
q = asyncio.Queue(maxsize=100)
STOP = object()

async def consume():
    while True:
        item = await q.get()
        try:
            if item is STOP:
                return
            await process(item)
        finally:
            q.task_done()               # once per get, INCLUDING STOP. O(w) to wake w joiners.

async with asyncio.TaskGroup() as group:
    for _ in range(workers):
        group.create_task(consume())
    for item in items:                  # producer slows down when the queue fills
        await q.put(item)
    for _ in range(workers):
        await q.put(STOP)               # one sentinel per worker, no leftover sentinel
    await q.join()                      # drain items. Group exit waits for the workers.

# Alternative without sentinels — finish producing, await q.join(), then cancel and await
# the consumers. join() alone leaves them waiting in get().
```

See also [asyncio streams](#asyncio-streams) · [Python's task and cancellation reference](https://docs.python.org/3/library/asyncio-task.html) · [Queue API](https://docs.python.org/3/library/asyncio-queue.html).

---

## Files & sockets (streaming I/O)

### Files

```python
# open(path) defaults to "rt" ("r"): read an existing text file.
# "w" creates or truncates immediately, "a" appends or creates, "x" fails if present.
# "t" = text (str — always pass encoding="utf-8" so it doesn't depend on OS locale).
# "b" = bytes ("rb", "wb", no encoding).
# "+" = read and write: "r+" keeps contents, "w+" truncates.
# errors= (text mode, on invalid UTF-8 bytes):
#   "strict"  (default) → raises UnicodeDecodeError
#   "replace"           → substitutes "\ufffd" replacement char
#   "ignore"            → silently drops bad bytes
# ⚠️ "replace"/"ignore" mask corruption — prefer binary mode ("rb") for untrusted/partial files.

with open("out.txt", "w", encoding="utf-8") as f:  # create or overwrite
    f.write("Hello, world!\n")         # O(n) - write() adds no newline of its own

with open("out.txt", "a", encoding="utf-8") as f:  # append to the same file
    f.write("Second line\n")           # O(n) - keeps the first line

# Line iteration is LAZY — doesn't load the file into memory
with open("big.log", encoding="utf-8") as f:
    for line in f:                       # O(line length) — line includes the trailing \n
        process(line.rstrip())           # O(line length)

# Read in chunks (binary or text) — for large files / media
CHUNK = 64 * 1024
with open("video.mp4", "rb") as f:
    while chunk := f.read(CHUNK):        # O(k) per k-byte chunk — walrus: stops when read() returns b""
        process(chunk)

# Streaming copy — never holds whole file in RAM
import shutil
with open("src", "rb") as src, open("dst", "wb") as dst:
    shutil.copyfileobj(src, dst)         # O(n) for n bytes/characters — does the chunked read/write for you

# Hash a huge file without loading it
import hashlib
h = hashlib.sha256()  # O(1)
with open("big.bin", "rb") as f:
    while chunk := f.read(64 * 1024):  # O(k) per k-byte chunk
        h.update(chunk)  # O(k) for k bytes
digest = h.hexdigest()  # O(1)

# Seeking & truncating in place (use binary "r+b" — byte offsets are exact & safe on UTF-8)
# f.seek(offset, whence): os.SEEK_SET (start), os.SEEK_CUR (here), os.SEEK_END (end)
# f.tell() → current byte offset (⚠️ raises OSError inside `for line in f:` — use f.readline())
# f.truncate(n) → resize file to n bytes (default: current pos), O(1) without copying
def trim_incomplete_tail(path: str) -> None:
    with open(path, "r+b") as f:
        f.seek(0, os.SEEK_END)
        pos = f.tell() - 1             # start at last byte (use tell()-2 to drop a \n-terminated last line)
        while pos >= 0:
            f.seek(pos, os.SEEK_SET)
            if f.read(1) == b"\n":
                f.truncate(pos + 1)    # keep '\n' so the next append starts on a new line
                return
            pos -= 1
        f.truncate(0)                  # no '\n' found → entire file was incomplete
```

#### Did the write succeed? Durability ladder

```python
# Writes are BUFFERED, so "succeeded" has levels:
#   f.write(data)   → only in PYTHON's buffer (not even at the OS yet)
#   f.flush()       → handed to the OS, but still in its page cache (lost on power loss)
#   os.fsync(fd)    → physically on disk (survives power loss)
#   exiting `with`  → flush + close, but does NOT fsync

# ⚠️ How you KNOW a write worked: a buffered write often does NOT raise at f.write() —
# disk-full / I/O errors surface at flush()/close(). So let close() run and DON'T swallow it:
with open("out.txt", "w", encoding="utf-8") as f:
    f.write(data)  # O(n) for n bytes/characters
# reaching here without an exception = data made it to the OS successfully

# Need it truly durable (DBs, important state)? flush + fsync, then atomic-rename a temp file:
import os
with open("out.txt.tmp", "w", encoding="utf-8") as f:
    f.write(data)                    # O(n) for n bytes/characters
    f.flush(); os.fsync(f.fileno())  # force to physical disk
os.replace("out.txt.tmp", "out.txt") # O(1) filesystem calls — atomic on POSIX (see Pickling for the same pattern)
```

### Sockets — TCP is a stream, not messages

`recv()` can return **fewer** bytes than requested, and returns `b""` when the peer closes. You have to build framing yourself.

```python
import socket

# Read EXACTLY n bytes — for length-prefixed / fixed-size binary protocols
def recv_exact(sock, n):  # O(n) data copying for n bytes received
    buf = bytearray()  # O(1)
    while len(buf) < n:  # O(1) per check
        chunk = sock.recv(n - len(buf))  # O(k) for k bytes
        if not chunk:  # O(1) per check
            raise ConnectionError("socket closed early")
        buf.extend(chunk)  # O(k) amortized for k bytes
    return bytes(buf)  # O(n) for n bytes/characters

# Drain until peer closes (for read-until-EOF protocols)
def recv_all(sock):  # O(n) data copying for n bytes received
    chunks = []  # O(1)
    while chunk := sock.recv(64 * 1024):  # O(k) for k bytes
        chunks.append(chunk)  # O(1) amortized
    return b"".join(chunks)  # O(n) for n bytes/characters

# Line-oriented protocols (HTTP/1, SMTP, IRC…) — makefile() wraps the socket
# as a file-like object so you get the same lazy line iteration as files
with sock.makefile("rb") as f:
    for line in f:                       # O(line length)
        if line == b"\r\n":              # O(1) per check — blank line ends HTTP headers
            break
        process_header(line)
```

### asyncio streams

Same chunk/line/exact patterns, but using `await` and an `asyncio.StreamReader`.

```python
# Client
reader, writer = await asyncio.open_connection("example.com", 80)
writer.write(b"GET / HTTP/1.0\r\n\r\n")  # O(k) for k bytes
await writer.drain()                     # flow control: wait if send buffer is full

data  = await reader.read()              # O(n) for n bytes/characters — read everything until EOF
chunk = await reader.read(64 * 1024)     # O(k) for k bytes — up to N bytes
line  = await reader.readline()          # O(line length) — through next \n (or empty at EOF)
exact = await reader.readexactly(8)      # O(k) for k bytes — exactly 8 bytes or IncompleteReadError
async for line in reader:                # O(n) total for n bytes — lazy line iteration, like file objects
    ...

writer.close()
await writer.wait_closed()

# Server
async def handle(reader, writer):  # O(k) data work for a k-byte line
    line = await reader.readline()  # O(line length)
    writer.write(b"got it\n")  # O(k) for k bytes
    await writer.drain()
    writer.close()
    await writer.wait_closed()

server = await asyncio.start_server(handle, "0.0.0.0", 8888)
async with server:
    await server.serve_forever()
```

---

## JSON

The portable, human-readable, cross-language format. Use this for anything leaving your program (APIs, config, untrusted input) — contrast with [Pickling](#pickling-serialize-python-objects-to-disk) below.

```python
import json

# In memory: object <-> string  (same dump/dumps naming as pickle)
s   = json.dumps(obj)                # O(n) for n bytes/characters — object → JSON string  (note the 's')
obj = json.loads(s)                  # O(n) for n bytes/characters — JSON string → object  (⚠️ JSONDecodeError on malformed input)

# To/from disk — TEXT mode "w"/"r" (JSON is text, unlike pickle's binary)
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(obj, f)                # O(n) for n bytes/characters — dump = write to file (no 's')
with open("data.json", encoding="utf-8") as f:
    obj = json.load(f)               # O(n) for n bytes/characters — load = read from file

# Output options
json.dumps(obj, indent=2)            # O(output length) — pretty-printed, indented
json.dumps(obj, sort_keys=True)      # O(output length + sum of k log k for each object of k keys) — deterministic key order
json.dumps(obj, ensure_ascii=False)  # O(n) for n bytes/characters — keep unicode literal instead of \uXXXX escapes

# Type mapping: dict↔object, list/tuple→array, str↔string, int/float↔number,
#               True/False↔true/false, None↔null
# ⚠️ tuples come back as LISTS. dict keys come back as STRINGS (JSON keys must be strings).
# ⚠️ NOT serializable by default: datetime, set, bytes, Decimal, dataclasses, custom objects
#    → dumps() raises TypeError on these unless you pass default= (below).

# Serialize the unsupported types via default= (called for anything json can't handle)
json.dumps({"when": now}, default=str)          # O(output length) plus custom conversions — stringify dates/Decimal/etc.
```

### Dataclasses to/from JSON

`dataclasses.asdict()` recursively turns nested dataclasses into plain dicts/lists for `json.dump`/`json.dumps`, **but there is no stdlib reverse (`from_dict`)**. For a flat dataclass of JSON primitives, `MyClass(**raw)` works — as soon as dataclasses are nested, `Outer(**raw)` leaves inner fields as plain `dict`s. Reversing that generically requires reflection or a library (`pydantic`, `cattrs`); with the stdlib, the cleanest pattern is a manual `@classmethod` `from_dict` on each dataclass:

```python
from dataclasses import asdict, dataclass
from typing import Any, Self  # Self is 3.11+

@dataclass
class Address:
    city: str
    zip_code: str

    @classmethod
    def from_dict(cls, d: dict[str, Any]) -> Self:
        return cls(city=d["city"], zip_code=d["zip_code"])  # flat dataclass: cls(**d) also works

@dataclass
class User:
    name: str
    home: Address
    previous: list[Address]

    @classmethod
    def from_dict(cls, d: dict[str, Any]) -> Self:
        return cls(
            name=d["name"],
            home=Address.from_dict(d["home"]),
            previous=[Address.from_dict(a) for a in d["previous"]],
        )

# Save: dataclass → dict → JSON
with open("user.json", "w", encoding="utf-8") as f:
    json.dump(asdict(user), f)               # O(nodes copied + output length) for tree-shaped data

# Restore: JSON → dict → dataclass (User(**raw) would leave home & previous as plain dicts)
with open("user.json", encoding="utf-8") as f:
    user2 = User.from_dict(json.load(f))     # O(n) for n bytes/nodes
```

---

## Pickling (serialize Python objects to disk)

Turns almost any object (dicts, dataclasses, nested graphs, cycles) into bytes and back. Python-only, binary, not human-readable.

```python
import pickle

user = {"name": "Alex", "scores": [1, 2, 3]}   # O(n) for n entries/items — any ordinary object

blob = pickle.dumps(user)            # O(n) for ordinary data of serialized size n — object → bytes  (note the 's')
user = pickle.loads(blob)            # O(n) for ordinary data of serialized size n — bytes → object

# To/from disk — binary mode "wb"/"rb" (pickle is bytes, not text)
with open("data.pkl", "wb") as f:
    pickle.dump(user, f)             # O(n) for ordinary data of serialized size n — dump = write to file (no 's')
with open("data.pkl", "rb") as f:
    user = pickle.load(f)            # O(n) for ordinary data of serialized size n — load = read from file

# ⚠️ Dumping straight onto the real path corrupts it if you crash mid-write.
# Safe overwrite (any file, not just pickle): temp file → fsync → atomic rename
import os
with open("data.pkl.tmp", "wb") as f:
    pickle.dump(user, f)             # O(n) for ordinary data of serialized size n
    f.flush(); os.fsync(f.fileno())  # force bytes to disk, not just OS cache
os.replace("data.pkl.tmp", "data.pkl")   # O(1) filesystem calls — atomic on POSIX; old file intact until here

# ⚠️ NEVER unpickle untrusted data — load() can run arbitrary code (RCE). Use JSON.
# ⚠️ Not stable: tied to your Python version + class definitions. Caches, not archives.
# ⚠️ Can't pickle: open files/sockets, locks, lambdas, local funcs, most generators.
```

### Streaming large data

`dump`/`load` already write/read straight through the file handle (unlike `dumps`/`loads`, which build the full blob in RAM). But `load` rebuilds the *whole object graph at once* — no help for one huge object. It only helps for **many** records: a file can hold many concatenated pickles.

```python
with open("records.pkl", "wb") as f:
    for record in produce_records():     # millions, O(1) memory
        pickle.dump(record, f)           # O(serialized record size) for ordinary data — each call appends one pickle

def load_all(path):
    with open(path, "rb") as f:
        while True:
            try:
                yield pickle.load(f)     # O(serialized record size) for ordinary data — reads exactly one object
            except EOFError:             # ⚠️ how you detect end-of-file
                break
```

---

## Gzip (compression)

```python
import gzip

# In memory: bytes <-> compressed bytes
packed = gzip.compress(b"lots of repetitive data...")   # O(input size) at fixed compression level — bytes → smaller bytes
raw    = gzip.decompress(packed)                         # O(compressed + uncompressed size) — back

# To/from disk: gzip.open is a drop-in for open() — compresses/decompresses for you.
# Binary mode "wb"/"rb" for bytes; text mode "wt"/"rt" needs an encoding.
with gzip.open("data.txt.gz", "wt", encoding="utf-8") as f:
    f.write("hello\n")               # O(input size) at fixed compression level — stored compressed
with gzip.open("data.txt.gz", "rt", encoding="utf-8") as f:
    text = f.read()                  # O(compressed + uncompressed size) — read back decompressed

with gzip.open("blob.gz", "wb", compresslevel=6) as f:   # 1=fast … 9=smallest (default 9)
    f.write(b"...")                                      # O(input size) at fixed compression level

# It's a normal file object → lazy line/chunk iteration works, O(1) memory on huge files
with gzip.open("big.log.gz", "rt", encoding="utf-8") as f:
    for line in f:                   # O(n) total for n bytes — decompresses on the fly
        process(line)

# Combine with pickle / json — just wrap the gzip file object
import pickle
with gzip.open("data.pkl.gz", "wb") as f:
    pickle.dump(obj, f)  # O(n) for ordinary data of serialized size n
with gzip.open("data.pkl.gz", "rb") as f:
    obj = pickle.load(f)  # O(n) for ordinary data of serialized size n
```

⚠️ For an existing file, `compress`/`decompress` load the *whole thing* into memory. Use `gzip.open` (streamed) for large files. Other stdlib codecs share the same API: `bz2` (smaller, slower), `lzma`/`xz` (smallest, slowest).

---

## Imports

```python
import math                          # use as math.sqrt(x)
import math as m                     # alias
from math import sqrt                # use as sqrt(x) directly
from math import sqrt, pi            # multiple names
from math import sqrt as square_root # rename on import
from math import *                   # everything — avoid except in REPL

# Packages (folders, traditionally with __init__.py)
from mypackage.submodule import thing
from mypackage import submodule

# Relative imports — only valid INSIDE a package
from . import sibling                # same package
from .helpers import util            # submodule of same package
from ..other import thing            # parent package

# Make a file usable both as script AND importable module
if __name__ == "__main__":
    main()

# Dynamic import (rare — plugins, config-driven loading)
import importlib
mod = importlib.import_module("mypackage.dynamic")
```

---

## Debugging (CoderPad / no IDE)

When you don't have a step debugger or autocomplete, Python's built-ins cover most of the gap.

```python
# 1. Poor-man's watch window: f"{expr=}" prints name + repr() (shows '\n', '42' vs 42)
pos, ch = 50, "\n"
print(f"{pos=}, {ch=}")                  # pos=50, ch='\n'
print(f"{len(cache)=}, {type(x)=}")      # works on any expression
print(f"{x=}", flush=True)               # flush=True so output appears even before a hang/crash

# 2. Always put values in assertions (bare `assert a == b` hides what `a` and `b` were)
assert actual == expected, f"{actual=} != {expected=}"

# 3. Inspect nested data or object state cleanly
from pprint import pp
pp(nested_dict)                          # readable multi-line dump
print(vars(obj))                         # dict of all instance attributes on `obj`

# 4. No autocomplete / forgot an API? Introspect modules, types, & docs right in the pad
type(x)                                  # exact runtime type (note: isinstance(True, int) is True!)
dir(obj)                                 # all attributes & methods on an object or module
[n for n in dir(json) if not n.startswith("_")]  # public names in a module (filters __dunders__)
help(json.dumps)                         # prints exact signature + full docstring for any module/class/fn
print(json.dumps.__doc__)                # raw docstring directly (no interactive pager)
import inspect, typing
print(inspect.signature(open))           # just the parameter signature, one line
print(inspect.getsource(my_fn))          # print source code of a pure-Python function/class
print(typing.get_type_hints(my_fn))      # dict of parameter & return type annotations

# 5. Print full tracebacks inside except blocks or worker threads
import traceback
try:
    risky()
except Exception:
    traceback.print_exc()                # prints full stack trace without re-raising
    # ⚠️ Look for "During handling of the above exception, another exception occurred:"
    #    — the LAST traceback at the bottom is the real crash inside your except block.

# 6. Diagnose hangs & deadlocks across threads (dumps every thread's exact line after 5s)
import faulthandler, threading
faulthandler.dump_traceback_later(5, exit=True)   # put at top of script before a hanging test
print([t.name for t in threading.enumerate()])    # see which threads are still alive

# 7. Built-in terminal debugger (works in any interactive terminal / SSH, no IDE needed)
breakpoint()                             # drops into pdb: n(ext), s(tep), c(ontinue), p expr, l(ist), w(here), q(uit)
```

---

## Misc Pythonisms Alex keeps forgetting

```python
# nonlocal — reassign a name in the nearest enclosing function that defines it.
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1                   # without nonlocal, this raises UnboundLocalError
        return count

    return increment

counter = make_counter()
assert (counter(), counter()) == (1, 2)
```

Reading an outer variable or mutating an object (`items.append(x)`) needs no declaration.
Rebinding the name (`items = [x]` or `count += 1`) requires `nonlocal` for an enclosing function or `global` for the module.

```python
# Multiple assignment / swap
a, b = b, a  # O(1)

# Boolean short-circuit returns the VALUE, not just True/False
name = user_input or "default"       # O(1) — "default" if user_input is falsy
config = explicit or env_var or fallback  # O(1)

# Star unpacking
first, *middle, last = [1, 2, 3, 4, 5]  # O(n)
combined = [*a, *b, *c]  # O(total items)
merged   = {**d1, **d2}  # O(n + m) avg

# print options
print("a", "b", sep=", ", end="!\n")  # O(output length)
print("err", file=sys.stderr)  # O(output length)

# Pretty-print
from pprint import pp
pp(big_nested_thing)  # O(k log k) comparisons per sorted dict of k keys, plus formatting

# Iterate index + value: enumerate (NOT range(len(lst)))
for i, x in enumerate(lst): ...  # O(n)

# Build a dict from two parallel lists
dict(zip(keys, values))  # O(n) avg

# ⚠️ Singleton set of a string: use literal {x}, NOT set(x)
seen = {"target"}        # {'target'} — set literal never unpacks strings
bad = set("target")      # {'t', 'a', 'r', 'g', 'e'} — set() iterates str characters!
empty = set()            # {} is an empty dict; use set() for empty sets or converting collections
```
