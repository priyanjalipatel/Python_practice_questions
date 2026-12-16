# Weather question — where I stopped (13 Dec 2026)

## The error I got
```
assert weather(30, "bad") == "Hot"
NameError: name 'weather' is not defined
```

### 1. NameError: the function wasn't defined in this session
`Cell In[1]` means this was the first cell run since the kernel started (after a restart or reopening the notebook).
A notebook only knows functions whose `def` cell has been run in the current session.

**Fix:** run the `def weather(...)` cell first, then the tests. Habit: **Run All** / **Restart & Run All** before trusting results.

### 2. Even then, the test is wrong
`weather(30, "bad")` never returns `"Hot"`. Python checks humidity first, so `"bad" < 0` raises a **TypeError** (string vs number).
The function returns nothing, so `== "Hot"` is never compared.

`assert ... == ...` tests **return values**. To test that a function **raises an error**, use try/except:

```python
try:
    weather(30, "bad")
    assert False, "expected TypeError"
except TypeError:
    pass
```

## ▶ Start tomorrow with this question
What happens if you write `except ValueError:` there instead of `except TypeError:`?
Guess first, then run it and see whether the error gets caught.

## Then
- Save `weather_humidity.ipynb` (it was empty on disk, 0 bytes): paste the function and all the `assert` tests, then Run All.
- Move on to **Question 5: salary deductions**. Write your own `assert` tests for it, including boundary values.

## Rules to remember
- `ValueError` = right type, wrong value (humidity = 150)
- `TypeError` = wrong type ("30")
- Never catch an error just to return "Invalid"; that hides the bug from the caller.
