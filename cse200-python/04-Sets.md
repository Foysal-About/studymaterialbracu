# 04 — Sets

## Set কী?

Set হলো **unique জিনিসের থলে** — duplicate থাকে না, আর কোনো order/index নেই। গণিতের set এর মতোই (Venn diagram মনে করো)।

```python
s = {1, 2, 3, 3, 2}
print(s)          # {1, 2, 3}   duplicate নিজে থেকে বাদ

empty = set()     # ⚠️ খালি set এর জন্য set() — {} হলো খালি dict!
type({})          # dict
```

বৈশিষ্ট্য:
- **Unordered** — `s[0]` কাজ করে না (TypeError)।
- **Unique** elements।
- Set নিজে **mutable** (add/remove করা যায়), কিন্তু ভিতরের element **immutable** হতে হবে (list দেওয়া যায় না, tuple যায়)।
- খুব দ্রুত `in` check।

## List থেকে duplicate সরানো ⭐

```python
nums = [1, 2, 2, 3, 3, 3]
unique = list(set(nums))
print(unique)         # [1, 2, 3]  (order guarantee নেই)
len(set(nums))        # 3 — কয়টা আলাদা মান
```

## Add / Remove

```python
s = {1, 2}
s.add(3)            # {1, 2, 3}
s.add(2)            # কিছু বদলায় না
s.update([4, 5])    # একাধিক যোগ → {1,2,3,4,5}

s.remove(5)         # না থাকলে KeyError ❌
s.discard(99)       # না থাকলে error নেই ✅
x = s.pop()         # যেকোনো একটা (random) মুছে দেয়
s.clear()
```

`remove` vs `discard` — exam এ নিশ্চিত প্রশ্ন।

## Set Operations ⭐⭐ (Venn diagram)

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

| Operation | Symbol | Method | Result | মানে |
|---|---|---|---|---|
| Union | `A \| B` | `A.union(B)` | {1,2,3,4,5,6} | দুইটার সব (একবার করে) |
| Intersection | `A & B` | `A.intersection(B)` | {3,4} | দুইটাতেই আছে |
| Difference | `A - B` | `A.difference(B)` | {1,2} | A তে আছে, B তে নেই |
| Difference | `B - A` | | {5,6} | (ক্রম গুরুত্বপূর্ণ!) |
| Symmetric diff | `A ^ B` | `A.symmetric_difference(B)` | {1,2,5,6} | যেকোনো একটাতে, দুইটাতে না |

## Relationship check

```python
{1, 2}.issubset({1, 2, 3})        # True   (ছোট ⊆ বড়)
{1, 2, 3}.issuperset({1, 2})      # True
{1, 2}.isdisjoint({3, 4})         # True   (কোনো common নেই)
{1, 2} <= {1, 2, 3}               # True (subset)
```

## Membership আর Loop

```python
3 in A        # True
for x in A:   # order unpredictable
    print(x)
sorted(A)     # [1,2,3,4] — sorted LIST দেয়
```

## Set comprehension

```python
evens = {x for x in range(10) if x % 2 == 0}   # {0,2,4,6,8}
```

## Real-life উদাহরণ (BBA মনে রাখার জন্য)

```python
bought_online = {"Rahim", "Karim", "Sumi"}
bought_store  = {"Karim", "Dina", "Sumi"}

both       = bought_online & bought_store     # {'Karim','Sumi'}  — দুই চ্যানেলেই কিনেছে
either     = bought_online | bought_store     # মোট unique customer
only_online = bought_online - bought_store    # {'Rahim'}
print(len(either))                            # 4
```

## Set vs List vs Tuple vs Dict

| | Set | List | Tuple |
|---|---|---|---|
| Duplicate | ❌ | ✅ | ✅ |
| Order/Index | ❌ | ✅ | ✅ |
| Mutable | ✅ | ✅ | ❌ |
| Bracket | `{ }` | `[ ]` | `( )` |

## Common ভুল

- `s = {}` লিখে set বানানো ভাবা (এটা dict)।
- `s[0]` — TypeError।
- Set এর ভিতরে list দেওয়া: `{[1,2]}` → TypeError: unhashable type। `{(1,2)}` চলে।
- Print এর order নিয়ে নিশ্চয়তা ধরে নেওয়া।
- `A - B` আর `B - A` আলাদা।

## Exam Tips

- দুইটা set দিয়ে union/intersection/difference output প্রশ্ন।
- Duplicate সরানোর code।
- `remove` vs `discard`, `{}` vs `set()`।
