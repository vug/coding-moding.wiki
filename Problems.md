# Computational Problems

## Problem Categories

According to Stanford University "Computational Complexity" [CS254 course](https://cs.stanford.edu/people/trevisan/cs254-10/lecture02.pdf) following are general categories of computational problems, and last category is mentioned in [Wikipedia - Computational Problem](https://en.wikipedia.org/wiki/Computational_problem) article:

- [decision problems](https://en.wikipedia.org/wiki/Decision_problem): given an input, return true or false.
- search problems: given an input, find an output that satisfies certain properties in relation to x, if it exists.
- [optimization problems](https://en.wikipedia.org/wiki/Optimization_problem): find best solution among all possible solutions to a search problem. They can be continuous (minimizing/maximizing objective/error/energy function) or [combinatorial](https://en.wikipedia.org/wiki/Combinatorial_optimization) ().
- [counting problems](https://en.wikipedia.org/wiki/Counting_problem_(complexity)): number of solutions given a search problem.
- [function problems](https://en.wikipedia.org/wiki/Function_problem): a decision problem where the output is more complex.

Decision problem example: "Is N prime?"

According to Wikipedia, factorization is a search problem. 

> A search problem is represented as a relation consisting of all the instance-solution pairs, called a *search relation*. For example, factoring can be represented as the relation
> `R = {(4, 2), (6, 2), (6, 3), (8, 2), (9, 3), (10, 2), (10, 5)...}`
which consist of all pairs of numbers `(n, p)`, where `p` is a nontrivial prime factor of `n`.

## Building Block Problems

- [[All Nearest Smaller Values]]
- WIP [[Cartesian Product]] - Implement `cartesian_product(*arrays)`. Building block for: "All permutations of combinations with repetition of length N"
- WIP [[Range Minimum Query]] - minimum of sub-array (move to algorithms (?))

## Problem Bank

- WIP [[Trapping Rain Water]] - array pre-processing
- [Top View of Binary Tree](https://github.com/vug/coding-moding/tree/master/problems/top_view_of_binary_tree)
- [[Find a Peak]] - Binary search variant. 1D and 2D versions. MIT 6.006 first lecture.
- [[Largest Rectangle in Skyline (or Histogram)]]
- [[Most Profitable Buy-Sell a.k.a max(a_i - a_j) given i > j | max-profitable-buy-sell]]
- [[Pair of which sum is closes to target a.k.a. (a_i, b_j) where a_i + b_j closest to x | pair-sum-closest-to-target]]
- [[Programming Pearls - Chapter 2]] - Binary search, moving text in an editor, hash sets
- [[Programming Pearls - Chapter 1]] - Bitmap data structure, sorting so many numbers
- .
- Hard problems: traveling salesmen, knapsack. 

## My Problems
Problems with which I came up while doing my studies.

- comparasions
 - Easy variance: Given a set of comparable items make a DAG where edges represent greater -> just sort. There is an edge if index of `x` is greater than index of `y`.
 - Given a set of items without any means of computing comparison, we are told some a partial list of pair comparisons. Build the above DAG for derivable comparisons. Example, given `[A>B, B>C]` also deduce `B>C`. It'll result in disconnected graphs in general. Each of which can be a sorted list. `[[A, B, C], [G, H], [I]]` etc.
- [[All permutations of combinations with repetition of length N]]. (solution: cartesian product of `a` with itself `n` times)
- Do some pre-processing to compute minimum/maximum of sub-arrays faster. -> This turned out to be the [[Range Minimum Query]] problem!
  - variation: median?
- how many different ways can the items of an array of length `N` be ranked? 1 for N=1 [1]. 3 for N=2. [1, 1], [1, 2], [2, 1]. 13 for N=3 etc.

