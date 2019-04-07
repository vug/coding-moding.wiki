Given an array of comparable items, for each item find the value and/or index that comes before (after) it that is smaller. `{max(iy) | iy < ix, y < x}`.

```
indx 0 1 2 3 4 5 6 7 8
item 2 5 7 3 3 5 4 6 1
smaller before
vals - 2 5 2 2 3 3 4 -
indx N 0 1 0 0 4 4 6 N (N=-1)
smaller after
vals 1 3 3 1 1 4 1 1 -
indx 8 3 3 8 8 6 8 8 N (N=9)
```

## Parallel, inefficient solution

Compute `nsv` separately for each index, by looping over items from `ix-1` towards left, or `ix+1` towards right.

```python
def nsv(a, ix):
    iy = ix - 1
    while iy >= 0:
        if a[iy] < a[ix]:
            return (iy, a[iy])
    return (None, None)  # return (-1, None)
```

`nsv` can be computed for different indices in parallel. However, for near indices, same comparisons are repeated ineffectively.

## Sequential solution with a mutable state

Keep a mutable state so that at the new index computing `nsv` will be in `O(1)` or `O(logN)` time. 

Trick: In our state, we should keep values smaller than current value, just in case, in the future of the iteration, values smaller than current value can show up.

Observe that, we don't have to remember values greater than current value. `a[ix+1] > a[ix]` remember `a[ix]`. `a[ix+1] <= a[ix]` forget `a[ix]`.

`a = [2 5 7 4]`. Remember 2. Remember 5 (and 2). Remember 7 (and 5, 2). Forget 7. Forget 5. Remember 4 (and 2). 

at `ix = 3`
```
  F F 
R R R R
2 5 7 4
```

The way things to remember accumulate end forgotten looks like a stack.

```python
def all_nearest_smaller_values(a):
    s = Stack()
    r = []
    for ix, x enumerate(a):
        while s and s.peek()[1] >= x:
            s.pop()
        if not s:
            r.append((None, None))  # (-1, None)
        else:
            r.append(s.peek())
        s.push((ix, x))
     return r
```

# Ref

- https://en.wikipedia.org/wiki/All_nearest_smaller_values

```
S = new empty stack data structure
for x in the input sequence:
    while S is nonempty and the top element of S is greater than or equal to x:
        pop S
    if S is empty:
        x has no preceding smaller value
    else:
        the nearest smaller value to x is the top element of S
    push x onto S
```