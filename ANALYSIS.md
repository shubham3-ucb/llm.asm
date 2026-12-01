# llm.asm: where the speed really comes from

> Independent analysis of [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) at commit `31ec3af`, written 2026-12-01.
> Method: read the README numbers and the source code of llm.asm and of llama.cpp (commit `ce94c09`).
> Nothing was built or benchmarked, so every speed number below is the author's own. Not affiliated with the author.

## TL;DR

| Question | Answer |
|---|---|
| What is it? | Qwen3-0.6B inference in 15 KB of hand-written x86-64 NASM, plus a 27 KB bootable OS that runs it without Linux. |
| Faster than llama.cpp? | **Decode: yes, +18% to +36%** (Qwen3-0.6B Q8_0, AMD EPYC 7642). **Prefill: no, 2x to 7x slower.** |
| Is the speed from assembly? | **No.** Almost all of it comes from design choices that C could copy. |
| Is the bare-metal +10% from removing the OS? | **No.** It comes from 2 MiB huge pages, which Linux can also use. |
| Is it correct? | **Tested, not proven.** 64/64 greedy tokens match PyTorch FP32 on one prompt, and output is identical at 1 to 40 threads. |

## 1. What it is

| Part | Binary size | Reported result |
|---|---|---|
| 01 Qwen3-0.6B Linux ELF | 15,064 B | 126.8 tok/s decode at 40 threads |
| 02 Bootable OS | 27,164 B | Boots in 74 to 94 ms; 134.9 tok/s as a KVM guest (16 vCPU) |
| 03 Mini-GPT trainer | 33,872 B | 27,662 tok/s; gradients match PyTorch |
| 04 Ring -1 hypervisor | 75,424 B | MiniCPM5-2B kernel-fault patcher |
| 05 eBPF LSM | 21.3 KB | Passes the Linux 6.12 eBPF verifier |
| 06 Zero-app OS | 115,160 B | MiniCPM5-2B on bare metal |

## 2. The benchmark, as reported

Qwen3-0.6B Q8_0, AMD EPYC 7642, 34-token prompt, 64 generated tokens, 3-run mean. Decode in tok/s:

| Threads | llama.cpp | llm.asm | Gain |
|---:|---:|---:|---:|
| 1 | 16.63 | 20.70 | +24.5% |
| 4 | 51.08 | 69.24 | +35.6% |
| 8 | 80.79 | 103.64 | +28.3% |
| 16 | 103.03 | 121.86 | +18.3% |
| 40 | 105.08 | 125.86 | +19.8% |

Prefill (1 to 40 threads): llama.cpp **56 to 1113 tok/s**, llm.asm **26.7 to 160.8 tok/s**.

## 3. Where the decode gain comes from

