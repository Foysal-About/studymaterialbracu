# 04 — Sets

> 📌 **Scope:** শুধু sir এর slide (`Lecture_W_5_6_7_8_Sets`) যা যা আছে। এর বাইরে কিছু পড়ার দরকার নেই।
> Slide এর ক্রম: Definition → Creating → Accessing → Adding → Removing → Union → Intersection → Difference → Compare

## 1. Set কী? (Definition — descriptive এ আসতে পারে)

গণিতে set = জিনিসের একটা সংগ্রহ, **কোনো order নেই**। Python set ও তাই, সাথে তিনটা শর্ত:

1. **Duplicate থাকতে পারে না।**
2. Set এর **element গুলো immutable** (বদলানো যায় না), কিন্তু **set টা নিজে mutable** (element যোগ/বিয়োগ করা যায়)।
3. কোনো element এর **index নেই** — তাই **indexing বা slicing কাজ করে না**।

**উপমা:** Venn diagram এর বৃত্ত, বা "যারা আজ class এ এসেছে" তালিকা — একজন দুইবার এলেও একবারই গোনা হয়, আর কে আগে এল তা গুরুত্বপূর্ণ না।

## 2. Creating a set

দুইভাবে: `set([...])` function দিয়ে, অথবা `{ }` curly braces দিয়ে।

```python
Days = set(["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"])
Months = {"Jan", "Feb", "Mar"}
Dates = {21, 22, 17}

print(Days)            # {'Thu', 'Wed', 'Mon', 'Sun', 'Sat', 'Fri', 'Tue'}  — order যেকোনো
print(type(Days))      # <class 'set'>
print(Months)          # {'Feb', 'Jan', 'Mar'}
print(Dates)           # {17, 21, 22}
```

⚠️ **Set print করলে order আলাদা আসতে পারে** — এটা স্বাভাবিক, ভুল না।

### কোন কোন element চলবে?

- Integer, float, string, **tuple** → ✅ চলবে
- **list, dictionary, set** (mutable) → ❌ চলবে না

```python
set2 = {1, 2, 3, ["Javatpoint", 4]}
# TypeError: unhashable type: 'list'
```

### ⭐ খালি set — ফাঁদ

```python
set3 = {}          # ❌ এটা DICTIONARY
print(type(set3))  # <class 'dict'>

set4 = set()       # ✅ এটাই খালি set
print(type(set4))  # <class 'set'>
```

### Duplicate নিজে থেকে বাদ

```python
set5 = {1, 2, 4, 4, 5, 8, 9, 9, 10}
print(set5)        # {1, 2, 4, 5, 8, 9, 10}
```

(এভাবেই list থেকে duplicate সরানো যায়: `set([1,1,2])` → `{1, 2}`)

## 3. Accessing — আলাদা একটা value ধরা যায় না

Index নেই, তাই `s[0]` কাজ করে না। শুধু **loop দিয়ে** সবগুলো পাওয়া যায়:

```python
Days = set(["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"])
for d in Days:
    print(d)         # সবগুলো print হয়, কিন্তু order আগে থেকে বলা যায় না
```

## 4. Adding items — `add()` আর `update()`

```python
Days = set(["Mon", "Tue", "Wed", "Thu"])

Days.add("Sun")                 # একটা element যোগ
print(Days)                     # {'Wed', 'Sun', 'Tue', 'Mon', 'Thu'}

Days.update(["Sat", "Fri"])     # একসাথে অনেকগুলো (list দিয়ে)
print(Days)                     # {'Wed', 'Sun', 'Fri', 'Tue', 'Mon', 'Thu', 'Sat'}
```

| Method | কাজ |
|---|---|
| `add(x)` | **একটা** element যোগ |
| `update([a, b])` | **একাধিক** element যোগ |

আগে থেকে থাকলে আবার `add` করলে কিছু বদলায় না।

## 5. Removing items — `discard()`, `remove()`, `pop()`, `clear()`

