# 05 — Exception Handling

## Exception কী?

Program চলার সময় কিছু ভুল হলে Python **error (exception)** দেখিয়ে program বন্ধ করে দেয়। Exception handling মানে সেই ভুল **ধরে (catch) সুন্দরভাবে সামলানো**, যাতে program crash না করে।

**উপমা:** ATM এ ভুল PIN দিলে machine বন্ধ হয়ে যায় না, "Wrong PIN, try again" বলে। এটাই exception handling।

```python
x = int(input("Number: "))   # user "abc" দিলে ValueError → crash
print(10 / x)                # user 0 দিলে ZeroDivisionError → crash
```

## Error এর ধরন

| Error | কখন হয় | Example |
|---|---|---|
| `SyntaxError` | ভুল লেখা (program চলার আগেই) | `print("hi"` |
| `NameError` | নেই এমন variable | `print(abc)` |
| `TypeError` | ভুল type এ operation | `"5" + 3` |
| `ValueError` | type ঠিক, value ভুল | `int("abc")` |
| `ZeroDivisionError` | 0 দিয়ে ভাগ | `5 / 0` |
| `IndexError` | list এর বাইরের index | `[1,2][5]` |
| `KeyError` | dict এ নেই এমন key | `{"a":1}["b"]` |
| `FileNotFoundError` | file নেই | `open("x.txt")` |
| `AttributeError` | নেই এমন method/attribute | `(1,2).append(3)` |
| `RecursionError` | base case নেই | |

## try / except — মূল কাঠামো

```python
try:
    x = int(input("Number: "))
    print(10 / x)
except ValueError:
    print("সংখ্যা দাও!")
except ZeroDivisionError:
    print("0 দিয়ে ভাগ হয় না!")
```

কাজ করার নিয়ম:
1. `try` এর ভিতরের code চলে।
2. Error হলে সাথে সাথে try এর বাকি অংশ **বাদ**, মিলে যাওয়া `except` এ যায়।
3. Error না হলে `except` সব বাদ।

## সব অংশ একসাথে: try / except / else / finally

```python
try:
    n = int(input("Number: "))
    result = 10 / n
except ValueError:
    print("Invalid number")
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print("Result:", result)       # error না হলে শুধু তখন চলে
finally:
    print("Done")                  # সবসময় চলে — error হোক বা না হোক
```

| Block | কখন চলে |
|---|---|
| `try` | সবসময় প্রথমে |
| `except` | try তে মিলে যাওয়া error হলে |
| `else` | try তে **কোনো error না** হলে |
| `finally` | **সবসময়** (file বন্ধ করা, cleanup) |

Input `5` → `Result: 2.0` তারপর `Done`। Input `0` → `Cannot divide by zero` তারপর `Done`।

## একাধিক error একসাথে / সব error

```python
except (ValueError, TypeError):
    print("Bad input")

except Exception as e:        # যেকোনো error; e তে message থাকে
    print("Error:", e)
```

`except:` (কিছু ছাড়া) সব ধরে, কিন্তু খারাপ practice — কোন error বোঝা যায় না। বিশেষ error আগে, `Exception` সবার শেষে।

```python
try:
    d = {"a": 1}
    print(d["b"])
except KeyError as e:
    print("Missing key:", e)      # Missing key: 'b'
```

## raise — নিজে exception তোলা

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient balance")
    return balance - amount

try:
    withdraw(100, 500)
except ValueError as e:
    print(e)                     # Insufficient balance
```

## Custom exception

```python
class NegativeAgeError(Exception):
    pass

def set_age(age):
    if age < 0:
        raise NegativeAgeError("Age cannot be negative")
    return age

try:
    set_age(-5)
except NegativeAgeError as e:
    print("Caught:", e)
```

## ⭐ Pattern: সঠিক input না দেওয়া পর্যন্ত জিজ্ঞেস করো

```python
while True:
    try:
        age = int(input("Age: "))
        break                    # ঠিক হলে loop শেষ
    except ValueError:
        print("Number দাও, আবার চেষ্টা করো")
print("Your age:", age)
```

## ⭐ finally এর ধাঁধা (output প্রশ্ন)

```python
def f():
    try:
        return "try"
    finally:
        print("finally")

print(f())
# finally
# try
```

`return` হওয়ার আগেও `finally` চলে।

## Flow trace উদাহরণ

```python
try:
    print("A")
    x = 1 / 0
    print("B")          # কখনো চলবে না
except ZeroDivisionError:
    print("C")
print("D")
# A  C  D
```

## Common ভুল

- `except` এর বানান/error নাম ভুল (`ZeroDivisonError` → NameError)।
- Error এর type মেলে না → `except` কাজ করবে না, program crash।
- `try` এ অনেক বেশি code রাখা — শুধু ঝুঁকিপূর্ণ line রাখো।
- `except Exception` কে সবার আগে রাখা (পরের except কখনো পৌঁছায় না)।

## Exam Tips

- try/except/else/finally এর কোনটা কখন চলে — descriptive + output।
- কোন code কোন exception দেবে (input দিয়ে বলতে বলে)।
- `raise` ও custom exception লেখা।
- Input validation loop (উপরের pattern)।
