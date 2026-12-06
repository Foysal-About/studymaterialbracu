# 09 — Practice Questions (Answers সহ)

নিয়ম: আগে **খাতায় নিজে solve** করো, তারপর উত্তর খোলো, তারপর Python এ run করে মিলাও।

---

## Part A — Recursion

**A1.** Output কী?
```python
def f(n):
    if n == 0:
        return 0
    return n + f(n - 1)
print(f(4))
```

**A2.** Output কী?
```python
def g(n):
    if n == 0:
        return
    print(n, end=" ")
    g(n - 1)
g(3)
```

**A3.** Output কী? (A2 এর সাথে পার্থক্য খেয়াল করো)
```python
def h(n):
    if n == 0:
        return
    h(n - 1)
    print(n, end=" ")
h(3)
```

**A4.** `fib(5)` এর মান কত? (fib(0)=0, fib(1)=1)

**A5.** এই function এর সমস্যা কী?
```python
def bad(n):
    return n * bad(n - 1)
```

**A6.** Recursive function লেখো: একটা list এর সবচেয়ে বড় সংখ্যা বের করবে।

**A7.** Recursive function লেখো: একটা সংখ্যার digit এর যোগফল (যেমন 345 → 12)।

**A8.** Recursion আর loop এর দুটো পার্থক্য লেখো।

<details><summary>Answers</summary>

**A1.** `10` (4+3+2+1+0)

**A2.** `3 2 1 `

**A3.** `1 2 3 ` (print recursion ফেরার সময় হয়)

**A4.** fib: 0,1,1,2,3,5 → `fib(5) = 5`

**A5.** Base case নেই → কখনো থামে না → `RecursionError`।

**A6.**
```python
def biggest(lst):
    if len(lst) == 1:
        return lst[0]
    rest = biggest(lst[1:])
    return lst[0] if lst[0] > rest else rest
print(biggest([3, 9, 2]))   # 9
```

**A7.**
```python
def digit_sum(n):
    if n < 10:
        return n
    return n % 10 + digit_sum(n // 10)
print(digit_sum(345))   # 12
```

**A8.** (১) Recursion এ function নিজেকে call করে, loop এ `for/while` ব্যবহার হয়। (২) Recursion বেশি memory নেয় (call stack) ও base case ভুলে গেলে RecursionError, loop এ ভুলে গেলে infinite loop।
</details>

---

## Part B — Tuple (slide অনুযায়ী)

**B1.** Output কী?
```python
t = (1, 2, 3, 4, 5, 6)
print(t[1:4], t[-2], t[-3:], len(t))
```

**B2.** Error কেন হবে? কোন error?
```python
t = (1, 2, 3)
t[1] = 10
```

**B3.** `del t[0]` আর `del t` — কোনটা চলবে, কোনটা error দেবে?

**B4.** `type((7))` আর `type((7,))` কী?

**B5.** Output কী?
```python
a = (1, 2)
b = a + (3,)
c = a * 2
print(b, c, len(c))
print(id(a) == id(b))
```

**B6.** Output কী?
```python
t = ('C++', 'Java', 'Python')
print(max(t), min(t))
print(tuple("Hi 5"))
```

**B7.** Output কী?
```python
t = (10, 20, 30, 40, 50)
print(20 in t, 99 in t)
for x in t[-2:]:
    print(x, end=" ")
```

**B8.** `mixed = ('apple', 75, 4.89, 'Abdullah', 'Dhaka')` — "apple" কে "orange" বানাও (tuple immutable হওয়া সত্ত্বেও)।

**B9.** উপরের `mixed` থেকে সংখ্যা দুটোর যোগফল বের করো। `sum(mixed)` দিলে কী হবে?

**B10.** Tuple কেন ব্যবহার করা হয়? ২টা কারণ লেখো।

<details><summary>Answers</summary>

**B1.** `(2, 3, 4) 5 (4, 5, 6) 6`

**B2.** Tuple immutable → `TypeError: 'tuple' object does not support item assignment`

**B3.** `del t` চলবে (পুরো tuple মোছা যায়)। `del t[0]` → `TypeError: 'tuple' object doesn't support item deletion`।

