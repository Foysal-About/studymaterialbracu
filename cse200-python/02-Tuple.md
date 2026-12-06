# 02 — Tuple

> 📌 **Scope:** শুধু sir এর slide (`Lecture_W_5_6_7_8_Tuple`) যা যা আছে। এর বাইরে কিছু পড়ার দরকার নেই।
> Slide এর ক্রম: What is it → Declare → Indexing → Why → Update → Delete → Basic operations → Built-in functions → Exercise

## 1. Tuple কী?

Tuple হলো list এর মতো জিনিসের সারি (sequence), কিন্তু **একবার বানালে আর বদলানো যায় না (immutable)**।

**উপমা:** তোমার জন্মতারিখ বা NID নম্বর — একবার ঠিক হলে বদলায় না। List হলো shopping list — যখন খুশি কাটাকুটি করা যায়।

| | Tuple | List |
|---|---|---|
| Bracket | `( )` parentheses | `[ ]` square |
| বদলানো যায়? | ❌ না | ✅ হ্যাঁ |

## 2. Declare (বানানো)

```python
tup1 = ('physics', 'chemistry', 1997, 2000)   # যেকোনো type মেশানো যায়
tup2 = (1, 2, 3, 4, 5)
tup3 = ("a", "b", "c", "d")
tup4 = "a", "b", "c", "d"        # bracket ছাড়াও tuple হয় (slide এ আছে)
print(tup1)    # ('physics', 'chemistry', 1997, 2000)
```

**খালি tuple:** `tup_empty = ()`

**একটা মাত্র value হলে কমা লাগবেই** ⭐:

```python
tup4 = (50,)     # tuple
tup5 = (50)      # ❌ এটা tuple না, শুধু int 50
print(tup4)      # (50,)
```

## 3. Indexing আর Slicing

- বাম থেকে ডানে index শুরু **0** দিয়ে।
- ডান থেকে বামে index শুরু **-1** দিয়ে।

```
tup1   =  1    2    3    4    5    6
index     0    1    2    3    4    5
negative -6   -5   -4   -3   -2   -1
```

```python
tup1 = (1, 2, 3, 4, 5, 6)
print(tup1)          # (1, 2, 3, 4, 5, 6)
print(tup1[1])       # 2
print(tup1[1:3])     # (2, 3)         — 1 থেকে 2 (3 বাদ)
print(tup1[2:])      # (3, 4, 5, 6)   — 2 থেকে শেষ
print(tup1[-2])      # 5
print(tup1[-3:])     # (4, 5, 6)      — শেষ ৩টা
print(tup1[-4:-1])   # (3, 4, 5)      — -4 থেকে -2 (-1 বাদ)
print(tup1[-4:])     # (3, 4, 5, 6)
```

**Slice এর নিয়ম:** `t[start:stop]` → start থেকে শুরু, **stop এর আগ পর্যন্ত** (stop নেওয়া হয় না)।
একটা slice এর result সবসময় **tuple** (একটা single `t[1]` হলো ওই element নিজে)।

## 4. কেন Tuple ব্যবহার করব? (Why — descriptive এ আসতে পারে)

1. যে ordered list এ **পরিবর্তন দরকার নেই** তা রাখতে — যেমন employee id, name, gender।
2. তার উপর কাজ করতে — marks sort করা, min/max price বের করা।
3. **Immutable** তাই ভুলে বদলে যাওয়ার ভয় নেই — যেমন কোনো জায়গার coordinates।
4. Tuple memory র **একটা block** এ থাকে।
5. বদলানো যায় না বলে বাড়তি জায়গা লাগে না → **List এর চেয়ে বানানো দ্রুত**।
6. Index করাও সামান্য দ্রুত, কারণ কম pointer follow করতে হয়।

## 5. Update — করা যায় না ⭐

Tuple এর element বদলানো যায় না। তবে **পুরনো tuple এর অংশ নিয়ে নতুন tuple বানানো যায়**।

```python
tup1 = (12, 34.56)
tup2 = ('abc', 'xyz')

tup3 = tup1 + tup2        # নতুন tuple বানানো — valid
print(tup3)               # (12, 34.56, 'abc', 'xyz')

tup1[0] = 100             # ❌ TypeError: 'tuple' object does not support item assignment
```

