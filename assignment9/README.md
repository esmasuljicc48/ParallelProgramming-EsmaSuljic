# LAB 10

## SETUP
I used a VM so it cannot acces the hosts GPU. All four test run the same program which is stream triad and it adds two arrays into a third one 16 times and prints the average time of executionand oOnly the programming model is
different.

## TESTS

### TEST1 OpenACC
OpenACC build and ran, it did not produce any errors and I got the results. GCC here has no GPU support, so it ran the loops on CPU instead so this is a CPU result.
![OpenACC output](openacc.png)

### TEST2 OpenMP
OpenMP failed at compile time.It failed with 'unrecognized command-line option '-qthreaded'' and that tells the compiler to make thread safe code and GCC doesn't know that, so it stopped before compiling anything.
![Omp output](omp.png)

### TEST3 OpenCL
OpenCL managed to compile but with notes and warnings, but it failed at runtime with 'Error with clGetDeviceIDs', it means the program asks OpenCL for a GPU and the VM has no GPU or OpenCL driver available. 
![Ocl output](ocl.png)

### TEST4 CUDA
The build failed aka it failed at compile time, ' nvcc: No such file or directory (error 127)'. nvcc is NVIDIA's compiler and it isn't installed and even if I installed it, the code couldn't run, because CUDA needs an NVIDIA
GPU with its driver and the VM has none.
![Cuda output](cuda.png)

## PORTABILITY
OpenACC and OpenMP are the most portable ones because the same code runs on GPU or CPU and you only add hint lines aka pragmas and if you don't have a GPU you can still run the code on CPU. 
OpenCL is kind of portable but it needs a driver for each device and the code is long so that's why its less portable than the ones above.
CUDA is the least portable one because it only works on Nvidia GPUs but in exchange you get speed and more control. 

## How GPU architectures changed over the years
At first computers only had a CPU and it was too slow at drawing 3D graphics for games. So in 1999 Nvidia launched the first GPU aka the GeForce 256, a chip built only to draw graphics but it was fixed meaning programmers 
couldn't create new effects. So in 2001 the GeForce 3 introduced something which let programmers write their own small programs for the GPU. But then people noticed that a GPU has thousands of small cores and that is great for
any big repetitive math, not just graphics. So that is why now GPUs are mostly used for AI, ML, simulations and similar.The new problem was moving data fast enough to keep up, which is why modern GPUs focus on very fast memory.
This is the same as we mentioned in the lecture, where data movement matters more than the math.
 
