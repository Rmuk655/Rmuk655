# Hi, I'm Krishnan 👋

Computer Science undergraduate at **IIT Hyderabad** (B.Tech CSE, 2024-2028). I like systems, compilers, computer architecture and ML inference: building things close to the machine and measuring whether they actually work.

## Currently

- Contributing to **LLVM**: an X86 backend crash on vector `atomicrmw` ([issue #226002](https://github.com/llvm/llvm-project/issues/226002), [PR #230788](https://github.com/llvm/llvm-project/pull/230788), merged)
- Looking for full-time SWE roles (Backend, Systems, ML infrastructure), graduating May 2028
- Research on speculative decoding and draft-model distillation ([write-up on Medium](https://medium.com/p/405d2f0bf53f))

## Selected work

| Project | What it is | Stack |
|---|---|---|
| [**LLVM contributions**](https://github.com/llvm/llvm-project/pulls?q=is:pr+author:Rmuk655) | [#230788](https://github.com/llvm/llvm-project/pull/230788): Merged PR: I root-caused and fixed an X86 ISel crash, so vector `atomicrmw` is now expanded to a `cmpxchg` loop, with regression tests with and without `+cx16`. | C++, LLVM |
| [**DistillSpec research**](https://github.com/Rmuk655/Distill-Spec-Research) | Multi-GPU platform for speculative-decoding research: 500+ tracked experiments, 71 checkpoints, multi-rollout distillation that beat the JSD baseline, and delayed tree branching extended to trained drafts ([write-up](https://medium.com/p/405d2f0bf53f)) | Python, PyTorch, vLLM |
| [**RISC-V Toolchain & Web Simulator**](https://github.com/Rmuk655/RISC-V-Toolchain-Web-Simulator) ([live demo](https://rmuk655.github.io/RISC-V-Toolchain-Web-Simulator/)) | Assembler, disassembler, debugger, cache simulator and pipeline hazard detector; compiles to WebAssembly for a browser front end | C++17, WASM |
| [**xv6 Kernel Extensions**](https://github.com/Rmuk655/xv6-Kernel-Extensions) | Syscall-aware MLFQ scheduler, clock page replacement with swap, FCFS/SSTF disk scheduling, RAID 0/1/5-backed swap | C, RISC-V |
| [**Limit-order-book forecasting**](https://github.com/Rmuk655/Limit-Order-Book-Representation-Learning-and-Short-Horizon-Forecasting) | Team of 3 on FI-2010: I built the leakage-safe pipeline and led evaluation (seeds, leave-one-stock-out, LOBSTER transfer, attributions) for TransLOB, DeepLOB, CNN, MLP and order-flow models over 3 seeds with leave-one-stock-out and LOBSTER transfer tests; TransLOB 86.4% macro-F1 at a 50-event horizon (last-move baseline 46.2%) | Python, PyTorch |
| [**Load-balancer lab & Prequal reproduction**](https://github.com/Rmuk655/Prequal-Reproduction) | Two-person Prequal (NSDI 2024) reproduction in C++: I built the server side (backends, probe serving, antagonist capacity control, server-side measurements), my teammate the client side (load balancer, probing, workload generator); plus a discrete-event simulator sharing routing code with real-process runs: p99 latency 88% below round-robin (196 vs 1,603 ms) and 64% below power-of-two-choices at 130% load; moved the probe-median sort out of the lock (10.8x pool throughput); eBPF (bpftrace) tracing showed the p99 gap is not CPU run-queue waiting | C++, Python |
| [**OptionsMarketSim**](https://github.com/Rmuk655/OptionsMarketSim) | C++ price-time priority matching engine, 129 ns p50; traced slow cancels to cache misses and cut cancel p50 2.5x (277 to 109 ns); lock-free SPSC queue (185–265 ns round trip vs ~1 µs with a mutex) feeding the book from an epoll / io_uring TCP gateway (2.8M orders/s) | C++, io_uring |
| **NSS IIT Hyderabad volunteer portal** (private repo) | Full-stack site and volunteer-hours portal: 57 pages, 75 REST APIs, 30 PostgreSQL tables, Google OAuth, CSP and an append-only audit log | FastAPI, Next.js, PostgreSQL |
| [**Tensora**](https://github.com/Rmuk655/TensoraCompiler) | DSL for ML computation graphs with static checking, typed graph IR, optimisation passes and MLIR/LLVM lowering | C++, MLIR |
| [**OCaml compiler extension**](https://github.com/Rmuk655/miniml-compiler-extension) | Exception handling across lexer, parser, AST, typechecker and runtime | OCaml |
| [**FPU-assisted integer execution**](https://github.com/Rmuk655/Gem5-FPU-Pipeline-Optimization) | Splitting integer multiply chains across integer and FP units by a throughput model; measured on gem5 (X86 O3) across optimisation levels, IU/FPU latencies and IU counts: about 2x on convolution at -O3 (via compiler vectorisation), no gain on factorial or matmul | C |
| [**Business entity resolution**](https://github.com/Rmuk655/Amazon-ML-Hackathon) | Record-linkage pipeline for the Amazon ML Challenge: blocking, pruning, a two-pass LightGBM matcher and a fine-tuned cross-encoder stack (0.983 leaderboard) | Python |
| [**Tune DSL**](https://github.com/Rmuk655/Tune-DSL) | Music DSL compiled to audio with three cross-checked backends (Python, C++, MLIR) | Python, MLIR |
| [**Compiler Construction**](https://github.com/Rmuk655/Compiler-Construction) | Flex/Bison Tcl-to-C++ transpiler, Kaleidoscope front end emitting LLVM IR, Clang AST-matcher tools and LLVM IR studies | Flex, Bison, LLVM, Clang |
| [**Computer Networks**](https://github.com/Rmuk655/Computer-Networks) | Dual-stack VyOS static-routing lab and a C++ group messaging system with TCP control, UDP multicast and TLS | C++, VyOS |
| [**BigInt Calculator**](https://github.com/Rmuk655/Arbitrary-Precision-Arithmetic-and-Programming-Fundamentals/tree/main/bigint-calculator) | Custom arbitrary-precision integer and decimal arithmetic in Java, with a CLI, runnable JAR and Python wrapper | Java |
| [**Data Structures**](https://github.com/Rmuk655/Data-Structures) | Balanced trees (AVL, red-black, 2-4, B-tree), hashing, graphs and 2-SAT | C++ |

## Interests

Operating systems · Compilers · Computer architecture · ML systems · Performance engineering

## Profiles

[LinkedIn](https://www.linkedin.com/in/krishnan-r-iith/) · [LeetCode](https://leetcode.com/u/rmuk/) · [Codeforces](https://codeforces.com/profile/muk_r1)