### তাহলে একটা element বদলাতে চাইলে? (Slide 18 এর "apple → orange")

**উপায় ১ — List বানিয়ে বদলাও, আবার tuple করো:**
```python
mixed = ('apple', 75, 4.89, 'Abdullah', 'Dhaka')
temp = list(mixed)        # tuple → list
temp[0] = 'orange'        # list বদলানো যায়
mixed = tuple(temp)       # list → tuple
print(mixed)              # ('orange', 75, 4.89, 'Abdullah', 'Dhaka')
```

**উপায় ২ — Slice + নতুন tuple জোড়া লাগাও:**
```python
mixed = ('orange',) + mixed[1:]     # ⚠️ ('orange',) এ কমা ভুলো না
```

## 6. Delete

```python
tup1 = (12, 34.56)
tup2 = ('abc', 'xyz')

del(tup2)          # ✅ পুরো tuple মোছা যায়
del(tup1[0])       # ❌ TypeError: 'tuple' object doesn't support item deletion
```

| কাজ | ফল |
|---|---|
| পুরো tuple মোছা `del tup` | ✅ হয় (এরপর `print(tup)` দিলে NameError) |
| একটা element মোছা `del tup[0]` | ❌ TypeError |

## 7. Basic Operations

```python
tup = ('physics', 'chemistry', 1997, 2000, 'Raining!', 1976)

print(len(tup))                 # 6        — মোট element
print('chemistry' in tup)       # True     — আছে কিনা
for item in tup:                # loop
    print(item, end=' ')        # physics chemistry 1997 2000 Raining! 1976

tup2 = (1, 2)
tup = tup + tup2                # যোগ (concatenation) → নতুন tuple
print(tup)    # ('physics', 'chemistry', 1997, 2000, 'Raining!', 1976, 1, 2)

tup2 = tup2 * 3                 # repetition
print(tup2)   # (1, 2, 1, 2, 1, 2)
```

| Operation | Symbol | Example | Result |
|---|---|---|---|
| Length | `len()` | `len((1,2,3))` | 3 |
| Membership | `in` | `2 in (1,2,3)` | True |
| Concatenation | `+` | `(1,2)+(3,)` | (1, 2, 3) |
| Repetition | `*` | `(1,2)*2` | (1, 2, 1, 2) |
| Iteration | `for` | `for x in t:` | প্রতিটা element |

### `id()` — memory address (slide এ বারবার আসে) ⭐

`id(x)` দেখায় object টা memory র কোথায় আছে। **`+` বা `*` করলে নতুন tuple বানায়, তাই id বদলে যায়।**

```python
tup = (1, 2)
print(id(tup))        # যেমন 2414962255968
tup = tup + (3,)
print(id(tup))        # অন্য একটা সংখ্যা — নতুন tuple
```

(সংখ্যাটা কত হবে সেটা exam এ জিজ্ঞেস করবে না — "same নাকি different" জিজ্ঞেস করতে পারে।)

## 8. Built-in Functions

```python
tup1 = ('C++', 'Java', 'Python')
tup2 = (456, 700, 200)

print(len(tup1))     # 3
print(max(tup1))     # Python     (alphabet অনুযায়ী সবচেয়ে "বড়")
print(max(tup2))     # 700
print(min(tup1))     # C++
print(min(tup2))     # 200
```

- String এর `max`/`min` হয় **alphabetical order** এ: C++ < Java < Python।
- Number আর string **মেশানো** tuple এ `max/min/sum` দিলে **TypeError** (compare/যোগ করা যায় না)।

### `tuple()` — অন্য কিছু থেকে tuple বানানো

```python
aList = [123, 'C++', 'Java', 'Python']
print(tuple(aList))     # (123, 'C++', 'Java', 'Python')

s = "Hello World"
print(tuple(s))         # ('H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd')
```

String কে tuple করলে **প্রতিটা অক্ষর (space সহ) আলাদা element**।

`sum(tuple)` — সংখ্যার tuple এর যোগফল (Slide 18 এ লাগে): `sum((1,2,3))` → 6।

## 9. Exercise — Slide 16 (Check your understanding), step by step ⭐