```python
Days = set(["Mon", "Tue", "Wed", "Thu", "Sun", "Fri"])

Days.discard("Sun")     # "Sun" মোছো
print(Days)             # {'Wed', 'Tue', 'Mon', 'Thu', 'Fri'}

Days.remove("Fri")      # "Fri" মোছো
print(Days)             # {'Wed', 'Tue', 'Mon', 'Thu'}

Days.pop()              # যেকোনো একটা মুছে ফেলে (কোনটা তা জানা যায় না)
print(Days)             # {'Tue', 'Mon', 'Thu'}  (একটা কমে গেল)

Days.clear()            # সব মুছো
print(Days)             # set()    ← খালি set এভাবে print হয়, {} না
```

| Method | কাজ | Element না থাকলে |
|---|---|---|
| `discard(x)` | x মোছে | **কিছু হয় না** ✅ |
| `remove(x)` | x মোছে | **KeyError** ❌ |
| `pop()` | একটা যেকোনো (random) মোছে | খালি set এ error |
| `clear()` | সব মোছে | — |

**`remove` vs `discard`** — exam এ আসার সম্ভাবনা বেশি।

## 6. Set Operations (Venn diagram) ⭐⭐

Slide এ এই ডেটা ব্যবহার হয়েছে:

```python
DaysA = set(["Mon", "Tue", "Wed"])
DaysB = set(["Wed", "Thu", "Fri", "Sat", "Sun"])
```

```
   DaysA              DaysB
 ┌────────────┐    ┌──────────────┐
 │ Mon  Tue ┌─┴────┴─┐ Thu Fri     │
 │          │  Wed   │ Sat Sun     │
 └──────────┴────────┴─────────────┘
```

### Union `|` — দুইটার সব (একবার করে)

```python
AllDays = DaysA | DaysB
print(AllDays)     # {'Wed', 'Fri', 'Tue', 'Mon', 'Thu', 'Sun', 'Sat'}   (৭টা)
```

### Intersection `&` — দুইটাতেই আছে

```python
print(DaysA & DaysB)    # {'Wed'}
```

### Difference `-` — প্রথমটাতে আছে, দ্বিতীয়টাতে নেই

```python
print(DaysA - DaysB)    # {'Mon', 'Tue'}
print(DaysB - DaysA)    # {'Thu', 'Fri', 'Sat', 'Sun'}   ← ক্রম বদলালে উত্তর বদলায়!
```

| Operation | Symbol | মানে |
|---|---|---|
| Union | `A \| B` | A অথবা B তে আছে |
| Intersection | `A & B` | A এবং B দুটোতেই আছে |
| Difference | `A - B` | A তে আছে কিন্তু B তে নেই |

## 7. Compare Sets — subset / superset

```python
DaysA = set(["Mon", "Tue", "Wed"])
DaysB = set(["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"])

print(DaysA <= DaysB)    # True   — A, B এর subset (A এর সব element B তে আছে)
print(DaysB >= DaysA)    # True   — B, A এর superset
```

| Symbol | মানে |
|---|---|
| `A <= B` | A, B এর **subset** (A ছোট/সমান) |
| `A >= B` | A, B এর **superset** (A বড়/সমান) |

## Real-life মনে রাখার উদাহরণ (BBA)

```python
online = {"Rahim", "Karim", "Sumi"}
store  = {"Karim", "Dina", "Sumi"}

print(online & store)    # {'Karim', 'Sumi'}   দুই চ্যানেলেই কিনেছে
print(online | store)    # মোট unique customer (৪ জন)
print(online - store)    # {'Rahim'}           শুধু online এ
```

## ❌ এই topic এ যা পড়ার দরকার নেই (slide এ নেই)

Symmetric difference (`^`), `.union()` / `.intersection()` method নাম, `issubset()`, `isdisjoint()`, set comprehension — slide এ নেই, তাই বাদ।

## Common ভুল

- `s = {}` লিখে set ভাবা (এটা dict)।
- `s[0]` → TypeError (index নেই)।
- Set এ list দেওয়া → `TypeError: unhashable type: 'list'` (tuple চলে)।
- `remove` এ element না থাকলে KeyError (`discard` এ হয় না)।
- `A - B` আর `B - A` গুলিয়ে ফেলা।

## Exam Tips

- Definition: unordered, no duplicate, element immutable but set mutable, no index।
- `{}` vs `set()`।
- `remove` vs `discard`।
- Union / Intersection / Difference এর output।
- Subset / superset (`<=`, `>=`) এর True/False।
