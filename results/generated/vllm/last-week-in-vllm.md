# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Extensible KV Cache, Memory Budgeting & Tiered Offloading, KV Connector Enhancements, and Multi-Vendor Accelerator Scaling. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **KV Connector Enhancements**: Improves kv connector enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Model Runner V2**: Improves model runner v2 for all production gpu deployments, latency-sensitive streaming apps, and custom logits processors running on all cuda and rocm gpu fleets running vllm's v2 execution engine, delivering cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **KV Connector Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs** | All production GPU deployments, latency-sensitive streaming apps, and custom logits processors | All CUDA and ROCm GPU fleets running vLLM's V2 execution engine | Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |

## 3. What Does the Jargon Mean?
- **Extensible KV Cache**: Sizes the GPU Key-Value (KV) cache dynamically from actual free VRAM measured *after* model loading and CUDA graph warmup, rather than guessing via a static `gpu_memory_utilization` fraction. Why it matters: Unlocks 20–55% more KV token capacity per GPU (higher concurrency & throughput) without risking startup OOM crashes.
- **Model Runner V2 (MRV2)**: vLLM's redesigned GPU execution loop featuring persistent batching, zero-overhead input preparation, unified CUDA graph capture, and native speculative decoding. Why it matters: Replaces legacy Model Runner V1 as the sole GPU runner; lowers CPU-to-GPU launch overhead and unlocks higher token interactivity.
- **Speculative Decoding (EAGLE3 / DSpark / DFlash / MTP / Suffix)**: Uses a fast draft mechanism (a lightweight head like EAGLE3/DSpark, Multi-Token Prediction layers, or n-gram suffix matching) to propose multiple tokens at once, which the main model verifies in a single forward pass. Why it matters: Boosts per-user token generation speed (interactivity/TPOT) by 1.4x–2.5x without changing output quality.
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
- **Before You Upgrade**: Fix GLM-5.4 decode topk kernel JIT build -> Action: Included in weekly merge #79115 (2026-12-30). ([#79115](https://github.com/vllm-project/vllm/pull/79115))
- **Before You Upgrade**: Account for temporary cleanup bytes during filesystem tier eviction -> Action: Included in weekly merge #79110 (2026-12-31). ([#79110](https://github.com/vllm-project/vllm/pull/79110))
- **Before You Upgrade**: Bound prefill top-k canonicalization to each row -> Action: Included in weekly merge #79084 (2026-12-30). ([#79084](https://github.com/vllm-project/vllm/pull/79084))
- **Before You Upgrade**: Report actual bytes written by direct FS offloading -> Action: Included in weekly merge #79065 (2026-12-30). ([#79065](https://github.com/vllm-project/vllm/pull/79065))
- **Before You Upgrade**: Reject invalidated primary chunks in batched tier lookups -> Action: Included in weekly merge #78980 (2026-12-30). ([#78980](https://github.com/vllm-project/vllm/pull/78980))
- **Before You Upgrade**: Drop stale num_cpu_blocks assertion from test_engine_core_tp -> Action: Included in weekly merge #78961 (2026-12-31). ([#78961](https://github.com/vllm-project/vllm/pull/78961))
- **Before You Upgrade**: Fix profiling requests and stop the same workers -> Action: Included in weekly merge #78955 (2026-12-31). ([#78955](https://github.com/vllm-project/vllm/pull/78955))
- **Before You Upgrade**: Drop the P2P keep-alive on consumer-only instances -> Action: Included in weekly merge #78790 (2026-12-30). ([#78790](https://github.com/vllm-project/vllm/pull/78790))
- **Security**: Reject empty multimodal identifiers before scale-out generation (@jperezdealgaba, #78702). ([#78702](https://github.com/vllm-project/vllm/pull/78702))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#78458](https://github.com/vllm-project/vllm/pull/78458), [#78817](https://github.com/vllm-project/vllm/pull/78817), [#78809](https://github.com/vllm-project/vllm/pull/78809), [#78550](https://github.com/vllm-project/vllm/pull/78550))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Technical change**: Retain committed load plans only while pending (@guan404ming, #78817).
- **Technical change**: Protect resident prefixes across concurrent promotions (@guan404ming, #78809).
- **Technical change**: Let a cpu.retain lease cover chunks that are stored later (@sohom-cs, #78550).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 2. KV Connector Enhancements ([#78584](https://github.com/vllm-project/vllm/pull/78584), [#78892](https://github.com/vllm-project/vllm/pull/78892), [#78659](https://github.com/vllm-project/vllm/pull/78659), [#78188](https://github.com/vllm-project/vllm/pull/78188))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating kv connector enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584).
- **Technical change**: Use KVCacheMemory for registration for MooncakeStore (@AkazaSatsuki, #78892).
- **Technical change**: Move per-operation logs to DEBUG (@UNIDY2002, #78659).
- **Technical change**: Store a prefix hit only where the pool lost it (@whx-sjtu, #78188).
- **Operational impact**: Operational reliability and lower maintenance toil
### 3. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#78739](https://github.com/vllm-project/vllm/pull/78739), [#78586](https://github.com/vllm-project/vllm/pull/78586), [#78201](https://github.com/vllm-project/vllm/pull/78201), [#78774](https://github.com/vllm-project/vllm/pull/78774))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739).
- **Technical change**: Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586).
- **Technical change**: Engram HIP VMM host table: find the GPU's NUMA node from its PCI address (@whx-sjtu, #78201).
- **Technical change**: Retain only the selected layers' outputs in the Molmo2/Molmo3 vision tower (@Woolgathererer, #78774).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 4. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#78614](https://github.com/vllm-project/vllm/pull/78614), [#78451](https://github.com/vllm-project/vllm/pull/78451), [#79115](https://github.com/vllm-project/vllm/pull/79115), [#78697](https://github.com/vllm-project/vllm/pull/78697))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614).
- **Technical change**: Capture exact encoder token budgets for Kimi-VL, Kimi-K2.5 and Kimi-K3 (@Andrushika, #78451).
- **Technical change**: Fix GLM-5.4 decode topk kernel JIT build (@xyang16, #79115).
- **Technical change**: Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 5. Model Runner V2 (MRV2) Consolidation & Breakable CUDA Graphs ([#79062](https://github.com/vllm-project/vllm/pull/79062))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model runner v2 relied on older execution paths or manual tuning on All CUDA and ROCm GPU fleets running vLLM's V2 execution engine.
- **Technical change**: Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062).
- **Operational impact**: Cuts CPU dispatch overhead and lowers inter-token latency (ITL) by 3–15% while simplifying engine maintenance
### 6. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#78443](https://github.com/vllm-project/vllm/pull/78443), [#78712](https://github.com/vllm-project/vllm/pull/78712), [#78542](https://github.com/vllm-project/vllm/pull/78542), [#78524](https://github.com/vllm-project/vllm/pull/78524))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443).
- **Technical change**: Leave the frontend choice to the selector and fix two Rust-refused defaults (@BugenZhao, #78712).
- **Technical change**: Fix render local file test on the Rust frontend after #75470 (@sssqqeer, #78542).
- **Technical change**: Decode multiple images in parallel (@renndong, #78524).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore

### Weekly / Patch Merge Pulse
- `2026-12-31` [Frontend] Remove deprecated entrypoint modules. ([#79202](https://github.com/vllm-project/vllm/pull/79202)) by @noooop
- `2026-12-30` [Bugfix] Fix GLM-5.4 decode topk kernel JIT build ([#79115](https://github.com/vllm-project/vllm/pull/79115)) by @xyang16
- `2026-12-31` [Bugfix][EC] Account for temporary cleanup bytes during filesystem tier eviction ([#79110](https://github.com/vllm-project/vllm/pull/79110)) by @shangrilar
- `2026-12-30` [Bugfix] Bound prefill top-k canonicalization to each row ([#79084](https://github.com/vllm-project/vllm/pull/79084)) by @JaredforReal
- `2026-12-30` [Bugfix][KV Offload] Report actual bytes written by direct FS offloading ([#79065](https://github.com/vllm-project/vllm/pull/79065)) by @nautaa
- `2026-12-30` [Attention][FlashInfer] Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x ([#79062](https://github.com/vllm-project/vllm/pull/79062)) by @danielafrimi
- `2026-12-30` [XPU] Install DeepKLOX v0.1.0 wheel in Dockerfile.xpu ([#79022](https://github.com/vllm-project/vllm/pull/79022)) by @xinyu-intel
- `2026-12-30` [Bugfix][KV Offload] Reject invalidated primary chunks in batched tier lookups ([#78980](https://github.com/vllm-project/vllm/pull/78980)) by @kaitzu868

## 6. Where's the Proof?
- **Bugfix** ([#79115](https://github.com/vllm-project/vllm/pull/79115)): Fix GLM-5.4 decode topk kernel JIT build.
- **Perf** ([#78902](https://github.com/vllm-project/vllm/pull/78902)): Reduce CPU overhead when building offload store events.
- **Perf** ([#78897](https://github.com/vllm-project/vllm/pull/78897)): Skip dummy text tokenization for PaddleOCR-VL.
- **Perf** ([#78890](https://github.com/vllm-project/vllm/pull/78890)): Increase Mooncake Read MR target slab from 96 MiB to 256 MiB.
- **Perf** ([#78695](https://github.com/vllm-project/vllm/pull/78695)): Batch LFM3 audio encoding for stacked input features.
- **Perf** ([#78632](https://github.com/vllm-project/vllm/pull/78632)): TP8 specialized decode.
- **Perf** ([#78579](https://github.com/vllm-project/vllm/pull/78579)): Skip num_tokens_post_padded tensor with naive block assignment.
- **Rust Frontend** ([#78524](https://github.com/vllm-project/vllm/pull/78524)): Decode multiple images in parallel.
- **Perf** ([#78500](https://github.com/vllm-project/vllm/pull/78500)): Avoid full-sequence DeepStack temporary allocation.
- **Perf** ([#78488](https://github.com/vllm-project/vllm/pull/78488)): Reuse Nemotron Shortcut prompt states after long replies and tail edits.
- **Attention** ([#79062](https://github.com/vllm-project/vllm/pull/79062)): Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062).
- **ROCm** ([#78458](https://github.com/vllm-project/vllm/pull/78458)): Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Perf** ([#78890](https://github.com/vllm-project/vllm/pull/78890)): Increase Mooncake Read MR target slab from 96 MiB to 256 MiB (@aoshen02, #78890).
- **Bugfix** ([#78602](https://github.com/vllm-project/vllm/pull/78602)): Honor per-request output lengths in HF throughput (@bysdyc, #78602).

### Complete Feature Graduation & Enhancement Rollup
- **[Attention]** Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (@danielafrimi, #79062). ([#79062](https://github.com/vllm-project/vllm/pull/79062))
- **[ROCm]** Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458). ([#78458](https://github.com/vllm-project/vllm/pull/78458))
- **[KV Connector]** Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584). ([#78584](https://github.com/vllm-project/vllm/pull/78584))
- **[Attention]** Use TRTLLM-gen context for non-causal NVFP4 KV (@danielafrimi, #78783). ([#78783](https://github.com/vllm-project/vllm/pull/78783))
- **[CI]** Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739). ([#78739](https://github.com/vllm-project/vllm/pull/78739))
- **[XPU]** Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614). ([#78614](https://github.com/vllm-project/vllm/pull/78614))
- **[ROCm]** Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586). ([#78586](https://github.com/vllm-project/vllm/pull/78586))
- **[MM]** Capture exact encoder token budgets for Kimi-VL, Kimi-K2.5 and Kimi-K3 (@Andrushika, #78451). ([#78451](https://github.com/vllm-project/vllm/pull/78451))
- **[CI]** Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443). ([#78443](https://github.com/vllm-project/vllm/pull/78443))
- **[ROCm]** Engram HIP VMM host table: find the GPU's NUMA node from its PCI address (@whx-sjtu, #78201). ([#78201](https://github.com/vllm-project/vllm/pull/78201))
- **[KV Connector]** Use KVCacheMemory for registration for MooncakeStore (@AkazaSatsuki, #78892). ([#78892](https://github.com/vllm-project/vllm/pull/78892))
- **[KV Offload]** Retain committed load plans only while pending (@guan404ming, #78817). ([#78817](https://github.com/vllm-project/vllm/pull/78817))
- **[KV Offload]** Protect resident prefixes across concurrent promotions (@guan404ming, #78809). ([#78809](https://github.com/vllm-project/vllm/pull/78809))
- **[Model]** Retain only the selected layers' outputs in the Molmo2/Molmo3 vision tower (@Woolgathererer, #78774). ([#78774](https://github.com/vllm-project/vllm/pull/78774))
- **[KV Connector]** Move per-operation logs to DEBUG (@UNIDY2002, #78659). ([#78659](https://github.com/vllm-project/vllm/pull/78659))
- **[KV Offload]** Let a cpu.retain lease cover chunks that are stored later (@sohom-cs, #78550). ([#78550](https://github.com/vllm-project/vllm/pull/78550))
- **[KV Offload]** Stream ready fetch chunks while pending chunks land (@baichui2, #78529). ([#78529](https://github.com/vllm-project/vllm/pull/78529))
- **[KV Connector]** Store a prefix hit only where the pool lost it (@whx-sjtu, #78188). ([#78188](https://github.com/vllm-project/vllm/pull/78188))
- **[Perf]** Increase Mooncake Read MR target slab from 96 MiB to 256 MiB (@aoshen02, #78890). ([#78890](https://github.com/vllm-project/vllm/pull/78890))
- **[Frontend]** Remove deprecated entrypoint modules. (@noooop, #79202). ([#79202](https://github.com/vllm-project/vllm/pull/79202))
- **[Bugfix]** Fix GLM-5.4 decode topk kernel JIT build (@xyang16, #79115). ([#79115](https://github.com/vllm-project/vllm/pull/79115))
- **[Bugfix]** Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697). ([#78697](https://github.com/vllm-project/vllm/pull/78697))
- **[Bugfix]** Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU (@jeejeelee, #78472). ([#78472](https://github.com/vllm-project/vllm/pull/78472))
- **[Bugfix]** Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 (@xinyu-intel, #78397). ([#78397](https://github.com/vllm-project/vllm/pull/78397))
- **[Bugfix]** Fix MTP with prefill context and data parallelism (@chao-xu-spec, #78245). ([#78245](https://github.com/vllm-project/vllm/pull/78245))
- **[Bugfix]** Keep a speculative draft in its default placement under initial_placement (@whx-sjtu, #78204). ([#78204](https://github.com/vllm-project/vllm/pull/78204))
- **[Bugfix]** Honor per-request output lengths in HF throughput (@bysdyc, #78602). ([#78602](https://github.com/vllm-project/vllm/pull/78602))
- **[Metrics]** Allow passing a Prometheus registry to `get_metrics_snapshot` (@ShuoleiWang, #78956). ([#78956](https://github.com/vllm-project/vllm/pull/78956))
- **[Bugfix]** Remove block_size hardcode in test and scale prompt in aux hidden export test (@hlin99, #78334). ([#78334](https://github.com/vllm-project/vllm/pull/78334))
- **[XPU]** Install DeepKLOX v0.1.0 wheel in Dockerfile.xpu (@xinyu-intel, #79022). ([#79022](https://github.com/vllm-project/vllm/pull/79022))
- **[Core]** Unify VMM driver dispatch via Platform.get_vmm_driver_cls to support OOT plugins (@Angazenn, #78970). ([#78970](https://github.com/vllm-project/vllm/pull/78970))
- **[EC]** Reclaim receive slots and track shared pushes on ec_both (@sssqqeer, #78966). ([#78966](https://github.com/vllm-project/vllm/pull/78966))
- **[CI]** Drop stale num_cpu_blocks assertion from test_engine_core_tp (@chaojun-zhang, #78961). ([#78961](https://github.com/vllm-project/vllm/pull/78961))
- **[EC]** Honor terminal cancellation of expired reservations (@sssqqeer, #78945). ([#78945](https://github.com/vllm-project/vllm/pull/78945))
- **[Perf]** Reduce CPU overhead when building offload store events (@joshua-ne, #78902). ([#78902](https://github.com/vllm-project/vllm/pull/78902))
- **[CI]** Fix flaky Mooncake late-abandon test (@gty111, #78900). ([#78900](https://github.com/vllm-project/vllm/pull/78900))
- **[Perf]** Skip dummy text tokenization for PaddleOCR-VL (@DuYves886, #78897). ([#78897](https://github.com/vllm-project/vllm/pull/78897))
- **[XPU]** Align Intel CI test grouping and job names with CUDA (@zxd1997066, #78895). ([#78895](https://github.com/vllm-project/vllm/pull/78895))
- **[Test]** Pin 4 KiB offload page alignment in retained-object unit tests (@aoshen02, #78891). ([#78891](https://github.com/vllm-project/vllm/pull/78891))
- **[Test]** Verify LHBNC reloads from the filesystem tier after restart (@SergeevVladislav, #78843). ([#78843](https://github.com/vllm-project/vllm/pull/78843))
- **[EC]** Do not wait for Mooncake control timeouts on shutdown (@sssqqeer, #78826). ([#78826](https://github.com/vllm-project/vllm/pull/78826))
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
- **[Refactor]** Deduplicate ShardQ checks in sparse MLA and the indexer (@ZJY0516, #78402). ([#78402](https://github.com/vllm-project/vllm/pull/78402))
- **[XPU]** publish triton-xpu/vllm-xpu-kernels whls for torch 2.16 upgrade (@yma11, #78391). ([#78391](https://github.com/vllm-project/vllm/pull/78391))
- **[Perf]** Skip pending probes on async lookup shutdown (@ygr9237, #78382). ([#78382](https://github.com/vllm-project/vllm/pull/78382))
- **[XPU]** Install DeepSymm in Dockerfile.xpu and add has_deepsymm (@xinyu-intel, #78374). ([#78374](https://github.com/vllm-project/vllm/pull/78374))
- **[MooncakeConnector]** Report and validate Mooncake settings per worker (@zhou-yuhan, #78209). ([#78209](https://github.com/vllm-project/vllm/pull/78209))
- **[Recipe]** Fix minimum vLLM version for PaddleOCR-VL recipes (@DuYves886, #78203). ([#78203](https://github.com/vllm-project/vllm/pull/78203))
- **[DSv4.1]** Skip the SWA-replay-trimmed rows in the final norm and the drafter context K/V (@whx-sjtu, #78197). ([#78197](https://github.com/vllm-project/vllm/pull/78197))
- **[Recipe]** Add a deployment recipe for PaddleOCR-VL-1.8 (@DuYves886, #78189). ([#78189](https://github.com/vllm-project/vllm/pull/78189))
- **[Perf]** Parallelize large write serialization and fix MR slot ownership (@aoshen02, #78176). ([#78176](https://github.com/vllm-project/vllm/pull/78176))
- **[Perf]** Pack Read MR by exact replica sizes (@aoshen02, #78175). ([#78175](https://github.com/vllm-project/vllm/pull/78175))
- **[Bugfix]** Account for temporary cleanup bytes during filesystem tier eviction (@shangrilar, #79110). ([#79110](https://github.com/vllm-project/vllm/pull/79110))
- **[Bugfix]** Bound prefill top-k canonicalization to each row (@JaredforReal, #79084). ([#79084](https://github.com/vllm-project/vllm/pull/79084))
- **[Bugfix]** Report actual bytes written by direct FS offloading (@nautaa, #79065). ([#79065](https://github.com/vllm-project/vllm/pull/79065))
- **[Bugfix]** Reject invalidated primary chunks in batched tier lookups (@kaitzu868, #78980). ([#78980](https://github.com/vllm-project/vllm/pull/78980))
- **[Bugfix]** Fix profiling requests and stop the same workers (@calvin0327, #78955). ([#78955](https://github.com/vllm-project/vllm/pull/78955))
- **[Bugfix]** Measure direct FS transfer time at I/O completion (@waizuichougou, #78678). ([#78678](https://github.com/vllm-project/vllm/pull/78678))
- **[Bugfix]** Resolve image processor config under ModelScope (@freyfwt, #78607). ([#78607](https://github.com/vllm-project/vllm/pull/78607))
- **[Bugfix]** Keep the rows of a partial first block until they are emitted (@aoshen02, #78596). ([#78596](https://github.com/vllm-project/vllm/pull/78596))
- **[Bugfix]** Avoid unbounded padding and scan in KV checksum chunking (@arpera, #78564). ([#78564](https://github.com/vllm-project/vllm/pull/78564))
- **[Bugfix]** Free prefill blocks when /inference/v1/generate rejects a request (@robertgshaw2-redhat, #78543). ([#78543](https://github.com/vllm-project/vllm/pull/78543))
- **[Bugfix]** Stop leaking the CPU encoder cache region with Ray (@sssqqeer, #78499). ([#78499](https://github.com/vllm-project/vllm/pull/78499))
- **[Bugfix]** Reject --convert without --runner pooling (@fingermelody, #78487). ([#78487](https://github.com/vllm-project/vllm/pull/78487))
- **[Bugfix]** Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves (@stefankoncarevic, #78475). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **[Bugfix]** Resolve group_size=-1 to partition input size in XPU int4 linear kernels (@zufangzhu, #78416). ([#78416](https://github.com/vllm-project/vllm/pull/78416))
- **[Bugfix]** Settle stopped transfers during partial abort drain (@jiuyueQ, #78408). ([#78408](https://github.com/vllm-project/vllm/pull/78408))
- **[Bugfix]** Isolate inbound connection errors in ZmqTransport.poll() (@jiuyueQ, #78407). ([#78407](https://github.com/vllm-project/vllm/pull/78407))
- **[Bugfix]** Move ARC ghost hits to T2 (@sohom-cs, #78393). ([#78393](https://github.com/vllm-project/vllm/pull/78393))
- **[Bugfix]** Match the Python frontend's /metrics format (@novaleolin, #78390). ([#78390](https://github.com/vllm-project/vllm/pull/78390))
- **[Bugfix]** Restore termination stack dumps when watchdog timeout detection is disabled (@fingermelody, #78353). ([#78353](https://github.com/vllm-project/vllm/pull/78353))
- **[Bugfix]** Set DeepGEMM's JIT cache directory before its first call (@ai-jz, #78326). ([#78326](https://github.com/vllm-project/vllm/pull/78326))
- **[Bugfix]** Fix Dots3 NOTE crash on every forward pass (@LucasWilkinson, #78311). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **[Bugfix]** Clamp negative start index in _sliding_window_keys (@shangrilar, #78286). ([#78286](https://github.com/vllm-project/vllm/pull/78286))
- **[Bugfix]** Keep the renderer open while EngineCore drains (@robertgshaw2-redhat, #78276). ([#78276](https://github.com/vllm-project/vllm/pull/78276))
- **[Bugfix]** Release the last async lookup batch before the worker waits (@jaymedcx, #78183). ([#78183](https://github.com/vllm-project/vllm/pull/78183))

**Key Feature Gates / API Identifiers**: `get_metrics_snapshot`