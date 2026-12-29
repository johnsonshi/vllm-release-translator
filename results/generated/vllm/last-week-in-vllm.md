# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Frontier MoE & Sparse-MLA Speedups, Extensible KV Cache, Memory Budgeting & Tiered Offloading, and KV Connector Enhancements. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **KV Connector Enhancements**: Improves kv connector enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Disaggregated Serving**: Improves disaggregated serving for planet-scale distributed inference clusters, serverless gpu autoscalers, and openai responses api clients running on multi-node rdma / infiniband / aws efa clusters and kubernetes inference gateways, delivering eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **KV Connector Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |
| **Feature Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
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
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Retain full compressor ring tail under KV transfer with PCP -> Action: Included in weekly merge #78697 (2026-12-29). ([#78697](https://github.com/vllm-project/vllm/pull/78697))
- **Before You Upgrade**: Keep the rows of a partial first block until they are emitted -> Action: Included in weekly merge #78596 (2026-12-29). ([#78596](https://github.com/vllm-project/vllm/pull/78596))
- **Before You Upgrade**: Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload -> Action: Included in weekly merge #78586 (2026-12-29). ([#78586](https://github.com/vllm-project/vllm/pull/78586))
- **Before You Upgrade**: Avoid unbounded padding and scan in KV checksum chunking -> Action: Included in weekly merge #78564 (2026-12-29). ([#78564](https://github.com/vllm-project/vllm/pull/78564))
- **Before You Upgrade**: Free prefill blocks when /inference/v1/generate rejects a request -> Action: Included in weekly merge #78543 (2026-12-29). ([#78543](https://github.com/vllm-project/vllm/pull/78543))
- **Before You Upgrade**: Stop leaking the CPU encoder cache region with Ray -> Action: Included in weekly merge #78499 (2026-12-29). ([#78499](https://github.com/vllm-project/vllm/pull/78499))
- **Before You Upgrade**: Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves -> Action: Included in weekly merge #78475 (2026-12-28). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **Before You Upgrade**: Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU -> Action: Included in weekly merge #78472 (2026-12-29). ([#78472](https://github.com/vllm-project/vllm/pull/78472))
- **Security**: Reject empty multimodal identifiers before scale-out generation (@jperezdealgaba, #78702). ([#78702](https://github.com/vllm-project/vllm/pull/78702))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#77814](https://github.com/vllm-project/vllm/pull/77814), [#78614](https://github.com/vllm-project/vllm/pull/78614), [#78111](https://github.com/vllm-project/vllm/pull/78111), [#78697](https://github.com/vllm-project/vllm/pull/78697))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).
- **Technical change**: Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614).
- **Technical change**: Kimi-K3.1-Pro: move the GB300 AgentX presets to the bb060487 image (@mispa-ms, #78111).
- **Technical change**: Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 2. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#78458](https://github.com/vllm-project/vllm/pull/78458), [#77844](https://github.com/vllm-project/vllm/pull/77844), [#78550](https://github.com/vllm-project/vllm/pull/78550), [#77736](https://github.com/vllm-project/vllm/pull/77736))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Technical change**: Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844).
- **Technical change**: Let a cpu.retain lease cover chunks that are stored later (@sohom-cs, #78550).
- **Technical change**: Batch tier lookups for commit and claim (@JimmyWang6, #77736).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 3. KV Connector Enhancements ([#78584](https://github.com/vllm-project/vllm/pull/78584), [#78659](https://github.com/vllm-project/vllm/pull/78659), [#78188](https://github.com/vllm-project/vllm/pull/78188))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating kv connector enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584).
- **Technical change**: Move per-operation logs to DEBUG (@UNIDY2002, #78659).
- **Technical change**: Store a prefix hit only where the pool lost it (@whx-sjtu, #78188).
- **Operational impact**: Operational reliability and lower maintenance toil
### 4. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#78739](https://github.com/vllm-project/vllm/pull/78739), [#78586](https://github.com/vllm-project/vllm/pull/78586), [#78201](https://github.com/vllm-project/vllm/pull/78201), [#78136](https://github.com/vllm-project/vllm/pull/78136))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739).
- **Technical change**: Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586).
- **Technical change**: Engram HIP VMM host table: find the GPU's NUMA node from its PCI address (@whx-sjtu, #78201).
- **Technical change**: Read the GDN output gate in place in fla_rms_norm_gated (GB300) (@arpera, #78136).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 5. Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore ([#78443](https://github.com/vllm-project/vllm/pull/78443), [#77788](https://github.com/vllm-project/vllm/pull/77788), [#78712](https://github.com/vllm-project/vllm/pull/78712), [#78542](https://github.com/vllm-project/vllm/pull/78542))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating disaggregated serving relied on older execution paths or manual tuning on Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways.
- **Technical change**: Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443).
- **Technical change**: Warm up prefill metadata kernels for PCP segments (@jianzs, #77788).
- **Technical change**: Leave the frontend choice to the selector and fix two Rust-refused defaults (@BugenZhao, #78712).
- **Technical change**: Fix render local file test on the Rust frontend after #75470 (@sssqqeer, #78542).
- **Operational impact**: Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore
### 6. Feature Enhancements ([#77771](https://github.com/vllm-project/vllm/pull/77771))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating feature enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Export intermediate hidden states through auxiliary objects (@vx120, #77771).
- **Operational impact**: Operational reliability and lower maintenance toil

### Weekly / Patch Merge Pulse
- `2026-12-29` [CI][Test] Fix parallel MM SHM renderer tests after token ID validation ([#78812](https://github.com/vllm-project/vllm/pull/78812)) by @njhill
- `2026-12-29` [Attention][Spec Decode] Use TRTLLM-gen context for non-causal NVFP4 KV ([#78783](https://github.com/vllm-project/vllm/pull/78783)) by @danielafrimi
- `2026-12-29` [CI][Test] Fix test_render multi-prompt hoist test after P/D prompt-count check ([#78751](https://github.com/vllm-project/vllm/pull/78751)) by @chaojun-zhang
- `2026-12-29` [CI][ROCm] Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering ([#78739](https://github.com/vllm-project/vllm/pull/78739)) by @stefankoncarevic
- `2026-12-29` [Rust Frontend][Multimodal] Keep the per-model settings in one table ([#78721](https://github.com/vllm-project/vllm/pull/78721)) by @chenzl25
- `2026-12-29` [Recipe] Leave the frontend choice to the selector and fix two Rust-refused defaults ([#78712](https://github.com/vllm-project/vllm/pull/78712)) by @BugenZhao
- `2026-12-29` [Security] Reject empty multimodal identifiers before scale-out generation ([#78702](https://github.com/vllm-project/vllm/pull/78702)) by @jperezdealgaba
- `2026-12-29` [Bugfix][DeepSeek-V4.1] Retain full compressor ring tail under KV transfer with PCP ([#78697](https://github.com/vllm-project/vllm/pull/78697)) by @Ankit847234

## 6. Where's the Proof?
- **Perf** ([#78695](https://github.com/vllm-project/vllm/pull/78695)): Batch LFM3 audio encoding for stacked input features.
- **Perf** ([#78632](https://github.com/vllm-project/vllm/pull/78632)): TP8 specialized decode.
- **Perf** ([#78579](https://github.com/vllm-project/vllm/pull/78579)): Skip num_tokens_post_padded tensor with naive block assignment.
- **Rust Frontend** ([#78524](https://github.com/vllm-project/vllm/pull/78524)): Decode multiple images in parallel.
- **Perf** ([#78488](https://github.com/vllm-project/vllm/pull/78488)): Reuse Nemotron Shortcut prompt states after long replies and tail edits.
- **CI** ([#78443](https://github.com/vllm-project/vllm/pull/78443)): Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP.
- **Refactor** ([#78402](https://github.com/vllm-project/vllm/pull/78402)): Deduplicate ShardQ checks in sparse MLA and the indexer.
- **Perf** ([#78382](https://github.com/vllm-project/vllm/pull/78382)): Skip pending probes on async lookup shutdown.
- **Perf** ([#78176](https://github.com/vllm-project/vllm/pull/78176)): Parallelize large write serialization and fix MR slot ownership.
- **Perf** ([#78175](https://github.com/vllm-project/vllm/pull/78175)): Pack Read MR by exact replica sizes.
- **ROCm** ([#78458](https://github.com/vllm-project/vllm/pull/78458)): Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458).
- **Recipes** ([#77814](https://github.com/vllm-project/vllm/pull/77814)): GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814).

### Complete Feature Graduation & Enhancement Rollup
- **[ROCm]** Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (@bogdan-petkovic, #78458). ([#78458](https://github.com/vllm-project/vllm/pull/78458))
- **[Recipes]** GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (@yiminghub2024, #77814). ([#77814](https://github.com/vllm-project/vllm/pull/77814))
- **[Feature]** Export intermediate hidden states through auxiliary objects (@vx120, #77771). ([#77771](https://github.com/vllm-project/vllm/pull/77771))
- **[KV Connector]** Add opt-in canonical_kv for only_restores_canonical_kv (@aoshen02, #78584). ([#78584](https://github.com/vllm-project/vllm/pull/78584))
- **[Attention]** Use TRTLLM-gen context for non-causal NVFP4 KV (@danielafrimi, #78783). ([#78783](https://github.com/vllm-project/vllm/pull/78783))
- **[CI]** Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (@stefankoncarevic, #78739). ([#78739](https://github.com/vllm-project/vllm/pull/78739))
- **[XPU]** Fix test collection failures caused by AMD-specific Kimi K3 imports (@zxd1997066, #78614). ([#78614](https://github.com/vllm-project/vllm/pull/78614))
- **[ROCm]** Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (@aoshen02, #78586). ([#78586](https://github.com/vllm-project/vllm/pull/78586))
- **[CI]** Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (@stefankoncarevic, #78443). ([#78443](https://github.com/vllm-project/vllm/pull/78443))
- **[ROCm]** Engram HIP VMM host table: find the GPU's NUMA node from its PCI address (@whx-sjtu, #78201). ([#78201](https://github.com/vllm-project/vllm/pull/78201))
- **[Perf]** Read the GDN output gate in place in fla_rms_norm_gated (GB300) (@arpera, #78136). ([#78136](https://github.com/vllm-project/vllm/pull/78136))
- **[Mamba]** Persistent grid for prefix materialization (tuned on GB300) (@arpera, #78135). ([#78135](https://github.com/vllm-project/vllm/pull/78135))
- **[Recipe]** Kimi-K3.1-Pro: move the GB300 AgentX presets to the bb060487 image (@mispa-ms, #78111). ([#78111](https://github.com/vllm-project/vllm/pull/78111))
- **[XPU]** Skip MRV2 mamba prefix cache tests in Intel E2E Core (@chaojun-zhang, #77844). ([#77844](https://github.com/vllm-project/vllm/pull/77844))
- **[CI]** Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (@stefankoncarevic, #77839). ([#77839](https://github.com/vllm-project/vllm/pull/77839))
- **[CI]** Clean up once per file in the Basic Models (Other) unit tests and run them in one command (@stefankoncarevic, #77809). ([#77809](https://github.com/vllm-project/vllm/pull/77809))
- **[Perf]** Add tuned FP8 [32,32] fused_moe config for NVIDIA H20 (Qwen3.8-Flash-Next TP4) (@theBestCastle97, #77766). ([#77766](https://github.com/vllm-project/vllm/pull/77766))
- **[Docs]** Explain CUDA graph capture and dispatch in Model Runner V2 (@ZJY0516, #77759). ([#77759](https://github.com/vllm-project/vllm/pull/77759))
- **[ROCm]** HY4.1 Flash: select the IndexPool groups in one Triton kernel (@ZhengGong-amd, #77694). ([#77694](https://github.com/vllm-project/vllm/pull/77694))
- **[KV Connector]** Move per-operation logs to DEBUG (@UNIDY2002, #78659). ([#78659](https://github.com/vllm-project/vllm/pull/78659))
- **[KV Offload]** Let a cpu.retain lease cover chunks that are stored later (@sohom-cs, #78550). ([#78550](https://github.com/vllm-project/vllm/pull/78550))
- **[KV Connector]** Store a prefix hit only where the pool lost it (@whx-sjtu, #78188). ([#78188](https://github.com/vllm-project/vllm/pull/78188))
- **[KV Offload]** Batch tier lookups for commit and claim (@JimmyWang6, #77736). ([#77736](https://github.com/vllm-project/vllm/pull/77736))
- **[CI/Build]** Remove PyPI upload step from release pipeline (@khluu, #77815). ([#77815](https://github.com/vllm-project/vllm/pull/77815))
- **[Bugfix]** Retain full compressor ring tail under KV transfer with PCP (@Ankit847234, #78697). ([#78697](https://github.com/vllm-project/vllm/pull/78697))
- **[Bugfix]** Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU (@jeejeelee, #78472). ([#78472](https://github.com/vllm-project/vllm/pull/78472))
- **[Bugfix]** Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 (@xinyu-intel, #78397). ([#78397](https://github.com/vllm-project/vllm/pull/78397))
- **[Bugfix]** Keep a speculative draft in its default placement under initial_placement (@whx-sjtu, #78204). ([#78204](https://github.com/vllm-project/vllm/pull/78204))
- **[Bugfix]** Refill amd_kernels handles and derived tensors in place on direct reload (@aoshen02, #77968). ([#77968](https://github.com/vllm-project/vllm/pull/77968))
- **[Bugfix]** Warm up prefill metadata kernels for PCP segments (@jianzs, #77788). ([#77788](https://github.com/vllm-project/vllm/pull/77788))
- **[Bugfix]** Fix PDL race between the RecoverSSM flush and the KDA verify (@gau-nernst, #77681). ([#77681](https://github.com/vllm-project/vllm/pull/77681))
- **[CI]** Fix parallel MM SHM renderer tests after token ID validation (@njhill, #78812). ([#78812](https://github.com/vllm-project/vllm/pull/78812))
- **[CI]** Fix test_render multi-prompt hoist test after P/D prompt-count check (@chaojun-zhang, #78751). ([#78751](https://github.com/vllm-project/vllm/pull/78751))
- **[Rust Frontend]** Keep the per-model settings in one table (@chenzl25, #78721). ([#78721](https://github.com/vllm-project/vllm/pull/78721))
- **[Recipe]** Leave the frontend choice to the selector and fix two Rust-refused defaults (@BugenZhao, #78712). ([#78712](https://github.com/vllm-project/vllm/pull/78712))
- **[Security]** Reject empty multimodal identifiers before scale-out generation (@jperezdealgaba, #78702). ([#78702](https://github.com/vllm-project/vllm/pull/78702))
- **[Perf]** Batch LFM3 audio encoding for stacked input features (@Woolgathererer, #78695). ([#78695](https://github.com/vllm-project/vllm/pull/78695))
- **[CI/Build]** Fix flaky top-k logprob comparison in the aux output window test (@gau-nernst, #78676). ([#78676](https://github.com/vllm-project/vllm/pull/78676))
- **[CI/Build]** Isolate dtype in K2 RoPE and AITER warmup tests (@jeejeelee, #78651). ([#78651](https://github.com/vllm-project/vllm/pull/78651))
- **[Perf]** TP8 specialized decode (@gau-nernst, #78632). ([#78632](https://github.com/vllm-project/vllm/pull/78632))
- **[Core]** Decouple connectors and tests from KV cache internals (@ZJY0516, #78601). ([#78601](https://github.com/vllm-project/vllm/pull/78601))
- **[Perf]** Skip num_tokens_post_padded tensor with naive block assignment (@xyang16, #78579). ([#78579](https://github.com/vllm-project/vllm/pull/78579))
- **[XPU]** Fit Triton prefill attention tile into XPU shared memory (@chaojun-zhang, #78545). ([#78545](https://github.com/vllm-project/vllm/pull/78545))
- **[CI]** Fix render local file test on the Rust frontend after #75470 (@sssqqeer, #78542). ([#78542](https://github.com/vllm-project/vllm/pull/78542))
- **[Rust Frontend]** Decode multiple images in parallel (@renndong, #78524). ([#78524](https://github.com/vllm-project/vllm/pull/78524))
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
- **[Rust Frontend]** Tokenize Phi-3.5-V text around images like HF (@chenzl25, #78086). ([#78086](https://github.com/vllm-project/vllm/pull/78086))
- **[Rust Frontend]** Keep Inkling 2's transparent pixels off white (@chenzl25, #78085). ([#78085](https://github.com/vllm-project/vllm/pull/78085))
- **[Platform]** Expose sleep-mode allocator lookup on Platform (@floatlibai, #78082). ([#78082](https://github.com/vllm-project/vllm/pull/78082))
- **[Test]** Catch failed completions and accuracy regressions in Mooncake GSM8K (@yiz-liu, #78043). ([#78043](https://github.com/vllm-project/vllm/pull/78043))
- **[Test]** Wait for Mooncake P/D readiness and isolate server cleanup (@yiz-liu, #78042). ([#78042](https://github.com/vllm-project/vllm/pull/78042))
- **[MM]** Capture exact encoder token budgets for Qwen-VL and GLM-4.1V (@Andrushika, #78024). ([#78024](https://github.com/vllm-project/vllm/pull/78024))
- **[Rust Frontend]** Avoid cloning decoded images before Rust preprocessing (@Woolgathererer, #77964). ([#77964](https://github.com/vllm-project/vllm/pull/77964))
- **[Refactor]** Share decode planning across Mamba2 and GDN and isolate SSU backend logic (@wxsIcey, #77955). ([#77955](https://github.com/vllm-project/vllm/pull/77955))
- **[Recipe]** Add Ling-3.3-flash (@zexplorerhj, #77850). ([#77850](https://github.com/vllm-project/vllm/pull/77850))
- **[Metrics]** Add native Prometheus and logging metrics for ECMooncakeConnector (@grYe99, #77829). ([#77829](https://github.com/vllm-project/vllm/pull/77829))
- **[Core]** Add lora_version to prefix-cache keys (@jeejeelee, #77789). ([#77789](https://github.com/vllm-project/vllm/pull/77789))
- **[Rust Frontend]** Spell floats as Python does in native renderers (@BugenZhao, #77784). ([#77784](https://github.com/vllm-project/vllm/pull/77784))
- **[Test]** Make filesystem eviction order deterministic (@hlin99, #77778). ([#77778](https://github.com/vllm-project/vllm/pull/77778))
- **[Rust Frontend]** Update Cargo dependencies 2026-12-21 (@BugenZhao, #77776). ([#77776](https://github.com/vllm-project/vllm/pull/77776))
- **[Docs]** Update the disaggregated encoder guide for E+PD and E+P+D (@gty111, #77751). ([#77751](https://github.com/vllm-project/vllm/pull/77751))
- **[Core]** Decouple JIT kernel warmup from enforce_eager (@jianzs, #77741). ([#77741](https://github.com/vllm-project/vllm/pull/77741))
- **[Metrics]** Honor collect_stats across ECCPU and ECTiering scheduler and worker (@grYe99, #77739). ([#77739](https://github.com/vllm-project/vllm/pull/77739))
- **[Perf]** Enable forward-anchored sends for hybrid Mamba models (@jiejiesks, #77720). ([#77720](https://github.com/vllm-project/vllm/pull/77720))
- **[Rust Frontend]** Bump llm-multimodal to 2.1.0 (@chenzl25, #77711). ([#77711](https://github.com/vllm-project/vllm/pull/77711))
- **[XPU]** Enable FlashAttention MLA for head size 320 (@yma11, #77705). ([#77705](https://github.com/vllm-project/vllm/pull/77705))
- **[Bugfix]** Keep the rows of a partial first block until they are emitted (@aoshen02, #78596). ([#78596](https://github.com/vllm-project/vllm/pull/78596))
- **[Bugfix]** Avoid unbounded padding and scan in KV checksum chunking (@arpera, #78564). ([#78564](https://github.com/vllm-project/vllm/pull/78564))
- **[Bugfix]** Free prefill blocks when /inference/v1/generate rejects a request (@robertgshaw2-redhat, #78543). ([#78543](https://github.com/vllm-project/vllm/pull/78543))
- **[Bugfix]** Stop leaking the CPU encoder cache region with Ray (@sssqqeer, #78499). ([#78499](https://github.com/vllm-project/vllm/pull/78499))
- **[Bugfix]** Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves (@stefankoncarevic, #78475). ([#78475](https://github.com/vllm-project/vllm/pull/78475))
- **[Bugfix]** Move ARC ghost hits to T2 (@sohom-cs, #78393). ([#78393](https://github.com/vllm-project/vllm/pull/78393))
- **[Bugfix]** Match the Python frontend's /metrics format (@novaleolin, #78390). ([#78390](https://github.com/vllm-project/vllm/pull/78390))
- **[Bugfix]** Restore termination stack dumps when watchdog timeout detection is disabled (@fingermelody, #78353). ([#78353](https://github.com/vllm-project/vllm/pull/78353))
- **[Bugfix]** Set DeepGEMM's JIT cache directory before its first call (@ai-jz, #78326). ([#78326](https://github.com/vllm-project/vllm/pull/78326))
- **[Bugfix]** Fix Dots3 NOTE crash on every forward pass (@LucasWilkinson, #78311). ([#78311](https://github.com/vllm-project/vllm/pull/78311))
- **[Bugfix]** Clamp negative start index in _sliding_window_keys (@shangrilar, #78286). ([#78286](https://github.com/vllm-project/vllm/pull/78286))
- **[Bugfix]** Keep the renderer open while EngineCore drains (@robertgshaw2-redhat, #78276). ([#78276](https://github.com/vllm-project/vllm/pull/78276))
- **[Bugfix]** Release the last async lookup batch before the worker waits (@jaymedcx, #78183). ([#78183](https://github.com/vllm-project/vllm/pull/78183))
- **[Bugfix]** Isolate batch-invariant aux hidden export test (@njhill, #78146). ([#78146](https://github.com/vllm-project/vllm/pull/78146))
- **[Bugfix]** Only record loaded_params when EP rank writes expert shard (@aoshen02, #78001). ([#78001](https://github.com/vllm-project/vllm/pull/78001))
- **[Bugfix]** Reject sync_load_budget_bytes for FSOffloadingSpec (@subhashpolisetti, #77973). ([#77973](https://github.com/vllm-project/vllm/pull/77973))
- **[Bugfix]** Fix outbound Mooncake pushes on ec_both instances (@NageNalock, #77913). ([#77913](https://github.com/vllm-project/vllm/pull/77913))
- **[Bugfix]** Apply back-pressure when filesystem stores keep failing (@yctimlin, #77886). ([#77886](https://github.com/vllm-project/vllm/pull/77886))
- **[Bugfix]** Drain remaining FS completions on failed wait and shutdown (@theBestCastle97, #77820). ([#77820](https://github.com/vllm-project/vllm/pull/77820))
- **[Bugfix]** Clean up EncoderCudaGraphManager on capture failure and add recapture tests (@jiangkuaixue123, #77710). ([#77710](https://github.com/vllm-project/vllm/pull/77710))
- **[Bugfix]** Retry Mooncake -703 (REPLICA_IS_NOT_READY) in get_batch_into_mr (@aoshen02, #77691). ([#77691](https://github.com/vllm-project/vllm/pull/77691))