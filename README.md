# Krishnan R

B.Tech Computer Science and Engineering at **IIT Hyderabad** (2024-2028). I work on ML systems: speculative-decoding inference, load balancing for distributed services, low-latency C++ (lock-free queues, io_uring), and compilers (LLVM, MLIR).

## Open source

- **LLVM**: root-caused and fixed an X86 instruction-selection crash on vector `atomicrmw` ([issue #226002](https://github.com/llvm/llvm-project/issues/226002)); such operations are now expanded to a `cmpxchg` loop, with regression tests with and without `+cx16` ([PR #230788](https://github.com/llvm/llvm-project/pull/230788), merged).

## Featured

| Project | What it is | Evidence |
|---|---|---|
| [**DistillSpec**](https://github.com/Rmuk655/Distill-Spec-Research) | Controlled study of distillation objectives for speculative-decoding draft models (Qwen3 0.6B/8B, 1.7B/32B) against a flat-JSD baseline, with its own training and evaluation harness (nine verifiers, per-stage timers) | Multi-rollout distillation + delayed tree branching: block efficiency 5.66 to 6.42 (+13%) and 1.15x tok/s at K=4; 500+ tracked experiments, 71 checkpoints ([write-up](https://medium.com/p/405d2f0bf53f)) |
| [**OptionsMarketSim**](https://github.com/Rmuk655/OptionsMarketSim) | Price-time priority options order book with Black-Scholes reference pricing, lock-free SPSC pipeline and epoll / io_uring TCP gateway | 129 ns p50 per book operation; cancel p50 277 to 109 ns after fixing cache misses; SPSC 185-265 ns round trip; 2.8M orders/s through the gateway |
| [**Prequal reproduction**](https://github.com/Rmuk655/Prequal-Reproduction) | Two-person C++17 reproduction of Prequal (NSDI '24) with real client, backend and antagonist processes over TCP; I built the server side | p99 latency 91% below round-robin and 57% below power-of-two-choices at 130% load; 10.8x admit+complete throughput after moving the probe median out of the tracker lock; N=100 fleet experiments; eBPF scheduler tracing |
| [**RISC-V toolchain and web simulator**](https://github.com/Rmuk655/RISC-V-Toolchain-Web-Simulator) ([live](https://rmuk655.github.io/RISC-V-Toolchain-Web-Simulator/)) | Assembler, disassembler, debugger, cache simulator and pipeline hazard detector; C++17 core compiled to WebAssembly | 138-check test suite in CI |

## More systems and compiler work

- [xv6 kernel extensions](https://github.com/Rmuk655/xv6-Kernel-Extensions): syscall-aware MLFQ scheduler, clock page replacement with swap, FCFS/SSTF disk scheduling, RAID 0/1/5-backed swap (C, RISC-V).
- [Tensora](https://github.com/Rmuk655/TensoraCompiler): DSL and compiler for ML computation graphs (ANTLR front end, typed graph IR, graph passes, MLIR/LLVM lowering); matmul tiling 1.94x-1.99x over untiled, demos checked against PyTorch.
- [Compiler Toolchain Projects](https://github.com/Rmuk655/Compiler-Toolchain-Projects): typed Kaleidoscope front end emitting LLVM IR, Flex/Bison Tcl-to-C++ transpiler, Clang AST-matcher tools, SSA/dominator and mem2reg studies; each project has its own test suite.
- [FPU-assisted integer execution](https://github.com/Rmuk655/Gem5-FPU-Pipeline-Optimization): splitting integer multiply chains across integer and FP units by a throughput model, measured on gem5 (X86 O3); about 2x on convolution at -O3.
- [Tune DSL](https://github.com/Rmuk655/Tune-DSL): music DSL compiled to audio by three backends (Python, generated C++, generated MLIR/LLVM) checked against each other sample by sample.
- [OCaml compiler extension](https://github.com/Rmuk655/miniml-compiler-extension) (fork of plzoo's miniml): exception handling across lexer, parser, type checker and runtime.
- [Routing and Messaging Systems](https://github.com/Rmuk655/Routing-and-Messaging-Systems): dual-stack VyOS static-routing testbed and a C++ group messaging system (TCP control, UDP multicast, TLS).
- NSS IIT Hyderabad volunteer portal (private repo): full-stack site and volunteer-hours portal with 57 pages, 75 REST APIs, 30 PostgreSQL tables, Google OAuth, CSP and an append-only audit log (FastAPI, Next.js, PostgreSQL).
- [Data Structures](https://github.com/Rmuk655/Data-Structures): AVL, red-black, 2-4 and B-trees fuzz-tested against `std::set` under ASan.

## ML and quantitative work

- [Limit-order-book forecasting](https://github.com/Rmuk655/Limit-Order-Book-Representation-Learning-and-Short-Horizon-Forecasting): leakage-safe FI-2010 pipeline and evaluation (seeds, leave-one-stock-out, LOBSTER transfer); tuned TransLOB 0.864 macro-F1 at a 50-event horizon vs 0.743 DeepLOB and 0.465 for the last-move rule. Team of 3.
- [Business entity resolution](https://github.com/Rmuk655/Amazon-ML-Hackathon): blocking, LightGBM pruner and two-pass collective matcher for the Amazon ML Challenge (locked-holdout macro F0.5 0.9889, leaderboard 0.983).

## Links

[LinkedIn](https://www.linkedin.com/in/krishnan-r-iith/) · [LeetCode](https://leetcode.com/u/rmuk/) · [Codeforces](https://codeforces.com/profile/muk_r1)
