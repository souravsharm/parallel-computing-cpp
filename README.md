# Parallel computing in C++ | OpenMP, Pthreads, MPI and OpenCL

SIT315 - Concurrent and Distributed Programming

How does the same computation change when work is divided among threads, processes or device work-items? This coursework explores that question through matrix multiplication and quicksort.

## Code guide

| Example | What to look for |
| --- | --- |
| [Matrix multiplication](Module%202/M2.T1P/) | Sequential, POSIX threads and OpenMP implementations of the same operation |
| [Quicksort](Module%202/M2.T2C/) | Sequential recursion and OpenMP tasks for independent partitions |
| [Distributed matrix multiplication](Module%203/M3.T1P/) | MPI scatter, broadcast and gather operations, plus an OpenCL kernel |
| [Microcontroller sketches](Module%201/) | Separate embedded programming exercises |

## Comparing implementations

Start with the sequential version. Check that each variant produces the same output on identical inputs before comparing elapsed time. Hold input size and compiler optimisation constant, record the worker count and separate setup and transfer costs from computation.

The threaded examples require a compiler with OpenMP or POSIX threads support. The distributed examples require MPI. The OpenCL variant also needs an OpenCL runtime and a compatible device.