**B4.** `<class 'int'>` এবং `<class 'tuple'>`

**B5.** `(1, 2, 3) (1, 2, 1, 2) 4` তারপর `False` (`+` নতুন tuple বানায়, তাই id আলাদা)

**B6.** `Python C++` তারপর `('H', 'i', ' ', '5')`

**B7.** `True False` তারপর `40 50 `

**B8.**
```python
temp = list(mixed)
temp[0] = 'orange'
mixed = tuple(temp)
print(mixed)    # ('orange', 75, 4.89, 'Abdullah', 'Dhaka')
```

**B9.** `mixed[1] + mixed[2]` = `79.89`। `sum(mixed)` → `TypeError` (string যোগ করা যায় না)।

**B10.** (১) যে data বদলানোর দরকার নেই তা রাখতে (employee id, coordinates) এবং accidental change থেকে বাঁচতে। (২) List এর চেয়ে বানানো দ্রুত ও memory কম লাগে।
</details>

---

## Part C — Dictionary (slide অনুযায়ী)

**C1.** Output কী?
```python
d = {"a": 1, "b": 2}
d["c"] = 3
d["a"] = 10
print(d)
print(len(d))
```

**C2.** Output কী?
```python
d = {"x": 5}
print(d.get("x"))
print(d.get("y"))
```

**C3.** কোন line এ error হবে, কোন error?
```python
d = {"x": 5}
print(d["x"])
print(d["y"])
```

**C4.** Output কী?
```python
d = {"a": 1, "b": 2, "c": 3}
for k, v in d.items():
    if v % 2 == 1:
        print(k, v)
```

**C5.** Output কী?
```python
d = {"brand": "Ford", "year": 1964, "brand": "Toyota"}
print(d)
```

**C6.** কোনটা error দেবে এবং কেন?
```python
d1 = {("a", "b"): 1}
d2 = {["a", "b"]: 1}
```

**C7.** Output কী?
```python
car = {"brand": "Ford", "year": 1964}
car2 = car.copy()
car["year"] = 2020
print(car)
print(car2)
```

**C8.** `fromkeys` এর output কী?
```python
keys = ('name', 'age')
print(dict.fromkeys(keys))
print(dict.fromkeys(keys, 0))
```

**C9.** Output কী?
```python
d = {"a": 1, "b": 2, "c": 3}
x = d.pop("b")
print(x, d)
d.clear()
print(d)
```

**C10.** `clear()` আর `del d` এর পার্থক্য কী? `del d` এর পর `print(d)` দিলে কী হবে?

**C11.** `student = {"name": "Adam", "courses": ["CSC101", "CSC200"]}` — সব course loop দিয়ে print করো।

**C12.** User এর কাছ থেকে বারবার key ও value নিয়ে `student` dictionary বানাও। "no" দিলে থামবে এবং dictionary print করবে।

<details><summary>Answers</summary>

**C1.** `{'a': 10, 'b': 2, 'c': 3}` তারপর `3`

**C2.** `5` তারপর `None`

**C3.** দ্বিতীয় print — `KeyError: 'y'` (প্রথমটা `5` print হবে)

**C4.** `a 1` এবং `c 3` (আলাদা লাইনে)

**C5.** `{'brand': 'Toyota', 'year': 1964}` (duplicate key এ শেষেরটা থাকে)

**C6.** `d2` — list key হতে পারে না → `TypeError: unhashable type: 'list'`। Tuple key চলে।

**C7.** `{'brand': 'Ford', 'year': 2020}` তারপর `{'brand': 'Ford', 'year': 1964}`

**C8.** `{'name': None, 'age': None}` তারপর `{'name': 0, 'age': 0}`

**C9.** `2 {'a': 1, 'c': 3}` তারপর `{}`

**C10.** `clear()` সব key-value মোছে, কিন্তু খালি dictionary `{}` থাকে। `del d` পুরো dictionary টাই মুছে ফেলে, তাই পরে `print(d)` → `NameError: name 'd' is not defined`।

