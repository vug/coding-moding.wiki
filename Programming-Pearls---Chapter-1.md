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

... Use bitmap / bit vector representation ...

## My experience

The types of systems I know from work are 
1) Presto: put everything into memory, do "distributed computing"
2) Hive/Spark: use mappers and reduces on multipler machines/processes