My solution

```python
def gen_all(items, length):
    """Generates [[1, 1], [1, 2], [2, 1], [2, 2]] for items=[1, 2] and length=2."""
    r = [()]
    for i in range(length):
        s = []
        for c in r:
            for x in items:
                s.append(c + (x, ))
        r = s
    return r
```

standard library solutions

```
from itertools import product
product(a, repeat=3)
# or if can't remember repeat keyword argument
product(*[a]*n)
```

# Ref

- [itertools — Functions creating iterators for efficient looping — Python 3\.7\.3 documentation](https://docs.python.org/3.7/library/itertools.html)
- [9\.7\. itertools — Functions creating iterators for efficient looping — Python 2\.7\.16 documentation](https://docs.python.org/2/library/itertools.html)