# Python Tricks

I believe that knowing details of how to implement data structures and algorithms in the choice of programming language,  how to use advanced language features and standard library structures is essential for developing solutions fast and getting not side-tracked on trivial parts. It also makes the code less error prone.

## Arithmetic, Numbers

- **Binary representation**: `bin(an_int)`  returns `'0b101'`
- **Floor division**: Can use `7 // 3` instead of `int(7 / 3)` to ignore digits after decimal point.

## Collections

- **Histogram**: `c = Counter(a_list)`  returns a `dict`-like object.

## Classes

- **Adding methods**: Say I've a `Circle` class with only a `radius` attribute given in the problem. If it is OK to augment the class, then `Circle.area = lambda self: math.pi * self.radius ** 2` will give all existing `Circle` objects an `area()` method.
  - if Class manipulation is not allowed, it is also possible to add methods to existing objects without changing the class. `from types import MethodType; circle1.area = MethodType(circle1, lambda self: math.pi * self.radius ** 2)` but don't think that this will be necessary.
- **Comparison in Python 3**: Python 3 does not have `__cmp__` (unlike Python 2) and it needs implementation of all variants of `__eq__` (i.e. ne, lt, le, gt, ge). There is `from functools import total_ordering` decorator for lazy people. Just implement `__eq__` and `__le__` methods and it fills the rest (via tricks such as `def __ne__(): return not self.__eq__()`). 
  - Example: comparing ranges just by their lower bounds:

```python
from functools import total_ordering

@total_ordering
class Range(object):   
    def __init__(self,lower_bound,upper_bound):
        self.lower_bound = lower_bound
        self.upper_bound = upper_bound
    def __eq__(self, other): return self.lower_bound == other.lower_bound
    def __lt__(self, other): return self.lower_bound < other.lower_bound
```

## Lists

- **Reverse (in-place)**: `a.reverse()`
- **Reverse (shallow copy)**: `a[::-1]`
- **Sort (in-place)**: `a.sort(reverse=a_bool)` 
  - if `list` items do not have suitable comparison methods (e.g. `__lt__()`) defined, a temporary comparison methodology can be introduced via `a.sort(key=lambda x: func(x))` where `func()` is expected to return something that has natural, defined ordering.
- **Sort (shallow copy)**: `sorted(a, reverse=a_bool)`
- **Swap**: `a[i], a[j] = a[j], a[i]` does in-place swapping. (`a[i]` can be another array too)
- **Transpose 2D list (shallow copy)**: Grids of numbers, matrices etc. can be represented using a list of lists. Transpose operation can be implemented using `zip()`, which usually is used to loop over multiple iterables synchronously. In Python 2 `zip(*a)` was enough. But in Py3 either use `list(zip(*a))` which returns a list of tuples, or use [list(r) for r in zip(*a)] which returns a list of lists.
  - Of course, if numpy is allowed, it is a breeze `np.transpose(a)` (given `a[i][j]` are numpy compatible objects) which returns a numpy array.
- Reverse slice down to index zero `a[k:0:-1]` will exclude first element, because second argument of a slice is exclusive. Just do not put 0 there `a[k:0:-1]`.
- stack using list: peek: `a[-1]`. pop: `a.pop()`. push: `a.append(x)`. is_empty: `len(a)==0`.

## Memoization

Can be implemented using decorators, which are functions that take and return functions, and while doing that they can introduce closure.

```python
def memoize(f):
    results = {}
    def lookup_or_compute(x):
        if x not in results:
            results[x] = f(x)
        return results[x]
    return lookup_or_compute

@memoize
def fib(n):
    if n == 0: return 0
    if n == 1: return 1
    return fib(n - 1) + fib(n - 2)
```

## Ranges

- `range(start, stop, step)`. Negative start value will result in an empty range, as long as `step` is not given or is not negative.

## Sets

- **Set difference**: `s.difference(t)`
- **Get an element**: Sets do not support getting elements via indices. To get the element of a set of one item use `s.pop()`

## Strings

- **Slices on strings** return strings, not lists. Hence `s[::-1]` returns reversed string. `''.join(list(reversed(s)))` is not needed.