# Calculator

A tiny calculator librarry implemented in Python.

## Functions

- `add(a, b)` - returns the sum of `a` and `b`
- `subtract(a, b)` - returns `a` minus `b`
- `multiply(a, b)` - returns the product of `a` and `b`
- `divide(a, b)` - returns `a` divided by `b`, raises `ValueError` if `b` is zero

## Usage

```python
from calculator import add, subtract, multiply, divide

print(add(1, 2))       # 3
print(subtract(5, 3))  # 2
print(multiply(2, 4))  # 8
print(divide(10, 2))   # 5.0
```
