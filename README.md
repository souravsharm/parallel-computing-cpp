# Parallel computing in C++ | OpenMP, Pthreads, MPI and OpenCL

How does the same computation change when work is divided among threads, processes or device work-items? This project explores that question through matrix multiplication and quicksort.

## Code guide

| Example | What to look for |
| --- | --- |
| [Matrix multiplication](matrix-multiplication/) | Sequential, POSIX threads and OpenMP implementations of the same operation |
| [Quicksort](quicksort/) | Sequential recursion and OpenMP tasks for independent partitions |
| [Distributed matrix multiplication](distributed-matrix/) | MPI scatter, broadcast and gather operations, plus an OpenCL kernel |
| [Microcontroller sketches](embedded/) | Separate embedded programming exercises |

## Comparing implementations

Start with the sequential version. Check that each variant produces the same output on identical inputs before comparing elapsed time. Hold input size and compiler optimisation constant, record the worker count and separate setup and transfer costs from computation.

The threaded examples require a compiler with OpenMP or POSIX threads support. The distributed examples require MPI. The OpenCL variant also needs an OpenCL runtime and a compatible device.
