# cs465-team-alpha-matrix-optimization
2026 project exploring matrix multiplication optimization using memory hierarchy techniques, POSIX threads, OpenMP, and CUDA on Zeus and Nvidia GPU platforms.

# Matrix Multiplication Performance Optimization on Zeus-2

**Group 7** — Joel, Blen, Natal, Andrew Espinosa

This project measures how much faster a 1024 × 1024 matrix multiplication can run on the Zeus-2 cluster with different optimization techniques. We start from a naive sequential baseline and compare three approaches against it:

1. **Memory hierarchy optimization:** sequential tiling/blocking
2. **Multicore parallelism:** POSIX threads (Pthreads), with and without tiling
3. **Multicore parallelism:** OpenMP, with and without tiling

We also compared our implementations and results with Group 8's (see [Comparison with Group 8](#comparison-with-group-8)).

---

## Table of Contents

- [Results Summary](#results-summary)
- [Repository Structure](#repository-structure)
- [Building and Running](#building-and-running)
- [Methodology](#methodology)
- [Implementations](#implementations)
  - [Sequential Baseline](#1-sequential-baseline)
  - [Memory Hierarchy Optimization (Tiling)](#2-memory-hierarchy-optimization-tiling)
  - [Pthreads](#3-multicore-pthreads)
  - [OpenMP](#4-multicore-openmp)
- [Comparison with Group 8](#comparison-with-group-8)
- [Lessons Learned and Future Work](#lessons-learned-and-future-work)

---

## Results Summary

Best average time for each implementation. Speedup is relative to our sequential baseline of 7419 ms.

| Implementation | Best Configuration | Time | Speedup |
|---|---|---|---|
| Sequential baseline | Naive triple loop, `-O0` | 7419 ms | 1.00× |
| Sequential tiling | Block size 16 | ~4584 ms | ~1.62× |
| Pthreads (no tiling) | 16 threads | 733 ms | ~10.1× |
| Pthreads (tiled) | 16 threads, block size 16 | 480.1 ms | ~15.5× |
| OpenMP (no tiling) | 16 threads | 737 ms | ~10.1× |
| **OpenMP (tiled)** | **16 threads, block size 32** | **307 ms** | **~24.2×** |

**Key takeaways**

- Tiling alone gives a moderate speedup by improving cache reuse.
- Parallelism gives the biggest single improvement, about 10× with 16 threads.
- Combining tiling with parallelism gave the best results. Our fastest run, tiled OpenMP, was about 24× faster than the baseline.

---

## Repository Structure

> **Note:** File names below are placeholders. Update them to match the actual repository.

```
.
├── baseline/
│   └── matmul_seq.c            # Naive sequential triple-loop baseline
├── tiling/
│   └── matmul_tiled.c          # Sequential tiled/blocked version
├── pthreads/
│   ├── matmul_pthreads.c       # Pthreads, row-split, no tiling
│   └── matmul_pthreads_tiled.c # Pthreads with tiling
├── openmp/
│   ├── matmul_omp.c            # OpenMP, no tiling
│   └── matmul_omp_tiled.c      # OpenMP with tiling
├── slides/                     # Presentation slides and result charts
└── README.md
```

---

## Building and Running

All programs were compiled and run on **Zeus-2**. The baseline was compiled with `-O0` so that the compiler would not make any optimizations of its own.

```bash
# Sequential baseline
gcc -O0 -o matmul_seq baseline/matmul_seq.c
./matmul_seq

# Sequential tiling (block size set at compile time)
gcc -O0 -o matmul_tiled tiling/matmul_tiled.c
./matmul_tiled

# Pthreads (thread count and block size set at compile time)
gcc -O0 -pthread -o matmul_pthreads pthreads/matmul_pthreads.c
./matmul_pthreads

gcc -O0 -pthread -o matmul_pthreads_tiled pthreads/matmul_pthreads_tiled.c
./matmul_pthreads_tiled

# OpenMP
gcc -O0 -fopenmp -o matmul_omp openmp/matmul_omp.c
./matmul_omp

gcc -O0 -fopenmp -o matmul_omp_tiled openmp/matmul_omp_tiled.c
./matmul_omp_tiled
```

> To test a different thread count or block size, change the constant in the source file and recompile.

---

## Methodology

All implementations follow the same rules so their results can be compared fairly:

- **Matrix size:** 1024 × 1024
- **Memory layout:** Static 2D arrays, so each matrix is stored in one contiguous block of memory
- **Random seed:** `srand(10)`, so every run uses the same input matrices
- **Timing:** `clock_gettime(CLOCK_MONOTONIC)` measures **only the multiplication**, not setup or initialization
- **Correctness:** A checksum (the sum of every element in the result matrix `C`) is calculated after the multiplication. The baseline checksum is **21733579741**, and it was the same on every run.
- **Runs:** Results are averaged over several runs (5 for the baseline) with Zeus-2 at about 99.9% idle. Small differences between runs are normal noise on a shared cluster.

---

## Implementations

### 1. Sequential Baseline

*Author: Joel*

The standard naive triple-nested loop with no optimizations:

```c
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        for (int k = 0; k < N; k++)
            C[i][j] += A[i][k] * B[k][j];
```

**Result:** 7419 ms average over 5 runs. This is the reference point for every other implementation.

Accessing column `j` of `B` jumps through memory on every iteration of `k`, which makes poor use of the cache. That is the main inefficiency the later versions target.

### 2. Memory Hierarchy Optimization (Tiling)

*Author: Andrew Espinosa*

This version splits the matrices into smaller square blocks (tiles) and processes one block at a time. Each block is small enough to stay in the cache while it is being used, so data is reused more often and slow trips to main memory happen less often.

- Block size is fixed at compile time.
- Tested block sizes: **16** and **32**, with averaged results over multiple runs.
- **Best result:** block size 16 at about **4584 ms**.

This version runs on a single thread, so it shows the effect of cache optimization by itself, separate from parallelism.

### 3. Multicore: Pthreads

*Author: Blen*

The rows of the result matrix are split evenly across POSIX threads, and each thread computes its own set of rows.

- **No tiling:** best result **0.733 s** with 16 threads
- **With tiling:** best result **0.4801 s** with 16 threads and block size 16
- Block sizes tested: up to 64
- Thread count and block size are set at compile time.
- The checksum is printed and checked by hand.

### 4. Multicore: OpenMP

*Author: Natal*

**No tiling:** Work is divided by hand, based on each thread's ID. Each thread handles its own contiguous range of rows:

```c
for (int i = ID * 16; i < (ID + 1) * 16; i++)
```

Here the chunk size of 16 equals `1024 / num_threads` when 64 threads are used.

**With tiling:** The tiled loops are split across threads using calculations that assign each thread its share of the work.

- **No tiling:** best average **0.737 s** with 16 threads
- **With tiling:** best result **0.307 s** with 16 threads and block size 32. This was the fastest result in the project.

---

## Comparison with Group 8

We compared our code and results with Group 8, who did the same assignment.

### Implementation differences

| Area | Group 7 (us) | Group 8 |
|---|---|---|
| Matrix allocation | Static 2D arrays (contiguous memory) | `malloc` for each row separately (rows may be scattered in memory) |
| Thread count / tile size | Set at compile time; recompile to change | Passed as command-line arguments |
| Tile sizes tested | Up to 64 | Up to 256 |
| Inner loop | Reads `A[i][k]` from memory each time | Stores `A[i][k]` in a local variable inside the tiled loop |
| OpenMP work division | Divided by hand using thread ID | `schedule(static)`, plus `collapse(2)` for the tiled version |
| Checksum check | Printed and checked by hand | Saved to a file and compared automatically |
| Checksum method | Double loop summing every element of `C` | Triple loop that counts each element 1024 times |

Because the two checksum functions work differently, **the two groups' checksum values cannot be compared directly**, even when both multiplications are correct.

### Results comparison

| Implementation | Group 7 Best | Group 8 Best |
|---|---|---|
| Sequential baseline | 7419 ms | Same range (~7.4–7.6 s) |
| Pthreads (no tiling) | **0.733 s** (16 threads) | 0.751 s |
| Pthreads (tiled) | 0.4801 s (16 threads, block size 16) | **0.384 s** (16 threads, tile size 128) |
| OpenMP (no tiling) | **0.737 s** (16 threads) | 0.755 s (16 threads) |
| OpenMP (tiled) | **0.307 s** (16 threads, block size 32) | ~0.526 s (16 threads, block size 32) |

### Analysis

- **Baselines:** Both groups' baselines land in the same 7.4–7.6 s range, as expected for the same algorithm.
- **Without tiling**, our versions were slightly faster in both Pthreads and OpenMP. This is likely because static arrays keep each matrix in one contiguous block of memory.
- **Tiled Pthreads:** Group 8 did better mainly because they tested a much wider range of tile sizes. They found that 128 worked best on Zeus-2, and we stopped testing at 64. Their local-variable optimization for `A[i][k]` also reduced memory reads.
- **Tiled OpenMP:** Our version was noticeably faster (0.307 s vs. ~0.526 s) at the same thread count and block size. The difference probably comes from how the work was split: by hand in ours, and with OpenMP's scheduler in theirs. Differences in how each group ran its tests may also play a part.
- **Sequential tiling vs. parallel tiling:** Our sequential tiling version shows the effect of cache optimization alone (~1.6×). Group 8 combined tiling with parallelism throughout, which is why their tiled results were much faster than our sequential tiled version.

---

## Lessons Learned and Future Work

Things we would improve next time, several of them learned from Group 8's work:

1. **Test a wider range of tile sizes** (up to 256 or more). The best tile size depends on the hardware, and we may have missed it by stopping at 64.
2. **Take thread count and tile size as command-line arguments** so experiments don't require recompiling.
3. **Store values reused in inner loops**, such as `A[i][k]`, in local variables to cut down on memory reads.
4. **Automate correctness checks** by saving the expected checksum and comparing against it on each run.
5. **Use OpenMP's built-in scheduling** (`schedule(static)`, `collapse(2)`) as a simpler and more reliable alternative to dividing the work by hand. It would also be worth testing whether it explains the speed difference in the tiled OpenMP results.
6. **Keep static, contiguous memory allocation**, which appears to help cache performance compared with allocating each row separately.
