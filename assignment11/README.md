# ASSIGNMENT 11 - File Operations for Parallel World

## RESULTS
### Example_01:
=== VERSION 1: SERIAL I/O ===
Processes: 4

Total records: 15000000
Records per process: 3750000

TIMING RESULTS:
  Read time:    32.6161 seconds
  Compute time: 0.1012 seconds
  Write time:   2.0577 seconds
  Total time:   43.0898 seconds

PERFORMANCE:
  Data written: 343.32 MB
  Write bandwidth: 166.85 MB/s

### Example_02:
=== VERSION 2: MPI-IO INDEPENDENT ===
Processes: 4

Total records: 15000000
Records per process: 3750000

TIMING RESULTS:
  Read time:    7.8474 seconds
  Compute time: 0.0435 seconds
  Write time:   19.5364 seconds
  Total time:   29.5519 seconds

PERFORMANCE:
  Data written: 343.32 MB
  Write bandwidth: 17.57 MB/s

### Example_03:
=== VERSION 3: MPI-IO COLLECTIVE + HINTS ===
Processes: 4
Total records: 15000000
Records per process: 3750000
Hints applied: collective_buffering=true, aggregators=4

TIMING RESULTS:
  Read time:      7.4315 seconds
  Compute time:   0.0228 seconds
  Write time:     217.3060 seconds (max)
                  216.5735 seconds (min)
                  216.8906 seconds (avg)
  Write variance: 0.7325 seconds
  Total time:     235.9862 seconds

PERFORMANCE:
  Data written: 343.32 MB
  Write bandwidth: 1.58 MB/s

### Example_04:
=== VERSION 4: MPI-IO WITH DATATYPES (HALO CELLS) ===
Processes: 4

Grid configuration:
  Local grid per process: 20x20
  Halo width: 2
  Memory per process: 24x24 (with halos)
  Global grid: 20x80
  Process layout: 1x4

Initialized grid with halos
  Sample process 0 corner (with halos):
     -999.0  -999.0  -999.0  -999.0  -999.0 
     -999.0  -999.0  -999.0  -999.0  -999.0 
     -999.0  -999.0     0.0     1.0     2.0 
     -999.0  -999.0   100.0   101.0   102.0 
     -999.0  -999.0   200.0   201.0   202.0 

TIMING RESULTS:
  Initialization: 0.0000 seconds
  Write time:     0.0031 seconds
  Bandwidth:      3.96 MB/s

MEMORY EFFICIENCY:
  Memory per process: 0.00 MB (includes halos)
  Data written: 0.01 MB (halos stripped)
  Memory overhead: 44.0% (halo cells)

KEY FEATURES:
  + MPI_Type_create_subarray defines data layout
  + Memspace: describes data in memory (with halos)
  + Filespace: describes data in file (without halos)
  + Automatic extraction of real data
  + No manual copying needed
  + Typical pattern in scientific computing

Verifying output file...
  First row of file (should have NO halo values):
    0.0 1.0 2.0 3.0 4.0 5.0 6.0 7.0 8.0 9.0

## Elaborate on what are the main differences between executions.
The main differences between example 1 and 2 is that example 1 does everything serially. It means that when rank 0 is reading, all other processes are waiting. 
When its finished reading, rank 0 needs to hold all processes' data which can be a large amount. And after everything, all processes give results to rank 0
which then writes all of that to a file which is very very slow. Example 2 handles this in parallel, where each process reads their own portion of the csv file.
After that the header is written while other processes wait and then each process writes into their part. Example 3 differs only in the writing part where 
each process waits for others and they agree where each one should write, before opening the file.

## Explain what is the difference between execution times.
Example 1 and 2 differ in read and write times. Example 1 is slow at reading but fast at writing while example 2 is fast at reading but slow at writing. 
I can not elaborate on example 3 since my vm freezes and I do not know why and that makes that tests results questionable.

## Explain why is there drastic difference between Example_01 and Example_02/Example_03
Again I cant elaborate on example 3 since im not sure how worthy are the test reults, but difference in example 1 and 2 comes to paralel reading which speed up the 
reading but example 2 gets slow on write since they have to agree first where each one writes. Also in example 2 the data might have went to disk if the RAM 
was full which would explain the slow write.

## Since we haven’t defined all checkpoints for Example_03, you need to do a little bit of an investigation and provide what Example_03 brings to 
## the table in terms of improvements (focus on hints)
I think the biggest improvement is that they deliver the data that needs to be written in bigger batches and not independently.

## You need to compare Example_03 and Example_02 results and if Example_02 is better than Example_03, explain why that happens and when Example_03 will fit better
## than Example_02.
Example 3 was slower so example 2 suits more when there are few, large, contiguous blocks (our case) to write and example 3 suits when there is many small or
scattered pieces.
