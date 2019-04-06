- See [[Programming Pearls - Chapter 2]] for an how to think about it, and a derivation.

- [algorithms/binary_search.py](https://github.com/vug/coding-moding/blob/master/algorithms/binary_search.py) has implementations of variations such as:

- **"standard"**: find the index of item to find in an array if exists, else return `None`.
  - recursive implementation: easier to conceptualize
  - iterative implementation: because of its `O(log(N))` complexity a stack overflow is not expected in recursive approach, however, it is always a good exercise to implement the iterative implementation of a recursive algorithm.
- **"get closest"**: return the index of the item if it is in the array. If not, return the closest item and its index.
  - -> This can be used in "finding pairs of which sum is closest to the target" problem.
- **"function call""*: generalization of item and closest item search procedures from arrays of which elements can be accessed using indices to general functions which return an output given an input, whether they be numbers, strings or any other data type.
  - -> This can be used in finding roots of a function that are in given array.