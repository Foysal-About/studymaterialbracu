# 03 — Dictionary

## Dictionary কী?

Dictionary তে data থাকে **key → value জোড়ায়**। যেমন ফোনের contact list: নাম (key) দিয়ে নম্বর (value) খুঁজে পাও।

List এ খুঁজতে হয় index (0,1,2) দিয়ে। Dictionary তে খোঁজা হয় **নাম/key** দিয়ে।

```python
student = {"name": "Rahim", "age": 20, "cgpa": 3.5}
print(student["name"])    # Rahim
```

- Key **unique** হতে হবে এবং **immutable** (string, number, tuple) — list key হতে পারে না।
- Value যেকোনো কিছু (number, string, list, আরেক dict)।
- Python 3.7+ এ insert করার order মনে রাখে।
- খালি dict: `{}` (⚠️ খালি set `set()`, `{}` না)।

## Access করা

```python
student["age"]            # 20
student["phone"]          # ❌ KeyError — key নেই
student.get("phone")      # None  (error দেয় না)
student.get("phone", "N/A")   # "N/A"  (default)
```

নিরাপদ হলো `.get()`।

## Add / Update / Delete

```python
student["dept"] = "BBA"         # নতুন key → add
student["age"] = 21             # পুরনো key → update
student.update({"cgpa": 3.8, "year": 2})   # একসাথে অনেকগুলো

del student["year"]             # মোছো
x = student.pop("dept")         # মোছো এবং value ফেরত দাও
student.pop("zzz", None)        # না থাকলেও error নেই
student.clear()                 # সব মোছো
```

## Key আছে কিনা?

```python
"name" in student       # True  (key check করে, value না!)
"Rahim" in student      # False
"Rahim" in student.values()   # True
```

## keys / values / items

```python
d = {"a": 1, "b": 2, "c": 3}
d.keys()      # dict_keys(['a', 'b', 'c'])
d.values()    # dict_values([1, 2, 3])
d.items()     # dict_items([('a', 1), ('b', 2), ('c', 3)])
len(d)        # 3
```

## Loop

```python
for k in d:                  # শুধু key
    print(k)
for v in d.values():         # শুধু value
    print(v)
for k, v in d.items():       # দুইটাই ⭐
    print(k, "->", v)
```

## ⭐ Frequency count (সবচেয়ে বেশি আসা pattern)

কোন অক্ষর/শব্দ কয়বার আছে?

```python
text = "banana"
count = {}
for ch in text:
    if ch in count:
        count[ch] += 1
    else:
        count[ch] = 1
print(count)       # {'b': 1, 'a': 3, 'n': 2}
```

ছোট version: `count[ch] = count.get(ch, 0) + 1`

## Nested dictionary

```python
students = {
    101: {"name": "Rahim", "marks": 80},
    102: {"name": "Karim", "marks": 65},
}
print(students[101]["name"])      # Rahim
students[102]["marks"] = 70
for roll, info in students.items():
    print(roll, info["name"], info["marks"])
```

## List of dictionaries

```python
people = [{"name": "A", "age": 20}, {"name": "B", "age": 25}]
for p in people:
    print(p["name"])
```

## Dictionary comprehension

```python
squares = {n: n * n for n in range(1, 5)}
print(squares)    # {1: 1, 2: 4, 3: 9, 4: 16}
```

## Sort করা

```python
marks = {"A": 70, "B": 90, "C": 80}
sorted(marks)                           # ['A', 'B', 'C']  key অনুযায়ী (list)
sorted(marks.items(), key=lambda x: x[1], reverse=True)
# [('B', 90), ('C', 80), ('A', 70)]
max(marks, key=marks.get)               # 'B'  — সর্বোচ্চ value এর key
```

## Copy

```python
d2 = d.copy()      # আলাদা copy
d3 = d             # ❌ একই dict এর আরেক নাম! একটা বদলালে দুটোই বদলায়
```

## Methods সারাংশ

| Method | কাজ |
|---|---|
| `d[k]` | value নাও (না থাকলে KeyError) |
| `d.get(k, default)` | নিরাপদ নাও |
| `d.keys() / values() / items()` | view দেয় |
| `d.update(other)` | merge/update |
| `d.pop(k)` | মুছে value দেয় |
| `d.setdefault(k, v)` | না থাকলে v দিয়ে বানায় |
| `d.clear()` | সব মোছো |

## Common ভুল

- `d["x"]` — key না থাকলে KeyError (এই কারণে Exception topic এ KeyError আসে)।
- `{}` কে set ভাবা।
- Loop চলার সময় dict এর size বদলানো → RuntimeError।
- Duplicate key দিলে শেষেরটা জেতে: `{"a":1, "a":2}` → `{'a': 2}`।

## Exam Tips

- Frequency count আর nested dict loop — প্রায় নিশ্চিত।
- `get()` বনাম `[]` পার্থক্য।
- "Key কেন immutable হতে হয়?" (hash করার জন্য)।
