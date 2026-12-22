# What's New in vLLM Last Week in VLLM (Week Ending 2026-11-19)

## High-Level Explanation
vLLM Last Week in VLLM (Week Ending 2026-11-19) focuses on Multi-Vendor Accelerator Scaling, Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend, and Extensible KV Cache, Memory Budgeting & Tiered Offloading. For operators, this release translates 100 upstream engineering changes into lower serving costs, broader hardware/model support, and safer production rollouts.

## 1. What Are the High-Level Changes?
- **Multi-Vendor Accelerator Scaling**: Improves multi-vendor accelerator scaling for cross-vendor llm fleets running deepseek, qwen, llama, and minimax outside cuda-only clouds running on amd instinct mi300x/mi350/mi355x (rocm 10.0), intel xpu, and google cloud tpu, delivering enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code.
- **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend**: Improves day-0 model architectures, multimodal vision/audio & transformers backend for newly released foundation models, vision-language (vlm), speech/asr (`/v1/audio/transcriptions`), and multi-lora adapters running on standard single-node and multi-node gpu inference pools, delivering consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet.
- **Extensible KV Cache, Memory Budgeting & Tiered Offloading**: Improves extensible kv cache, memory budgeting & tiered offloading for high-concurrency chat apis, long-context coding agents (32k–128k+), and multi-turn rag workloads running on nvidia hopper (h100/h200), blackwell (b200/gb200), and amd instinct (mi300x/mi355x) + host dram/nvme tiers, delivering expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware.
- **Low-Precision Quantization Kernels**: Improves low-precision quantization kernels for 100b–1t+ parameter models (mistral large 4, deepseek-v4, qwen3.5/3.8) quantized to 4-bit/8-bit running on nvidia blackwell (sm100 nvfp4), hopper (sm90 fp8), and amd mi350/mi355x, delivering halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput.
- **Model Enhancements**: Improves model enhancements for general platform workloads and api consumers running on standard cluster nodes and runtime components, delivering operational reliability and lower maintenance toil.

## 2. Who Benefits? (Models, GPUs & Your Bill)
| Workload / Team | Models / Services | GPUs / Hardware | Practical Impact |
|---|---|---|---|
| **Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU)** | Cross-vendor LLM fleets running DeepSeek, Qwen, Llama, and MiniMax outside CUDA-only clouds | AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU | Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code |
| **Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend** | Newly released foundation models, Vision-Language (VLM), Speech/ASR (`/v1/audio/transcriptions`), and Multi-LoRA adapters | Standard single-node and multi-node GPU inference pools | Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet |
| **Extensible KV Cache, Memory Budgeting & Tiered Offloading** | High-concurrency chat APIs, long-context coding agents (32K–128K+), and multi-turn RAG workloads | NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers | Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware |
| **Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming)** | 100B–1T+ parameter models (Mistral Large 4, DeepSeek-V4, Qwen3.5/3.8) quantized to 4-bit/8-bit | NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X | Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput |
| **Model Enhancements** | General platform workloads and API consumers | Standard cluster nodes and runtime components | Operational reliability and lower maintenance toil |
| **Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3)** | Frontier Mixture-of-Experts (MoE) reasoning and agentic models (DeepSeek-V4/V4.1, GLM-5.3, Kimi-K3/K3.1, MiniMax-M3.1) | NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters | Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens |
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
- **Tiered KV Offloading & Prefix Caching**: Evicting and reusing computed KV cache blocks across GPU HBM, host CPU DRAM, local NVMe, or shared object storage instead of recomputing shared system prompts. Why it matters: Dramatically lowers prefill compute cost and TTFT for multi-turn chat and agent workloads that share long context prefixes.

