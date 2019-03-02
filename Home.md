# Problems

- [[Most Profitable Buy-Sell a.k.a max(a_i - a_j) given i > j | max-profitable-buy-sell]]
- [[Pair of which sum is closes to target a.k.a. (a_i, b_j) where a_i + b_j closest to x | pair-sum-closest-to-target]]

# Python Tricks

## Arithmetic, Numbers

- **Binary representation**: `bin(an_int)`  returns `'0b101'`
- **Floor division**: Can use `7 // 3` instead of `int(7 / 3)` to ignore digits after decimal point.

## Arrays

- **Reverse (in-place)**: `a.reverse()`
- **Reverse (shallow copy)**: `a[::-1]`
- **Sort (in-place)**: `a.sort(reverse=a_bool)` 
  - if array items do not have suitable comparison methods (e.g. `__lt__()`) defined, a temporary comparison methodology can be introduced via `a.sort(key=lambda x: func(x))` where `func()` is expected to return something that has natural, defined ordering.
- **Sort (shallow copy)**: `sorted(a, reverse=a_bool)`
- **Swap**: `a[i], a[j] = a[j], a[i]` does in-place swapping. (`a[i]` can be another array too)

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

## Memoization

Can be implemented using decorators, which are functions that take and return functions, and while doing that they can introduce closure.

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

## Sets

- **Set difference**: `s.difference(t)`
- **Get an element**: Sets do not support getting elements via indices. To get the element of a set of one item use `s.pop()`

## Strings

- **Slices on strings** return strings, not lists. Hence `s[::-1]` returns reversed string. `''.join(list(reversed(s)))` is not needed.



# Resources

## Books, Courses
Problems, Programming
- [Elements of Programming Interviews in Python: The Insiders' Guide: Adnan Aziz, Tsung\-Hsien Lee, Amit Prakash: 9781537713946: Amazon\.com: Books](https://www.amazon.com/Elements-Programming-Interviews-Python-Insiders/dp/1537713949/)
  - https://elementsofprogramminginterviews.com
  - [adnanaziz/EPIJudge: EPI Judge \- Preview Release](https://github.com/adnanaziz/EPIJudge) (problems and solutions)
- [Programming Pearls \(2nd Edition\): Jon Bentley: 0785342657883: Amazon\.com: Books](https://www.amazon.com/Programming-Pearls-2nd-Jon-Bentley/dp/0201657880)
- Classic: "Cracking the Coding Interview"
- [50\+ Data Structure and Algorithms Interview Questions for Programmers](https://hackernoon.com/50-data-structure-and-algorithms-interview-questions-for-programmers-b4b1ac61f5b0)

Computer Science
- Book - [Structure and Interpretation of Computer Programs, MIT](https://mitpress.mit.edu/sites/default/files/sicp/full-text/book/book.html) (Schema)
  - MIT OpenCourseWare 2005 - [Structure and Interpretation of Computer Programs \| Electrical Engineering and Computer Science \| MIT OpenCourseWare](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-001-structure-and-interpretation-of-computer-programs-spring-2005/)
  - [CS61A: The Structure and Interpretation of Computer Programs, Berkeley](http://inst.eecs.berkeley.edu/~cs61a/archives.html) (Python)
  - https://composingprograms.com/ (Python) "In the tradition of SICP, this text focuses on methods for abstraction, programming paradigms, and techniques for managing the complexity of large programs."
- [Algorithms by Jeff Erickson](http://jeffe.cs.illinois.edu/teaching/algorithms/)
- [Algorithms: Sanjoy Dasgupta Algorithms, Christos H\. Papadimitriou Algorithms, Umesh Vazirani Algorithms: 9780073523408: Amazon\.com: Books](https://www.amazon.com/Algorithms-Sanjoy-Dasgupta/dp/0073523402)
  - http://algorithmics.lsi.upc.edu/docs/Dasgupta-Papadimitriou-Vazirani.pdf
- "Introduction to Algorithms" by Thomas H. Corman
- "Algorithms" by Robert Sedgewick
- "The Algorithm Design Manual" by Steve S. Skiena
- [Donald Knuth - The Art of Computer Programming, Volumes 1\-4A Boxed Set: 8580001170602: Computer Science Books @ Amazon\.com](https://www.amazon.com/Computer-Programming-Volumes-1-4A-Boxed/dp/0321751043) :-)

## Videos

- [Gaurav Sen \- YouTube](https://www.youtube.com/channel/UCRPMAqdtSgd0Ipeef7iFsKw)
  - [System Design \- YouTube](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvo6alSjVkgxV-VH6EPyvoX)
- [CS Dojo \- YouTube](https://www.youtube.com/channel/UCxX9wt5FWQUAAz4UrysqK9A)
  - [Coding Interview Questions and Answers \- YouTube](https://www.youtube.com/playlist?list=PLBZBJbE_rGRVnpitdvpdY9952IsKMDuev)
- [Tech Lead - YouTube](https://youtu.be/2JXhdlAJGe4)
- [Computerphile \- YouTube](https://www.youtube.com/user/Computerphile/featured) (general computer science)
- [Mastering the Software Engineering Interview \| Coursera](https://www.coursera.org/learn/cs-tech-interview) UC San Diego
- Paid
  - [Intro To Dynamic Programming \- Coding Interview Preparation \| Udemy](https://www.udemy.com/dynamic-programming/)
  - [Python for Data Structures, Algorithms, and Interviews! | Udemy](https://www.udemy.com/python-for-data-structures-algorithms-and-interviews/)
  - [11 Essential Coding Interview Questions \+ Coding Exercises\! \| Udemy](https://www.udemy.com/11-essential-coding-interview-questions/)

## Problem Repositories

* https://www.firecode.io/
* https://leetcode.com/
  * https://leetcode.com/problemset/all/?search=facebook
* https://www.algoexpert.io/techlead
* https://www.dailycodingproblem.com/?ref=csdojo
* https://www.hackerrank.com/
