* Simple problem
* Question "Given an array of numbers find the largest difference between any pair where smaller one has smaller index". `max(a_j - a_i)` where `i < j`.
* O(1) is not possible, no condition on array, we have to see each element at least once.
* O(N^2) is brute-force. Compute difference for all pairs under index constraint. Imagine lower triangle of a matrix.
* `max([a[j] - a[i] for i in range(len(a)) for j in range(len(a)) if i < j])` Omg! I love Python. ^_^

Explanation of one-liner solution:

```python
sorted(
  [
    (
      a[j] - a[i], 
      'a[{i}]={ai}, a[{j}]={aj}'.format(i=i, ai=a[i], j=j, aj=a[j]))
    for i in range(len(a)) for j in range(len(a))
    if i < j
  ]
)
```
* So, an efficient solution must be either O(Nlog(N)) or even O(N)
* How to go from N^2 to Nlog(N)?
  * Sort... Meh. Breaks the order.
  * Divide and Conquer...
    * Find solution for first half `Ans(left)`. 
    * find solution for second half `Ans(right)`. 
    * Merge answer is always `Max(right) - Min(left)` because index order will be preserved. O(N/2)
    * Ans(a) = Max(Ans(left), Ans(right), Max(right) - Min(left))
    * Which gives standard O(Nlog(N))