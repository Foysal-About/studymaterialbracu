# 07 — Files (Optional, কিন্তু সহজ marks)

## কেন Files?

Variable এর data program বন্ধ হলে হারিয়ে যায়। File এ লিখে রাখলে **স্থায়ীভাবে সংরক্ষিত** থাকে (যেমন Notepad এ লিখে save করা)।

## File খোলা: `open()`

```python
f = open("notes.txt", "r")
# ... কাজ ...
f.close()
```

### Mode

| Mode | মানে | file না থাকলে | আগের data |
|---|---|---|---|
| `"r"` | পড়ো (default) | ❌ FileNotFoundError | — |
| `"w"` | লেখো | নতুন বানায় | **মুছে ফেলে!** |
| `"a"` | শেষে যোগ (append) | নতুন বানায় | রেখে দেয় |
| `"r+"` | পড়া+লেখা | Error | রাখে |

⚠️ `"w"` মোডে খুললেই আগের সব লেখা মুছে যায়।

## ⭐ `with` ব্যবহার করো (নিজে close করে)

```python
with open("notes.txt", "w") as f:
    f.write("Hello\n")
    f.write("Python\n")
# এখানে file আপনাআপনি বন্ধ
```

`write()` এ নিজে `\n` দিতে হয়, `print` এর মতো নিজে নতুন লাইন দেয় না। আর শুধু string লেখা যায় (`f.write(5)` → TypeError, `str(5)` দাও)।

## পড়া

ধরো `notes.txt` এ আছে:
```
Hello
Python
Rocks
```

```python
with open("notes.txt") as f:
    print(f.read())          # পুরো file একটা string
# Hello\nPython\nRocks

with open("notes.txt") as f:
    print(f.readline())      # প্রথম লাইন: "Hello\n"

with open("notes.txt") as f:
    lines = f.readlines()    # ['Hello\n', 'Python\n', 'Rocks']

with open("notes.txt") as f:
    for line in f:           # ⭐ সবচেয়ে ভালো, লাইন ধরে ধরে
        print(line.strip())  # strip() শেষের \n সরায়
```

## Append

```python
with open("notes.txt", "a") as f:
    f.write("New line\n")
```

## Pattern 1: লাইন গোনা

```python
count = 0
with open("notes.txt") as f:
    for line in f:
        count += 1
print(count)
```

## Pattern 2: শব্দ গোনা + dictionary

```python
freq = {}
with open("notes.txt") as f:
    for line in f:
        for word in line.split():
            word = word.lower()
            freq[word] = freq.get(word, 0) + 1
print(freq)
```

## Pattern 3: সংখ্যা পড়ে যোগ

ধরো `nums.txt` এ প্রতি লাইনে একটা সংখ্যা:

```python
total = 0
with open("nums.txt") as f:
    for line in f:
        total += int(line.strip())
print(total)
```

## Pattern 4: Records (comma separated)

`students.txt`:
```
Rahim,80
Karim,65
```

```python
with open("students.txt") as f:
    for line in f:
        name, marks = line.strip().split(",")
        print(name, int(marks))
```

## Exception এর সাথে (Topic 5 এর সংযোগ)

```python
try:
    with open("missing.txt") as f:
        print(f.read())
except FileNotFoundError:
    print("File খুঁজে পাওয়া যায়নি")
```

## Useful string methods

`strip()`, `split()`, `split(",")`, `lower()`, `upper()`, `join()`, `replace()`।

## Common ভুল

- `"w"` দিয়ে খুলে আগের data হারানো (`"a"` চাই)।
- `\n` ভুলে সব লেখা এক লাইনে।
- `f.read()` দুইবার call — দ্বিতীয়বার খালি আসে (cursor শেষে)।
- Number file এ `write` করা (`str()` লাগে) আর পড়ার সময় `int()` না করা।
- File path ভুল / program যে folder এ চলছে সেখানে file নেই।

## Exam Tips

- r / w / a এর পার্থক্য।
- `read` / `readline` / `readlines` এর পার্থক্য।
- File পড়ে কিছু count/sum করা, অথবা list থেকে file এ লেখা।
