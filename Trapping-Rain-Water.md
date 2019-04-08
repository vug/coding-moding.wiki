Imagine simpler problems. Simple problem: additional assumptions on problem input to work on special, with which it is easier to deal, search/problem/combinatorial landscape.

- Only increasing, and only decreasing cases can't hold water
- Only one hill: can't hold water
- Only one valley: at each index, the water level goes as high as the minimum of highest hill before and highest hill after. In other words, the number of water blocks is `min(max(a[:ix]), max(a[ix+1:])) - a[ix]`

2 iterations to cache state: 
- tallest before. instead of computing `max(a[:ix])` for each given `ix` separately, iterating over ix in increasing direction, and keep the state of `max_height_before` by just comparing current `max_height` with `a[ix]`.
- tallest after. this time iterate in decreasing direction. `max_height_after`

One iteration to compute the minimum of two max heights, and compute its difference from `a[ix]`.

# Ref

- Yaşar Safkan - [Yağmur suyu yakalama \- Tahtada Çözüm \- YouTube](https://www.youtube.com/watch?v=B0KhfA5Oxdw&t=2s)
- [Trapping Rain Water \- GeeksforGeeks](https://www.geeksforgeeks.org/trapping-rain-water/)