**C11.**
```python
for c in student["courses"]:
    print(c)
```

**C12.**
```python
student = {}
while True:
    key = input('Enter key: ')
    value = input('Enter value: ')
    student[key] = value
    ask = input('Enter more student info? (yes/no): ')
    if ask == 'no':
        break
print('Student dictionary is:', student)
```
</details>

---

## Part D — Sets (slide অনুযায়ী)

**D1.** Output কী?
```python
s = {1, 2, 2, 3, 3, 3}
print(len(s))
```

**D2.** `A = {1,2,3,4}`, `B = {3,4,5}`। বের করো: `A|B`, `A&B`, `A-B`, `B-A`।

**D3.** `type({})` আর `type(set())` কী?

**D4.** `remove(9)` আর `discard(9)` — set এ 9 না থাকলে কোনটা error দেবে?

**D5.** List এর duplicate সরাও: `[4, 1, 4, 2, 1]`, আর কয়টা unique বলো।

**D6.** `s = {1,2,3}`, `print(s[0])` → কী হবে?

**D7.** Output কী?
```python
s = {1, 2}
s.add(3)
s.add(2)
s.update([5, 6])
print(len(s))
```

**D8.** কোনটা error দেবে?
(a) `{1, 2, (3, 4)}` (b) `{1, 2, [3, 4]}`

**D9.** Output কী (True/False)?
```python
A = {"Mon", "Tue"}
B = {"Mon", "Tue", "Wed"}
print(A <= B)
print(A >= B)
print(B >= A)
```

**D10.** Class এ `python` ও `java` দুইটা set আছে। (ক) দুটোই শিখেছে কারা? (খ) মোট কয়জন আলাদা ছাত্র? (গ) শুধু python শিখেছে কারা?

<details><summary>Answers</summary>

**D1.** `3`

**D2.** `{1,2,3,4,5}`, `{3,4}`, `{1,2}`, `{5}`

**D3.** `<class 'dict'>` এবং `<class 'set'>`

**D4.** `remove(9)` → KeyError; `discard(9)` কিছু করে না।

**D5.**
```python
u = set([4, 1, 4, 2, 1])
print(u, len(u))     # {1, 2, 4} 3
```

**D6.** `TypeError: 'set' object is not subscriptable` (index নেই)

**D7.** `5` (set হয় {1, 2, 3, 5, 6})

**D8.** (b) — `TypeError: unhashable type: 'list'`। Tuple চলে।

**D9.** `True`, `False`, `True`

**D10.** (ক) `python & java` (খ) `len(python | java)` (গ) `python - java`
</details>

---

## Part E — Exception

**E1.** Output কী?
```python
try:
    print("A")
    x = 10 / 0
    print("B")
except ZeroDivisionError:
    print("C")
finally:
    print("D")
```

**E2.** Input `abc` দিলে output কী?
```python
try:
    n = int(input())
    print(n)
except ValueError:
    print("Bad")
else:
    print("OK")
finally:
    print("End")
```

**E3.** Input `7` দিলে E2 এর output কী?

**E4.** কোন exception আসবে?
(a) `int("hello")` (b) `[1,2,3][10]` (c) `{"a":1}["z"]` (d) `"5" + 5` (e) `open("nofile.txt")`

**E5.** একটা loop লেখো যা ঠিক সংখ্যা না দেওয়া পর্যন্ত বারবার input নেবে।

**E6.** `raise` দিয়ে function লেখো: age 0 এর কম হলে ValueError তুলবে।

**E7.** `finally` কেন ব্যবহার করা হয়?

**E8.** Output কী?
```python
def f():
    try:
        return 1
    finally:
        print("X")
print(f())
```

<details><summary>Answers</summary>

**E1.** `A`, `C`, `D` (আলাদা লাইনে; "B" হয় না)

**E2.** `Bad` তারপর `End`

**E3.** `7`, `OK`, `End`

**E4.** (a) ValueError (b) IndexError (c) KeyError (d) TypeError (e) FileNotFoundError

**E5.**
```python
while True:
    try:
        n = int(input("Number: "))
        break
    except ValueError:
        print("Try again")
```