| Cause | llm.asm | llama.cpp | Needs assembly? |
|---|---|---|---|
| Memory layout | Each row's int8 values are contiguous and 64-byte aligned, with the scales after them ([matmul.asm](shared/matmul.asm#L283-L330)) | 34-byte `block_q8_0` blocks: 15 of 32 (47%) of the 32-byte loads cross a cache line | No |
| Parallel sums | 4 independent accumulators (`ymm0` to `ymm3`) | 1 accumulator in the AVX2 `ggml_vec_dot_q8_0_q8_0` loop, so each FMA waits for the previous one | No |
| Scale conversion | 4 fp16 scales at once with `vcvtph2ps` ([matmul.asm](shared/matmul.asm#L483-L498)) | fp16 to fp32 through a 256 KB lookup table (`ggml_table_f32_f16`), per block | No |
| Prefetch | Explicit, about one row ahead | None in the dot-product loop | No (`_mm_prefetch`) |
| Thread syncs per token | 141 (5 per layer x 28 layers + LM head) ([transformer.asm](shared/transformer.asm#L777)) | About 600 to 850 (estimate: one barrier after each graph node) | No |
| Fused matmuls | Q, K and V as one matmul; gate and up as one | Separate matmuls | No |
| Thread wakeup | Spin up to 200,000 `pause`, then futex ([threads.asm](shared/threads.asm#L25)) | OpenMP or ggml threadpool barrier | No (C11 atomics) |

**Strongest evidence:** the author's own `FAST_Q8=0` kernel is also hand-written NASM, and it runs at **7.18 tok/s** on 1 thread, which is **2.3x slower than llama.cpp** (16.63). Changing the algorithm to `FAST_Q8=1` made it **2.88x faster in the same language**.

## 4. Prefill: why it is 2x to 7x slower

| | How prompt tokens are processed | Weight reads |
|---|---|---|
| llm.asm phase 01 | One at a time (matrix x vector) | All 643 MB of weights for every prompt token |
| llama.cpp | All at once (matrix x matrix) | 643 MB once, shared by the whole prompt |

So phase 01 reads a prompt at about the speed it writes an answer. This is a missing feature, not a limit of assembly: phase 06 batches 96 prompt tokens ([`PREFILL_B=96`](06-zero-app-os/src/zapp_llm.asm#L21)) and reports **277.6 tok/s prefill vs 37.6 tok/s decode**.

## 5. Bare-metal +10%

| Finding | Evidence |
|---|---|
| The OS maps all memory with 2 MiB pages | [boot.asm](02-baremetal-os/boot.asm#L112-L131) |
| Linux gets most of it back with no code change | The repo's own tip (issue #66): a huge-page tmpfs gives 6 to 9% on Linux, within about 1% of the bare-metal OS on that machine (Xeon Gold 5418Y) |
| Different environments | The bare-metal numbers are from a KVM guest; llama.cpp ran on the Linux host |

## 6. Phase 06: "pure NASM beats GCC -O3 by about 10%"

| Check | Finding |
|---|---|
| Is the C version in the repo? | No: there are 0 `.c` files in `06-zero-app-os`. |
| Was it only a language port? | Unknown. The NASM version also adds a prefix KV cache (the "142.8x" is cold vs warm cache, not C vs NASM). |
| Can the result be reproduced? | No script or data for the C baseline. |
| Verdict | The +9.6% decode and +11.6% prefill cannot be credited to the language. |

## 7. Is the llama.cpp comparison fair?

| Item | Status |
|---|---|
| Full-vocabulary logits every token | Same in both |
| 4 KB pages in the Linux runs | Same in both |
| Thread pinning | Neither pins threads |
| Work inside the timed decode loop | llm.asm includes argmax and the stdout write; llama-bench does no sampling (slightly favors llama.cpp) |
| llama.cpp commit, build flags, flash-attention setting, raw logs | Not documented |

## 8. What is genuinely good

- A complete LLM engine in 15 KB with zero dependencies, and an OS that boots into chat in under 0.1 s.
- Careful testing: exact greedy-token parity with PyTorch, and bit-identical output at every thread count.
- Sound design choices (aligned layout, parallel sums, fewer syncs, fused matmuls) that beat llama.cpp on a small model. These could be ported to llama.cpp in C.
- Clear docs with copy-paste commands.

## 9. Conclusion

| Claim | Verdict |
|---|---|
| Faster decode than llama.cpp | Reported +18 to +36% on Qwen3-0.6B. Plausible. Not shown for larger models. |
| The speed comes from assembly | Not supported. Design explains most or all of it. |
| Bare metal adds about 10% | Real, but it is huge pages, which Linux also has. |
| Pure NASM beats GCC -O3 by about 10% | Not verifiable: no C baseline in the repo. |
| Prefill | 2x to 7x slower than llama.cpp in phase 01, because prompt tokens are not batched. |
| Correctness | Tested on one 34-token prompt (64 output tokens). Not formally proven. |

## Method and limits

- llm.asm claims were checked against its source at `31ec3af`, with file links above. llama.cpp claims were checked against `ggml/src/ggml-cpu/arch/x86/quants.c` and `ggml/src/ggml-cpu/simd-mappings.h` at `ce94c09`.
- No code was built or run. All speed numbers are the author's.
- The llama.cpp sync count is an estimate from reading the code, not a measurement.
- The likely effect of model size is reasoning, not data: on larger models decode is closer to pure memory streaming, so fixed per-token overheads matter less.
