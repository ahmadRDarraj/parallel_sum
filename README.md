# Parallel Sum Calculator using Fork and Pipes

This project is part of the Operating Systems course curriculum. It demonstrates process-based parallelism by computing the sum of a large array of floating-point numbers using `fork()` and Inter-Process Communication (IPC) via `pipes` in a Unix/Linux environment.

## Features
- Dynamic distribution of workload across `M` child processes.
- IPC implementation using pipes to transfer partial sums from children to the parent process.
- Verification of results by comparing parallel sum against a sequential sum.
- Load balancing to handle cases where array size `N` is not perfectly divisible by `M`.

## Prerequisites
- A POSIX-compliant operating system (Linux or WSL on Windows).
- A C++ compiler (e.g., `g++`).

## Compilation and Execution
1. Open your terminal in the project directory.
2. Compile the code:
   ```bash
   g++ -o parallel_sum main.cpp
