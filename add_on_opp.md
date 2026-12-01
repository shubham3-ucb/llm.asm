# Add-on: opportunities for small, proven, fast systems work

> Companion to [ANALYSIS.md](ANALYSIS.md). Written 2026-12-01 after a long search across systems and open source.
> Goal: find work that is **hot** (high interest right now), measurably faster, correctness-critical, small enough to prove correct, and practical to get merged.

## TL;DR
- **No single project meets every goal at once.** Big speedups usually get shipped without proofs; maintainers wait for a proof mainly when the win is small, ARM-only, or spread across many tiny changes.
- **Best plan: two tracks together.**
  - **A. Check multi-threaded Python's (free-threaded CPython) thread-safety code on ARM chips** (correctness first, speedup as a bonus).
  - **B. A faster text-to-number function (`strtod`) in Linux's standard C library (glibc)** (measured speedup, identical results).
- **Long-term: C. Improve compiler correctness checkers** (Alive2 for LLVM, and a similar tool for the Rust compiler, rustc).

## The best proposals
| Track | Pitch (1-2 lines) | Evidence | Gives up |
|---|---|---|---|
| **A. Free-threaded Python on ARM** | Run Python's actual memory-management code (reference counting and cleanup) through automated concurrency checkers to catch ARM memory-ordering bugs that normal tests miss, and settle a speedup patch that was closed for lack of proof. | Patch closed with "I can't prove this is safe": up to 16% on one ARM chip in a contended microbenchmark (a stress test where threads fight over shared data), ~2% on Apple M3, 0% on x86 ([PR 156135](https://github.com/python/cpython/pull/156135)). A core developer found a real ARM ordering bug that shows up about every 30 s on an M3 ([gh-162398](https://github.com/python/cpython/issues/162398)). Free-threading is officially supported since 3.14 ([PEP 779](https://peps.python.org/pep-0779/)). | A big speedup |
| **B. Faster glibc `strtod`** | Use the Eisel-Lemire algorithm for common inputs and fall back to the existing code for anything unusual, so results never change. | Measured (glibc 2.35, AMD EPYC 7B12, 10M values): **3.7x per call**; **1.3-1.45x end to end** in gawk and perl; all tested results bit-identical. glibc already accepted similar proven code ([CORE-MATH in NEWS](https://sourceware.org/git/?p=glibc.git;a=blob;f=NEWS)). | Not hot; a proof raises confidence rather than being required to merge |
| **C. Better compiler checkers** | Teach LLVM's Alive2 to handle floating point and stop timing out, or build a similar checker for rustc's optimizations. | LLVM requires Alive2 proofs for some optimizations ([guide](https://llvm.org/docs/InstCombineContributorGuide.html)); PRs were abandoned when proofs timed out ([#193195](https://github.com/llvm/llvm-project/pull/193195), [#101507](https://github.com/llvm/llvm-project/pull/101507)). rustc disabled unsound optimizations ([#95161](https://github.com/rust-lang/rust/pull/95161), [#112834](https://github.com/rust-lang/rust/pull/112834)). | Small and fast to do |

## Track A in 4 weeks
1. **Week 1 (go/no-go):** run CPython's unmodified reference-counting and cleanup code under a concurrency checker (GenMC) with small wrappers. Stop if it needs hand-rewriting.
2. **Week 2:** reproduce gh-162398 automatically; check the rest against CPython's documented memory order ([gh-162178](https://github.com/python/cpython/pull/162178)).
3. **Week 3:** check the closed patch's looser memory-ordering rules; report either a bug or a result that it is safe up to a fixed test size (bounded-safe).
4. **Week 4:** benchmark on an ARM machine using real scaling reports ([#159157](https://github.com/python/cpython/issues/159157), [#162227](https://github.com/python/cpython/issues/162227)); open a PR with the tests.
- If the speedup patch is unsafe or too small: still ship the checker, the tests and any bug fixes.

## Track B in 3-6 weeks
1. Fast path for double/float with default rounding and '.' as the decimal point; everything else uses the existing code.
2. Test all 2^32 floats; compare billions of doubles against current glibc in all four rounding modes.
3. Mathematically prove the fast-path logic (using Lean or Rocq) and scan the C code for overflow bugs (using CBMC). The algorithm already has paper proofs ([2021](https://arxiv.org/abs/2101.11408), [2022](https://arxiv.org/abs/2212.06644)).
4. Post to glibc's mailing list with real benchmarks.

## Ruled out (one reason each)
| Idea | Why not |
|---|---|
| Hand-written assembly engines (like this repo) | the speed comes from design, not assembly ([ANALYSIS.md](ANALYSIS.md)) |
| Proven agent-sandbox kernel | VM start is already fast; real bottlenecks are elsewhere; nobody asks for proofs ([AgentENV](https://github.com/kvcache-ai/AgentENV)) |
| Proven video-routing server (SFU) | network bandwidth, not CPU, drives cost; mediasoup even removed its fast Linux I/O layer (io_uring) ([#1832](https://github.com/versatica/mediasoup/pull/1832)) |
| Proven container runtime | cold start is image download; the kernel is the real trust boundary |
| Lock-free Go channels | Go 1.24's mutex fix took most of the gain ([#8899](https://github.com/golang/go/issues/8899)) |
| Faster OpenSSH transfers | default Linux TCP buffers cap the gain at about 2x |
| Postgres text sorting (collation) and query rewrites | its existing sorting library (ICU) is already close in speed; query-planner bugs live in Postgres-specific details |
| musl's memory allocator | very slow under many threads, but the maintainer deliberately prioritizes security over speed |

## Lessons
1. Tuning existing code usually gives about 1.1-1.5x; bigger gains typically need a new algorithm or removing a major bottleneck.
2. Proven code ships as a small drop-in inside a product someone already ships, when the owner values the proof.
3. Check that the stated blocker is the real one.
4. Measure on default systems, not tuned ones.
5. A proof is necessary but not enough: maintainers also want a real benchmark and an owner.
