# 2019-05-31
- [How To Reverse A Singly Linked List \| The Ultimate Explanation \(Iteratively & Recursively\) \- YouTube](https://www.youtube.com/watch?v=O0By4Zq0OFc&list=WL&index=25&t=0s)
  - Watched this few days ago
- [Mock Google interview \(for Software Engineer job\) \- coding & algorithms tips \- YouTube](https://www.youtube.com/watch?v=IWvbPIYQPFM&list=WL&index=26&t=0s)
  - Interview tips and example problem (flood fill with multiple colors. get color with max area) by Tech Lead. 
- [Coding Interview \| Software Engineer @ Zenefits \- YouTube](https://www.youtube.com/watch?v=zSRXN06fLxs&list=WL&index=27&t=0s)
  - This was "grouping anagrams" problem
- [4 Hacks for Finding the Optimal Answer in Coding Interview QUICKLY\! \- YouTube](https://www.youtube.com/watch?v=pnzZzbQ3ZAY&list=WL&index=28&t=0s)
  - When feel stuck, and will go in silent thinking mode say "Let me think for a minute." so that the interview won't think that we are frozen.
  - Speak observations, approaches, assumptions out loud. So that the interviewer can tell whether we are on the right direction or not. The example problem given in the video was "maximum sum of sub-sequence". Entertain the ideas that "if all positive, then answer is simple: whole array". "negative numbers makes this complicated..."
  - Solve small input examples by hand, discover patterns. Try to come up with edge cases for chosen solution etc. Again think out loud while working on example inputs.
  - Give a brute force solution but don't code, and say "this is not optimal". 
- [Lowest Common Ancestor Between 2 Binary Tree Nodes \(A Recursive Approach\) \- YouTube](https://www.youtube.com/watch?v=py3R23aAPCA&list=WL&index=27&t=0s)
  - TODO: implement this myself
- [Range Sum Querying \- Preventing Repeated Work With Caching \("Range Sum Query" on Leetcode\) \- YouTube](https://www.youtube.com/watch?v=ZMOFmHBVEcg&list=WL&index=26&t=0s)
  - I'll remember that sums of ranges can be computed in O(1) if we prepare the cumulative sum array cache in O(N).
- [Implement An LRU Cache \- The LRU Cache Eviction Policy \("LRU Cache" on LeetCode\) \- YouTube](https://www.youtube.com/watch?v=S6IfqDXWa10&list=WL&index=25&t=4s)
  - I had a walk towards to the Cemetery to the south of Park Slope. It was a nice stroll. I watched some programming videos on the way.
  - TODO: implement this myself
- Problem (medium) [House Robber II \- LeetCode](https://leetcode.com/problems/house-robber-ii/submissions/)
  - The difficulty level is better set here. I cheated. :-( I looked at the hint and there was a hint that reduces this problem to two runs of "House Robber I".
- Problem (easy): [House Robber \- LeetCode](https://leetcode.com/problems/house-robber/submissions/)
  - I don't think that this is easy. :-) I solved it on white board. Did not start coding until I found 
  - Same as [Maximum sum such that no two elements are adjacent \- GeeksforGeeks](https://www.geeksforgeeks.org/maximum-sum-such-that-no-two-elements-are-adjacent/) Sometimes LeetCode has weird names for standard problems.

# 2019-05-30
- [Hamming Distance \- LeetCode](https://leetcode.com/problems/hamming-distance/submissions/)
  - super fast solution. ^_^
  - instead of writing my own "count bits of 1" I used `bin(n).count('1')` trick.
- [Adam Liss's answer to How can I prepare myself to become from beginner to top class Software Engineer in the next five years to get a Software Engineer position at Google or Facebook by studying on my own? \- Quora](https://www.quora.com/How-can-I-prepare-myself-to-become-from-beginner-to-top-class-Software-Engineer-in-the-next-five-years-to-get-a-Software-Engineer-position-at-Google-or-Facebook-by-studying-on-my-own/answer/Adam-Liss)
- Problem (easy): [Fizz Buzz \- LeetCode](https://leetcode.com/problems/fizz-buzz/submissions/)
  - :-) Improved my FizzBuzz game thanks to Tom Scott: [FizzBuzz: One Simple Interview Question \- YouTube](https://www.youtube.com/watch?v=QPZ0pIK_wsc)
- Problem (easy): [Meeting Rooms \- LeetCode](https://leetcode.com/problems/meeting-rooms/submissions/)
  - this is easier to solve after sorting. No cumulative sum is needed. ^_^ 
- Problem (medium): [Meeting Rooms II \- LeetCode](https://leetcode.com/problems/meeting-rooms-ii/submissions/)
  - This problem has the same structure/solution as the problem below. First I got stuck, then I figured 
  - [Cracking the Facebook Coding Interview Problem Walk Through \- YouTube](https://www.youtube.com/watch?v=4UWDyJq8jZg&t=4s) Author of "Cracking the Coding Interview" demonstrates coding interview by solving "year of maximum population" problem.
- [Why Leetcode is a thing, and why you \(probably\) shouldn’t mind it as much as you do : cscareerquestions](https://www.reddit.com/r/cscareerquestions/comments/a2aguz/why_leetcode_is_a_thing_and_why_you_probably/)
- Problem (medium): [Max Stack \- LeetCode](https://leetcode.com/problems/max-stack/solution/)
  - I failed this problem because I tried to use a second stack that just holds the maximum values. But a formerly not "current maximum" value can become a current max value, if we do enough `max_pop()`s. push 2, 1, 3. then maxes becomes [2, 3]. max_pop twice. now, 1 is a max, but it is not in `maxes`.
  - Then I got excited about solving it using `heap`. A heap can bring the next max after a maxpop in O(log N). ^_^ So, we can do `max_pop` and also remove the node that is given by heap from DLL. However, if we do regular pop, how are we going to remove it from the heap?
- Problem (easy): [Find Pivot Index \- LeetCode](https://leetcode.com/problems/find-pivot-index/submissions/)
  - First had a 3-scan simple problem that utilizes a "cumulative sum" computation. But it gave a "wrong answer" when the whole array sums up to 0. It implies that the cumulative sum is 0 at the first index. Which, I don't think that makes sense. :-) But I went with "2 scans" solution that initializes csum to 0.
  - [algorithm \- How to delete in a heap data structure? \- Stack Overflow](https://stackoverflow.com/questions/8705099/how-to-delete-in-a-heap-data-structure)
  - [HashMap vs\. TreeMap vs\. HashTable vs\. LinkedHashMap \- DZone Java](https://dzone.com/articles/hashmap-vs-treemap-vs)
  - TODO: do this using Python lists without caring about time complexity.
  - [Coding Interview \| Software Engineer @ Ebay \- YouTube](https://www.youtube.com/watch?v=FCWQZKmVrVU&t=1s) Above two problems are from this mock interview.
- Problem (medium): [Restore IP Addresses \- LeetCode](https://leetcode.com/problems/restore-ip-addresses/submissions/)
  - Looked scary at first. Went with a brute force solution explanation: do all dot combinations (power set) and check whether the result is a valid IP address. O(N 2^N) complexity ^_^
  - Then, realized I can do a DFS. At most 3 recursive calls per call. Split string into prefix and suffix, also know the sections so far. When suffix is '' and sections so far has 4 items, found a case!
- Problem (medium): [Longest Substring Without Repeating Characters \- LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/solution/)
  - My first approach was wrong, which demoralized me. :-( I thought, when a repeating character appears, empty current substring and start from scratch from the location of the repeated character. However, that was wrong. I should have a left pointer and move it forward as until next character is not in my set.
  - [Coding Interview \| Software Engineer @ Workday \- YouTube](https://www.youtube.com/watch?v=Bbp_W3Jpk9I&t=4s) Above two problems are from this interview.

# 2019-05-29
- Problem (easy): [Valid Parentheses \- LeetCode](https://leetcode.com/problems/valid-parentheses/submissions/)
  - Tried my ability to solve an easy problem when I'm sleepy. Also, an example of immediately finding an efficient solution. ^_^ LeetCode claims that this is a frequent FB question.
- Problem (hard): [Unique Paths III \- LeetCode](https://leetcode.com/problems/unique-paths-iii/solution/)
  - I recognized that this is a backtracking problem. I attacked it with the backtracking knowledge I had from 2 years ago.
  - I started implementing on paper, then switched to "trial-and-error" coding style on LeetCode. Because this is a hard problem and I did not solve a backtracking problem for so long.
  - 1) find starting point. 2) depth first search to ending point. 3) if when arrived num_empty == 0 then num_paths += 1. 
  - TODO: go back to the problem and solve it using recursion instead of an iterative method with a stack. That way, keeping track of a state will be easier in a stack frame.
- Problem (medium): [Unique Paths II \- LeetCode](https://leetcode.com/problems/unique-paths-ii/submissions/)
  - Same problem, but this time there are obstacles in the grid. So, I had to switch to DP. 
- Problem (medium): [Unique Paths \- LeetCode](https://leetcode.com/problems/unique-paths/submissions/)
  - solved it on the subway too! And using a single line of math. O_O
  - First, thought about the problem and figured that it can be solved via Dynamic Programming in O(NM) time and space complexity. Then solved it by hand for small n, m values and saw a Pascal Triangle. And remembering the formula for items in Pascal triangle derived a formula that uses factorial.
- Problem (medium): [Group Anagrams \- LeetCode](https://leetcode.com/problems/group-anagrams/submissions/)
  - I solved this on the subway! I proud of my separation of problem into functions.
  - First solved it using broad brushes: 1) convert words to canonical forms. 2) append words to lists in a dict from canonical form string to lists.
  - Then entertained different canonical form ideas: 1) sorted string O(M log M) 2) letter distribution via `Counter`. But dict is not hashable, and it needs to be converted to tuple of tuples ((k, v), ...) where k is letter and v is its frequency and it has to be sorted by key. Computing Counter is O(M) sorting its values is O(M log M).
  - Can I get better? Yes! use the fact that the input is only letters, and there are only 26 of them. So, use a fixed length list instead of a dict to store the letter distribution, then I've a hashable canonical form that can be built in O(M).
  - Then I wrote `group_anagrams` function which uses `get_canonical_key` function. Laylay...
- Problem (medium): [Rotate Image \- LeetCode](https://leetcode.com/problems/rotate-image/solution/)
  - Because I'm a physicist I went for the derivation of rotation for 90 degrees. Wrote each step of derivation in code, which took long. Then now, compressed individual mathematical steps to get a shorter code with the same functionality and less operations.

# 2019-05-28
- [Inorder Successor in BST \- LeetCode](https://leetcode.com/problems/inorder-successor-in-bst/submissions/)
  - [Coding Interview \| Software Engineer @ Facebook \- YouTube](https://www.youtube.com/watch?v=_WFFruAbDDE)
  - I remembered in-order traversal. Implemented finding a target. Implemented simple non-local state storage to detect successor (in `process():` do `if target and not successor: successor = nd`).
  - My solution is O(N). It is not using the fact that it is a Binary Search Tree.
  - TODO: study [5 lines python recursion solution \- LeetCode Discuss](https://leetcode.com/problems/inorder-successor-in-bst/discuss/72673/5-lines-python-recursion-solution) for a recursive BST solution, and [Java/Python solution, O\(h\) time and O\(1\) space, iterative \- LeetCode Discuss](https://leetcode.com/problems/inorder-successor-in-bst/discuss/72656/JavaPython-solution-O(h)-time-and-O(1)-space-iterative) for iterative BST solution in O(H).
- Registered to Leetcode Premium ^_^ https://leetcode.com/subscription/history/
- System Design. Watch 19 videos (all except designing Instagram): [System Design \- YouTube](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvo6alSjVkgxV-VH6EPyvoX) by Guarav Sen.
  - TODO: watch Instagram design
  - TODO: learn FB names of current open-source or paid cloud system design solutions
- few days of vacation and stuff has passed

# 2019-05-23
- Problem (easy): [Maximum Subarray \- LeetCode](https://leetcode.com/problems/maximum-subarray/submissions/) Kadane algorithm
  - I thought this is a hard problem, because the algorithm is given a name. :-) I took it very seriously I tried to solve myself. 
  - super short python (two scans): [Easy Python Way \- LeetCode Discuss](https://leetcode.com/problems/maximum-subarray/discuss/20396/Easy-Python-Way)
  - starting new section does not involve comparison: [A Python solution \- LeetCode Discuss](https://leetcode.com/problems/maximum-subarray/discuss/20194/A-Python-solution)
  - brute-force is O(N^2). There is divide-and-conquer solution O(N log N): [Maximum Subarray Sum using Divide and Conquer algorithm \- GeeksforGeeks](https://www.geeksforgeeks.org/maximum-subarray-sum-using-divide-and-conquer-algorithm/) Kadane algorithm is O(N)
  - dynamic programming solution: [DP solution & some thoughts \- LeetCode Discuss](https://leetcode.com/problems/maximum-subarray/discuss/20193/DP-solution-and-some-thoughts)
  - TODO: Study divide and conquer solution
  - TODO: Study DP solution

# 2019-05-22
- Problem (easy): [Intersection of Two Arrays II \- LeetCode](https://leetcode.com/problems/intersection-of-two-arrays-ii/)
  - next time remember `Counter.elements()` ^_^
- Problem (easy): [Missing Number \- LeetCode](https://leetcode.com/problems/missing-number/solution/)
  - Excited about the chance of using Gauss' formula, made 2 wrong submissions first. :-)
- Problem (medium): [Split Linked List in Parts \- LeetCode](https://leetcode.com/problems/split-linked-list-in-parts/)
  - High focus, and insisting on seeing the implications of decided approaches helped me to get a accept. ^_^ In my approach I developed additional structures such as a list that holds part sizes and wrote code to use them. However, it is possible to write cleaner, shorter code without constructing those intermediate structure.
- Problem (medium): [Reverse Linked List II \- LeetCode](https://leetcode.com/problems/reverse-linked-list-ii/solution/)
  - I was scared to approach to this problem for the past ~3 days. I was scared of making a mistake in a Linked List problem. :-)
  - First I reminded myself iteratively reversing a linked list.
  - Then I spent time on understanding the solution by solving different cases by hand. I wanted to figure out the correct order of reversals, for non-edge cases
  - Looked like the correct order is: reverse from (m+1) to (n). connect (m) to (n+1). if m!=1 connect (m-1) to (n), otherwise return head.
  - I needed to keep pointers to (m-1), (m), (n) and (n+1) in order to do the last two connections.
  - After figuring this schema out, the coding was not that hard actually. So, I should remember to not attempt coding before figuring things out completely. And it worked after my first try without syntax errors. ^_^
- `nonlocal`
  - I saw examples that if I want to update a variable (assign something) from outer function, I need to use `nonlocal` keyword. However, if I need to update an item of a list (mutate list) from outer function, then I don't need `nonlocal`. Which is confusing to me. Below article explains it. I need to understand it better.
  - [Lists and Nonlocal in Python · On Error Resume Prior](https://kavigupta.org/2018/10/03/Lists-And-Nonlocal/)
- `for - else`
  - Python [for/else](http://book.pythontips.com/en/latest/for_-_else.html#for-else)
  - [if statement \- Why does python use 'else' after for and while loops? \- Stack Overflow](https://stackoverflow.com/questions/9979970/why-does-python-use-else-after-for-and-while-loops)

# 2019-05-21
- Problem (medium): [Sort Characters By Frequency \- LeetCode](https://leetcode.com/problems/sort-characters-by-frequency/submissions/)
  - N log N solution in two lines. ^_^
  - [1 line Python code\. \- LeetCode Discuss](https://leetcode.com/problems/sort-characters-by-frequency/discuss/93410/1-line-Python-code.) has faster one-liner. Sort the histogram dict instead of the string itself.
- Problem (easy): [First Unique Character in a String \- LeetCode](https://leetcode.com/problems/first-unique-character-in-a-string/)
  - Easy, but kinda liked my solution. 
  - Also thought deeply about single-pass solution. A combination of double linked list and a map can both can insert in O(1), read in O(1), remove in O(1) and keep the insertion order, using which we can keep the track of first unique element. 
  - TODO: implement double linked list (remember sentinel stuff)
- Problem (easy): [Convert Sorted Array to Binary Search Tree \- LeetCode](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/)
  - I tried to cheat with a super simple algorithm: from `[-10,-3,0,5,9]` make `-10 -> -3 -> 0 <- 5 <- 9`, I think fits to the description of "balanced tree" given in the problem definition. But it didn't like it. So, I studied the solutions.
  - Also, I struggled with pretty printing a tree. :-( Today, I'm not in the form.
- Problem solution: [Total Occurrences Of K In A Sorted Array \(Facebook Software Engineering Interview Question\) \- YouTube](https://www.youtube.com/watch?v=RlXtTF34nnE)
- [3\.4 Huffman Coding \- Greedy Method \- YouTube](https://www.youtube.com/watch?v=co4_ahEDCho)
  - TODO: implement Huffman coding
- [3\.5 Prims and Kruskals Algorithms \- Greedy Method \- YouTube](https://www.youtube.com/watch?v=4ZlRH0eK-qQ)
  - TODO: implement Kruskals

# 2019-05-20
- Problem (medium): [Add Two Numbers \- LeetCode](https://leetcode.com/problems/add-two-numbers/submissions/)
  - Omg! Yet another single run. ^^ I first approached it by considering "both lists ending at the same time with or w/o carry", "one list ends with or w/o carry" as different ending cases, which resulted in complex code. Then improved coding by implementing a Coalesce and treating all those cases on the same footing under the same loop: `while l1 or l2 or carry` ^^
- Problem (easy): [Excel Sheet Column Number \- LeetCode](https://leetcode.com/problems/excel-sheet-column-number/)
  - Ha! one-liner in single run!
- .
- [3\.2 Job Sequencing with Deadlines \- Greedy Method](https://www.youtube.com/watch?v=zPtI8q9gvX8&t=3s)
  - TODO: implement greedy algorithm
- [3\.3 Optimal Merge Pattern \- Greedy Method](https://www.youtube.com/watch?v=HHIc5JZyenI)
  - TODO: implement optimal merge, study its computational complexity difference compared to heap based method.
- [Regular Expression Dynamic Programming](https://www.youtube.com/watch?v=l3hda49XcDE)
  - This was the same problem as below interviewing.io session. The explanation was super neat! This channel was suggested by the CS student's channel (back to back swe?)
- 3 TODOs
...
- [Search A 2D Sorted Matrix \- Fundamentals of Search Space Reduction \- YouTube](https://www.youtube.com/watch?v=FOa55B9Ikfg&t=663s)
  - Mental model vs. actual data model in memory. Starts with a special case where last item at each row is less then first item in the next row. So, basically this can be thought of as a 1D sorted array instead of a 2D array. Figure out transformations. From `n to (r, c)` (or i,j) `r = n // ncols` and `c = n % nrows` and from `(r, c)` to `n`: `n = r * ncols + c`. TODO: check these relations.
- TODO: Solve the previous problem in C, since Python is not suitable.
  - [Add Two Numbers Without The "\+" Sign \(Bit Shifting Basics\) \- YouTube](https://www.youtube.com/watch?v=qq64FrA2UXQ) This video clarifies the algorithm.
- TODO: Solve [Serialize and Deserialize Binary Tree \- LeetCode](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/description/) after watching [Serialize & Deserialize A Binary Tree \- Crafting Recursive Solutions To Interview Problems \- YouTube](https://www.youtube.com/watch?v=suj1ro8TIVY).
# 2019-05-19
- Problem (easy): [Sum of Two Integers \- LeetCode](https://leetcode.com/problems/sum-of-two-integers/submissions/)
  - Yet another not easy problem. As long as you don't know how to add two numbers using bitwise operations and recursion.
  - According to the explanation here: [A summary: how to use bit manipulation to solve problems easily and efficiently \- LeetCode Discuss](https://leetcode.com/problems/sum-of-two-integers/discuss/84278/A-summary%3A-how-to-use-bit-manipulation-to-solve-problems-easily-and-efficiently) addition is repeating `(a ^ b, (a & b) << 1) until `b` becomes zero. However, because Python integers are not fixed bit and represented awkwardly :-) this standard operation won't apply them and additional MASKs and further operations are needed. I give up on that for now.

- Problem (easy): [Best Time to Buy and Sell Stock \- LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/submissions/)
  - I remember solving this one before: [max profitable buy sell · vug/coding\-moding Wiki](https://github.com/vug/coding-moding/wiki/max-profitable-buy-sell). After solving version II on Leet Code, I looked for this one and solved it on Leet Code too. :-)

- Problem (medium): [Odd Even Linked List \- LeetCode](https://leetcode.com/problems/odd-even-linked-list/submissions/)
  - In this problem, it is easy to express the solution in English, but hard to code.
  - I failed once with having one tail and one curr per (odd, even). Then rephrased it slightly, kept both tails, but have odd/even independent curr and prev. Which was correct but bulky. Sleek code needs only two tails.
  - TODO: code again in the future.

- Problem (medium): [Find K Pairs with Smallest Sums \- LeetCode](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)
  - Very similar to [Kth Smallest Element in a Sorted Matrix \- LeetCode](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/). Instead of sorted matrices, we have sorted arrays from which we look at some of pairs.
  - First I made a wrong turn by underestimating the problem. Attempted a solution with 2 pointer (one for each array) increase the pointer where next value is smaller. Which, of course, does not give the correct answer. Luckily, this time realized it on paper. ^_^
  - Then implemented a similar solution as the other problem with heap merge. However, I was not able to express it with generators. :-( for some reason, the output of following expression on has last `i` value, i.e. it is not looping over `i`: `grid_gens = [((u[i] + v[j], (u[i], v[j])) for j in range(len(v))) for i in range(len(u))]`. This must be related to some weird Python scoping rule related to generators.
  - OK. I used function scoping to wrap the generator to be able to use `heap.merge()` :-).

- Problem (easy): [Roman to Integer \- LeetCode](https://leetcode.com/problems/roman-to-integer/submissions/)
  - I remember spending so much time on solving this problem years ago. Now, I figured that I should go in reverse direction, and change the meaning of `I, X, C` according to whether we saw `(V, X), (L, C), (D, M)` before. And I think I coded it neatly. ^_^

- Problem (easy): [Best Time to Buy and Sell Stock II \- LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)
  - I compared this problem to one-shot buy-and-sell problem. There we have to find max(min_so_far, curr) while looping. Because we don't have a time machine, we have to buy before we sell hence global_max - global_min won't work if gmin is later than gmax. :-)
  - After remembering the deal with that version, I thought, how this version, where as many buy operations can be done as needed to maximize profit. Then figured, I should use every region where stock is increasing.
  - I don't know why this is easy. :-)
  - Oh, looking at solution made me realize why it is easy. Even though the problem is asking to do buy and sell operations at certain times, and can't do both in a single day. If we always add to profit if successive days the stock price is increasing, we'll get the same value that our intended algorithm is asking, which is a one-liner in Python: `sum([c - p for p, c in zip(prices[:-1], prices[1:]) if c > p])` ^_^
  - [How do I get sign of integer in Python? \- Quora](https://www.quora.com/How-do-I-get-sign-of-integer-in-Python) `sign = lambda x: x and (1, -1)[x < 0]`

- Today I went to Park Slope, sat down on a bench and solved 3 problems using only paper and pen and talking to myself :-). Yet another category of a New Yorker talking to themselves.


# 2019-05-18
- Problem (medium): [Search a 2D Matrix II \- LeetCode](https://leetcode.com/problems/search-a-2d-matrix-ii/)
  - I encountered this first in Code Dojo video, in a problem where we are trying to find a pair of items from different sorted arrays, of which sum is equals to a target. Then I realized this problem reduces to "search in 2D sorted grid" of which good explanation is in "Elements of Programming Interviews". This is the first time I coded it myself. Happy to encounter it. ^_^
- Problem (medium): [Kth Smallest Element in a Sorted Matrix \- LeetCode](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)
  - This made me confused because the problem says "matrix" instead of "list of lists". And it made me think that there must be a clever way of searching the grid (by moving to a neighbor at each step) to find the `kth` item in `O(n)`
  - Today, I started to think about this problem in terms of "list of sorted lists". So, it reduced to merging n sorted lists. I did it in 3 ways 1) concatenating lists and sorting the resulting long list, which does not utilize the sorted-ness of of individual lists. O(N^2 log N^2) = O(N^2 log N) 2) use a heap of size k to get the kth smallest item by feeding the heap with each element. Again not using partial sorted-ness. O(N^2 log k). 3) Use a heap of size `n` to merge sorted lists. Pop minimum from heap when its size exceeds n. feed heap with the next item in the list of which element is popped. O(N^2 log N). 4) Then I realized that, using the last procedure, I can stop the moment I found the `k`th element instead of fully sorting the whole matrix into a list! So, it becomes O(k log N) ^_^
  - [python one\-line solution \.\.\. \- LeetCode Discuss](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/discuss/85188/python-one-line-solution-...)
  - TODO: Study paper from 1985 - [Selection in X+Y and Matrices with Sorted Rows and Columns](http://www.cse.yorku.ca/~andy/pubs/X+Y.pdf)
  - [Median of medians \- Wikipedia](https://en.wikipedia.org/wiki/Median_of_medians)
  - [Get the nth item of a generator in Python \- Stack Overflow](https://stackoverflow.com/questions/2300756/get-the-nth-item-of-a-generator-in-python)

- Problem (medium): [Validate Binary Search Tree \- LeetCode](https://leetcode.com/problems/validate-binary-search-tree/)
  - Solved this by remembering that in-order traversal should give a sorted array. Solved it that way. Than studied coding by solving it in a different way. Again, recursive, but this time, each left node should be smaller than its smallest ancestor and each right not should be greater than its largest ancestor. Each recursive call to a node is given a lower and upper bound accordingly.

# 2019-05-17
- Problem (easy): [Valid Anagram \- LeetCode](https://leetcode.com/problems/valid-anagram/submissions/)
  - Solved this for the sake of having solved one problem today. It's just `Counter(s) == Counter(t)` :-)
  - I watched a "regular expression pattern matching" interview problem video. However, neither the candidate nor me was able to find the solution. I'll try again tomorrow.
 - I need to improve my persistence, resilience, not giving up and pushing forward skills about problems. I need to see what results my ideas going to lead faster. Punch harder and more frequently. After seeing that an approach is not fruitful, switch to next one. Brainstorm actual alternatives.

# 2019-05-16
- Problem (easy): [Majority Element \- LeetCode](https://leetcode.com/problems/majority-element/)
  - Easy problem of the day before going to bed.
  - First was on-the-fly solution. Construct histogram while looping over items. When majority count is reached return. Then used `Counter`. I wonder whether Counter method will be faster, because it uses internal, complied `C` functions.

- Problem (medium): [Delete Operation for Two Strings \- LeetCode](https://leetcode.com/problems/delete-operation-for-two-strings/)
  - I was looking for "longest common subsequence" problem in LeetCode, and found this one.
  - I was surprised that removing uncommon elements results in incorrect answer. TODO: See why.
  - [JavaScript interview with a Google engineer \- YouTube](https://www.youtube.com/watch?v=10WnvBk9sZc) Heard the problem on my commute this morning, in this mock interview video. The interviewer is best I seen (according to first 5 minutes)
  - Also I realized that this problem can be reduced to [Uncrossed Lines \- LeetCode](https://leetcode.com/problems/uncrossed-lines/) which I've solved before. It is about connecting same in two arrays, what is the maximum number of lines that can be drawn without intersecting. Same problem!
  - TODO: understand solution.
- [list\.index\(\) function for Python that doesn't throw exception when nothing found \- Stack Overflow](https://stackoverflow.com/questions/8197323/list-index-function-for-python-that-doesnt-throw-exception-when-nothing-found)
  - Looks like `seq.find(item)` which returns `-1` when `item` is not in `seq`, only exists if `seq` is a `str`. `list` only has `index` method, which throws and `Exception` when item does not exist. :-(
  - Python one-liner: `next((ix for ix, x in a if x == item), None)`. 

# 2019-05-15
- Problem (easy): [Delete Node in a Linked List \- LeetCode](https://leetcode.com/problems/delete-node-in-a-linked-list/submissions/)
  - The thing that makes this problem easy and solvable is its assumptions of node to be deleted is not the tail node.
  - First, I thought that I need to know the parent node to solve this, however, neither parent is given, nor this is a double linked list, nor the head of the list is given.
  - Then I realized I can use `val` to solve it!
- Problem (easy): [Move Zeroes \- LeetCode](https://leetcode.com/problems/move-zeroes/)
  - weirdly, I found this harder than I it should be.
  - their first solution involves the trick of overwriting non-zero items, and filling the rest of the array with 0's.
  - However, the best solution given in the site has number of swaps == number of non-zero items. I think my solution needs less swaps. But a bit more complex (or less complex, according to perspective, hehe).
  - have two pointers. One pointing the first zero, second point at the first non-zero after first zero. swap items at those pointer. 
- Problem (medium): [Find the Duplicate Number \- LeetCode](https://leetcode.com/problems/find-the-duplicate-number/solution/)
  - It took me a while but finally my studies on binary search variations gave its fruit.
  - First I thought about using n * (n + 1) / 2 formula and sums of ranges. However, realized counts of ranges are enough and safer.
  - did binary search, not for selecting an item/index in the list, but for choosing a range. Start with full range `[1, n]` and at each step half the range until the range becomes `[k, k]` i.e. `lo` is not less than `hi` anymore. For each range, count numbers in that range. If count of items in the range is larger than the range itself then there is duplication. Otherwise, duplication is at the other half range. Neat!
- Problem (medium): [Shuffle an Array \- LeetCode](https://leetcode.com/problems/shuffle-an-array/)
  - The fact that this question involves randomness and probability makes it an unusual one.
  - Luckily I've studied how to generate all permutations of a list of items. Used that knowledge to shuffle without generating all cases.

# 2019-05-14
- Problem (easy): [Fizz Buzz \- LeetCode](https://leetcode.com/problems/fizz-buzz/submissions/)
  - The infamous Fizz-Buzz. In order to not to get embarrassed due to an incorrect attempt, just went with a 4 case if-elif-elif-else statement. ^_^  
  - Cute Python one-liner here: [Python Golf \- LeetCode Discuss](https://leetcode.com/problems/fizz-buzz/discuss/89928/Python-Golf)
- Problem (medium): [4Sum II \- LeetCode](https://leetcode.com/problems/4sum-ii/submissions/)
  - Saw this great solution first: [Easy 2 lines O\(N^2\) Python \- LeetCode Discuss](https://leetcode.com/problems/4sum-ii/discuss/93917/Easy-2-lines-O(N2)-Python)
  - Started from 2Sum II, solved it using a Counter. Applied the idea to 3Sum II. This generalization enables figuring out 4Sum II, still O(N^2). Maybe can be generalized to an efficient 5Sum II too?
- Problem (medium): [4Sum \- LeetCode](https://leetcode.com/problems/4sum/)
  - I didn't like my solution. Similar to 3 Sum problem, where, while looping over items of the sorted input we also solve a 2 Sum problem, here while double looping over items (one forward one backward) do 2 Sum in-between.
  - However, I wasn't able to figure out how to solve it without keeping the results in a set.
  - TODO: Interesting solutions to study:
    - [TwoSum\+twoSum == fourSum, a simple python solution \- LeetCode Discuss](https://leetcode.com/problems/4sum/discuss/8583/TwoSum%2BtwoSum-fourSum-a-simple-python-solution)
    - [Python 140ms beats 100%, and works for N\-sum \(N>=2\) \- LeetCode Discuss](https://leetcode.com/problems/4sum/discuss/8545/Python-140ms-beats-100-and-works-for-N-sum-(Ngreater2))
    - [Easy to understand python Solution \- LeetCode Discuss](https://leetcode.com/problems/4sum/discuss/128591/Easy-to-understand-python-Solution)
- Problem (medium): [3Sum Closest \- LeetCode](https://leetcode.com/problems/3sum-closest/)
  - To study this problem, I first solved the "2Sum Closest" problem, here: [coding\-moding/two\_sum\_closest\.py at master · vug/coding\-moding](https://github.com/vug/coding-moding/blob/master/problems/two_sum_closest.py).  First sort array O(N log N). Then do a two pointer search O(N).
  - Then I approached the 3Sum problem, a loop over the input list and solve a 2Sum Closest for each item. Sort is O(N log N). Then for each one of N items, do an O(N) two pointer search, which'll be O(N^2).

# 2019-05-13
- Problem (medium): [3Sum \- LeetCode](https://leetcode.com/problems/3sum/)
  - I thought about this problem as N 2Sum problems. Hence O(N^2) solution. I cheated by dealing with a special input (tons of 0s input). Instead I should have dealt with duplication of numbers.
  - I learned "how to deal with duplicates" from [Best Python Solution \(Explained\) \- LeetCode Discuss](https://leetcode.com/problems/3sum/discuss/232712/Best-Python-Solution-(Explained)) and [Python solution with detailed explanation \- LeetCode Discuss](https://leetcode.com/problems/3sum/discuss/7498/Python-solution-with-detailed-explanation).
- Problem (easy): [Two Sum IV \- Input is a BST \- LeetCode](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/)
  - basically did the same as below, i.e. developing the set while traversing. And let the `traverse` helper function to return a bool. `None` node returns `False` and parent returns either `True` for finding a match or `or` of its children.
- Problem (easy): [Two Sum II \- Input array is sorted \- LeetCode](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
  - Variation on below problem. First thought about somehow utilizing binary search. But searching for a `need` for each item in the input list makes the time complexity O(N log N).
  - Solution developed in below problem would work, but that needs O(N) space. However, thanks to input being sorted a "two pointer" solution would give an O(1) space solution.
- Problem (easy): [Two Sum \- LeetCode](https://leetcode.com/problems/two-sum/)
  - weird problem where 2 scans over the input list results in a more cumbersome coding, compared to single scan where we build the hash map and look for the answer at the same time.

# 2019-05-12
- Problem (easy): [Single Number \- LeetCode](https://leetcode.com/problems/single-number)
  - Infamous XOR trick problem. Trick version is definitely not easy, if you ask me.
- Problem (easy): [Maximum Depth of Binary Tree \- LeetCode](https://leetcode.com/problems/maximum-depth-of-binary-tree)
  - TODO: learn exactly what `nonlocal` is, when it is needed. I observed that if I use a list in the main function, I can manipulate its items in the sub-function by reaching them using indices. However, if I've a variable in the main function, I need to declare it as `nonlocal` in the sub-function.
  - Can be solved in two different ways recursively. 1) One is to carry the depth in arguments of traversal function and set the maximum depth by comparing it with current depth. This way max depth will be set when we arrive to the deepest leaf. Process happens when computing argument and carried via argument. Stored in non-local variable. 2) Second option utilizes the ability to return something in traversal function, and use the logic that a parent node's height is taller child node's height + 1.
- Problem (easy): [Reverse Linked List \- LeetCode](https://leetcode.com/problems/reverse-linked-list/)
  - I guess this is pretty standard interview question. I was able to solve the iterative version myself, and needed help for the recursive solution. Accept that the sub-problem will return the head of reversed list. Now, we need that the next of tail node of reverse list to point current head. Remember that current head is still pointing to reversed sub-problem's tail!
- [Kiran Kumar's answer to What are the 20 coding questions that I 'should/must' prepare for an onsite interview with Google? I mean list of coding questions that I should never miss to answer? I have two more weeks to prepare\. \- Quora](https://www.quora.com/What-are-the-20-coding-questions-that-I-should-must-prepare-for-an-onsite-interview-with-Google-I-mean-list-of-coding-questions-that-I-should-never-miss-to-answer-I-have-two-more-weeks-to-prepare/answer/Kiran-Kumar-710)
- Problem (on-site): [coding\-moding/decompress\_string\.py](https://github.com/vug/coding-moding/blob/master/problems/decompress_string.py) "decompress" string, where `n[substring]` interprets as `substring * n`. 
  - first challenge was to realize the recursive nature. The goal is to expand compressed sub-strings and a compressed sub-string can further have compressed sub-strings.
  - Split the main loop into "states". The assumption that input is in correct format leaves us with a cycle: 1) append alphabet characters to result buffer. 2) parse integer 3) get sub-string 4) decompress recursively 5) jump to after then end of substring.
  - then it became a "coding" challenge. How to split the loop logic into sections. Use state machine? `While` under `while`, or `if` under `while`. What exactly happens 
 - TODO: Solve the problem using `if` under `while` technique, solve it iteratively instead of recursively. Example: https://leetcode.com/discuss/interview-experience/124626/Google-onsite-interview-questions/233285
- Problem (medium): [Subsets \- LeetCode](https://leetcode.com/problems/subsets/submissions/)
  - Standard problem. Solved it using `itertools.combinations`, then recursive choices, and iterative version.

# 2019-05-11
- Problem (medium): [Top K Frequent Elements \- LeetCode](https://leetcode.com/problems/top-k-frequent-elements/)
  - I saw this problem first in an interview.io video. There, I didn't get what is going on in the end of the interview. But when I was solving it myself, I remembered that, I don't need to solve the whole histogram by its values, if I am only interested in the top `k` element. Heap is the right data structure for the job.
  - TODO: learn and use `heapq.nlargest()`.
- Problem (medium): [Generate Parentheses \- LeetCode](https://leetcode.com/problems/generate-parentheses/submissions/)
  - There is only one type of parenthesis in this question, hence no chance of messing up by "closing the wrong parenthesis (or unmatched parentheses)". The idea was to build the list of characters from left to right and at each step decide whether to use an open or close one according to how many of them are left in the pocket.
  - Also solved it iteratively using a q.
- Problem (medium): [Product of Array Except Self \- LeetCode](https://leetcode.com/problems/product-of-array-except-self/)
  - Used below image to visualize the solution with multiple linear scans
```
3 3 3 3
2 2 2|2
1 1|1 1
0|0 0 0

3 3 3 3| |3
2 2 2| |2 2
1 1| |1 1 1
0| |0 0 0 0
  ^ ^ ^ ^
```
  - The "O(1) space" solution was weird, because what we return is a list anyway. So, the trick was to use that list in both scans.

# 2019-05-10
- Problem (medium): [Permutations \- LeetCode](https://leetcode.com/problems/permutations/submissions/)
  - Had to look up how to compute permutations without using standard library. :-) The idea is "how to put each item to the first index and continue with permutations of sub-array?"
- Problem (easy): [Reverse String \- LeetCode](https://leetcode.com/problems/reverse-string/submissions/)
  - easiest problem on the site :-)
- Problem (medium): [Pancake Sorting \- LeetCode](https://leetcode.com/problems/pancake-sorting/solution/)
  - Read the problem and solved it on my commute, while transferring from F to 6. :-) Thought about the mechanics of flipping and how it affects the array. After realizing that indices after the flip point are not affected, arrived to the solution.  

# 2019-05-09
- recursion to iteration
  - [Stacks and Recursion Elimination, and Queues](http://www.eecs.qmul.ac.uk/~mmh/DCS128/2006/resources/stacksrec.html)
  - [computer science \- Way to go from recursion to iteration \- Stack Overflow](https://stackoverflow.com/questions/159590/way-to-go-from-recursion-to-iteration)
- Problem (medium): [Binary Tree Inorder Traversal \- LeetCode](https://leetcode.com/problems/binary-tree-inorder-traversal/solution/) Because I knew recursive tree traversal, the problem was very simple. However, it also asks to do it in an iterative manner. And I didn't know how to convert a recursive function that calls itself multiple times and does value processing at a certain point. Used above articles. The trick is to store nodes and values in the stack mixed. (An alternative could be to have a boolean `is_ready` attribute). Stay in a loop while stack is non-empty. Pop an item. And treat it according to whether it is a value or a node. If value, process it. If node, put children and its value in reverse order.
- Problem (medium): [Binary Trees With Factors \- LeetCode](https://leetcode.com/problems/binary-trees-with-factors/submissions/) 
  - I got stuck two days, because I was expecting to find a trick for divisibility. Or thought about, given a set of numbers, building the graph where edges indicate divisibility. Other than that, I was able to draw the binary trees by hand, and solve the problem. Also, initially had some confusion about how to combine the results of subtrees with taller trees. Then I collected enough courage and sat down and solved it on paper by writing a double loop to get the divisors of each item. ^_^
- Use `return` and not `raise` for `StopIteration` in generator function
  - [python \- How yield catches StopIteration exception? \- Stack Overflow](https://stackoverflow.com/questions/16465313/how-yield-catches-stopiteration-exception/16465367)
  - [python \- What is the difference between raise StopIteration and a return statement in generators? \- Stack Overflow](https://stackoverflow.com/questions/14183803/what-is-the-difference-between-raise-stopiteration-and-a-return-statement-in-gen)

# 2019-05-08
- I think it is a good idea to solve easy problems when I don't have time left for the rest of the day. 
- Problem (easy): [Range Sum of BST \- LeetCode](https://leetcode.com/problems/range-sum-of-bst/submissions/) 1 min solution. ^_^ Solved in two different recursive traversal ways. 1) updating a global (`nonlocal`) variable that holds the total whenever a node value satisfies the bounds and `traverse` returns `None`. 2) each node returns the answer for the sub-tree where they are the root.
- Problem (easy): [Jewels and Stones \- LeetCode](https://leetcode.com/problems/jewels-and-stones/submissions/) There are so many O(N^2) solutions in discussions section, just because they are one-liners. I can't think of an O(N) one-liner but found a two-liner.
- Problem (hard): [Jump Game II \- LeetCode](https://leetcode.com/problems/jump-game-ii/submissions/) Asks the minimum number of steps to reach the last index. Omg! My first hard problem. 
  - TODO: do proper, whiteboard coding. 
- Problem (medium): [Jump Game \- LeetCode](https://leetcode.com/problems/jump-game/submissions/) Asks whether the last index is reachable or not. I saw the problem definition in the Youtube video below at work and was able to come up with most efficient O(N) solution on a piece of paper in 5 min! Yay! The idea is that, the problem makes you think that. 
  - TODO: coding exercises: 1) graph solution. DAG nodes are indices, and edges indicate if an index is reachable from another one. Do a BFS and DFS. 2) Dynamic programming. (?) watch the video again and see how this was posed as a DP problem first. :-)
  - [Coding Interview Question: Tower Hopper Problem \- YouTube](https://www.youtube.com/watch?v=kHWy5nEfRIQ&t=3s)
  
# 2019-05-07
- Problem (easy): [Reverse Words in a String III \- LeetCode](https://leetcode.com/problems/reverse-words-in-a-string-iii/) After solving the medium version, I just used library functions for a one-liner answer.
- [enum — Support for enumerations — Python 3\.7\.3 documentation](https://docs.python.org/3/library/enum.html)
- Problem (medium): [Reverse Words in a String \- LeetCode](https://leetcode.com/problems/reverse-words-in-a-string/submissions/) 
  - Solution story: Problem has one-liner solution. But I wanted to imitate in-line solution, even though, if input argument is a string, inline is not possible in Python. The in-place solution depends on the double-reversal trick (i.e. reversing whole, and reversing parts). How to figure that out? After struggling to find a pattern for sub-array reversal indices, start thinking about potential simple operations that can be done on the string. Sorting is useless and expensive here. Remember reversal! Remember text copy-paste topic from Programming Pearls. Second difficulty is coding. It is about looping over the array, detecting words, figuring out word start and end indices, and reverse them. It needs keep track of "going over a word" vs. "going over spaces" states, transition between states, and what to do while transitioning between states and while staying in state. Looping over the sentence is done via a `while` loop. Then the decision is whether to have 2 `while` loops for states in the main `while`, or having two explicit states and moving indices by one at each main while step. I implemented both in leetcode.
  - TODO: repeat the coding on whiteboard some time later.
  - [C\+\+ solution, in place: runtime O\(n\), memory O\(1\) \- LeetCode Discuss](https://leetcode.com/problems/reverse-words-in-a-string/discuss/47840/C%2B%2B-solution-in-place%3A-runtime-O(n)-memory-O(1)) solution that drops/cleans spaces and does reversal at the same time.
  - [Technical interview with a LinkedIn engineer \- YouTube](https://www.youtube.com/watch?v=aotBpjJUqJo), [Recordings of mock interviews with LinkedIn engineers \| free anonymous technical interview practice \| interviewing\.io](https://interviewing.io/recordings/Java-LinkedIn-1/). Watched it on my commute first. Got confused. When arrived back home, solved it myself. TODO: Maybe I can try understanding this code.

# 2019-05-06
- Problem: [Vertical Order Traversal of a Binary Tree \- LeetCode](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/). This was similar to the top-view of a tree problem. but instead of top item at each x-coordinate, it was asking to list each value from small to high for each x-coordinate. Because maximum number of nodes is given, I decided to use a list instead of dictionary. And I used a heap, just for the sake of it, instead of keeping each x-bucket in a regular list and sorted the list while retrieving.
- Problem (interviewing.io) [Technical interview with an AWS engineer \- YouTube](https://www.youtube.com/watch?v=t0OQAD5gjd8&list=WL&index=24&t=2s) TODO: study this.
  - [Recordings of mock interviews with Amazon engineers \| free anonymous technical interview practice \| interviewing\.io](https://interviewing.io/recordings/C++-Amazon-1/)

# 2019-05-05
- Problem: [Snakes and Ladders \- LeetCode](https://leetcode.com/problems/snakes-and-ladders/) Realize brute for solution is a BFS. BFS trick to keep the number of steps is to use a queue in a while loop, however, instead of popping one-bye-one inside the while, pop as many times as the size of the queue using a for loop. (See below) An optimization is to not choose a cell more than once. Use a `set` for that. (Note that, not keep track of visited cells, but chosen cells. You can visit a cell without choosing it first). This will prevent loops. The rest is to code 6 moves: if empty move there, if occupied, move to the other end of ladder/snake. For both cases, detect if it is the final cell.
```python
n = 0
while q: 
    n += 1
    for _ in range(len(q)): 
        x = q.pop()
```
- [Loops - Python Knowledge](https://github.com/vug/coding-moding/wiki/Python-Knowledge#loops) I wrote about various, commonly occuring loops.
- Problem: [Bitwise ORs of Subarrays \- LeetCode](https://leetcode.com/problems/bitwise-ors-of-subarrays/) Brute-force is easy to construct but O(N^3). Memoization of brute-force helps a lot in terms of input length, but still O(N^3) (?). Observe patterns while solving it for inputs of type [1, 2, 4, 8, ...]. See which new unique ORs are introduced when a new item is appended to the input. There a pattern emerges: each item introduces a set of new cases that are solely based on the cased introduced by previous item. So, keep a state with two variables. One set for current item's cases, and a result set for all cases seen so far.

<p align="center"><img src="https://www.dropbox.com/s/ajnnel6espp68fz/Bitwise%20ORs%20of%20Subarrays.jpg?raw=1" alt="tree" width="33%"></p>
- Problem (interview.io): [Technical interview with an Airbnb engineer: Missing item list difference \- YouTube](https://www.youtube.com/watch?v=cdCeU8DJvPM) Problem 1: reverse string (without library functions). Candidate does `r = ''; for c in s: r = c + r`. :-/ first. Problem 2: Given two lists with same items in different order, except `full_list` having one more item, find missing item in `partial_list`. First solves with `list(set(full_list) - set(partial_list))[0]`. Then solves with XOR technique.
  - [Recordings of mock interviews with Airbnb engineers \| free anonymous technical interview practice \| interviewing\.io](https://interviewing.io/recordings/Python-Airbnb-4/)

# 2019-05-04
- [Kiran Kumar's answer to What are the 20 coding questions that I 'should/must' prepare for an onsite interview with Google? I mean list of coding questions that I should never miss to answer? I have two more weeks to prepare\. \- Quora](https://www.quora.com/What-are-the-20-coding-questions-that-I-should-must-prepare-for-an-onsite-interview-with-Google-I-mean-list-of-coding-questions-that-I-should-never-miss-to-answer-I-have-two-more-weeks-to-prepare/answer/Kiran-Kumar-710)
- Problem: [Bag of Tokens \- LeetCode](https://leetcode.com/problems/bag-of-tokens/) First solved using "trying all possible cases via BFS". Then had one realization on how to choose among potential children without computing all "which token to sacrifice to get power". Then had another realization, this time about "which token to use to increase points". Hence realized, basically I don't need to do a BFS search :-) Then the problem turned into looping index mastery, how to go over the array from both sides using two pointers in a while loop. Always think about potential advantages of sorting the input (if, it is an array).

# 2019-05-03
- [c\+\+ \- map<int,int> default values \- Stack Overflow](https://stackoverflow.com/questions/2667355/mapint-int-default-values) Looks like `map<T, int>` in C++ behaves like `defaultdict(int)` in Python.
- [typeid operator \- cppreference\.com](https://en.cppreference.com/w/cpp/language/typeid)
- [What is the C equivalent of Python sets? If there is no equivalent, how can I implement it? \- Quora](https://www.quora.com/What-is-the-C-equivalent-of-Python-sets-If-there-is-no-equivalent-how-can-I-implement-it) `std::set`, `std::unordered_set`.
- Problem: [Bulls and Cows \- LeetCode](https://leetcode.com/problems/bulls-and-cows/)
- [Ashish Kedia's answer to What are the most important data structure and algorithms to prepare for Google Interview? \- Quora](https://www.quora.com/What-are-the-most-important-data-structure-and-algorithms-to-prepare-for-Google-Interview/answer/Ashish-Kedia). Remind: Queues, BST, Heap, BFS, Trie. Learn: min-cut, flow graphs, Segment Trees / Binary Indexed Trees. (AVL, B+ trees).

# 2019-05-02
- TODO: implement BFS solution of below problem.
- Problem: [Satisfiability of Equality Equations \- LeetCode](https://leetcode.com/problems/satisfiability-of-equality-equations/submissions/) Cool topic. My solution: Express equalities on a graph structure which can be queried in O(1) for inequalities. BFS solution: express the graph only in term of edges. check equalities in terms of BFS.

(not from today but from the past)
- MIT - [Puzzle 1: You Will All Conform \- YouTube](https://www.youtube.com/watch?v=14UlXIZzwE4&list=WL&index=70&t=2s)
- https://leetcode.com/problems/loud-and-rich
- https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal
- https://leetcode.com/problems/clumsy-factorial
- https://leetcode.com/problems/spiral-matrix-iii
- https://leetcode.com/problems/reveal-cards-in-increasing-order -> TODO: do on a whiteboard again.
- https://leetcode.com/problems/walking-robot-simulation
- https://leetcode.com/problems/factorial-trailing-zeroes
- https://leetcode.com/problems/binary-gap
- https://leetcode.com/problems/sum-of-even-numbers-after-queries
- https://leetcode.com/problems/find-peak-element
- https://leetcode.com/problems/flipping-an-image
- https://leetcode.com/problems/peak-index-in-a-mountain-array


# 2019-05-01
- Problem: [Former Coding Interview Question: Find longest word in dictionary that is a subsequence of a given string \- Google Tech Dev Guide](https://techdevguide.withgoogle.com/paths/foundational/find-longest-word-in-dictionary-that-subsequence-of-given-string/#!) (not done yet)
  - [Longest Word in Dictionary through Deleting \- LeetCode](https://leetcode.com/problems/longest-word-in-dictionary-through-deleting/submissions/)
- [python \- Can generators be recursive? \- Stack Overflow](https://stackoverflow.com/questions/38254304/can-generators-be-recursive/38254338) Yes they can. Use `yield` for end case, use `yield from` for recursive calls, and explicitly state `else` conditions.
- [PEP 380: Syntax for Delegating to a Subgenerator](https://docs.python.org/3/whatsnew/3.3.html#pep-380-syntax-for-delegating-to-a-subgenerator) a.k.a `yield from`.
- [python \- Get subsets of a set given as a list \- Code Review Stack Exchange](https://codereview.stackexchange.com/questions/147633/get-subsets-of-a-set-given-as-a-list)
- [python \- How can I find all the subsets of a set, with exactly n elements? \- Stack Overflow](https://stackoverflow.com/questions/374626/how-can-i-find-all-the-subsets-of-a-set-with-exactly-n-elements)
- Problem: [Push Dominoes \- LeetCode](https://leetcode.com/problems/push-dominoes/) Feels like you have to evolve a state (an array) according to step rules. Turns out the output is deterministic and the final state of certain ranges only depend on their initial boundaries. Then problem boils down to basic, neat coding. Figure out how to expressing array extremes as boundaries. Update ranges Pythonic way.

# 2019-04-30
- [Community \- Competitive Programming \- Competitive Programming Tutorials \- How To Find a Solution](https://www.topcoder.com/community/competitive-programming/tutorials/how-to-find-a-solution/) - Top Coder
- Problem: [Find And Replace in String \- LeetCode](https://leetcode.com/problems/find-and-replace-in-string/) basic string manipulation. Substring comparison and replacement. N simultaneous operations that are not sorted by index.

# 2019-04-29
- Problem: [Uncrossed Lines \- LeetCode](https://leetcode.com/problems/uncrossed-lines/). Use `functools.lru_cache` for memoization. Scan 2D array using divide-and-conquer by using top-left corner of the sub-grid (bottom-right corner is fixed and is bottom-right of the original rectangle) as the input of the sub-problem. from `(r, c)` either go to `(r+1, c+1)` or `(r, c+1)` and `(r+1,c)`. Keep optimizing while scanning.
- [Gretchen Hall's answer to Why do Google and Facebook test you on binary trees during the interview when such things are rarely used in actual coding? \- Quora](https://www.quora.com/Why-do-Google-and-Facebook-test-you-on-binary-trees-during-the-interview-when-such-things-are-rarely-used-in-actual-coding/answer/Gretchen-Hall-4)

# 2019-04-28
- Problem: [Loud and Rich \- LeetCode](https://leetcode.com/problems/loud-and-rich/) -> all inferences from incomplete pairwise comparison.
- Problem: [Top View of Binary Tree](https://github.com/vug/coding-moding/tree/master/problems/top_view_of_binary_tree)
- Visual Studio Code - [Cpp - Code Formatting](https://code.visualstudio.com/docs/languages/cpp#_code-formatting)
- [Print Nodes in Top View of Binary Tree \- GeeksforGeeks](https://www.geeksforgeeks.org/print-nodes-top-view-binary-tree/)
- [Print nodes in top view of Binary Tree \| Set 2 \- GeeksforGeeks](https://www.geeksforgeeks.org/print-nodes-in-top-view-of-binary-tree-set-2/)
- Problem: [Construct Binary Search Tree from Preorder Traversal \- LeetCode](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/)

# 2019-04-25
- Problem: "dot product"

# 2019-04-24
- [python \- Understanding time\.perf\_counter\(\) and time\.process\_time\(\) \- Stack Overflow](https://stackoverflow.com/questions/25785243/understanding-time-perf-counter-and-time-process-time)
- [calling jupyter notebook outputs error · Issue \#33 · Cadair/jupyter\_environment\_kernels](https://github.com/Cadair/jupyter_environment_kernels/issues/33)

# 2019-04-17

- [Facebook: E5 switch from Product to Infra w/o C\+\+ experience \- Blind](https://www.teamblind.com/article/E5-switch-from-Product-to-Infra-wo-C-experience-4jtvSmfE)

# 2019-04-14

- [Kevin Peterlinz's answer to What is a harsh truth on a career in software engineering? \- Quora](https://www.quora.com/What-is-a-harsh-truth-on-a-career-in-software-engineering/answer/Kevin-Peterlinz) "quick to get employment - but difficult to find long term stable employment"
- [Gayle Laakmann McDowell's answer to I passed Google's interviews and got to the host matching stage, even though I think I did badly on them\. Was I a mistake on their part? \- Quora](https://www.quora.com/I-passed-Googles-interviews-and-got-to-the-host-matching-stage-even-though-I-think-I-did-badly-on-them-Was-I-a-mistake-on-their-part/answer/Gayle-Laakmann-McDowell) "At Google, I referred a lot of people and I got to see how they think they did and how they actually did. No correlation. Not only that, but some of these people would tell me about doing especially well or poorly on a specific interview. Even that had no correlation. People often thought that their best interview was their worse, and vice versa."


# 2019-04-12

- [5 things I learnt from solving 100\+ hackerrank algorithms – CodeKraft](https://abdulapopoola-com.cdn.ampproject.org/v/s/abdulapopoola.com/2018/02/19/5-things-i-learnt-from-solving-100-hackerrank-algorithms/amp/?amp_js_v=0.1#referrer=https%3A%2F%2Fwww.google.com&amp_tf=From%20%251%24s&ampshare=https%3A%2F%2Fabdulapopoola.com%2F2018%2F02%2F19%2F5-things-i-learnt-from-solving-100-hackerrank-algorithms%2F)
- [How do you prepare for software engineering whiteboard interviews in such a way that you can reason about new questions, rather than memorizing solutions? \- Quora](https://www.quora.com/How-do-you-prepare-for-software-engineering-whiteboard-interviews-in-such-a-way-that-you-can-reason-about-new-questions-rather-than-memorizing-solutions/answer/Harsh-Goel)
- [What area of software development should I focus on as a 37\-year old to be a software engineer in 2020 who wants to change his job plus very interested in science? \- Quora](https://www.quora.com/What-area-of-software-development-should-I-focus-on-as-a-37-year-old-to-be-a-software-engineer-in-2020-who-wants-to-change-his-job-plus-very-interested-in-science)

# 2019-04-07

- general
  - [Is it better to spend all my time on data structures and algorithms rather than side projects, in order to crack the Google and Facebook interviews? \- Quora](https://www.quora.com/Is-it-better-to-spend-all-my-time-on-data-structures-and-algorithms-rather-than-side-projects-in-order-to-crack-the-Google-and-Facebook-interviews)
  - [Akib Islam's answer to What algorithms you must know for an undergraduate level programming competition? \- Quora](https://www.quora.com/What-algorithms-you-must-know-for-an-undergraduate-level-programming-competition/answer/Akib-Islam-5)
  - [Programming Interviews \- Quora](https://www.quora.com/topic/Programming-Interviews) "Compared to other companies, Google’s engineers tend to ask more unique questions rather than repeating the same questions. That being said, old questions still get recycled and asked a lot."
  - [Tim Mensch's answer to I took my Data Structures and Algorithms class as a sophomore\. Now two years later I am graduating\. How am I supposed to remember enough to pass a white board interview? \- Quora](https://www.quora.com/I-took-my-Data-Structures-and-Algorithms-class-as-a-sophomore-Now-two-years-later-I-am-graduating-How-am-I-supposed-to-remember-enough-to-pass-a-white-board-interview/answer/Tim-Mensch) "When you relearn algorithms, pay attention this time. Understand all the parts." "The best interviewers won't ask for an exact algorithm, but instead ask you to solve a problem that no standard algorithm can solve, and you'll need to, on the fly, write an algorithm that you've never seen before."
  - [Harsh Goel's answer to Can you be asked the Knuth\-Morris\-Pratt algorithm in a technical interview? \- Quora](https://www.quora.com/Can-you-be-asked-the-Knuth-Morris-Pratt-algorithm-in-a-technical-interview/answer/Harsh-Goel)
    - "KMP is generally considered too advanced for interviews. Knuth-Morris-Pratt (KMP) is a substring search algorithm. So the actual interview question will be: Given a document and some text, write a program to find if the text occurs in the document."
    - "I recommend every candidate know ... the Rabin Karp algorithm."
  - [Brian Bi's answer to How many software engineers at Google are able to write a balanced binary search tree in a Google Docs in the phone screen? \- Quora](https://www.quora.com/How-many-software-engineers-at-Google-are-able-to-write-a-balanced-binary-search-tree-in-a-Google-Docs-in-the-phone-screen/answer/Brian-Bi) "I could not write a perfectly working BBST within 45 minutes without consulting a reference."
  - [Career: Employment gap \- Blind](https://www.teamblind.com/article/Employment-gap-amt8GbNe) "I left Facebook thinking it wouldn’t be that difficult to find a job again but I am starting to think I might not be able to find any decent job anymore. I am not a SWE." :-(
  - [Career: Google and Facebook SDE interview \- Blind](https://www.teamblind.com/article/Google-and-Facebook-SDE-interview-hvRAyMpL) "When I interviewed at FB I've all qs from Facebook premium track."
  - [Career: Facebook recruiter says fb's looking for more senior people \- Blind](https://www.teamblind.com/article/Facebook-recruiter-says-fbs-looking-for-more-senior-people-3DbOkTwF) "Two years ago, they told me that they had too many junior people and it was leading to a lack of quality and discipline with no one to help the junior engineers grow. They wanted to bring in a bunch of senior engineers to fix that."
  - [Career: Facebook system design interview full stack vs backend \- Blind](https://www.teamblind.com/article/Facebook-system-design-interview-full-stack-vs-backend-C0WXy0JM)
  - [Career: Prepare for frontend system design \- Blind](https://www.teamblind.com/article/Prepare-for-frontend-system-design-yLaZ55ay)
  - [Career: Facebook interview \- Blind](https://www.teamblind.com/article/Facebook-interview-YKhvtnoZ) 2 system design round means measuring E6.
  - [Career: Facebook Android engineer onsite \- Blind](https://www.teamblind.com/article/Facebook-Android-engineer-onsite-2iwwWqbP) "Sorted Fb questions by frequency. ... And sort by medium difficulty, because you will be most probably solving 2 problems in an hour.", "For system deign, you need to just refresh your android concepts and try designing facebook products by yourself (at least one everyday till you go to onsite)"
  - [Career: Google and Facebook Interviews \- Blind](https://www.teamblind.com/article/Google-and-Facebook-Interviews-RqjugQxx)
  - [Career: Graph problems \- Blind](https://www.teamblind.com/article/Graph-problems-OzZeSSHm) "Were you asked about Euler paths, max flow, biconnected components, strongly connected components, cliques?" "Yes: Crack the safe, reconstruct itinerary, topological order" "you could solve most of them using standard DFS + backtracking and if you manage to explain it well, it should be enough for a hire vote. Using classic algorithm like heirhoser is a plus but not a must"
- imports
  - [6\. Modules — Python 3\.7\.3 documentation](https://docs.python.org/3/tutorial/modules.html)
  - [Hitchhiker's guide to the Python imports \| There is no magic here](https://alex.dzyoba.com/blog/python-import/)
  - [python import from sibling folder \- Stack Overflow](https://stackoverflow.com/questions/48690887/python-import-from-sibling-folder)
  - [python \- Sibling package imports \- Stack Overflow](https://stackoverflow.com/questions/6323860/sibling-package-imports)
  - [The Definitive Guide to Python import Statements \| Chris Yeh](https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html)
- inits
  - [What's your opinion on what to include in \_\_init\_\_\.py ? : Python](https://www.reddit.com/r/Python/comments/1bbbwk/whats_your_opinion_on_what_to_include_in_init_py/)
  - [python \- What is \_\_init\_\_\.py for? \- Stack Overflow](https://stackoverflow.com/questions/448271/what-is-init-py-for)
  - [How to create a Python Package with \_\_init\_\_\.py \- Timothy Bramlett](https://timothybramlett.com/How_to_create_a_Python_Package_with___init__py.html)
- [string \- Python reverse\-stride slicing \- Stack Overflow](https://stackoverflow.com/questions/5798136/python-reverse-stride-slicing)  

# 2019-04-06
- http://flake8.pycqa.org/en/latest/user/options.html#cmdoption-flake8-max-line-length
- https://github.com/ambv/black#line-length "Black defaults to 88 characters per line, which happens to be 10% over 80. This number was found to produce significantly shorter files than sticking with 80 (the most popular), or even 79 (used by the standard library)"
- [Consider switching line\-length default to 79 chars, per PEP8 · Issue \#498 · ambv/black](https://github.com/ambv/black/issues/498)
- [python \- Why does PEP\-8 specify a maximum line length of 79 characters? \- Stack Overflow](https://stackoverflow.com/questions/88942/why-does-pep-8-specify-a-maximum-line-length-of-79-characters) -> no satisfactory answer

# 2019-04-04

- [bisect — Array bisection algorithm — Python 3\.7\.3 documentation](https://docs.python.org/3.7/library/bisect.html)
- [Type hints cheat sheet \(Python 3\) — Mypy 0\.710\+dev\.1c0226a50b9ad7db0d4c02b187a6625102031bfc\.dirty documentation](https://mypy.readthedocs.io/en/latest/cheat_sheet_py3.html) -> maybe not now
- [typing — Support for type hints — Python 3\.7\.3 documentation](https://docs.python.org/3/library/typing.html)

# 2019-04-01

- [timeit — Measure execution time of small code snippets — Python 3\.7\.3 documentation](https://docs.python.org/3.7/library/timeit.html)
- [How much should I care about leetcode's "your runtime beat x% of submissions"? : cscareerquestions](https://www.reddit.com/r/cscareerquestions/comments/49er0i/how_much_should_i_care_about_leetcodes_your/) "You don't need to worry about it too much. If your solution was accepted in the first place it means that you likely met the asymptotic runtime requirements, which is what matters."
- [python \- Difference in Running Time on Leet Code \- Stack Overflow](https://stackoverflow.com/questions/51131257/difference-in-running-time-on-leet-code) "40ms difference is way too low to take seriously. The python runtime takes about that long to fire up." 


# 2019-03-28

- [markdown \- github README\.md center image \- Stack Overflow](https://stackoverflow.com/questions/12090472/github-readme-md-center-image)
- [How to directly link to or embed Dropbox images on a website or blog post](https://cantonbecker.com/etcetera/2014/how-to-directly-link-or-embed-dropbox-images/)

# 2019-03-24

- [unix \- What do 'real', 'user' and 'sys' mean in the output of time\(1\)? \- Stack Overflow](https://stackoverflow.com/questions/556405/what-do-real-user-and-sys-mean-in-the-output-of-time1)
- [Bash commands like ls and cat not working\. · Issue \#1410 · cmderdev/cmder](https://github.com/cmderdev/cmder/issues/1410)
  - This taught me that there are different CLI options in `Cmder` in Windows. I can start a `cmd`, `bash` or `powershell` tab. Bash tab comes with time ^_^
- [7 Ways to Measure Time Taken to Complete a Batch File or Command Line Execution • Raymond\.CC](https://www.raymond.cc/blog/measure-time-taken-to-complete-a-batch-file-or-command-line-execution/)
  - [Windows equivalent to UNIX "time" command \- Super User](https://superuser.com/questions/228056/windows-equivalent-to-unix-time-command)
  - TimeMem, [Google Code Archive \- Long\-term storage for Google Code Project Hosting\.](https://code.google.com/archive/p/time-windows/), looked good but it didn't play well together with piping inputs and outputs
  - `Measure-Command { .\io.exe }` looked good, but I wasn't able to find the distinction between Wall/CPU times in the output, or in online search.

# 2019-03-23

- `array.array` vs `numpy.array`
  - [Numpy arrays vs Python arrays \- Stack Overflow](https://stackoverflow.com/questions/51290791/numpy-arrays-vs-python-arrays)
  - [python\.array versus numpy\.array \- Stack Overflow](https://stackoverflow.com/questions/111983/python-array-versus-numpy-array)
- [Python memory usage of numpy arrays \- Stack Overflow](https://stackoverflow.com/questions/11784329/python-memory-usage-of-numpy-arrays) `array.nbytes` for numpy arrays
- [Array creation routines — NumPy v1\.13 Manual](https://docs.scipy.org/doc/numpy-1.13.0/reference/routines.array-creation.html)
- [Data type objects \(dtype\) — NumPy v1\.16 Manual](https://docs.scipy.org/doc/numpy/reference/arrays.dtypes.html)
  - [numpy\.dtype\.itemsize — NumPy v1\.16 Manual](https://docs.scipy.org/doc/numpy/reference/generated/numpy.dtype.itemsize.html#numpy.dtype.itemsize) (in bytes)
- bitarray, bitvector in Python
  - [BitVector\-3\.4\.8\.html](https://engineering.purdue.edu/kak/dist/)
  - [bitarray · PyPI](https://pypi.org/project/bitarray/)
  - [Features — bitstring documentation](https://pythonhosted.org/bitstring/)
  - [numpy\.packbits — NumPy v1\.14 Manual](https://docs.scipy.org/doc/numpy-1.14.0/reference/generated/numpy.packbits.html)
    - [python \- numpy boolean array with 1 bit entries \- Stack Overflow](https://stackoverflow.com/questions/5602155/numpy-boolean-array-with-1-bit-entries/44962805#44962805)
- [numpy\.invert — NumPy v1\.16 Manual](https://docs.scipy.org/doc/numpy/reference/generated/numpy.invert.html) `np.bitwise_not()`
- [How do I do a bitwise Not operation in Python? \- Stack Overflow](https://stackoverflow.com/questions/31151107/how-do-i-do-a-bitwise-not-operation-in-python) "For 4 bit logic, you should just subtract from 0b1111"
- [array — Efficient arrays of numeric values — Python 3\.7\.3rc1 documentation](https://docs.python.org/3.7/library/array.html)
- [Returning string from C function \- Stack Overflow](https://stackoverflow.com/questions/25798977/returning-string-from-c-function) 
  - if `char s[length]` is used in a function and returned, then it won't work. O_o. Because that is "allocating your string on the stack". Either,
  - 1) Allocate memory for string variable in caller function. Or,
  - 2) Use malloc for allocation in the called function. But don't forget to `free` it in the caller function after done.
- [Format of printing bits in C \- Stack Overflow](https://stackoverflow.com/questions/31694349/format-of-printing-bits-in-c)
- [Division \(mathematics\) \- Wikipedia](https://en.wikipedia.org/wiki/Division_(mathematics)) "The division with remainder or Euclidean division of two natural numbers provides a quotient, which is the number of times the second one is contained in the first one, and a remainder..."
- [Local, Global and Static variables in C \- OverIQ\.com](https://overiq.com/c-programming-101/local-global-and-static-variables-in-c/)
- [numpy\.sort — NumPy v1\.10 Manual](https://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.sort.html) kind : {‘quicksort’, ‘mergesort’, ‘heapsort’}, optional
- [How to pipe input to python line by line from linux program? \- Stack Overflow](https://stackoverflow.com/questions/17658512/how-to-pipe-input-to-python-line-by-line-from-linux-program)
```
import sys
for line in sys.stdin:
    sys.stdout.write(line)
```
- [python \- How to read user input until EOF? \- Stack Overflow](https://stackoverflow.com/questions/21235855/how-to-read-user-input-until-eof)
```
from sys import stdin
for line in stdin:
  print(line)
```

# 2019-03-22

- [scanf \- C\+\+ Reference](http://www.cplusplus.com/reference/cstdio/scanf/) "On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the end-of-file. ..."
- [Using boolean values in C \- Stack Overflow](https://stackoverflow.com/questions/1921539/using-boolean-values-in-c)
- [Indian Hill C Style and Coding Standards as amended for U of T Zoology UNIX†](http://www.literateprogramming.com/indhill-annot.pdf)
- [C\+\+ programming with Visual Studio Code](https://code.visualstudio.com/docs/languages/cpp)
- [PEP 515: Underscores in Numeric Literals](https://docs.python.org/3.6/whatsnew/3.6.html#whatsnew36-pep515) `123_456_789 == 123456789`
- [Megabyte \- Wikipedia](https://en.wikipedia.org/wiki/Megabyte)
- [Comparator function of qsort\(\) in C \- GeeksforGeeks](https://www.geeksforgeeks.org/comparator-function-of-qsort-in-c/) `void qsort (void* base, size_t num, size_t size, int (*comparator)(const void*,const void*));` from `stdlib.h`.
- [Array initialization \- cppreference\.com](https://en.cppreference.com/w/c/language/array_initialization) Ex: `int a[] = {5, 7, 3};`
- [Use the MSVC toolset from the command line \- Visual Studio \| Microsoft Docs](https://docs.microsoft.com/en-us/cpp/build/building-on-the-command-line?view=vs-2017) `cl` is the command-line compiler of Microsoft
- [Developer Command Prompt for Visual Studio \| Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/framework/tools/developer-command-prompt-for-vs) Search `developer command prompt` in start bar