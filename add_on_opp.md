# Add-on: opportunities for small, proven, fast systems work

> Companion to [ANALYSIS.md](ANALYSIS.md). Updated 2026-12-01 after a much deeper search (gap analyses of today's leaders, two bug-news sweeps of 2024-2026 incidents, and independent reviews).

## Final pick (latest)
**A small, proven KV-transfer session core for disaggregated LLM serving** (the piece that moves the KV cache from prefill nodes to decode nodes).

- **Correctness incidents:** Cloudflare returned 155 responses containing other users' data (Aug 27 to Sep 9, 2026): prefill sent 1 page and signalled "complete", decode read all 8 reserved pages ([Cloudflare](https://blog.cloudflare.com/kv-cache-exposure-remediation/)). SGLang freed slots while RDMA writes were still landing, silently, in default configs from v0.4 to v0.5.21. About 56 more bugs across vLLM, SGLang, NIXL, Mooncake and LMCache (incomplete data accepted, reuse while in flight, wrong identity); about 40 gave silent wrong output and about 49 are still open.
- **Performance headroom:**

| Situation | Today | Achievable |
|---|---|---|
| Layer-by-layer overlap | missing in main vLLM/SGLang connectors; an SGLang PR measured 61% / 68% / 14% lower time-to-first-token at 1K / 4K / 16K tokens, closed unmerged | hide transfer behind compute |
| Small KV pages | 1.8-13.6% of link peak; 96k small descriptors take 108.7 ms vs 36.4 ms coalesced | 90%+ of peak |
| Completion check | 9-25 ms (polled per engine step) vs 1.7-3.5 ms (polled every 1 ms) | about 2 ms |
| One stuck peer | blocks healthy peers for 60-180 s | per-peer isolation |
| Healthy big-block RDMA | about 2% of time-to-first-token | (little to gain) |

- **What to build (~2-5k lines):** every KV page tagged (block, generation, request) and checked on write completion and on every read; a transfer counts as complete only when all reserved pages arrived; a page is freed only after a positive "no writes left" signal (fencing, not timers); per-peer isolation; plus descriptor coalescing, layer overlap and fast completion notification.
- **Proof:** a TLA+ model of the protocol, and Verus proofs of the implementation; transport behavior after errors is stated as an explicit assumption.
- **How it ships:** as Mooncake's open RFC "Fenced Transfer Sessions" ([#5182](https://github.com/kvcache-ai/Mooncake/issues/5182), sized at about 2,100 lines), then vLLM's block-generation RFC ([#62810](https://github.com/vllm-project/vllm/issues/62810)). Target integrity overhead at most 1% (Cloudflare's tag prototype cost under 1%).

## Idea bank: the strongest evidence-backed targets
| # | Idea (small core) | Target use case | Performance (evidence) | Guarantee (evidence) | Size |
|---|---|---|---|---|---|
| 1 | **Proven KV-transfer session core** | disaggregated LLM serving (prefill -> decode) | 14-68% lower time-to-first-token from layer overlap; small pages 2-14% -> 90%+ of link peak | Cloudflare leaked 155 users' data; SGLang freed slots mid-transfer; ~40 silent bugs | ~2-5k lines |
| 2 | **Proven layered snapshot engine (LSMT)** | RL rollouts and agent sandboxes (AgentENV ran Kimi K3's 51M sandboxes) | pause writes ~1x RAM today; incremental layers could write 5-100x less; near-O(1) fork | open bugs: failed pause deletes a live layer (#391); unchecked metadata (#97) | ~4k lines |
| 3 | **MicroVM sandbox memory engine** | RL and agent platforms at scale (DeepSeek 380k concurrent) | fork 382 ms + 0.67 ms/MiB -> <=50 ms; ~4x density (800 VMs vs 3,200 containers per node) | page ownership (stale pages served as guest memory, #302); fork atomicity (#557) | ~5-10k lines |
| 4 | **RL rollout-trainer bitwise alignment (FP8, different parallelism)** | RL post-training | removes 1.10-1.47x correction overhead | AIME24 2.2% without vs 36.7% with exact match (one MoE model) | small kernels; high scoop risk |
| 5 | **Free-threaded CPython ARM ordering checker** | Python on Graviton and Apple Silicon | up to 16% on contended refcounts (ARM) | real ARM ordering bug reproduced every ~30 s (gh-162398) | ~1-1.5k protocol lines |
| 6 | **glibc strtod fast path, proven exact** | data tools (awk, perl, Postgres float input) | 3.7x per call; 1.3-1.45x end to end (measured) | exact in every rounding mode | ~1k lines |
| 7 | **Verified weight fetch-and-cache** | model distribution (HF Hub, cluster cold start) | parallel, deduplicated, resumable downloads | HF Xet returned wrong bytes for ~9% of files at 24 workers | small |
| 8 | **Atomic tiered checkpoint commit** | large-scale training | +6.59% goodput from in-memory tiers (Google) | PyTorch can silently load a mix of two saves (#204632) | small |
| 9 | **Canonical cache key across serving tiers** | prefix caching with offload (LMCache, Mooncake) | keeps cache hits that cut agent cost 41-80% | 10+ missing-key bugs in 5 months; CVEs; "mango" answered "apple" | small |
| 10 | **Verified CubeVS (eBPF sandbox network)** | agent sandbox isolation and egress | policy updates in microseconds with flat maps | pooled TAP reuse leaked the next sandbox's traffic | ~3-5k lines (exists; prove it) |
| 11 | **Executable tool-call format specs + conformance oracle** | tool-calling accuracy across providers | (correctness only) | vendor accuracy 76-87% vs 100%; ~58 of 84 recent vLLM tool bugs silent | small |
| 12 | **COBOL decimal-semantics gate** | mainframe migration vendors | unlocks migrations (cost) | tests caught 0 of the planted rounding defects | small |

**Quick wins (days, not projects):** veRL's default code scorer accepts 3 reward hacks; possible identical Python random state across E2B sandboxes after snapshot restore (untested).

## Previous pick: microVM sandbox engine
**A purpose-built microVM engine for RL environments and AI-agent sandboxes, with a small proven core.**

- **Demand is proven:** Kimi K3's RL used 51.2M sandboxes ([report](https://github.com/MoonshotAI/Kimi-K3)); DeepSeek's DSec runs 380k concurrent sandboxes and needs more than 5,000 creates per second ([arXiv 2609.22978](https://arxiv.org/abs/2609.22978)).
- **The VM monitor is not the bottleneck.** The leaders lose time in host plumbing and memory handling:

| Shortfall | Number today | Source |
|---|---|---|
| Host namespace lock under concurrency | 100 ms -> 1,063 ms at 100 concurrent creates | [E2B runtime #3012](https://github.com/e2b-dev/runtime/issues/3012) |
| udev storms on network setup | pause 0.94 -> 1.6 s, resume 0.66 -> 1.5 s | [AgentENV #312](https://github.com/kvcache-ai/AgentENV/issues/312) |
| Create rate decays as a node ages | ~460 -> ~200 per second | [AgentENV #260](https://github.com/kvcache-ai/AgentENV/issues/260) |
| Pausing 30 VMs at once | p95 4.0 s vs 0.26 s for one | [AgentENV #506](https://github.com/kvcache-ai/AgentENV/issues/506) |
| Fork copies changed memory up front | 382 ms + 0.67 ms per changed MiB | [Gensee](https://gensee.ai/blogs/inside-agentenv-dirty-memory-microvm-fork.html) |
| Memory per sandbox | 800 microVMs vs 3,200 containers per node | DSec |
| Correctness bugs | stale page cache served as guest memory; fork memory and disk from different instants; no entropy reseed; writes never flushed | AgentENV [#302](https://github.com/kvcache-ai/AgentENV/issues/302), [#557](https://github.com/kvcache-ai/AgentENV/issues/557), [#33](https://github.com/kvcache-ai/AgentENV/issues/33), [#495](https://github.com/kvcache-ai/AgentENV/issues/495) |
| Containers instead of VMs | kernel panics and XFS corruption | DSec, Kimi K3 |

- **Across 70+ incidents from 2024-2026, the most common failure is reusing a shared resource (pages, buffers, caches, the host page cache) without an owner tag.** The engine's core guarantee targets exactly that.

**What to build (sizes are estimates):**
1. **Memory engine (~5-10k lines):** fork that shares page tables instead of copying memory; pause that saves only what changed; read-only template pages shared across VMs; memory reclaimed while VMs run.
2. **Host plumbing (~3-5k lines):** pre-built network/cgroup slots or no host namespaces at all; no udev; disks served inside the VM monitor, so the host never mounts guest filesystems.
3. **Proven core (~3-6k lines):** a page is never writable by two tenants and is zeroed before reuse; a fork's memory, disk and devices come from one instant with fresh randomness; host resources are bounded; flushes are honored; a hostile guest cannot crash the host through virtio.

**Targets per node:** at least 500 creates per second with a flat p99 of 100 ms; fork in 50 ms plus 0.05 ms per changed MiB; a pause cohort within 1.5x of a single pause; 10 MiB or less of private memory per idle VM; 3,200+ VMs per node (container density with VM isolation).

**Who adopts:** AgentENV (its open issues map directly onto this), and through its E2B-compatible API, RL frameworks such as verl and SkyRL. **Main risk:** teams fix narrow bugs quickly, so the engine must be about 10x better on fork, pause and idle memory at the same time.

**Runner-ups:**
- **Bitwise-identical logprobs between RL rollout and training engines.** The harm is measured (AIME24 2.2% without it vs 36.7% with it on one MoE model, [Unimatch](https://arxiv.org/abs/2611.37869)), but leaders are closing the gap fast; only the FP8/FP4 + different-parallelism + Blackwell/AMD + verified slice is open.
- **Verified content-addressed model-weight downloads.** Hugging Face's Xet downloader reported success with the right size but wrong bytes for about 9% of files at 24 workers ([xet-core #604](https://github.com/huggingface/xet-core/issues/604)).

## Earlier findings
## TL;DR (earlier version)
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
