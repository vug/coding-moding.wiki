# Precise Problem Statement

Input: A file containing at most `n` positive integers, each less than `n`, where `n = 10^7`.
(U: Both constraints, the amount of numbers, and the upper limit of number values, are 10M.)
It is a fatal error if any integer occurs twice in teh input. 
No other data is associated with the integer.

Output: A sorted list in increasing order of the input integers.

Constraints: At most (roughly) a megabyte of storage is available in main memory;
ample disk storage is available.
The run time can be at most several minutes;
a run time of ten seconds need to be decreased.

# Problem analysis

## Solving w/o memory (one-pass, use-disk)

Accessing disk is much slower than memory (which is much slower than cache access).
However, disk is more abundant and it is the brute force solution of this problem.
The book mentions "disk-based merge sort".
I should implement one.

## Utilizing finite memory (multi-pass, in-memory)

Usually, I assume no memory limits when I approach programming questions.
This one is important due to its memory constraints.

How much can we store in a megabyte?

Side track: 
What is a megabyte? [Megabyte - Wikipedia](https://en.wikipedia.org/wiki/Megabyte)
It is not 1024 * 1024 bytes!
Be consistent with SI units meaning of mega prefix, which is 10^6.
Hence 1 Megabyte = 10^6 bytes.
In IEC standard, 1024^2 is a mebibyte.

10^7 is 10 million. `Log2(10^7) ~= 23.3`. These numbers are 24-bit.

If we use standard 32-bit integers to respresent our numbers, then we spend 4 bytes per number.
1,000,000 / 4 = 250,000 = 250K numbers fit into memory.
We can load 250K numbers into memory, sort them, and write/append results into output file.
There is a trick in which numbers to load to the memory.

First idea that comes to mind, reading the first 250K numbers and sorting them in-memory, won't work.
Because, very likely that next chunk will include numbers in the range of previous chunks,
and some "merging" of sorted chunks will be needed.
This still counts as disk-based merge sort, in the sense that we store temporary sorted chunks on disk.

The trick involves having multiple passes over the whole set of numbers, and each time reading a different range.
At pass-k read only numbers in `[k*250K, (k+1)*250K)`, k=0,1,2,...,39.
How can we be sure that the number in pass-k won't overflow our memory?
Because, according to the constraints, the numbers are unique.
So, in a range that covers 250K numbers, we can at most have 250K numbers. ^_^

## Efficient solution (one-pass, in-memory)

When we are interested in sorting a set of items, where each of them appears at most once (or some finite amount of times) bit-vectors (bit-arrays, bit-maps) give ultimate compression.

Say we are going to sort integers in [0, 4], say {3, 1, 0}.
Instead of loading all of them into memory. And sorting them in-memory.
We can use only 5-bit of memory to store whether any number in the range is in the set or not.
bit-vector 01011 stores this information. 

Luckily, after storing the existence information in the bit-vector, it is naturally sorted.
Looping over the bits from right to left, and checking whether the bit is 1, gives are the sorted list of numbers.

Implementation of a bit-vector data structure in a language involves sub-byte level bit manipulation.
It should have the ability of setting n-th bit to 0 or 1 and reading the value of n-th bit.
Programming Perls calls these methods `clr`, `set` and `test`. 
- setting to 0 (`clr`) is done by bit-wise "and" n-th bit with 0
- setting to 1 (`set`) is done by bit-wise "or" n-th bit with 1
- getting the value (`test`) is done by bit-wise "and" of n-th bit with 1

In programming languages, the quantum of memory is usually a byte, which is 8-bits.
The space taken by other primitives are integer multiples of a byte. 
Say a `char` is 1 byte, an `int` is 2 or 4 bytes etc.
So, we only can have an array of primitives, say 2-bit integers.
We need to manipulate that array to have access to bit-level.

Say want to set bit 20 to 1, using a 2 int array (`int a[2]` in C, `array.array('i', [0, 0])` in Python (actually `i` is 4-bytes in Python)), which is 4 bytes.
- each int is a square bracket, and made of 2 bytes.
- `[0000_0000|0000_0000][0000_0000|0000_0000]`
- first figure out int_no from bit_no.
- `20 // 16 -> 1`. `int_ix = bit_array_ix // bits_per_word`
  - so we are going to manipulate `a[1]`.
- `20 % 16 -> 4`. `bit_unit_ix = bit_array_ix % bits_per_word`.
  - We want to set 5th bit (indices start from 0) in the unit to 1
- `1 << bit_unit_ix -> [0000_0000|0001_0000]`
- `a[int_ix] |= 1 << bit_unit_ix`
- `[0000_0000|0001_0000][0000_0000|0000_0000]`
- Similarly, setting 0 can be done via an AND with `[1111_1111|1110_111]`
- And getting the value is just ANDing `a[int_ix]` with `1 << bit_unit_ix` and checking whether the result is 0 or not
- See `column_01` folder for C and Python implementations.

## Study solutions

I implemented solution to this problem using both library sort functions and manually crafted bit-vector sorting technique, both in C and Python.

sorting 10M numbers took
- in Python via bit-vector: ~20 sec
- in Python via list.sort(): ~18 sec :-)
- in C via bit-vector: ~5 sec
- in C via qsort: ~7 sec

Looks like in Python most of the time is spent in the IO operations. When I used `time` a typical result was

```
real    0m19.737s
user    0m0.015s
sys     0m0.046s
```

(Note to self: Hmm... But I don't trust this time measurement for now. I should do a fibonacci computation or something, without IO to see whether user/sys values ever increase.)

The bit-level operations are too much for a high-level language such as Python, hence regular sort is faster than bit-vector sort. (Note to self: I should measure durations for multiple input sizes to see their trends. I'd expect `list.sort()` solution to be O(N Log(N)) and bit-vector solution to be O(N). Maybe with bigger input sizes bit-vector solution will win.

Because is a lower level language, bit manipulations feel more natural and bit-vector solution had a clear advantage. Though the gain was 20% for 10M input.

## My experience

The types of systems I know from work are 
1) Presto: put everything into memory, do "distributed computing"
2) Hive/Spark: use mappers and reduces on multipler machines/processes