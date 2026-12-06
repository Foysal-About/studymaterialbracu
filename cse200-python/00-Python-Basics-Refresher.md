# 00 — Python Basics Refresher (Zero থেকে)

Programming মানে computer কে step-by-step instruction দেওয়া। Python হলো সবচেয়ে সহজ ভাষাগুলোর একটা — প্রায় English এর মতো পড়া যায়।

## 1. Variable — একটা নামওয়ালা বাক্স

```python
name = "Rahim"     # string (লেখা)
age = 20           # int (পুরো সংখ্যা)
cgpa = 3.75        # float (দশমিক সংখ্যা)
is_student = True  # bool (True / False)
```

- `=` মানে "equal" না, মানে **"রাখো"** (assign)। ডান পাশের value বাম পাশের নামে রাখা হয়।
- `type(age)` দিলে type জানা যায়।

## 2. Print আর Input

```python
print("Hello")             # Hello
print("Age:", age)         # Age: 20
x = input("Enter: ")       # user যা লিখবে সেটা x এ আসবে — সবসময় STRING হিসেবে!
n = int(input("Number: ")) # সংখ্যা দরকার হলে int() দিয়ে convert করতে হবে
```

⚠️ `input()` সবসময় string দেয়। `"5" + "3"` = `"53"` কিন্তু `5 + 3` = `8`।

## 3. Operators

| Operator | মানে | Example | Result |
|---|---|---|---|
| `+ - *` | যোগ বিয়োগ গুণ | `7 * 2` | 14 |
| `/` | ভাগ (সবসময় float) | `7 / 2` | 3.5 |
| `//` | ভাগফল (পূর্ণসংখ্যা) | `7 // 2` | 3 |
| `%` | ভাগশেষ (modulo) | `7 % 2` | 1 |
| `**` | power | `2 ** 3` | 8 |
| `== != < > <= >=` | তুলনা | `5 == 5` | True |
| `and or not` | logic | `True and False` | False |

`%` খুব কাজের: `n % 2 == 0` মানে n জোড় (even)।

## 4. if / elif / else — সিদ্ধান্ত নেওয়া

```python
marks = 72
if marks >= 80:
    print("A+")
elif marks >= 70:
    print("A")
else:
    print("Lower")
```

**Indentation (বাম দিকের space) খুব জরুরি!** Python এ `{ }` নেই — 4 space দিয়ে বোঝানো হয় কোনটা কার ভিতরে। `:` ভুলে গেলে error।

## 5. Loop — একই কাজ বারবার

```python
for i in range(5):        # i = 0,1,2,3,4  (5 টা বাদ)
    print(i)

for i in range(1, 6):     # 1,2,3,4,5
    print(i)

count = 0
while count < 3:          # condition True থাকা পর্যন্ত চলে
    print(count)
    count += 1            # count = count + 1
```

- `range(a, b)` → a থেকে **b-1** পর্যন্ত।
- `while` এ variable বাড়াতে ভুলে গেলে **infinite loop**।
- `break` = loop থামাও, `continue` = এই round বাদ দিয়ে পরেরটায় যাও।

## 6. String

```python
s = "Python"
s[0]        # 'P'   (index 0 থেকে শুরু)
s[-1]       # 'n'   (শেষ থেকে)
s[1:4]      # 'yth' (1 থেকে 3, 4 বাদ)
len(s)      # 6
s.upper()   # 'PYTHON'
s + "3"     # 'Python3'
s * 2       # 'PythonPython'
```

String **immutable** — `s[0] = "J"` error দেবে। নতুন string বানাতে হয়।

## 7. List — জিনিসের সারি

```python
nums = [10, 20, 30]
nums.append(40)      # [10,20,30,40]
nums[0] = 99         # list বদলানো যায় (mutable)
nums.remove(20)      # value দিয়ে মোছা
nums.pop()           # শেষেরটা মোছে ও return করে
len(nums)
for x in nums:       # সরাসরি element ধরে loop
    print(x)
```

Slicing: `nums[1:3]`, `nums[::-1]` (উল্টো)।

## 7A. List vs Tuple vs Set vs Dict — এক নজরে

| | Syntax | Order | বদলানো যায়? | Duplicate? |
|---|---|---|---|---|
| list | `[1,2]` | আছে | ✅ | ✅ |
| tuple | `(1,2)` | আছে | ❌ | ✅ |
| set | `{1,2}` | নেই | ✅ | ❌ |
| dict | `{"a":1}` | আছে (3.7+) | ✅ | key ❌ |

## 8. Function — নিজের বানানো কাজ

```python
def add(a, b):          # def = define, a ও b = parameter
    return a + b        # return = ফলাফল ফেরত দাও

result = add(3, 4)      # 3, 4 = argument
print(result)           # 7
```

- `return` না থাকলে function `None` ফেরত দেয়।
- `print` আর `return` এক জিনিস না: `print` স্ক্রিনে দেখায়, `return` মান ফেরত দেয় যাতে আবার ব্যবহার করা যায়।
- Default value: `def greet(name="friend"):`

## 9. Scope (সংক্ষেপে)

Function এর ভিতরে বানানো variable বাইরে পাওয়া যায় না (local variable)।

## Self-check (উত্তর নিচে)

1. `7 // 2` আর `7 % 2` কত?
2. `for i in range(3): print(i)` কী print করে?
3. `"abc"[1]` কী?
4. `input()` কোন type দেয়?

<details><summary>Answers</summary>

1. 3 এবং 1  2. 0 1 2 (আলাদা লাইনে)  3. `'b'`  4. string
</details>
