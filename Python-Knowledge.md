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

## Itertools

Itertools provides standard library functions for combinations, permutations, cartesian product, generator combination etc. Assume `import itertools`.

- **powerset**: the set of all subsets. Actually, **subsequences** is a better name, for the case when sequence order is kept.

```python
def subsequences(seq):
    for subseq_size in range(len(seq) + 1):
        yield from itertools.combinations(seq, subseq_size)
```

instead of `yield from` line we could have utilized `itertools.chain` via

```python
def subsequences(seq):
    generators = (itertools.combinations(seq, subseq_size) for subseq_size in range(len(seq)+1))
    return itertools.chain.from_iterable(generators)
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
- **stack using list**: peek: `a[-1]`. pop: `a.pop()`. push: `a.append(x)`. is_empty: `len(a)==0`.
- **List manipulation timing comparisons**
  - Appending an item to a list `a=list(range(100))`, `a.append(1)`, is faster than list concatenation, `a=a+[1]`. Duh. 
  - Similarly, extending a list `b=[1]`, `b.extend(a)` is faster than list concatenation `b=b+a` Duh.
  - Slice assignment, `a[:50]=c` where `c=50`, is faster than updating individual items of a list, `for i in range(50): a[i]=1`.
  - Computing a constant list via `[1]*100` is faster than `[1 for _ in range(100)]`.

## Loops

loop over the list using indices

```python
for ix in range(len(a)):
    f(ix, a[ix])
```

loop over items without dealing with indices

```python
for x in a:
    f(x)
```

loop using both indices and items

```python
for ix, x in enumerate(x):
    f(ix, x)
```

loop over two lists of same length simultaneously

```python
for x, y in zip(a, b):
    f(x, y)
```

loop over successive items without indices (use above trick)

```python
for prev, curr in zip(a[:-1], a[1:]):
    f(prev, curr)
```

loop over all subarrays

```python
for i in range(len(a)):
    for j in range(i, len(a)):
        f(i, j, a[i], a[j], a[i:j+1])

for i in range(len(a)):
    for j in range(i + 1, len(a) + 1):
        f(i, j, a[i], a[i:j])  # can't use a[j]
```

loop over all subsequences (utilize `itertools.combinations`)

```python
import itertools
def subsequences(a):
    for subseq_size in range(len(a) + 1):
        yield from itertools.combinations(a, r=subseq_size)
```

### variations on subsequences

```python
def subseqs1(seq):
    """use chain.from_iterable instead of yield from"""
    return itertools.chain.from_iterable(itertools.combinations(seq, n) for n in range(len(seq)+1))

def subseqs2(seq):
    """Recursive. Helper accumulates results in array, returns None."""
    result = []
    def helper(subseq, left):
        if not left:
            result.append(subseq)
            return
        helper(subseq + left[0:1], left[1:])
        helper(subseq.copy(), left[1:])
    helper(list(), seq)
    return result

def subseqs3(seq):
    """Recursive. Helper returns results."""
    def helper(subseq, left):
        r = []
        if not left:
            return [subseq]
        r.extend(helper(subseq + left[0:1], left[1:]))
        r.extend(helper(subseq.copy(), left[1:]))
        return r
    return helper(list(), seq)

def subseqs4(seq):
    """Recursive. Returns generator, instead of computing whole list."""
    def helper(subseq, left):
        print(subseq, left)
        if not left:
            yield subseq
        else:
            yield from helper(subseq + left[0:1], left[1:])
            yield from helper(subseq.copy(), left[1:])
    return helper(list(), seq)
```

## Memoization

`functools` standard library comes with a memoization implementation.

```python
import functools

@functools.lru_cache(maxsize=1000)  # maxsize=None for non-LRU, infinite cache
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)
```

In case library functions are not allowed, they can be implemented using decorators, which are functions that take and return functions, and while doing that they can introduce closure.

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
**Substring comparison**
- If needed to peek at a substring without generating a new string, instead of using slices on string, a `memoryview` can be used. In Python 3, `memoryview`s are only on bytearrays. Hence strings has to be parsed from the source as bytes.

```python
mv = memoryview(b'abcd')
mv[1:3] == b'bc'  # True
```

a string can be converted to bytes by indicating its encoding explicitly

```python
bytes('ugur', encoding='ascii')  # b'ugur'
bytes('ugur', encoding='utf-8')  # b'ugur'
bytes('uğur', encoding='ascii')  # UnicodeEncodeError
bytes('uğur', encoding='utf-8')  # b'u\xc4\x9fur'
```

# Profiling

Ref: [Profiling with Python \- YouTube](https://www.youtube.com/watch?v=-HJP00v19p8)

## Simple time measurements

```python
import time
time.time()  # 1556140176.728118
```

`time` function has a resolution. So, if needed to measure duration of short operations, needs to do many of them in a loop.

```python
t0 = time.process_time()
process(n)
t1 = time.process_time()
runtime = t1 - t0
optime = runtime / n
```

Another unreliability is due to the fact that the machine is multiprocessing and working on unrelated tasks. So, run multiple times and choose fastest result.


[time.clock() — Time access and conversions — Python 3\.7\.3 documentation](https://docs.python.org/3/library/time.html#time.clock) :
> Deprecated since version 3.3: The behaviour of this function depends on the platform: use perf_counter() or process_time() instead

## utilize timeit module

```
import timeit
timeit.timeit(stmt='process(x)', setup="from __main__ import process", number=1000)
timeit.repeat(stmt='process(x)', setup="from __main__ import process", number=1000, repeat=3)
```

`time.perf_counter()` is the default timer of `timeit` [source](https://docs.python.org/3.7/library/timeit.html#timeit.default_timer).

# Standard Library

* `functools` [functools — Higher\-order functions and operations on callable objects](https://docs.python.org/3/library/functools.html)
  * `lru_cache` (decorator), `total_ordering` (decorator), `reduce(function, iterable[, initializer])`.