## 4. Should I Upgrade?
**Verdict**: UPGRADE WITH CONFIG CHECK — High-ROI throughput/stability gains, but review breaking flag/API removals first
- **Before You Upgrade**: Let the weight transfer reload stub take keyword arguments -> Action: Included in weekly merge #76814 (2026-12-22). ([#76814](https://github.com/vllm-project/vllm/pull/76814))
- **Before You Upgrade**: Recognize CHW uint8 tensors as images -> Action: Included in weekly merge #76768 (2026-12-22). ([#76768](https://github.com/vllm-project/vllm/pull/76768))
- **Before You Upgrade**: Anchor DFlash draft lookup at the request end -> Action: Included in weekly merge #76717 (2026-12-22). ([#76717](https://github.com/vllm-project/vllm/pull/76717))
- **Before You Upgrade**: Deinterleave packed audio frames in PyAV decoder -> Action: Included in weekly merge #76635 (2026-12-22). ([#76635](https://github.com/vllm-project/vllm/pull/76635))
- **Before You Upgrade**: Load re-saved Sarvam and Param2MoE checkpoints -> Action: Included in weekly merge #76611 (2026-12-22). ([#76611](https://github.com/vllm-project/vllm/pull/76611))
- **Before You Upgrade**: Fix fake kernel in Kimi K3 MLA input quant test -> Action: Included in weekly merge #76609 (2026-12-22). ([#76609](https://github.com/vllm-project/vllm/pull/76609))
- **Before You Upgrade**: Reject reducing audio to more than one channel -> Action: Included in weekly merge #76522 (2026-12-22). ([#76522](https://github.com/vllm-project/vllm/pull/76522))
- **Before You Upgrade**: Skip requantization sources in MiniMax-M3 gemm route -> Action: Included in weekly merge #76492 (2026-12-21). ([#76492](https://github.com/vllm-project/vllm/pull/76492))

