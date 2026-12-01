# Add-on: opportunities for small, proven, fast systems work

> Companion to [ANALYSIS.md](ANALYSIS.md). Updated 2026-12-01 after a much deeper search (gap analyses of today's leaders, two bug-news sweeps of 2024-2026 incidents, and independent reviews).

## TL;DR
- **Final pick: a small, proven KV-transfer session core for disaggregated LLM serving.** It targets real cross-user leaks (Cloudflare: 155 responses with other users' data) and measured speed gaps (61% and 68% lower time-to-first-token from layer overlap at 1K and 4K tokens; small transfers at 1.8-13.6% of link peak). Mooncake and vLLM have open RFCs asking for it.
- **Runner-up: a proven speculative-decoding acceptance sampler.** Its spec is one theorem, and vLLM and SGLang have open silent bugs that break it.
- Both are features that vLLM and SGLang already ship (TensorRT-LLM also ships speculative decoding).

## Final pick
**A small, proven KV-transfer session core for disaggregated LLM serving.** In disaggregated serving, "prefill" nodes process the prompt and send their saved attention state (the KV cache) to "decode" nodes that generate tokens. Three independent model reviews and our evidence put this at or near the top.

**Why it is the future:** disaggregated serving is going mainstream. vLLM ships NIXL, Mooncake and LMCache connectors; SGLang uses Mooncake, NIXL and MORI; llm-d tests vLLM with NIXL in CI; Cloudflare runs SGLang with Mooncake in production.

**Why (facts, with sources)**
- **Cross-user leak:** Cloudflare returned 155 responses containing other users' data (Aug 27 to Sep 9, 2026). Prefill sent 1 page and signalled "complete"; decode read all 8 reserved pages. The same bug had been filed two months earlier ([Cloudflare](https://blog.cloudflare.com/kv-cache-exposure-remediation/), [sglang#30233](https://github.com/sgl-project/sglang/issues/30233)).
- **Silent reuse:** In default configurations from v0.4 to v0.5.21, SGLang freed memory slots while direct network transfers (RDMA writes) were still arriving.
- **Bug census (ours):** 56 more bugs across vLLM, SGLang, NIXL, Mooncake and LMCache: 16 accepted incomplete data, 19 reused memory still in flight, 7 used the wrong identity. About 40 gave silent wrong output; about 49 are open.
- **No proofs today:** we found no formal-verification code (TLA+, Kani or Verus) in NIXL, Mooncake or LMCache.
- **Measured speed gaps:**
  - Sending each layer as soon as it is ready (layer-by-layer overlap) is missing in vLLM's NIXL and Mooncake connectors and in SGLang's main branch. An SGLang pull request for it measured 61%, 68% and 14% lower time-to-first-token at 1K, 4K and 16K tokens, and was closed without being merged.
  - Small transfers use only 1.8-13.6% of peak network bandwidth ([KVDirect](https://arxiv.org/abs/2501.14743)). In one vLLM case, 96k small transfer descriptors took 108.7 ms versus 36.4 ms when combined ([vllm#63006](https://github.com/vllm-project/vllm/issues/63006)).
  - Polling for completion once per engine step costs 9-25 ms versus 1.7-3.5 ms when polled every 1 ms ([vllm#61638](https://github.com/vllm-project/vllm/issues/61638)).
  - On a healthy RDMA path with large blocks, transfer is about 2% of time-to-first-token (same vLLM issue).
- **Upstream projects already ask for it:** Mooncake's open design proposal (RFC) "Fenced Transfer Sessions" ([#5182](https://github.com/kvcache-ai/Mooncake/issues/5182), which the RFC itself sizes at about 2,100 lines) and vLLM's block-generation RFC ([#62810](https://github.com/vllm-project/vllm/issues/62810)). Cloudflare's page-tag prototype cost under 1% throughput.

**What to build**
- Every KV page carries a (block, generation, request) tag, checked when a write completes and on every read.
- A transfer counts as complete only when every reserved page has arrived.
- A page is freed only after a positive "no writes left" signal (fencing, not timers).
- Each peer is isolated, so one stuck peer cannot stall the others.
- In the same core: coalesced transfers, layer-by-layer overlap, fast completion notification.
- **Proof:** a TLA+ model of the protocol, plus Verus proofs of the implementation. What the network card does after an error is written down as an explicit assumption.
- **Design idea (not yet tested):** build the ownership logic as one reusable, generation-tagged slot pool with fencing, proven once, so it can later be applied to similar components.

## Runner-up: speculative-decoding acceptance sampler
- **What it is:** the small component in speculative decoding that decides which proposed draft tokens to keep. Its specification is one theorem: the output follows the target model's exact probability distribution.
- **Why it is the future:** speculative decoding is built into vLLM, SGLang and TensorRT-LLM, and EAGLE-3 reports up to 6.5x lower latency ([arXiv 2503.01840](https://arxiv.org/abs/2503.01840)).
- **Silent bugs:**
  - When output was constrained by a grammar, rejected drafts were resampled the wrong way and the answer distribution shifted (chi-square p = 1.4e-9) ([vllm#60451](https://github.com/vllm-project/vllm/issues/60451)).
  - Random draws were reused across rounds ([vllm#61114](https://github.com/vllm-project/vllm/issues/61114)).
  - Token 0 comes out with probability 0.538 instead of 0.0485 (open) ([sglang#43725](https://github.com/sgl-project/sglang/issues/43725)).
  - `min_tokens` changes greedy output (open) ([vllm#61115](https://github.com/vllm-project/vllm/issues/61115)).
- **Speed:** one sampler bug halved decode speed ([sglang#42568](https://github.com/sgl-project/sglang/issues/42568)).
- **Size and demand:** the current sampler files are about 52 KB (vLLM) and 39 KB (SGLang); two vLLM RFCs ask for this check ([#62818](https://github.com/vllm-project/vllm/issues/62818), [#70780](https://github.com/vllm-project/vllm/issues/70780)).

## Other strong targets (all evidence-backed)
| Idea | Use case | Evidence |
|---|---|---|
| Layered snapshot engine (LSMT, overlaybd) | RL and agent sandboxes | AgentENV open bugs: failed pause deletes a live layer ([#391](https://github.com/kvcache-ai/AgentENV/issues/391)); malformed index trusted ([#97](https://github.com/kvcache-ai/AgentENV/issues/97)); pause writes about 1x guest RAM ([#506](https://github.com/kvcache-ai/AgentENV/issues/506)) |
| MicroVM sandbox memory engine | RL and agent platforms | fork costs 382 ms + 0.67 ms per changed MiB (Gensee); 800 microVMs vs 3,200 containers per node (DeepSeek DSec) |
| CPython free-threading ARM ordering checker | Python on ARM | a pull request relaxing memory ordering measured up to 16% on ARM and was closed with "I can't prove this is safe" ([#156135](https://github.com/python/cpython/pull/156135)); a real ARM memory-ordering bug ([gh-162398](https://github.com/python/cpython/issues/162398)) |
| glibc `strtod` (text-to-number) fast path | data tools | measured 3.7x per call, 1.3-1.45x end to end in gawk and perl |
| Verified model-weight download cache | model distribution | HF Xet reported success with wrong bytes for about 9% of files at 24 workers ([xet-core#604](https://github.com/huggingface/xet-core/issues/604)) |
| Atomic checkpoint commit | training | PyTorch can silently load a mix of two saves (pytorch#204632) |
| Canonical cache key across tiers | prefix caching | 10+ missing-key bugs in 5 months (vLLM RFC #53194) |
| Verified CubeVS (eBPF sandbox network) | sandbox isolation | a pooled network device leaked the next sandbox's traffic (CubeSandbox #1924) |
| Tool-call format specs and tests | tool-calling accuracy | vendor accuracy 76-87% vs 100% ([K2-Vendor-Verifier](https://github.com/MoonshotAI/K2-Vendor-Verifier)) |
| COBOL decimal-semantics checker | mainframe migration | a test gate caught 0 of the planted rounding defects ([arXiv 2610.27272](https://arxiv.org/abs/2610.27272)) |

## Checked and dropped
- **RL weight sync:** fast transfer is already handled by several systems (Moonshot checkpoint-engine, SGLang RDMA P2P, TensorHub, NCCL M2N). Of 99 weight-sync bugs we found, 42 are the torn-update or version kind a small core could address; the largest group (35) is stale per-model derived state outside such a core. The model reviews ranked it high; our evidence does not.
- **GPU caching allocator:** in the bugs we reviewed, most silent corruption came from callers missing a stream sync (for example vLLM #62555), and maintainers rejected use tracking in the allocator (PyTorch RFC #181191).
- **Vector-index deletes:** the bugs we found were ordering and recall problems (for example Qdrant #10547, Weaviate #13686), which a small proof cannot cover.

## Leads not yet checked (suggested by model reviews)
- A model-checked protocol for small-message all-reduce and DeepEP low-latency buffers.
- A verifier for asynchronous GPU pipelines on Hopper and Blackwell chips (mbarrier, TMA, WGMMA).
- A memory-block manager for paged KV caches combined with state-space models.
- Multi-LoRA slot ownership.
- A buffer-reuse validator for AI compilers.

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
