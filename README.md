# SIMD Video Examples

This repository contains the example programs used in the SIMD video.

## gravity_scalar

Contains the gravity simulation without explicit SIMD instructions.

Run with:

```bash
cargo run --release
```

## gravity_simd_avx2

Contains the gravity simulation using 256-bit SIMD vector instructions.

Your processor must support **AVX2**. AVX2 was introduced with Intel Haswell processors in 2013 and AMD Excavator processors in 2015, and is supported by most modern x86-64 desktop and laptop CPUs.

### Windows PowerShell

```powershell
$env:RUSTFLAGS="-C target-cpu=native"
cargo run --release
```

### Linux / macOS

```bash
RUSTFLAGS="-C target-cpu=native" cargo run --release
```

## gravity_simd_avx512

Contains the gravity simulation using 512-bit SIMD vector instructions.

Your processor must support **AVX-512**.

Unlike AVX2, AVX-512 is not supported by all modern x86-64 processors. Support varies significantly between CPU generations and manufacturers, so make sure your processor supports AVX-512 before running this version.

### Windows PowerShell

```powershell
$env:RUSTFLAGS="-C target-cpu=native"
cargo run --release
```

### Linux / macOS

```bash
RUSTFLAGS="-C target-cpu=native" cargo run --release
```

## Checking CPU Support

### Linux

To check whether your CPU reports support for AVX2 or AVX-512:

```bash
lscpu | grep -E 'avx2|avx512'
```

You can also use:

```bash
grep -o -E 'avx2|avx512[^ ]*' /proc/cpuinfo | sort -u
```

### Windows

You can use tools such as CPU-Z or HWiNFO to check which instruction-set extensions your CPU supports.

## Notes

`-C target-cpu=native` tells the Rust compiler to optimize the program for the CPU on the machine where it is being compiled.

Because of this, binaries compiled with `target-cpu=native` may use instructions that are not available on older or different processors and therefore may not run correctly on another machine.
I'll explain this in a future video.


Notes By Feroze:

SIMD (Single Instruction, Multiple Data) is a parallel execution model that applies one instruction across multiple data lanes simultaneously, whereas shuffle (or permute/swizzle) is a specific SIMD instruction that rearranges, duplicates, or moves data elements between lanes within or across vector registers. [1] (https://spiral.ece.cmu.edu/pub-spiral/pubfile/ics147-mcfarlin_160.pdf), [2] (https://news.ycombinator.com/item?id=32984235), [3] (https://github.com/WebAssembly/simd/issues/8), [4] (https://www.youtube.com/watch?v=8ZXVZJbrShQ&t=19)
Rather than competing alternatives, shuffles are a core building block inside SIMD programming used to line up data before or after parallel math operations. [1] (https://news.ycombinator.com/item?id=32984235), [2] (https://spiral.ece.cmu.edu/pub-spiral/pubfile/ics147-mcfarlin_160.pdf), [3] (https://github.com/WebAssembly/simd/issues/8)

Core Differences

• Role: SIMD defines how wide vector registers process data in parallel (such as 128-bit, 256-bit, or 512-bit registers split into lanes). Shuffle instructions rearrange elements inside those lanes—such as broadcasting a scalar constant to all lanes, interleaving/de-interleaving values, or reversing lane order. [1] (https://medium.com/@suaybdemir/simd-and-modern-cpu-architecture-f433c9704a05), [2] (https://github.com/WebAssembly/simd/issues/8), [3] (https://www.youtube.com/watch?v=8ZXVZJbrShQ&t=19), [4] (https://news.ycombinator.com/item?id=32984235)
• Hardware Cost: Basic SIMD arithmetic (like vector add or multiply) runs across lanes in parallel. Shuffle instructions are typically among the costliest and most constrained SIMD instructions because routing arbitrary lanes through execution ports and materializing shuffle masks adds overhead and can limit throughput. [1] (https://en.algorithmica.org/hpc/simd/shuffling/), [2] (https://medium.com/@suaybdemir/simd-and-modern-cpu-architecture-f433c9704a05), [3] (https://spiral.ece.cmu.edu/pub-spiral/pubfile/ics147-mcfarlin_160.pdf), [4] (https://github.com/WebAssembly/simd/issues/8)
• Examples Across ISAs: SIMD instruction sets include x86 SSE/AVX and ARM NEON. Shuffle operations within those sets include instructions like x86 pshufb / shufps and ARM NEON tbl / trn1 / ext. [1] (https://medium.com/@suaybdemir/simd-and-modern-cpu-architecture-f433c9704a05), [2] (https://github.com/WebAssembly/simd/issues/8)

Why Shuffles Matter in SIMD

• Broadcasting & Alignment: Shuffles copy a single value into every lane (e.g., applying one filter coefficient across multiple pixels) or align unaligned/interleaved data like RGB channels or complex numbers. [1] (https://news.ycombinator.com/item?id=32984235), [2] (https://github.com/WebAssembly/simd/issues/8)
• Performance Bottleneck: Heavy shuffling—such as in FFTs, matrix transposes, or irregular data layouts—can erode theoretical SIMD speedups if shuffle instructions contend for execution ports or require extra mask setup. [1] (https://en.algorithmica.org/hpc/simd/shuffling/), [2] (https://spiral.ece.cmu.edu/pub-spiral/pubfile/ics147-mcfarlin_160.pdf), [3] (https://github.com/WebAssembly/simd/issues/8)
For deeper architectural trade-offs, see Algorithmica's guide on In-Register Shuffles and this Stack Overflow discussion on SIMD execution and scheduling. [1] (https://en.algorithmica.org/hpc/simd/shuffling/), [2] (https://stackoverflow.com/questions/79896170/to-what-extent-is-the-rigorous-distinction-between-simd-optimization-and-supersc)
If you share your target architecture (x86 AVX/SSE, ARM NEON, or RISC-V RVV) and workload (such as image filtering, matrix math, or AoS-to-SoA layout conversion), I can help you minimize shuffle overhead or write a concrete example.
