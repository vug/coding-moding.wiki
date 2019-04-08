This is the first problem mentioned in MIT 6.006 at their introductory lecture. It's goal is give a taste of reasoning about computational complexity. The proposed binary search variant algorithm is easy to grasp, but not so easy to prove.

**Problem**: given an array of unsorted integers, there is a peak at `i` if `a[i-1] <= a[i]` and `a[i] >= a[i+1]`. Assume out of boundary values are `-Inf`.

Brute force solution is O(N), because while iterating over the array items, the check for peak-ness is done by at most two comparisons.

At first this feels like the most efficient solution, because the array is unsorted. However, it is still possible to boost the efficiency using a binary search variant.

**Algorithm**: Recursive search in range `(lo, hi)` where `lo <= hi`. `mi = (lo + hi) // 2`. If `a[mi] >= a[mi-1] and a[mi] >= a[mi+1]` then `mi` is a peak. Else if, `a[mi] < a[mi-1]`, smaller then left value, don't bother with left side, focus the range to right side. `lo = mi + 1`. Otherwise (larger then left value), focus to left side `hi = mi - 1`.

```python
def find_peak(a):
    def is_peak(a, ix):
        if mi == 0: return a[0] >= a[1]
        elif mi == len(a) - 1: return a[-1] >= a[-2]
        else: return a[mi] >= a[mi - 1] and a[mi] >= a[mi + 1]
    if len(a) <= 1: return None
    if len(a) == 2: return max((a[0], 0), (a[1], 1))[1]
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mi = (lo + hi) // 2
        if is_peak(mi):
            return mi
        elif a[mi] < a[mi - 1]:
            lo = mi + 1
        else:  # a[mi] < a[mi + 1]
            hi = mi - 1
        return lo
```

# Why this works?

- There is always a peak.
  - Problem is not defined for `N < 2`. For `N = 2` there is peak: if they are the same both are peaks, if different, bigger one is peak.
  - `N = 3`. If new item is added next to non-peak, peak-ness of peak one will not change. So, say, new item is added next to the peak, then if it is bigger new item is peak, if smaller old peak is still a peak. 
  - Therefor `N >= 3` has a peak too.
- Now that we established that there is at least one peak, let's see when there is only one peak.
- There is only one peak, when the input is a "mountain shaped." i.e. there are `k` indices where values are increasing, and `N - k` indices where they decreasing (`0 <= k <= N`). Deviations from this form gives are more peaks.
- Binary search variance that updates the index range to include the increasing direction (and excludes decreasing direction) climbs up this mountain structure. See [Peak Index in a Mountain Array \- LeetCode](https://leetcode.com/problems/peak-index-in-a-mountain-array/)
- In general there are 4 different local relation cases [3, 2, 1], [2, 1, 2], [1, 2, 3], [1, 2, 1]. Last one is a peak.
- key understanding: If it is a sorted array, and at `mi` we get the pattern [1, 2, 3], then if we go to range on the left, there are no peaks, we should go to range on the right, the increasing direction, to arrive to the peak.
- in other words, the only sub-array with no peaks is the sorted one where out-of-bound values keeps the sorted-ness and we are making sure we won't fall into that kind of a range.
- the search path for a more complex pattern is basically 
  - some random jumps where we always have a range with a peak, 
  - and probably hit a peak randomly, 
  - or climb up any local mountain shapes if there are any.

# A note on the nature of input data pattern

the real world gain depends on the nature of the sequence. If the values are pulled from uniform random distribution then there is a fixed probability for each item to be a peak. 

```
>>> import random
>>> def make_random_array(n):
...     return [random.randint(0, 10) for _ in range(n)]
>>> def is_peak(a, i):
...     if i == 0:
...             return a[1] <= a[0]
...     elif i == len(a) - 1:
...             return a[-2] <= a[-1]
...     else:
...             return a[i - 1] <= a[i] and a[i + 1] <= a[i]

>>> sum([is_peak(a, i) for a in [make_random_array(1000) for _ in range(1000)] for i in range(len(a))]) / 1000000
0.380684
```

take `p = 0.38`, then for `n = 5` probability of having a peak becomes `1 - p^5 = 99%`. (This assumes peak-ness tests of successive indices are independent. Which is not the case.)

In 5 steps binary search can cover an array of length `2^5 = 32`.

I guess, binary search will shine if the data as increasing or decreasing chunks. Binary search won't enter downhill slope and hops over uphill slope.

# Ref

- [A simple reason why binary search works \- LeetCode Discuss](https://leetcode.com/problems/find-peak-element/discuss/192138/A-simple-reason-why-binary-search-works)
- [Find a peak element \- GeeksforGeeks](https://www-geeksforgeeks-org.cdn.ampproject.org/v/s/www.geeksforgeeks.org/find-a-peak-in-a-given-array/amp/)
- MIT 6.006 [1\. Algorithmic Thinking, Peak Finding \- YouTube](https://www.youtube.com/watch?v=HtSuA80QTyo)
  - [6.006 Lecture 01: Algorithmic thinking, peak finding - Notes](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/lecture-videos/MIT6_006F11_lec01.pdf)
  - [R1\. Asymptotic Complexity, Peak Finding \- YouTube](https://www.youtube.com/watch?v=P7frcB_-g4w&list=PLxHgyoYqi6Yb5c5p-mcWiteEoNEh3aG8p&index=2)
  - [6.006 Recitation 1 Notes: Asymptotic Complexity, Peak Finding](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/recitation-videos/MIT6_006F11_rec01.pdf)
- [Find the maximum by binary search \(recursion and iteration\) \- LeetCode Discuss](https://leetcode.com/problems/find-peak-element/discuss/50232/Find-the-maximum-by-binary-search-(recursion-and-iteration))
