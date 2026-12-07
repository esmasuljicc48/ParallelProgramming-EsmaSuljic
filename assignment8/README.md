# Assignment 8 - Babel STREAM Benchmark

## PART1

### Setup 
I have started by running the first 2 commands of the lab document. I did not run the third one since I do not have a dedicated graphics card. After pulling from the course repository I cloned the
book chapter 9. The BabelStream folder was empty. Inspecting it on github I saw that that folder points to a commit. I did not know how to work around it so I created the 2 Makefile files and pasted
the code in them.I pasted the OpenMP.make code into the omp folder and OpenCL.make into the ocl folder. After that I copied the whole week9 folder into my assignment8 folder and got to work.

### OpenMP (CPU)
I went into the omp folder and ran make. After running make I ran ./omp-stream to run the tests. After that I got the results. The results can be found at OMP.png. Copy and Mul are about the same, 
Triad and Add are a bit higher and Dot is clearly the fastest. Dot only reads and doesn't write which we know from the formula sum += a[i] * b[i], b and a are on the right side so they're only read
and the result goes into sum which is only one number so there is no writing to memory and that's why it's fast. After that I moved to the ocl folder.

### OpenCL (integrated GPU)
I did the same procedure but then ran into an error that can be found on the picture OCL.png. I am assuming that this issue arised because I am running all the commands and labs inside a Virtual
Machine and my VM can't see outside its borders hence can't see the integrated graphics, aka doesnt have the driver for that. So unfortunately I was unable to run those tests. But the iGPU would be
only a bit faster than CPU, because they use the same RAM, if it were a dedicated GPU then it would definitely be faster.

### CUDA 
As for cuda I do not have dedicated graphics card to run that.


## PART2

Both AI and gaming use the GPU and it's for the same reason which is that it can perform huge amounts of simple math operations in parallel. The main difference is that, for AI throughput and memory
size are the most important, and for gaming it's latency that matters. When I went to ollama.com I chose inkling-2-mini model which uses about 19-20GB and using the example of NVIDIA's RTX 5090 32GB
VRAM I can conclude that it can run it. If it were over 30GB it wouldn't fully fit and part of it would be run by GPU and it would be fast and other part would be sent to CPU and it would be slower.
 