```python
tup = ('apple', 75, 4.89, 'Abdullah', 'Dhaka')
tuple1 = tuple()
tuple1 = tup                  # tuple1 আর tup একই tuple এর দুইটা নাম → একই id
print('tup: ', tup)
print('tuple1: ', tuple1)
print('id of tup: ', id(tup), '\nId of tuple1: ', id(tuple1))   # দুইটা id SAME

tup2 = (5, 6, 'hello')
tup = tup + tup2              # নতুন tuple বানাল, tup এখন নতুন জায়গায়
print('id of tup: ', id(tup), '\nId of tuple1: ', id(tuple1))   # tup এর id বদলাল, tuple1 এর আগেরটাই

tuple1[1] = 'pineapple'       # ❌ TypeError — এখানে program থেমে যায়
print('tuple1: ', tuple1)     # এই লাইন কখনো চলে না
```

**উত্তর:**
1. প্রথম দুই print এ পুরো tuple দুইবার: `('apple', 75, 4.89, 'Abdullah', 'Dhaka')`
2. প্রথম id জোড়া → **একই**।
3. `tup = tup + tup2` এর পর `tup` এর id **নতুন**, `tuple1` এর id **আগের মতোই** (পুরনো tuple টা tuple1 ধরে আছে, tup নতুনটা ধরেছে)।
4. `tuple1[1] = ...` → `TypeError: 'tuple' object does not support item assignment`।

### Slide 17 এর trace

```python
tup = ('physics', 2001, 'chemistry', 1997, 'Rainy day!', 1976)
print(len(tup))                                   # 6
print('programming' in tup)  # → "Is programming in the tuple:  False"
for item in tup: print(item, end=' ')             # physics 2001 chemistry 1997 Rainy day! 1976
print(tup)                    # ('physics', 2001, 'chemistry', 1997, 'Rainy day!', 1976)
tup2 = (1, 2)
tup = tup + tup2
print(tup)    # ('physics', 2001, 'chemistry', 1997, 'Rainy day!', 1976, 1, 2)
tup2 = tup2 * 3
print(tup2)   # (1, 2, 1, 2, 1, 2)
tup_merged = tup[-4:] + tup2[3:5]
print(tup_merged)       # ('Rainy day!', 1976, 1, 2, 2, 1)
print(tup_merged[2:5])  # (1, 2, 2)
```

হিসাব: `tup[-4:]` = শেষ ৪টা = `('Rainy day!', 1976, 1, 2)`; `tup2` এখন `(1, 2, 1, 2, 1, 2)`, তাই `tup2[3:5]` = index 3 ও 4 = `(2, 1)`; যোগ করলে ৬টা element। তারপর `[2:5]` = index 2,3,4 = `(1, 2, 2)`।

### Slide 18 — নিজে লেখার প্রশ্ন (Full solution)

```python
numbers = (4, 8, 15, 16, 23, 42, 5, 9, 12, 30)
cities = ("Dhaka", "Chattogram", "Sylhet", "Khulna", "Rajshahi")
mixed = ("apple", 75, 4.89, "Abdullah", "Dhaka")

print(numbers)
print(cities)
print(mixed)

print("Min:", min(numbers))
print("Max:", max(numbers))
print("Avg:", sum(numbers) / len(numbers))

# mixed এ সংখ্যা শুধু 75 আর 4.89 — তাই আলাদা করে যোগ করতে হবে
print("Sum of numbers in mixed:", mixed[1] + mixed[2])      # 79.89
# (sum(mixed) দিলে TypeError, কারণ string আছে)

temp = list(mixed)
temp[0] = "orange"
mixed = tuple(temp)
print(mixed)

merged = numbers + cities
print(merged)
print("Total items:", len(merged))      # 15
```

## ❌ এই topic এ যা পড়ার দরকার নেই (slide এ নেই)

`count()`, `index()`, unpacking (`a, b = t`), nested tuple, `sorted()` — এগুলো slide এ নেই, তাই বাদ।

## Exam Tips

- **Immutable** + `TypeError` — সবচেয়ে বেশি আসার সম্ভাবনা।
- `(50,)` এর কমা।
- Slicing এর output (positive আর negative দুটোই)।
- `+` / `*` এর পর `id` বদলায়।
- List আর Tuple এর পার্থক্য, "Why use tuple?" এর ২-৩ point।