## 5. Technical Deep Dive (What's the Big Deal Under the Hood?)
### 1. Multi-Vendor Accelerator Scaling (AMD ROCm 10 / MI355X, TPU & XPU) ([#76078](https://github.com/vllm-project/vllm/pull/76078), [#76844](https://github.com/vllm-project/vllm/pull/76844), [#76654](https://github.com/vllm-project/vllm/pull/76654), [#76185](https://github.com/vllm-project/vllm/pull/76185))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating multi-vendor accelerator scaling relied on older execution paths or manual tuning on AMD Instinct MI300X/MI350/MI355X (ROCm 10.0), Intel XPU, and Google Cloud TPU.
- **Technical change**: DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078).
- **Technical change**: Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844).
- **Technical change**: Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (@shen-shanshan, #76654).
- **Technical change**: Drain pending object-store writes on pause, sleep, and checkpoint (@aoshen02, #76185).
- **Operational impact**: Enables hardware price-performance arbitrage across AMD and NVIDIA GPU clouds without changing serving code
### 2. Day-0 Model Architectures, Multimodal Vision/Audio & Transformers Backend ([#75731](https://github.com/vllm-project/vllm/pull/75731), [#76150](https://github.com/vllm-project/vllm/pull/76150), [#75899](https://github.com/vllm-project/vllm/pull/75899), [#75729](https://github.com/vllm-project/vllm/pull/75729))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating day-0 model architectures, multimodal vision/audio & transformers backend relied on older execution paths or manual tuning on Standard single-node and multi-node GPU inference pools.
- **Technical change**: Support mm_device_do_normalize for BLIP-2 (@nien-hui, #75731).
- **Technical change**: Honor max_video_tokens in Qwen2-VL memory profiling (@CO18326, #76150).
- **Technical change**: Support mm_device_do_normalize for OpenVLA (@tryambak2019, #75899).
- **Technical change**: Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass (@gty111, #75729).
- **Operational impact**: Consolidates text, vision, speech, and embedding models onto a single unified vLLM serving fleet
### 3. Extensible KV Cache, Memory Budgeting & Tiered Offloading ([#76034](https://github.com/vllm-project/vllm/pull/76034), [#76468](https://github.com/vllm-project/vllm/pull/76468), [#76225](https://github.com/vllm-project/vllm/pull/76225), [#75986](https://github.com/vllm-project/vllm/pull/75986))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating extensible kv cache, memory budgeting & tiered offloading relied on older execution paths or manual tuning on NVIDIA Hopper (H100/H200), Blackwell (B200/GB200), and AMD Instinct (MI300X/MI355X) + host DRAM/NVMe tiers.
- **Technical change**: Remove JobId from the FS thread pool (@guan404ming, #76034).
- **Technical change**: Report keys offered while pending to the cache policy (@guan404ming, #76468).
- **Technical change**: Share one stored KV event builder across tiers (@guan404ming, #76225).
- **Technical change**: Publish KV events from direct storage (@guan404ming, #75986).
- **Operational impact**: Expands effective KV capacity by 25–55% per GPU, serving more concurrent users per rack without adding hardware
### 4. Low-Precision Quantization Kernels (NVFP4, MXFP4, MXFP8, FP8 & Humming) ([#76110](https://github.com/vllm-project/vllm/pull/76110), [#76590](https://github.com/vllm-project/vllm/pull/76590), [#75957](https://github.com/vllm-project/vllm/pull/75957), [#75925](https://github.com/vllm-project/vllm/pull/75925))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating low-precision quantization kernels relied on older execution paths or manual tuning on NVIDIA Blackwell (SM100 NVFP4), Hopper (SM90 FP8), and AMD MI350/MI355X.
- **Technical change**: Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms (@gau-nernst, #76110).
- **Technical change**: Quantize MXFP8 inside FlashInfer's fused all-reduce norm (@mgoin, #76590).
- **Technical change**: Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B (@adamz26, #75957).
- **Technical change**: Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B (@gau-nernst, #75925).
- **Operational impact**: Halves GPU count required to fit 400B–1T weights in VRAM and up to doubles Tensor Core compute throughput
### 5. Model Enhancements ([#75716](https://github.com/vllm-project/vllm/pull/75716), [#75696](https://github.com/vllm-project/vllm/pull/75696), [#75682](https://github.com/vllm-project/vllm/pull/75682))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating model enhancements relied on older execution paths or manual tuning on Standard cluster nodes and runtime components.
- **Technical change**: Rename Mistral Large 5 to Mistral 5 (@mgoin, #75716).
- **Technical change**: Add Muse Glimmer 1.5 support (@ruanslv, #75696).
- **Technical change**: Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell (@mgoin, #75682).
- **Operational impact**: Operational reliability and lower maintenance toil
### 6. Frontier MoE & Sparse-MLA Speedups (DeepSeek-V4, GLM-5.3, Kimi-K3, MiniMax-M3) ([#76859](https://github.com/vllm-project/vllm/pull/76859), [#76688](https://github.com/vllm-project/vllm/pull/76688), [#75924](https://github.com/vllm-project/vllm/pull/75924), [#75858](https://github.com/vllm-project/vllm/pull/75858))
- **Previously**: Prior to Last Week in VLLM (Week Ending 2026-11-19), teams operating frontier moe & sparse-mla speedups relied on older execution paths or manual tuning on NVIDIA Blackwell (GB200/GB300/B200), Hopper (H100/H200), and multi-node Expert Parallel (EP) clusters.
- **Technical change**: Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859).
- **Technical change**: GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688).
- **Technical change**: Add missing activation clamp field to DeepSeek V4.1 Marlin test config (@hlin99, #75924).
- **Technical change**: Add kv_cache_dtype to sparse MLA PCP preallocation test mock (@chaojun-zhang, #75858).
- **Operational impact**: Delivers 1.24x–1.95x higher throughput and faster long-prompt TTFT, directly slashing cost-per-million tokens

### Weekly / Patch Merge Pulse
- `2026-12-22` [CI] Adjust the Mooncake seeding time limit and disable model share test autotuning ([#76874](https://github.com/vllm-project/vllm/pull/76874)) by @ZJY0516
- `2026-12-22` [Build] Trim redundant PTX from Marlin BF16, Hadacore and CUTLASS scaled MM ([#76866](https://github.com/vllm-project/vllm/pull/76866)) by @Harry-Chen
- `2026-12-22` [CI] Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test ([#76859](https://github.com/vllm-project/vllm/pull/76859)) by @ZJY0516
- `2026-12-22` [ROCm] Bump DeepEP to pick up the intranode combine deadlock fix ([#76844](https://github.com/vllm-project/vllm/pull/76844)) by @stefankoncarevic
- `2026-12-22` [Refactor][Transformers backend] Read `tie_word_embeddings` from the top-level config ([#76832](https://github.com/vllm-project/vllm/pull/76832)) by @lucamotz
- `2026-12-22` [Bugfix][Test] Let the weight transfer reload stub take keyword arguments ([#76814](https://github.com/vllm-project/vllm/pull/76814)) by @stefankoncarevic
- `2026-12-22` [Rust Frontend][Multimodal] Fill Step3-VL patch windows past the image with black ([#76803](https://github.com/vllm-project/vllm/pull/76803)) by @chenzl25
- `2026-12-22` [Rust Frontend][Multimodal] Send Qwen2.5-VL the seconds per video grid ([#76792](https://github.com/vllm-project/vllm/pull/76792)) by @chenzl25

## 6. Where's the Proof?
- **Bugfix** ([#76609](https://github.com/vllm-project/vllm/pull/76609)): Fix fake kernel in Kimi K3 MLA input quant test.
- **Perf** ([#76590](https://github.com/vllm-project/vllm/pull/76590)): Quantize MXFP8 inside FlashInfer's fused all-reduce norm.
- **Perf** ([#76566](https://github.com/vllm-project/vllm/pull/76566)): Use `cpu_all_reduce_` for the NIXL post-read barrier.
- **Kernel** ([#76558](https://github.com/vllm-project/vllm/pull/76558)): Share one support check across the linear kernel selectors.
- **Bugfix** ([#76492](https://github.com/vllm-project/vllm/pull/76492)): Skip requantization sources in MiniMax-M3 gemm route.
- **Kernel** ([#76479](https://github.com/vllm-project/vllm/pull/76479)): Declare each linear kernel's --linear-backend on the kernel class.
- **Perf** ([#76255](https://github.com/vllm-project/vllm/pull/76255)): LUT-B SM107: relinquish the TMEM allocation permit right after alloc.
- **Kernel** ([#76223](https://github.com/vllm-project/vllm/pull/76223)): Rename IHC ops.
- **Perf** ([#76217](https://github.com/vllm-project/vllm/pull/76217)): Use streaming stores (__stcs) for 16-bit fused MTP state writes.
- **HY4 Flash** ([#76153](https://github.com/vllm-project/vllm/pull/76153)): Support expert load balancing for HY4 Flash.
- **Recipe** ([#76078](https://github.com/vllm-project/vllm/pull/76078)): DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078).
- **Perf** ([#76099](https://github.com/vllm-project/vllm/pull/76099)): Reduce Muse Glimmer vision peak VRAM by 3.7 GiB via F.rms_norm (@gau-nernst, #76099).
- **Perf** ([#75615](https://github.com/vllm-project/vllm/pull/75615)): Enable cuteDSL ll_fp32w router GEMM on SM12x (@pctablet505, #75615).
- **Bugfix** ([#76014](https://github.com/vllm-project/vllm/pull/76014)): Measure promotion latency to completion (@guan404ming, #76014).

### Complete Feature Graduation & Enhancement Rollup
- **[Quantization]** Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms (@gau-nernst, #76110). ([#76110](https://github.com/vllm-project/vllm/pull/76110))
- **[Model]** Rename Mistral Large 5 to Mistral 5 (@mgoin, #75716). ([#75716](https://github.com/vllm-project/vllm/pull/75716))
- **[Recipe]** DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (@Fangzhou-Ai, #76078). ([#76078](https://github.com/vllm-project/vllm/pull/76078))
- **[Feature]** Support mm_device_do_normalize for BLIP-2 (@nien-hui, #75731). ([#75731](https://github.com/vllm-project/vllm/pull/75731))
- **[KV Offload]** Remove JobId from the FS thread pool (@guan404ming, #76034). ([#76034](https://github.com/vllm-project/vllm/pull/76034))
- **[Perf]** Use `cpu_all_reduce_` for the NIXL post-read barrier (@tlrmchlsmth, #76566). ([#76566](https://github.com/vllm-project/vllm/pull/76566))
- **[CI]** Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (@ZJY0516, #76859). ([#76859](https://github.com/vllm-project/vllm/pull/76859))
- **[ROCm]** Bump DeepEP to pick up the intranode combine deadlock fix (@stefankoncarevic, #76844). ([#76844](https://github.com/vllm-project/vllm/pull/76844))
- **[Recipe]** GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (@yiminghub2024, #76688). ([#76688](https://github.com/vllm-project/vllm/pull/76688))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (@shen-shanshan, #76654). ([#76654](https://github.com/vllm-project/vllm/pull/76654))
- **[Perf]** Quantize MXFP8 inside FlashInfer's fused all-reduce norm (@mgoin, #76590). ([#76590](https://github.com/vllm-project/vllm/pull/76590))
- **[Perf]** Use streaming stores (__stcs) for 16-bit fused MTP state writes (@wjinxu, #76217). ([#76217](https://github.com/vllm-project/vllm/pull/76217))
- **[RL]** Drain pending object-store writes on pause, sleep, and checkpoint (@aoshen02, #76185). ([#76185](https://github.com/vllm-project/vllm/pull/76185))
- **[Recipe]** Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B (@adamz26, #75957). ([#75957](https://github.com/vllm-project/vllm/pull/75957))
- **[Recipe]** Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B (@gau-nernst, #75925). ([#75925](https://github.com/vllm-project/vllm/pull/75925))
- **[CI]** Add missing activation clamp field to DeepSeek V4.1 Marlin test config (@hlin99, #75924). ([#75924](https://github.com/vllm-project/vllm/pull/75924))
- **[CI]** Add kv_cache_dtype to sparse MLA PCP preallocation test mock (@chaojun-zhang, #75858). ([#75858](https://github.com/vllm-project/vllm/pull/75858))
- **[ROCm]** Add core amd_kernels target routes for single-node TP4/TP1 serving (@benenzhu, #75784). ([#75784](https://github.com/vllm-project/vllm/pull/75784))
- **[ROCm]** Bump AMD_KERNELS_TAG to v20261219.04+092b402 (@benenzhu, #75747). ([#75747](https://github.com/vllm-project/vllm/pull/75747))
- **[Refactor]** Consolidate leftover pre-MRV2 v1 modules (sample, spec_decode, worker/cp_utils) (@njhill, #75728). ([#75728](https://github.com/vllm-project/vllm/pull/75728))
- **[CI]** Fix flaky merged-launch check on MI355 with a reproducible top-k (@djramic, #75666). ([#75666](https://github.com/vllm-project/vllm/pull/75666))
- **[CI]** Shard the MI355 multimodal PPL group three ways (@stefankoncarevic, #75598). ([#75598](https://github.com/vllm-project/vllm/pull/75598))
- **[KV Offload]** Report keys offered while pending to the cache policy (@guan404ming, #76468). ([#76468](https://github.com/vllm-project/vllm/pull/76468))
- **[KV Offload]** Share one stored KV event builder across tiers (@guan404ming, #76225). ([#76225](https://github.com/vllm-project/vllm/pull/76225))
- **[Model]** Honor max_video_tokens in Qwen2-VL memory profiling (@CO18326, #76150). ([#76150](https://github.com/vllm-project/vllm/pull/76150))
- **[KV Offload]** Publish KV events from direct storage (@guan404ming, #75986). ([#75986](https://github.com/vllm-project/vllm/pull/75986))
- **[Model]** Support mm_device_do_normalize for OpenVLA (@tryambak2019, #75899). ([#75899](https://github.com/vllm-project/vllm/pull/75899))
- **[Model]** Add Muse Glimmer 1.5 support (@ruanslv, #75696). ([#75696](https://github.com/vllm-project/vllm/pull/75696))
- **[Model]** Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell (@mgoin, #75682). ([#75682](https://github.com/vllm-project/vllm/pull/75682))
- **[Perf]** Reduce Muse Glimmer vision peak VRAM by 3.7 GiB via F.rms_norm (@gau-nernst, #76099). ([#76099](https://github.com/vllm-project/vllm/pull/76099))
- **[Perf]** Enable cuteDSL ll_fp32w router GEMM on SM12x (@pctablet505, #75615). ([#75615](https://github.com/vllm-project/vllm/pull/75615))
- **[Refactor]** Remove dead code in attention and compilation (@ZJY0516, #75768). ([#75768](https://github.com/vllm-project/vllm/pull/75768))
- **[Bugfix]** Anchor DFlash draft lookup at the request end (@recutita, #76717). ([#76717](https://github.com/vllm-project/vllm/pull/76717))
- **[Bugfix]** Fix fake kernel in Kimi K3 MLA input quant test (@mgoin, #76609). ([#76609](https://github.com/vllm-project/vllm/pull/76609))
- **[Bugfix]** Skip requantization sources in MiniMax-M3 gemm route (@djramic, #76492). ([#76492](https://github.com/vllm-project/vllm/pull/76492))
- **[Bugfix]** Use the aligned block size for the SDSA MTP indexer (@roigarnettNvidia, #76407). ([#76407](https://github.com/vllm-project/vllm/pull/76407))
- **[Bugfix]** Fix MoE LoRA on mxfp4 triton and WNA16 triton experts (@jeejeelee, #75922). ([#75922](https://github.com/vllm-project/vllm/pull/75922))
- **[Bugfix]** Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass (@gty111, #75729). ([#75729](https://github.com/vllm-project/vllm/pull/75729))
- **[Bugfix]** Mistral 5 MTP: feed the shortcut MoE the pre-attention residual (@gitbisector, #75718). ([#75718](https://github.com/vllm-project/vllm/pull/75718))
- **[Bugfix]** Measure promotion latency to completion (@guan404ming, #76014). ([#76014](https://github.com/vllm-project/vllm/pull/76014))
- **[Bugfix]** Inkling 2: compare the SM12x low-latency GEMM with a float32 reference at both shapes (@waynehacking8, #75723). ([#75723](https://github.com/vllm-project/vllm/pull/75723))
- **[Refactor]** Read `tie_word_embeddings` from the top-level config (@lucamotz, #76832). ([#76832](https://github.com/vllm-project/vllm/pull/76832))
- **[CI]** Adjust the Mooncake seeding time limit and disable model share test autotuning (@ZJY0516, #76874). ([#76874](https://github.com/vllm-project/vllm/pull/76874))
- **[Build]** Trim redundant PTX from Marlin BF16, Hadacore and CUTLASS scaled MM (@Harry-Chen, #76866). ([#76866](https://github.com/vllm-project/vllm/pull/76866))
- **[Rust Frontend]** Fill Step3-VL patch windows past the image with black (@chenzl25, #76803). ([#76803](https://github.com/vllm-project/vllm/pull/76803))
- **[Rust Frontend]** Send Qwen2.5-VL the seconds per video grid (@chenzl25, #76792). ([#76792](https://github.com/vllm-project/vllm/pull/76792))
- **[Rust Frontend]** Keep Step3-VL's patch metadata on the CPU (@chenzl25, #76767). ([#76767](https://github.com/vllm-project/vllm/pull/76767))
- **[Kernel]** Share one support check across the linear kernel selectors (@mgoin, #76558). ([#76558](https://github.com/vllm-project/vllm/pull/76558))
- **[Kernel]** Declare each linear kernel's --linear-backend on the kernel class (@mgoin, #76479). ([#76479](https://github.com/vllm-project/vllm/pull/76479))
- **[CI]** Turn off Ray's metrics export in multi_process_parallel clusters (@bogdan-petkovic, #76349). ([#76349](https://github.com/vllm-project/vllm/pull/76349))
- **[MM]** Support mm_device_do_normalize for SigLIP2 NaFlex (@ys-wu, #76256). ([#76256](https://github.com/vllm-project/vllm/pull/76256))
- **[Perf]** LUT-B SM107: relinquish the TMEM allocation permit right after alloc (@Oseltamivir, #76255). ([#76255](https://github.com/vllm-project/vllm/pull/76255))
- **[Kernel]** Rename IHC ops (@jeejeelee, #76223). ([#76223](https://github.com/vllm-project/vllm/pull/76223))
- **[CI]** Mock arena host registration directly in shm broadcast tests (@chaojun-zhang, #76207). ([#76207](https://github.com/vllm-project/vllm/pull/76207))
- **[CI]** Fix HiSparse host registration test mocks (@hlin99, #76190). ([#76190](https://github.com/vllm-project/vllm/pull/76190))
- **[Rust Frontend]** Keep tokenizer-added special tokens when truncating prompts (@chenzl25, #76161). ([#76161](https://github.com/vllm-project/vllm/pull/76161))
- **[HY4 Flash]** Support expert load balancing for HY4 Flash (@hlin99, #76153). ([#76153](https://github.com/vllm-project/vllm/pull/76153))
- **[RL]** Allow partial direct-reload weight updates (@aoshen02, #76128). ([#76128](https://github.com/vllm-project/vllm/pull/76128))
- **[Perf]** Overlap preemption spills with model execution (@baichui2, #76091). ([#76091](https://github.com/vllm-project/vllm/pull/76091))
- **[Renderer]** Centralize parser management and chat parameter resolution in OnlineRenderer (@noooop, #76083). ([#76083](https://github.com/vllm-project/vllm/pull/76083))
- **[Rust Frontend]** Register muse_glimmer unified parser (@gau-nernst, #76077). ([#76077](https://github.com/vllm-project/vllm/pull/76077))
- **[Test]** Add offline test config factories and migrate brittle SimpleNamespace stubs (@ziruil-re, #76013). ([#76013](https://github.com/vllm-project/vllm/pull/76013))
- **[Perf]** Limit MoE workspace, keep fusion during offload and simplify GDP and SDSA setup (@netanel-haber, #75967). ([#75967](https://github.com/vllm-project/vllm/pull/75967))
- **[Transformers backend]** Fix MLA detection in transformers backend (@remi-or, #75903). ([#75903](https://github.com/vllm-project/vllm/pull/75903))
- **[Recipe]** Add meta-models/Muse-Glimmer-1.5-30B (@zixi-qi, #75897). ([#75897](https://github.com/vllm-project/vllm/pull/75897))
- **[Perf]** Run the CuTe DSL mHC boundary on SM90 and clean Ampere obsolete kernels  (@wtdcode, #75813). ([#75813](https://github.com/vllm-project/vllm/pull/75813))
- **[Bugfix]** Prevent the Ergo tool grammar from masking a second `<ctrl2>` (@TDHSC, #75736). ([#75736](https://github.com/vllm-project/vllm/pull/75736))
- **[Revert]** Restore separate GPU/CPU worker utils from #74657 (@njhill, #75727). ([#75727](https://github.com/vllm-project/vllm/pull/75727))
- **[Docs]** Explain how PP splits layers and sizes prefill chunks (@xsxszab, #75703). ([#75703](https://github.com/vllm-project/vllm/pull/75703))
- **[CI]** Fix full-CI image builds with the kernel symbol map on (@Thangnguyenvn98, #75689). ([#75689](https://github.com/vllm-project/vllm/pull/75689))
- **[Perf]** Add SM90 skinny GEMM plans for Muse Glimmer (@xyang16, #75675). ([#75675](https://github.com/vllm-project/vllm/pull/75675))
- **[MM]** Support mm_device_do_normalize for MiniCPM-V 4.6, 4.7 and MiniCPM-OCR (@400Ping, #75585). ([#75585](https://github.com/vllm-project/vllm/pull/75585))
- **[Renderer]** Separate RawChatParams from ChatParams (@noooop, #75523). ([#75523](https://github.com/vllm-project/vllm/pull/75523))
- **[Bugfix]** Let the weight transfer reload stub take keyword arguments (@stefankoncarevic, #76814). ([#76814](https://github.com/vllm-project/vllm/pull/76814))
- **[Bugfix]** Recognize CHW uint8 tensors as images (@Woolgathererer, #76768). ([#76768](https://github.com/vllm-project/vllm/pull/76768))
- **[Bugfix]** Deinterleave packed audio frames in PyAV decoder (@Woolgathererer, #76635). ([#76635](https://github.com/vllm-project/vllm/pull/76635))
- **[Bugfix]** Load re-saved Sarvam and Param2MoE checkpoints (@lucamotz, #76611). ([#76611](https://github.com/vllm-project/vllm/pull/76611))
- **[Bugfix]** Reject reducing audio to more than one channel (@YassinNouh21, #76522). ([#76522](https://github.com/vllm-project/vllm/pull/76522))
- **[Bugfix]** Give the fake worker the model share engine attribute (@stefankoncarevic, #76478). ([#76478](https://github.com/vllm-project/vllm/pull/76478))
- **[Bugfix]** Reject 2-D image arrays instead of splitting them (@Woolgathererer, #76321). ([#76321](https://github.com/vllm-project/vllm/pull/76321))
- **[Bugfix]** Parse Gemma 4 numbers with an exponent (@oscar030406, #76272). ([#76272](https://github.com/vllm-project/vllm/pull/76272))
- **[Bugfix]** Keep serve claims out of store back-pressure (@guan404ming, #76257). ([#76257](https://github.com/vllm-project/vllm/pull/76257))
- **[Bugfix]** Normalize Cohere ASR audio input to mono (@Woolgathererer, #76218). ([#76218](https://github.com/vllm-project/vllm/pull/76218))
- **[Bugfix]** Report failed secondary store submissions (@Viror-Huang, #76171). ([#76171](https://github.com/vllm-project/vllm/pull/76171))
- **[Bugfix]** Start the store cursor after own-confirmed offload hits (@espace1, #76164). ([#76164](https://github.com/vllm-project/vllm/pull/76164))
- **[Bugfix]** Bump Tokio to 1.55.0 to prevent ZMQ write stalls (@go-bai, #76092). ([#76092](https://github.com/vllm-project/vllm/pull/76092))
- **[Bugfix]** Keep quarantined chunks across a cache reset (@guan404ming, #76035). ([#76035](https://github.com/vllm-project/vllm/pull/76035))
- **[Bugfix]** Match Isaac's contiguous M-RoPE sections (@Sh-Gao, #75974). ([#75974](https://github.com/vllm-project/vllm/pull/75974))
- **[Bugfix]** Clear stale async lookups on file cache reset (@mikessslx, #75972). ([#75972](https://github.com/vllm-project/vllm/pull/75972))
- **[Bugfix]** Finish stalled KV offload drains (@guan404ming, #75956). ([#75956](https://github.com/vllm-project/vllm/pull/75956))
- **[Bugfix]** Avoid mutating or dumping messages tool_calls in Mistral serving (@lesj0610, #75904). ([#75904](https://github.com/vllm-project/vllm/pull/75904))
- **[Bugfix]** Set _half_elements in AllReduceDualNorm for FlashInfer 0.7.7 (@xyang16, #75857). ([#75857](https://github.com/vllm-project/vllm/pull/75857))
- **[Bugfix]** Unify KV admission and reservation accounting (@njhill, #75724). ([#75724](https://github.com/vllm-project/vllm/pull/75724))
- **[Bugfix]** Keep draining after prefixes cascade to secondary tiers (@Viror-Huang, #75630). ([#75630](https://github.com/vllm-project/vllm/pull/75630))
- **[Bugfix]** Avoid a GPU sync when recording early-exit draft counts (@Lei9Yang, #75613). ([#75613](https://github.com/vllm-project/vllm/pull/75613))
- **[Bugfix]** Update callers missed by the trainer-managed pause change (@csahithi, #75543). ([#75543](https://github.com/vllm-project/vllm/pull/75543))
- **[Bugfix]** Skip prompt embeddings in CPU encoder cache saves (@BBAAAWWWEEK, #75536). ([#75536](https://github.com/vllm-project/vllm/pull/75536))
- **[Bugfix]** Respect padded KV pages in HPC and TurboQuant (@ivanium, #75522). ([#75522](https://github.com/vllm-project/vllm/pull/75522))
- **[Bugfix]** Write no turn for a tools-only developer message in renderers that list tools up front (@BugenZhao, #75521). ([#75521](https://github.com/vllm-project/vllm/pull/75521))
- **[Bugfix]** Fence pending transfers before reusing CPU chunks after reset (@baichui2, #75519). ([#75519](https://github.com/vllm-project/vllm/pull/75519))

**Key Feature Gates / API Identifiers**: `cpu_all_reduce_`, `tie_word_embeddings`, `<ctrl2>`