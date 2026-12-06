# 02 — Tuple

## Tuple কী?

Tuple হলো list এর মতো জিনিসের সারি, কিন্তু **একবার বানালে আর বদলানো যায় না (immutable)**।

**উপমা:** তোমার জন্মতারিখ বা NID নম্বর — একবার ঠিক হলে বদলায় না। List হলো shopping list — যখন খুশি কাটাকুটি করা যায়।

```python
t = (10, 20, 30)
mixed = ("Rahim", 20, 3.75)    # যেকোনো type মেশানো যায়
empty = ()
single = (5,)                  # ⚠️ একটা element হলে কমা লাগবেই!
not_tuple = (5)                # এটা শুধু int 5
print(type(single), type(not_tuple))   # <class 'tuple'> <class 'int'>
```

Bracket ছাড়াও হয়: `t = 1, 2, 3` (এটাও tuple)।

## Index আর Slice (list এর মতোই)

```python
t = (10, 20, 30, 40, 50)
t[0]       # 10
t[-1]      # 50
t[1:4]     # (20, 30, 40)
t[::-1]    # (50, 40, 30, 20, 10)
len(t)     # 5
```

## Immutable মানে কী?

```python
t = (1, 2, 3)
t[0] = 99     # ❌ TypeError: 'tuple' object does not support item assignment
```

বদলাতে চাইলে নতুন tuple বানাও:

```python
t = (1, 2, 3)
t = t + (4,)         # (1, 2, 3, 4)  — নতুন tuple, পুরনোটা না
```

বা list এ convert করে বদলাও:

```python
lst = list(t)        # [1,2,3,4]
lst[0] = 99
t = tuple(lst)       # (99, 2, 3, 4)
```

## Operations

```python
a = (1, 2)
b = (3, 4)
a + b          # (1, 2, 3, 4)   concatenate
a * 3          # (1, 2, 1, 2, 1, 2)
2 in a         # True
```

## Methods (মাত্র ২টা!)

```python
t = (1, 2, 2, 3, 2)
t.count(2)     # 3  — 2 কতবার আছে
t.index(3)     # 3  — 3 প্রথম কোন index এ (না থাকলে ValueError)
```

List এর মতো `append`, `remove`, `sort` **নেই** — কারণ বদলানো যায় না।

Built-in functions কাজ করে: `len(t)`, `max(t)`, `min(t)`, `sum(t)`, `sorted(t)` (→ **list** return করে!)।

## Loop

```python
for x in (10, 20, 30):
    print(x)
for i in range(len(t)):
    print(i, t[i])
```

## Packing আর Unpacking ⭐ (exam এ খুব আসে)

```python
point = (3, 4)          # packing
x, y = point            # unpacking — x=3, y=4
print(x, y)

a, b = 1, 2
a, b = b, a             # swap! a=2, b=1

first, *rest = (1, 2, 3, 4)
print(first, rest)      # 1 [2, 3, 4]   (rest হয় list)
```

বাম দিকের variable সংখ্যা = tuple এর element সংখ্যা হতে হবে, নইলে `ValueError`।

## Function থেকে একাধিক value return

Python আসলে tuple return করে:

```python
def min_max(nums):
    return min(nums), max(nums)

lo, hi = min_max([4, 9, 1, 7])
print(lo, hi)           # 1 9
```

## Nested tuple

```python
t = ((1, 2), (3, 4))
t[1][0]        # 3
```

Tuple এর ভিতরে list থাকলে সেই list বদলানো যায়:

```python
t = (1, [2, 3])
t[1].append(4)
print(t)       # (1, [2, 3, 4])   — tuple নিজে বদলায়নি, ভিতরের list বদলেছে
```

## কেন Tuple ব্যবহার করবো?

- **নিরাপদ:** ভুলে বদলে যাবে না (যেমন coordinates, তারিখ)।
- **দ্রুত** ও কম memory।
- **Dictionary র key** হতে পারে (list পারে না): `d = {(1, 2): "A"}`।
- Set এর element হতে পারে।

## Tuple vs List

| | Tuple | List |
|---|---|---|
| Bracket | `( )` | `[ ]` |
| Mutable | ❌ | ✅ |
| Methods | 2 টা | অনেক |
| Dict key | ✅ | ❌ |

## Common ভুল

- `(5)` কে tuple ভাবা — `(5,)` লিখতে হবে।
- `t.append(...)` — AttributeError।
- `sorted(t)` tuple দেয় না, list দেয়। Tuple চাইলে `tuple(sorted(t))`।

## Exam Tips

- "Tuple কেন immutable?" "List আর Tuple এর পার্থক্য" — descriptive এ নিশ্চিত।
- Unpacking/swap এর output প্রশ্ন।
- Error এর কারণ বলতে বলে: `t[0] = 5` → TypeError।
