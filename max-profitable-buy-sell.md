* Difficulty: Simple
* Source: Adnan Aziz Book Preface
* Question "Given an array of numbers find the largest difference between any pair where smaller one has smaller index". `max(a_j - a_i)` where `i < j`.
* O(1) is not possible, no condition on array, we have to see each element at least once.

## Brute Force

* O(N^2) is brute-force. Compute difference for all pairs under index constraint. Imagine lower triangle of a matrix.
* `max([a[j] - a[i] for i in range(len(a)) for j in range(len(a)) if i < j])` Omg! I love Python. ^_^

Explanation of one-liner solution:

```python
sorted(
    [
        (
            a[j] - a[i], 
           'a[{i}]={ai}, a[{j}]={aj}'.format(i=i, ai=a[i], j=j, aj=a[j])
        )
        for i in range(len(a)) for j in range(len(a))
        if i < j
    ]
)
```
* So, an efficient solution must be either O(Nlog(N)) or even O(N)

## Sub-optimal

* How to go from N^2 to Nlog(N)?
* Sort... Meh. Breaks the order.
* Divide and Conquer...
  * Find solution for first half `Ans(left)`. 
  * find solution for second half `Ans(right)`. 
  * Merge answer is always `Max(right) - Min(left)` because index order will be preserved. O(N/2)
  * `Ans(a) = Max(Ans(left), Ans(right), Max(right) - Min(left))`
```python
def max_buy_sell_2(a):  # assume len(a) >= 2
    if len(a) == 2: return a[1] - a[0]
    if len(a) == 3: return max(a[1] - a[0], a[2] - a[0], a[2] - a[1])
    mid = int(len(a) / 2)
    left = max_buy_sell_2(a[:mid])
    right = max_buy_sell_2(a[mid:])
    merge = max(a[mid:]) - min(a[:mid])
    return max(left, right, merge)
```
* Which gives standard O(Nlog(N))

## Optimal

* O(N) solution means we can find the answer in constant number of scans (hopefully one)
* Which requires using extra memory.
* While scanning store necessary information, "state", using which we can not only compute the answer for sub-array a[0:k], but also state is update-able between successive iteration steps.
* A potential state could be "minimum so far". at each scan iteration compare current value `x = a[k]` with `min_so_far` and update `min_so_far`.

```python
def max_buy_sell_3(a):
    min_so_far = min(a[0], a[1])  # be careful, it is not simply a[0]
    max_diff = a[1] - a[0]
    for x in a[2:]:
        max_diff = max(x - min_so_far, max_diff)
        min_so_far = min(min_so_far, x)
    return max_diff
```

* I should be able to code this for scanning in reverse order

```python
def max_buy_sell_4(a):
    max_so_far = max(a[-2], a[-1])
    max_diff = a[-1] - a[-2]
    for x in a[-3::-1]:  # be careful, a[-3:0:-1] would have ignored first element!
        max_diff = max(max_so_far - x, max_diff)
        max_so_far = max(max_so_far, x)
    return max_diff
```

# Generalizations