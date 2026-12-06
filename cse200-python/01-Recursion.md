# 01 — Recursion

## Recursion কী?

যখন একটা function **নিজেকেই call করে** — ছোট একটা version এর সমস্যা সমাধান করার জন্য।

**Real-life উপমা:** রুশ পুতুল (matryoshka) — একটা পুতুল খুললে ভিতরে আরেকটা ছোট পুতুল, যতক্ষণ না সবচেয়ে ছোটটা পাও।

## দুইটা জিনিস সবসময় লাগবে

1. **Base case** — কখন থামবে (সবচেয়ে ছোট সমস্যা, সরাসরি উত্তর জানা)।
2. **Recursive case** — নিজেকে call করবে, কিন্তু **আরো ছোট input** দিয়ে।

> Base case ভুলে গেলে function চিরকাল নিজেকে call করবে → `RecursionError: maximum recursion depth exceeded`।

## Example 1: Factorial

`n! = n × (n-1) × ... × 1`, আর `0! = 1`। লক্ষ্য করো: `5! = 5 × 4!`

```python
def factorial(n):
    if n == 0:            # base case
        return 1
    return n * factorial(n - 1)   # recursive case

print(factorial(5))   # 120
```

### Trace (খাতায় এভাবে করবে) — factorial(3)

```
factorial(3) = 3 * factorial(2)
                    factorial(2) = 2 * factorial(1)
                                        factorial(1) = 1 * factorial(0)
                                                            factorial(0) = 1   ← base
                                        factorial(1) = 1 * 1 = 1
                    factorial(2) = 2 * 1 = 2
factorial(3) = 3 * 2 = 6
```

নিচে নামার সময় call জমা হয় (stack), base case এ পৌঁছে উপরে ফেরার সময় উত্তর গুণ হয়।

## Example 2: 1 থেকে n এর যোগফল

```python
def sum_n(n):
    if n == 0:
        return 0
    return n + sum_n(n - 1)

print(sum_n(4))   # 4+3+2+1 = 10
```

## Example 3: Fibonacci

Series: 0, 1, 1, 2, 3, 5, 8, 13 ... (প্রতিটা = আগের দুইটার যোগ)

```python
def fib(n):
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fib(n - 1) + fib(n - 2)

print(fib(6))   # 8
```

দুইটা base case, আর দুইবার নিজেকে call (ধীর, কিন্তু exam এ সাধারণ)।

## Example 4: Countdown (print করা)

```python
def countdown(n):
    if n == 0:
        print("Go!")
        return
    print(n)
    countdown(n - 1)

countdown(3)    # 3 2 1 Go!
```

**Print এর জায়গা বদলালে output উল্টে যায় — exam এর প্রিয় trick:**

```python
def show(n):
    if n == 0:
        return
    show(n - 1)     # আগে recursion
    print(n)        # পরে print

show(3)    # 1 2 3
```

## Example 5: List এর sum

```python
def list_sum(lst):
    if len(lst) == 0:
        return 0
    return lst[0] + list_sum(lst[1:])

print(list_sum([2, 4, 6]))   # 12
```

## Example 6: String reverse

```python
def rev(s):
    if s == "":
        return ""
    return rev(s[1:]) + s[0]

print(rev("abc"))   # cba
```

trace: `rev("abc") = rev("bc") + "a" = (rev("c") + "b") + "a" = ((rev("") + "c") + "b") + "a" = "cba"`

## Example 7: Power

```python
def power(base, exp):
    if exp == 0:
        return 1
    return base * power(base, exp - 1)

print(power(2, 5))   # 32
```

## Example 8: Palindrome check

```python
def is_pal(s):
    if len(s) <= 1:
        return True
    if s[0] != s[-1]:
        return False
    return is_pal(s[1:-1])

print(is_pal("madam"))   # True
print(is_pal("abca"))    # False
```

## Example 9: GCD (Euclid)

```python
def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

print(gcd(48, 18))   # 6
```

## নিজে recursive function লেখার 3-step formula

1. **ছোট সমস্যা কোনটা?** → base case লেখো।
2. **বড় সমস্যাকে কিভাবে "একটু ছোট" সমস্যায় ভাঙা যায়?** (n → n-1, list → list[1:])
3. ছোট উত্তরের সাথে বর্তমান step জোড়ো (`n * ...`, `+ ...`)।

## Recursion vs Loop

| | Loop | Recursion |
|---|---|---|
| Memory | কম | বেশি (প্রতি call stack এ জায়গা নেয়) |
| Code | কখনো লম্বা | কখনো ছোট ও পরিষ্কার |
| Risk | infinite loop | RecursionError (stack overflow) |

## Common ভুল

- Base case নেই বা কখনো পৌঁছানো যায় না (যেমন `factorial(n+1)`)।
- `return` ভুলে যাওয়া: `n * factorial(n-1)` লিখে `return` না দিলে `None` আসে।
- Negative input এ `factorial(-1)` কখনো 0 তে পৌঁছায় না → error।

## Exam Tips

- Output প্রশ্নে call tree আঁকো, print কোথায় (recursive call এর আগে না পরে) সেটা দেখো।
- "Base case কী?" — প্রায় প্রতি বছর আসে।
- Fibonacci এর `fib(n)` এর call সংখ্যা count করতে বলতে পারে।
