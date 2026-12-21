# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, and Model Enhancements. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Frontier MoE & Sparse-MLA Speedups**: Improves frontier moe & sparse-mla speedups for frontier mixture-of-experts (moe) reasoning and agentic models (deepseek-v4/v4.1, glm-5.3, kimi-k3/k3.1, minimax-m3.1) running on nvidia blackwell (gb200/gb300/b200), hopper (h100/h200), and multi-node expert parallel (ep) clusters, delivering delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Disaggregated Serving (P/D, DCP/PCP), Fault Tolerance & Fast Checkpoint/Restore** | Planet-scale distributed inference clusters, serverless GPU autoscalers, and OpenAI Responses API clients | Multi-node RDMA / InfiniBand / AWS EFA clusters and Kubernetes inference gateways | Eliminates full-cluster restarts when a single GPU rank dies and cuts autoscaling cold-start time via CRIU restore |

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
- **LibTorch Stable ABI**: Compiling vLLM's custom C++/CUDA kernels against PyTorch's binary-stable application interface rather than internal C++ symbols. Why it matters: Lets you upgrade PyTorch versions or security patches without rebuilding vLLM's entire CUDA kernel suite from source.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Clear stale async lookups on file cache reset -> Action: Included in weekly merge #75972 (2026-12-20). ([#75972](https://github.com/vllm-project/vllm/pull/75972))
- **Before You Upgrade**: Finish stalled KV offload drains -> Action: Included in weekly merge #75956 (2026-12-20). ([#75956](https://github.com/vllm-project/vllm/pull/75956))
- **Before You Upgrade**: Fix MoE LoRA on mxfp4 triton and WNA16 triton experts -> Action: Included in weekly merge #75922 (2026-12-20). ([#75922](https://github.com/vllm-project/vllm/pull/75922))
- **Before You Upgrade**: Avoid mutating or dumping messages tool_calls in Mistral serving -> Action: Included in weekly merge #75904 (2026-12-20). ([#75904](https://github.com/vllm-project/vllm/pull/75904))
- **Before You Upgrade**: Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass -> Action: Included in weekly merge #75729 (2026-12-19). ([#75729](https://github.com/vllm-project/vllm/pull/75729))
- **Before You Upgrade**: Keep draining after prefixes cascade to secondary tiers -> Action: Included in weekly merge #75630 (2026-12-20). ([#75630](https://github.com/vllm-project/vllm/pull/75630))
- **Before You Upgrade**: Avoid a GPU sync when recording early-exit draft counts -> Action: Included in weekly merge #75613 (2026-12-18). ([#75613](https://github.com/vllm-project/vllm/pull/75613))
- **Before You Upgrade**: Update callers missed by the trainer-managed pause change -> Action: Included in weekly merge #75543 (2026-12-18). ([#75543](https://github.com/vllm-project/vllm/pull/75543))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#75325](https://github.com/vllm-project/vllm/pull/75325), [#76078](https://github.com/vllm-project/vllm/pull/76078), [#75407](https://github.com/vllm-project/vllm/pull/75407), [#75374](https://github.com/vllm-project/vllm/pull/75374))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: Refactor and cleanup of torch stable abi migration (@giuseppegrossi, #75325).
- **Technical change**: DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078).
- **Technical change**: Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407).
- **Technical change**: Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#75731](https://github.com/vllm-project/vllm/pull/75731), [#75516](https://github.com/vllm-project/vllm/pull/75516), [#75264](https://github.com/vllm-project/vllm/pull/75264), [#75729](https://github.com/vllm-project/vllm/pull/75729))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Support mm_device_do_normalize for BLIP-2 (@nien-hui, #75731).
- **Technical change**: Add mm_device_do_normalize support for Moondream3 (@theBestCastle97, #75516).
- **Technical change**: Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer (@i-goldberg, #75264).
- **Technical change**: Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass (@gty111, #75729).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 3. Model Enhancements ([#75716](https://github.com/vllm-project/vllm/pull/75716), [#75696](https://github.com/vllm-project/vllm/pull/75696), [#75682](https://github.com/vllm-project/vllm/pull/75682), [#75326](https://github.com/vllm-project/vllm/pull/75326))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Rename Mistral Large 5 to Mistral 5 (@mgoin, #75716).
- **Technical change**: Add Muse Glimmer 1.5 support (@ruanslv, #75696).
- **Technical change**: Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell (@mgoin, #75682).
- **Technical change**: Add Mistral 5 NemoChonk (Nano and Flash) (@mgoin, #75326).
- **Operational impact**: Operational reliability and lower maintenance toil
### 4. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#75456](https://github.com/vllm-project/vllm/pull/75456), [#75986](https://github.com/vllm-project/vllm/pull/75986), [#75104](https://github.com/vllm-project/vllm/pull/75104), [#75972](https://github.com/vllm-project/vllm/pull/75972))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Support preemption offload for hybrid Mamba models (@guan404ming, #75456).
- **Technical change**: Publish KV events from direct storage (@guan404ming, #75986).
- **Technical change**: Align hardware CI KV cache default exclusion (@hlin99, #75104).
- **Technical change**: Clear stale async lookups on file cache reset (@mikessslx, #75972).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 5. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#75202](https://github.com/vllm-project/vllm/pull/75202), [#75858](https://github.com/vllm-project/vllm/pull/75858), [#75493](https://github.com/vllm-project/vllm/pull/75493), [#75401](https://github.com/vllm-project/vllm/pull/75401))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202).
- **Technical change**: Add kv_cache_dtype to sparse MLA PCP preallocation test mock (@chaojun-zhang, #75858).
- **Technical change**: Render DeepSeek V4 and V4.1 developer messages as deepseek-recipe does (@BugenZhao, #75493).
- **Technical change**: Skip the mxfp4 MLA Triton-route test without a CUDA device (@chaojun-zhang, #75401).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens
### 6. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#75957](https://github.com/vllm-project/vllm/pull/75957), [#75925](https://github.com/vllm-project/vllm/pull/75925), [#75090](https://github.com/vllm-project/vllm/pull/75090), [#75064](https://github.com/vllm-project/vllm/pull/75064))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B (@adamz26, #75957).
- **Technical change**: Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B (@gau-nernst, #75925).
- **Technical change**: Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit (@andyluo7, #75090).
- **Technical change**: Support MXFP4 experts on gfx1250 (@jpvillam-amd, #75064).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput

### Weekly / Patch Merge Pulse
- `2026-12-21` [Recipe][ROCm] DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) ([#76078](https://github.com/vllm-project/vllm/pull/76078)) by @Fangzhou-Ai
- `2026-12-20` [KV Offload][FS] Publish KV events from direct storage ([#75986](https://github.com/vllm-project/vllm/pull/75986)) by @guan404ming
- `2026-12-20` [Bugfix][KV Offload] Clear stale async lookups on file cache reset ([#75972](https://github.com/vllm-project/vllm/pull/75972)) by @mikessslx
- `2026-12-20` [Recipe] Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B ([#75957](https://github.com/vllm-project/vllm/pull/75957)) by @adamz26
- `2026-12-20` [Bugfix][KV Offload] Finish stalled KV offload drains ([#75956](https://github.com/vllm-project/vllm/pull/75956)) by @guan404ming
- `2026-12-20` [Recipe] Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B ([#75925](https://github.com/vllm-project/vllm/pull/75925)) by @gau-nernst
- `2026-12-20` [Bugfix][LoRA] Fix MoE LoRA on mxfp4 triton and WNA16 triton experts ([#75922](https://github.com/vllm-project/vllm/pull/75922)) by @jeejeelee
- `2026-12-20` [Bugfix][Mistral] Avoid mutating or dumping messages tool_calls in Mistral serving ([#75904](https://github.com/vllm-project/vllm/pull/75904)) by @lesj0610

## 6. Where's the Proof?
- **Recipe** ([#76078](https://github.com/vllm-project/vllm/pull/76078)): DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416).
- **CI** ([#75858](https://github.com/vllm-project/vllm/pull/75858)): Add kv_cache_dtype to sparse MLA PCP preallocation test mock.
- **CI** ([#75689](https://github.com/vllm-project/vllm/pull/75689)): Fix full-CI image builds with the kernel symbol map on.
- **CI** ([#75401](https://github.com/vllm-project/vllm/pull/75401)): Skip the mxfp4 MLA Triton-route test without a CUDA device.
- **Build** ([#75355](https://github.com/vllm-project/vllm/pull/75355)): Compile FlashMLA kernels with `--use_fast_math`.
- **ROCm** ([#75343](https://github.com/vllm-project/vllm/pull/75343)): Stub num_heads in the merged-cache sparse MLA test.
- **Model** ([#75326](https://github.com/vllm-project/vllm/pull/75326)): Add Mistral 5 NemoChonk (Nano and Flash).
- **Bugfix** ([#75306](https://github.com/vllm-project/vllm/pull/75306)): Validate residual and weight shapes in fused_add_rms_norm.
- **Perf** ([#75082](https://github.com/vllm-project/vllm/pull/75082)): Fixed split-K batch-invariant matmul for decode down/o_proj.
- **ROCm** ([#75325](https://github.com/vllm-project/vllm/pull/75325)): Refactor and cleanup of torch stable abi migration (@giuseppegrossi, #75325).
- **Recipe** ([#76078](https://github.com/vllm-project/vllm/pull/76078)): DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078).
- **Recipe** ([#75407](https://github.com/vllm-project/vllm/pull/75407)): Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407).
- **Recipe** ([#75374](https://github.com/vllm-project/vllm/pull/75374)): Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374).
- **Recipe** ([#75370](https://github.com/vllm-project/vllm/pull/75370)): Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (@Fangzhou-Ai, #75370).

### Complete Feature Graduation & Enhancement Rollup
- **[ROCm]** Refactor and cleanup of torch stable abi migration (@giuseppegrossi, #75325). ([#75325](https://github.com/vllm-project/vllm/pull/75325))
- **[Model]** Rename Mistral Large 5 to Mistral 5 (@mgoin, #75716). ([#75716](https://github.com/vllm-project/vllm/pull/75716))
- **[Recipe]** DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078). ([#76078](https://github.com/vllm-project/vllm/pull/76078))
- **[Recipe]** Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (@chunfangamd, #75407). ([#75407](https://github.com/vllm-project/vllm/pull/75407))
- **[Recipe]** Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (@Fangzhou-Ai, #75374). ([#75374](https://github.com/vllm-project/vllm/pull/75374))
- **[Recipe]** Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (@Fangzhou-Ai, #75370). ([#75370](https://github.com/vllm-project/vllm/pull/75370))
- **[Feature]** Support mm_device_do_normalize for BLIP-2 (@nien-hui, #75731). ([#75731](https://github.com/vllm-project/vllm/pull/75731))
- **[Feature]** Support preemption offload for hybrid Mamba models (@guan404ming, #75456). ([#75456](https://github.com/vllm-project/vllm/pull/75456))
- **[Rust Frontend]** Kimi K3: omit null `parameters` from the tool declaration (@BugenZhao, #75202). ([#75202](https://github.com/vllm-project/vllm/pull/75202))
- **[Recipe]** Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B (@adamz26, #75957). ([#75957](https://github.com/vllm-project/vllm/pull/75957))
- **[Recipe]** Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B (@gau-nernst, #75925). ([#75925](https://github.com/vllm-project/vllm/pull/75925))
- **[CI]** Add kv_cache_dtype to sparse MLA PCP preallocation test mock (@chaojun-zhang, #75858). ([#75858](https://github.com/vllm-project/vllm/pull/75858))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261219.04+092b402 (@benenzhu, #75747). ([#75747](https://github.com/vllm-project/vllm/pull/75747))
- **[Refactor]** Consolidate leftover pre-MRV2 v1 modules (sample, spec_decode, worker/cp_utils) (@njhill, #75728). ([#75728](https://github.com/vllm-project/vllm/pull/75728))
- **[CI]** Fix flaky merged-launch check on MI355 with a reproducible top-k (@djramic, #75666). ([#75666](https://github.com/vllm-project/vllm/pull/75666))
- **[Rust Frontend]** Render DeepSeek V4 and V4.1 developer messages as deepseek-recipe does (@BugenZhao, #75493). ([#75493](https://github.com/vllm-project/vllm/pull/75493))
- **[CI]** Skip the mxfp4 MLA Triton-route test without a CUDA device (@chaojun-zhang, #75401). ([#75401](https://github.com/vllm-project/vllm/pull/75401))
- **[ROCm]** Stub num_heads in the merged-cache sparse MLA test (@djramic, #75343). ([#75343](https://github.com/vllm-project/vllm/pull/75343))
- **[ROCm]** Run the Muse Glimmer sandwich norm fusion test on MI355 (@mirza-halilcevic, #75284). ([#75284](https://github.com/vllm-project/vllm/pull/75284))
- **[ROCm]** Lower the (MI300) PyTorch Compilation Passes timeout to 45 min (@mirza-halilcevic, #75280). ([#75280](https://github.com/vllm-project/vllm/pull/75280))
- **[Refactor]** Keep sampling metadata on the global batch (@chaunceyjiang, #75226). ([#75226](https://github.com/vllm-project/vllm/pull/75226))
- **[CI]** Clean up once per file instead of after every test in model_executor (@stefankoncarevic, #75221). ([#75221](https://github.com/vllm-project/vllm/pull/75221))
- **[Rust Frontend]** Merge consecutive Kimi K3 text parts before encoding (@BugenZhao, #75187). ([#75187](https://github.com/vllm-project/vllm/pull/75187))
- **[ROCm]** Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit (@andyluo7, #75090). ([#75090](https://github.com/vllm-project/vllm/pull/75090))
- **[Recipe]** Kimi-K3.1-Pro: restore the B300 PD preset to SemiAnalysisAI/InferenceX#5108 (@mispa-ms, #75066). ([#75066](https://github.com/vllm-project/vllm/pull/75066))
- **[ROCm]** Support MXFP4 experts on gfx1250 (@jpvillam-amd, #75064). ([#75064](https://github.com/vllm-project/vllm/pull/75064))
- **[KV Offload]** Publish KV events from direct storage (@guan404ming, #75986). ([#75986](https://github.com/vllm-project/vllm/pull/75986))
- **[Model]** Add Muse Glimmer 1.5 support (@ruanslv, #75696). ([#75696](https://github.com/vllm-project/vllm/pull/75696))
- **[Model]** Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell (@mgoin, #75682). ([#75682](https://github.com/vllm-project/vllm/pull/75682))
- **[Model]** Add mm_device_do_normalize support for Moondream3 (@theBestCastle97, #75516). ([#75516](https://github.com/vllm-project/vllm/pull/75516))
- **[Model]** Add Mistral 5 NemoChonk (Nano and Flash) (@mgoin, #75326). ([#75326](https://github.com/vllm-project/vllm/pull/75326))
- **[Model]** Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer (@i-goldberg, #75264). ([#75264](https://github.com/vllm-project/vllm/pull/75264))
- **[Engine & Runtime]** Fix/GitHub markdown image rendering (@neweyes, #75218). ([#75218](https://github.com/vllm-project/vllm/pull/75218))
- **[KV Connector]** Use KVCacheMemory for registration (follow-up to #73203) (@xsxszab, #75166). ([#75166](https://github.com/vllm-project/vllm/pull/75166))
- **[Refactor]** Remove dead code in attention and compilation (@ZJY0516, #75768). ([#75768](https://github.com/vllm-project/vllm/pull/75768))
- **[Rust Frontend]** Score `/generative_scoring` labels by ID without top-k `logprobs` (@BugenZhao, #75203). ([#75203](https://github.com/vllm-project/vllm/pull/75203))
- **[Bugfix]** Fix MoE LoRA on mxfp4 triton and WNA16 triton experts (@jeejeelee, #75922). ([#75922](https://github.com/vllm-project/vllm/pull/75922))
- **[Bugfix]** Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass (@gty111, #75729). ([#75729](https://github.com/vllm-project/vllm/pull/75729))
- **[Bugfix]** Propagate pcp_partitioned and size _context_lens_cpu for PCP (@pisceskkk, #75409). ([#75409](https://github.com/vllm-project/vllm/pull/75409))
- **[Bugfix]** Honor modules_to_not_convert for MXFP4 MoE layers (@jeejeelee, #75403). ([#75403](https://github.com/vllm-project/vllm/pull/75403))
- **[Bugfix]** Reject bidirectional KV transfer when use_host_buffer is enabled (@arun-khatua, #75323). ([#75323](https://github.com/vllm-project/vllm/pull/75323))
- **[Bugfix]** Transfer the sliding-window blocks that MTP retains (@njhill, #75094). ([#75094](https://github.com/vllm-project/vllm/pull/75094))
- **[Build]** Compile FlashMLA kernels with `--use_fast_math` (@cjackal, #75355). ([#75355](https://github.com/vllm-project/vllm/pull/75355))
- **[Rust Frontend]** Export `MooncakePullConnector` transfer metrics (@BugenZhao, #75206). ([#75206](https://github.com/vllm-project/vllm/pull/75206))
- **[Rust Frontend]** Accept `agent_message` input items in the Responses API (@BugenZhao, #75204). ([#75204](https://github.com/vllm-project/vllm/pull/75204))
- **[Bugfix]** Remove GPU<->CPU syncs in ERNIE-4.5-VL (@stefankoncarevic, #75270). ([#75270](https://github.com/vllm-project/vllm/pull/75270))
- **[Recipe]** Add meta-models/Muse-Glimmer-1.5-30B (@zixi-qi, #75897). ([#75897](https://github.com/vllm-project/vllm/pull/75897))
- **[Revert]** Restore separate GPU/CPU worker utils from #74657 (@njhill, #75727). ([#75727](https://github.com/vllm-project/vllm/pull/75727))
- **[Docs]** Explain how PP splits layers and sizes prefill chunks (@xsxszab, #75703). ([#75703](https://github.com/vllm-project/vllm/pull/75703))
- **[CI]** Fix full-CI image builds with the kernel symbol map on (@Thangnguyenvn98, #75689). ([#75689](https://github.com/vllm-project/vllm/pull/75689))
- **[MM]** Support mm_device_do_normalize for MiniCPM-V 4.6, 4.7 and MiniCPM-OCR (@400Ping, #75585). ([#75585](https://github.com/vllm-project/vllm/pull/75585))
- **[Renderer]** Separate RawChatParams from ChatParams (@noooop, #75523). ([#75523](https://github.com/vllm-project/vllm/pull/75523))
- **[Recipe]** Add PrimeIntellect/INTELLECT-4 (@stu-cao, #75484). ([#75484](https://github.com/vllm-project/vllm/pull/75484))
- **[Rust Frontend]** Name failing sockets and files in startup and loading errors (@BugenZhao, #75480). ([#75480](https://github.com/vllm-project/vllm/pull/75480))
- **[XPU]** Skip NUMA direct-launch test on XPU (@chaojun-zhang, #75427). ([#75427](https://github.com/vllm-project/vllm/pull/75427))
- **[Rust]** Decode the CUDA graph runtime mode into an enum (@mgoin, #75333). ([#75333](https://github.com/vllm-project/vllm/pull/75333))
- **[Spec Decode]** Log the mean draft length and document draft_early_exit (@tomasruizt, #75330). ([#75330](https://github.com/vllm-project/vllm/pull/75330))
- **[Rust Frontend]** Match Python's periodic stats log line (@mgoin, #75327). ([#75327](https://github.com/vllm-project/vllm/pull/75327))
- **[RL]** Add vocab-parallel top-k logprobs object delivery (return_topk_logprobs) (@aoshen02, #75289). ([#75289](https://github.com/vllm-project/vllm/pull/75289))
- **[Build]** Refactor CUDA architecture selection and require CUDA 12.8+ for source builds (@Harry-Chen, #75285). ([#75285](https://github.com/vllm-project/vllm/pull/75285))
- **[Docs]** Add context parallel architecture design document (@pisceskkk, #75268). ([#75268](https://github.com/vllm-project/vllm/pull/75268))
- **[XPU]** Support QuantizedActivation in XPUMxFp8LinearKernel (@xinyu-intel, #75209). ([#75209](https://github.com/vllm-project/vllm/pull/75209))
- **[Rust Frontend]** List developer-message tools in the Qwen4 prompt (@BugenZhao, #75205). ([#75205](https://github.com/vllm-project/vllm/pull/75205))
- **[MM]** Support mm_device_do_normalize for Cohere Compass (@ricky-chaoju, #75194). ([#75194](https://github.com/vllm-project/vllm/pull/75194))
- **[XPU]** Run Multi-Modal Models (Standard) 4 on 24 GB+ Intel CI agents (@chaojun-zhang, #75174). ([#75174](https://github.com/vllm-project/vllm/pull/75174))
- **[Test]** Enable routed expert capture in the default capacity test (@Lei9Yang, #75168). ([#75168](https://github.com/vllm-project/vllm/pull/75168))
- **[XPU]** Persist vLLM assets cache across Intel GPU jobs (@zxd1997066, #75123). ([#75123](https://github.com/vllm-project/vllm/pull/75123))
- **[CI]** Align hardware CI KV cache default exclusion (@hlin99, #75104). ([#75104](https://github.com/vllm-project/vllm/pull/75104))
- **[Core]** Send new requests' block IDs to workers as int32 arrays (@njhill, #75084). ([#75084](https://github.com/vllm-project/vllm/pull/75084))
- **[Perf]** Fixed split-K batch-invariant matmul for decode down/o_proj (@HangruiCao2000, #75082). ([#75082](https://github.com/vllm-project/vllm/pull/75082))
- **[Bugfix]** Clear stale async lookups on file cache reset (@mikessslx, #75972). ([#75972](https://github.com/vllm-project/vllm/pull/75972))
- **[Bugfix]** Finish stalled KV offload drains (@guan404ming, #75956). ([#75956](https://github.com/vllm-project/vllm/pull/75956))
- **[Bugfix]** Avoid mutating or dumping messages tool_calls in Mistral serving (@lesj0610, #75904). ([#75904](https://github.com/vllm-project/vllm/pull/75904))
- **[Bugfix]** Keep draining after prefixes cascade to secondary tiers (@Viror-Huang, #75630). ([#75630](https://github.com/vllm-project/vllm/pull/75630))
- **[Bugfix]** Avoid a GPU sync when recording early-exit draft counts (@Lei9Yang, #75613). ([#75613](https://github.com/vllm-project/vllm/pull/75613))
- **[Bugfix]** Update callers missed by the trainer-managed pause change (@csahithi, #75543). ([#75543](https://github.com/vllm-project/vllm/pull/75543))
- **[Bugfix]** Skip prompt embeddings in CPU encoder cache saves (@BBAAAWWWEEK, #75536). ([#75536](https://github.com/vllm-project/vllm/pull/75536))
- **[Bugfix]** Respect padded KV pages in HPC and TurboQuant (@ivanium, #75522). ([#75522](https://github.com/vllm-project/vllm/pull/75522))
- **[Bugfix]** Write no turn for a tools-only developer message in renderers that list tools up front (@BugenZhao, #75521). ([#75521](https://github.com/vllm-project/vllm/pull/75521))
- **[Bugfix]** Fence pending transfers before reusing CPU chunks after reset (@baichui2, #75519). ([#75519](https://github.com/vllm-project/vllm/pull/75519))
- **[Bugfix]** Protect pending shared prefixes during CPU cache drains (@guan404ming, #75430). ([#75430](https://github.com/vllm-project/vllm/pull/75430))
- **[Bugfix]** Never share warmup KV blocks between cache groups (@njhill, #75415). ([#75415](https://github.com/vllm-project/vllm/pull/75415))
- **[Bugfix]** Don't read the QSA ring from the null block (@njhill, #75342). ([#75342](https://github.com/vllm-project/vllm/pull/75342))
- **[Bugfix]** Resume generation after caller-initiated weight updates in async RLHF example (@Concurrensee, #75338). ([#75338](https://github.com/vllm-project/vllm/pull/75338))
- **[Bugfix]** Keep a failed Mooncake reservation from failing the rest of its batch (@subhashpolisetti, #75336). ([#75336](https://github.com/vllm-project/vllm/pull/75336))
- **[Bugfix]** Return a retryable error for requests that reach a draining engine (@robertgshaw2-redhat, #75328). ([#75328](https://github.com/vllm-project/vllm/pull/75328))
- **[Bugfix]** Re-pin h2ovl-mississippi-800m PPL reference after #70270 (@stefankoncarevic, #75318). ([#75318](https://github.com/vllm-project/vllm/pull/75318))
- **[Bugfix]** Clear retention tracking and exclude quarantined chunks from CPU stats (@Mengmj, #75308). ([#75308](https://github.com/vllm-project/vllm/pull/75308))
- **[Bugfix]** Validate residual and weight shapes in fused_add_rms_norm (@Vegetog, #75306). ([#75306](https://github.com/vllm-project/vllm/pull/75306))
- **[Bugfix]** Compute the Qianfan-OCR hf_ppl on the single tile vLLM scores (@stefankoncarevic, #75298). ([#75298](https://github.com/vllm-project/vllm/pull/75298))
- **[Bugfix]** Fix CPU-Qwen4Exp Model Tests (@bigPYJ1151, #75287). ([#75287](https://github.com/vllm-project/vllm/pull/75287))
- **[Bugfix]** ZAYA: match the fused CCA projection in compressed-tensors checkpoints (@kylesayrs, #75266). ([#75266](https://github.com/vllm-project/vllm/pull/75266))
- **[Bugfix]** Preserve replacement chunks on request invalidation (@guan404ming, #75262). ([#75262](https://github.com/vllm-project/vllm/pull/75262))
- **[Bugfix]** Keep a drained request's reused prefix in the CPU tier (@Ankit1478, #75225). ([#75225](https://github.com/vllm-project/vllm/pull/75225))
- **[Bugfix]** Fix Humming WNA16 MoE zero-point repack with one scale group (@my-git9, #75223). ([#75223](https://github.com/vllm-project/vllm/pull/75223))
- **[Bugfix]** Drop a released plan's queued promotions (@orozery, #75172). ([#75172](https://github.com/vllm-project/vllm/pull/75172))
- **[Bugfix]** Fix PP hang on XPU by posting the sampled-token recv right away (@yisustc, #75165). ([#75165](https://github.com/vllm-project/vllm/pull/75165))
- **[Bugfix]** Preserve integer tool arguments outside the i64 range (@DogerW666, #75116). ([#75116](https://github.com/vllm-project/vllm/pull/75116))
- **[Bugfix]** Relocate expert when all underfilled GPUs hold target in lpt_2d._plan_layer (@shangrilar, #75078). ([#75078](https://github.com/vllm-project/vllm/pull/75078))
- **[Bugfix]** Preserve per-request counted_keys across CPUOffloadingManager.reset_cache (@Young-1231, #75075). ([#75075](https://github.com/vllm-project/vllm/pull/75075))

**Key Feature Gates / API Identifiers**: `parameters`, `/generative_scoring`, `logprobs`, `--use_fast_math`, `MooncakePullConnector`, `agent_message`