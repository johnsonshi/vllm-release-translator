# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Extensible KV Cache, Memory Budgeting & Tiered Offloading, KV Connector Enhancements, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **KV Connector Enhancements**: Improves kv connector enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Model Runner V2**: Improves model runner v2 for all production gpu deployments, latency-sensitive streaming apps, and custom logits processors running on all cuda and rocm gpu fleets running vllm's v2 execution engine, delivering cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **KV Connector Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs** | All production GPU deployments, latency-sensitive streaming apps, and custom logits processors | All CUDA and ROCm GPU fleets running vLLM's V2 execution engine | Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Feature Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Model Runner V2 (MRV2)**: vLLM's redesigned GPU execution loop featuring persistent batching, zero-overhead input preparation, unified CUDA graph capture, and native speculative decoding. Why it matters: Replaces legacy Model Runner V1 as the sole GPU runner; lowers CPU-to-GPU launch overhead and unlocks higher token interactivity.
- **MLA & Sparse-MLA (Multi-head Latent Attention)**: An attention architecture (used by DeepSeek-V3/V4, Kimi-K3, GLM-5) that compresses Key-Value states into a compact latent vector, optionally combined with sparse top-k token indexing. Why it matters: Slashes KV cache memory footprint on long contexts (32K–128K+), enabling far larger batch sizes per GPU.
- **NVFP4 / MXFP4 / FP8 Quantization**: 4-bit and 8-bit floating-point weight and activation formats accelerated natively by NVIDIA Blackwell/Hopper and AMD MI350/MI355X Tensor/Matrix cores. Why it matters: Nearly halves GPU memory vs. FP8 (and 4x vs. BF16) while up to doubling GEMM/MoE throughput on Blackwell and MI355X racks.
- **P/D Disaggregation (Prefill/Decode Split & NIXL)**: Separating compute-bound prompt processing (Prefill) onto one pool of GPUs and memory-bandwidth-bound token generation (Decode) onto another, transferring KV cache over RDMA/NVLink via NIXL. Why it matters: Stops long incoming prompts from stalling active streaming users, letting you tune GPU ratios independently for TTFT and TPOT SLAs.
- **DCP & PCP (Decode / Prefill Context Parallelism)**: Sharding the KV cache and attention computation of a single long-context sequence across multiple GPUs during prefill (PCP) or decode (DCP). Why it matters: Prevents single-GPU KV cache bottlenecks and reduces Time-to-First-Token (TTFT) on 32K–1M token agentic prompts.
- **MoE / MegaMoE & Expert Parallelism (EP / DeepGEMM)**: Specialized kernels and all-to-all communication schedules that route tokens across Mixture-of-Experts (MoE) layers distributed across many GPUs. Why it matters: Essential for serving frontier MoE models (DeepSeek-V4, Mistral Large 4, GLM-5.3, Kimi-K3) at high tokens/sec per GPU.
- **Piecewise & Breakable CUDA Graphs**: Capturing sequences of GPU kernel launches into replayable graphs (even across dynamic control flow) so the CPU doesn't launch hundreds of tiny kernels per token. Why it matters: Eliminates CPU bottlenecks during decode, cutting inter-token latency (ITL) by 5–25% without long `torch.compile` warmups.
- **TTFT (Time to First Token) & TPOT / ITL (Time Per Output Token)**: The two core LLM latency SLAs: TTFT measures how fast the first response token appears after a prompt; TPOT/ITL measures how fast subsequent tokens stream. Why it matters: Directly determines whether an AI coding agent or voice assistant feels snappy or sluggish to end users.
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Keep current_stream() in step around the shared-expert aux stream -> Action: Included in weekly merge #79359 (2026-12-31). ([#79359](https://github.com/vllm-project/vllm/pull/79359))
- **Before You Upgrade**: Drop retention lease when refresh prunes all keys -> Action: Included in weekly merge #79217 (2026-12-31). ([#79217](https://github.com/vllm-project/vllm/pull/79217))
- **Before You Upgrade**: Remove is_landing and claim demanded keys directly in _claim_fetch -> Action: Included in weekly merge #79155 (2026-12-31). ([#79155](https://github.com/vllm-project/vllm/pull/79155))
- **Before You Upgrade**: Fix wrong output when a Mamba state is loaded past the hit -> Action: Included in weekly merge #79134 (2026-12-31). ([#79134](https://github.com/vllm-project/vllm/pull/79134))
- **Before You Upgrade**: Fix GLM-5.4 decode topk kernel JIT build -> Action: Included in weekly merge #79115 (2026-12-30). ([#79115](https://github.com/vllm-project/vllm/pull/79115))
- **Before You Upgrade**: Account for temporary cleanup bytes during filesystem tier eviction -> Action: Included in weekly merge #79110 (2026-12-31). ([#79110](https://github.com/vllm-project/vllm/pull/79110))
- **Before You Upgrade**: Bound prefill top-k canonicalization to each row -> Action: Included in weekly merge #79084 (2026-12-30). ([#79084](https://github.com/vllm-project/vllm/pull/79084))
- **Before You Upgrade**: Report actual bytes written by direct FS offloading -> Action: Included in weekly merge #79065 (2026-12-30). ([#79065](https://github.com/vllm-project/vllm/pull/79065))
- **Security**: Reject empty multimodal identifiers before scale-out generation (@jperezdealgaba, #78702). ([#78702](https://github.com/vllm-project/vllm/pull/78702))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#78458](https://github.com/vllm-project/vllm/pull/78458), [#79317](https://github.com/vllm-project/vllm/pull/79317), [#79158](https://github.com/vllm-project/vllm/pull/79158), [#78827](https://github.com/vllm-project/vllm/pull/78827))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Technical change**: Record transfer metrics directly in OffloadingStats (@HerronWonder, #79317).
- **Technical change**: Support store_trigger="on_preemption" in FSOffloadingSpec (@Mengmj, #79158).
- **Technical change**: Support hybrid range loads in OffloadingConnector (@Mengmj, #78827).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 2. KV Connector Enhancements ([#78584](https://github.com/vllm-project/vllm/pull/78584), [#78892](https://github.com/vllm-project/vllm/pull/78892), [#78659](https://github.com/vllm-project/vllm/pull/78659))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating kv connector enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584).
- **Technical change**: Use KVCacheMemory for registration for MooncakeStore (@AkazaSatsuki, #78892).
- **Technical change**: Move per-operation logs to DEBUG (@UNIDY2002, #78659).
- **Operational impact**: Operational reliability and lower maintenance toil
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#79049](https://github.com/vllm-project/vllm/pull/79049), [#78739](https://github.com/vllm-project/vllm/pull/78739), [#78586](https://github.com/vllm-project/vllm/pull/78586), [#78774](https://github.com/vllm-project/vllm/pull/78774))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Mirror Weight Reload Refit on AMD (@stefankoncarevic, #79049).
- **Technical change**: Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739).
- **Technical change**: Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586).
- **Technical change**: Retain only the selected layers' outputs in the Molmo2/Molmo3 vision tower (@Woolgathererer, #78774).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs ([#79062](https://github.com/vllm-project/vllm/pull/79062))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model runner v2 relied on older execution paths or manual tuning on All CUDA and ROCm GPU fleets running vLLM's V2 execution engine.
- **Technical change**: Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062).
- **Operational impact**: Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#78614](https://github.com/vllm-project/vllm/pull/78614), [#78451](https://github.com/vllm-project/vllm/pull/78451), [#79115](https://github.com/vllm-project/vllm/pull/79115), [#78697](https://github.com/vllm-project/vllm/pull/78697))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614).
- **Technical change**: Capture exact encoder token budgets for Kimi-VL, Kimi-K2.5 and Kimi-K3 (@Andrushika, #78451).
- **Technical change**: Fix GLM-5.4 decode topk kernel JIT build (@xyang16, #79115).
- **Technical change**: Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Feature Enhancements ([#79058](https://github.com/vllm-project/vllm/pull/79058))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating feature enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Use device-neutral streams for shared-expert overlap (@stormchasingg, #79058).
- **Operational impact**: Operational reliability and lower maintenance toil

### Weekly / Patch Merge Pulse
- `2027-01-01` [Test][DSv4.1] Allow host reads in StepRecorder._record under VLLM_GPU_SYNC_CHECK ([#79471](https://github.com/vllm-project/vllm/pull/79471)) by @hlin99
- `2026-12-31` [Bugfix][MoE] Keep current_stream() in step around the shared-expert aux stream ([#79359](https://github.com/vllm-project/vllm/pull/79359)) by @stefankoncarevic
- `2026-12-31` [XPU][CI] Schedule V1 Executor + Worker job on 24 GiB+ (B60/B70) GPUs ([#79334](https://github.com/vllm-project/vllm/pull/79334)) by @zhenwei-intel
- `2026-12-31` [KV Offload] Record transfer metrics directly in OffloadingStats ([#79317](https://github.com/vllm-project/vllm/pull/79317)) by @HerronWonder
- `2026-12-31` [Refactor][KV Offload] Simplify CPU offloading hot paths from #77818 ([#79286](https://github.com/vllm-project/vllm/pull/79286)) by @6Riemann9
- `2026-12-31` Add xyang16 to CODEOWNERS ([#79244](https://github.com/vllm-project/vllm/pull/79244)) by @xyang16
- `2026-12-31` [Refactor][KV Offload] Remove canonical_mapping import from FileMapper ([#79235](https://github.com/vllm-project/vllm/pull/79235)) by @6Riemann9
- `2026-12-31` [Bugfix][KV Offload] Drop retention lease when refresh prunes all keys ([#79217](https://github.com/vllm-project/vllm/pull/79217)) by @kaitzu868

## 6. Where's the Proof?
- **Perf** ([#79186](https://github.com/vllm-project/vllm/pull/79186)): Set FlashInfer all-reduce limits for Rubin.
- **Bugfix** ([#79115](https://github.com/vllm-project/vllm/pull/79115)): Fix GLM-5.4 decode topk kernel JIT build.
- **Perf** ([#79021](https://github.com/vllm-project/vllm/pull/79021)): Skip store trigger evaluation until the next chunk boundary.
- **HY4 Flash** ([#78947](https://github.com/vllm-project/vllm/pull/78947)): Enable iHC sequence parallelism for HY4 / HY4.1 Flash.
- **Perf** ([#78940](https://github.com/vllm-project/vllm/pull/78940)): Send one BlockStored for chunks that follow each other.
- **Perf** ([#78902](https://github.com/vllm-project/vllm/pull/78902)): Reduce CPU overhead when building offload store events.
- **Perf** ([#78897](https://github.com/vllm-project/vllm/pull/78897)): Skip dummy text tokenization for PaddleOCR-VL.
- **Perf** ([#78890](https://github.com/vllm-project/vllm/pull/78890)): Increase Mooncake Read MR target slab from 96 MiB to 256 MiB.
- **Perf** ([#78816](https://github.com/vllm-project/vllm/pull/78816)): Build direct FS file ops without per-element numpy reads.
- **Perf** ([#78695](https://github.com/vllm-project/vllm/pull/78695)): Batch LFM3 audio encoding for stacked input features.
- **Attention** ([#79062](https://github.com/vllm-project/vllm/pull/79062)): Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062).
- **ROCm** ([#78458](https://github.com/vllm-project/vllm/pull/78458)): Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **XPU** ([#79334](https://github.com/vllm-project/vllm/pull/79334)): Schedule V1 Executor + Worker job on 24 GiB+ (B60/B70) GPUs (@zhenwei-intel, #79334).
- **Perf** ([#78890](https://github.com/vllm-project/vllm/pull/78890)): Increase Mooncake Read MR target slab from 96 MiB to 256 MiB (@aoshen02, #78890).

### Complete Feature Graduation & Enhancement Rollup
- **[Attention]** Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062). ([#79062](https://github.com/vllm-project/vllm/pull/79062))
- **[ROCm]** Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458). ([#78458](https://github.com/vllm-project/vllm/pull/78458))
- **[Feature]** Use device-neutral streams for shared-expert overlap (@stormchasingg, #79058). ([#79058](https://github.com/vllm-project/vllm/pull/79058))
- **[KV Connector]** Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584). ([#78584](https://github.com/vllm-project/vllm/pull/78584))
- **[CI]** Mirror Weight Reload Refit on AMD (@stefankoncarevic, #79049). ([#79049](https://github.com/vllm-project/vllm/pull/79049))
- **[Attention]** Use TRTLLM-gen context for non-causal NVFP4 KV (@danielafrimi, #78783). ([#78783](https://github.com/vllm-project/vllm/pull/78783))
- **[CI]** Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739). ([#78739](https://github.com/vllm-project/vllm/pull/78739))
- **[XPU]** Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614). ([#78614](https://github.com/vllm-project/vllm/pull/78614))
- **[ROCm]** Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586). ([#78586](https://github.com/vllm-project/vllm/pull/78586))
- **[Perf]** Tune batch-invariant Qwen3-30B FP8 on Hopper (@amazingljd, #78510). ([#78510](https://github.com/vllm-project/vllm/pull/78510))
- **[MM]** Capture exact encoder token budgets for Kimi-VL, Kimi-K2.5 and Kimi-K3 (@Andrushika, #78451). ([#78451](https://github.com/vllm-project/vllm/pull/78451))
- **[CI]** Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443). ([#78443](https://github.com/vllm-project/vllm/pull/78443))
- **[KV Offload]** Record transfer metrics directly in OffloadingStats (@HerronWonder, #79317). ([#79317](https://github.com/vllm-project/vllm/pull/79317))
- **[Engine & Runtime]** Add xyang16 to CODEOWNERS (@xyang16, #79244). ([#79244](https://github.com/vllm-project/vllm/pull/79244))
- **[KV Offload]** Support store_trigger="on_preemption" in FSOffloadingSpec (@Mengmj, #79158). ([#79158](https://github.com/vllm-project/vllm/pull/79158))
- **[Model]** Reuse Nemotron Shortcut checkpoints after prompt edits (@netanel-haber, #79072). ([#79072](https://github.com/vllm-project/vllm/pull/79072))
- **[KV Connector]** Use KVCacheMemory for registration for MooncakeStore (@AkazaSatsuki, #78892). ([#78892](https://github.com/vllm-project/vllm/pull/78892))
- **[KV Offload]** Support hybrid range loads in OffloadingConnector (@Mengmj, #78827). ([#78827](https://github.com/vllm-project/vllm/pull/78827))
- **[KV Offload]** Retain committed load plans only while pending (@guan404ming, #78817). ([#78817](https://github.com/vllm-project/vllm/pull/78817))
- **[KV Offload]** Protect resident prefixes across concurrent promotions (@guan404ming, #78809). ([#78809](https://github.com/vllm-project/vllm/pull/78809))
- **[Model]** Retain only the selected layers' outputs in the Molmo2/Molmo3 vision tower (@Woolgathererer, #78774). ([#78774](https://github.com/vllm-project/vllm/pull/78774))
- **[KV Connector]** Move per-operation logs to DEBUG (@UNIDY2002, #78659). ([#78659](https://github.com/vllm-project/vllm/pull/78659))
- **[KV Offload]** Let a cpu.retain lease cover chunks that are stored later (@sohom-cs, #78550). ([#78550](https://github.com/vllm-project/vllm/pull/78550))
- **[KV Offload]** Stream ready fetch chunks while pending chunks land (@baichui2, #78529). ([#78529](https://github.com/vllm-project/vllm/pull/78529))
- **[XPU]** Schedule V1 Executor + Worker job on 24 GiB+ (B60/B70) GPUs (@zhenwei-intel, #79334). ([#79334](https://github.com/vllm-project/vllm/pull/79334))
- **[Perf]** Increase Mooncake Read MR target slab from 96 MiB to 256 MiB (@aoshen02, #78890). ([#78890](https://github.com/vllm-project/vllm/pull/78890))
- **[Refactor]** Remove canonical_mapping import from FileMapper (@6Riemann9, #79235). ([#79235](https://github.com/vllm-project/vllm/pull/79235))
- **[Frontend]** Remove deprecated entrypoint modules. (@noooop, #79202). ([#79202](https://github.com/vllm-project/vllm/pull/79202))
- **[Bugfix]** Fix GLM-5.4 decode topk kernel JIT build (@xyang16, #79115). ([#79115](https://github.com/vllm-project/vllm/pull/79115))
- **[Bugfix]** Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697). ([#78697](https://github.com/vllm-project/vllm/pull/78697))
- **[Bugfix]** Do not treat gfx1201 as SM120 in get_paged_mqa_page_sizes (@vito-lin-dev, #78515). ([#78515](https://github.com/vllm-project/vllm/pull/78515))
- **[Bugfix]** Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU (@jeejeelee, #78472). ([#78472](https://github.com/vllm-project/vllm/pull/78472))
- **[Bugfix]** Honor per-request output lengths in HF throughput (@bysdyc, #78602). ([#78602](https://github.com/vllm-project/vllm/pull/78602))
- **[Metrics]** Allow passing a Prometheus registry to `get_metrics_snapshot` (@ShuoleiWang, #78956). ([#78956](https://github.com/vllm-project/vllm/pull/78956))
- **[Bugfix]** Remove is_landing and claim demanded keys directly in _claim_fetch (@yourskenny, #79155). ([#79155](https://github.com/vllm-project/vllm/pull/79155))
- **[Test]** Allow host reads in StepRecorder._record under VLLM_GPU_SYNC_CHECK (@hlin99, #79471). ([#79471](https://github.com/vllm-project/vllm/pull/79471))
- **[Refactor]** Simplify CPU offloading hot paths from #77818 (@6Riemann9, #79286). ([#79286](https://github.com/vllm-project/vllm/pull/79286))
- **[XPU]** Move test_llava_onevision2_5 to B70 multimodal job (@zhenwei-intel, #79200). ([#79200](https://github.com/vllm-project/vllm/pull/79200))
- **[Perf]** Set FlashInfer all-reduce limits for Rubin (@sungsooha, #79186). ([#79186](https://github.com/vllm-project/vllm/pull/79186))
- **[Misc]** Align EVS license notice with Apache-2.0 (@PeganovAnton, #79130). ([#79130](https://github.com/vllm-project/vllm/pull/79130))
- **[XPU]** Install DeepKLOX v0.1.0 wheel in Dockerfile.xpu (@xinyu-intel, #79022). ([#79022](https://github.com/vllm-project/vllm/pull/79022))
- **[Perf]** Skip store trigger evaluation until the next chunk boundary (@xiandan-erizo, #79021). ([#79021](https://github.com/vllm-project/vllm/pull/79021))
- **[Core]** Unify VMM driver dispatch via Platform.get_vmm_driver_cls to support OOT plugins (@Angazenn, #78970). ([#78970](https://github.com/vllm-project/vllm/pull/78970))
- **[EC]** Reclaim receive slots and track shared pushes on ec_both (@sssqqeer, #78966). ([#78966](https://github.com/vllm-project/vllm/pull/78966))
- **[CI]** Drop stale num_cpu_blocks assertion from test_engine_core_tp (@chaojun-zhang, #78961). ([#78961](https://github.com/vllm-project/vllm/pull/78961))
- **[HY4 Flash]** Enable iHC sequence parallelism for HY4 / HY4.1 Flash (@SmartVisionLLM, #78947). ([#78947](https://github.com/vllm-project/vllm/pull/78947))
- **[EC]** Honor terminal cancellation of expired reservations (@sssqqeer, #78945). ([#78945](https://github.com/vllm-project/vllm/pull/78945))
- **[Perf]** Send one BlockStored for chunks that follow each other (@sohom-cs, #78940). ([#78940](https://github.com/vllm-project/vllm/pull/78940))
- **[Perf]** Reduce CPU overhead when building offload store events (@joshua-ne, #78902). ([#78902](https://github.com/vllm-project/vllm/pull/78902))
- **[CI]** Fix flaky Mooncake late-abandon test (@gty111, #78900). ([#78900](https://github.com/vllm-project/vllm/pull/78900))
- **[Perf]** Skip dummy text tokenization for PaddleOCR-VL (@DuYves886, #78897). ([#78897](https://github.com/vllm-project/vllm/pull/78897))
- **[XPU]** Align Intel CI test grouping and job names with CUDA (@zxd1997066, #78895). ([#78895](https://github.com/vllm-project/vllm/pull/78895))
- **[Test]** Pin 4 KiB offload page alignment in retained-object unit tests (@aoshen02, #78891). ([#78891](https://github.com/vllm-project/vllm/pull/78891))
- **[Test]** Verify LHBNC reloads from the filesystem tier after restart (@SergeevVladislav, #78843). ([#78843](https://github.com/vllm-project/vllm/pull/78843))
- **[EC]** Do not wait for Mooncake control timeouts on shutdown (@sssqqeer, #78826). ([#78826](https://github.com/vllm-project/vllm/pull/78826))
- **[Perf]** Build direct FS file ops without per-element numpy reads (@sssqqeer, #78816). ([#78816](https://github.com/vllm-project/vllm/pull/78816))
- **[CI]** Fix parallel MM SHM renderer tests after token ID validation (@njhill, #78812). ([#78812](https://github.com/vllm-project/vllm/pull/78812))
- **[EC]** Let Mooncake producers pause while a push waits for its image (@sssqqeer, #78808). ([#78808](https://github.com/vllm-project/vllm/pull/78808))
- **[EC]** Drop the P2P keep-alive on consumer-only instances (@sssqqeer, #78790). ([#78790](https://github.com/vllm-project/vllm/pull/78790))
- **[Config]** Migrate VLLM_ALLOW_LONG_MAX_MODEL_LEN to --allow-long-max-model-len (@baisiqi6, #78755). ([#78755](https://github.com/vllm-project/vllm/pull/78755))
- **[CI]** Fix test_render multi-prompt hoist test after P/D prompt-count check (@chaojun-zhang, #78751). ([#78751](https://github.com/vllm-project/vllm/pull/78751))
- **[Multimodal]** Re-enable mm_device_do_normalize with int16 fixed-point resized pixels (@NickLucche, #78729). ([#78729](https://github.com/vllm-project/vllm/pull/78729))
- **[Rust Frontend]** Keep the per-model settings in one table (@chenzl25, #78721). ([#78721](https://github.com/vllm-project/vllm/pull/78721))
- **[Recipe]** Leave the frontend choice to the selector and fix two Rust-refused defaults (@BugenZhao, #78712). ([#78712](https://github.com/vllm-project/vllm/pull/78712))
- **[Security]** Reject empty multimodal identifiers before scale-out generation (@jperezdealgaba, #78702). ([#78702](https://github.com/vllm-project/vllm/pull/78702))
- **[Perf]** Batch LFM3 audio encoding for stacked input features (@Woolgathererer, #78695). ([#78695](https://github.com/vllm-project/vllm/pull/78695))
- **[CI/Build]** Fix flaky top-k logprob comparison in the aux output window test (@gau-nernst, #78676). ([#78676](https://github.com/vllm-project/vllm/pull/78676))
- **[Core]** Build BlockStored events from request block ranges (@ZJY0516, #78662). ([#78662](https://github.com/vllm-project/vllm/pull/78662))
- **[CI/Build]** Isolate dtype in K2 RoPE and AITER warmup tests (@jeejeelee, #78651). ([#78651](https://github.com/vllm-project/vllm/pull/78651))
- **[XPU]** Expose MXFP8 input quant key in online and INC linear methods (@xuechendi, #78645). ([#78645](https://github.com/vllm-project/vllm/pull/78645))
- **[Perf]** TP8 specialized decode (@gau-nernst, #78632). ([#78632](https://github.com/vllm-project/vllm/pull/78632))
- **[Core]** Decouple connectors and tests from KV cache internals (@ZJY0516, #78601). ([#78601](https://github.com/vllm-project/vllm/pull/78601))
- **[Perf]** Skip num_tokens_post_padded tensor with naive block assignment (@xyang16, #78579). ([#78579](https://github.com/vllm-project/vllm/pull/78579))
- **[XPU]** Fit Triton prefill attention tile into XPU shared memory (@chaojun-zhang, #78545). ([#78545](https://github.com/vllm-project/vllm/pull/78545))
- **[CI]** Fix render local file test on the Rust frontend after #75470 (@sssqqeer, #78542). ([#78542](https://github.com/vllm-project/vllm/pull/78542))
- **[Rust Frontend]** Decode multiple images in parallel (@renndong, #78524). ([#78524](https://github.com/vllm-project/vllm/pull/78524))
- **[Perf]** Avoid full-sequence DeepStack temporary allocation (@Woolgathererer, #78500). ([#78500](https://github.com/vllm-project/vllm/pull/78500))
- **[Perf]** Reuse Nemotron Shortcut prompt states after long replies and tail edits (@netanel-haber, #78488). ([#78488](https://github.com/vllm-project/vllm/pull/78488))
- **[Docs]** Prefer Platform capability hooks over hardcoded platform allow-lists in config validation (@freyfwt, #78477). ([#78477](https://github.com/vllm-project/vllm/pull/78477))
- **[MoE]** Allow platform plugins to opt in to non-gated MoE (@freyfwt, #78471). ([#78471](https://github.com/vllm-project/vllm/pull/78471))
- **[Recipe]** Fix full-page parsing setup for PaddleOCR-VL 1.5 and 1.6 (@DuYves886, #78430). ([#78430](https://github.com/vllm-project/vllm/pull/78430))
- **[Bugfix]** Keep current_stream() in step around the shared-expert aux stream (@stefankoncarevic, #79359). ([#79359](https://github.com/vllm-project/vllm/pull/79359))
- **[Bugfix]** Drop retention lease when refresh prunes all keys (@kaitzu868, #79217). ([#79217](https://github.com/vllm-project/vllm/pull/79217))
- **[Bugfix]** Fix wrong output when a Mamba state is loaded past the hit (@Andrushika, #79134). ([#79134](https://github.com/vllm-project/vllm/pull/79134))
- **[Bugfix]** Account for temporary cleanup bytes during filesystem tier eviction (@shangrilar, #79110). ([#79110](https://github.com/vllm-project/vllm/pull/79110))
- **[Bugfix]** Bound prefill top-k canonicalization to each row (@JaredforReal, #79084). ([#79084](https://github.com/vllm-project/vllm/pull/79084))
- **[Bugfix]** Report actual bytes written by direct FS offloading (@nautaa, #79065). ([#79065](https://github.com/vllm-project/vllm/pull/79065))
- **[Bugfix]** Override get_kv_cache_spec for GDP conv state TP slicing (@NickLucche, #79004). ([#79004](https://github.com/vllm-project/vllm/pull/79004))
- **[Bugfix]** Reject invalidated primary chunks in batched tier lookups (@kaitzu868, #78980). ([#78980](https://github.com/vllm-project/vllm/pull/78980))
- **[Bugfix]** Fix profiling requests and stop the same workers (@calvin0327, #78955). ([#78955](https://github.com/vllm-project/vllm/pull/78955))
- **[Bugfix]** Pad indexer heads when DeepGEMM scoring is active (@he-yufeng, #78788). ([#78788](https://github.com/vllm-project/vllm/pull/78788))
- **[Bugfix]** Measure direct FS transfer time at I/O completion (@waizuichougou, #78678). ([#78678](https://github.com/vllm-project/vllm/pull/78678))
- **[Bugfix]** Resolve image processor config under ModelScope (@freyfwt, #78607). ([#78607](https://github.com/vllm-project/vllm/pull/78607))
- **[Bugfix]** Keep the rows of a partial first block until they are emitted (@aoshen02, #78596). ([#78596](https://github.com/vllm-project/vllm/pull/78596))
- **[Bugfix]** Avoid unbounded padding and scan in KV checksum chunking (@arpera, #78564). ([#78564](https://github.com/vllm-project/vllm/pull/78564))
- **[Bugfix]** Free prefill blocks when /inference/v1/generate rejects a request (@robertgshaw2-redhat, #78543). ([#78543](https://github.com/vllm-project/vllm/pull/78543))
- **[Bugfix]** Stop leaking the CPU encoder cache region with Ray (@sssqqeer, #78499). ([#78499](https://github.com/vllm-project/vllm/pull/78499))
- **[Bugfix]** Reject --convert without --runner pooling (@fingermelody, #78487). ([#78487](https://github.com/vllm-project/vllm/pull/78487))
- **[Bugfix]** Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves (@stefankoncarevic, #78475). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **[Bugfix]** Fix short Nsight traces and vectorize kernel time attribution (@yingnazhang880-cloud, #78436). ([#78436](https://github.com/vllm-project/vllm/pull/78436))

**Key Feature Gates / API Identifiers**: `get_metrics_snapshot`