**E6.**
```python
def check_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age
```

**E7.** Error হোক বা না হোক, যে code সবসময় চালাতে হবে (file বন্ধ, cleanup, "done" message) তার জন্য।

**E8.** `X` তারপর `1`
</details>

---

## Part F — Class / Object

**F1.** Output কী?
```python
class A:
    def __init__(self, x):
        self.x = x
    def double(self):
        return self.x * 2

obj = A(5)
print(obj.double())
obj.x = 7
print(obj.double())
```

**F2.** `Rectangle` class লেখো: `width`, `height` attribute; `area()` ও `perimeter()` method।

**F3.** `BankAccount` class লেখো: `deposit`, `withdraw` (balance এর বেশি তুললে message), `show`।

**F4.** Output কী?
```python
class Animal:
    def speak(self):
        print("...")
class Dog(Animal):
    def speak(self):
        print("Woof")
Dog().speak()
Animal().speak()
```

**F5.** Output কী?
```python
class Counter:
    count = 0
    def __init__(self):
        Counter.count += 1

a = Counter()
b = Counter()
c = Counter()
print(Counter.count)
```

**F6.** Class আর Object এর পার্থক্য? `self` কী? Constructor কী?

**F7.** এই code এ error কোথায়?
```python
class P:
    def __init__(self, name):
        self.name = name
    def hello():
        print("Hi", self.name)
P("A").hello()
```

**F8.** Student class লেখো (name, marks)। 3 জন student এর list বানিয়ে যার marks সবচেয়ে বেশি তার নাম print করো।

**F9.** Output কী?
```python
class Person:
    def __init__(self, name):
        self.name = name
class Student(Person):
    def __init__(self, name, roll):
        super().__init__(name)
        self.roll = roll
s = Student("Rahim", 7)
print(s.name, s.roll)
```

<details><summary>Answers</summary>

**F1.** `10` তারপর `14`

**F2.**
```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    def area(self):
        return self.width * self.height
    def perimeter(self):
        return 2 * (self.width + self.height)

r = Rectangle(4, 3)
print(r.area(), r.perimeter())    # 12 14
```

**F3.** Class note (06) এর `BankAccount` দেখো। মূল অংশ:
```python
def withdraw(self, amount):
    if amount > self.balance:
        print("Insufficient balance")
    else:
        self.balance -= amount
```

**F4.** `Woof` তারপর `...`

**F5.** `3`

**F6.** Class = নকশা, Object = তা থেকে বানানো আসল জিনিস। `self` = বর্তমান object নিজে। Constructor = `__init__`, object বানানোর সময় স্বয়ংক্রিয়ভাবে চলে ও initial value বসায়।

**F7.** `def hello():` এ `self` parameter নেই → `TypeError: hello() takes 0 positional arguments but 1 was given`। ঠিক: `def hello(self):`।

**F8.**
```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

students = [Student("A", 70), Student("B", 90), Student("C", 80)]
best = students[0]
for s in students:
    if s.marks > best.marks:
        best = s
print(best.name)    # B
```

**F9.** `Rahim 7`
</details>

---

## Part G — Files

**G1.** `r`, `w`, `a` mode এর পার্থক্য লেখো।

**G2.** `data.txt` এ 3টা নাম লেখো (প্রতি লাইনে একটা)।

**G3.** `data.txt` পড়ে মোট লাইন সংখ্যা print করো।

**G4.** `nums.txt` তে প্রতি লাইনে একটা সংখ্যা আছে। সবগুলোর যোগফল বের করো।

**G5.** File না থাকলে crash না করে "Not found" print করো।

<details><summary>Answers</summary>

**G1.** `r` পড়া (file না থাকলে error); `w` লেখা (আগের data মুছে যায়/নতুন file); `a` শেষে যোগ (আগের data থাকে)।

**G2.**
```python
with open("data.txt", "w") as f:
    for name in ["Rahim", "Karim", "Dina"]:
        f.write(name + "\n")
```

**G3.**
```python
with open("data.txt") as f:
    print(len(f.readlines()))     # 3
```

