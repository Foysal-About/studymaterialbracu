# 10 — Last-Day Cheat Sheet (CSE200 Python)

## Data types এক নজরে

| | Syntax | Order | Mutable | Duplicate | খালি বানাও |
|---|---|---|---|---|---|
| list | `[1,2]` | ✅ | ✅ | ✅ | `[]` |
| tuple | `(1,2)` | ✅ | ❌ | ✅ | `()` |
| set | `{1,2}` | ❌ | ✅ | ❌ | `set()` |
| dict | `{"a":1}` | ✅ | ✅ | key ❌ | `{}` |

একটা element এর tuple: `(5,)`

## Recursion
- **Base case** + **recursive case (ছোট input)**
- Base case নেই → `RecursionError`
- Print আগে = সোজা order, print পরে = উল্টো order
```python
def fact(n):
    if n == 0: return 1
    return n * fact(n-1)
```

## Tuple
- `( )`, বদলানো যায় না → `t[0]=1` = **TypeError**, `del t[0]` = **TypeError** (`del t` পুরোটা মোছা যায়)
- একটা element: `(5,)` (কমা লাগবে)
- Index: `0,1,2…` বাম থেকে, `-1,-2…` ডান থেকে; `t[a:b]` → b বাদ
- `+` (জোড়া), `*` (repeat) → নতুন tuple, **id বদলায়**
- `len`, `max`, `min`, `sum`, `in`, `for x in t`
- `tuple([..])`, `tuple("abc")` → ('a','b','c')
- বদলাতে: `list(t)` → বদলাও → `tuple(l)`

## Dictionary
```python
d = {"k": "v", "year": 1964}      # key:value, ordered, changeable, no duplicate key
d["k"]          # value; key না থাকলে KeyError
d.get("k")      # value (না থাকলে None)
d.keys()  d.values()  d.items()
for k, v in d.items(): ...
d["new"] = 1    # add;  d["k"] = 2 → update;  d.update({"k": 2})
del d["k"]   d.pop("k")      # একটা মোছা
d.clear()       # সব মোছা → {}      del d → পুরো dict শেষ (NameError)
len(d)  str(d)  d.copy()  dict.fromkeys(keys, value)
```
- Duplicate key → **শেষেরটা থাকে**
- Key: string/number/**tuple** ✅, **list ❌** (TypeError: unhashable)
- Value: যেকোনো কিছু

## Sets
- Unordered, **no duplicate**, **no index**; element immutable, set নিজে mutable
- `set([..])` বা `{1,2}`; **`{}` = dict**, **`set()` = খালি set**
- Element: tuple ✅, list/dict/set ❌ (TypeError: unhashable)
- Access শুধু `for x in s:`
- যোগ: `add(x)` (একটা), `update([..])` (অনেক)
- মোছা: `discard(x)` (না থাকলে error নেই), `remove(x)` (না থাকলে KeyError), `pop()` (random), `clear()`
- খালি set print হয় `set()`

| Op | Symbol |
|---|---|
| Union | `A \| B` |
| Intersection | `A & B` |
| Difference | `A - B` (ক্রম গুরুত্বপূর্ণ) |
| Subset | `A <= B` |
| Superset | `A >= B` |

## Exception
```python
try:        # ঝুঁকিপূর্ণ code
except ValueError:     # মিললে
else:       # error না হলে
finally:    # সবসময়
raise ValueError("msg")
```
| Error | কারণ |
|---|---|
| ValueError | `int("abc")` |
| TypeError | `"5"+5`, tuple বদলানো |
| ZeroDivisionError | `/0` |
| IndexError | index বাইরে |
| KeyError | dict key নেই |
| FileNotFoundError | file নেই |

## Class / Object
```python
class Student:
    count = 0                      # class variable
    def __init__(self, name):      # constructor
        self.name = name           # instance variable
    def show(self):                # method (self লাগবেই)
        print(self.name)

class Grad(Student):               # inheritance
    def __init__(self, name, t):
        super().__init__(name)
        self.t = t
s = Student("A")
```
- Class = নকশা, Object = আসল জিনিস
- `self` = বর্তমান object
- Overriding = child এ একই নামের method

## Files
| Mode | কাজ |
|---|---|
| `r` | পড়া |
| `w` | লেখা (পুরনো মুছে যায়!) |
| `a` | শেষে যোগ |
```python
with open("f.txt") as f:
    for line in f: print(line.strip())
```
`read()` সব, `readline()` এক লাইন, `readlines()` list। `write()` এ `\n` নিজে দাও।

## PyGame
```python
pygame.init()
screen = pygame.display.set_mode((600, 400))
while running:
    for e in pygame.event.get():
        if e.type == pygame.QUIT: running = False
    screen.fill((255,255,255))
    pygame.draw.rect(screen, (255,0,0), (x,y,50,50))
    pygame.display.flip()
    clock.tick(60)
pygame.quit()
```
(0,0) = বাম-উপর; নিচে গেলে y বাড়ে। Loop: Event → Update → Draw।

## Exam এর আগে ৫টা জিনিস চেক করো
1. `:` আর indentation ঠিক আছে?
2. Function এ `return` আছে?
3. `range(n)` এ n বাদ যায় — মনে আছে?
4. Method এ `self` দিয়েছো?
5. Recursion এ base case আছে?
