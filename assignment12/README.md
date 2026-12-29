# LAB 13 - Map Reduce

Note: My VM was crashing when the dataset had 2808 files, so I reduced it to 1404 files to be able to run the tests.

## Paralell test with 4 threads:
=== Performance Summary ===
Wall time: 9.79 seconds (0.16 minutes)
Words processed: 94337595
Processing rate: 9636436 words/second
Unique words found: 676594
![4 processes](parallel-4.png)

## Parallel test with 2 threads:
=== Performance Summary ===
Wall time: 21.54 seconds (0.36 minutes)
Words processed: 94337595
Processing rate: 4379219 words/second
Unique words found: 676594
![2 processes](parallel-2.png)

## Parallel test with 1 thread:
=== Performance Summary ===
Wall time: 29.43 seconds (0.49 minutes)
Words processed: 94337595
Processing rate: 3205721 words/second
Unique words found: 676594
![1 process](parallel-1.png)

## Sequential:
=== Performance Summary ===
Wall time: 25.00 seconds (0.42 minutes)
Words processed: 94337595
Processing rate: 3773504 words/second
Unique words found: 676594
![Sequential](sequential.png)

## How parallel differs from sequential
The sequential program reads all files one by one and counts words in one hash table.

In the parallel program:
1. Process 0 lists the files and broadcasts the names.
2. Each process takes an equal number of files and counts them in its own hash table.
3. The word totals are added up.
4. Process 0 collects all word lists.
5. Process 0 alone merges and sorts them.

Only the counting in step 2 is split between processes. The merging and sorting are sequential, which limits the speedup. Files are split by number and not by size, so some processes may finish later than others.

## Comparison
With 1 process the parallel version is slower than the sequential one, because it
does the extra work of packing, gathering and merging with nothing split.
With 4 processes it is 2.55 times faster, not 4 times.

## Will execution times be different if we used sorting for shuffling phase insetad of hash table
The hash table version stores each unique word once and increases a counter, so a lookup takes about constant time on average.
The sorting version stores every occurrence of every word, then sorts them so equal words are next to each other, which takes O(n log n). It therefore needs more memory and more work. Sorting is not required for MapReduce, 
only grouping is.
