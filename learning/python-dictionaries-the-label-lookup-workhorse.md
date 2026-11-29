# Python Dictionaries: The Label-Lookup Workhorse

## What is it?

A Python **dictionary** (`dict`) is a built-in collection that stores *key → value* pairs. Instead of finding data by its position, you find it by its label.

```python
student = {
    "name": "Amara",
    "year": 2,
    "major": "Software Engineering",
}

print(student["major"])   # Software Engineering
```

The terminology you should own:

- **key** — the label you look up by (`"major"`). Must be unique in a dict.
- **value** — the data stored under that label (`"Software Engineering"`). Any object.
- **mapping** — the formal name for the key→value relationship. A dict *is* a mapping.
- **insertion order** — dicts remember the order you added keys in (guaranteed since Python 3.7).

The most important mental model: a dict is a **coat-check desk**, not a shelf. You hand over a ticket (key) and get back exactly one coat (value). The desk doesn't care what order the coats hang in; it cares that each ticket maps to one coat. A list is a shelf with numbered slots — position is the identity. A dict is a desk — the label is the identity.

This distinction matters because beginners often reach for a list plus a search loop, when the real shape of their problem is "find by name," which is a dict problem.

## Why does it matter?

Because so much of software engineering is *association*: looking one thing up from another.

- User ID → user record
- HTTP status code → human-readable message
- Country code → tax rate
- Word → count of occurrences
- Config key → setting value
- Cache: computed result → saved answer

In real code you will see dictionaries used for **counting**, **grouping**, **indexing**, and **caching**. Those four patterns cover an enormous fraction of everyday programming.

There's also a performance reason. Looking up a value in a list of a million items by scanning costs on the order of *n* steps. Looking up a key in a dict costs roughly constant time on average — Python writes this as **O(1)**. When you index data by label with a dict instead of searching a list, you often turn slow code into fast code for free.

## How does it work?

Under the hood, Python computes a **hash** of the key — a number derived from the key's contents — and uses that number to decide which internal slot to store the pair in. To look the key up again, Python hashes it once more, jumps straight to that slot, and compares. No scanning.

Three consequences follow directly, and they explain almost every dict error you will ever hit.

**1. Keys must be hashable, which in practice means immutable.**

```python
ages = {("2024", "A"): 18}   # tuple of strings: fine
bad = {[1, 2]: "nope"}       # TypeError: unhashable type: 'list'
```

A hash only stays valid if the object never changes. Lists and other dicts are mutable, so Python refuses them as keys. Use strings, numbers, tuples, or `frozenset`.

**2. Keys must be unique; re-assigning updates rather than duplicates.**

```python
scores = {"math": 80}
scores["math"] = 95      # same key: value replaced
scores["art"] = 88       # new key: added at the end
```

**3. Equality of keys follows Python's normal equality rules.** Because `1`, `1.0`, and `True` all compare equal and hash alike, they are the *same* key. Rare in practice, occasionally surprising in debugging.

### The core operations

```python
person = {"name": "Amara", "year": 2}

person["year"]              # read      -> 2
person["year"] = 3          # write
del person["year"]          # remove
"name" in person            # membership -> True
```

Note carefully: `"name" in person` checks **keys**, not values. This is the single most common beginner slip.

Because `person["missing"]` raises a `KeyError` and crashes your program, Python gives you safer reads:

```python
year = person.get("year")          # None if absent
year = person.get("year", 0)       # your default if absent
```

Use `get()` when absence is expected and normal. Use `[...]` when a missing key signals a real bug you *want* surfaced loudly. Choosing deliberately between these two is a genuine engineering decision, not a style preference.

### Iterating

Looping over a dict yields its keys:

```python
for key in person:
    print(key, person[key])

for key, value in person.items():   # preferred: both at once
    print(key, value)
```

`.items()`, `.keys()`, and `.values()` return **dynamic views** — live windows onto the dict, not snapshots. And you must not add or remove keys while looping, or you'll get `RuntimeError: dictionary changed size during iteration`. Build a separate collection first if you truly need to filter in place.

### Idioms worth memorising

```python
counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1      # the counting pattern

squares = {n: n * n for n in range(5)}          # dict comprehension
```

Python also ships helpers that make these cleaner: `collections.Counter` for counting, `collections.defaultdict(list)` for grouping, where a missing key auto-creates an empty list instead of raising.

### When *not* to use one

A dict is the wrong tool when you need ordering by rank, ranges, or nearest-neighbour queries — that's what sorted structures are for. It's also wrong when your data is genuinely positional, where a list or tuple says what you mean more honestly. And if you only care about membership with no values at all, a **set** is the correct, lighter structure.

## Key Takeaways

- A dictionary maps unique **keys** to arbitrary **values**; think coat-check desk, not numbered shelf.
- Lookup by key is average **O(1)**, which is why dicts replace search loops throughout real software.
- Keys must be **hashable** — immutable types like strings, numbers, and tuples. Lists and dicts are rejected.
- `"key" in d` tests **keys**, not values.
- `d[key]` raises `KeyError`; `d.get(key, default)` returns a fallback. Pick based on whether absence is normal or a bug.
- Re-assigning an existing key **updates** it; dicts preserve insertion order.
- Don't change a dict's size while iterating over it.
- Learn the four core patterns: **counting, grouping, indexing, caching** — plus `Counter` and `defaultdict` from `collections`.
- Reach for a **set** when you need membership only, and a **list** when position carries meaning.