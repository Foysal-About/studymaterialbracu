# 03 — Dictionary

> 📌 **Scope:** শুধু sir এর slide (`Lecture_W_5_6_7_8_Dictionary`) যা যা আছে। এর বাইরে কিছু পড়ার দরকার নেই।
> Slide এর ক্রম: What is it → Declare → Accessing → Loop → Updating (add/modify/delete) → Keys & Values properties → Built-in (`len`, `str`) → `copy()`, `fromkeys()` → Exercises → Input program

## 1. Dictionary কী?

Dictionary তে data থাকে **key : value জোড়ায়**। ফোনের contact list এর মতো: নাম (key) দিয়ে নম্বর (value) খুঁজে পাও।

List এ খোঁজা হয় index (0, 1, 2) দিয়ে, Dictionary তে খোঁজা হয় **key** দিয়ে।

Dictionary এর বৈশিষ্ট্য (slide অনুযায়ী):
1. Data **key:value** pair এ থাকে।
2. **Ordered** (Python 3.7 এবং তার পরে) — যে ক্রমে দিয়েছ সেই ক্রমে থাকে।
3. **Changeable** (বদলানো যায়)।
4. **Duplicate key রাখা যায় না।**

## 2. Declare

```python
dict_name = {
    key1 : value,
    key2 : value,
    key3 : value
}
```

- dictionary কে একটা নাম দাও।
- key আর value **colon (`:`)** দিয়ে আলাদা।
- প্রতিটা pair **comma (`,`)** দিয়ে আলাদা।
- শুরু ও শেষ **curly braces `{ }`**।

```python
cardict = {
    "brand": "Ford",
    "electric": False,
    "year": 1964,
    "colors": ["red", "white", "blue"]      # value একটা list ও হতে পারে
}

astudentdict = {
    "name": "Adam",
    "dept": 'CSE',
    "year": 2021,
    "courses": ["CSC101", "CSC200", "CNA123"]
}
```

```
 keys        values
 brand    →  Ford
 electric →  False
 year     →  1964
 colors   →  [red | white | blue]
```

খালি dictionary: `d = {}`

## 3. Accessing items (value পাওয়া)

দুইভাবে: **`[key]`** দিয়ে অথবা **`get(key)`** দিয়ে।

```python
print(cardict['brand'])          # Ford
print(cardict['colors'])         # ['red', 'white', 'blue']

carColors = cardict.get('colors')
print('using get method: ', carColors)    # ['red', 'white', 'blue']
```

### Key না থাকলে? ⭐

```python
print(cardict['name'])
# KeyError: 'name'
```

`[ ]` দিয়ে এমন key চাইলে **KeyError** (program থেমে যায়)।

### keys() আর values()

```python
print(cardict.keys())     # dict_keys(['brand', 'electric', 'year', 'colors'])
print(cardict.values())   # dict_values(['Ford', False, 1964, ['red', 'white', 'blue']])
print(cardict['year'])    # 1964
print(cardict.get('brand'))   # Ford
```

## 4. Loop দিয়ে access

```python
cardict = {"brand": "Ford", "electric": False, "year": 1964, "colors": ["red", "white", "blue"]}

# শুধু key
for key in cardict:                # সরাসরি dictionary তে loop = key গুলো পায়
    print(key)
for key in cardict.keys():         # একই ফল
    print(key)
# brand / electric / year / colors

# শুধু value
for key in cardict:
    print(cardict[key])            # key দিয়ে value নেওয়া
for aValue in cardict.values():    # সরাসরি value
    print(aValue)
# Ford / False / 1964 / ['red', 'white', 'blue']

# key আর value একসাথে ⭐
for aKey, aValue in cardict.items():
    print(aKey, aValue)
# brand Ford
# electric False
# year 1964
# colors ['red', 'white', 'blue']
```

| কী পেতে চাও | Loop |
|---|---|
| key | `for k in d:` বা `d.keys()` |
| value | `for v in d.values():` |
| দুটোই | `for k, v in d.items():` |

## 5. Updating — Add / Modify / Delete

### (ক) নতুন pair যোগ

```python
cardict['price'] = 12345       # নতুন key → নতুন entry যোগ হয়
print(cardict)
# {'brand': 'Ford', 'electric': False, 'year': 1964, 'colors': ['red','white','blue'], 'price': 12345}
```