**G4.**
```python
total = 0
with open("nums.txt") as f:
    for line in f:
        total += int(line.strip())
print(total)
```

**G5.**
```python
try:
    with open("x.txt") as f:
        print(f.read())
except FileNotFoundError:
    print("Not found")
```
</details>

---

## Part H — PyGame

**H1.** Game loop এর তিনটা ধাপ কী?

**H2.** `pygame.display.flip()` না দিলে কী হবে?

**H3.** Window (0,0) কোথায়? নিচে নামতে y বাড়াতে হবে না কমাতে?

**H4.** একটা লাল বর্গ (50×50) `(100, 100)` এ আঁকার line লেখো।

**H5.** `pygame.QUIT` event handle না করলে কী সমস্যা?

<details><summary>Answers</summary>

**H1.** Event handling → Update (position/logic) → Draw (পর্দায় আঁকা + flip)।

**H2.** কিছু আঁকা হলেও পর্দায় দেখা যাবে না (কালো/অপরিবর্তিত)।

**H3.** বাম-উপরের কোণে। নিচে নামতে y **বাড়ে**।

**H4.** `pygame.draw.rect(screen, (255, 0, 0), (100, 100, 50, 50))`

**H5.** X চাপলে window বন্ধ হবে না ("Not Responding" দেখাবে)।
</details>

---

## Part I — Mixed / Challenge

**I1.** একটা program লেখো যা user এর কাছ থেকে একটা student এর তথ্য (key, value) নেবে এবং নেওয়া শেষ হলে dictionary টার সব key ও value `items()` দিয়ে print করবে।

**I2.** `Student` class এ marks tuple হিসেবে রাখো (`(quiz, mid, final)`) এবং `total()` method লেখো।

**I3.** দুটো ক্লাসের ছাত্রদের set থেকে: দুই ক্লাসেই আছে কারা, আর মোট unique ছাত্র কত?

**I4.** Recursive function দিয়ে list এর সব element এর যোগফল বের করো, তারপর `try/except` দিয়ে ফাঁকা list এ সামলাও।

<details><summary>Answers</summary>

**I1.**
```python
student = {}
while True:
    key = input("Key: ")
    value = input("Value: ")
    student[key] = value
    if input("More? (yes/no): ") == "no":
        break
for k, v in student.items():
    print(k, v)
```

**I2.**
```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks          # (quiz, mid, final)
    def total(self):
        return sum(self.marks)

print(Student("A", (10, 25, 40)).total())    # 75
```

**I3.**
```python
c1 = {"A", "B", "C"}
c2 = {"B", "C", "D"}
print(c1 & c2)          # {'B', 'C'}
print(len(c1 | c2))     # 4
```

**I4.**
```python
def total(lst):
    if len(lst) == 0:
        return 0
    return lst[0] + total(lst[1:])

try:
    print(total([]))        # 0  (base case, error নেই)
    print(total([1, 2, 3])) # 6
    print(total([1, "a"]))  # TypeError
except TypeError:
    print("Mixed types")
```
</details>

---

## Quick MCQ (উত্তর নিচে)

1. কোনটা mutable? (a) tuple (b) string (c) list (d) int
2. `{}` কী type? (a) set (b) dict (c) tuple (d) list
3. কোন keyword exception তোলে? (a) throw (b) raise (c) error (d) catch
4. Constructor এর নাম? (a) `__start__` (b) `init` (c) `__init__` (d) `__new_obj__`
5. `finally` কখন চলে? (a) error হলে (b) error না হলে (c) সবসময় (d) কখনো না
6. Recursion এ থামার শর্তকে বলে? (a) loop (b) base case (c) return type (d) stack
7. Set এ index দিয়ে access করা যায়? (a) হ্যাঁ (b) না
8. `open("f.txt", "w")` কী করে? (a) পড়ে (b) আগের data মুছে লেখার জন্য খোলে (c) শেষে যোগ করে

<details><summary>Answers</summary>

1-c, 2-b, 3-b, 4-c, 5-c, 6-b, 7-b, 8-b
</details>
