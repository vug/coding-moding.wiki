# Binary Search

## Newton's Method

- from computational physics. This is continuous. try different `x` values, at each iteration compute `f(x)`. Goal is to compute roots of `f(x)` i.e find `x*` where `f(x*) == 0`.

((visualization here))

- Search without any assumptions is O(n) operation, i.e. each element has to be touched. 
- To make it faster, we need to have some known structure about the search space.
- For binary search the special feature of search space is that the number are monotonously increasing (or decreasing)
- Binary search is discrete version of newton's method with a monotonous function. 
- When the domain of x is continuous the goal is to get as close as possible to 0. there is no expectation of finding exact `x*`.
- However, binary search is a discrete problem, where x can be thought as the index of an array. then there is a chance of hitting exact sought value.
- Discrete problems are harder, because we don't have assumptions of continuity, and don't have concepts such as derivative.

## Binary Search Algorithm

4 Cases that can be encountered at a binary search
<p align="center"><img src="https://www.dropbox.com/s/zo9bgv0v68fseg7/Binary%20Search%20-%2001%20-%20cases.jpeg?raw=1" alt="tree"></p>

Proper handling of indices, how to setting up next `low` and `high` values, is very important. To understand how binary search behaves went it is close to the terminating case, let's study short inputs `N = 4`.
<p align="center"><img src="https://www.dropbox.com/s/rinkfal3511l6s9/Binary%20Search%20-%2002%20-%20short%20input.jpeg?raw=1" alt="tree"></p>

When mid point is calculated as `mid = (low + high) // 2` then it either hits actual mid-point (when `N` is odd) with equal lower and higher portions, or lower portions has one less item (when `N` is even). In order to get the symmetric case, where higher portion has one less item when `N` is even, compute `mid = (low + high) // 2 + 1`. Basically they correspond to `math.floor(mean(low, high))` and `math.ceil(mean(low, high))`.

<p align="center"><img src="https://www.dropbox.com/s/k1zrjp386ym3lsk/Binary%20Search%20-%2003%20-%20symmetry.jpeg?raw=1" alt="tree"></p>

# Generalizations

- 2D plane that is increasing monotonously in a direction (?) -> it'll be degenerate (multiple values of x will correspond to y)
- trienary search -> split the region into 3, have two "mid" points. 
  - n-ary search
- Randomized binary search: choose mid-point randomly

# Other “Binary” Approaches

Approaches where at each step we got rid off half of the search space, but it is not necessarily a search of an item in a sorted sequence.

- Finding errorounes line. Run from start to line-n where n is mid point initially. Then jump it up or down according whether the output is garbage or not. `eval_lines(mi)`, until it returns garbage for `mi` and valid output for `mi - 1`.
- finding missing integer in an non-sorted array (question A)
- root finding of one variable equation (bisection)
- Search in binary tree

# References
- [reading programming pearls](http://kejia.github.io/blog/2015/06/18/reading-programming-pearls/)
- [\[Programming Pearls\] Column 2 – Find Missing Number \| Overskill\.\.\.](https://liar.pangwa.com/2013/11/15/programming-pearls-problem-a-find-missing-number/)
- [\[Programming Pearls\] Column 2 – Binary Search \| Overskill\.\.\.](https://liar.pangwa.com/2013/11/15/programming-pearls-column-2-binary-search/)
- [algorithm \- Finding the missing number \- from Programming Pearls 2nd Edition \- Stack Overflow](https://stackoverflow.com/questions/14067687/finding-the-missing-number-from-programming-pearls-2nd-edition)
- [ppearls/part\-1/column\-2 at master · alxn/ppearls](https://github.com/alxn/ppearls/tree/master/part-1/column-2)