### (খ) পুরনো value বদলানো

```python
cardict['brand'] = 'Audi'      # পুরনো key → value বদলায়
cardict['year'] = 2022

cardict.update({"year": 2018}) # update() function দিয়েও হয়
print(cardict)
# {'brand': 'Audi', 'electric': False, 'year': 2018, 'colors': [...]}
```

> একই `d[key] = value` লাইন: key **থাকলে update**, **না থাকলে add**।

### (গ) Delete

```python
del cardict['brand']     # একটা entry মোছা
cardict.clear()          # সব entry মোছা — dictionary টা থাকে, কিন্তু খালি {}
del cardict              # dictionary টাই memory থেকে মুছে যায়
print(cardict)           # ❌ NameError: name 'cardict' is not defined
```

| কাজ | ফল |
|---|---|
| `del d['k']` | ওই entry মোছে |
| `d.clear()` | **key + value সব** মোছে → `{}` (dict থাকে) |
| `del d` | পুরো dictionary নেই → পরে ব্যবহার করলে **NameError** |
| `d.pop('k')` | ওই key এর entry মোছে (Exercise এ আছে), মোছা **value টা ফেরত দেয়** |

⭐ **`clear()` শুধু value না — পুরো key-value জোড়াই মোছে।** (Slide 38 এর প্রশ্নের উত্তর)

## 6. Keys আর Values এর নিয়ম ⭐

### Values — কোনো বাধা নেই
যেকোনো Python object হতে পারে: number, string, list, True/False।

### Keys — ২টা নিয়ম

**নিয়ম ১: Duplicate key হয় না — শেষেরটা জেতে**

```python
cardict = {
    "brand": "Ford",
    "electric": False,
    "year": 1964,
    "brand": "Toyota"        # একই key আবার
}
print(cardict)    # {'brand': 'Toyota', 'electric': False, 'year': 1964}
```

(Position প্রথম "brand" এর জায়গায়ই থাকে, কিন্তু value শেষেরটা।)

**নিয়ম ২: Key অবশ্যই immutable** — string, number, **tuple** চলবে; **list চলবে না**।

```python
# tuple key ✅
cardict = {
    ("brand", "country"): "Ford, usa",
    "electric": False,
    "year": 1964
}

# list key ❌
cardict = {
    ["brand", "country"]: "Ford, usa",     # TypeError: unhashable type: 'list'
    "electric": False
}
```

## 7. Built-in functions

```python
cardict = {"brand": "Ford", "electric": False, "year": 1964}

print(len(cardict))     # 3        — মোট কয়টা key:value pair
print(str(cardict))     # "{'brand': 'Ford', 'electric': False, 'year': 1964}"  — string রূপ
```

## 8. Dictionary functions

### `copy()` ⭐

```python
cardict = {"brand": "Toyota", "electric": False, "year": 1964}
cardict2 = cardict.copy()         # আলাদা একটা copy

print(id(cardict))                # যেমন 2257696373440
print(id(cardict2))               # অন্য সংখ্যা → দুটো আলাদা dictionary

cardict['electric'] = True        # শুধু মূলটা বদলাল
print(cardict)    # {'brand': 'Toyota', 'electric': True, 'year': 1964}
print(cardict2)   # {'brand': 'Toyota', 'electric': False, 'year': 1964}   ← copy অপরিবর্তিত
```

> `cardict2 = cardict` (`.copy()` ছাড়া) লিখলে **একই dictionary এর আরেকটা নাম** হয়, তখন একটা বদলালে অন্যটাও বদলায় (id একই)।

### `fromkeys()`

`seq` এর key গুলো দিয়ে নতুন dictionary বানায়, সবার value একই:

```python
mykeys = ('name', 'age', 'course')

d1 = dict.fromkeys(mykeys)
print(d1)      # {'name': None, 'age': None, 'course': None}

d2 = dict.fromkeys(mykeys, 10)
print(d2)      # {'name': 10, 'age': 10, 'course': 10}
```

Value না দিলে `None`, দিলে সব key তে সেই value।

## 9. Exercises (Slide 33–38) — solutions

```python
car = {"brand": "Ford", "model": "Mustang", "year": 1964}
```

**Q1. `get()` দিয়ে "model" এর value print করো**
```python
carmodel = car.get("model")
print('The model of the car is: ', carmodel)     # Mustang
```

