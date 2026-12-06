# 06 — Class / Object (OOP)

## Big idea

**Class = নকশা (blueprint / ছাঁচ)**, **Object = সেই নকশা থেকে বানানো আসল জিনিস।**

**উপমা:** "Student form" হলো class (কী কী ঘর আছে: নাম, ID, CGPA)। প্রতিটা ছাত্রের ভরা form হলো একেকটা object।

- **Attribute** = object এর তথ্য (নাম, balance) — variable
- **Method** = object এর কাজ (deposit, print info) — function

## প্রথম class

```python
class Student:
    def __init__(self, name, cgpa):   # constructor — object বানানোর সময় নিজে চলে
        self.name = name              # attribute
        self.cgpa = cgpa

    def show(self):                   # method
        print(self.name, self.cgpa)

s1 = Student("Rahim", 3.5)    # object তৈরি (instantiate)
s2 = Student("Karim", 3.8)
s1.show()                     # Rahim 3.5
print(s2.name)                # Karim
s1.cgpa = 3.9                 # attribute বদলানো
```

## `self` কী?

`self` মানে **"এই object টা নিজে"**। `s1.show()` call করলে Python গোপনে `Student.show(s1)` করে — তাই `self` = `s1`।

- প্রতিটা method এর প্রথম parameter `self`।
- Call করার সময় `self` দিতে হয় না।
- Attribute বানাতে `self.name = ...` — শুধু `name = ...` লিখলে সেটা local variable, object এ থাকে না।

## `__init__` (constructor)

- নাম হুবহু `__init__` (দুই দিকে double underscore)।
- Object বানানোর সাথে সাথে স্বয়ংক্রিয়ভাবে চলে।
- Initial value বসায়।

Default value:

```python
class Account:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

a = Account("Rahim")        # balance = 0
```

## Method যেগুলো object বদলায় ⭐

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient balance")
        else:
            self.balance -= amount

    def show(self):
        print(f"{self.owner}: {self.balance}")

acc = BankAccount("Rahim", 1000)
acc.deposit(500)
acc.withdraw(200)
acc.show()                  # Rahim: 1300
acc.withdraw(5000)          # Insufficient balance
```

## `__str__` — print করলে সুন্দর লেখা

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(2, 3)
print(p)        # (2, 3)       — __str__ না থাকলে <__main__.Point object at 0x...>
```

## Class variable বনাম Instance variable

```python
class Dog:
    species = "Canis"            # class variable — সব object এ shared

    def __init__(self, name):
        self.name = name         # instance variable — প্রতিটা object এর নিজের

d1 = Dog("Tommy")
d2 = Dog("Rex")
print(d1.species, d2.species)    # Canis Canis
Dog.species = "Dog"
print(d1.species)                # Dog
```

Counter হিসেবে ব্যবহার:

```python
class Student:
    count = 0
    def __init__(self, name):
        self.name = name
        Student.count += 1

Student("A"); Student("B")
print(Student.count)    # 2
```

## Object এর list

```python
students = [Student("A"), Student("B"), Student("C")]
for s in students:
    print(s.name)
```

(এই `Student` এ `name` attribute আছে ধরা হয়েছে।)

## Inheritance — উত্তরাধিকার ⭐

একটা class (child) আরেকটার (parent) সব কিছু পায়, নিজের নতুন কিছু যোগ করতে পারে।

```python
class Person:
    def __init__(self, name):
        self.name = name
    def intro(self):
        print("I am", self.name)

class Student(Person):               # Student, Person এর child
    def __init__(self, name, roll):
        super().__init__(name)       # parent এর __init__ call
        self.roll = roll
    def show(self):
        print(self.name, self.roll)

s = Student("Rahim", 101)
s.intro()        # I am Rahim    (parent থেকে পাওয়া)
s.show()         # Rahim 101
```

### Method overriding

Child, parent এর একই নামের method নতুনভাবে লিখলে child এরটা চলে:

```python
class Animal:
    def speak(self):
        print("...")

class Dog(Animal):
    def speak(self):
        print("Woof")

class Cat(Animal):
    def speak(self):
        print("Meow")

for a in [Dog(), Cat(), Animal()]:
    a.speak()        # Woof, Meow, ...
```

একই call, ভিন্ন আচরণ — এটাকে **polymorphism** বলে।

## Encapsulation (তথ্য লুকানো)

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance      # __ দিয়ে private

    def get_balance(self):
        return self.__balance

a = Account(100)
print(a.get_balance())    # 100
print(a.__balance)        # ❌ AttributeError
```

Convention: `_x` = "বাইরে থেকে ধরো না", `__x` = private (name mangling)।

## OOP এর 4 স্তম্ভ (descriptive)

| Concept | এক লাইনে |
|---|---|
| Encapsulation | data ও method একসাথে, data লুকানো |
| Inheritance | parent থেকে child এ বৈশিষ্ট্য পাওয়া |
| Polymorphism | একই নাম, ভিন্ন কাজ (overriding) |
| Abstraction | অপ্রয়োজনীয় ডিটেইল লুকিয়ে শুধু দরকারিটা দেখানো |

## Function vs Method

Function স্বাধীন; method class এর ভিতরে, object এর সাথে বাঁধা (`obj.method()`)।

## Common ভুল

- Method এ `self` ভুলে যাওয়া → `TypeError: takes 1 positional argument but 2 were given`।
- `self.` ছাড়া attribute ব্যবহার → NameError।
- `__init__` এ `return` দেওয়া।
- `super().__init__()` না ডেকে parent এর attribute চাওয়া → AttributeError।
- `__init__` বানান ভুল (`_init_`) — তাহলে constructor চলে না।

## Exam Tips

- "Class আর Object এর পার্থক্য", "self কী", "constructor কী" — সবচেয়ে common।
- নতুন class লিখে 2-3 method (deposit/withdraw/show) — code প্রশ্ন।
- Inheritance + overriding এর output trace।
- Object বানিয়ে attribute print।
