Given an array of integers, interpret them as the bars of a histogram or the silhouette of a skyline, and find the largest rectangle that can fit in it.

**Problem categorization**: It says "largest" hence it is an optimization problem. Items (rectangles) are discrete, hence combinatorial optimization.
A rectangle can be defined by its left side, right side and height properties (k, l, h). Natural borders for them are: `0 <= k, l <= len(a)` and `0 <= h <= max(a)`.

- First a "decision problem" can tell us whether a chosen `(k, l, h)` is a valid rectangle. 3 indices to play with, hence in `N^2 * H` steps we can get all valid rectangles. The validness condition is whether all blocks of the rectangle are part of the histogram or not. 
- Or a tighter definition is whether `h <= min(a[k:l+1])`.
- Then a simple `max` optimization among the set of all valid rectangles, where their area is `h * (l - k)` gives us the largest rectangle.

## Brute-force

For a chosen `(k, l)` pair, the valid rectangle definition tells us that among valid ones, the largest one is the one where `h = min(a[k:l+1])`.

```python
def largest_rectangle(a):
    areas = []
    for k in range(len(a)):
        for l in range(k, len(a)):
            h = min(a[k:l])
            area = h * (l - k)
            areas.append(area)
    return max(areas)
```

or in one-line `lambda a: max([min(a[k:l+1]) * (l - k)  for k in range(len(a)) for l in range(k, len(a))])`

Computation of `min(a[k:l+1])` is O(N) and looping over `(k, l)` is O(N^2), hence this brute-force solution is O(N^3)`.

## Shrink search space: O(N^2)

How can we eliminate more of search space without touching them? Observe that, for a fixed `k` and `h` increasing `l` will give a valid/optimal triangle only if a[l+1] >= a[l], namely if `a[l+1]` is less then `a[l]`, then there is no need for iterating further. And similarly, for fixed `l` and `h` iterating `k` towards left is futile when `a[k-1]` less then `a[k]`.

To incorporate this observation into our search, lets have only one index, `i`, to iterate over the array, for each `i` find optimal `k` and `l` by setting `h = a[i]`. optimal `k` and `l` are found by going further away from `i` as much as we can while the bar/building heights does not decrease.

```python
def largest_rectangle_brute(a):
    areas = []
    for j, h in enumerate(a):
        i = j - 1
        while i >= 0 and a[i] >= a[j]:
            i -= 1
        k = j + 1
        while k < len(a) and a[k] >= a[j]:
            k += 1
        area = h * (k - i - 1)
        areas.append(area)
    return max(areas)
```

`i` iterates over all array, O(N). and for each i, we might have to iterate over whole array again O(N), hence complexity is O(N^2). A flat histogram/skyline is the worst-case scenario for this problem.

## Entertain stateful search idea: O(N) solution

So, it is possible to solve this problem in O(N). Which is very hard for me to come up myself. The idea, while iterating `i`, to keep a state that'll help us to pull all necessary information about past heights and indices needed to find the largest rectangle so far.

The water trapping problem is a similar problem, where we iterate over the array 3 times. Once from left to right and store a cache for backwards information. Once from right to left to store forward information. And once to combine them to get local best values. I'd be OK with that type of having O(N) time preparations too.

- stateful iteration: when travelling in combinatorial space, when we want to reduce computations, we can choose smarter paths, and keep a state on the way that'll prevent extra computation. i.e., brute-force solution was "finding all valid combinations". O(N^2) solution: scan a subset of all dimensions (or another non-dimension property) again do some computation, but less. O(N) solution is keep a computationally O(N) state that is going to be updated depending on the path followed in combination space, i.e. for a given iteration property the state cannot be computed by itself, it is path dependent!
- caching: computing some path dependent states/quantities once by iterating over the property, that are computationally O(N) and storing them. except the stored items to be simple structures (integer etc.)
- ...

## Leverage a known "building block" problem

Stateful sequence iteration is complex, and doing it per problem is prone to mistakes. Instead, let's use [[All Nearest Smaller Values]] as a building block.

Solution:
- compute nearest smaller indices on the left
- compute nearest smaller indices on the right
- iterate over 3 arrays
  - compute width using nearest left smaller index, `i`, and nearest right smaller index, `k`. `w = k - i - 1`
  - height is array value `h = a[j]`
  - `area = w * h`

<p align="center"><img src="https://www.dropbox.com/s/p99kpy3irndca0t/Largest%20Rectangle%20in%20Histogram.jpeg?raw=1" alt="tree"></p>

See for implementation: [coding\-moding/largest\_rectangle\_in\_histogram\.py at master · vug/coding\-moding](https://github.com/vug/coding-moding/blob/master/problems/largest_rectangle_in_histogram.py)

## Ref
- [What thought process would lead us towards using a stack to solve the 'Largest rectangle in a histogram'? \- Quora](https://www.quora.com/What-thought-process-would-lead-us-towards-using-a-stack-to-solve-the-Largest-rectangle-in-a-histogram)
- [Largest Rectangular Area in a Histogram \| Set 2 \- GeeksforGeeks](https://www.geeksforgeeks.org/largest-rectangle-under-histogram/)