**Q2. "year" 1964 → 2020**
```python
car["year"] = 2020
print('After change the year is: ', car["year"])    # 2020
```

**Q3. `update()` দিয়ে "brand" → Toyota**
```python
car.update({"brand": "Toyota"})
print(car)    # {'brand': 'Toyota', 'model': 'Mustang', 'year': 2020}
```

**Q4. "color": "red" যোগ করো**
```python
car["color"] = "red"
print(car)          # পুরো dictionary
print(car["color"]) # red
```

**Q5. "model" এর value বদলে list করো: 'prius', 'premio', 'axio'**
```python
car.update({"model": ["prius", "premio", "axio"]})
print(car)
print(car["model"])    # ['prius', 'premio', 'axio']
```

**Q6. `pop()` দিয়ে "model" মোছো, তারপর loop দিয়ে models print করো**
```python
car = {"brand": "Ford", "model": ['prius', 'corolla', 'axio'], "year": 2020, "color": "red"}
print(car)
removed = car.pop("model")       # entry মুছে গেল, value ফেরত এল
print(car)                       # model নেই
for m in removed:                # মোছা list এ loop
    print(m)                     # prius / corolla / axio
```

**Q7. `clear()` — শুধু value নাকি পুরো key-value সেট মোছে?**
```python
car = {"brand": "Ford", "year": 2020, "color": "red"}
print(car)
car.clear()
print(car)         # {}   → পুরো key-value জোড়াই মোছে, শুধু value না
```

## 10. Simple Problem Solving — Input নিয়ে dictionary বানানো (Slide 40–41) ⭐

**প্রশ্ন:** user বারবার key আর value দেবে; "yes" হলে আবার নেবে, "no" হলে পুরো `student` dictionary print করবে।

**Version 1 (while + update):**
```python
student = {}
key = input('Enter key name: ')
value = input('Enter key value: ')
student = {key: value}
input_more = input('Want to input more?(yes/no): ')
while input_more == 'yes':
    key = input('Enter key name: ')
    value = input('Enter key value: ')
    student.update({key: value})
    input_more = input('Want to input more?(yes/no): ')
print('The student dictionary is:', student)
```

**Version 2 (infinite loop + break) — সহজ, এটা মুখস্থ রাখো:**
```python
student = {}
while True:
    key = input('Enter key: ')
    value = input('Enter value: ')
    student[key] = value
    ask = input('Enter more student info? (yes/no): ')
    if ask == 'no':
        break
print('Student dictionary is: ')
print(student)
```

Sample run:
```
Key: name   Value: rajit    Input more? yes
Key: id     Value: 123456   Input more? yes
Key: gpa    Value: 3.45     Input more? no
→ {'name': 'rajit', 'id': '123456', 'gpa': '3.45'}
```

⚠️ `input()` সবসময় **string** দেয়, তাই `'123456'` ও `'3.45'` quotes সহ আসে।

## ❌ এই topic এ যা পড়ার দরকার নেই (slide এ নেই)

`get(key, default)`, `in` দিয়ে key check, `setdefault()`, nested dictionary, dictionary comprehension, sorting, frequency counting — slide এ নেই, তাই বাদ।

## সারাংশ টেবিল

| কাজ | Code |
|---|---|
| Value পাওয়া | `d[k]` (না থাকলে KeyError), `d.get(k)` |
| সব key / value | `d.keys()`, `d.values()` |
| Key+value loop | `for k, v in d.items():` |
| Add / Modify | `d[k] = v`, `d.update({k: v})` |
| Delete | `del d[k]`, `d.pop(k)`, `d.clear()`, `del d` |
| মোট pair | `len(d)` |
| String রূপ | `str(d)` |
| Copy | `d.copy()` |
| একই value এ key বানানো | `dict.fromkeys(keys, value)` |

## Exam Tips

- `d['x']` vs `d.get('x')` + KeyError।
- `clear()` vs `del d` (NameError) পার্থক্য।
- Duplicate key → শেষেরটা থাকে; list key → TypeError (tuple চলে)।
- `copy()` এ id আলাদা, একটা বদলালে অন্যটা বদলায় না।
- Input নিয়ে dictionary বানানোর program (Version 2 মুখস্থ রাখো)।
